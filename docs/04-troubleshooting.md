[← README](../README.md) · [Installation](01-installation.md) · [Configuration](02-configuration.md) · [How it works](03-how-it-works.md) · [Troubleshooting](04-troubleshooting.md) · [Inverter compatibility](05-inverter-compatibility.md)

# Troubleshooting

If a provider switch cannot verify a fresh drain/restore witness, HPVC leaves its master toggle off. Check Node-RED, previous release/override state and current sensor availability, then select Disabled and retry. A queued exceptional PV increase cancelled because its lease, demand or source data changed is reconciled on the next evaluation; do not bypass the guard by editing flows. Smart Update refuses same or older releases. Uninstall may display a failure notification if renamed helper ownership cannot be proven or registry/state cleanup is incomplete.

### Contents

- [First checks](#first-checks)
- [PV limiting and inverters](#pv-limiting-and-inverters)
- [Battery coordination](#battery-coordination)
- [EV coordination](#ev-coordination)
- [Dashboard, accuracy and reports](#dashboard-accuracy-and-reports)
- [Maintenance and uninstall](#maintenance-and-uninstall)
- [Advanced diagnostics](#advanced-diagnostics)
- [After installation or upgrade](#after-installation-or-upgrade)

## First checks

### Start here

1. Confirm **Configuration status** is valid.
2. Check **Sensor health** for unavailable or invalid required inputs.
3. Check **Decision evaluation** and **Status since**.
4. Check **Today’s Insights** for transitions, write warnings, or override faults.
5. Generate a fresh report before changing settings.

If HPVC is OFF after an input fault, **Cancel automatic resume** retains manual OFF and requests verified restoration. An unavailable inverter remains pending until verified. Normal fault-driven OFF without cancellation retains its safety pause.

#### Cancel automatic resume while Node-RED is unavailable

The **Cancel automatic resume** tile is an independent Home Assistant safety override. Pressing it calls `script.hpvc_nr_recovery_cancel_button` from the HA automation `hpvc_cancel_auto_resume_button_safety` and immediately clears both `input_boolean.hpvc_auto_resume_pending` and `input_boolean.hpvc_runtime_ready_session`. It does not need Node-RED.

To test: arrange an automatic-recovery reservation with HPVC OFF, stop Node-RED, press **Cancel automatic resume**, and check both booleans remain OFF. Restart Node-RED and restore inputs; HPVC must remain OFF until you explicitly enable it. Do not test by intentionally defeating electrical/inverter safety controls.

If the button does nothing, check whether the package was reloaded after updating `home assistant/hpvc_config.yaml`, and whether the HA automation is enabled.

### Installation and configuration

#### Entities are unavailable after upgrading to v1.3.0

Replace the Home Assistant package, Node-RED flow, and dashboard together. Version 1.3.0 uses `hpvc_*` entity IDs; old `pv_ems_*` helpers are not migrated automatically.

#### Restore defaults does not appear or cannot run

Confirm that `script.hpvc_restore_defaults` exists and that the current dashboard YAML is loaded. Reload packages or restart Home Assistant after replacing `hpvc_config.yaml`.

#### Configuration error: invalid power thresholds

HPVC requires `Export Start < Target Export < Import Restore` and `Import Restore >= 0 W`. Writes remain blocked until corrected.

#### Node-RED says entity not found

Check the exact entity IDs configured for grid power, prices, PV power, inverter limits, and optional HBC entities. Empty or invalid IDs are intentionally treated as configuration errors.

### HPVC turned itself off after a sensor outage

This is expected. If a required configuration or live control input becomes invalid while HPVC is running, the safety automation switches off the master toggle. HPVC resumes automatically only after all required inputs have been healthy for 5 continuous seconds and only when the shutdown was automatic. A manually disabled HPVC remains off.

#### Identify which required sensor failed

**Today’s Insights** records the entity ID and validation reason. Identical faults are de-duplicated. During active Night Restore, expected nighttime loss of PV-power and inverter-limit telemetry is not treated as a daytime fault.

## PV limiting and inverters

### PV limiting and restore

#### PV does not limit

Check:

- HPVC is enabled;
- configuration status is valid;
- Market/export price is at or below the PV limiting price;
- grid export is more negative than Export Start;
- measured PV is above Min PV for control;
- cooldown is inactive;
- the requested change exceeds Deadband;
- inverter entities are writable and full/minimum powers are correct.

#### Repeated export/import reversals

After an inverter write, HPVC waits for fresh or materially changed PV telemetry before making another ordinary closed-loop correction. A bounded timeout prevents control from remaining frozen if timestamps do not advance. If large reversals continue, check for fast house-load changes and verify grid/PV update cadence.

Near-simultaneous identical inverter write requests are suppressed for 2.5 seconds.

#### PV restores to full at night

This is expected. When fresh measured PV remains at or below the configured threshold, Night Restore starts after 120 seconds. If PV telemetry is already stale or unavailable and `sun.sun` reports `below_horizon`, HPVC enters the same Night Restore safety path immediately rather than remaining stuck in **Waiting for inputs**. HPVC restores available inverter limits to full before suspending normal PV calculations. Expected nighttime loss of PV-power or inverter-limit telemetry is then tolerated.

During daytime, strict PV freshness validation remains in force; an unknown or unavailable `sun.sun` state is treated as daytime. Sunrise recovery requires fresh numeric PV above `max(25 W, configured threshold + 15 W)` for 30 continuous seconds.

#### Import happens while PV is limited

Import Restore can raise inverter limits even when measured PV is below Min PV for control. Low measured production may itself be caused by the active inverter limit.

#### External PV release waits on one inverter

Healthy inverters may continue restoring to full while a previous command remains unconfirmed on another inverter. External Release stays strict for the first **90 seconds**. If the request remains continuously active and one or more configured inverter readbacks are still genuinely unavailable after 90 seconds, HPVC can acknowledge a **degraded release** only when every reachable inverter is independently confirmed at full. A reachable inverter that is still below full continues to block release. The runtime reason and **Today’s Insights** identify the unavailable inverter(s) and the total PV capacity that could not be confirmed.

#### One inverter becomes unavailable

A single temporarily unavailable inverter no longer pauses normal control for the rest of the plant. HPVC marks that inverter **Unavailable**, excludes it from active allocation, and continues controlling the remaining healthy inverter(s). If all configured inverter control/readback paths are unavailable, PV control pauses safely.

Entity-path existence is checked even during Night Restore. A mistyped/non-existent Solar entity or a configuration where no inverter control/readback path exists now opens the configuration/input warning instead of being hidden by the Night Restore telemetry exemption. An existing inverter entity that is merely unavailable/sleeping at night remains tolerated.

When communication returns, HPVC marks the inverter **Recovered** and automatically reconciles it with the current target on the next safe control cycle. Today’s Insights records the unavailable/recovery transition; no extra dashboard card or Home Assistant helper is required.

#### Inverter targets look wrong

Check the effective controller count, slot/entity assignment, Full power, Minimum power, current limit, requested target, and Difference from target in the report. For auto-detected Enphase or OpenDTU/Hoymiles controllers, also inspect `sensor.hpvc_effective_inverter_runtime`. A total increase must never reduce an individual inverter, and a total decrease must never raise one.

### One inverter is unavailable

- After an inverter recovers, a yellow **Inverter rebalance** Insight is expected when HPVC redistributes the current total PV target proportionally across the available inverters. No manual reset is required. Coarse-step adapters are accepted within the larger of the configured deadband or roughly half their command step.

During normal daytime control, HPVC isolates an unavailable inverter and continues controlling healthy inverters. If all configured inverter paths are unavailable, it pauses. The unreachable inverter may still produce, so HPVC cannot guarantee the export target during the outage. Release acknowledgement and destructive maintenance still require all configured inverters to be verified.

During active Night Restore, expected nighttime loss of PV-power and inverter-limit telemetry is tolerated while grid and price safety inputs remain monitored.

### OpenDTU / Hoymiles is not auto-detected

Confirm OpenDTU has MQTT enabled and **Home Assistant MQTT Auto Discovery** enabled, and that Home Assistant's MQTT integration is connected to the same broker. On the Hoymiles inverter device, HPVC expects a writable number whose original role is `limit_nonpersistent_absolute` and whose unit is **W**. The entity may be renamed in Home Assistant; registry-based discovery follows the HA device relationship and original metadata rather than the editable entity ID.

HPVC deliberately ignores `limit_nonpersistent_relative`, `limit_persistent_relative`, `limit_persistent_absolute`, power on/off controls and unrelated MQTT numbers. If Home Assistant registry metadata is unavailable, only the conservative `_limit_nonpersistent_absolute` Watt-number suffix fallback is accepted. Registry/device discovery refreshes every 60 seconds, so allow one refresh after enabling MQTT discovery or reloading OpenDTU.

If ten effective controller slots are already occupied, an additional OpenDTU inverter is rejected instead of creating an eleventh slot. A manually configured instance of the same limit number is deduplicated rather than added again.

If an auto-detected OpenDTU controller shows an unexpected Full/Max power, check whether the OpenDTU device URL is reachable from Node-RED and whether OpenDTU permits unauthenticated read-only API access. HPVC prefers `/api/limit/status` `max_power`; otherwise it uses a cached confirmed OpenDTU value, then the effective slot's manual **Full Limit**. It never uses the HA Number `max` as rated inverter power. If no trusted value exists, the controller shows **Detected — Full Limit required** and is excluded from limiting until you enter the rated Full Limit.

OpenDTU absolute-limit MQTT/HA readback can lag the applied inverter command. HPVC therefore does not declare an OpenDTU write failed before at least 300 seconds. When the optional OpenDTU API is reachable, `limit_set_status = Ok` plus the reported relative limit can confirm the command earlier. Destructive maintenance uses the same API/cache/manual Full Limit source as normal control; if that rated power cannot be established, maintenance stops safely instead of using the HA Number range.

### Enphase DPEL is detected but HPVC does not write a limit

Confirm the Enphase Envoy Installer integration exposes all three entities for the same Envoy: `switch.envoy_*_dpel_enabled`, `number.envoy_*_dpel_limit`, and `select.envoy_*_dpel_mode`. HPVC intentionally refuses the Watt write while DPEL is off or the mode is `Export`; it **does not** request `on` or `Production`. An authorized installer/operator must check the export restriction and deliberately set the appropriate mode only when permitted. If the mode never becomes `Production`, inspect the Enphase integration/Envoy rather than forcing an HPVC write. Version **0.10.2+** is recommended because 0.10.2 includes a DPEL-limit entity fix.

For renamed Enphase entities, check `sensor.hpvc_enphase_registry` and allow the next 60-second refresh. The Node-RED connection needs access to `config/entity_registry/list` and `fire_event`. An unavailable registry retains its previous mapping; suffix-only discovery cannot identify arbitrary renames. Duplicate DPEL roles on a device are rejected. Check the per-slot HPVC Control switch if a discovered controller receives no commands.

If ten HPVC controller slots are already occupied, an additional auto-detected Enphase controller is rejected and reported instead of silently exceeding the existing maximum.

#### DPEL support entity is `unknown` or `unavailable`

HPVC does not send `switch.turn_on`, `select.select_option`, or a DPEL Watt write while the native Enphase enable switch or mode select is `unknown`/`unavailable`. The controller remains pending/resync and resumes naturally after Home Assistant reports valid states. The DPEL mode select must advertise both `Production` and `Export`; if that contract changes, HPVC isolates the controller instead of guessing.

### Percentage-controlled inverter does not follow the requested Watt target

Set that inverter's **Limit unit** to **Percent**, while keeping Full power and Minimum power configured in watts. In **Number entity** mode HPVC converts the Watt target to 0–100% for the writable number entity and converts the entity state back to watts for command-state verification. If the Home Assistant `number` entity exposes a `step`, HPVC rounds the percentage command to that supported resolution and verifies against the effective Watt equivalent, avoiding false write warnings on whole-percent controls. 

Confirm that the percentage number entity itself reports a numeric value between 0 and 100 and that its min/max range can represent the configured Minimum power through 100% full power. In **Action/service** mode configure the integration's action/service, dynamic value field and command step instead of creating a bridge number. Add a real numeric readback entity when the integration exposes one. See [Inverter compatibility](05-inverter-compatibility.md) for the current status matrix and the distinction between direct, action/service-adapter, and unsuitable export-limit controls. Command-state or mirrored values do not prove that the physical inverter applied the downstream command.

### Rate limiter and dynamic control cadence

HPVC uses a lightweight 1-second scheduler, but normal evaluations run only when the configured **PV Cooldown** cadence is due (**2–60 seconds**, default **10 seconds**). A stable scheduled check may skip the heavier evaluation to reduce CPU and allocation pressure. The runtime-history journal is checked/persisted on a separate 60-second cadence, so file work no longer runs alongside every control wake. Grid, PV and Marstek battery AC power use a cumulative 20 W + 2% significance threshold compared with the last full evaluation. 

Battery SOC is reduced to whole-percentage changes for the stable-input hash, while other control-relevant states remain exact-match. At a cooldown setting of 30 seconds or less, HPVC forces a complete evaluation at least every 30 seconds; a 31–60 second cooldown can delay that full evaluation until the next scheduled tick. Pending safety, write/recovery, settings and adapter-heartbeat work still bypasses the stable-input guard; normal operation does not skip pending safety, write/recovery, settings or adapter-heartbeat work.

During confirmed Night Restore, the steady nighttime state may now be skipped. This is expected. If valid PV rises above the Night Restore recovery threshold, or a recovery timer has already started, the limiter is bypassed so recovery is checked on the normal timer cadence.

### Action/service writes again soon after Node-RED restart

After Node-RED loses its runtime command cache, an Action/service inverter performs one synchronization write on the next normal/full evaluation. Startup synchronization itself is not treated as an ordinary PV target change and therefore does not start the normal PV cooldown. If grid/PV conditions then require a different target on the following cycle, a second write can occur sooner than the configured cooldown. This is intentional so startup synchronization cannot block a newly required control response. A real readback entity is recommended when the integration provides one.

#### Price zone appears to enter/leave at exactly the threshold

Insight transitions use the remembered hysteresis state only when the current market/threshold values are valid. A transition into the limiting zone requires the market price to be at or below the limiting threshold; a transition out requires the price to be above the restore threshold. This prevents false `left`/`entered` alternation at values such as `0.0000` or `-0.0`.

## Controller conflicts and expired recovery

- **Controller conflict** — Check Master Control or the relevant setup card. Follow the guidance for each named controller. Verify [controller ownership](02-configuration.md#controller-ownership-and-coexistence) in the external integrations, including all EVCC loadpoints. HPVC cannot turn off competing controllers for you.
- **Unverified controller** — Check the connection, mappings and current readings. Missing data does not prove that the controller has stopped.
- **Recovery expired** — The selected integration did not complete its stability check within 24 hours of the first fault. If you still use it, restore it, check readiness and turn the affected switch on manually. If it was removed, choose Disabled or configure a replacement. No mappings are erased on expiry. See [automatic integration recovery](02-configuration.md#automatic-integration-recovery).

## Battery coordination

### Negative all-in-price override problems

At a valid all-in price `<= 0`, HPVC always applies PV-minimum protection. Forced HBC charging occurs only when **Enable Batteries** and **Force charge at negative price** are both on and the native HBC strategy/charge-goal entities exist. Original HBC restores the goal before the strategy on exit or permission loss. HBC+ uses a renewable 30-minute strategy hold. HPVC restores a charge goal only after dispatch, successful service completion and readback establish ownership. If the goal is unavailable or the first restore fails, HPVC requests release of its hold separately. Pending recovery still blocks provider handover, update and uninstall. For an orphan hold, confirm the charge goal and check that the live strategy matches the arbiter’s winning hold or base before acknowledging the fault. A matching native Charge strategy is valid.

If entry or restoration does not complete, check that both HBC entities are available, their required or saved options still exist, `/config/hpvc-data/` is writable, and `runtime-history.json` is valid. After five minutes in an unconfirmed phase, the fault helper and persistent notification identify the stuck phase.

For `recovery_unknown_previous`:

1. Select the intended HBC strategy and charge goal manually.
2. Confirm neither entity still shows the forced values.
3. Turn off `input_boolean.hpvc_negative_override_fault`.
4. Wait for the next HPVC evaluation.

Do not edit `runtime-history.json` manually unless this supported recovery path cannot run.

If the negative-price override journal is lost or fails schema validation while HBC is still left at the forced `Charge` / `batteries are full` values, HPVC cannot safely reconstruct the previous strategy or charge goal. In that case it enters `recovery_unknown_previous`, keeps the fault active, and requires the manual recovery steps above before normal control can resume. This is especially important if the all-in price is already positive when the journal problem is discovered: HPVC will not guess the missing pre-override values.

If the journal filesystem write fails (for example because the filesystem is full or read-only), HPVC clears the active-write guard and leaves the latest state eligible for the normal 60-second persistence retry. A single failed file write therefore does not permanently stall later journal saves.

### HBC and Charge Priority

Use the shared **HBC / HBC+** selection. Check [HBC / HBC+ configuration](02-configuration.md#hbc--hbc-integration) for runtime readiness and strategy protections. Only one HBC-family controller may be active.

#### Battery should be charging but PV is limited

Check for every configured battery:

- AC power is valid and uses the expected sign while charging;
- SOC is numeric;
- maximum charge power is numeric and greater than 0;
- `input_number.house_battery_count` matches the installation;
- RS485 control is enabled;
- HBC is executing `Charge` or `Charge PV`;
- **Enable Batteries** is on.

One healthy battery with usable headroom is enough to continue Charge Priority. Full, stale, unavailable, maximum-power, or taper-saturated batteries are excluded independently.

#### Why is Charge Priority off outside the PV-limiting price zone?

This is expected. Outside the normal PV-limiting price zone, PV is already unrestricted, so HPVC does not need a Charge Priority intervention. HBC may still execute `Charge` or `Charge PV` normally.

Negative all-in-price mode is separate: PV is held at minimum, and forced HBC charging requires both HBC permissions.

#### HBC+ shows OK but HPVC will not enable batteries

In **Developer Tools → States**, check `sensor.hbc_health`, `sensor.hbc_last_run` and `binary_sensor.hbc_heartbeat_stale`. The last run should advance during normal operation and the stale alarm should be off. Check the `health_issue` attribute of `binary_sensor.hpvc_hbc_available` for the specific reason.

- **Health report unchanged and no recent HBC+ heartbeat confirmed** means HPVC cannot verify a fresh controller run. Check the HBC+ Start flow and MQTT connection.
- **Health report missing or unavailable** means the native sensor is missing, expired or unavailable. Check the HBC+ package and the `hbc/health` MQTT topic.
- If HBC+ reports an error, resolve it in HBC+ before enabling batteries. A fresh heartbeat cannot clear an error.

#### Waiting for HBC+ to initialize the strategy arbiter

On a new installation, HBC+ may not yet have published its first strategy state. HPVC pauses coordination while `input_text.hbc_strategy_arbiter` is `unknown`. Wait for HBC+ to publish its state and check the HBC+ heartbeat and health if the message persists. If the helper is missing or invalid, verify the HBC+ package and Node-RED tabs. Leave the helper under HBC+ control.

#### HBC strategy changes unexpectedly

For original HBC, HPVC normally leaves the strategy unchanged. The exception is the optional negative-price override, which may temporarily force `Charge` when both HBC permissions are enabled and later restore the saved strategy. If **Enable Batteries** is off, negative-price operation is PV-only.

If the strategy changed outside this case, check HBC itself, other automations, and the report timeline.

#### Charge Priority says Off while HBC is executing Charge

This can be correct. Charge Priority is **Off** when HPVC intervention is not needed, such as outside the PV-limiting zone, during negative-price override, or when no battery has eligible headroom. Use the report's Charge Priority reason and per-battery eligibility table for the exact cause.

### Charge Priority repeatedly releases and limits PV

If Charge Priority releases PV but the batteries do not absorb the additional power, grid export can return and HPVC can reduce PV again. A brief loss of confirmed charging first starts the bounded transition-settle window while the exit hold remains active, avoiding an immediate opposite PV correction during that transient. If the batteries still cannot absorb the released PV, persistent export can fall back to normal limiting and a later evaluation may retry the release while HBC still requests charging and usable headroom remains. 

This can still look like a limit/release cycle at roughly the cooldown/forced-evaluation cadence. Check the HBC executing sub-strategy, measured battery charge power, SOC/cutoff state, telemetry freshness, and the Charge Priority response/settle diagnostics. HPVC intentionally does not add a long exponential backoff because that could delay charging after the battery/plant becomes able to absorb power again.

<a name="v200--universal--manual-batteries"></a>
### Universal / Manual battery troubleshooting

If the manual battery setup is not ready, verify every configured entity ID, power units (W/kW), SOC units (%), charging polarity, target and maximum power. Do not map the same power or SOC entity twice. Unknown/stale power or SOC prevents extra release; check actual sensor reporting frequency. Automatic detection will not release PV from idle: use a verified charging strategy entity if the controller exposes its demand before charging starts. A conflicting or unverified HBC/OmniBattery controller prevents manual coordination. Normal PV control remains independent; use the existing handover alert to diagnose a paused switch.

#### Enable Batteries switches off

- Check Optional Battery Setup for Disabled, invalid configuration, stale native telemetry, conflicting ownership or HBC runtime not ready.
- An invalid direct ON attempt is refused after about one second, turns the switch OFF and displays the warning. Disabled background enforcement waits two seconds.
- If an enabled battery source loses readiness, **Batteries paused** appears in Master Control. After two minutes the switch turns off. A pending recovery restores it after the same provider and Node-RED are ready for 30 continuous seconds.
- If HBC+ still shows an error, check its health, heartbeat, version and strategy arbiter. For original HBC check Full control and Node-RED readiness. Do not bypass these checks.
- If there is no pending recovery, verify the source and enable it manually. Changing providers, disabling HPVC or cancelling recovery ends the attempt. Restarting Home Assistant or reloading scripts clears a pending attempt when the switch is already off.
- EV ECO is independent. See [battery setup](02-configuration.md#battery-configuration).

<a name="omnibattery-telemetry-or-ev-release-v200"></a>
### OmniBattery telemetry or EV release

**Idle (measured)** means the system is reporting zero charge and discharge while the last balanced status is unchanged. Check the native control status if release does not resume when charging starts. For a plugged-in EV, verify that the control status and actual power both update for the same charger.

See [Unchanged readings](03-how-it-works.md#unchanged-readings) for the checks on manual batteries and EV-Control Pro. If the required evidence is missing, restore the source reporting instead of forcing a helper state.

If the main dashboard does not show the provider’s live status, verify Enable Batteries and the battery integration selection. A native value marked Unavailable means its registry snapshot or role data cannot be verified; do not treat it as zero. For native EV ECO open Advanced configuration to check the minimum and maximum PV-release watts.

If the report shows **Battery controller ownership** or **EV controller ownership** conflict, inspect all supported manager states, including installed-but-inactive controllers. Set a single intended active manager, verify HBC master mode or native fleet/charger authority, turn competing EVCC loadpoints off or place HESC in monitor/shadow mode, then confirm the live report has recovered. Do not force the HPVC helpers to bypass an unresolved conflict.

Check that Enable Batteries is on for active battery PV release, and check the selected providers, native control status, registered entity IDs, timestamp freshness and EV min/max watts. A charger must be online, plugged in, fault-free, controlled by OmniBattery and in an eligible solar mode. If native curtailment is required or its configured decision is uncertain, exceptional release is withheld. Check for duplicate or renamed sources and use the optional entity map. Do not bypass safety by forcing helpers; normal PV regulation can continue without an exceptional release. For switching back to HBC, first disable HPVC and verify safe restoration/override recovery. See [configuration](02-configuration.md#omnibattery-21-setup).

#### Native voltage taper is active or unavailable

When HPVC displays Native voltage taper Active or Unavailable, it withholds additional battery PV release and discovery, not ordinary PV regulation. Verify OmniBattery’s integration status normal_balance_protection attributes for all automatically managed batteries. Inactive is shown only from verified data; explicitly disabled taper is shown separately. Do not treat aggregate demand as per-battery spare capacity. Native taper and BMS protections remain owned by OmniBattery.

#### Battery telemetry freshness

See [Battery telemetry freshness](03-how-it-works.md#battery-telemetry-freshness). Do not use cached device values as proof of communication; verify the sensor reports and the actual battery connection.

## EV coordination

### EV ECO and source switching

#### EV ECO is paused

Check the selected integration in Optional EV ECO Setup. HESC stays selected if it goes offline. Check its release mode and ownership settings before trying to resume. For EVCC, OmniBattery or manual chargers, check the connection, mode and power readings. A valid disconnected state and zero charging power are normal.

After two minutes offline, **Enable EV ECO** turns off. Leave **Cancel EV ECO recovery** untouched to resume after 30 seconds of stable provider and Node-RED readiness. If you cancelled recovery or changed integration, check the new setup and enable EV ECO manually. See [automatic integration recovery](02-configuration.md#automatic-integration-recovery).

#### EVCC is missing or shows a loadpoint mismatch

Check **EV chargers** against the number of EVCC loadpoints. In Home Assistant, open each loadpoint and verify that the mode, connection and charging power entities share the [expected naming pattern](02-configuration.md#evcc). A custom installation prefix is fine. Individually renamed entities may prevent automatic pairing. Restore matching names or use the read-only EVCC API. Check that the power reading is in W or kW and that the connection state is available.

If another EV source is blocked, check all EVCC loadpoints, including those with custom names. Set unused EVCC loadpoints to **Off** before handing control to another provider. If **Smart** mode is detected without PV release, review the mixed-energy option after a restart.

#### Other EV ECO symptoms

**Battery PV Release:** The Control States and history label **Battery PV Release** refers to the existing `binary_sensor.hpvc_charge_priority_active` entity. If **Battery PV Release** and **EV ECO PV Release** are both On, verify the selected solar priority and actual selected battery/EV telemetry; the indicators are not mutually exclusive. The rename does not change inverter or battery control.

| Symptom | Checks |
|---|---|
| Manual configured, but EV ECO is off | This is normal when Master Control **Enable EV ECO** is OFF; selecting Manual doesn't enable it. |
| EV ECO says setup needed | Verify charger ECO mode entity, actual W/kW power sensor, and chosen connected/charging status mappings. `unknown` or `unavailable` is not valid charging evidence. |
| EVCC source selected but no EV release | Confirm source readiness, selected EV1/EV2 loadpoint, current EVCC mode, vehicle connection, API freshness and Master Control. EVCC manages charging current itself. |
| EV source switch refused or reverts | No manual OFF is normally needed; wait for the bounded automatic handover. If it fails, EV ECO stays OFF and a notification explains the failure; verify destination sources and prior mappings before retrying. |
| HESC request remains active | Verify HESC Full-PV request/ACK/readback and whether HESC has withdrawn its request. The full-output handshake can delay normal partial re-curtailment. |
| Battery First seems ignored | Check the selected battery provider’s measured charge power, demand/strategy, SOC, freshness and Solar priority. HBC / HBC+ uses Charge/Charge PV; OmniBattery and Manual use their own verified demand. Battery First does **not** require Enable Batteries ON, but cannot force an already-charging EV to reduce current. |
| EV first does not start a session | HPVC releases eligible PV, not EV start commands. Check charger minimum current/phase and controller settings. Manual discovery can briefly export without starting charging. |
| No EV ECO PV Release at zero/negative all-in price | Expected: EV-driven full-PV release is vetoed at **all-in import price <= €0/kWh**. |

For supported mappings and operating rules, see [Configuration](02-configuration.md#ev-eco-setup-and-solar-priority) and [How it works](03-how-it-works.md#ev-eco-pv-priority-coordinator).

<a name="v200--ev-control-pro-compatibility"></a>
### EV-Control Pro compatibility

The source selector should show **EV-Control Pro (HESC)** once. If a separate HESC option remains, install the current `hpvc_config.yaml` and restart Home Assistant. If an old HESC selection becomes Disabled during upgrade, reselect EV-Control Pro (HESC) and enable EV ECO after verifying readiness. Keep existing HESC entity IDs.

#### EV-Control Pro release checks

Check the [mode settings](01-installation.md#ev-control-pro-release-modes) first. For **Full PV release**, inspect the request, lease, inverter limit readbacks and acknowledgement. For **Adaptive**, no full-output acknowledgement is expected. If Adaptive stays blocked, check the following.

- **Installer limit.** When native charger bounds or a planning sensor are present, verify the installer maximum for each charger. HPVC expects a value from 6 to 32 A and matching charger entities. Missing, invalid or mismatched installer data blocks release. Restore the sensor or correct its mapping before retrying.
- **Connection and solar mode.** If a solar switch is configured, both the ECO mode and the switch must be active. Compare each controlled car’s HESC diagnostics with its underlying connection and solar-mode entities. A disagreement in either direction blocks release. Check the mappings and wait for fresh, consistent readings, including actual charging power.
- **Two cars.** Only one connected ECO car can qualify. If both qualify or the other controlled car draws more than 100 W, HPVC withholds extra PV output.
- **Manual fallback.** Verify any displayed fallback against the charger. HESC 5.1.0 cannot reliably associate different start thresholds with cars that can swap chargers. Enter those thresholds manually when prompted. Legacy setups without native bounds or planning sensors can use manual limits.

### OmniBattery EV ECO and Battery PV Release

- After HBC uninstall, the setup alert now distinguishes active HBC, unresolved helper ownership, and selected OmniBattery telemetry. Registry-only restored/unavailable HBC leftovers are ignored after fresh HA evidence; if helpers still appear loaded or unverified, ensure the old package and flows are removed and reload/restart HA. HPVC cannot verify deletion of foreign Node-RED tabs and does not delete HBC entities.

- If solar charging waits during PV limiting, check the configured EV minimum watts, actual solar capacity, native Solar mode and measured budget. HPVC's native discovery ramps within the normal cooldown; OmniBattery must independently confirm sustained surplus. A bounded no-progress/confirmation timeout returns to normal limiting and retries after recovery.
- A native current, phase or import constraint is tracked only while solar charging is verified with positive measured power and a positive native target. Faults and missing telemetry are not treated as demand.
- A native charger-only configuration is valid with the battery integration Disabled (or a separate HBC fleet selected). A stale or disconnected battery is not evidence that no batteries exist. Check current registry ownership before switching controllers.
- Active native taper with zero actual charging cannot reserve phantom PV demand under Battery First; actual charging and uncertain evidence remain protected. HPVC never changes native taper or charger settings.

## Dashboard, accuracy and reports

### Dashboard and graphs

#### Inverter status or control row missing

Check the effective controller count and **Inverter status** in Settings:

- **Not configured:** fill the counted manual slot.
- **Detected but incomplete:** correct the missing entity, power range or invalid Action/service fields.
- **Unavailable:** restore the live entity; the saved HPVC Control permission is retained.
- For automatic detection, Limit entity, unit and method are read-only. Enphase Max/Min are manual; OpenDTU Max is editable when no trusted API/cache rating is available.

After package/dashboard replacement, reload HA templates and verify `sensor.hpvc_effective_inverter_runtime` contains `controller_ui_json`. Check [inverter setup](02-configuration.md#inverter-status-and-permission). No new status helper is required. Generate a report and inspect Executive Summary, Decision Evaluation, Sensor Health and Inverters.

#### Insights card is empty

Confirm that `input_text.hpvc_insight_1` through `input_text.hpvc_insight_10` exist, deploy the supplied flow, and wait for the next evaluation. The current-day journal is restored from `hpvc-data/runtime-history.json` when the supported Home Assistant configuration mount is writable.

#### EV Insights across integrations

EVCC, EV-Control Pro (HESC), OmniBattery and Universal / Manual use selected-provider observations for the same debounced charging, stopped, solar-idle, explicitly reported waiting/finish/error and telemetry recovery events. An actual charger fault or finished session is not inferred from zero watts. Where a provider exposes only connection, mode and power, HPVC shows solar mode idle or charging stopped, not a guessed finished or waiting status. Provider changes and missing startup baselines do not create charging transitions; telemetry loss/recovery must persist for 60 seconds after a verified baseline. Dashboard and HTML/TXT use the same provider filter and blue EV / yellow PV / red warning colors. HESC full-PV ACK events only appear in Full PV release mode. Untagged historical EV events that cannot be attributed are hidden, not deleted; the full journal and system ownership history remain intact.

#### Canonical Insights classification

See [Canonical Insights classification](03-how-it-works.md#canonical-insights-classification) for colours and severity. For missing provider events, verify the selection and fresh telemetry; inactive-provider entries are hidden, not deleted.

#### Insight episode and identity

See [Insight episode and identity](03-how-it-works.md#insight-episode-and-identity) for event merging, write recovery and provider identity.

#### Insight retention and severity

See [Insight retention and severity](03-how-it-works.md#insight-retention-and-severity) for fault episodes, severity, startup baselines and journal retention.

#### Live Inputs does not show inverter 6–10

Rows follow the effective runtime slot map. Manual slots come from `input_number.hpvc_inverter_count`; complete auto-detected Enphase DPEL and OpenDTU/Hoymiles controllers can reuse empty Number slots or extend the displayed rows up to the shared ten-controller maximum. If expected rows are missing, check `sensor.hpvc_effective_inverter_runtime` and its `runtime_json` attribute, then verify the relevant limit/readback entity is numeric.

<a name="price-zones-in-older-or-custom-dashboards"></a>
#### Price graphs and dashboard compatibility

- **Power Flow toggles:** use ApexCharts Card 3.0.0+ and reload the dashboard. Header numbers are the latest plotted five-minute kW averages, not instantaneous power; import/export remain separate signed controls.
- **Battery price interval graph missing:** verify Enable Batteries, the selected source and its live availability. HBC / HBC+ uses its native price graph; OmniBattery uses its registered daily-operation timeline. Check the date, timezone and populated dynamic price data, including `series.price_per_kwh`.
- **Tomorrow missing:** OmniBattery shows only published valid prices; action colours require matching non-stale native projections. Missing intervals are not zero and are not replaced with HBC data. See [dashboard monitoring](03-how-it-works.md#dashboard-monitoring-and-price-intervals).
- **Older or custom dashboard:** install the matched dashboard, or follow [file-backed dashboard setup](01-installation.md#step-2--install-and-register-the-hpvc-dashboard) for Smart Update support.

#### Mobile report navigation buttons appear only after refresh

Use the current v2.0.2 report flow and generate a new report after deployment. Older already-published HTML files do not contain the updated mobile navigation script.

### Accuracy diagnostics

#### One or more accuracy-loss factors remain 0.0%

This is not necessarily a problem. The four factors show contributions to the **headline loss**, so a factor stays 0.0% when no eligible harmful excursion was attributed to that cause. If Daily Control Accuracy is 100%, all four factors should be 0.0%.

For deeper analysis, use **Raw attributable shares**, **Attribution coverage**, and the exclusion diagnostics in the support report. These engineering metrics use different eligibility and do not have to match the compact dashboard percentages.

#### All headline loss appears as Other

**Other** means HPVC saw a real harmful excursion but did not have enough safe evidence to assign it to House load, PV availability, or Control response. Short causal events can be carried across brief accuracy-ineligible gaps, but HPVC will not guess across weak telemetry continuity. If battery-power telemetry is uncertain, House-load inference is deliberately suppressed.

#### A short appliance spike was not shown under House load

The evaluation that starts a normal PV-control cooldown is retained for accuracy, but later cooldown/settling samples are excluded. Very short events can still be missed when they occur entirely between source-sensor updates or inside an already-active cooldown.

#### A visible grid spike is not appearing under House load changes

A grid spike is not classified from grid power alone. HPVC briefly reconciles it with PV, battery-power, and inverter-limit movement so cloud changes, battery movement, and controller response are not mistaken for house load. If source sensors never publish a changed value while a very short event exists, the detector cannot recover it later.

#### Internal attribution diagnostics

For advanced troubleshooting, Node-RED global context stores the latest attribution diagnostic record and a short rolling history with grid/PV/battery/limit deltas, causal weights, event age, and command verification state. These diagnostics do not alter dashboard behavior.

### Reports

#### Generate report does not change to View report

Wait for generation to finish. **View report** appears only after publication succeeds. If report storage was temporarily unavailable during startup/redeploy, HPVC now retries storage initialization automatically every 60 seconds; a Generate report click also queues one request and asks the bounded retry path to re-initialize storage. If a previously-ready mount disappears later, a failed report file write or atomic publication invalidates the cached ready state so the same recovery path can re-probe it instead of remaining falsely marked ready. If publication still does not complete, check the persistent notification and Node-RED error log.

#### The report time did not change

The report is an on-demand snapshot. Press **Generate report** again and wait for **View report** before reopening it.

#### Generate or View report state appears stuck

Reload the dashboard and check Node-RED for a report-generation error. A successful generation publishes `/local/hpvc/support-report.html` and enables **View report**. Opening the report from the local Home Assistant network clears the Ready state immediately through the bundled local-only webhook. Remote viewing intentionally cannot call that webhook, so HPVC automatically clears the Ready state after **60 seconds** as a fallback. The report file itself remains until a newer report replaces it.

> Security note: `/local/` files are served without Home Assistant authentication. Keep the HPVC report URL limited to trusted network/exposure paths.

#### Decision evaluation says Triggered while PV currently limited says No

This is valid. **Triggered** describes the current threshold condition; **PV currently limited** describes the actual control state. Cooldown, deadband, minimum PV, price mode, configuration errors, unavailable inputs, or another guard can prevent a write.

#### Action result says No inverter change

The report shows the recorded action. It does not infer Reduce PV or Increase PV from a triggered condition alone.

#### TXT export differs from HTML

Both formats use the same report model. HTML groups consecutive identical Insight runs, while TXT keeps every raw Insight event as a separate row. Other field values and diagnostics should match.

#### Battery report shows the wrong provider

If a report shows an old provider’s diagnostics, verify the Battery integration selection and refresh the report after a completed runtime cycle. The selected provider’s battery section and individual sensor health should match the dashboard; a Disabled selection omits the battery section. Native unavailable data is not zero, and a fresh aggregate battery reading is not a verified AC meter. Ownership conflicts can still name an unselected competing controller. OmniBattery EV can remain independently selected.

#### EV Monitoring & Status

See [EV Monitoring & Status](03-how-it-works.md#ev-monitoring--status) for conditional fields, status semantics and HTML/TXT parity.

#### Report tile remains on Generating after a deploy

Startup cleanup clears stale generation state and abandoned temporary files while leaving an already-published valid report intact.

#### Report-ready timeout and retry verification

The Reports tab uses `input_boolean.hpvc_report_ready.last_changed` for the 60-second timeout. When the value remains ON after the deadline, the existing `script.hpvc_nr_report_ready_timeout` is requested no more frequently than every 15 seconds until Home Assistant reports OFF. A Node-RED redeploy does not restart the original 60-second clock.

To verify on a test installation: generate a report; after the ready flag turns ON, temporarily interrupt the Home Assistant service connection near the timeout (without changing the flag); restore connectivity; confirm the retry eventually turns the flag OFF and the Generate report control returns. Also toggle the flag OFF during a test and confirm retries cease. Normal report-view behavior should be tested separately.

**Integration checks still required:** a backed-up test installation must verify Smart Update, rollback, safe inverter restoration, uninstall entity-registry cleanup, and EV/HESC recovery. Static checks cannot certify these operations, and maintenance operations should not be exercised against an uncontrolled live inverter system.

## Maintenance and uninstall

### Smart Update troubleshooting

#### Smart Update says another updater process is active

This is a safe refusal. The second detached process does not alter HPVC update helpers, status, resume intent, recovery transaction, or the active owner's result file. Wait for the active Smart Update to finish and then retry if needed. Do not delete `updater.lock` while the recorded owner process is still running. If the lock exists but its ownership metadata is unreadable or incomplete, Smart Update deliberately refuses automatic reclamation; investigate the interrupted update before removing the lock manually. Stale-owner recovery is serialized by `/config/hpvc-data/update-recovery/updater.reclaim.lock`; do not remove that guard while its recorded recovery process is alive. If the detached updater died abruptly **after safe shutdown had already authorized detached launch** and the dashboard still says an update is running, press **Update HPVC** again: HPVC launches a recovery-only probe without clearing the saved resume state. 
If rollback recovery cannot restore `hpvc_enabled`, HPVC keeps the update marked in progress and retains the saved resume intention. Press **Update HPVC** again after the Home Assistant service issue is resolved; the retry stays recovery-only and continues the same transaction.

#### Maintenance waits even though the readback still shows 100%

HPVC intentionally rejects stale Action/service readback during Smart Update, flow removal, and full uninstall. A cached 100% value is not enough: restore communication so `sensor.hpvc_source_freshness` and the inverter readback are current, then retry.

If Maintenance starts while an inverter is asleep during Night Restore, HPVC can proceed without fresh nighttime readback only when the current Night Restore episode previously confirmed all configured inverter limits at full output. Otherwise the existing 180-second safe wait/cancel behavior applies.

For Night Restore Maintenance proof, Action/service inverters require a valid fresh numeric readback. Command-cache and startup-full assumptions are never accepted as full-output verification. Number-entity inverters may use their live numeric limit state.

See [Maintenance inverter warning](01-installation.md#maintenance-inverter-warning) for the detailed behavior.

#### Pre-install recovery keeps retrying

If Smart Update stops before installing anything and restoring the saved HPVC enabled state temporarily fails, HPVC keeps a verified `pre-install-no-changes` terminal record. Recovery republishes that saved enabled/disabled intent without requiring the Node-RED Admin API and keeps the activation gate Off. Once publication succeeds, a later update click can start normally.

#### Update available is not detected

Press **Check for updates** and read the Maintenance status and **Last checked** timestamp. HPVC queries the latest public GitHub release; Internet/DNS/GitHub API failures are reported in `input_text.hpvc_update_status`. A successful process exit is ignored rather than being reported as a failure. The automatic check also runs at Node-RED startup and every six hours. When notifications are enabled, a newly detected newer release creates one persistent **HPVC update available** notification; repeated checks of the same release do not create it again. If the installed HPVC version is newer than GitHub's latest published release, Maintenance reports that state explicitly and does not show the update button.

#### Update stops while restoring PV

Smart Update never replaces files or flows until the safe shutdown watcher confirms the post-disable engine evaluation and PV/HBC restoration lifecycle has completed. If that cannot be confirmed within the bounded wait, the update is cancelled before replacement. Check inverter limits/control availability and retry.

#### Smart Update says the managed package was not found

Smart Update intentionally requires `/config/packages/hpvc_config.yaml`. If HPVC is installed from a custom package path, use the manual upgrade procedure so the updater cannot create a second package definition beside the custom one.

#### Update fails after downloading

The updater validates the downloaded package, dashboard and flow before replacement. If managed-file or Node-RED deployment fails after replacement starts, it attempts to restore the previous managed files and previous saved managed-flow snapshot while preserving unrelated flows and then returns HPVC to its pre-update enabled state. HPVC entity-registry entries and `hpvc-data` are never deleted by Smart Update.

#### Smart Update requires a newer Home Assistant Node-RED integration

The downloaded HPVC flow can declare a newer `node-red-contrib-home-assistant-websocket` version than the live installed Node-RED module list (`GET /nodes`). Smart Update checks this before replacing any HPVC file or flow. Update the Home Assistant Node-RED integration manually, deploy/restart Node-RED if required, then run **Check for updates** and retry. HPVC deliberately does not rewrite shared palette dependencies automatically.

#### Custom/pasted dashboard was not updated

This is intentional. Smart Update overwrites `/config/hpvc_dashboard.yaml` only when that exact managed file existed before the update. A dashboard/view pasted into Home Assistant, or a dashboard stored under another path, must be updated manually from the new release.

#### Quick Reload still shows “Verifying installed version”

On v2.0.1, the automatic release check could run before Node-RED received the latest Home Assistant states. In **Developer Tools → States**, check that `sensor.hpvc_installed_version` matches the release, `sensor.hpvc_node_red_runtime_health` is `Ready`, and both `input_boolean.hpvc_update_in_progress` and `input_boolean.hpvc_update_reload_required` are `off`. If all four checks pass, press **Check for updates** once. Reinstallation is unnecessary for a stale message alone.

From v2.0.2, HPVC waits briefly for matching states before checking GitHub. If **installed v2.0.2 verified** remains visible, the local version check succeeded. Use **Check for updates** to refresh the GitHub status. If either flag stays on, the version differs or HPVC requests a restart, follow the activation recovery instructions below. Do not clear the flags manually.

#### HPVC stays Off after Quick Reload

HPVC resumes automatically only when it was enabled before the update. If it was already Off, Smart Update preserves that state. If it was previously On but remains Off after a successful Quick Reload, check the Maintenance status and Home Assistant logs before enabling it manually.

#### Quick Reload does not activate a future change

The Maintenance button uses `homeassistant.reload_all`, which reloads YAML domains that support reload and performs Home Assistant's basic configuration check first. If a future HPVC release explicitly requires a full restart for a non-reloadable Home Assistant change, follow that release's notes.

#### Quick Reload says Home Assistant restart required

Smart Update detected one or more HPVC-owned entities that are newly defined by the staged `hpvc_config.yaml`. Quick Reload waits up to 20 seconds for Home Assistant to expose them in the current states API. Readiness is based on entity existence only; an entity may legitimately be `unknown` or `unavailable` because of runtime inputs, and that does not mean the package failed to load. If a newly introduced package entity is still missing, HPVC deliberately does not restore its previous enabled state.

Restart Home Assistant. HPVC keeps the update activation pending and rechecks automatically after Home Assistant returns. The recheck is driven by durable transaction/readiness metadata and verifies the release tag, commit and transaction ID; it does not depend on human-readable status text. A transaction-bound activation lease prevents the automatic probe from overlapping a live Quick Reload attempt. If a process stops while the durable phase is `checking`, that phase becomes retryable only after its lease is stale. 

When all newly introduced package entities exist, HPVC restores the saved enabled/disabled helper while the update-activation gate is still on, verifies preparation, records durable activation completion, and reconciles final reload/status cleanup idempotently. Stale or duplicate results are ignored. If the restart does not resolve readiness, inspect `/config/packages/hpvc_config.yaml` and Home Assistant configuration errors; do not repeatedly press Quick Reload.

This mechanism is automatic for future HPVC-owned helpers and template entities across all template domains defined by `hpvc_config.yaml`; adding them does not require maintaining a separate updater dependency list or scanning arbitrary Node-RED references. Verified rollback also removes pending readiness metadata so an aborted update cannot leave stale activation requirements behind.

#### Update activation pending remains after the update already completed

Do not delete update latches or recovery files to force HPVC ON. A finalized durable transaction is reconciled by the updater's idempotent finalization path. Verify the transaction, readiness state and installed package, and allow periodic recovery.

If `transaction.json` is absent, HPVC can reconcile stale update helpers only when its running Maintenance tab, managed package and live HA installed version match, no local/destructive phase or uncertain lock is active, and both gate states are valid. If recovery is refused, preserve `/config/hpvc-data/update-recovery/`, the HA and Node-RED logs, and the support report. See [Smart Update recovery and rollback](01-installation.md#smart-update-recovery-and-rollback). Do not manually clear the gate until safe recovery and ownership have been verified.

### Manual upgrade / Node-RED flow removal

**Upgrading from v1.6.2?** Do not use the old automatic removal, Smart Update or Full uninstall. Follow the [manual upgrade procedure](01-installation.md#manual-upgrade).

#### Manual upgrade: remove and reinstall the HPVC Node-RED flows

On v2.0.0 or later with patched maintenance helpers, use **Settings → Maintenance → Manual upgrade → Remove HPVC flows** when the HPVC tabs need to be rebuilt but you want to keep the Home Assistant package, helpers/entities, dashboard and saved HPVC data. The action first runs the same safe PV/HBC shutdown verification used by Smart Update/Full uninstall, then removes only the five managed HPVC tabs, including **HPVC Maintenance v2.0.0**. Re-import the complete current `node-red/hpvc_flow.json` before enabling HPVC again.

After successful removal through the Manual upgrade action, Maintenance shows **Node-RED flows: Removed**. Once the supplied flow is re-imported and starts, it changes to **Ready**. If the HPVC flows were removed manually or the flow state cannot be confirmed, the dashboard shows **Not detected**. If automatic removal fails or leaves an inconsistent state, it shows **Needs attention**.

If a configured inverter is unavailable/unverifiable or cannot be confirmed at full limit, the Manual upgrade flow-removal action stops before removing any tab. Restore connectivity/readback and retry. If automatic tab removal itself fails, the persistent notification identifies the failure; no HPVC Home Assistant configuration or saved data is deleted by this Manual upgrade action.

### Uninstall troubleshooting

These automatic uninstall recovery instructions apply to v2.0.0 and later patched builds. Do not use the old automatic uninstaller on v1.6.2 or earlier unpatched builds. See [the upgrade warning](01-installation.md#manual-upgrade).

#### Automatic uninstall fails

Read the persistent notification first. The failure message includes the failing step/source when available.

- If the **Uninstall HPVC** button is still present, correct the reported problem and retry.
- If registry cleanup already removed the button, restart Home Assistant so the helper is recreated, then retry cleanup.
- Do not manually delete inverter configuration before retrying a safe-shutdown failure; HPVC needs that information to decide whether a restore is required.
- A safe-shutdown timeout leaves destructive cleanup unstarted so inverter configuration is not erased.

<a name="verified-uninstall-lifecycle-v200"></a>
#### Verified uninstall lifecycle

See [Verified uninstall lifecycle](01-installation.md#verified-uninstall-lifecycle) for finalizer, retry and completion requirements. Check the failure notification and finalizer log before reinstalling.

#### Release deployment and full uninstall

Back up before deploying. If Deploy stalls, inspect the Node-RED add-on log and verify the five Home Assistant event listeners use version 3 with the specified `eventType` filter. Do not deploy duplicated HPVC tabs. During uninstall, restart Home Assistant Core only when instructed; leave Node-RED running. If ownership or final verification fails, inspect `/tmp/hpvc-uninstall-final.log` and `/tmp/hpvc-uninstall-final.failed`; do not reinstall until remaining entities and tabs are checked. Never manually delete external integration entities.

#### Uninstall waits for PV restore

This can be normal while an inverter command or verification is still active.

- With configured and reachable inverters, HPVC waits for the active command and then restores configured full limits.
- With **no inverter configured**, uninstall treats PV restore as unnecessary and continues.
- With sleeping/offline/unavailable or otherwise unverifiable inverter control, HPVC does not treat the missing inverter as already restored. The watcher waits only within the bounded safe-shutdown window, then stops uninstall before configuration/flow removal and identifies the affected inverter(s). Restore connectivity/readback, verify those inverter limits are at their configured full values, and retry.
- If an HPVC-owned HBC negative-price override is still in an unresolved recovery state, restore/acknowledge that HBC state and retry.

#### WebSocket error: request requires a `type`

HPVC rebuilds a clean `config/entity_registry/list` WebSocket payload immediately before the entity-registry API node and uses the established per-entity removal payload for `config/entity_registry/remove`.

If this error appears with a modified/older flow, re-import the complete current v2.0.2 flow rather than rewriting the registry API node manually.

#### Node-RED Global Context Store is disabled

HPVC requires **Enable Global Context Store** on the Home Assistant server configuration used by the supplied Node-RED flow. The bundled server node ships with this enabled. If you replace or rebind that server configuration, verify the option remains enabled.

#### Automatic Node-RED tab removal is unavailable

This is a fallback/recovery case. A normal full uninstall removes the HPVC Node-RED tabs automatically. HPVC discovers its tabs by exact labels, not fixed/import-specific flow IDs.

Automatic cleanup tries:

1. local Node-RED Admin API;
2. direct Admin API with `SUPERVISOR_TOKEN`;
3. Supervisor ingress;
4. manual follow-up if none of those paths can remove the tabs.

If removal of Engine, Outputs or Reports cannot be verified, package deletion stops. After package deletion, the finalizer verifies removal of Inputs and Maintenance before requesting a Core restart. Check the failure notification and log before continuing.

See [Full uninstall](01-installation.md#full-uninstall) for the detailed behavior.

#### Reinstall restores old settings

full uninstall resets HPVC helpers to fresh-install defaults and waits 15 seconds for RestoreEntity persistence before entity-registry removal.

If an older or interrupted uninstall left stale values:

1. install/deploy the current complete v2.0.2 package;
2. run **Uninstall HPVC** again and let it complete;
3. restart Home Assistant after the final Maintenance tab disappears;
4. reinstall the matched v2.0.2 package.

A normal update intentionally preserves helper values; only the full uninstall performs the clean-reset sequence.

#### External release stays requested but acknowledgement turns off

HPVC protects the handoff with a strict **30-second** verification lease that is independent of the normal PV Cooldown cadence. While the external-release request is active, a 1-second safety scheduler retries verification work and proactively requests fresh verification at 25 seconds. Home Assistant revokes the lease when either heartbeat or verified evidence is 30 seconds old, missing, or appears to come from the future. 

The ordinary heartbeat does not refresh the verified timestamp. Check Node-RED health, stale-input messages, per-inverter readback freshness, pending write verification, and any open-loop Action/service adapter without an independent readback. Open-loop adapters intentionally block degraded acknowledgement.

#### Required sensor is numeric but HPVC reports it stale

HPVC checks communication freshness as well as numeric state. Power/inverter observations use `sensor.hpvc_source_freshness`, a Home Assistant template sensor that refreshes every 30 seconds and reads HA-core `last_reported` timestamps directly. Node-RED rejects the data if that snapshot itself stops updating, and it deliberately never uses `last_updated` as a heartbeat for constant valid values. Market/all-in price sensors have a longer scheduled-data window. Unknown freshness fails safe until Home Assistant supplies a valid report timestamp.

#### Disable remains pending after an inverter disappears

HPVC retains the original per-inverter restore obligations. Restore the missing inverter's numeric feedback and confirm its applied full-output limit; a healthy/full second inverter cannot prove that the missing one restored. Action/service adapters without independent readback remain unverified. If you intentionally replaced an obligated adapter, check the old physical device before re-enabling and starting a new disable attempt with the new configuration.

#### Inverter dispatch recovery required

This status means retained dispatcher state cannot be tied to a live call in the current Node-RED process. HPVC deliberately holds both inverter writes and maintenance. A timeout, re-import or clearing an error notification does not establish that Home Assistant cancelled its action.

1. Keep HPVC master control **off**. Inspect Home Assistant scripts, integration jobs and the Node-RED Action node. Stop and independently verify completion/cancellation of every outstanding HPVC inverter action. Check every configured inverter's actual applied limit through independent live readback; do not trust the HPVC command cache. If you cannot establish this, leave the dispatcher held.
2. Only after those checks, use Node-RED's global context sidebar to remove **only** `homePvControlAdapterScheduler` from the configured context store. Do not reset dispatch/generation counters, the runtime journal, ownership metadata or update-recovery files.
3. Deploy the complete current v2.0.2 flow and allow a fresh evaluation with master control still off. Confirm that any required full-limit restoration finishes and that fresh per-inverter readback proves completion before enabling control or retrying maintenance.

A full restart with volatile context cannot retain evidence of HA work that survives Node-RED. Perform the same independent action and limit checks before resuming after an interrupted call. Test your context provider and adapter completion behavior in staging; service acknowledgement is not hardware confirmation.

#### An adapter sequence is waiting for a service call

The dispatcher waits for the current Home Assistant call's success/error callback before issuing another inverter call. This prevents an old delayed main action from overwriting a newer restore. Inspect the Action node and integration for the unresolved service. Do not add an overlapping bypass or assume an elapsed timeout cancels a command already accepted by the integration. 

Identical restore requests reuse the live sequence, so the normal control timer does not restart a slow pre-action. Smart Update, uninstall and flow removal wait for this work even if a verification timer expires or an older Night Restore proof exists. After a warm partial deployment, the current call must still drain before fresh work proceeds. If the live lease cannot be established after a restart or replacement, follow [Inverter dispatch recovery required](#inverter-dispatch-recovery-required).

#### Additional maintenance recovery checks

<a name="maintenance-audit-correction-checks"></a>

- **Enphase maintenance refuses full-output confirmation:** verify the detected controller identity and the HPVC slot's configured Full Limit / Low Limit. DPEL `attributes.max` can be a sentinel-sized command ceiling and is not the installation rating. A legacy Percent-controlled DPEL slot with a 0–100-style Full Limit must be reconfigured with the real Watt rating before automatic maintenance.
- **Night Restore lost after restart:** verify the daily journal can be written/read; live state, journal and startup restoration now share global context. Test with PV asleep as well as at dawn.
- **Renamed Node-RED tabs** can be identified by their original tab ID and at least two matching function IDs. If importing regenerated the IDs, restore the original HPVC tab names for the installed version before maintenance. Back up your flows and resolve duplicate tabs or ownership errors before retrying.
- **Uninstall partially completed:** check `/tmp/hpvc-uninstall-final.failed`; the detached finalizer must verify both Inputs and Maintenance have disappeared. If it failed, inspect the remaining tabs and configuration before manual recovery.
- **Future Smart Update refused a Maintenance tab:** verify the downloaded tab labels match the release tag on all five tabs. A mismatched label is rejected by design.

#### Permanently unrecoverable inverter — manual reconciliation

Only for an inverter **removed from the active HPVC configuration** which cannot be physically recovered. First disable HPVC, verify that no inverter service call is pending, and identify the **original limit/readback entity** from the unresolved restore obligation. In **Maintenance → Unrecoverable inverter**, enter this exact entity and a specific reason (at least 12 characters), confirm permanent removal, then press **Record manual reconciliation**. HPVC rejects ambiguous identities, configured controllers, stale controller inventories and active dispatches. 

This action **does not verify or restore physical inverter power**; the operator is responsible for isolating/removing the equipment or correcting the limit outside HPVC. The original identity, reason, timestamp and explicit unverified status are recorded in the persistent runtime journal. Wait for the journal to finish saving before restarting Node-RED. Reconciliation is scoped to the original restore obligation; remaining obligations still block Smart Update, flow removal and uninstall. This is not a generic maintenance safety bypass.

## Advanced diagnostics

<details>
<summary>Advanced Node-RED and diagnostic troubleshooting</summary>

### Node-RED and advanced diagnostics

<a name="hpvc-node-red-runtime-health-v162-hotfix"></a>
#### HPVC Node-RED runtime health

The Maintenance health card now reads `sensor.hpvc_node_red_runtime_health` rather than trusting the persisted `input_text.hpvc_node_red_flows_status` flag. Each of the five HPVC tabs sends an independent heartbeat to a Home Assistant input_number every 10 seconds. Home Assistant computes the result itself, including after all Node-RED tabs are manually deleted:

- **Ready**: all five tab heartbeats are younger than 30 seconds.
- **Incomplete**: only some tabs report within 30 seconds.
- **Stale**: no tab heartbeat is recent, but at least one tab has reported previously.
- **Missing**: no tab has reported since the helpers were initialized.
- **Updating**: the HPVC update/reload-required flag is on.

After removing tabs, allow up to approximately 30 seconds (plus dashboard refresh) for health to change. `Ready` proves recent per-tab execution, **not** a full Node-RED flow-inventory or control-operation audit. The old status helper remains available for the existing uninstall workflow but is no longer authoritative for the health panel. HA templates refresh when the heartbeat entities change and at least once per minute; no Node-RED code is needed to mark itself Missing. During a first upgrade, Home Assistant must reload the updated `hpvc_config.yaml` to register the five new heartbeat helpers and template sensor. Do not use an `unknown` health reading as evidence that flows are installed.

#### The flow imports as five tabs

This is expected. Import the complete `hpvc_flow.json`; **Inputs, Engine, Outputs, Reports, and Maintenance** are all managed parts of HPVC and are designed to work together.

#### Deployment event listener compatibility

If startup or reload reconciliation does not run, verify the installed Home Assistant websocket palette version, deploy the complete matching HPVC flow and inspect Node-RED logs. Avoid editing individual event listeners.

#### No Write warning Insight appears

The plant write/settle lock is bounded by `max(120 seconds, 4 × cooldown)`; with the default 10-second cooldown it still releases after 120 seconds so HPVC can retry. Verification continues separately. An unresolved inverter write episode reaches the extended failure warning after `max(120 seconds, 12 × cooldown)`; with the default cooldown this is also 120 seconds. Retry writes do not reset that per-inverter episode, so a dead inverter can still reach the final warning. HPVC also warns after three consecutive unconfirmed supersessions for the same inverter.

#### Advanced diagnostic data is invalid or truncated

`input_text.hpvc_last_targets_json` is limited to 255 characters. When necessary, HPVC stores a smaller valid diagnostic object instead of truncating JSON mid-field.

#### Report shows a runtime data notice

Live grid, PV, and price values are captured when the report is generated, while decision and taper diagnostics describe the latest completed HPVC evaluation. A notice means those runtime diagnostics are old, mismatched in time, or not yet available; it does not change control behavior.

#### Repeated or truncated Battery telemetry Insights

For OmniBattery, purple charging restrictions and taper transitions describe normal native operation, not a controller fault. Red native telemetry, non-response, unknown curtailment or missing taper diagnostics indicate missing or faulty evidence. Recovery is recorded only after 60 seconds of continuous valid observations. A healthy startup does not generate a recovery event; missing SOC cutoffs or an incomplete automatic-battery roster suppress fleet-full and capacity events rather than assuming limits. The same provider-scoped events and colors are used in both the dashboard and HTML report (TXT uses text severity/category).

The flow records a Battery telemetry warning when a battery becomes unusable and a recovery after 60 seconds of healthy telemetry. Truncated `input_text.hpvc_insight_*` values are startup fallback data only; older duplicate rows disappear at the next local-midnight reset.

For deeper telemetry, cutoff, persistence, attribution, and report semantics, see [How it works](03-how-it-works.md).

### Node-RED latency or heap growth

If Node-RED becomes slow or memory continues to grow, confirm all five tabs match the installed HPVC version, then collect a fresh support report while the problem is present.

The runtime stores bounded diagnostics in the Node-RED global context key `homePvControlPerformanceDiagnostics`. It contains the latest cycle total, maximum and rolling average evaluation time, expanded per-stage timings for cooldown gates, battery-capacity learning, HBC charge priority, final-target calculation, transition logging, inverter service-call preparation and Insights/diagnostics, and—when the Function sandbox permits it—a memory sample no more than once per minute. No per-cycle timing or heap history is retained by this diagnostic.

If heap sampling reports unavailable, this only means `process.memoryUsage()` is not exposed to Function nodes in that Node-RED environment; HPVC control continues normally. The HTML and TXT support reports include the current timing and heap diagnostics, so attach a fresh support report when reporting a performance problem. Also include the Node-RED version, Home Assistant version, approximate entity count, and whether memory returns after garbage collection or continues establishing a higher baseline.

### Excessive Home Assistant action calls

HPVC deduplicates HPVC-owned status, reason, Insights, targets JSON and accuracy-diagnostics publishing and periodically forces a full dashboard refresh every five minutes. The support report Performance Diagnostics section now includes rate-limiter full/skip counters and the latest limiter reason. On large Home Assistant installations, individual Home Assistant Node-RED action/current-state nodes may still be expensive depending on the installed websocket palette; HPVC reduces how often its dashboard-only actions are invoked but cannot change the palette's internal state-cache implementation.

#### Percent target differs slightly from calculated Watts

This is expected when the writable percentage entity has a coarse `step`. HPVC uses the nearest representable percentage for normal targets. At the configured minimum it rounds upward when necessary, so the effective command never falls below the configured minimum Watt limit.

#### Action/service adapter does not control the inverter

Check that the action is written as `domain.service`, the fixed-data field contains valid JSON, and the value field matches the integration's service schema. If the inverter requires an enable switch, mode selection, trigger button, or heartbeat, put those calls in the per-inverter pre/post action arrays. Configure a numeric readback entity when available so HPVC can verify the applied limit. The readback must use the same unit as the configured Limit unit. 

If an action/service call itself fails, HPVC clears that inverter's cached command and retries on a later eligible cycle; check the persistent notification and Node-RED/Home Assistant logs for the rejected payload. Pre/main/post calls execute sequentially and stop on the first failed Home Assistant action, but HPVC does not insert built-in delays. Use a Home Assistant script when timed waits are required. The advanced JSON helper fields are limited to 255 characters.

</details>

## After installation or upgrade

### On-device verification checklist

After installation or an upgrade, check the following during normal, safe operation:

1. All five HPVC Node-RED tabs are deployed, the package and dashboard versions match, and required inputs and inverter controllers are ready.
2. Inverter limits and independent readback agree with the requested control action; no unresolved restoration remains.
3. Only the selected battery and EV sources receive HPVC coordination. Their setup messages, live status and Master Control switches reflect the intended configuration.
4. Changing providers pauses coordination and resumes it only after successful handover; a failed handover stays off.
5. If Insights is enabled, generate a fresh report and verify that the dashboard and report show the selected provider and relevant current-day activity.
6. After maintenance, verify operation and restored settings before re-enabling control.

Do not deliberately cause faults or run uninstall just to verify a live installation. If something fails, leave affected control safely disabled, keep the backup and collect a support report and Home Assistant/Node-RED logs.
