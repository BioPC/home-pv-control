[← README](../README.md) · [Installation](01-installation.md) · [Configuration](02-configuration.md) · [How it works](03-how-it-works.md) · [Troubleshooting](04-troubleshooting.md) · [Inverter compatibility](05-inverter-compatibility.md)

## Configuration

Use **Settings** to configure required sensors, inverter controllers, thresholds and optional battery/EV sources. The Main tab shows operational status, graphs, Daily Control Accuracy and Insights. See [How HPVC works](03-how-it-works.md) for calculation and report semantics.

### Entity configuration

Entity helpers are plain `input_text` fields. Paste the complete Home Assistant entity ID; HPVC reports an invalid or empty field as a configuration error instead of guessing.

#### Grid power sensor

Expected sign convention:

```text
negative = export
positive = import
```

Example: `sensor.p1_meter_power`

#### Market/export price sensor

This sensor is used for PV limiting decisions. It may contain either a raw market price or the true net value of exported electricity.

> **PV limiting price guidance:** Use €0.00/kWh with a net export-price sensor. For a raw market-price sensor, adjust for fees, compensation, and local rules.

#### All-in import price sensor

Used for negative-price protection. At a valid all-in price `<= 0`, HPVC holds every configured inverter at its own minimum. If HBC is selected and **Enable Batteries** and **Force charge at negative price** are both on, HPVC may also force HBC to `Charge` with charge goal `batteries are full`. When the price becomes `> 0`, or either HBC permission is turned off, HPVC restores the original HBC goal and strategy or, for HBC+, verifies the release of its hold and settles any owned goal change. Without HBC permission, negative-price protection remains PV-only. No all-in-price hysteresis is used.

#### Total PV power sensor

Current total PV production in watts.

### PV inverter setup

#### Inverter status and permission

Each PV controller window shows a derived status. No additional Home Assistant status entities or helpers are required. The existing `sensor.hpvc_effective_inverter_runtime` exposes `controller_ui_json` alongside its unchanged runtime map, using the same registry/device-based Enphase/OpenDTU discovery and effective slot assignment. 

Auto-detected OpenDTU/Hoymiles and Enphase slots identify the brand in the dashboard status as **Hoymiles detected** or **Enphase detected** while the internal runtime status remains `Detected`. When an entity/controller is present but its configuration is incomplete, the dashboard preserves that context as **Hoymiles detected but incomplete**, **Enphase detected but incomplete**, or **Detected but incomplete** for manual controllers; the internal runtime status remains `Incomplete`.

| Configuration | Display | HPVC Control |
| --- | --- | --- |
| Valid Number/OpenDTU or complete Enphase DPEL controller | Green **Detected** | Available |
| Valid Action/service configuration | Green **Configured** | Available |
| Detected/present controller with partial or invalid configuration | Amber **Detected but incomplete** (brand-prefixed for auto Hoymiles/Enphase) | Hidden |
| Valid controller with unavailable live states | **Unavailable** | Available; permission preserved |
| Counted but unfilled manual slot | Amber **Not configured** | Hidden |

Status checks include power ranges, units, entity existence, native number ranges, Action/service name syntax and JSON fields, and Enphase enable/mode pairing. Status is configuration and live-state feedback; the normal runtime freshness, validation and write-verification gates still decide whether a command is safe. Action/service readback remains optional: without it, Configured describes the existing command-cache mode and does not claim independent verification. Service execution errors remain subject to runtime safety handling.

This registry-clean package already uses `switch.hpvc_pvN_control`, backed by `input_boolean.hpvc_pvN_control_disabled` (N=1…10). Those names and persistent values are preserved; no `control_enabled` replacements are introduced. An invalid or empty slot makes the existing template switch unavailable, hiding its dashboard row without resetting its saved permission. A valid controller's communication outage does not make this permission switch unavailable.

With Insights enabled, an observed ON→OFF permission transition reports controller exclusion, or monitoring-only mode when every configured controller is excluded. OFF→ON reports the controller's return to control. Unchanged scheduled evaluations produce no repeated permission Insights. Initial observation and controller replacement establish a baseline; changes while Insights is disabled are not replayed when it is enabled. An outage is not a permission change. Switching control off preserves the last limit and does not bypass the existing verified full-output requirements for update, removal or uninstall.

Manual inverter slots require a **Control method** plus their common power limits. Native Enphase DPEL controllers and supported OpenDTU/Hoymiles absolute-Watt limiters are exceptions: HPVC can discover them automatically and assign them to the effective runtime slot map without requiring a placeholder entity.

For manually configured slots:

- **Control method** — `Number entity` for a writable Home Assistant `number.*`, or `Action/service` for an integration action/register-write path.
- **Limit unit** — `Watts` when the control value is power in W, or `Percent` when it uses a 0–100% active-power limit.
- **Full Limit / full power** — normal maximum inverter power in watts. For auto-detected OpenDTU/Hoymiles controllers, HPVC prefers confirmed OpenDTU `max_power`; if unavailable, enter the effective slot's Full Limit manually.
- **Minimum power** — lowest power HPVC may request, always configured in watts. It must be zero or positive and less than or equal to Full power (Min = Max is supported).
- **Limit entity** — required only for `Number entity` control. Action/service fields are described below.

See [Inverter compatibility](05-inverter-compatibility.md) before selecting an entity for an untested inverter brand/integration.

HPVC always calculates plant and inverter targets internally in watts. With **Limit unit = Percent**, only the Home Assistant I/O boundary is converted: `target % = target W / Full power W × 100`. The live percentage state is converted back to watts before allocation, deadband and write-verification logic. This allows percentage-controlled integrations to use the same HPVC control model without changing thresholds or proportional distribution.

The writable number entity is also used as the command-state readback for write verification. In **Number entity** mode, HPVC does not require a separate physical inverter-feedback sensor. If **Limit unit** is missing, unavailable, or not exactly `Watts` or `Percent`, configuration is treated as invalid and inverter writes are blocked rather than silently assuming Watts. For percentage entities, HPVC uses the Home Assistant `number` entity's `step` attribute when available, rounds commands to that supported percentage resolution, and verifies the effective Watt equivalent. 

If an integration does not expose a writable percentage `number` entity directly, use the **Action/service** control method when the integration exposes a stable action/register-write path. A template/bridge number remains an alternative when preferred. A bridge that mirrors its requested value provides command-state confirmation only; it is not independent proof that the physical inverter accepted the underlying service/register write.

A slot-local invalid inverter configuration is excluded from allocation and reported while another valid inverter can continue degraded control. If every configured slot is invalid, control stops with a configuration error. Shared/ambiguous faults such as duplicate physical Number targets remain plant-wide blocking. A percentage entity reporting outside 0–100% is treated as a slot-local invalid configuration.

