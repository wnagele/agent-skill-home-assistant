# Gotchas — cross-cutting issues and known bugs

Source-derived, with code references. Read this if a command behaves
unexpectedly or you're trying to debug an exit code or empty result.

## Setup & invocation

### 1. Binary is `hass-cli`, not `ha`
`ha` is a **subcommand** (the Supervisor plugin), not the entry point. Always invoke as `hass-cli <group> <subcommand> ...`.

The binary name is set in `pyproject.toml:24`:
`[tool.poetry.scripts] hass-cli = "homeassistant_cli.cli:run"`.

### 2. mDNS discovery exits with code 3 when no HA is found
If `--server` is `auto` (the default) and zeroconf doesn't find exactly one
HA instance on the local network, the CLI exits `sys.exit(3)` (`homeassistant_cli/config.py:resolve_server`).

Fix: always set `HASS_SERVER` explicitly rather than relying on `auto`. In scripts:
```bash
export HASS_SERVER=http://homeassistant.local:8123
export HASS_TOKEN=...
```

### 3. `HASS_TIMEOUT` is not read by the main CLI
Despite the existence of `--timeout`, the env var `HASS_TIMEOUT` is only read
by the autocompletion subprocess (`autocompletion.py`), not by the main CLI.
You must pass `--timeout` on the command line.

### 4. mDNS special case for `HASSIO_TOKEN`
If `HASSIO_TOKEN` is set and `HASS_TOKEN` is **not**, the server defaults to
`http://homeassistant.local:8123` and `HASSIO_TOKEN` is used as the bearer
token. This is the HassOS add-on context. Outside it, ignore `HASSIO_TOKEN`
and set `HASS_SERVER` + `HASS_TOKEN` explicitly.

## Auth

### 5. Token precedence: `HASS_TOKEN` wins over `HASSIO_TOKEN`
`cli.py:_default_token` returns `HASS_TOKEN` if set, otherwise `HASSIO_TOKEN`.

### 6. Supervisor API auth bug — guard on wrong attribute
`remote.py:restapi_supervisor` (around `remote.py:120-121`):
```python
if ctx.token:                                    # ← should be ctx.supervisor_token
    headers["Authorization"] = f"Bearer {ctx.supervisor_token}"
```
If you set `HASS_SUPERVISOR_TOKEN` without also setting `HASS_TOKEN`, the
guard fails and no `Authorization` header is added — the request is sent
unauthenticated (or, in some builds, with the literal string `Bearer None`).

Workaround: **always set both env vars**, even if they have the same value.
On Home Assistant OS they typically do.

### 7. Legacy `--password` vs `--token`
`--password` (or `HASS_PASSWORD`) is for the **legacy API password**
mechanism, sent as `x-ha-access` header. Modern HA instances use long-lived
access tokens via `--token` / `HASS_TOKEN`. Don't mix the two; pick one.

## Entity / state semantics

### 8. Entity IDs are lowercase `<domain>.<object_id>`
`Light.Kitchen` will 404. `light.kitchen` is correct. The CLI does not
enforce casing — it passes the value straight to the REST API, which is
case-sensitive.

### 9. `entity` (registry) vs `state` (live) — they're different surfaces
- `entity list` hits the entity **registry** via WebSocket — has `entity_id`, `name`, `device_id`, `platform`, `area_id`, `disabled_by`, `config_entry_id`. No live state.
- `state list` hits the live **states table** via REST `/api/states` — has `entity_id`, `state`, `attributes`, `last_changed`, `last_updated`. No registry metadata.

`state delete` removes only the **state row**. The entity still exists in the
registry and may re-appear next time the integration polls it. Use
`entity delete` to remove it permanently.

### 10. `service call` requires `<domain>.<service>` with exactly one dot
`service.py:service_call` does `service.split(".")` and exits 1 if
`len(parts) != 2`. `light.turn_on` ✓; `light.turn_on.extra` ✗.

### 11. `--arguments` parsing
`helper.to_attributes` uses `shlex` for splitting on commas, then splits each
pair on `=`. Values like `[a,b,c]` or `{"k":"v"}` are passed through
`ast.literal_eval` and become Python lists/dicts.

Quote values containing commas/spaces with shell quoting:
```bash
hass-cli service call light.turn_on --arguments entity_id=light.kitchen,rgb_color=[255,0,0]
```

## Output formatting

### 12. `--output=ndjson` is a misnomer
Despite the name, `ndjson` does **not** produce newline-delimited JSON per
record. It emits one compact single-line JSON for the entire payload — even
for lists, it's one big array on one line (`helper.py:raw_format_output`).

For true NDJSON:
```bash
hass-cli -o json state list | jq -c '.[]'
```

### 13. Default `--table-format` is `plain`, not `simple`
The README says default is `simple`, but `cli.py:203` sets `default="plain"`.
`plain` produces no separator row between header and data. Use
`--table-format=simple` if you want the conventional `|----|` style.

