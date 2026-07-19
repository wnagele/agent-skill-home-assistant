---
name: hass-cli
description: >
  Operate a Home Assistant instance through the `hass-cli` command-line tool.
  Use when the user wants to inspect or control entities, areas, devices,
  integrations, services, events, or templates in Home Assistant, or perform
  supervisor / HA OS operations like core/host updates, restarts, or backups.
  Trigger even if they don't say "hass-cli" — phrases like "turn off the
  kitchen light in HA", "list my Home Assistant areas", "what version is my
  Home Assistant running", "reload my hue integration", "watch HA events",
  "render a Jinja template against HA", or "restart Home Assistant core" all
  apply. Requires the `hass-cli` binary on PATH and `HASS_SERVER` + `HASS_TOKEN`
  environment variables set.
license: Apache-2.0
compatibility: Requires the `hass-cli` Python package, either on PATH or in a `.venv/` at the skill directory root, and a reachable Home Assistant instance. Provide `HASS_SERVER` and `HASS_TOKEN` via shell env vars or a `.env` file at the skill directory root (loaded by the agent before running commands). Some supervisor commands require Home Assistant OS and `HASS_SUPERVISOR_TOKEN`.
metadata:
  author: agent-skill-home-assistant
  version: "1.0"
---

# Home Assistant CLI (`hass-cli`)

`hass-cli` is a command-line client for Home Assistant. It talks to a live HA
instance over its REST and WebSocket APIs. This skill tells you how to drive
it reliably.

## Prerequisites — verify before first run

Before running any `hass-cli` command in a session, confirm:

1. The binary is on PATH. **Prefer a virtualenv bundled inside the skill
   directory if one exists** — this is the canonical install location for
   this skill and may carry pinned dependencies. Discovery order:

   ```bash
   # 1. Skill-local venv (preferred)
   [ -x "$(dirname "$(realpath "$0")")/.venv/bin/hass-cli" ] \
     && echo "found in skill .venv"
   # Or, if you know the skill's absolute path:
   <skill_dir>/.venv/bin/hass-cli --version
   ```

   ```bash
   # 2. Fallback: anywhere on PATH
   command -v hass-cli
   ```

   If found in a skill-local `.venv`, invoke it via that absolute path
   (e.g. `<skill_dir>/.venv/bin/hass-cli ...`) for every command in this
   session rather than relying on PATH lookup. If neither is present, ask
   the user to install `homeassistant-cli` (e.g. `pip install
   homeassistant-cli` or `brew install homeassistant-cli`) — ideally into a
   `.venv` at the skill root — and then retry. Do not run `pip install`
   yourself.

2. Load environment configuration. If a `.env` file exists at the skill
   directory root, source it into the shell before running any `hass-cli`
   command — `hass-cli` itself only reads process env vars, so the file
   must be loaded explicitly:

   ```bash
   if [ -f "<skill_dir>/.env" ]; then
     set -a
     source "<skill_dir>/.env"
     set +a
   fi
   ```

   Expected keys in `.env` (all optional but `HASS_SERVER` and `HASS_TOKEN`
   are typically required):
   - `HASS_SERVER` — base URL, e.g. `http://homeassistant.local:8123`
   - `HASS_TOKEN` — long-lived access token
   - `HASS_SUPERVISOR_TOKEN` — only needed for `hass-cli ha ...` commands
   - `HASS_PASSWORD`, `HASS_CERT` — legacy/optional

   If no `.env` is present, fall through to the existing env vars (the user
   may have exported them in their shell).

3. Verify the two required env vars are now set:
   ```bash
   echo "${HASS_SERVER:-<unset>}" "${HASS_TOKEN:-<unset>}"
   ```
   If either is still unset, ask the user for them and export them in the
   shell session before continuing. Do **not** invent values.

4. Sanity-check connectivity:
   ```bash
   hass-cli info
   ```
   Should print server URL, redacted token, CLI version. If it exits with
   code 3, mDNS discovery failed — set `HASS_SERVER` explicitly. If you get
   a 401, the token is wrong or expired.

Do all of the above once per session, not before every command.

## Global CLI shape

