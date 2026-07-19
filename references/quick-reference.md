# Quick reference — common `hass-cli` invocations

For full per-command details see `commands.md`. For traps see `gotchas.md`.

## Setup (once per session)

```bash
export HASS_SERVER=http://homeassistant.local:8123
export HASS_TOKEN=<long-lived access token>
# Optional, for HA OS / supervisor commands:
export HASS_SUPERVISOR_TOKEN=<same-as-HASS_TOKEN on HA OS>

hass-cli info          # sanity check — should print server URL + redacted token
hass-cli config release # HA version
```

## Inspection

```bash
hass-cli -o json config full                                    # full running config
hass-cli -o json state list                                     # every entity state
hass-cli state list "^light\\."                                 # filter by domain
hass-cli -o json state get light.kitchen | jq '.attributes'     # one entity
hass-cli area list                                              # all areas
hass-cli -o json device list                                    # all devices
hass-cli -o json integration list                               # all config entries
hass-cli -o json service list | jq '.[] | "\(.domain).\(.service)"'  # all services
hass-cli -o json system health                                  # health metrics
hass-cli system log                                             # error log (raw)
```

## Controlling entities

```bash
# Prefer service call — triggers automations, respects domain logic
hass-cli service call light.turn_on --arguments entity_id=light.kitchen,brightness=200
hass-cli service call light.turn_off --arguments entity_id=light.kitchen
hass-cli service call switch.toggle --arguments entity_id=switch.fan

# Or use the dedicated helpers (single service call, multiple entities)
hass-cli state turn_on light.kitchen light.living_room
hass-cli state turn_off light.kitchen light.living_room
hass-cli state toggle light.kitchen light.living_room

# Restart HA
hass-cli service call homeassistant.restart
```

## Reading & setting state directly

```bash
hass-cli -o yaml state get light.kitchen
hass-cli state edit light.kitchen on
hass-cli state edit light.kitchen --attributes brightness=200,color_name=blue
hass-cli state edit sensor.custom --json='{"state":"23.5","attributes":{"unit_of_measurement":"°C"}}'
hass-cli state delete sensor.custom           # removes state only, not the entity
```

## Entity registry (full removal / disable / rename)

```bash
hass-cli -o json entity list
hass-cli entity disable light.kitchen
hass-cli entity enable light.kitchen
hass-cli entity rename light.old light.new --name "Kitchen Ceiling"
hass-cli entity delete light.old_light --confirm
```

## Areas

```bash
hass-cli area list
hass-cli area create Kitchen Bedroom "Living Room"
hass-cli area rename "Old Shed" "Garden Shed"
hass-cli area delete "Old Shed" --confirm
```

## Devices

```bash
hass-cli device list
hass-cli device list-by-area Kitchen
hass-cli device assign Kitchen "Cupboard Light"
hass-cli device assign Kitchen --match "Kitchen Light"
hass-cli device rename "Cupboard Light" "Pantry Light"
# ⚠ `device delete` is broken — see gotchas.md
```

## Integrations (config entries)

```bash
hass-cli integration list hue                                     # case-insensitive
hass-cli -o json integration list | jq -r '.[].entry_id'
hass-cli integration info <ENTRY_ID>
hass-cli integration reload <ENTRY_ID>
hass-cli integration disable <ENTRY_ID>
hass-cli integration enable <ENTRY_ID>
hass-cli integration delete <ENTRY_ID> --confirm
hass-cli integration list-loaded
hass-cli integration list-disabled
hass-cli integration list-unloaded
```

## Events

```bash
hass-cli event fire my_event --json='{"id":42}'
echo '{"id":42}' | hass-cli event fire my_event --json -

# Watch (long-running — wrap in timeout)
timeout 30 hass-cli event watch
timeout 60 hass-cli event watch deconz_event
```

## Templates (Jinja2)

```bash
cat > /tmp/t.j2 <<'EOF'
Outside: {{ states('sensor.outside_temp') }} °C
Lights on: {{ states.light | selectattr('state','eq','on') | list | count }}
EOF
hass-cli template /tmp/t.j2                        # server-side (full HA context)
hass-cli template --local /tmp/t.j2                # sandboxed local
hass-cli template /tmp/t.j2 /tmp/data.yaml         # with variables
```

## History

```bash
hass-cli state history --since 1d light.kitchen
hass-cli state history --since 50m light.kitchen binary_sensor.presence_kitchen
hass-cli --sort-by last_changed state history --since 6h light.kitchen
hass-cli -o json state history --since 24h light.kitchen | jq '.[] | {state, last_changed}'
```

## Raw API escape hatch

```bash
hass-cli -o json raw get /api/services
hass-cli raw post /api/services/light/turn_on --json='{"entity_id":"light.kitchen"}'
echo '{"entity_id":"light.kitchen"}' | hass-cli raw post /api/services/light/turn_on --json -

# Raw WebSocket frame
hass-cli raw ws config/area_registry/list
hass-cli raw ws frontend/get_themes --json '{}'
```

## HA OS / Supervisor

```bash
hass-cli ha supervisor info
hass-cli ha supervisor ping
hass-cli ha supervisor update
hass-cli ha supervisor restart
hass-cli ha supervisor logs

hass-cli ha core info
hass-cli ha core update
hass-cli ha core restart
hass-cli ha core logs

hass-cli ha os info
hass-cli ha os update
hass-cli ha host reboot
hass-cli ha host shutdown

hass-cli ha addons all
hass-cli ha store reload
hass-cli ha dns restart
hass-cli ha network info

# Note: `ha root info` is shadowed — queries /available_updates, not /info
```

## Output format tricks

```bash
hass-cli -o json state list | jq -c '.[]'                   # true NDJSON
hass-cli --no-headers --table-format=tsv state list         # TSV
hass-cli --table-format=github state list > table.md       # GitHub markdown table
hass-cli --columns=ENTITY="entity_id,ATTR=attributes[*]" state list light.kitchen
hass-cli --sort-by last_changed state history --since 1d light.kitchen
```

## Common pipelines

```bash
# Find all lights currently on
hass-cli -o json state list "^light\\." | jq -r '.[] | select(.state=="on") | .entity_id'

# Reload every config entry for a domain
hass-cli -o json integration list hue | jq -r '.[].entry_id' \
  | xargs -I{} hass-cli integration reload {}

# Turn off every light in a room (by area) — two-step
AREA_ID=$(hass-cli -o json area list | jq -r '.[] | select(.name=="Kitchen") | .area_id')
hass-cli -o json entity list | jq -r --arg a "$AREA_ID" \
  '.[] | select(.area_id==$a and (.entity_id|startswith("light."))) | .entity_id' \
  | xargs hass-cli state turn_off   # or pass them all positionally

# Confirm a state change took effect
hass-cli service call light.turn_on --arguments entity_id=light.kitchen
hass-cli -o json state get light.kitchen | jq -r '.state'   # → "on"

# Watch for state changes to a specific entity for a minute
timeout 60 hass-cli event watch state_changed \
  | grep --line-buffered light.kitchen
```
