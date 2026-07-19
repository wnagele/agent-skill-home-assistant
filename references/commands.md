# `hass-cli` — full per-command reference

Derived from the source code at `homeassistant_cli/` and `homeassistant_cli/plugins/`, cross-checked against `tests/` and `README.rst`.

## Global CLI

- **Binary name**: `hass-cli` (defined in `pyproject.toml`). **Not** `ha` — `ha` is itself a subcommand (the Supervisor plugin).
- **Default server / port / protocol** (`homeassistant_cli/const.py`):
  - `--server` default is `"auto"` → triggers mDNS discovery for `_home-assistant._tcp.local.`.
  - When mDNS is bypassed (e.g. inside `pytest`): `http://localhost:8123`.
  - When only `HASSIO_TOKEN` is set (HassIO add-on context): `http://homeassistant.local:8123`.
  - Default port `8123`, no auto-upgrade to HTTPS.
- **Default timeout**: 5 seconds.
- **Server resolution** (`homeassistant_cli/config.py:resolve_server`):
  1. If `ctx.server != "auto"`, use it verbatim.
  2. If `HASSIO_TOKEN` is set and `HASS_TOKEN` is not, use `http://homeassistant.local:8123`.
  3. Otherwise mDNS discovery. Single instance → its `base_url`. Multiple → warn and return `None`. None found → `sys.exit(3)`.
  4. `pytest` in `sys.modules` → skip mDNS, use `http://localhost:8123`.

### Environment variables

| Env var | Purpose | Source |
|---|---|---|
| `HASS_SERVER` | Server URL or `"auto"` | `cli.py` (`--server` envvar) |
| `HASS_TOKEN` | Long-lived access token (Bearer) | `cli.py` (`--token` default) |
| `HASSIO_TOKEN` | Legacy fallback for `HASS_TOKEN` in HassIO add-on context | `cli.py:_default_token` |
| `HASS_SUPERVISOR_TOKEN` | Supervisor API Bearer token | `cli.py` (`--supervisor-token` envvar) |
| `HASS_PASSWORD` | Legacy API password (sent as `x-ha-access` header) | `cli.py` (`--password` envvar) |
| `HASS_CERT` | Client cert `.pem` path | `cli.py` (`--cert` envvar) |
| `HASS_TIMEOUT` | Read only by autocompletion subprocess, **not** by main `--timeout` | `autocompletion.py` |

Token precedence: `HASS_TOKEN` wins over `HASSIO_TOKEN`. `--supervisor-token`
defaults to the same value as `--token` (so on HA OS a single token usually
works for both).

### Global flags

| Flag | Type / Choices | Default | Effect |
|---|---|---|---|
| `-l, --loglevel` | `CRITICAL\|ERROR\|WARNING\|INFO\|DEBUG` | WARNING | Root logger level |
| `--version` | flag | — | Print `1.0.1` and exit |
| `-s, --server` | TEXT | `auto` | Server URL or `auto` |
| `--token` | TEXT | from `HASS_TOKEN`/`HASSIO_TOKEN` | Bearer token for REST/WS API |
| `--supervisor-token` | TEXT | same as `--token` | Bearer token for Supervisor API |
| `--password` | TEXT | None | Legacy API password (`x-ha-access` header) |
| `--timeout` | INTEGER | `5` | Network operation timeout (seconds) |
| `-o, --output` | `json\|yaml\|table\|auto\|ndjson` | `auto` | Output format |
| `-v, --verbose` | flag | False | Verbose logging |
| `-x` | flag (`showexceptions`) | False | Print full backtraces on exception |
| `--cert` | TEXT (path) | None | Client certificate `.pem` |
| `--insecure` | flag | False | Disable SSL verification |
| `--debug` | flag | False | `HTTPConnection` debug logging |
| `--columns` | TEXT | None | Custom columns `NAME=jsonpath,NAME=jsonpath,...` |
| `--no-headers` | flag | False | Suppress table header row |
| `--table-format` | TEXT | `plain` | Tabulate format |
| `--sort-by` | TEXT (jsonpath) | None | Sort list output by JSON field, e.g. `last_changed` |