#### Inverter total and manual slots

Above the **Inverters** +/− control, the settings show one line such as **Total inverters:** _2 auto-detected · 0 manual_. The breakdown comes from the effective runtime slot map, so values mirrored into the visible configuration fields do not reclassify an auto-detected controller as manual. Each controller uses one of the ten shared slots.

Automatic controllers reuse otherwise empty manual slots first, then occupy additional slots. The visible **Inverters** control has a dynamic minimum equal to the number of currently auto-detected controllers and a maximum of ten. With two auto-detected controllers it therefore cannot be reduced below 2; `+` can still increase capacity for additional manual controllers. If auto-detection later falls, the minimum falls with it without deleting existing manual configuration. Switching HPVC Control off changes control permission only and does not remove the controller from this floor or the effective total.

PV navigation and actual-limit rows use the effective runtime total, so the left/right selector cannot expose a slot beyond the real controller count.

#### Duplicate controller assignments

Entering the same Number limit entity in another slot marks the later assignment **Incomplete — Limit entity already assigned to PVN** and hides that slot's control toggle. The original slot keeps its normal detection/availability display. Matching uses normalized entity IDs, not friendly names. Identical service names or shared readback entities alone do not prove that Action/service adapters target the same device.

The original assignment is selected using the limit fields' Home Assistant change timestamps. Equal or missing timestamps fall back to the lowest slot number; timestamps may reset after a Home Assistant restart. No persistent status helper is introduced. The existing runtime safety gate still blocks duplicate physical Number targets until the conflict is removed, even though only the later slot displays the duplicate alert. Clear or replace the duplicated entity to resolve it.

#### Inverter navigation

The Settings dashboard shows one effective controller slot at a time. Manual Number/Action-service slots and supported auto-detected Enphase DPEL/OpenDTU-Hoymiles controllers share the same ten-slot runtime map. For auto-detected controllers HPVC mirrors the active control method, Limit entity and unit into the existing visible configuration fields while keeping the runtime source explicitly auto-detected. Enphase Max power and Min power remain user-owned manual settings. For auto-detected controllers, **Control method, Limit entity and Limit unit are read-only**. For **Enphase**, **Max power and Min power are always editable/manual** and must describe the actual installation range; HPVC never treats the DPEL Number entity min/max as rated power. 

For **OpenDTU/Hoymiles**, Max power is read-only when HPVC has a trusted API/cached maximum and otherwise remains editable/required; Min power remains editable. Manual Number controllers keep the normal editable fields. The dashboard navigation follows `sensor.hpvc_effective_inverter_runtime`, wraps at the first/last effective slot, and uses `input_select.hpvc_selected_inverter`; it does not change runtime allocation. If the effective count shrinks below the selected PV, `automation.hpvc_keep_selected_inverter_in_range` clamps the selection to the highest remaining slot.

### Control relationships

HPVC requires:

- `Export Start < Target Export < Import Restore`
- `Export Start` range: `-5000 to 0 W`
- `Target Export` range: `-5000 to +500 W`
- `Import Restore >= 0 W`

Invalid combinations block inverter writes. Home Assistant and Node-RED also enforce the declared numeric helper ranges, so an out-of-range restored or injected helper state is treated as invalid even if it bypasses the normal dashboard control. A gap of roughly `75–100 W` between Export Start and Target Export is a practical starting point for smooth control.

#### Min PV for control

Blocks new export-limiting actions when measured PV production is already low. It does not block Import Restore or HBC battery charge priority.

#### Cooldown

Minimum time between inverter writes **and the normal scheduled HPVC evaluation cadence**. The allowed range is **2–60 seconds** in 1-second steps. The shipped and Restore Defaults value is **10 seconds**. Values below **5 seconds** are advanced / own-risk settings and are highlighted by the dashboard warning. Startup, settings and independent safety/recovery triggers can still evaluate immediately; the External Release safety scheduler remains independent of this cadence.

#### Deadband

Minimum requested combined plant-power change before HPVC writes a new target. Once the total change reaches the deadband, proportional per-inverter shares may be smaller than the deadband and are still retained.

### Shipped defaults

These values are safe starting points, not universal recommendations. Review them for your inverter, sensor definitions, electricity contract, and local rules.

| Setting | Shipped default |
|---|---:|
| Home PV Control Enabled | Off until setup is complete |
| Notifications | On |
| Enable Insights | Off |
| Enable Batteries / Battery PV Release | Off |
| Battery integration | Disabled |
| EV integration | Disabled |
| Enable EV ECO | Off |
| Force charge at negative price | On by default; effective only when HBC integration is enabled |
| Number of PV Inverters | 0 |
| PV limiting price | `0.00 €/kWh` (configurable `-1.00` to `+1.00 €/kWh`) |
| PV price exit hysteresis | `0.02 €/kWh` |
| Export start | `-150 W` |
| Target export | `0 W` |
| Import restore | `150 W` |
| Min PV for control | `100 W` |
| Night restore PV threshold | `10 W` |
| Cooldown | `10 s` |
| Deadband | `25 W` |
| PV1–PV10 full limit | `0 W` until configured |
| PV1–PV10 limit unit | `Watts` |
| PV1–PV10 minimum limit | `0 W` until configured |

When no manual inverter capacity is configured and no Enphase/OpenDTU controller is auto-detected, **Inverters** is `0`. Settings hides the PV slot configuration and keeps the normal **Inverters** counter row visible at `0`; the minus button is unavailable at the current minimum and `+` creates a manual slot. The Main tab shows **No PV inverters available**. Zero is a supported setup state, but HPVC requires at least one usable inverter to operate, so the existing required-input safety automation keeps the master control OFF. Monitoring/dashboard diagnostics can still be viewed. Auto-detection raises the effective inverter count automatically; pressing `+` creates a manual slot.