Other tabulate formats available: `plain`, `simple`, `github`, `grid`,
`fancy_grid`, `pipe`, `orgtbl`, `jira`, `presto`, `psql`, `rst`, `mediawiki`,
`moinmoin`, `youtrack`, `html`, `latex`, `latex_raw`, `latex_booktabs`,
`textile`, `tsv`.

### 14. `--sort-by` operates on the underlying JSON, not the column header
`--sort-by last_changed` works because that's the JSON field name. The
visible column header (`CHANGED`) is display-only — `--sort-by CHANGED` will
not work.

### 15. `auto` output locks in per-command
The first time a command calls `ctx.auto_output(<hint>)`, the format is fixed
for that invocation. If the user passed `-o`, that wins. Otherwise the
command's hint determines `table` (for list-style) or `yaml` (for
mutation/display). You can't override this per-subcommand — set `-o`
explicitly when you need a specific format.

### 16. `--columns` is only honored for `table` output
Passing `--columns` with `-o json` or `-o yaml` has no effect on the
output. If you want filtered JSON, pipe through `jq`.

## Interactive commands — will hang in non-interactive shells

### 17. `state edit` without `--json`/`--attributes`/`NEWSTATE` opens `$EDITOR`
`state.py:state_edit` mode 3 calls `click.edit()` on the current state. In a
non-interactive shell this hangs forever (or fails confusingly). Always pass
one of:
```bash
hass-cli state edit light.kitchen on
hass-cli state edit light.kitchen --attributes brightness=200
hass-cli state edit light.kitchen --json='{"state":"on","attributes":{"brightness":200}}'
```

### 18. `event fire` without `--json` opens `$EDITOR`
Same pattern. Always pass `--json` (or `--json -` for stdin) in scripts:
```bash
hass-cli event fire my_event --json='{"id":42}'
echo '{"id":42}' | hass-cli event fire my_event --json -
```

### 19. `area delete`, `device delete`, `integration delete` prompt without `--confirm`
`click.confirm` prompts for confirmation. Pass `--confirm` to skip:
```bash
hass-cli area delete "Old Shed" --confirm
hass-cli integration delete <ENTRY_ID> --confirm
```

### 20. `event watch` is long-running and streams forever
It opens a WS subscription and prints events as they arrive. Never run it in
a script without wrapping in `timeout`:
```bash
timeout 30 hass-cli event watch deconz_event
```

## Broken / buggy commands

### 21. `device delete` is broken
`device.py:device_delete` calls `api.delete_device(ctx, ...)`, but
`delete_device` is **not defined** in `homeassistant_cli/remote.py`. The
command will raise `AttributeError: module 'homeassistant_cli.remote' has no
attribute 'delete_device'`.

There is no test covering `device delete` (verified in `tests/test_device.py`).
Workaround: use the HA UI, or call the WS API directly:
```bash
hass-cli raw ws config/device_registry/remove --json '{"device_id":"<id>"}'
```

### 22. `ha root info` is shadowed — wrong endpoint
In `ha.py` two functions are both registered with `@root.command("info")`:
- `root_info` (queries `/info`)
- `root_available_updates` (queries `/available_updates`)

The second registration **overwrites** the first. `hass-cli ha root info`
actually invokes `root_available_updates` and queries `/available_updates`.
The `root_info` function is dead code; there's no way to reach it from the
CLI.

If you actually want `/info`:
```bash
hass-cli raw get /info --server <supervisor_base_url> --token <HASS_SUPERVISOR_TOKEN>
```
(but note the supervisor URL derivation strips the port — see below).

### 23. Supervisor URL derivation strips the port
`config.py:set_supervisor_server` derives the supervisor base URL by
stripping `:port` from `ctx.server`. So `--server http://localhost:8123` →
supervisor URL `http://localhost`. This matches the HA OS networking model
where the supervisor listens on port 80 inside the container namespace. If
you're using the Remote API proxy add-on, ensure the URL you pass matches
what the proxy expects.

### 24. `ha <group> update` version comparison varies
- `ha core update`, `ha os update`: use `packaging.version.Version` (semver-aware). Safe.
- `ha ha-cli update`, `ha supervisor update`, `ha multicast update`: use `int(current) == int(latest)`. **Crashes** with `ValueError` on non-integer versions (e.g. `2026.03.3`).

If a `update` subcommand reports `ValueError: invalid literal for int()`,
you're hitting this bug. The state is still consistent (the update is
skipped because the equality check raises before the request is made), so the
system is safe — just don't trust exit codes from these specific updates.

### 25. `raw post` misreports its method as `"GET"`
`raw.py:75`: `_report(ctx, "GET", method, response)`. Cosmetic only — affects
warning messages, not the actual HTTP method used. The POST is correctly
issued.

### 26. `info` plugin defines `cli` twice — `auto_output("table")` never runs
`info.py` defines `cli` as a `@click.group("info")` and then **redefines** `cli`
as a `@cli.command()` with the same name. At module load the second
definition shadows the first, so `mod.cli` returns the command, not the
group. The group's `ctx.auto_output("table")` is never called.