```
hass-cli [GLOBAL OPTIONS] <command> [subcommand] [ARGS] [OPTIONS]
```

Useful global options (can be placed before the command name):

| Option | Default | Effect |
|---|---|---|
| `-s, --server URL` | `auto` (mDNS discovery) | HA server URL. Also `HASS_SERVER`. |
| `--token TOKEN` | from `HASS_TOKEN` | Bearer token. Also `--supervisor-token`. |
| `-o, --output FORMAT` | `auto` | One of `json`, `yaml`, `table`, `auto`, `ndjson`. **Use `json` whenever you need to parse the output.** |
| `--columns NAME=path,NAME=path` | per-command | Custom table columns as JSONPath-ish expressions against the underlying JSON. |
| `--no-headers` | off | Suppress table header row (useful for piping to `awk`). |
| `--table-format FMT` | `plain` | `plain`, `simple`, `github`, `grid`, `tsv`, etc. (tabulate formats). |
| `--sort-by JSONPATH` | none | Sort list output by an underlying JSON field, e.g. `last_changed`. |
| `--timeout SECS` | `5` | Network timeout. Bump to `30` for slow hosts. |
| `--insecure` | off | Skip TLS verification (self-signed certs). |
| `--cert FILE` | none | Client cert `.pem`. Also `HASS_CERT`. |
| `-v, --verbose` | off | Verbose logging. |
| `--debug` | off | HTTP-level debug (very noisy). |

### Output formats — pick deliberately

- **`auto`** (default): list-style commands print a table; mutation/single-result commands print YAML. This is fine for humans but **unreliable for parsing**.
- **`json`**: pretty-printed, two-space indent. **Use this whenever you'll pipe to `jq` or read fields programmatically.**
- **`yaml`**: 4-space mappings / 6-space sequences via `ruamel.yaml`.
- **`table`**: tabulate output. Respects `--columns`, `--no-headers`, `--table-format`, `--sort-by`.
- **`ndjson`**: ⚠ misleadingly named — emits one compact single-line JSON for the whole payload, **not** newline-delimited records. If you want true NDJSON, use `-o json` and pipe through `jq -c '.[]'`.

A handful of commands ignore `--output` and always print raw text:
`system log`, `map`, `template`, `discover`, `event watch`.

## Command groups — when to use which

| Group | Reads | Writes | Notes |
|---|---|---|---|
| `state` | live entity states (REST `/api/states`) | set/edit/delete state, turn on/off/toggle | The most-used group. Operates on **state**, not the entity registry. |
| `entity` | entity registry (WS) | rename/delete/enable/disable, area assignment | Complementary to `state`. Use `entity delete` to fully remove an entity. |
| `service` | `/api/services` | `service call` invokes a service | How you actually drive HA: `light.turn_on`, `homeassistant.restart`, `backup.create`, etc. |
| `area` | area registry (WS) | create/delete/rename | EXPERIMENTAL but functional. |
| `device` | device registry (WS) | assign/rename (and `delete`, but **`delete` is broken** — see gotchas) | Devices identified by hex `id` or `name`. |
| `integration` | config entries (REST + WS) | reload/delete/disable/enable | "Integrations" in the HA UI sense (config entries), not loaded components. |
| `event` | — | `event fire`, `event watch` (streams) | `watch` is long-running; never use in scripts without a timeout. |
| `config` | running config (REST `/api/config`) | — | Read-only. Use `config release` for HA version. |
| `system` | `/api/error_log`, `system_health/info` (WS) | — | `system log` for the error log. |
| `raw` | any REST path | `raw post`, `raw ws` | Escape hatch when no dedicated command exists. |
| `template` | — | renders Jinja2 server-side or locally | Argument is a **file path**, not a string. |
| `map` | config or entity location | — | Opens a browser. Useless in headless scripts. |
| `discover` | local network via netdisco | — | Not HA-related; slow. Skip unless explicitly asked. |
| `info` | local CLI config only | — | No HA API call. Use for connection debugging. |
| `ha` | Supervisor API | many `ha <group> <action>` subcommands | HA OS only. ~80 subcommands; see `references/commands.md`. |
| `completion` | — | — | Generates shell completion script. Rarely needed. |