### Auth

- **REST**: `Authorization: Bearer <token>` header if `ctx.token` is set. If `ctx.password` is set (legacy), `x-ha-access: <password>` is added instead. `Content-Type: application/json` always.
- **WebSocket**: opens `ws://<server>/api/websocket`, sends `{"type": "auth", "access_token": <token>}`. `auth_invalid` → `HomeAssistantCliError`.
- **Supervisor**: `Authorization: Bearer <ctx.supervisor_token>` — but note the bug: the header is only added when `ctx.token` is truthy (not `ctx.supervisor_token`). See gotchas.

### Output formats

Driven by `homeassistant_cli/helper.py:raw_format_output` and per-command `ctx.auto_output(<hint>)`.

- **`auto`** (default): each command calls `ctx.auto_output(<hint>)` to lock in a concrete format on first use. If user passed `-o`, that wins. Otherwise:
  - `auto_output("table")` → `table` (list-style commands).
  - `auto_output("data")` → `yaml` (mutations/displays).
- **`json`**: `json.dumps(data, indent=2)` — pretty-printed.
- **`ndjson`**: ⚠ misnomer — emits one compact single-line JSON for the **entire payload**, not newline-delimited per record. Use `-o json | jq -c '.[]'` for true NDJSON.
- **`yaml`**: `ruamel.yaml` safe parser, 4-space mappings / 6-space sequences.
- **`table`**: `tabulate`. Honors `--columns`, `--no-headers`, `--table-format`, `--sort-by`. Single dicts are wrapped in a one-element list.

`--columns` syntax: `NAME=jsonpath,NAME=jsonpath,...`. Parsed by `helper.to_tuples` (shlex split on comma, then split each pair on `=`). If no `=`, the same string is used as both header and jsonpath.

Default entity columns (`const.COLUMNS_ENTITIES`): `ENTITY=entity_id, DESCRIPTION=attributes.friendly_name, STATE=state, CHANGED=last_changed`. Default raw columns: `ALL=$`.

**Commands that ignore `--output`** and always print raw text: `system log`, `map`, `template`, `discover`, `event watch`, `event fire` (interaction is editor-driven).

### Auto-completion

Generated via `homeassistant_cli/autocompletion.py` using Click's `shell_complete=` mechanism, backed by live HA queries for entity/service/area/event suggestions.

```bash
source <(hass-cli completion bash)        # bash
source <(hass-cli completion zsh)         # zsh
# Recommended for rc files (doesn't spawn hass-cli on shell start):
eval "$(_HASS_CLI_COMPLETE=source_zsh hass-cli)"   # zsh
eval "$(_HASS_CLI_COMPLETE=source hass-cli)"       # bash
```

---

## Plugins (16)

Loaded dynamically: `homeassistant_cli/plugins/*.py` (excluding `__init__.py`); each module must expose a `cli` attribute.

### `area` — EXPERIMENTAL

Area registry via WebSocket. Marked experimental in source.

#### `area list`
- Args: `AREA_FILTER` (optional, default `.*`) — regex via `re.search` against each area's `name`.
- Default columns: `ID=area_id, NAME=name`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli area list
  hass-cli --output=json area list
  hass-cli area list "Bed.*"
  ```
- Gotcha: filter uses `re.search`, partial matches work. Matches `name` only, not `area_id`.

#### `area create`
- Args: `NAMES` (variadic, required, `nargs=-1`).
- Auto-output: `data` (yaml).
- Examples:
  ```bash
  hass-cli area create "New Shed"
  hass-cli area create Kitchen Bedroom "Living Room"
  ```

#### `area delete`
- Args: `NAMES` (variadic, required, shell-completed).
- Options: `--confirm` (flag) — skip the interactive `click.confirm` prompt.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli area delete "Old Shed" --confirm
  hass-cli area delete kitchen bedroom --confirm
  ```
- Exit code 1 if any name can't be resolved.