Night Restore enters after 120 continuous seconds at or below the configured threshold. It exits only after valid PV remains above `max(25 W, threshold + 15 W)` for 30 seconds. See [How it works](03-how-it-works.md#restore-and-recovery) for restart and offline-telemetry behavior.

HPVC uses HBC's own strategy selector rather than separate HPVC strategy helpers. **Enable Batteries** is the master permission. If it is turned off during an active negative-price override, HPVC performs only the confirmed restore sequence and then stops HBC writes. PV-minimum protection at negative prices remains independent, so HBC-disabled operation stays safe and PV-only.

#### Enable Insights

`input_boolean.hpvc_insights_enabled` controls optional analytics and reporting work. It defaults to **Off**. When turned **Off**, HPVC hides the 10-Insights dashboard section and report controls and stops optional Insight/history/report background processing and non-essential diagnostic aggregation. Daily Control Accuracy and all core PV-control, HBC, safety, notification, update/recovery, and essential persistence paths continue to run.

### Restore defaults

The **Restore defaults** tile reapplies shipped configurable values after confirmation. It preserves:

- configured sensor entity IDs;
- active inverter count;
- all per-inverter control-path settings, including Control method, Limit entity, Limit unit, Maximum/Minimum power, Action/service, Value field, fixed/target JSON, Action Step, Refresh interval, pre/post actions, and readback entity;
- the current HBC Strategy Control on/off state.

It resets **Force charge at negative price** to its shipped default of **On**. The setting is also seeded **On** once on a fresh install or when first introduced by an upgrade. After that, a manual Off choice survives normal restarts and reloads. This does not grant HBC control by itself; **Enable Batteries** remains the master permission and is preserved.

It does not populate installation-specific sensor or inverter entities. Verify all entities, maximum and minimum powers, inverter count, and optional HBC strategy entity afterward.

### Inverter control method

Each inverter has its own **Control method**.

#### OpenDTU / Hoymiles auto-detection

Enable **Home Assistant MQTT Auto Discovery** in OpenDTU. HPVC selects the writable non-persistent absolute Watt limit, associates it with the correct MQTT/OpenDTU device and counts each inverter as one controller. A manual slot is reused if it refers to the same controller.

- HPVC refreshes registry discovery every 60 seconds; renamed entities remain supported when original registry metadata is available.
- **Full Limit:** OpenDTU `/api/limit/status` `max_power` → confirmed cached API value → manually configured Full Limit. The Home Assistant Number `max` is never treated as rated power. Read-only API access uses the device configuration URL; authentication or API failure falls back to cache/manual settings.
- If no trusted rating is available, the controller shows **Detected — Full Limit required**. Enter the actual rated power. Min power remains editable.
- Relative and persistent limits are not automatically selected. Maintenance uses the same rated-power precedence.

See [OpenDTU compatibility](05-inverter-compatibility.md#opendtu--hoymiles-auto-detection) for fallback identity and deduplication rules.

#### Enphase DPEL auto-detection

Enphase Envoy Installer **0.10.2+** exposes the required DPEL triplet: `number.envoy_*_dpel_limit`, `switch.envoy_*_dpel_enabled` and `select.envoy_*_dpel_mode`. HPVC detects it automatically; no placeholder or special control method is required.

- Each Envoy counts as one controller, irrespective of how many microinverters it manages. Existing matching manual slots are reused and normalized to native Watts.
- Enter actual **Max power** and **Min power** manually. The DPEL Number limits describe the command range, not rated power.
- DPEL must already be enabled and in **Production** mode. HPVC never enables DPEL or switches modes, including when restoring output. An authorized operator must review any existing Export policy and stale production cap before changing modes.
- Control method, Limit entity and Limit unit are read-only for auto-detected controllers. Allow up to 60 seconds after deploying/reloading for registry discovery. Review slot assignments and permission toggles after adding/removing devices.

The [Enphase adapter](03-how-it-works.md#enphase-dpel-controller-adapter) describes registry role matching, freshness and maintenance pairing. See [Enphase compatibility](05-inverter-compatibility.md#enphase-dpel-auto-detection) and [operator-mode safety](05-inverter-compatibility.md#enphase-dpel-stale-cap-and-operator-mode-safety).

#### Per-controller HPVC Control

Each slot has an **HPVC Control** switch (`switch.hpvc_pv1_control` through `switch.hpvc_pv10_control`) in its dashboard settings. It defaults to On and persists across restarts using an inverse disabled helper. Off excludes that slot from HPVC allocation and stops new limit, DPEL readiness checks and automatic restore commands. It does not turn off solar production or change the DPEL enable switch, and it leaves the last physical limit in place. A service call already sent must finish; remaining queued steps are cancelled. Re-enable the slot to resume control. If every slot is off, no inverter commands are sent.

For restoration, leave HPVC Control on and disable the main HPVC switch first; wait for full-output confirmation before opting out. Maintenance still checks every configured/discovered controller, including opted-out slots, and blocks removal/update if full output cannot be verified. The ten-slot cap and manual/auto slot deduplication apply before opt-out, so switching off a slot does not move another controller into it.

#### Number entity

Use this for integrations that expose a writable Home Assistant `number.*` active-power limit. This is the existing HPVC path and remains the default. Configure **Limit entity**, **Limit unit**, **Max power**, and **Min power**.

#### Percentage step handling

For `Limit unit: Percent`, HPVC quantizes the requested Watt target to the writable `number.*` entity's advertised percentage `step` before deciding whether a write is required. The configured minimum remains a hard Watt floor: if nearest-step rounding would fall below it, HPVC uses the first supported percentage at or above the minimum.

#### Action/service

Use this when the integration exposes a Home Assistant action/service or register-write action instead of a writable limit number. Configure:

- **Action/service** — `domain.service`, for example an integration-specific write action.
- **Value field** — the field inside the service data that receives HPVC's dynamic target (default `value`; dotted paths are supported).
- **Fixed data JSON** — constant service data such as hub, device, register or address.
- **Target JSON** — optional Home Assistant target object for the main action, such as an `entity_id`.
- **Action step** — command resolution in the selected Limit unit. Leave it at `0` unless the integration documents a required resolution; `0` uses HPVC's default step of `1` in the selected unit. In **Percent** mode, a positive Action step must be `≤ 100`. In **Watts** mode, it must be `≤ Maximum power` for that inverter. The dashboard keeps the compact `Action step (0=auto)` label for mobile; the unit-specific limits are documented here, and HPVC marks the configuration invalid instead of silently clamping an out-of-range value. Examples: `100` W, `0.1%`, or `1%`. HPVC quantizes the effective target before change detection so representable commands are not repeatedly resent.
- **Refresh seconds** — optional command heartbeat interval. Leave it at `0` unless the integration requires periodic re-sending; `0` disables periodic refresh. Valid helper range is `0–3600 s`. When due, the refresh bypasses the stable-input skip and is sent on the next HPVC timer cycle (normally within about 10 seconds of the configured interval).
- **Pre-actions JSON** — optional calls executed sequentially before the main write. The next step starts only after the previous Home Assistant action completes successfully.
- **Post-actions JSON** — optional calls executed sequentially after the main write. Any action failure stops the remaining sequence.
- **Readback entity** — optional numeric entity used to verify and track the applied command during normal control. A valid numeric readback is required for automatic **Smart Update** and **Full uninstall** safe-limit verification in Action/service mode.
- **Limit unit** — still `Watts` or `Percent`; all HPVC control calculations remain in Watts.

Pre/post JSON is an array of objects with `action`, and optional `data` and `target`. Values can use the tokens `{{value}}`, `{{target_watts}}`, `{{desired_watts}}`, `{{percent}}`, `{{maximum_watts}}`, `{{minimum_watts}}`, and `{{slot}}`.

Example shape:

```json
[{"action":"switch.turn_on","target":{"entity_id":"switch.example_power_control"}}]
```

> **Maintenance safety:** Action/service adapters may run normal HPVC control without a readback, but automatic **Smart Update**, **Remove HPVC flows**, and **Full uninstall** require a valid numeric readback so HPVC can prove that the inverter has returned to its configured full limit before replacing or removing its configuration. The Maintenance dashboard now flags this before the action as **Maintenance verification unavailable**. If no usable readback is configured, those maintenance workflows stop safely and report the affected inverter instead of continuing destructively.

The optional readback entity must report the applied limit in the **same unit selected by Limit unit**. If an integration reports command output in a different unit, normalize it with a template sensor or leave readback empty; otherwise HPVC verification would compare incompatible units. Pre-actions, the main action and post-actions are executed sequentially and stop on the first failed Home Assistant action. 

PVC does not insert an inter-step delay; if an integration requires a timed pause, wrap that device-specific sequence in a Home Assistant script and call the script from the adapter. Advanced JSON helpers are Home Assistant `input_text` states and therefore have a 255-character limit; use a script for larger payloads or sequences.

The adapter settings are normal Home Assistant helpers and persist across restarts. For Action/service adapters, a real numeric readback is also what allows the Daily Control Accuracy physical-event detector to attribute inverter-limit movement. Without readback, the headline accuracy and target-tracking metrics still run, but physical cause attribution is intentionally withheld rather than inferred from the command cache. If no readback entity is configured, HPVC uses the last commanded Watt value as runtime command state. 

After a fresh Node-RED context start (or after changing a slot from Number entity to Action/service), HPVC performs one initial synchronization write with the currently calculated target before relying on that command-state cache. If there is no readback, that synchronization write may replace a limit that was applied externally while HPVC was offline; if the current HPVC target is full power, it may intentionally restore full power. Configure a real readback where available, or keep HPVC disabled until the desired startup target is known. This is **not physical inverter verification**. Use a real readback entity whenever the integration provides one.

> **Upgrade note — sensor → binary_sensor migration:** HPVC uses the corrected helper domains (`hpvc_show_inverter_slot_2`…`_10`, inverter limit-range warnings and the export-threshold warning) from `sensor.*` to `binary_sensor.*`. If an earlier installed package created the old `sensor.*` registry entries, Home Assistant may leave those old entities orphaned. They can be removed from the entity registry after confirming the new `binary_sensor.*` entities are present.

### Battery configuration

| Source | Coordination |
|---|---|
| Disabled | Standalone PV control |
| HBC / HBC+ | Native Charge Priority and optional negative-price charging |
| OmniBattery | Native battery demand and taper-aware PV release |
| Universal / Manual | Up to six independently configured batteries |

Battery coordination is optional. Select Disabled, HBC / HBC+, OmniBattery or Universal / Manual in **Optional Battery Setup**. **Enable Batteries** is permission for active PV-release coordination, not a switch for the external controller. Refer to [Automatic integration handover](#automatic-integration-handover) before switching sources.

<a name="hbc-integration"></a>
#### HBC / HBC+ integration

HPVC checks HBC+ v1.4 or compatible 1.x package and flow versions, heartbeat, native MQTT health availability, duplicate tabs and maintenance state. Optional Battery Setup shows the reason for a failed check. A manual HBC+ strategy change overrides active holds. Dashboard and report Insights show hold changes in purple, faults in red and confirmed HBC+ recoveries in green.

HBC+ may repeat the same health message while the controller runs normally. If Home Assistant’s last health report is older than 150 seconds, HPVC also requires a valid `sensor.hbc_last_run` received in the last 150 seconds. Keep the native HBC+ MQTT expiry enabled. An expired or unavailable health sensor, an error state or a stale heartbeat still blocks coordination.

**HBC+ v1.4 compatibility:** Select the shared **HBC / HBC+** battery option for either original HBC or [HBC+ v1.4.0](https://github.com/CodeRubbere/HASS-HBC-Plus/releases/tag/v1.4.0). HPVC detects HBC+ automatically, shares the original HBC battery telemetry, graphs and Insights, and reports the detected controller and arbiter readiness. HBC+ requires verified health, matching supported version (v1.4.0 is the documented compatibility baseline; later compatible 1.x versions are not live-certified), no duplicate HBC+ tabs, no update/restore in progress and a live heartbeat. Only install one active HBC-family controller; do not run the old HBC and HBC+ flows together. No additional HBC+-specific HPVC entities are required. If the previous HBC selection is restored as Disabled after updating, explicitly select HBC / HBC+ and enable Batteries only after readiness is verified.

For HBC+, negative-price charging uses the native strategy arbiter, not direct strategy writes. See [HBC+ native strategy arbitration](03-how-it-works.md#hbc-native-strategy-arbitration) for acknowledged holds and safe release.

The dashboard exposes HBC's native strategy selector and reads `input_text.house_battery_strategy_active_sub_strategy` as the executing sub-strategy. **Enable Batteries** is the permission for active battery coordination with the selected provider. With HBC selected, it permits Charge Priority and the optional HPVC HBC strategy override; passive telemetry remains available. During normal operation HPVC does not select or force HBC's main strategy (including `Dynamic`); the only automatic strategy intervention is the optional negative-price charging override, which preserves and restores the previous strategy for original HBC, or requests and releases a native HBC+ hold. `Charge` and `Charge PV` are the only executing sub-strategies that activate HPVC Charge Priority. Other valid HBC execution states such as `Self-consumption` remain valid status values and do not activate Charge Priority.

#### HBC battery charge priority

When HBC is enabled and its active sub-strategy is `Charge` or `Charge PV`, that executing sub-strategy is the start signal for Charge Priority. If at least one usable battery has known useful headroom, HPVC suspends normal price-based PV limiting and releases PV in bounded steps; it does not wait for the battery-power sensor to show charging first. From 90% to 100%, HPVC uses controlled taper-aware increases and learns each battery's accepted power separately in five SOC bands (90–92, 92–94, 94–96, 96–98, and 98–100%).

##### Exact battery entity names

These battery entities and `input_number.house_battery_count` are **not created or owned by HPVC**. They must already be provided by HBC and the configured battery integration, and they are required only when HBC control / Charge Priority is used. Standalone HPVC operation does not require them.

For each configured battery `N`, HPVC expects:

- `sensor.marstek_mN_ac_power`
- `sensor.marstek_mN_battery_state_of_charge`
- `number.marstek_mN_max_charge_power`
- `select.marstek_mN_rs485_control_mode`

Set the battery count with `input_number.house_battery_count` (0–6, whole numbers only). Each battery is evaluated independently; invalid, full, maximum-power, or RS485-disabled batteries are excluded without blocking healthy batteries. When available, HPVC also validates HBC's prioritized-battery setting and follows that priority order. A last known positive maximum charge power may bridge a genuinely unavailable helper for up to 30 minutes, but malformed, zero, or negative live values are never replaced by memory.

##### Charge Priority states and state entity

The report and Insights use these presentation states:

- **Off** — Charge Priority is not applicable, disabled, outside the normal PV-limiting price zone, or no eligible charging request is active. A battery can be excluded for being full, unavailable, RS485-disabled, or otherwise ineligible.
- **Requested** — HBC requests Charge/Charge PV, but usable-battery eligibility is unresolved because required battery telemetry is unavailable or uncertain.
- **Waiting** — HBC requests `Charge` or `Charge PV` and usable headroom exists, but measured charging is not yet confirmed or no usable PV increase can currently be applied.
- **Active** — HPVC is preserving or releasing PV for confirmed battery charging headroom.

Charge Priority can remain **Active** while charging is still confirmed even after usable battery headroom reaches zero. In that condition HPVC no longer suppresses normal export limiting, so ordinary PV control resumes while the batteries continue charging at their current ceiling.

`binary_sensor.hpvc_charge_priority_active` is on only while HPVC has confirmed the **Active** state. It can be used in dashboards and history graphs. While Charge Priority has usable charging headroom and persistent-export fallback is inactive, new export-based PV reductions are blocked; persistent-export fallback can lift this suppression even while the state remains Active, although `binary_sensor.hpvc_pv_limited` may remain on temporarily while previously reduced limits are being raised.

##### Negative all-in-price override

PV-minimum protection does **not** require HBC. At a valid all-in price `<= 0`, HPVC holds each inverter at its configured minimum and releases the PV-only lock when the price becomes valid and `> 0`.

HBC+ uses a renewable 30-minute strategy hold. HPVC restores a charge goal only after dispatch, successful service completion and readback establish ownership. If the goal is unavailable or the first restore fails, HPVC requests release of its hold separately. Pending recovery still blocks provider handover, update and uninstall. For an orphan hold, confirm the charge goal and check that the live strategy matches the arbiter’s winning hold or base before acknowledging the fault. A matching native Charge strategy is valid.

With original HBC, when **Enable Batteries** and **Force charge at negative price** are both on and both native selectors exist, HPVC additionally:

1. saves the current HBC strategy and charge goal;
2. confirms strategy `Charge`;
3. confirms charge goal `batteries are full`;
4. restores the saved charge goal and then the saved strategy on exit.

The restore sequence also starts if either HBC permission is turned off. The override is persisted in `/config/hpvc-data/runtime-history.json` so a restart cannot lose the original values. If an entry or restore phase remains unconfirmed for five minutes, `input_boolean.hpvc_negative_override_fault` and a persistent notification identify the stuck phase.

<a name="omnibattery-21-setup-v200"></a>
#### OmniBattery 2.1 setup

1. Install and configure OmniBattery 2.1.0 separately. HPVC does not install or control it.
2. Select **OmniBattery** in Optional Battery Setup for native battery coordination. Stop competing battery controllers, verify readiness, then turn on **Enable Batteries** in Master Control. If using OmniBattery for EV only, keep the intended independent battery source.
3. For OmniBattery native EV ECO, select OmniBattery as the EV integration, enable native charger control, choose Solar or Solar + minimum, and configure HPVC's EV1 minimum and maximum charging watts. The native charger keeps control of current. Use the actual configured charger limits, not assumed phase counts. Enable HPVC EV ECO only once source switching and telemetry are ready. For a native EV-only installation, choose Disabled under Optional Battery Setup and leave Enable Batteries off. With an independent HBC battery fleet select HBC instead. OmniBattery's verified system/charger registry topology must contain no battery-device or battery-role entries before a missing fleet is classified as inactive; a disconnected battery is not a zero-battery installation.
4. Choose EV First or Battery First. OmniBattery's battery-first native priority cannot be overridden by HPVC EV First. Monitor-only chargers, faults, disconnected or stale sources and non-solar modes do not request exceptional EV release.
5. The snapshot recognizes standard new `omnibattery_` and legacy `marstek_venus_system_` entity IDs belonging to the OmniBattery integration. Automatic registry discovery is normally sufficient; the manual JSON entity map is hidden from the normal dashboard. For unusual renamed sources or an optional AC meter, edit the existing input_text.hpvc_omnibattery_mapping helper using Home Assistant Developer Tools → Actions (input_text.set_value). Example: `{"soc":"sensor.my_omni_soc"}`. Supported battery roles: `status`, `active`, `charge`, `discharge`, `soc`, `curtail`, `predictive`, `solar_to_battery`, `grid_to_battery`. EV roles: `ev_status`, `ev_power`, `ev_plugged`, `ev_online`, `ev_fault`. All native roles must be registry-owned and the EV entities must belong to the same charger device. Charger discovery uses native attributes and device classes rather than English display names. An optional exception is the **ac** role, which may point to a separately verified whole-fleet grid-side AC power sensor (W or kW, positive discharge and negative charge). The map is limited to 255 characters; prefer standard IDs where possible. Ambiguous automatic matches are not used.
6. Verify native battery power (W), aggregate SOC and status, native EV mode and charger power. Native battery release is conservative: measured request minus actual charge power, at most 100 W per step, only for a healthy fully automatic fleet. A verified balanced, unblocked automatic fleet below 95% SOC can receive a bounded 100 W discovery step when positive price, PV, grid, cooldown and ownership gates allow it, followed by a 60-second observation and at least 180 seconds between probes. A missing/stale/blocked or mixed fleet does not earn extra battery PV release. The native curtailment decision, where present, gates exceptional releases; normal HPVC regulation remains authoritative. No off-grid battery/charger control is added. OmniBattery system power is its native aggregate (battery-bus values on hybrid/DC-coupled systems); only existing AC PV inverter control is covered by this release. Native battery-bus measurements are not used to reconstruct AC household demand or physical accuracy; an explicitly mapped, fresh signed whole-fleet AC meter is required for those battery-dependent metrics. Without it, native EV release uses a bounded site net-load estimate rather than claiming household attribution.

Native EV discovery is bounded and does not guarantee solar-only charging. Set the minimum to the actual vehicle/phase startup requirement. See [Native OmniBattery EV discovery](03-how-it-works.md#native-omnibattery-ev-discovery) for timings and margins.

The Main tab shows the selected battery provider when **Enable Batteries** is on. OmniBattery uses a live entities card with fleet count, operating status, SOC, charging/discharging power and individual names, SOC and power (up to six displayed directly; larger native fleets use a conditional list). Taper appears in Insights and reports, not the live card. The Batteries badge shows count, not watts; unavailable counts are hidden. See [Dashboard monitoring](03-how-it-works.md#dashboard-monitoring-and-price-intervals) for price chart semantics.

Reports follow the selected battery provider even with Enable Batteries off (monitoring only). Disabled hides its battery section. Verified individual telemetry and native cutoffs are used; unknown configured limits are not invented. Actual ownership conflicts remain visible.

OmniBattery taper coordination uses the integration’s existing **100% Charge Voltage Taper** control; HPVC never writes it. Insights and advanced report diagnostics display the native automatic-battery taper status; the live-status card omits taper details. When active or not verified, extra battery PV release and discovery are withheld until the next verified eligible evaluation. This does not disable normal limiting/restoration. Under Battery First, verified active taper with zero measured charging no longer reserves additional EV-blocking demand; actual taper charging and unverified evidence retain protection. If the taper is explicitly disabled by OmniBattery it is shown as Disabled, not as a fault.

Both optional setup cards use blue for intentionally unconfigured selections or pending validation, green for a validated configuration even if its Master Control switch is off, and amber for actual source, configuration or ownership problems. A green configured alert does not mean that coordination is switched on.

See [Insights](03-how-it-works.md#canonical-insights-classification) for provider-scoped events and recovery rules.

Both source selectors place Disabled first, then alphabetically ordered providers. Enable Batteries preserves its restored preference across temporary startup/reload readiness gaps. A direct invalid ON attempt is rejected after a one-second recheck, resets the switch and displays a five-second warning. Disabled background enforcement waits two seconds; invalid readiness persisting for 120 seconds turns coordination off. For a previously enabled source, see [automatic integration recovery](#automatic-integration-recovery). Normal taper, price and charge-blocking conditions do not themselves invalidate setup. Details: [switch troubleshooting](04-troubleshooting.md#enable-batteries-switches-off). Existing helper IDs are retained.

<a name="universal--manual-batteries-v200"></a>
#### Universal / Manual batteries

Select **Universal / Manual** in Optional Battery Setup, expand **Show manual configuration** and select 1–6 batteries. Paste the entity IDs into each battery's helpers. HPVC observes the external battery controller; it never sends battery commands. Configure each battery independently, not both a fleet aggregate and its individual members.

| Setting | Required values |
| --- | --- |
| Battery name | Optional display name; defaults to Battery 1–6. The numbered setup heading is hidden for a single battery. |
| Actual AC power entity | Sensor/number reporting signed W or kW (not energy in kWh) |
| Battery SOC entity | Sensor/number reporting percent |
| Charging power convention | **Negative when charging** (default), or **Positive when charging** |
| Demand detection | **Charging status / strategy entity** or **Automatic power detection** |
| Charging demand entity and values | For strategy detection, enter the entity ID and comma-separated active states (e.g. Charge, Charge PV or on). Hidden for automatic detection. |
| Maximum charging power | Positive watts, or an entity with W/kW unit |
| Charging target SOC | Target percent, e.g. 100, or an entity with % unit |
| Optional available charging power | Effective charging-power ceiling (W/kW), useful when the BMS derates |
| Optional availability / native taper entity | Boolean state, on/true = available or taper active; off/false = unavailable or taper inactive |

For automatic detection, use power and SOC sensors from the same Home Assistant device when possible. A recent SOC report can confirm an unchanged 0 W reading. This only establishes idle status.

Automatic detection requests release only after at least 50 W measured charging; it cannot start a charge from idle. Strategy detection can request release before charging begins. Both use a measured headroom budget, native/near-target taper protection, and existing price, grid, inverter bounds, write verification and cooldown gates. Power and optional available charging power must be reported within 120 s; SOC and dynamic demand/availability/taper status within 7200 s. HA input helpers used as configuration are exempt from the periodic status-report requirement. Invalid, duplicate or stale required telemetry blocks extra PV release (ordinary PV control remains available). The optional taper flag withholds extra release while active; near the charging target or at 90% SOC, HPVC counts at most 25 W of headroom per already-charging battery per step, subject to the 100 W fleet cap. No battery schedule or price intervals are inferred from unknown data.

Stop other active HBC/OmniBattery battery managers or select the correct native provider first. HPVC detects their known authority states and refuses competing or unverified control. For other vendors the user must ensure external battery controller ownership. Enable Batteries only after the setup status is ready. A change of provider uses the existing pause, drain, validate and resume handover. Manual configuration is restored by HA helpers after restart.

### EV ECO setup and solar priority

EVCC and EV-Control Pro support up to two loadpoints/cars respectively; Universal / Manual supports up to two chargers, and OmniBattery supports one native charger.

Since v2.0.0, the optional EV source selector uses **Disabled** instead of the former **None** option, matching the battery source selector. Disabled turns EV ECO off, releases any HESC lease and retains the saved adapter mappings. Select a valid provider before enabling EV ECO.

In **Control States** and the six-hour history, **Battery PV Release** is the display name for the existing HBC charge-priority active indicator (`binary_sensor.hpvc_charge_priority_active`). **EV ECO PV Release** is a separate indicator. Both can be on during simultaneous eligible battery/EV PV-release activity; the EV first / Battery first selection still governs competing release requests. The entity IDs are unchanged.

EV ECO is an **optional** addition to HPVC. Start with **Enable EV ECO OFF** and configure the selected **Data / coordination source** before enabling it. The supported choices are **EVCC**, **EV-Control Pro (HESC)**, **OmniBattery**, and **Universal / Manual**; Disabled is the off option. You can select a different source while EV ECO is ON; HPVC first pauses coordination, verifies the previous release has settled, validates the destination and restores ON only if successful. An OFF preference stays OFF. Saved Manual mappings are retained where supported. Selecting a source does not instruct a charger to start.

| Source | Required evidence | EV charging authority |
|---|---|---|
| EVCC | Ready EVCC integration or read-only add-on/API snapshot with correct EV1/EV2 loadpoint and fresh mode/connection/power | EVCC |
| EV-Control Pro (HESC) | Full-PV verified handshake or independent adaptive solar telemetry | EV-Control Pro |
| OmniBattery | Verified native charger control, solar mode, connection and measured power | OmniBattery |
| Universal / Manual | Mapped ECO mode, actual W/kW charging-power sensor, and reliable connection/charging-status evidence | Charger or external ECO manager |

#### EVCC

Select EVCC and verify the selected one or two loadpoints, current mode, car connection and fresh actual charging power. Native integration or read-only add-on/API evidence must be ready. EVCC remains responsible for charger current and phase behavior.

HPVC checks the Home Assistant EVCC registry for both `evcc_intg` and `evcc`. A custom installation name is supported when the loadpoint entities share a common stem. For example, `select.garage_car_mode`, `binary_sensor.garage_car_connected` and `sensor.garage_car_charge_power` must belong to the same loadpoint. Set **EV chargers** to match the number of loadpoints. With two loadpoints, verify EV1 and EV2 in alphabetical order of their mode entity IDs.

For **Smart** or **Min+PV**, enable **Allow PV discovery in minpv / Smart mode** only if you accept that EVCC may also use grid energy. The option starts off after a Home Assistant restart. **Off** and **Now** do not qualify for solar release.

#### EV-Control Pro (HESC)

Selecting this provider displays a PV release mode selector below the source selector. Full PV release is the default for existing configurations. 

**Full PV release:** Turn Use HPVC on in EV-Control Pro and use its full-output acknowledgement workflow. HPVC confirms inverter limits before acknowledging; partial availability is not a full ACK.

**Adaptive mode** requires **Use HPVC** off, **EV-Control Pro enabled** on, **Shadow mode** off and **Charge on sun** on. Enable control for one or two cars.

For each controlled car, the charger mode must match a configured ECO value. If you also configured a solar switch in EV-Control Pro, it must be on. Without a solar switch, the mode alone determines solar eligibility. HPVC checks these readings against HESC’s solar status. Missing or contradictory readings block adaptive release.

An unchanged 0 W reading can remain valid for Adaptive startup when HESC has recently confirmed valid inputs, connection and solar mode for that car. Active charging still needs fresh power data.

**Automatic power bounds:** HPVC reads HESC’s charger-scoped forecast start threshold (W) for adaptive PV discovery when a single charger or equal thresholds across a verified two-charger topology make attribution unambiguous. It reads each car’s fresh Charging power for the plan sensor (W/kW) as the estimated maximum, capped by verified installer current settings (conservative three-phase ceiling; the lower ceiling if attribution is ambiguous). HESC’s start threshold is not a physical minimum current and is not retained as a floor during measured tracking. 

**Manual fallback:** Only missing or ambiguous bounds show the existing manual HPVC inputs (EV1 is shared with OmniBattery); compare fallback values against the actual charger configuration. Different thresholds for two chargers cannot be attributed from HESC 5.1.0’s public entity data, so configure those start limits manually. If native charger settings or a planning sensor are present, Adaptive requires a verified installer ceiling. Missing, invalid or mismatched installer data blocks release, as does disagreement between raw connection or solar mode and HESC diagnostics. Legacy setups without native bounds can still use manual limits. Neither HESC settings nor charger current are changed. 

**Two-car operation:** EV slots are discovered from native car devices in sorted car-control entity ID order. HPVC checks each connected charger, native solar mode and fresh actual power. Only one eligible connected ECO car may own adaptive release at a time; ambiguous simultaneous ECO demand or another controlled car drawing more than 100 W blocks exceptional release. 

**Mode switching:** Switch modes with EV ECO paused; changing modes automatically turns it off, so re-enable it after verifying the settings. HPVC never changes EV-Control Pro settings or charging current. Verify Adaptive on your actual charger and inverter before relying on it. Configure the charger in EV-Control Pro; no manual charger mapping is required. Its full-PV acknowledgement is never asserted for an adaptive partial limit. The legacy spelling remains accepted internally during migration; only EV-Control Pro (HESC) is selectable. If an old saved HESC selection falls back to Disabled during upgrade, reselect EV-Control Pro (HESC) and enable EV ECO only after verifying readiness. Internal HESC entity IDs are unchanged.

#### OmniBattery EV ECO

Select OmniBattery for the EV source, enable its native charger control and choose an eligible solar mode. Configure the EV1 minimum and maximum charging watts in Advanced configuration using the actual charger operating range. One native charger is supported. See [OmniBattery 2.1 setup](#omnibattery-21-setup) for ownership and EV-only setups.

#### Universal / Manual EV ECO

**EV1/EV2:** Configure the available charger count and verify each charger's states. For Manual, the optional **Charging status entity** uses user-defined **Connected**, **Charging**, and **Waiting for solar** values (use comma-separated states in **Connected value (comma separated)**, e.g. Waiting for RFID, Waiting for Charging); only map Waiting for solar to a charger status independently known to mean actual solar waiting. Power sensors require explicit W/kW metadata or an otherwise unambiguous supported unit mapping. **Fixed** power uses a required-W value, while **Adjustable / Dynamic** uses minimum and maximum W (or valid numeric W/kW sensor entities). EV power settings are used for ECO monitoring and PV-release bounds.

#### Solar priority

**EV First** gives eligible EV-specific PV release priority. **Battery First** reserves PV for the selected battery provider’s verified competing demand or measured charging, including HBC Charge/Charge PV, OmniBattery or Universal / Manual. Battery First can protect battery demand even when Enable Batteries is off; unknown competing evidence can block extra EV release. It does not force an already charging EV to slow down or override the external controller’s policy.

The all-in import price **at or below €0/kWh** vetoes EV-driven full-PV release; normal HPVC inverter-control safety checks remain in effect. EV ECO and source readiness indicators describe configuration/data availability, not proof that a vehicle is charging or a physical PV release has completed.

See [EV ECO operation](03-how-it-works.md#ev-eco-pv-priority-coordinator) and [EV troubleshooting](04-troubleshooting.md#ev-eco-and-source-switching).

#### Automatic integration recovery

HPVC monitors **Enable Batteries** and **Enable EV ECO** independently. It preserves the selected source during an outage, including EV-Control Pro (HESC). An unplugged vehicle, inactive solar charging or a full battery alone does not trigger recovery.

1. If an enabled source loses readiness, HPVC pauses its PV coordination. Its switch stays on for up to two minutes. Turn it off to cancel.
2. After two continuous minutes without readiness, the switch turns off. Master Control shows **Cancel Batteries recovery** or **Cancel EV ECO recovery**.
3. HPVC waits for 30 continuous seconds of readiness. After the switch has turned off, Node-RED must also be Ready throughout this period. A new fault restarts the stability check. Solar priority, price limits, charging demand and controller ownership still determine PV release.

**24-hour limit.** The clock starts when HPVC first detects the loss of readiness. It includes the two-minute grace period and the 30-second stability check. Brief reconnects do not extend it. If the check has not finished before the deadline, automatic recovery expires. The affected switch stays off, the selected provider and mappings are retained, and Master Control shows a warning. Verify readiness and enable the switch manually. Battery and EV timers run independently.

Recovery applies only to the same selection. Changing the provider, disabling HPVC or starting an update ends that recovery attempt. A failed manual enable attempt does not create one. A pending recovery with the switch already off is not restored after restarting Home Assistant or reloading scripts. Verify the source and enable it manually when ready.

#### Automatic integration handover

Select a different battery or EV provider directly even if its coordination switch is ON. HPVC pauses that switch, waits up to 120 seconds for fresh runtime proof of old release quiescence, then validates the requested source and ownership with a further bounded wait (EVCC discovery can add time). Existing ordinary inverter minimum/restore logic remains active. A failed, superseded or interrupted handover keeps the affected switch OFF. Disabled cancels the handover and never resumes; if a battery drain cannot be verified, select Disabled and retry only after reviewing the previous manager and Node-RED. If EV setup fails, prior mappings are restored where possible; review readiness and turn EV ECO on manually. Source switching does not start or stop the external battery or charger controller. HPVC settles any existing HPVC-owned HBC override or HESC release acknowledgement before handover.

#### Controller ownership and coexistence

HPVC checks battery and EV management independently. Multiple integrations may remain installed. Only a single selected, eligible controller per lane may receive exceptional PV-release coordination.

| Lane | Supported authority evidence |
| --- | --- |
| Battery — HBC | HBC master mode **Full control** and Node-RED ready. Manual control / Marstek control relinquish HBC's normal automatic control; confirm handover and stop competing writers before switching. Missing helpers or verified registry-only leftovers are absent; ordinary unavailable control helpers are unverified. |
| Battery — OmniBattery | Fresh registered automatic or manual battery fleet; zero configured batteries or verified charger-only registry topology is inactive. Missing or ambiguous fleet evidence is unknown. A mixed/manual or unresponsive fleet does not earn battery release. |
| EV — HESC | Native enabled/shadow/per-car control as represented by the existing HESC conflict/availability checks. |
| EV — EVCC | Registered loadpoint modes or configured fresh HTTP mode evidence. Active modes compete; all verified off is inactive. |
| EV — OmniBattery | Fresh registered native charger controlled status (or matching fresh registry snapshot evidence). More than one controlled native charger is not supported; monitor-only chargers can coexist. Controlled mode Off still retains charger authority. |

**Using Universal / Manual for both sources**

Manual mappings tell HPVC which data to read. They do not stop another integration from controlling the same equipment. Before enabling both switches, confirm the following settings.

| Installed controller | When using manual mappings |
| --- | --- |
| HBC / HBC+ | Select Manual control or Marstek control. Full stop alone does not release ownership. |
| OmniBattery batteries | If the fleet remains configured, choose OmniBattery as the battery source. Manual mode inside OmniBattery can retain ownership. Use Manual in HPVC only after confirming that no OmniBattery fleet remains under control. |
| EVCC | Set every loadpoint to Off. |
| EV-Control Pro (HESC) | Disable EV-Control Pro, enable Shadow mode or turn off control of every car. A conflicting HESC controller can switch Manual EV ECO off. |
| OmniBattery EV | Disable charger control and verify `controlled: false`. Charging mode Off alone is insufficient. Battery control can remain active when OmniBattery is the selected battery source. |

For example, select **OmniBattery** for batteries and **Universal / Manual** for an independently controlled EV charger. An idle device may still have an active controller. If HPVC cannot verify a controller's state, restore its telemetry before retrying. When both sides have competing controllers, HPVC blocks extra PV release for both. Ordinary PV regulation continues to follow the normal safety checks.

After uninstalling HBC, unload its HA package and remove its Node-RED flows. HPVC ignores remaining unavailable registry placeholders only when the current local control helpers and the fresh HA snapshot both confirm they are absent or registry-only. No foreign entity is deleted. Reload/restart Home Assistant if the former package is still loaded. An unavailable helper without the restored marker is not proof of removal. The setup alert and report identify the blocking provider.

If another supported manager is active or cannot be verified inactive, HPVC withholds affected exceptional release and checks again immediately at queued inverter dispatch/retry. The report lists each lane's evidence; Insights and the live control reason identify conflicts. Ordinary PV regulation, minimum/night/disable restoration and uninstall remain available. HPVC never disables or deletes competing integrations, and cannot detect arbitrary third-party writers, offline controllers or manual chargers without exposed authority telemetry. Check the actual physical controller handover; do not treat this software interlock as electrical protection.

<details>
<summary>Advanced: optional diagnostic entities</summary>

### Optional diagnostic compatibility sensors

The following diagnostic sensors remain available for existing dashboards, history and user automations:

- `sensor.hpvc_daily_band_excursions`
- `sensor.hpvc_daily_rms_control_error`
- `sensor.hpvc_daily_mae_control_error`
- `sensor.hpvc_daily_time_outside_target_deadband`
- `sensor.hpvc_deadband_exceedance_rms_mae_ratio`
- `sensor.hpvc_tracking_error_attribution_coverage`
- `sensor.hpvc_tracking_error_no_action_excluded`
- `sensor.hpvc_tracking_error_continuity_gap_excluded`
- `sensor.hpvc_tracking_error_factor_state`

These are optional **public diagnostic outputs**, not additional configuration requirements.

HPVC template entities use explicit `default_entity_id` values so Smart Update can identify newly introduced entities and maintenance can distinguish HPVC-owned registry entries, including renamed entities.

</details>

### Update and uninstall persistence

Normal HPVC version updates preserve the current helper values when the same entity IDs are retained. Replacing the package, flow and dashboard is therefore different from uninstalling HPVC.

A **full uninstall** resets HPVC helpers to shipped/fresh-install values before their registry entries are removed, so a later reinstall does not restore stale configuration. **Restore defaults** remains the user-facing configuration reset and is separate from uninstall.

For the complete uninstall procedure and the files removed automatically, see [Installation → Full uninstall](01-installation.md#full-uninstall).

### EV manager and Home Assistant automations

See [Node-RED flow architecture](03-how-it-works.md#node-red-flow-architecture) for the EV Integration Manager, HA scripts and independent safeguards. Deploy the entire matched package and flow together.

### Next steps

- [Understand the control sequence](03-how-it-works.md)
- [Troubleshoot unexpected behavior](04-troubleshooting.md)