For the **complete per-command reference** (every subcommand, every flag,
every default), read `references/commands.md` when you need to use a command
that isn't covered in detail below.

## Core workflows

### Discover what's in the instance

```bash
# What version is HA running?
hass-cli config release

# Full running config (location, timezone, units, loaded components)
hass-cli -o json config full

# List every entity state
hass-cli -o json state list | jq -r '.[].entity_id' | head -50

# Filter by domain or substring (regex via re.search on entity_id)
hass-cli state list "^light\\."
hass-cli state list kitchen

# Inspect one entity in detail
hass-cli -o json state get light.kitchen | jq '.attributes'

# List areas / devices / integrations
hass-cli area list
hass-cli -o json device list | jq '.[] | {name, manufacturer, area_id}'
hass-cli -o json integration list
```

### Control entities (the common case)

`hass-cli` has two ways to change entity state. **Prefer `service call`** — it
goes through HA's service layer, which is what automations and the UI use, so
it triggers automations, updates state correctly, and respects domain logic.

```bash
# Turn on a light with extra parameters
hass-cli service call light.turn_on --arguments entity_id=light.kitchen,brightness=200

# Toggle multiple entities
hass-cli state toggle light.kitchen light.living_room

# Restart Home Assistant
hass-cli service call homeassistant.restart
```

Use `state edit` **only** when you need to set an arbitrary state directly
(creating a virtual sensor, testing). Always pass `--json` or `--attributes`
— without them `state edit` opens `$EDITOR`, which hangs in a non-interactive
shell.

```bash
hass-cli state edit input_text.test --json='{"state":"hello"}'
hass-cli state edit sensor.custom --attributes unit=°C,value=23.4
```

### Reload integrations after config changes

```bash
# Find the entry id for the Hue integration
hass-cli -o json integration list hue | jq -r '.[].entry_id'

# Reload it (no restart required)
hass-cli integration reload <ENTRY_ID>

# Reload all entries in a domain (no built-in bulk; loop with jq)
hass-cli -o json integration list hue | jq -r '.[].entry_id' \
  | xargs -I{} hass-cli integration reload {}
```

### Watch / fire events

```bash
# Fire a custom event with a JSON payload
hass-cli event fire my_event --json='{"id":42}'

# Watch all events for 30s (long-running; kill with timeout)
timeout 30 hass-cli event watch

# Watch a specific event type
timeout 60 hass-cli event watch deconz_event
```

### Render a Jinja template against HA

The argument is a **file path**, not the template string. Write the template
to a temp file first.

```bash
cat > /tmp/t.j2 <<'EOF'
Current temperature: {{ states('sensor.outside_temp') }} °C
Lights on: {{ states.light | selectattr('state','eq','on') | list | count }}
EOF
hass-cli template /tmp/t.j2
```

Use `--local` for sandboxed rendering without hitting HA (no access to live
state). The local sandbox deliberately blocks `os`, `open`, `__globals__`,
etc.

### Call any HA endpoint not covered above — `raw`

```bash
# GET any path under /api
hass-cli -o json raw get /api/services

# POST with a JSON body (use `-` to read from stdin)
hass-cli raw post /api/services/light/turn_on --json='{"entity_id":"light.kitchen"}'
echo '{"entity_id":"light.kitchen"}' | hass-cli raw post /api/services/light/turn_on --json -

# Send a raw WebSocket frame
hass-cli raw ws config/area_registry/list
hass-cli raw ws frontend/get_themes --json '{}'
```

### HA OS / Supervisor commands

Only relevant if the user runs Home Assistant OS. Requires
`HASS_SUPERVISOR_TOKEN` (often equals `HASS_TOKEN` inside HA OS).

```bash
hass-cli ha supervisor info
hass-cli ha core info
hass-cli ha core update
hass-cli ha core restart
hass-cli ha host reboot
hass-cli ha os update
```

The `ha` group has ~80 subcommands across `core`, `supervisor`, `host`, `os`,
`addons`, `audio`, `dns`, `network`, `store`, `backup`, etc. When you need
one not listed here, consult `references/commands.md` § `ha`.