#### `area rename`
- Args: `OLD_NAME` (required, shell-completed), `NEW_NAME` (required).
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli area rename "Old Shed" "Garden Shed"
  ```

### `completion`

#### `completion bash`
Prints bash completion script.
```bash
hass-cli completion bash
source <(hass-cli completion bash)
```

#### `completion zsh`
Prints zsh completion script.
```bash
hass-cli completion zsh
source <(hass-cli completion zsh)
```

### `config`

Reads `GET /api/config`. Auto-output: `table` on the group.

#### `config full`
Full config dict (version, config_dir, time_zone, location_name, longitude, latitude, elevation, unit_system).
- Default columns include VERSION, CONFIG, TZ, LOCATION, LONGITUDE, LATITUDE, ELEVATION, UNITS.
- Examples:
  ```bash
  hass-cli config full
  hass-cli -o yaml config full
  ```

#### `config integrations`
Loaded HA integration domains (e.g. `light`, `switch`, `frontend`) — **not** config entries.
- Default columns: `INTEGRATIONS=$`.
- Example:
  ```bash
  hass-cli config integrations
  ```
- Gotcha: distinct from `integration list` (which lists config entries from `/api/config/config_entries/entry`).

#### `config whitelist_dirs`
`whitelist_external_dirs` from config.
- Default columns: `DIRECTORY=$`.

#### `config release`
HA version string only.
- Default columns: `VERSION=$`.
- Example:
  ```bash
  hass-cli config release
  hass-cli --output=yaml config release
  ```

### `device`

Device registry via WS (`config/device_registry/list`, `config/device_registry/update`).

#### `device list`
- Args: `DEVICE_FILTER` (optional, default `.*`) — regex via `re.search` against `name`.
- Default columns: `ID, NAME, NAME BY USER, MODEL, MANUFACTURER, AREA`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli device list
  hass-cli --output=json device list
  hass-cli device list table
  ```

#### `device assign`
- Args: `AREA_ID_OR_NAME` (required, shell-completed), `NAMES` (variadic, optional) — device id or name.
- Options: `--match TEXT` — regex via `re.search` against device `name`. `.*` matches all.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli device assign Kitchen "Cupboard Light"
  hass-cli device assign Kitchen --match "Kitchen Light"
  hass-cli device assign Kitchen --match "Kitchen Light" eab9930f8652408882cc8cb604651c60 Cupboard
  ```

#### `device rename`
- Args: `DEVICE_ID_OR_NAME` (required), `NEW_NAME` (required).
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli device rename "Cupboard Light" "Pantry Light"
  ```

#### `device list-by-area`
- Args: `AREA_ID_OR_NAME` (required, shell-completed).
- Default columns: `ID, NAME, MODEL, MANUFACTURER` (no area).
- Auto-output: `table`.
- Example:
  ```bash
  hass-cli device list-by-area Kitchen
  ```

#### `device delete`
- Args: `DEVICE_ID_OR_NAME` (required).
- Options: `--confirm` (flag).
- Auto-output: `data`.
- ⚠ **BUG**: calls `api.delete_device` which is **not defined** in `remote.py`. Will raise `AttributeError`. No test covers this. Do not rely on `device delete` working.

### `discover`

Uses `netdisco.discovery.NetworkDiscovery` for local-network service discovery. **Does not talk to HA.**

- Args: none.
- Options: `--raw` (flag) — include raw netdisco data.
- Output: freeform per-device text (ignores `--output`).
- Examples:
  ```bash
  hass-cli discover
  hass-cli discover --raw
  ```
- Gotcha: requires optional `netdisco` dependency. Slow. Not script-friendly.

### `entity`

Entity registry via WS. Complementary to `state` (which operates on live state).

#### `entity list`
- Args: `ENTITY_FILTER` (optional, default `.*`) — regex via `re.search` against `entity_id`.
- Default columns: `ENTITY_ID, NAME, DEVICE_ID, PLATFORM, AREA, CONFIG_ENTRY_ID, DISABLED_BY`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli entity list
  hass-cli entity list "^light\\."
  ```

#### `entity assign`
- Args: `AREA_ID_OR_NAME` (required, shell-completed), `NAMES` (variadic, optional).
- Options: `--match TEXT` — regex via `re.search` against entity's **`name`** field (not `entity_id`!).
- Auto-output: `data`.
- Gotcha: many entities have `name=None` (they use `original_name`). `--match` may silently match nothing. Prefer explicit entity IDs.

#### `entity rename`
- Args: `OLD_ID` (required, shell-completed), `NEW_ID` (optional, shell-completed).
- Options: `--name TEXT` — new friendly name.
- At least one of `NEW_ID` or `--name` required.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli entity rename light.old light.new
  hass-cli entity rename light.kitchen --name "Kitchen Ceiling"
  ```