Result: `hass-cli info` falls back to the global `--output` (default `auto` →
yaml via `DEFAULT_DATAOUTPUT`). Pass `-o json`/`-o yaml` explicitly if you
need a specific format.

### 27. `info` token redaction is buggy for short tokens
`info.py:18-24` computes the number of redaction stars as
`len(token) // 8 - 8`. For a 16-char token this gives `-6` stars → empty
string, so the redacted form is just `<first 4><last 4>`. For tokens ≤ 8
chars, output is `***`.

This is only a display issue — the actual token is still sent in the
`Authorization` header.

## Quirks & lesser issues

### 28. `entity assign --match` filters on `name`, not `entity_id`
`entity.py:entity_assign` applies the regex via `re.search` against the
entity's `name` field. Many entity-registry entries have `name=None` (they
use `original_name` instead). `--match "kitchen"` may match nothing even when
you have `light.kitchen` etc. Prefer explicit entity IDs.

### 29. `integration list` filter is case-insensitive; other lists aren't
`integration.py:integration_list` uses `re.IGNORECASE`. `area list`, `device
list`, `entity list`, `state list`, `service list` are case-sensitive. Be
deliberate.

### 30. `config integrations` ≠ `integration list`
- `config integrations` lists loaded HA **components** (integration domains like `light`, `switch`, `frontend`) from `/api/config`.
- `integration list` lists **config entries** (instances, with `entry_id`, `state`, etc.) from `/api/config/config_entries/entry`.

Don't confuse them — they answer different questions.

### 31. `state edit --merge` doesn't fully honor the flag
Per the code comment in `state.py:142` (`# This is not honoring merge!`):
the new attributes are always merged into the existing state's attributes
when `--attributes` is given. The `--merge` flag only controls whether the
**existing** state's attributes are used as the starting dict. In practice,
if you want to **replace** attributes entirely, use `--json` instead.

### 32. `state history` dateparser uses DMY order
`helper.py` configures `dateparser` with `DATE_ORDER=DMY` and
`TIMEZONE=UTC`. Ambiguous dates like `05/06/2024` are parsed as **6 May**.
Use ISO timestamps (`2024-06-05T00:00:00+00:00`) for unambiguous parsing.

### 33. `template`'s argument is a file path, not a string
`template.py:template` uses `click.File()` for the `TEMPLATE` argument. You
cannot pass an inline template string. Write it to a temp file first:
```bash
cat > /tmp/t.j2 <<'EOF'
{{ states('sensor.outside_temp') }} °C
EOF
hass-cli template /tmp/t.j2
```

### 34. `--local` template sandbox is allowlisted for env vars
Only `HASS_SERVER`, `LANG`, `TZ` are exposed via `environ()`. Secret vars
(`HASS_TOKEN`, `HASS_SUPERVISOR_TOKEN`, `HASS_PASSWORD`) are **not**
accessible from `--local` templates. The sandbox also blocks `__globals__`,
`__subclasses__`, `__import__`, `os.system`, `open`, etc. (verified by
`tests/test_template.py:96-165` with explicit payload tests).

### 35. `map` exits with code 2 when entity has no location
`map.py` requires the entity (or HA config) to have `latitude` and
`longitude` attributes. If absent, prints `No exact location info found in
<thing>` and exits 2. Useless in headless scripts.

### 36. `discover` requires optional `netdisco` dependency
If you see `ModuleNotFoundError: No module named 'netdisco'`, the package
isn't installed. `pip install netdisco` to enable. Also: the scan is slow
and the output is not script-friendly.

## Scripting patterns to avoid

### 37. Don't rely on table output for parsing
Table output is for humans. For any programmatic use:
```bash
hass-cli -o json state get light.kitchen | jq -r '.state'
```
Not:
```bash
hass-cli state get light.kitchen | awk 'NR==2 {print $3}'
```
The latter breaks if a value contains whitespace.

### 38. Don't run `event watch` unbounded in scripts
It streams forever. Always wrap:
```bash
timeout 60 hass-cli event watch deconz_event > events.jsonl &
```

### 39. Bulk operations: prefer variadic args over `xargs`
`state toggle`, `state turn_on`, `state turn_off` accept multiple entity IDs
positionally and make a single service call. Prefer:
```bash
hass-cli state turn_on light.kitchen light.living_room light.hallway
```
over:
```bash
echo "light.kitchen light.living_room" | xargs -n1 hass-cli state turn_on  # 3 HTTP calls
```

### 40. For service calls that aren't in the dedicated commands, use `raw`
If the service doesn't have a dedicated wrapper (e.g. `notify.mobile_app`):
```bash
hass-cli service call notify.mobile_app --arguments message="Hello",target="device_1"
# Or raw:
hass-cli raw post /api/services/notify/mobile_app --json='{"message":"Hello"}'
```