## Gotchas you will hit

These are the highest-value corrections. Read them once before running
commands; consult `references/gotchas.md` for the full list with code refs.

- **Binary is `hass-cli`, not `ha`.** `ha` is a *subcommand* (the Supervisor
  plugin). Always invoke as `hass-cli <group> <subcommand>`.
- **mDNS discovery exits code 3 when no HA is found.** Always set
  `HASS_SERVER` explicitly rather than relying on `auto`.
- **Entity IDs are lowercase `<domain>.<object_id>`.** `Light.Kitchen` will
  404. Don't uppercase them.
- **`--output=ndjson` does not produce NDJSON.** Use `-o json | jq -c '.[]'`.
- **Default `--table-format` is `plain`, not `simple`** (the README is wrong).
- **Several commands are interactive without flags** and will hang in a
  non-interactive shell:
  - `state edit` without `--json`/`--attributes`/`NEWSTATE` → opens `$EDITOR`.
  - `event fire` without `--json` → opens `$EDITOR`.
  - `area delete`, `device delete`, `integration delete` without `--confirm`
    → `click.confirm` prompt.
  Always pass the non-interactive flag when scripting.
- **`device delete` is broken** — calls an undefined `api.delete_device`
  and raises `AttributeError`. Use the HA UI or the entity-registry WS API
  instead.
- **`ha root info` is shadowed** — the `info` subcommand is registered twice
  and the second wins; it queries `/available_updates` instead of `/info`.
- **Supervisor API bug**: if you set `HASS_SUPERVISOR_TOKEN` without also
  setting `HASS_TOKEN`, supervisor calls send `Authorization: Bearer None`.
  Set both (usually to the same value on HA OS).
- **`service call` requires `<domain>.<service>`** with exactly one dot.
  `light.turn_on` ✓; `light.turn_on.extra` ✗ (exits 1).
- **`--arguments` parsing**: comma-separated `key=value` pairs. Lists like
  `[a,b,c]` are converted via `ast.literal_eval`. Quote values that contain
  commas or spaces with shell quoting.
- **`entity` vs `state`**: `entity` operates on the entity registry
  (rename, disable, delete permanently); `state` operates on the live state
  (turn on/off, get current value, delete the state row but keep the entity).
  For a full removal use `entity delete`.

For the full list (with code references) see `references/gotchas.md`.

## Validation loops

### After any mutating command, confirm the result

```bash
hass-cli service call light.turn_on --arguments entity_id=light.kitchen
hass-cli -o json state get light.kitchen | jq -r '.state'   # should be "on"
```

### Before bulk changes, dry-run the filter

```bash
# Confirm what would be affected before toggling
hass-cli -o json state list "^light\\." | jq -r '.[].entity_id'
# Then act
hass-cli -o json state list "^light\\." | jq -r '.[].entity_id' \
  | xargs hass-cli state turn_on
```

`state toggle` / `turn_on` / `turn_off` accept multiple entity IDs as
positional args, so prefer:

```bash
hass-cli state turn_on light.kitchen light.living_room light.hallway
```

over a `xargs` loop (one HTTP call instead of N).

## Reference files (load on demand)

- **`references/commands.md`** — full per-command reference. Read this when
  you need a subcommand or flag not covered above, or when an invocation
  fails and you want to verify the exact option name / default.
- **`references/gotchas.md`** — every cross-cutting gotcha and known bug
  with code references. Read this if a command behaves unexpectedly.
- **`references/quick-reference.md`** — a flat cheat sheet of the ~30 most
  common invocations. Useful for fast lookup once you're familiar with the
  shape of the CLI.

## General Home Assistant concepts

If you're unsure what an entity, domain, service, area, device,
integration, or config entry means in the HA ecosystem, refer to the
official HA docs: https://www.home-assistant.io/docs/. The CLI maps directly
onto these concepts — a "domain" is `light`, `switch`, `sensor`, etc.; a
"service" is `light.turn_on`, `homeassistant.restart`; an "integration" is a
config entry like the Hue bridge.