#### `entity delete`
- Args: `ENTITY_ID` (required, shell-completed).
- Options: `--confirm` (flag).
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli entity delete light.old_light --confirm
  ```

#### `entity enable`
- Args: `ENTITY_ID` (required, shell-completed).
- Sets `disabled_by=None` via `config/entity_registry/update`.
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli entity enable light.kitchen
  ```

#### `entity disable`
- Args: `ENTITY_ID` (required, shell-completed).
- Sets `disabled_by="user"`.
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli entity disable light.kitchen
  ```

### `event`

#### `event fire`
- Args: `EVENT` (required, shell-completed from event types).
- Options: `--json TEXT` — JSON payload. If `-`, reads from stdin.
- Without `--json`, launches `$EDITOR` (interactive — hangs in non-interactive shells).
- REST `POST /api/events/<event_type>`.
- Examples:
  ```bash
  hass-cli event fire deconz_event
  hass-cli event fire custom_event --json='{"id": 42}'
  echo '{"id": 42}' | hass-cli event fire custom_event --json -
  ```

#### `event watch`
- Args: `EVENT_TYPE` (optional) — if omitted, subscribes to **all** events.
- Long-running. Streams events forever. Kill with `timeout` or `Ctrl-C`.
- Columns: `EVENT_TYPE=event_type, DATA=$.data`.
- Examples:
  ```bash
  hass-cli event watch
  hass-cli event watch deconz_event
  timeout 30 hass-cli event watch
  ```

### `ha` — HA OS / Supervisor plugin

The largest plugin. ~80 subcommands grouped by Supervisor API area. All go through `restapi_supervisor` (`remote.py`), which derives the supervisor base URL by stripping `:port` from `ctx.server`.

Auto-output: `data` (yaml) on the `ha` group, propagated to subgroups.

Only meaningful on Home Assistant OS (or via the Remote API proxy add-on).

#### Subcommand groups

| Group | Subcommands | Endpoints |
|---|---|---|
| `ha addons` | `all`, `reload` | `GET /addons`, `POST /addons/reload` |
| `ha audio` | `info`, `stats`, `logs`, `reload`, `restart` | `/audio/*` |
| `ha auth` | `list` | `GET /auth/list` |
| `ha backup` | `info`, `reload` | `GET /backups/info`, `POST /backups/reload` |
| `ha ha-cli` | `info`, `update`, `stats` | `/cli/*` (update only if version differs) |
| `ha core` | `info`, `update`, `logs`, `restart`, `check`, `start`, `stop`, `rebuild`, `options`, `websocket`, `stats` | `/core/*` |
| `ha dns` | `info`, `options`, `restart`, `logs`, `stats`, `update`, `reset` | `/dns/*` |
| `ha docker` | `info`, `registries` | `GET /docker/info`, `/docker/registries` |
| `ha hardware` | `info`, `audio` | `GET /hardware/info`, `/hardware/audio` |
| `ha host` | `reboot`, `reload`, `shutdown`, `info`, `options`, `services` | `/host/*` |
| `ha ingress` | `info` | `GET /ingress/panels` |
| `ha jobs` | `info` | `GET /jobs/info` |
| `ha root` | `info` | ⚠ see bug — `info` is registered twice; second wins, hits `/available_updates` |
| `ha mount` | `info` | `GET /mounts` |
| `ha multicast` | `info`, `update`, `restart`, `logs`, `stats` | `/multicast/*` |
| `ha network` | `info`, `reload` | `/network/*` |
| `ha observer` | `info`, `stats` | `/observer/*` |
| `ha os` | `info`, `swap`, `datadisk`, `update` | `/os/*` (update only if version differs) |
| `ha resolution` | `info` | `GET /resolution/info` |
| `ha service` | `info`, `mqtt`, `mysql` | `GET /services`, `/services/mqtt`, `/services/mysql` |
| `ha store` | `info`, `addon`, `repositories`, `reload` | `/store/*` |
| `ha security` | `info` | `GET /security/info` |
| `ha supervisor` | `ping`, `info`, `update`, `options`, `reload`, `logs`, `repair`, `restart`, `stats` | `/supervisor/*` |

#### Version comparison

- `ha core update`, `ha os update`: use `packaging.version.Version` (semver-aware). Update only proceeds if `current != latest`.
- `ha ha-cli update`, `ha supervisor update`, `ha multicast update`: use `int(current) == int(latest)` — **broken** for non-integer versions, will raise `ValueError`.

#### Examples

```bash
hass-cli ha supervisor info
hass-cli ha supervisor ping
hass-cli ha supervisor update
hass-cli ha supervisor restart

hass-cli ha core info
hass-cli ha core update
hass-cli ha core restart
hass-cli ha core logs

hass-cli ha os info
hass-cli ha os update

hass-cli ha host info
hass-cli ha host reboot
hass-cli ha host shutdown

hass-cli ha addons all
hass-cli ha addons reload
hass-cli ha store reload
hass-cli ha dns restart
hass-cli ha audio reload
```

#### Known bugs

- `ha root info` is registered twice; the second wins (`/available_updates` instead of `/info`). The original `root_info` is unreachable.
- `ha ha-cli update` / `ha supervisor update` / `ha multicast update` use `int()` comparison — will crash on non-integer versions.
- Supervisor auth header is guarded by `if ctx.token:` not `if ctx.supervisor_token:`. Set both env vars.

### `info`

Local-only — does **not** hit any HA API. Prints a summary of the current CLI configuration (server URL, password bool, redacted token, supervisor URL, supervisor token redacted, verbose, debug, insecure, show exceptions, timeout, CLI version).

- Args: none.
- Token redaction: prefix + some stars + suffix. Buggy star count for short tokens.
- Examples:
  ```bash
  hass-cli --server http://localhost:8123 info
  hass-cli --server http://localhost:8123 --output=json info
  hass-cli --server http://localhost:8123 --token supersecretlongtoken123456 --output=yaml info
  ```
- ⚠ Quirk: file defines `cli` twice (group then command). The command shadows the group, so `ctx.auto_output("table")` from the group is never called. Output format falls back to global `--output`.

### `integration`

Config entries (the things the HA UI calls "integrations"). REST for list/reload/delete, WS for enable/disable.

#### `integration list`
- Args: `INTEGRATION_FILTER` (optional, default `.*`) — regex with `re.IGNORECASE` via `re.search` against `domain` **and** `title` (OR).
- Default columns: `ENTRY_ID, DOMAIN, TITLE, STATE, DISABLED_BY`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli --output=json integration list
  hass-cli integration list hue
  hass-cli integration list Philips
  ```
- Gotcha: filter is case-insensitive here, unlike other list filters.

#### `integration info`
- Args: `ENTRY_ID` (required) — exact or **prefix** match.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli integration info 01JS6FQ9VD5A1CR30KE4F4MWXG
  hass-cli integration info 01JS6
  ```

#### `integration reload`
- Args: `ENTRY_ID` (required, exact or prefix).
- REST `POST /api/config/config_entries/entry/<entry_id>/reload`.
- Returns `{"success": false, "error": "Config entry not found"}` on 404, `{"success": false, "error": "Entry cannot be reloaded"}` on 403.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli integration reload 01JS6FQ9VD5A1CR30KE4F4MWXG
  hass-cli integration reload 01JS6
  ```

#### `integration delete`
- Args: `ENTRY_ID` (required, exact or prefix).
- Options: `--confirm` (flag).
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli integration delete 01JS6FQ9VD5A1CR30KE4F4MWXG --confirm
  ```

#### `integration disable`
- Args: `ENTRY_ID` (required, exact or prefix).
- Sets `disabled_by="user"` via WS `config_entries/disable`.
- Auto-output: `data`.
- Example:
  ```bash
  hass-cli integration disable 01JS6FQ9VD5A1CR30KE4F4MWXG
  ```

#### `integration enable`
- Args: `ENTRY_ID` (required, exact or prefix).
- Sets `disabled_by=None`.
- Auto-output: `data`.

#### `integration list-disabled`
- Args: none.
- Default columns: `ENTRY_ID, DOMAIN, TITLE, DISABLED_BY`.
- Auto-output: `table`.
- Example:
  ```bash
  hass-cli --output=json integration list-disabled
  ```

#### `integration list-loaded`
- Lists entries where `state == "loaded"`.
- Default columns: `ENTRY_ID, DOMAIN, TITLE, STATE`.
- Auto-output: `table`.
- Example:
  ```bash
  hass-cli integration list-loaded
  ```

#### `integration list-unloaded`
- Lists entries where `state != "loaded"`.
- Default columns: `ENTRY_ID, DOMAIN, TITLE, STATE`.
- Auto-output: `table`.

### `map`

Top-level command (not a group). Opens the location of the HA config or a specific entity in a web browser.

- Args: `ENTITY` (optional, shell-completed) — if provided, uses its `latitude`/`longitude` attributes; else HA config's location.
- Options: `--service TEXT` (default `openstreetmap`, choices: `openstreetmap`, `google`, `bing`).
- Examples:
  ```bash
  hass-cli map
  hass-cli map zone.home
  hass-cli map --service google zone.school
  hass-cli map --service bing zone.school
  ```
- Gotcha: requires the entity to have `latitude` and `longitude` (e.g. `zone.*`, `device_tracker.*` with GPS). If absent: prints `No exact location info found in <thing>` and exits with code 2. Useless in headless scripts.

### `raw`

Escape hatch for direct API calls. Auto-output: `data` (yaml) on the `raw` group.

#### `raw get`
- Args: `METHOD` (required, shell-completed from `hassconst.URL_API_*` constants but accepts any path) — appended to `<server>`.
- Examples:
  ```bash
  hass-cli --output=json raw get /api/anything
  hass-cli raw get /api/config
  ```

#### `raw post`
- Args: `METHOD` (required, shell-completed).
- Options: `--json TEXT` — JSON payload. `-` reads from stdin. If omitted, sends `{}`.
- Examples:
  ```bash
  hass-cli --output=json raw post /api/anything
  hass-cli raw post /api/services/light/turn_on --json='{"entity_id":"light.kitchen"}'
  echo '{"entity_id":"light.kitchen"}' | hass-cli raw post /api/services/light/turn_on --json -
  ```
- ⚠ Cosmetic bug: reports method as `"GET"` in warning messages (should be `"POST"`).

#### `raw ws`
- Args: `WSTYPE` (required, shell-completed from `hassconst.WS_TYPE_*` constants) — the WebSocket `type` field, e.g. `config/area_registry/list`.
- Options: `--json TEXT` — additional fields merged into the frame. `-` reads from stdin.
- Builds `frame = {"type": WSTYPE, **data}`, sends via `api.wsapi`.
- Examples:
  ```bash
  hass-cli --output=json raw ws config/area_registry/list
  hass-cli raw ws config/wsmethod --json '{ "id":"secret"}'
  ```

### `service`

REST API (`/api/services`, `/api/services/<domain>/<service>`).

#### `service list`
- Args: `SERVICEFILTER` (optional, default `.*`) — regex via `re.search` against `<domain>.<service>` strings.
- Default columns: `DOMAIN, SERVICE, DESCRIPTION`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli --output=json service list
  hass-cli service list 'home.*toggle'
  hass-cli -o yaml service list homeassistant.toggle
  hass-cli service list 'homeassistant\..*config.*'
  ```

#### `service call`
- Args: `SERVICE` (required, shell-completed) — must be `<domain>.<service>` (exactly one dot, exits 1 otherwise).
- Options: `--arguments TEXT` — comma-separated `key=value` pairs parsed by `helper.to_attributes` (shlex). Values like `[a,b,c]` are converted via `ast.literal_eval` to lists.
- Returns the list of affected entity states.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli service call homeassistant.restart
  hass-cli service call homeassistant.toggle --arguments entity_id=light.office_light
  hass-cli service call light.turn_on --arguments entity_id=light.kitchen,brightness=200
  hass-cli service call deconz.device_refresh
  hass-cli service call backup.create
  ```
- Gotchas:
  - `<domain>.<service>` strictly enforced (`len(parts) != 2` → exit 1).
  - For a backup specifically, the README pattern is `hass-cli service call backup.create` (not `hass-cli ha backup ...` — that's a separate supervisor call returning backup metadata).

### `state`

Operates on the **states table** (live entity state, as opposed to `entity` which is the registry).

#### `state get`
- Args: `ENTITY` (required, shell-completed).
- Default columns: `ENTITY=entity_id, DESCRIPTION=attributes.friendly_name, STATE=state, CHANGED=last_changed`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli state get sensor.one
  hass-cli -o yaml state get light.guestroom_light
  hass-cli --output=json state get light.kitchen
  ```

#### `state list`
- Args: `ENTITYFILTER` (optional, default `.*`) — regex via `re.search` against `entity_id`.
- Default columns: same as `state get`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli state list
  hass-cli --output=json state list
  hass-cli state list bathroom
  hass-cli state list "^light\\."
  hass-cli --columns=ENTITY="entity_id,ATTRIBUTES=attributes[*]" state list zone
  hass-cli --output=table --table-format=html state list
  hass-cli --output=table --no-headers state list
  ```

#### `state delete`
- Args: `ENTITY` (required, shell-completed).
- `DELETE /api/states/<entity_id>`. Prints `State for entity <id> deleted.` or `Entity <id> not found.`.
- Auto-output: `table`.
- Gotcha: removes only the **state**. Use `entity delete` to remove from the registry.

#### `state edit`
- Args: `ENTITY` (required, shell-completed), `NEWSTATE` (optional).
- Options:
  - `--attributes TEXT` — comma-separated `key=value` pairs (same parsing as `service call --arguments`).
  - `--json TEXT` — raw JSON state to send (overrides `--attributes` and `NEWSTATE`). `-` reads from stdin.
  - `--merge` (flag) — if set and entity exists, merge new attributes into existing state's attributes instead of replacing them.
- Three modes:
  1. `--json`: parse and `POST /api/states/<entity_id>` with that body.
  2. `--attributes` or `NEWSTATE` (without `--json`): fetch existing state, optionally merge, build `{"state": ..., "attributes": ...}`, POST.
  3. Otherwise: launch `$EDITOR` with current state — **interactive**.
- Auto-output: `data`.
- Examples:
  ```bash
  hass-cli state edit sensor.test --json='{"state":"off"}'
  hass-cli state edit light.kitchen on
  hass-cli state edit light.kitchen --attributes brightness=200,color_name=blue
  ```
- Gotchas:
  - Without `--json`/`--attributes`/`NEWSTATE`, opens `$EDITOR` — hangs in non-interactive shells.
  - `--merge` only controls whether the *existing* state's attributes are used as the starting dict. The new attributes are always merged in regardless (code comment in `state.py`: `# This is not honoring merge!`).
  - State values are strings in HA's REST API. Pass `23.5` as `"23.5"` if you need exact round-tripping.

#### `state toggle`
- Args: `ENTITIES` (variadic, required, shell-completed).
- Calls `homeassistant.toggle` service with `{"entity_id": [<...>]}`.
- Default columns: `COLUMNS_ENTITIES` (returns affected entity states).
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli state toggle light.kitchen light.living_room
  hass-cli --output=json state toggle sensor.one
  ```

#### `state turn_on`
- Args: `ENTITIES` (variadic, required).
- Calls `homeassistant.turn_on`.
- Example:
  ```bash
  hass-cli state turn_on light.kitchen
  ```

#### `state turn_off`
- Args: `ENTITIES` (variadic, required).
- Calls `homeassistant.turn_off`.
- Example:
  ```bash
  hass-cli state turn_off light.kitchen
  ```

#### `state history`
- Args: `ENTITIES` (variadic, required, shell-completed).
- Options:
  - `--since TEXT` (default `1d`) — start time. Accepts ISO timestamps (`2016-02-06T22:15:00+00:00`) or relative expressions (`3m`, `5d`, `3 minutes`, `5 days`). Parsed via `dateparser` with `DATE_ORDER=DMY`, `TIMEZONE=UTC`.
  - `--end TEXT` (default `now`) — end time, same syntax.
- `GET /api/history/period/<start_time>?filter_entity_id=<e1,e2,...>&end_time=<end>`. Flattens nested list-of-lists into a single list.
- Default columns: `COLUMNS_ENTITIES`.
- Auto-output: `table`.
- Examples:
  ```bash
  hass-cli state history --since 50m light.kitchen_light_1 binary_sensor.presence_kitchen
  hass-cli --sort-by last_changed state history --since 50m light.kitchen_light_1 binary_sensor.presence_kitchen
  hass-cli --output=json state history --since 1d light.kitchen | jq '.[] | {entity_id, state, last_changed}'
  ```
- Gotchas:
  - `--sort-by` operates on the underlying JSON field (e.g. `last_changed`), not the visible column header.
  - `dateparser` is in DMY order — ambiguous dates like `05/06/2024` are read as 6 May, not June 5. Use ISO timestamps to be safe.

### `system`

#### `system log`
- Args: none.
- `GET /api/error_log`, prints raw text (ignores `--output`).
- Examples:
  ```bash
  hass-cli system log
  hass-cli system log > ha-error.log
  ```

#### `system health`
- Args: none.
- WS frame `system_health/info`. Returns a dict of system-health metrics.
- Default columns: `ALL=$` (whole dict as JSON in one cell).
- Auto-output: not explicitly set on the group, falls back to global `--output`.
- Examples:
  ```bash
  hass-cli system health
  hass-cli -o yaml system health
  hass-cli -o json system health
  ```

### `template`

Top-level command (not a group). Renders Jinja2 templates server-side (HA's `/api/template` with full HA context) or locally (sandboxed Jinja2).

- Args:
  - `TEMPLATE` (required) — a **file path** (`click.File()`), not a template string.
  - `DATAFILE` (optional) — a YAML file with variables to pass to the render.
- Options: `--local` (flag) — render locally with `ImmutableSandboxedEnvironment` instead of sending to HA.

#### Server-side (default)

`POST /api/template` with `{"template": <string>, "variables": <parsed yaml>}`. Template has full HA context (`states`, `states.sensor.x.state`, `is_state`, etc.).

#### Local (`--local`)

Sandboxed Jinja2 with `StrictUndefined`. Provides an `environ()` global that reads from an **allowlist** of env vars: `HASS_SERVER`, `LANG`, `TZ` only. Secret vars (`HASS_TOKEN`, `HASS_SUPERVISOR_TOKEN`, `HASS_PASSWORD`) are **not** accessible. The sandbox blocks `__globals__`, `__builtins__`, `__subclasses__`, `__import__`, `os.system`, `open`, etc.

#### Examples

```bash
hass-cli template motionlight.yaml.j2 motiondata.yaml
hass-cli template --local lovelace-template.yaml

# Common pattern: write the template to a temp file first
cat > /tmp/t.j2 <<'EOF'
Current temperature: {{ states('sensor.outside_temp') }} °C
Lights on: {{ states.light | selectattr('state','eq','on') | list | count }}
EOF
hass-cli template /tmp/t.j2
```

#### Gotchas
- Argument is a **file path**, not a string. To render a string, write it to a temp file first.
- `--local` uses `StrictUndefined` — undefined variables raise.
- Server-side rendering requires the token to have access to `/api/template`.

---

## Cross-cutting gotchas — see `gotchas.md`

For the consolidated list of cross-cutting issues (binary name, mDNS exit codes, supervisor auth bug, `device delete` undefined, `ha root info` shadowed, interactive command pitfalls, etc.), see `gotchas.md`.
