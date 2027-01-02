[← README](../README.md) · [Installation](01-installation.md) · [Configuration](02-configuration.md) · [How it works](03-how-it-works.md) · [Troubleshooting](04-troubleshooting.md) · [Inverter compatibility](05-inverter-compatibility.md)

# How it works

**Dispatch-time release safety:** exceptional PV increases carry a 30-second lease bound to the evaluation and selected configuration. The scheduler checks live core freshness and import pricing, mapped EV connection/ECO and current battery eligibility/capacity, including HBC evaluated taper/headroom and native OmniBattery taper/discovery gates. An expired or invalid lease is retired for normal reconciliation. Safety, night, uninstall and ordinary PV restoration are not limited by this exceptional lease.

### Contents

- [Normal PV control](#normal-pv-control)
- [Inverter adapters](#inverter-adapters)
- [Negative prices and Battery PV Release](#negative-prices-and-battery-pv-release)
- [EV ECO and solar priority](#ev-eco-and-solar-priority)
- [Safety and recovery](#safety-and-recovery)
- [Dashboard and accuracy](#dashboard-and-accuracy)
- [Insights and reports](#insights-and-reports)
- [Advanced runtime architecture](#advanced-runtime-architecture)

## Normal PV control

### Control overview

HPVC follows this execution order:

1. Capture one Home Assistant state snapshot.
2. Validate static configuration and runtime input readiness.
3. Evaluate the selected battery and EV sources, eligible demand, solar priority and ownership.
4. Determine price, import-recovery, cooldown, night, and negative-price modes.
5. Calculate and distribute inverter targets.
6. Make one authoritative minimum, restore, adjust, or hold decision.
7. Build inverter writes and publish status, Insights, diagnostics, and accuracy.
8. Generate reports only when the user presses Generate report.

Home PV Control calculates a target total PV limit and then distributes that target over all effective controller slots, including manual Number/Action-service adapters and auto-detected Enphase DPEL and OpenDTU/Hoymiles controllers.

The normal scheduled flow evaluation follows **PV Cooldown (2–60 seconds, default 10 seconds)**. Startup and configuration-helper changes trigger immediate evaluations; live grid, price, PV, battery, and inverter states are used on the next eligible evaluation cycle. Independent safety/recovery schedulers can also trigger work without waiting for the normal cadence.

### Input validation and startup safety

HPVC separates **configuration validity** from **live input readiness**.

- Invalid or missing configured entity IDs become **Configuration error** after the startup restore window.
- If a required grid, price or PV input becomes invalid, Node-RED pauses control and the Home Assistant safety automation switches off the master toggle. The automatic-resume latch identifies a safety pause: inverter limits are held rather than restored to full. A partial inverter outage is isolated; control pauses when no usable inverter remains.
- Node-RED keeps a 90-second **Waiting for inputs** restoration grace before escalating the status to **Inputs unavailable**. This grace changes fault/status escalation only; it never continues control on stale values.
- Numeric presence alone is not treated as communication health. A Home Assistant template sensor wakes every 30 seconds, reads each configured source directly from HA core, and publishes its current `last_reported` timestamps plus a snapshot epoch. Node-RED requires that snapshot transport to be current before accepting the timestamps. Grid/PV and independently readable inverter observations have a 180-second report-age limit; scheduled market/all-in price inputs use a 2-hour window. `last_updated`/`last_changed` are never used as communication heartbeats because a healthy constant value may legitimately remain unchanged. Missing, invalid, implausibly future, stale-source, or stale-snapshot evidence fails safe.
- HPVC resumes automatically only when it was disabled by this safety path and all required inputs have been healthy for 5 continuous seconds.
- During normal control, unavailable measurements are never replaced with invented `0 W` or full-limit values.

- Configuration-path existence is checked separately from live PV availability. The configured Solar entity must exist. `Inverters = 0` is accepted as a setup state, but it is deliberately not operational: HPVC requires at least one usable inverter control/readback path before the required-input gate becomes ready. Once an inverter is configured/detected, path existence remains required even during Night Restore. This catches mistyped/non-existent entity IDs without treating a valid sleeping inverter as a daytime-style telemetry failure at night.

For Night Restore Maintenance proof, Action/service inverters require a valid fresh numeric readback. Command-cache and startup-full assumptions are never accepted as full-output verification. Number-entity inverters may use their live numeric limit state.

Night Restore is the deliberate exception: after a valid low-PV transition has started, expected nighttime loss of PV-power or inverter-limit telemetry can be tolerated while grid and price safety inputs remain monitored. During daytime control an unavailable inverter is excluded independently; healthy inverters remain controllable. If all inverters are unavailable, control pauses. An unavailable inverter may still produce, so export control cannot guarantee the requested plant behavior while that inverter is unreachable.

### Control boundaries and validation

HPVC requires `Export Start < Target Export < Import Restore`, `Import Restore >= 0 W`, and each inverter minimum to be lower than its full power. Invalid static configuration, a required live-input outage, or the absence of any usable inverter switches off the HPVC master toggle and blocks writes. When configuration validity and all required inputs remain healthy for 5 continuous seconds, HPVC resumes automatically only if it was running before the fault. All-inverter unavailability pauses control; a partial outage is isolated. Automatic fault pauses hold existing limits. Explicit manual disable and verified maintenance use the full-limit restoration path.

### Dynamic limiting conditions

Normal export limiting is allowed when:

- market/export price is at or below the PV limiting price
- PV production is above Min PV for control
- grid power is more negative than Export Start
- cooldown has passed
- the combined total target differs from the current combined limit by at least the deadband

Import recovery and HBC battery charge priority may raise limits even when measured PV is below Min PV for control. This is intentional because an active inverter limit can itself suppress the measured PV value.

#### Import recalculation

When PV is already limited and grid import rises above Import Restore, HPVC recalculates upward instead of blindly restoring every inverter to full. For this recovery calculation it uses at least the current combined inverter limit as the available-PV baseline, so low measured PV does not prevent recovery.

### PV target calculation

```text
target_total = pv_power + grid_power - target_grid_power
```

Example:

```text
PV power = 2500 W
Grid power = -600 W
Target export = 0 W

target_total = 2500 - 600 - 0 = 1900 W
```

### Inverter target distribution

- **Degraded inverter control:** if one or more configured inverters are unavailable, HPVC continues with healthy units and applies grid-error correction to the controllable inverter-limit total. When an inverter recovers, the current total target is redistributed proportionally across available units using configured maximum-power weights; confirmation allows for the inverter command step.

- **Inverter recovery rebalance:** when an unavailable inverter returns, HPVC keeps the current total PV target but recalculates the available inverter limits from their configured maximum-power ratio. This prevents the temporary degraded-control split from becoming permanent. The rebalance is logged in Insights.

The total target is distributed from the live inverter limits while preserving direction: an increase never lowers an inverter and a reduction never raises one. Allocation is proportional to configured inverter capacity and redistributes only when an inverter reaches its minimum or maximum.

The deadband applies to the **combined plant change**, not to each inverter share. HPVC therefore keeps small proportional per-inverter shares once the total requested change is meaningful. Targets are whole watts, while decimal live limits are still reconciled accurately inside the allocator.

Example:

```text
PV1 full = 2000 W
PV2 full = 1000 W
Total full = 3000 W
```

PV1 receives 2/3 of the target and PV2 receives 1/3. With two equal 1500 W inverters, each receives 50%.

#### Per-inverter minimum power

Every inverter has its own `minimum_power`; HPVC never requests less than this value.

#### Plant-level deadband and proportional shares

Once the combined plant change reaches the deadband, proportional shares are retained even when an individual share is smaller than the deadband. Diagnostics mark those shares rather than discarding them.

### PV price hysteresis

PV limiting enters at or below the configured limiting price. Once active, it remains active until the market/export price rises above `limiting price + hysteresis`. If the market/export price becomes unavailable, HPVC follows the safe-pause policy and holds current inverter limits until the sensor recovers.

### Cooldown and deadband

Every inverter write starts the configured cooldown. The same **2–60 second** helper also defines the normal scheduled HPVC evaluation cadence (default **10 seconds**), while startup, settings and safety/recovery triggers can evaluate independently. During an active write cooldown HPVC sends no new normal PV-limit command until the write is eligible again. A newly started cooldown always takes precedence over an old cooldown that happened to expire at the beginning of the same runtime evaluation.

HPVC also keeps one authoritative inverter target in flight at a time. After a write, normal export/downward correction, ordinary restore, and HBC Charge Priority/taper releases wait until the live inverter-limit entities confirm the requested target and PV either moves materially in the commanded direction or a fresh PV observation shows that no measurable production response was physically required because the plant was already availability-limited. PV movement in the opposite direction does not release this lock. Three deliberate exceptions apply: an import-driven upward recovery may continue on healthy inverters while unconfirmed inverter(s) are frozen at their live limit; an external PV-release request may likewise restore healthy inverters toward full while a slow inverter remains under independent verification; and a user-requested safe master-disable restore bypasses the normal in-flight lock so configured inverters can be returned to full immediately. External release uses strict plant-wide verification for the first 90 seconds. If the request remains continuously active and one or more independently verifiable inverter readbacks are genuinely unavailable after that timeout, HPVC may enter degraded release only when every independently reachable inverter is confirmed at full **and** no reachable inverter still has pending write verification or physical-settling work. 

Every configured inverter is classified explicitly; an Action/service adapter without independent readback remains open-loop/unverified and blocks degraded acknowledgement instead of disappearing from the plant decision. A reachable inverter that is still below full always blocks acknowledgement. Degraded release reports all unavailable/unverified inverter capacity. While a release request is active, External Release verification is intentionally independent of the normal PV Cooldown cadence. A 1-second safety scheduler retries verification work when necessary and proactively requests fresh verification at 25 seconds. Home Assistant accepts the heartbeat and `verified_epoch` only while both are strictly younger than 30 seconds; future/clock-rollback timestamps fail closed. The ordinary heartbeat never refreshes `verified_epoch`, so a historical release status cannot remain acknowledged indefinitely. A bounded write timeout still prevents a permanently stale sensor from freezing protected control paths forever. Negative-price minimum protection remains the higher-priority safety action.

Deadband is evaluated at combined-plant level, so smaller proportional per-inverter shares are retained once the total change is meaningful. Daily Control Accuracy is separate: its 0–100 headline uses a side-aware, time-weighted normalized RMS excursion outside **Export Start…Import Restore**, normalized independently on the export and import sides. HBC Charge Priority has no sub-deadband full-restore exception.

### Large-command transient damping

HPVC keeps small target corrections responsive. Larger corrections are bounded relative to the configured total inverter range and applied in stages, with fresh plant feedback between stages. If the immediately preceding HPVC command was a large move in the opposite direction, the first reverse step is capped more conservatively. 

During HBC Charge Priority, the first observed loss of confirmed battery charging immediately starts a short bounded transition-settle window, overlapping the exit-hold period when applicable, so the independent battery controller can recover before HPVC reacts to the full transient grid error. These rules are plant-size-relative and do not depend on a particular inverter, battery model, or entity name.

Delayed inverter-limit motion remains associated with its originating HPVC command while that command is pending. If a newer HPVC command supersedes it, any progress already observed on the old command is retained for causal attribution so that the delayed HPVC response is not reclassified as a manual/external inverter change.

### Stable-input rate limiting

A lightweight 1-second scheduler checks whether the configured normal cadence is due; the actual scheduled HPVC evaluation interval follows **PV Cooldown (2–60 seconds, default 10 seconds)**. When the relevant live control inputs remain stable, HPVC can skip the heavier downstream evaluation. Active PV limiting continues to use the configured scheduled cadence. Grid, PV and Marstek battery AC-power changes use the same **20 W + 2%** significance thresholds, measured against the values from the **last full HPVC evaluation** so gradual changes accumulate until they cross the threshold. 

Battery SOC is normalized to whole-percentage changes for the stable-input hash; other control-relevant live states remain exact-match. With a configured cadence of 30 seconds or less, the stable-input guard forces a full evaluation at least every 30 seconds; at 31–60 seconds the next scheduled evaluation can occur later. Pending safety, write-verification, recovery, startup, settings, or adapter-heartbeat work always bypasses the limiter.

A confirmed **Night Restore** state is itself considered stable and no longer forces every scheduled wake through the full pipeline. HPVC continues to take the lightweight live snapshot when the normal cadence is due. If valid PV rises above the Night Restore recovery level (`max(25 W, threshold + 15 W)`), or a Night Restore recovery timer is already active, the limiter is bypassed so the 30-second recovery persistence is evaluated on the normal timer cadence. This preserves recovery responsiveness while allowing quiet overnight cycles to be skipped.

#### Helper publishing

HPVC keeps HPVC-owned dashboard/output helpers out of the stable-input rate-limiter hash and uses flow-context publication caches to avoid resending unchanged helper values. Status and reason publish on change, target JSON is limited to at most one changed publish per 30 seconds, accuracy diagnostics to at most one changed publish per 60 seconds, and Insight rows are written individually only when that row changes. A five-minute forced refresh keeps the dashboard synchronized after unusual external helper changes. These changes affect diagnostics/UI traffic only; PV control decisions and safety gates are unchanged.

#### Percentage target quantization

Percent-controlled inverter targets are converted to the entity's representable percentage step before per-inverter change detection. HPVC therefore compares the live limit with the effective command value, avoiding repeated writes of an already-applied percentage. The configured minimum Watt limit is never rounded downward.

Quantization preserves the engine's write permission: a held target cannot become writable merely because the readback falls between command steps. During import recovery, rounding also respects the current ceiling as a floor, so coarse Watt/Percent steps cannot reverse the upward correction. Authorized negative-price minimum protection retains its priority over ordinary cooldown.

#### Charge Priority release retries

Charge Priority releases additional PV only while usable battery headroom exists. If the batteries actually absorb the released PV, the control converges normally. If the plant does not absorb the release and export returns, HPVC can reduce PV again and retry a later release after the normal cooldown/full-evaluation cadence. This is intentional closed-loop probing rather than a guaranteed one-shot release; there is no long exponential backoff in v1.5.0 because that could delay useful battery charging when conditions recover. Repeated release/limit activity should therefore be investigated as a battery-acceptance, HBC-execution, telemetry, or plant-response issue rather than hidden by a long retry delay.

## Inverter adapters

### Generic inverter adapter pipeline

The control engine continues to calculate and distribute plant targets in Watts. The per-inverter adapter then converts the finalized target into the selected output mechanism. Number-entity adapters call `number.set_value`. Action/service adapters execute optional pre-actions, then the main service call with the dynamic Watt/Percent value inserted into the configured data field, and then optional post-actions. Each step waits for the previous Home Assistant action to complete successfully; any failure stops the remaining sequence. HPVC does not add an artificial delay, so integrations that require timed inter-step waits should be wrapped in a Home Assistant script. If an Action/service call fails, HPVC invalidates the optimistic command cache for that inverter, removes the failed item from the pending verification lock, raises a persistent notification, and allows the next eligible cycle to retry. 

When no cached Action/service command exists, HPVC performs one initial synchronization write so a fresh runtime cannot silently assume that the inverter is already at the desired limit. HPVC also fingerprints each adapter configuration; changing its method, action, payload, unit, range, step, readback or sequence invalidates the cached command and forces a new synchronization write. Action/service adapters can also refresh the current command at a configured interval for integrations that require a heartbeat. Initial synchronization and due refreshes are treated as pending runtime work, so the stable-input rate limiter does not postpone them; delivery follows the normal HPVC timer cadence.

A shared dispatcher keeps one inverter HA call in flight at a time. A newer target replaces that inverter's unsent sequence steps, waits for an already-sent call to finish, and then applies the newer target. Live control-ownership and adapter changes invalidate old continuations. Generation and dispatch identities prevent delayed or duplicate successes/errors from releasing a newer call or clearing its verification record. Unrelated inverter sequences still continue after a current action failure. The dispatcher never frees a call solely on an elapsed-time timeout: if an integration does not return success or error, investigate that service before allowing new writes. 

Identical pending sequences coalesce without changing their generation or verification clock, so control timers do not repeatedly cancel slow pre-actions. Warm partial Function deployment cancels unsent work but retains the in-flight barrier until its callback drains. A persisted or legacy busy lease whose in-process owner cannot be established enters **Inverter dispatch recovery required** and holds control and maintenance until explicit reconciliation. With volatile context, a full process restart cannot recover evidence of an HA action that outlives Node-RED; independently reconcile outstanding actions and actual limits before resuming after such an interruption.

Initial synchronization and heartbeat refreshes respect cooldown and pending-write holds. Their configured intervals do not override those gates.

A configured readback entity participates in normal write verification. Without readback, HPVC records command-state only and does not claim physical confirmation. The Daily Control Accuracy headline remains available, but physical Control attribution requires real readback; without it, controller-caused error may remain Other/unclassified and attribution coverage can be lower.

### OpenDTU / Hoymiles auto-detected adapter

The independent 60-second PV-controller registry refresh reads both Home Assistant's entity registry and device registry. For MQTT entities, HPVC accepts automatic OpenDTU discovery only when the entity's original role identifies the **non-persistent absolute limit**, the entity belongs to an OpenDTU/Hoymiles-looking device, and the live number exposes a Watt unit. A Number entity's control-range maximum is not used as rated inverter power. This avoids treating unrelated MQTT number entities, percentage limits, or persistent limits as automatic PV controllers.

The resulting adapter remains ordinary for allocation and dispatch: `adapter_kind = opendtu_absolute`, control method `Number entity`, and limit unit `Watts`. Registry discovery is cached outside the normal scheduled control loop, and the official `_limit_nonpersistent_absolute` entity-ID pattern remains a strict fallback when registry metadata is unavailable.

OpenDTU-specific verification is intentionally limited to evidence that improves correctness. A separate 30-second best-effort read-only request to `<configuration_url>/api/limit/status` caches `max_power`, `limit_relative` and `limit_set_status`. `max_power` is preferred as the inverter's rated/full output because the Home Assistant Number entity may expose a control range above nominal inverter power. If neither a live nor cached API value exists, HPVC requires the effective slot's manual **Full Limit**; without one the controller remains detected but is not eligible for limiting. 

When the API reports `limit_set_status = Ok`, HPVC can confirm an absolute-Watt command from `limit_relative × max_power` even while MQTT/HA absolute-limit readback is still catching up. If the API is unavailable or protected by authentication, normal Home Assistant readback remains valid and HPVC applies a **300-second minimum final verification window** for OpenDTU absolute-limit writes because OpenDTU documents that this readback can take around four minutes on some hardware. Smart Update, flow removal and full uninstall resolve OpenDTU rated power with the same API/cache/manual Full Limit precedence before verifying full output; they never substitute the Home Assistant Number control-range maximum.

### Enphase DPEL controller adapter

A complete Enphase DPEL entity triplet is paired from cached HA entity/device registry relationships (original integration roles first, suffix fallback only without registry relationships), refreshed independently every 60 seconds, and discovered from Home Assistant and added to the same runtime inverter list used by normal Number-entity and Action/service slots. One Envoy is one HPVC controller regardless of how many Enphase microinverters it manages. The generic allocator therefore does not need a separate Enphase branch.

Before an Enphase production-limit write, HPVC requires the DPEL enable switch to report `on` and the DPEL mode select to report `Production`. If either condition is false, the dispatcher sends **no corrective switch/select actions**, marks the controller for resynchronization, and defers the `number.set_value` write. DPEL mode and enable ownership remain with the installer/operator. A later evaluation must observe both conditions before the Watt command is dispatched. DPEL enable and mode are checked live at dispatch. If those permissions are no longer valid, the queued DPEL step is cancelled/resynchronized; mutable DPEL telemetry is not part of the plant-wide adapter-policy signature.

Once ready, write/readback follows the normal Number-entity path. Recovery, rebalance, cooldown, Night Restore and per-inverter isolation therefore remain shared with other HPVC controllers.

Auto-detected controller values are mirrored into the existing PV slot fields for a consistent configuration view; the runtime source remains auto-detected so this mirroring does not create duplicate manual controllers. For auto-detected controllers the dashboard presents Control method, Limit entity and Limit unit read-only. For Hoymiles/OpenDTU, Max power is locked when HPVC has a trusted API/cached rated maximum and remains editable when a manual rated value is required; Min power remains editable. For Enphase, Max power and Min power are always user-owned manual values and are never replaced or locked from DPEL Number min/max metadata. Manual Number controllers retain normal editable configuration fields.

## Negative prices and Battery PV Release

### Negative-price and Charge Priority completion behavior

The all-in-price sensor controls a dedicated override independently of normal market/export-price hysteresis.

#### Negative all-in-price state machine

A valid all-in price `<= 0` always holds each inverter at its configured minimum. If HBC is unavailable, **Enable Batteries** is off, or **Force charge at negative price** is off, HPVC stays in **PV only** mode and does not create a new HBC override.

Battery First rechecks HBC and HBC+ readings immediately before queued EV increases. HPVC skips the increase if battery power, SOC or the evaluated battery settings change. EV First and ordinary inverter restoration retain their existing behavior.

See [Negative all-in-price override](02-configuration.md#negative-all-in-price-override) for the detailed behavior.

With original HBC, when both permissions are enabled and the native strategy and charge-goal entities exist, HPVC saves the original HBC values and proceeds through confirmed phases: **Entering strategy → Entering goal → Active → Restoring goal → Restoring strategy**. It forces strategy `Charge`, then charge goal `batteries are full`; Charge Priority is off during this override.

A valid all-in price `> 0`, or disabling either HBC permission, starts restoration. If no forced HBC write was ever issued, the temporary override can be cleared directly. Once a forced write may have occurred, the confirmed restore sequence remains mandatory. An unavailable all-in sensor holds the current durable state rather than guessing an exit. PV-minimum protection continues independently until the all-in price becomes positive.

### HBC battery charge priority

The dashboard calls the existing HBC charge-priority active indicator **Battery PV Release**. This is a display-label change only: `binary_sensor.hpvc_charge_priority_active` and the inverter control logic are unchanged. **EV ECO PV Release** remains a separate indicator, and both may show On when their respective release conditions are active. For example, HBC may continue charging while a separate EV-specific PV release is active. Simultaneous On states describe controller decisions, not measured solar allocation or a guarantee that either load gets its preferred wattage.

When HBC executes `Charge` or `Charge PV` inside the normal PV-limiting price zone, HPVC can preserve or release PV for battery charging. It begins from the HBC request plus usable battery headroom; measured charging is required before the presentation state becomes **Active**, but not before below-90% headroom can be requested.

Below 90% SOC, usable headroom is the configured maximum charge power minus current charging power. From 90% upward, each battery contributes only a bounded taper allowance learned separately in five SOC bands. HPVC combines the usable headroom of healthy batteries, accounts for current grid export, and caps increases by inverter capacity and Charge Priority step limits.

Batteries are evaluated independently. A stale, unavailable, full, maximum-power, or otherwise ineligible battery is excluded without cancelling another healthy battery. Negative all-in-price mode has higher priority and keeps normal Charge Priority off.

##### Battery eligibility

For HBC 4.15.x, a battery contributes Charge Priority headroom only when its required power, SOC, maximum-charge-power, and RS485-control entities are valid. `select.marstek_mN_rs485_control_mode` must be `enable`. A battery can be excluded individually without blocking other eligible batteries.

#### Per-battery taper-only Charge Priority

HPVC evaluates high-SOC tapering per battery so one tapering battery cannot reduce the normal headroom of another battery below 90%.

Initial taper step caps are **15% of max charge power at 90–94%**, **10% at 94–98%**, and **5% at 98–100%**. After a taper increase, HPVC waits for a newer battery-power sample before allowing another increase for that battery.

Clean failed probes reduce that battery's unconfirmed taper allowance. Ambiguous or contaminated probes do not train the learned ceiling; they use increasing backoff instead. Probe and failure state is stored per battery and SOC band, and reaching the configured charging cutoff cancels any pending probe.

#### Charge Priority degraded operation and diagnostics

- A battery with unavailable or stale power/SOC telemetry is excluded independently. Charge Priority continues with the remaining healthy batteries, or is suspended when none remain. A transition-only Insight is written when a battery is excluded and when it recovers.
- Unavailable inverter readback excludes that inverter from allocation. Healthy inverters remain available; all-inverter loss pauses control. Transition Insights identify faults and recovery. Cached Action/service commands never mask a configured but failed readback.
- Each `sensor.hpvc_pvN_actual_limit` compatibility sensor remains expressed in **watts** and is derived from the configured writable limit entity; it is not a separate physical-feedback channel. For `Limit unit = Percent`, the template converts the writable entity's 0–100% state back to watts using that inverter's configured Full power. HPVC uses the same conversion internally for allocation and command-state verification, and honours the entity's percentage `step` when available so verification uses a representable effective Watt target. No extra actual-limit entity has to be configured.
- Charge Priority now exposes two separate states: whether Charge Priority is active and whether a PV increase is currently possible.
- The exact state/end reason is retained, including no headroom, export already consuming headroom, deadband, inverter maximum, full batteries, unsafe telemetry, or HBC no longer executing Charge/Charge PV.
- The support report includes a Charge Priority decision table and per-battery eligibility, SOC mode, headroom contribution, and exclusion reason.

The 90% SOC threshold changes headroom calculation from normal to taper-aware. It does not directly start or end Charge Priority.

##### HBC battery charge order

For multi-battery HBC, HPVC reads HBC's prioritized-battery helper and priority-change interval when available. Values must be valid whole HBC values; malformed live values are reported rather than rounded or clamped.

HPVC follows the same rotated priority order HBC uses while still combining usable headroom across healthy batteries. A remembered positive maximum charge power may bridge a short genuinely unavailable helper state, but malformed, zero, or negative live values contribute no headroom.

#### HBC Charge Priority coordination

HBC remains the fast grid-balancing controller during Charge Priority, while HPVC manages the available PV ceiling. After HPVC raises inverter limits for Charge Priority, it starts a **15-second response window**. During this window, normal HPVC export limiting is suppressed so HBC can adjust battery charging from live grid-power feedback without HPVC issuing an immediate opposite correction.

Outside the response window, export limiting remains suppressed while Charge Priority is engaged, confirmed battery charging headroom remains greater than the HPVC deadband, and the persistent-export fallback has not activated. If grid export stays beyond **Export Start** continuously for **30 seconds** while usable headroom still exists, the fallback activates and HPVC may reduce PV. The timer resets as soon as export returns above the Export Start threshold or Charge Priority/headroom is no longer applicable.

The support report exposes the response-window state, persistent-export age, fallback state, and export-limiting suppression state explicitly under **HBC & Battery Diagnostics**.

##### Charge Priority state entity

At runtime, `binary_sensor.hpvc_charge_priority_active` reflects whether HPVC is actively giving battery charging priority over normal export-target control.

When active, HPVC may release additional PV only while eligible battery headroom exists. When the charge-priority condition ends, HPVC returns to normal export control and applies the usual inverter, cooldown and safety rules.

For the entity definition, dashboard use and configuration details, see [Configuration → Charge Priority states and state entity](02-configuration.md#charge-priority-states-and-state-entity).

##### Tiered battery telemetry freshness

Battery power uses tighter freshness while actively charging/discharging and a wider idle allowance. SOC has a longer age allowance and may be corroborated by recent battery-power activity or a real device heartbeat. Unknown, unavailable, non-numeric, or implausible values remain invalid.

A stale battery is excluded independently. Recovery requires stable healthy telemetry before the battery is admitted again, preventing rapid state flapping.

##### Marstek cutoff-aware battery telemetry

HPVC reads each battery's charging and discharging cutoff capacities. The pair is valid only when both are numeric and the discharging cutoff is lower than the charging cutoff.

At or above the charging cutoff, a battery contributes 0 W charging headroom and any taper probe is cancelled. An idle battery already at its charging cutoff can remain conservatively classified as full while its numeric SOC and power states stay available. The discharging cutoff does not receive this indefinite freshness exception.

#### Battery charge-priority diagnostics and safeguards

Each battery needs valid AC power, SOC, charging/discharging cutoffs, and—when used for HBC 4.15.x control—RS485 mode `enable`. Negative AC power means charging. Maximum charge power must be positive; a remembered positive value may bridge a genuinely unavailable helper for up to 30 minutes, but malformed, zero, or negative live values contribute no headroom. Invalid telemetry excludes only that battery. If none remain usable, Charge Priority pauses until at least one battery has been healthy for 60 seconds.

#### HBC strategy integration

HBC remains the battery-strategy controller. The dashboard exposes HBC's own strategy selector, while HPVC reads `input_text.house_battery_strategy_active_sub_strategy` as the executing state. HPVC does not force HBC's normal main strategy to `Dynamic`; only an executing `Charge` or `Charge PV` state activates Charge Priority. Other valid values such as `Self-consumption` remain valid execution states without activating Charge Priority.

**Enable Batteries** is the master permission for HPVC to control charging in HBC. Normal Charge Priority uses HBC's executing `Charge`/`Charge PV` state only inside the normal PV-limiting price zone. Negative all-in-price mode is separate: PV minimum is always enforced, while forced HBC charging occurs only when **Enable Batteries** and **Force charge at negative price** are both on and the native override entities exist.

Battery freshness, SOC cutoffs, RS485 state, and charge-power capacity determine whether each battery can contribute headroom. An ineligible battery is excluded independently so healthy batteries can continue.

#### HBC+ native strategy arbitration

See [HBC / HBC+ setup](02-configuration.md#hbc--hbc-integration) for compatibility and runtime requirements.

See [HBC / HBC+ integration](02-configuration.md#hbc--hbc-integration) for the detailed behavior.

<a name="v200--optional-omnibattery-coordination"></a>
### OmniBattery coordination

The OmniBattery adapter reads normal_balance_protection from the verified native integration status sensor and checks the automatic-battery names against its per-device entries. Explicit voltage zone or latch means active taper; enabled taper with missing voltage/flags, unknown names or unavailable source is unverified. Since the native demand is aggregate, one active/unknown automatic battery conservatively vetoes additional battery release and discovery for the fleet. Native taper disabled is not a veto. The discrete state wakes evaluation, and the same adapter rechecks eligibility at queued dispatch and retry. Ordinary control is unchanged. Verified active taper with no measured charging relinquishes a fictional battery demand reservation; actual taper charging and unverified taper evidence retain the Battery First reservation when otherwise competing. Native taper start/end and diagnostic loss/recovery are provider-scoped events; missing evidence never produces a false taper end. HTML and TXT include native voltage, BMS cutoff and charge-limit data where available.

<a name="v200--universal--manual-battery-coordination"></a>
### Universal / Manual battery coordination

Manual batteries normalize AC watts to positive discharge, negative charging. Each configured battery has its own demand, measured charging power, SOC, maximum power and charging target. Explicit demand may start a bounded release; automatic mode only reacts to measured charging. Verified headroom is the sum of per-device effective limits minus measured charge, excluding unavailable, full or native-tapering batteries. Near-target/high SOC uses a conservative 25 W per-battery headroom contribution and no idle probe; aggregate requests are capped at 100 W per evaluation and use the existing export threshold, deadband, price, cooldown, write verification and inverter constraints. Every queued exceptional write revalidates mapping, selected/committed owner, telemetry and headroom. No HBC strategy or battery commands are sent. Battery First blocks EV release on verified competing manual demand or unknown manual evidence. Ordinary PV limit/restore and negative-price safety remain unchanged.

## EV ECO and solar priority

### EV ECO PV-priority coordinator

The EV ECO release path reuses HPVC's **existing** inverter scheduler, single final decision and inverter write/verification pipeline. It is not a second EV charge controller or a second battery controller. EVCC, EV-Control Pro, OmniBattery and Universal / Manual are alternative **data/coordination sources**, and HBC continues to manage its own battery entities and charge strategy.

1. Evaluate normal price-based PV control and sensor/inverter safety.
2. Check **Enable EV ECO**, the selected valid source, EV mode, connection/charging state and measurement freshness. A detected source is not in itself an EV request.
3. Apply selected **EV first / Battery first** priority. Battery First checks the selected battery provider’s verified claim and measured charging independently of the Enable Batteries permission; uncertain competing evidence can block additional EV release. Only *eligible additional EV-specific PV release* is blocked during battery priority; this cannot physically throttle an already charging EV.
4. Apply the source's release contract and the ordinary HPVC final PV action, cooldown, price veto, readback and other safety gates. If neither load can use released PV, the normal price-based limit can resume, subject to any outstanding HESC full-PV request.

**Manual:** When eligible but charging is idle, the bounded availability discovery can briefly release PV (**60 s** exposure, then **120 s** normal regulation) to let the external charger decide whether to start. Discovery can export energy and does not guarantee EV startup. After validated charging begins, the existing **30 s** stabilization and bounded progressive limit adjustments apply. Never infer available solar from unused inverter capacity alone.

**EVCC:** HPVC observes EVCC's state or read-only API snapshot and coordinates eligible PV release. **EVCC owns charging-current decisions**, including minimum-current/phase, import allowance and native battery priority where configured. HPVC never issues parallel EV current commands.

**EV-Control Pro and OmniBattery:** See the provider-specific release contracts below.

**Price protection:** The configured **all-in import price <= €0/kWh** rejects EV-driven full-PV release, leaving normal HPVC negative-price limiting in charge. These priority states are authorization for PV output, **not measured watt allocations** to consumers. A three-phase EV with a 6 A minimum typically needs about 4.1 kW; lower solar availability alone cannot guarantee a solar-only charging session.

The simplified edition does **not** send temporary HBC battery caps, require external unmet-EV-demand proof helpers, or activate shadow solar-budget writers. HBC measurements are used passively. Live charger/inverter validation remains required.

#### EV-Control Pro release contracts

**EV-Control Pro (HESC):** HPVC preserves the binary full-PV request and verifies actual full inverter setpoints before acknowledging, with the original lease expiry and safety revocation. A partial release is not a full ACK. Adaptive instead requires independent HESC solar control (Use HPVC off), fresh measured charging power for one or two controlled cars and a unique eligible ECO release owner; it never relies on or asserts the legacy acknowledgement. HPVC sends no EV charging commands. Native HESC forecast start power and fresh per-car plan-power estimates are used when verified; missing/ambiguous values fall back to the existing manual bounds. The native start threshold is used during discovery, not as a minimum measured load during charging. Source or limit changes invalidate queued release authorization.

#### Native OmniBattery EV discovery

Native EV startup uses its own bounded discovery lease within the existing evaluation and progressive writer. The 60-second native solar confirmation starts only once the measured native budget (after OmniBattery’s margin and battery priority) meets the configured minimum; HPVC allows 90 seconds of response time, and ends discovery after no progress or a hard 20-minute limit, followed by 120 seconds of normal recovery. The existing cooldown and 50–500 W adaptive steps remain authoritative; a 200 W solar/measurement margin is not a charging-current command. Native restricted positive solar charging immediately tracks measured draw rather than seeking full startup allowance. Legacy Manual/EVCC discovery and HESC acknowledgement remain unchanged. Registered charger-only topology is positive no-battery evidence; missing telemetry is not. Known discharge-only status labels can accompany a valid positive battery demand; verified charge blockers remain authoritative.

### Provider handover and ownership

Automatic handover uses a committed battery provider and a fresh post-disable Node-RED witness. New exceptional permits are rejected until the selected battery provider equals the committed one (or Disabled); previous queued authorizations are invalidated by policy signatures. The witness verifies the matching selection and switch session, quiescent inverter adapter/verification work, no outstanding HBC override for battery handover and no external request/lease for EV handover. Destination runtime authority and HA configuration are checked again before an earlier ON preference can be restored. Interrupted, stale, invalid or timed-out handovers remain OFF. Ordinary inverter control, minimum and safety restoration are independent.

HBC removal detection checks the local master mode, selected/executing strategy, Node-RED readiness, battery count and charging helper against the fresh HA snapshot. Only absent or explicitly restored/unavailable registry placeholders can establish absence when leftovers exist. A loaded or uncertain controller still vetoes exceptional release; the same check runs immediately before queued dispatch/retry. HBC measurements alone do not prove a loaded controller.

Provider selection is independent of inverter control and EV source selection. Enable Batteries gates active release for both HBC and OmniBattery and is rechecked at queued dispatch; passive observation, ownership protection and ordinary minimum/restore paths remain separate. A Home Assistant registry-owned snapshot feeds the same HPVC engine and report paths; fresh live values are checked again before native release. HBC's existing algorithm remains the HBC branch. The native battery branch does not run HBC taper/learning or strategy writes; it uses verified positive native demand and bounded headroom, or a separately gated 100 W idle discovery probe. Unknown or blocked native demand is not a request. Ownership is checked per battery and EV lane at evaluation and again at dispatch/retry. The limiter wakes on meaningful provider/state changes rather than unconditionally on each native cycle. Native EV ECO uses the existing progressive PV allowance path, with source checks, price veto, battery priority, configured wattage bounds, cooldown, and existing inverter safety. OmniBattery alone controls its managed charger and batteries. Current native aggregate measurements are not retroactive per-battery attribution and do not establish AC energy balance without an opt-in verified AC battery meter. See [configuration](02-configuration.md#omnibattery-21-setup).

## Safety and recovery

### Restore and recovery

PV is restored to full power when the market/export price rises above the limiting price plus exit hysteresis, or when measured PV remains at or below the Night Restore threshold for 120 continuous seconds.

Actual PV is authoritative for Night Restore; `sun.sun` is supporting context. After Night Restore is confirmed, HPVC restores available inverter limits to full and suspends normal PV calculations. Expected nighttime disappearance of PV-power or inverter-limit telemetry is then tolerated, while grid, price, configuration, HBC, diagnostics, and reports continue.

Night Restore can start only from a fresh numeric low-PV measurement with a valid HA freshness snapshot. A retained stale zero is unavailable evidence and cannot start the timer. If PV telemetry disappears after the timer has started, **Night Restore pending** preserves the bounded transition and may complete only when `sun.sun` also reports `below_horizon`; otherwise normal strict validation returns.

Night Restore ends only after fresh numeric PV stays above `max(25 W, threshold + 15 W)` for 30 continuous seconds. Any dip back below that recovery level resets the timer.

### Safe disable, external PV release and uninstall shutdown

#### Safe disable

HPVC retains a compact runtime diagnostic for the most recent disable-restore attempt. This does not add another Home Assistant helper; it exists so a support report generated after HPVC reaches `Disabled` can still show whether PV and an HPVC-owned HBC override required restoration and whether that restoration completed.

A master-disable transition is handled as a short shutdown/restore sequence rather than an immediate write stop. If HPVC still owns a reduced PV limit, the engine keeps only the restore path alive, bypasses the ordinary cooldown for that shutdown restore, commands the configured inverters back to full output, and allows any HPVC-owned negative-price HBC override to restore. After those owned states are released, the next evaluation settles at `Disabled`.

Manual disable retains the configured inverter obligations until each is independently observed at full and relevant dispatched calls have drained. If a device disappears, the remaining reachable devices cannot satisfy its obligation; HPVC keeps restoration unresolved and retries when feedback returns. An Action/service command cache without real readback cannot prove completion. Intentionally removing or changing an obligated adapter also leaves the original obligation unresolved; check that physical device before re-enabling and starting a new disable attempt with the replacement configuration.

If HPVC cannot access a usable configured inverter control path, it does not invent a successful restore. The runtime status/reason remains diagnostic so the condition is visible in the report.

#### Full uninstall safe-shutdown

Full uninstall uses the safe-disable/verification machinery. It first disables only the master, evaluates afresh and waits for active writes to finish. The independent watcher requires verified full limits for every configured inverter and release of any HPVC-owned HBC override. No configured inverter means no PV restoration obligation. Unverifiable inverter paths cause bounded safe abort rather than removal.

Only after these checks may helpers be reset and persisted for 15 seconds before owned registry, flow and file cleanup. The explicit current/approved-legacy ownership allowlist is validated against all deterministic package IDs and unique IDs. See [Full uninstall](01-installation.md#full-uninstall) for the complete sequence, finalizer, restart and cleanup.

#### Smart Updater safe replacement

Smart Update reuses verified safe shutdown, without uninstall-only reset or cleanup. It preserves helper values, history and reports. The [installation guide](01-installation.md#smart-update) is the authoritative update and recovery procedure.

- A detached Node.js updater validates the immutable release files with a complete YAML parser, verifies the live palette version, checks Home Assistant configuration and merges only HPVC tabs using the Node-RED revision protection. Pre-install failure leaves the prior installation unchanged and the saved master intent intact.
- A same-filesystem, atomically published `/config/hpvc-data/update-recovery/updater.lock` with flushed ownership metadata prevents concurrent writers. Incomplete ownership is busy; recovery of a dead owner is serialized by `updater.reclaim.lock`. A second process exits without mutating the active owner's state.
- Activation inventories use explicit `default_entity_id` metadata. Quick Reload checks newly introduced entity existence (up to 20 seconds), not whether a restored state is already numeric; runtime sensor gates handle readiness. The transaction-bound activation lease prevents overlapping manual/periodic attempts, and heartbeat verification prevents stale attempts from publishing delayed failures or undoing newer finalization.
- Saved master intent is prepared while the reload gate is still active; successful publication is acknowledged durably before idempotent final cleanup. Interrupted/unacknowledged terminal outcomes may be republished only after installed/prior state verification. Completed outcomes are not replayed, and incomplete transactions remain gated. `awaiting_quick_reload` is user-authorized.
- Missing-transaction recovery is separate and conservative. The running Maintenance tab supplies the expected version; the scoped managed package marker and live HA installed version must match it. Unknown gate states, mismatches, active transactions or uncertain locks block reconciliation. The reload gate is cleared last, after confirmed in-progress clearing. See [Smart Update recovery and rollback](01-installation.md#smart-update-recovery-and-rollback); do not bypass the activation gate.

For detailed prerequisites, supported paths, revision-safe rollback and restart requirements, see [Smart Update recovery and rollback](01-installation.md#smart-update-recovery-and-rollback) and [Quick Reload](01-installation.md#quick-reload-package-entity-readiness).

#### Smart Update recovery and rollback

See [Installation → Smart Update recovery and rollback](01-installation.md#smart-update-recovery-and-rollback) for transaction, revision, rollback and recovery behavior.

#### Manual upgrade / flow removal

**Remove HPVC Node-RED flows** reuses the same verified safe-shutdown gate as Smart Update and Full uninstall, but its destructive scope is limited to the five versioned HPVC Node-RED tabs. It does not reset helpers, remove entity-registry entries, delete `hpvc_config.yaml`, touch the dashboard, or delete `hpvc-data`/history/report files.

After safe shutdown is confirmed, HPVC launches a detached remover before deleting the tabs, so removing the Inputs tab cannot terminate its own cleanup. The detached process verifies that all five managed HPVC tabs are gone and publishes a persistent success/failure notification. HPVC remains disabled until the flow is re-imported.

#### External-release handshake

An external controller requests release with `input_boolean.hpvc_external_release_request`. HPVC remains enabled. Safety/minimum-price and HBC transition states retain priority. If an older inverter command is still in flight, HPVC allows healthy inverters to continue restoring toward full while the inverter(s) that have not confirmed the previous command stay frozen at their live limits under independent verification. For the first **90 continuous seconds** of a request, `binary_sensor.hpvc_external_release_active` remains strict and turns On only after every configured inverter is independently verified at full output with no unresolved plant-wide verification. 

If one or more independently verifiable inverter readbacks are still genuinely unavailable after 90 seconds, HPVC may turn the acknowledgement On in **degraded release** only when every independently reachable inverter is confirmed at full, no reachable inverter has pending write verification/settling work, and no configured adapter is open-loop/unverified. A reachable inverter that is still below full always blocks acknowledgement. The runtime reason and Today’s Insights identify the unavailable inverter(s) and the configured PV capacity that could not be confirmed. **If HPVC is disabled, the acknowledgement remains Off even when the plant is physically at full output; external controllers must not wait for an acknowledgement unless HPVC is enabled.** Open-loop Action/service adapters without a real readback may control output but do not qualify as independently verified reachable inverters and are not silently treated as unavailable for degraded acknowledgement.

While the acknowledgement is On, normal HPVC PV curtailment is suspended but HPVC continues evaluating its safety and ownership states. The acknowledgement is **not latched**: a higher-priority state such as Night Restore, Night Restore pending, a configuration/input safety halt, or another ownership/safety transition can clear it while the request remains On. When the request is removed, the acknowledgement clears and normal PV control resumes on the next evaluation. A requester should start its own handover/charger timer only after the acknowledgement turns On and should tolerate the acknowledgement being withdrawn later if a higher-priority safety state takes over.

#### Slow inverter write isolation

When an inverter has not yet confirmed a previous command, HPVC keeps normal export/downward control locked. If the grid is importing above the configured restore threshold and the requested PV movement is upward, HPVC may continue with the healthy inverters: the unconfirmed inverter is frozen at its live limit and the available increase is redistributed over the remaining inverter headroom. The temporary total target is capped at the output that those healthy inverters can reach.

Safe master-disable restoration is higher priority than this normal write lock and sends the configured full-limit targets immediately, followed by normal verification/retry.

#### Per-inverter health and automatic recovery

HPVC keeps internal runtime health for each configured inverter: **Healthy**, **Unconfirmed**, **Slow**, **Unavailable**, or **Recovered**. This does not create additional Home Assistant helpers or dashboard cards.

A temporarily unavailable inverter is removed from the active allocation set instead of being treated as a plant-wide required-input failure. The remaining healthy inverters continue normal control using their own live limits and configured capacity. If every configured inverter is unavailable, HPVC pauses PV control until at least one valid inverter path returns.

When an inverter becomes available again, HPVC marks it **Recovered**, returns it to the active allocation set, and reconciles it with the current plant target on the next safe control cycle. For Action/service adapters, the optimistic command cache is invalidated on recovery so HPVC reissues the target rather than assuming the previous command is still valid. Health transitions are surfaced through Today’s Insights.

### Persistence and safeguards

User-configurable Home Assistant helpers omit `initial:` values so Home Assistant restores user changes after restart. The transient helpers `input_boolean.hpvc_report_ready`, `input_boolean.hpvc_report_generating`, and `input_boolean.hpvc_negative_override_fault` use `initial: false` so stale transient state is not restored. The negative-override fault helper intentionally resets to `off` on Home Assistant restart; Node-RED re-derives and, when required, reasserts the effective fault state from the persisted negative-price override journal during startup recovery. First-run defaults are applied only while `input_boolean.hpvc_defaults_applied` is off.

The diagnostic market/export price sensor is `sensor.hpvc_diag_market_export_price`. Existing installations that previously used `sensor.hpvc_diag_market_price` must update dashboard or external references and may remove the old entity from the Home Assistant entity registry after confirming the new sensor is available.

A Home Assistant first-run automation applies the shipped defaults only when `input_boolean.hpvc_defaults_applied` is still off. A separate one-time marker seeds **Force charge at negative price** to **On** when the setting is first introduced, including upgrades. The seed check also runs after reload without resetting an already-seeded choice. After the marker is set, normal restarts and reloads preserve the user's choice; **Restore defaults** turns the option On again.

#### Persistent current-day journal

HPVC stores current-day Insights, Power Control history, Daily Control Accuracy, and the durable negative-price override in `/config/hpvc-data/runtime-history.json`. Writes use a temporary file plus atomic rename so a partial journal is not promoted as valid state. The periodic journal check runs once per minute instead of on the normal control cadence, reducing shared Node-RED load and disk activity; safety-critical negative-price override changes still request immediate persistence through their dedicated path. 

If the temporary filesystem write itself fails, a scoped recovery path clears the active-write guard; the normal 60-second persistence cycle can then retry instead of leaving later journal writes blocked until Node-RED restarts. The retained runtime stores are explicitly bounded: inverter command history keeps the latest **12** entries, Power Control/activity history keeps at most **3,000** rows, and the current-day Insight journal keeps at most **1,000** entries. The dashboard publishes only the latest **10** Insights from that bounded journal.

The negative-price override uses an additional persistence barrier: original HBC values must be durably published before the first forced HBC write is allowed. On restart, the journal is schema-validated and restored before runtime evaluation resumes.

Routine accuracy-counter changes are batched to reduce unnecessary storage writes; safety-critical override changes are persisted immediately.

#### Daily history and accuracy restoration

- Today’s Insights and Power Control activity are scoped to the calendar day in Home Assistant's configured time zone.
- The journal survives Home Assistant restarts, Node-RED restarts/deploys, and re-importing or reinstalling the HPVC flow.
- Daily Control Accuracy current accumulators are restored from the same journal before normal calculations and journal writes resume. Time/causal continuity is deliberately **not** restored: the first eligible sample after restart starts a new interval using the learned scheduled runtime cadence and cannot be causally compared with the pre-restart sample.
- Yesterday’s entries and accuracy are never restored after midnight in the Home Assistant time zone, even if the Node-RED/container local time zone differs.
- Startup initialization creates the journal before the first read, preventing a clean-installation `ENOENT` message.

#### Insight deduplication and grouping

Battery telemetry and HBC safety warnings are transition-based. A changing age value does not create a new warning. The same active fault remains represented by one Insight until telemetry has been continuously healthy for 60 seconds, at which point a single recovery Insight is recorded.

The dashboard and generated HTML report use the same consecutive grouping rule. Identical activities that occur directly after one another are shown once with an occurrence count such as `×5`; any different Insight closes the run. The downloadable TXT report intentionally keeps every raw Insight event as its own row, so it remains lossless even when HTML is compact. Both representations are derived from the same shared report model.

For original HBC, the strategy and charge goal are persisted before the first forced HBC write. If either entity was initially unavailable, the values captured after recovery receive a new persistence token and a second acknowledged journal write before forcing can continue.

### Battery telemetry freshness

- Battery freshness: the existing 30-second source freshness snapshot includes M1–M6 AC power and SOC last_reported timestamps and values. Valid recent matching snapshots supplement legacy change timestamps in battery eligibility and physical attribution; unchanged values can be confirmed without new entities. Existing timeouts and recovery delay remain. Same-cycle single-battery HBC safety duplicates are consolidated; distinct or multi-battery faults remain visible. HA reports must originate from genuine device reads; cached republishes cannot prove device communication.

#### Unchanged readings

Home Assistant may receive repeated identical values without advancing a sensor’s report time. HPVC checks the following evidence before accepting an older reading.

| Source | What must still be current |
| --- | --- |
| HBC+ health | The native MQTT health sensor must remain available and report `ok` or `warning`. After 150 seconds without a new health timestamp, HPVC requires a controller heartbeat received within 150 seconds. The stale-heartbeat alarm must remain off. |
| OmniBattery battery status | An older `balanced` state with zero requested power can show **Idle (measured)** when the same system reports a current battery count and zero charge and discharge power. This cannot initiate battery PV release. Battery First continues to reserve priority until the status refreshes. |
| OmniBattery EV | Stable plug, online and fault indicators must match the same charger’s registry snapshot. Control status and actual power must both be fresh. A fault or disconnection prevents EV release. |
| Universal / Manual batteries | In automatic mode only, a 0 W reading can be confirmed by fresh SOC from the same device. Explicit strategy requests still need fresh power. |
| EV-Control Pro Adaptive | For 0 W only, the same car must have fresh input-validity, connection and solar-mode reports that agree with the underlying charger readings. |

The battery and EV exceptions above require corroborating reports within 120 seconds. HBC+ uses its separate 150-second limit. Original HBC, EVCC, Manual EV and EV-Control Pro Full PV release retain their existing checks.

## Dashboard and accuracy

### Dashboard monitoring and price intervals

Provider-specific live cards and badges are read-only views. OmniBattery uses a single HBC-style entities card with individual names, SOC and power for up to six devices, plus a conditional list for larger fleets. Taper information remains in Insights and reports, not the live card; its control protection is unchanged. The native battery overview uses the existing registry snapshot and verified role timestamps, reporting aggregate power and SOC and registry-owned individual battery SOC/power. Individual AC readings are labeled AC power; a native battery-power fallback is labeled Battery power and is not inferred AC telemetry. Ambiguous, missing or stale readings remain unavailable. HBC content and its price chart are shown only for HBC. OmniBattery’s matching price chart reads the registry-owned native daily operation timeline, using the public 2.1.0 `series.price_per_kwh`, `local_date`, `timezone` and available `extended_horizon` fields rather than the internal interval grid; missing intervals are omitted, and the repeated daylight-saving interval is shown once rather than fabricating a second price. The snapshot stores only device/source IDs for these displays. The generic historical power graph remains available for passive monitoring.

### Runtime diagnostics

`input_text.hpvc_last_targets_json` stores the compact latest-calculation JSON used by diagnostics and support reports.

#### Power Control timeline

Power Control records meaningful mode transitions and periodic stable-state heartbeats for the current local day. Modes describe actual control influence, including **Normal**, **PV Limited**, **PV Restore**, **Charge Priority**, **Charge Priority + PV Limited**, and **Paused/Fault**.

Activity rows retain the action that caused a real inverter write, so report summaries can distinguish reductions, upward adjustments, restores, and Charge Priority releases. HBC-only safety pauses keep the underlying PV mode and add **HBC Paused** because normal PV control continues.

Consecutive identical entries are grouped for display while the journal keeps canonical event history for reporting.

### Sensor Health thresholds

Grid/PV power and scheduled market/all-in price inputs use Home Assistant core `last_reported` timestamps published through the source-freshness snapshot, not `last_updated`/`last_changed`. Grid/PV and independently readable inverter observations have a 180-second report-age limit; scheduled prices have a 2-hour window. `sun.sun` and HPVC-owned output helpers use their separate availability/value rules. Battery sensors use the tiered freshness model under HBC Charge Priority.

#### Operational Insights

Transition-only Insights cover night restore start/end, HBC executing substrategy changes, tiered battery freshness reasons, taper-probe start/result/timeout, and support-report failure, parity warning, or watchdog timeout. Routine evaluations remain silent.

### Accuracy and factor attribution

Accuracy uses the current model described under **Daily Control Accuracy and target-tracking metrics** below. The headline is time-weighted and action-band-relative; RMS/MAE remain Target Export/deadband-referenced; and the four visible factors are percentage loss contributions to the headline action-band accuracy loss, allocated only from action-band excursions that actually reduce that score.

HBC 4.15.x supports **1–6 configured batteries**. HPVC follows that native limit for HBC Charge Priority, report, and dashboard battery diagnostics. For battery eligibility, HPVC uses fresh live power telemetry as the authoritative signal. SOC is still required to be numerically available, but its timestamp may be older because SOC naturally changes slowly. HPVC remembers the last valid maximum charge-power setting for up to 30 minutes when that entity is temporarily unavailable; after that TTL the battery is excluded until a live maximum returns.

#### Decision and response diagnostics

HPVC stores compact latest-calculation data, per-inverter calculated/requested targets, pending write verification, and current-day accuracy factors. Successful writes are confirmed internally. The plant write/settle lock is bounded by `max(120 seconds, 4 × cooldown)`; with the default 10-second cooldown this remains 120 seconds. Verification can continue beyond that lock. 

The extended unresolved-write failure window is `max(120 seconds, 12 × cooldown)`; with the default cooldown this is also 120 seconds. New retry writes do not reset that per-inverter unresolved episode, so the extended failure warning remains reachable across retries. A newer target may supersede an older pending target, and HPVC also warns after three consecutive unconfirmed supersessions for the same inverter.

#### Unified HTML and TXT model

HPVC builds one internal report model and renders it as HTML and TXT. This prevents fields from appearing in only one format. Diagnostic values are read from existing helpers, configured entities, runtime debug state, inverter calculations, battery diagnostics, write-verification context, and Insights.

#### Daily Control Accuracy and target-tracking metrics

The user-facing 0–100 headline and the physical engineering metrics answer different questions:

- **Daily Control Accuracy** asks whether HPVC kept grid power inside the configured control mandate. For every eligible sample, the normalized excursion `z` is zero while grid power is between **Export Start** and **Import Restore**. Below Export Start, `z = (Export Start − grid) / (4 × (Target Export − Export Start))`; above Import Restore, `z = (grid − Import Restore) / (4 × (Import Restore − Target Export))`. The daily score is `100 × max(0, 1 − sqrt(sum(z² × dt) / sum(dt)))`.
- **RMS control error** and **MAE control error** measure actual tracking around **Target Export** and do not depend on Export Start/Import Restore. Their per-sample physical error is `e = max(0, abs(grid − Target Export) − Deadband)`.
- **Time outside target deadband** is the time-weighted share of eligible time where `e > 0`.
- **Deadband-exceedance RMS/MAE** is computed only over intervals where `e > 0`, avoiding the zero-mass artefact of dividing a full-day RMS by a full-day MAE when most samples are exactly zero.
- **Band excursions** reports how many eligible samples were outside Export Start…Import Restore, alongside the total eligible sample count. A low excursion count makes a volatile daily headline self-evident without pretending that adjacent 10-second samples are statistically independent.

Eligibility remains intentionally narrow: required grid/PV inputs and threshold configuration must be valid, PV must actually be curtailed by a physically binding inverter limit, negative-price minimum and Night Restore are excluded, cooldown is excluded, and Charge Priority is excluded only while its response window/export suppression/PV-increase action is actually influencing PV control. Periods where released PV is limited by insufficient sunlight are not scored.

Time weighting uses the following continuity rules:

1. Any ineligible evaluation clears both the elapsed-time predecessor and the causal factor predecessor.
2. The first eligible sample after an eligibility gap or restart receives the **learned scheduled runtime interval** as its weight; if it has physical target error, that error is retained in RMS/MAE but marked internally as a continuity-gap exclusion for raw factor attribution.
3. Continuous eligible samples use actual elapsed time capped dynamically at roughly **two scheduled runtime intervals** (with a small safety margin), preventing a missed trigger from carrying a long gap’s weight. Only the repeating `timer` evaluation trains this cadence; startup/settings retriggers may run control and event detection but cannot distort nominal weighting.
4. Restart/deploy restores accumulated current sums only; it always starts a new causal/time interval.

#### Accuracy-loss factors and raw attribution

The compact dashboard factors—**Control response**, **House load changes**, **PV availability**, and **Other**—split the actual headline loss (`100 − Daily Control Accuracy`). Only harmful action-band excursions contribute to this pool; helpful movement does not.

HPVC uses direction-aware physical evidence rather than a winner-takes-all classifier. It estimates house-load movement from PV, grid, and signed battery power; associates confirmed recent HPVC limit movement with Control response; treats uncommanded PV movement as PV availability; and routes independent battery movement, manual/external limit movement, or unresolved residual to Other. Mixed events may split across several factors.

The support report keeps the engineering view separately: raw attribution shares, attribution coverage, no-action and continuity-gap exclusions, RMS, MAE, and time outside deadband. These diagnostics are not the same values as the four dashboard loss contributions.

#### Accuracy sampling at cooldown start

The measurement that triggers a normal PV correction is retained for accuracy before cooldown exclusion begins. Later settling/cooldown samples remain excluded.

For inverter-limit changes of at least **500 W**, the shared post-write lock also waits for the live limits to confirm the requested target, PV to move in the commanded direction, and two consecutive fresh PV observations to remain within the stability tolerance before an opposite correction may be issued. Smaller commands keep the faster settle path.

#### Continuous physical-event detector for accuracy attribution

The physical attribution detector requires a complete, physically observed inverter-limit group. **Number entity** adapters use the writable number entity as that observation. **Action/service** adapters participate when a real numeric **Readback entity** is configured and currently available. If any Action/service inverter has no real readback, HPVC continues the headline Daily Control Accuracy calculation and target-tracking metrics, but it deliberately disables physical cause attribution for that interval rather than treating HPVC's cached command value as proof of the inverter's applied limit.

The attribution detector runs on every HPVC evaluation, even when the headline accuracy sample is temporarily ineligible. A significant grid step is held until a fresh post-trigger PV observation arrives, with an adaptive **20–30 second maximum reconciliation window** when OpenDTU is late, so later PV and inverter-limit updates can explain the same original event instead of being misclassified because sensors updated in a different order. 

Battery handling is deliberately causal rather than fully delayed: only battery movement already visible at trigger time may explain the original grid step. A battery change that appears after the trigger—such as a battery reducing discharge in response to a large import—is recorded as a later response and cannot retroactively replace the initiating House-load event with **Other**.

Matched events can be reused only while they remain recent, on the same action-band side, and physically consistent. Core grid/PV/inverter telemetry breaks clear pending causal state. If battery-power telemetry alone is uncertain, HPVC continues in degraded mode but suppresses House-load inference rather than treating missing battery power as 0 W. 

One conservative exception exists for a numeric 0 W battery independently confirmed at its configured charging cutoff/full boundary; that unchanged full-idle value may remain valid physical evidence for House-load accounting. The support report records whether House inference was accepted or blocked and why, whether post-trigger HPVC PV was stripped, and whether independent battery movement was classified as Other.

## Insights and reports

### Canonical Insights classification

The dashboard, HTML and TXT reports use the same category and severity policy. The imported flow is self-contained, including report generation after a cold start.

- 🟡 PV: inverter limits, restore, PV release for EV or HBC, and PV priority/price gates. 🔵 EV: integration, HESC and charger state. 🟣 HBC/battery: charging strategy, headroom, telemetry and taper. 🟢 price: price-zone and negative all-in transitions. ⚪ system: other informational events.
- 🔴 overrides the category color for a genuine warning or critical fault; the functional category remains available separately. Critical denotes an actual core-input/configuration/all-inverter control block, while recoverable write errors, battery-only failures and report failures are warnings. Routine exclusions and economic vetoes are not faults.
- Dashboard: newest 10 consecutive groups. HTML: grouped current-day events. TXT: individual retained current-day events, with explicit icon, category and severity. The 1000-event daily cap and legacy helper fallback remain. Grouping also distinguishes category and severity. HTML/TXT parity validates classification for each rendered event/card.
- Routine cooldown, successful report creation and debug-payload reduction are omitted from operational Insights; the underlying control and diagnostics remain. Core-input summaries and related battery eligibility notices are suppressed when they duplicate a more specific fault; individual inverter and battery faults remain visible.
- Additional recovery and coordination events include configuration/core-input recovery, EV error recovery, HESC acknowledgement loss during an active request, negative-price entry, confirmed write recovery and meaningful HBC/EV priority transitions. Authorization and requested inverter allowance never imply delivered charging power.

#### Provider-scoped Insights and recovery

Both report renderers use a common provider-scoped model and the dashboard uses the same Insight provider filter. Native telemetry and verified SOC-cutoff events carry structured event IDs and affected device identities; recovery is informational. Native charge restrictions, curtailment, manual operation and headroom edges use verified native evidence. OmniBattery coordination enable/disable and 30-second-stable native operating-status changes are logged separately. Fleet and per-device telemetry recovery, non-responsive-device recovery, taper diagnostics and curtailment evidence recovery require 60 seconds of continuous verified observations; sampling gaps or recurring faults cancel pending confirmation. A healthy first observation is not a recovery. Fleet full/capacity recovery requires a uniquely matched automatic-battery roster covering the native fleet and valid individual SOC cutoffs; recovery below cutoff requires 60 seconds. Missing configured cutoffs never imply 0% or 100%. Battery information and normal native charging restrictions are purple in the dashboard and HTML report; faults are red, PV actions yellow and EV actions blue. These rules only affect diagnostic events, not control or dispatch. Selection changes do not erase retained canonical history; the visible Insight feed omits inactive-provider entries while genuine ownership conflicts and transfers remain visible. Physical activity and accuracy remain historical measurements rather than current battery-strategy diagnostics. Native PV increase eligibility is shown only when the matching runtime decision is fresh.

### Insight episode and identity

- Extended inverter verification failures are tracked across successive verification batches; a confirmed write clears the affected path. Required paths exclude manually disabled and monitoring-only controllers.
- Core-input emitters carry affected entity sets; equivalent structured core-input fault summaries are compacted while distinct entity sets remain visible. EV, battery, HBC safety and write events have more specific classification identifiers. Other legacy event families retain normalized identifiers.
- Dashboard and report merge identities share absolute timestamp, event identifier, affected entity, source, label and explanation. Older entries without absolute timestamps use their time label.
- PV release ownership survives an inactive interruption of up to 30 seconds; disabling HPVC clears ownership. This is diagnostic tracking only.

### Insight retention and severity

- Insight schema 2 stores an event identifier, category and severity. Current-schema classification is retained; older journal entries are classified on migration, and dashboard helpers are refreshed after upgrade. Existing event families use stable normalized labels; new priority and negative-price transitions have explicit identifiers.
- Distinct simultaneous sensor, battery and HBC faults are retained rather than suppressed by broad same-cycle matching. Repeated identical fault episodes and duplicate write recoveries are compacted conservatively.
- Extended write failures are critical only when the failed write set demonstrably covers every configured controller identity; otherwise they remain warnings. Pending confirmation remains informational.
- Battery First waiting is recorded on first observation; startup during a nonpositive all-in price period is distinguished from a price transition. PV release transfers preserve the previous meaningful owner during shared or active unassigned coordination.
- The dashboard remains newest-first with ten groups; HTML and TXT use stored classification. 
- Legacy helper-only history can be truncated and cannot reconstruct missing raw occurrences.

### EV ECO / PV Insight classification

For either HBC or EV, the **PV-release** decision is a 🟡 PV Insight. HBC Charge Priority/telemetry and SOC are 🟣 battery Insights; EV charging/status and integration remain 🔵. A requested inverter allowance increase of at least 250 W may be logged as **+N W requested**; this is not measured charging delivery, nor confirmation that the inverter completed the write. PV-release activation and end are separate transition messages.

Insights remain transition-based rather than per-evaluation telemetry. EV charger states, integration selections, HESC requests and verified acknowledgement conditions are marked 🔵. PV release authorization, priority changes and PV price-gate decisions (including when triggered by EV demand) are marked 🟡. HBC/battery events use 🟣; genuine control errors use 🔴. The same category markers are used in the dashboard and generated HTML/TXT reports. An authorized release is **not** a confirmed inverter write or proof of EV charging power.

### Report generation and diagnostics

Reports are generated only when **Enable Insights** is on and **Generate report** is pressed. When Insights is off, the report controls are hidden and optional report/Insight background processing is bypassed; Daily Control Accuracy and core PV control remain active. One shared snapshot/model is rendered to HTML and TXT, written through a generation-scoped temporary file, and atomically published only if that generation still owns the report lock. The Accuracy headline, factor losses, RMS/MAE and sample diagnostics are taken from one compact accuracy publication snapshot, so a report cannot combine a newer headline with older factor data. 

The dashboard Ready state is cleared immediately when a local report view reaches the local-only webhook, with a 60-second automatic fallback so trusted remote access paths such as Tailscale do not leave **View report** latched indefinitely. A watchdog prevents late or stalled generations from replacing a newer report. Report-storage initialization is retried through a bounded recovery path after transient startup/filesystem failures; the periodic recovery check runs every 60 seconds and user report requests can trigger the same throttled retry path without creating a tight loop. If a later report file write or atomic publication shows that previously-ready storage has disappeared, HPVC invalidates the cached ready state and uses the same recovery path; a recent report request is retained briefly for replay after storage returns.

The HTML report includes executive status, live inputs, decision evaluation, accuracy, inverter diagnostics, HBC/battery diagnostics, settings, sensor health, Insights, and Power Control history. Mobile **Collapse** and **Top** controls are recalculated after page restore, scrolling, viewport/orientation changes, and tab visibility changes.

Generation or report viewing never changes HPVC settings, inverter limits, or HBC behavior. A failed build/publication produces a persistent error notification and leaves any previously published valid report intact.

#### Insight retention and source

The dashboard helpers expose the latest 10 grouped Insights, while generated HTML and TXT reports read the complete current calendar day from the date-scoped Node-RED journal, up to 1000 entries. Helper rows are used only as a recovery fallback when no canonical current-day journal exists.

#### Report semantics and parity

- The Negative All-In Override block is presented consistently in both HTML and TXT output, including saved values, persistence state, fault state, retry state, and inverter drift.

The report carries battery freshness mode and heartbeat diagnostics, labels unconfirmed telemetry as `Uncertain`, validates numeric sensor states and `sun.sun` semantics, and identifies the Insight-history source. Unreliable PV-released and net-constrained energy estimates were removed, and deadband reporting is labelled as activity-sample based.

HTML and TXT are rendered from one shared model and expose the same applicable house-level and per-battery fields, including normal battery headroom, controlled taper allowance, taper confirmation state, and per-battery taper caps. HTML groups consecutive identical Insight runs for readability; TXT lists every underlying raw Insight event. This is an intentional presentation difference.

#### Report timestamps

Generated, inverter-write, and verification timestamps are formatted using Home Assistant’s configured time zone. The report's current-day boundary and filtering use that same Home Assistant time zone, so the report does not select the wrong day's history when Node-RED runs in a container with a different local time zone.

#### Report presentation

- Report presentation: no-sample accuracy metrics display an em dash rather than zero; inverter write reasons use actual retained write results. Source freshness ages use valid HA report timestamps where available, with state timestamp fallback. The report adds battery power and individual SOC, explicit price-zone and restore context, compact conditional HTML safety details, expandable battery diagnostics, attribution retention coverage, counter coverage notes and Insight category/severity filters. Explicit matching recovery events annotate historical faults without rewriting history; unmatched warnings are not assumed active. HTML and TXT use a synchronized section order and the native embedded TXT download is retained. Display-only priority labels use EV First / Battery First; stored option values are unchanged.

- **Download report** saves the current diagnostic report as a UTF-8 `.txt` file with a timestamped filename. The native download link contains the embedded TXT snapshot and also works from a saved HTML report.
- The HTML report and downloaded TXT report use the same shared data model; HTML groups consecutive identical Insights, while TXT preserves each raw Insight event.
- The report includes current status, inverter and battery tables, control settings, selected-provider battery and EV coordination information, and current-day Insights.
- Battery tables match the inverter table layout and hide entity IDs for cleaner presentation.
- HBC battery charge priority uses its own Insight type, while normal PV limiting and restore actions use `PV limit`.

### Report data timing

The report captures a fresh Home Assistant snapshot when generated. Decision, inverter-target, battery-headroom, and taper details come from the latest completed HPVC evaluation and show their timestamp and age. A notice appears when those runtime diagnostics are old or not yet available.

HTML and TXT use the same report model. The report's timestamps and current-day selection follow the Home Assistant configured time zone. Generate a new report whenever you need an up-to-date snapshot.

### EV Monitoring & Status

The HTML and TXT support reports include a shared EV section following HBC diagnostics. It shows EV ECO state, selected integration and solar priority; configured EV charger status, ECO mode and measured power; PV release request/authorization, battery priority decision and current HPVC reason. EV2 and integration-specific rows are conditional. Disabled EV ECO displays basic status only. Missing/stale runtime diagnostics are shown as unavailable; authorization is not proof of delivered charging power. HESC acknowledgement and lease are separate from general PV release. No new entities, automations, triggers or control changes. Visible EV rows are checked for HTML/TXT parity.

The Executive Summary includes EV ECO and selected integration, with solar priority when enabled. Live Status adds configured charger power (marked unverified when appropriate) and EV ECO PV Release status. Decision Evaluation shows release demand, priority, authorization and authorization owner; HESC acknowledgement is distinct from authorization. These conditional overview rows share the EV report model and are checked in both renderers.

## Advanced runtime architecture

<details>
<summary>Runtime implementation and maintenance details</summary>

### Runtime state and performance model

HPVC reads only the inputs needed for a coherent control cycle, rather than copying all Home Assistant states. Reports include bounded evaluation timing and, where the Node-RED runtime supports it, memory diagnostics. A missing memory sample does not affect control. The evaluation lock is considered stale after 30 seconds; ordinary integration delays do not immediately start another evaluation.

#### Runtime ownership and storage

Node-RED runs the HPVC control engine while Home Assistant supplies sensors, helpers, inverter control entities/actions and the dashboard. Current-day runtime history is stored in `hpvc-data/runtime-history.json` for diagnostics and reports.

### Node-RED flow architecture

The supplied flow is split into five managed tabs:

| Tab | Purpose |
|---|---|
| **HPVC Inputs v2.0.1** | Reads Home Assistant state, validates configuration/live inputs, receives runtime triggers, and hands evaluations to the engine. |
| **HPVC Engine v2.0.1** | Evaluates prices, cooldown, Night Restore, battery eligibility, Charge Priority, and the total PV target. |
| **HPVC Outputs v2.0.1** | Distributes inverter targets, performs writes, verifies results, and publishes status, Insights, and accuracy. |
| **HPVC Reports v2.0.1** | Builds and publishes the on-demand HTML/TXT support report. |
| **HPVC Maintenance v2.0.1** | Owns persistent journal handling, Smart Update/recovery, registry/reload support, safe flow removal and uninstall maintenance. |

Import the complete `hpvc_flow.json`; the tabs are designed to operate together.

#### Maintenance readback freshness

Destructive Maintenance verification uses the same Action/service freshness contract as runtime inverter control. Smart Update, flow removal, and full uninstall require a current HA freshness snapshot and a readback sample no older than 180 seconds; cached numeric readback is treated as unverifiable.

**Night Restore full-output confirmation:** after HPVC observes every configured inverter at full output during Night Restore, it retains that current-configuration proof while the inverter sleeps. Smart Update, Remove HPVC flows, and Full Uninstall may use it when readback later becomes stale/unavailable. Fresh partial-limit telemetry, a configuration change, or Night Restore ending clears the proof.

See [Maintenance inverter warning](01-installation.md#maintenance-inverter-warning) for the detailed behavior.

Maintenance also requires the dispatcher and its registered pre-dispatch requests to be empty. Neither a retained Night Restore proof nor an aged verification record can override a busy or recovery-required dispatcher. Each dispatched/completed main call invalidates old nighttime proof. After a limiting or failed main call completes, new full-limit evidence must be reported at or after completion. For a successfully completed full-target call, a readback reported after that call began is sufficient, allowing integrations that publish state before returning their acknowledgement.

### EV Integration Manager (five-tab design)

The Inputs tab includes an **EV Integration Manager** group that triggers nine EV housekeeping
operations through their existing Home Assistant action sequences, now stored as scripts.
This reduces the number of visible EV Home Assistant automations without putting a second
inverter writer or charger controller into Node-RED. Source selection/rollback, first-install
protection, HESC release ownership, loss-of-ACK alerting and HESC availability recovery
remain guarded by HA automations where independent execution or transaction semantics matter.
The EV control decisions remain in Engine, HBC commands and release acknowledgements in
Outputs, reporting in Reports and uninstall/update in Maintenance. Restart/deploy of Node-RED
rechecks routine startup configuration; no HA-script migration changes EV charging current.

</details>

### Next steps

- [Troubleshoot unexpected behavior](04-troubleshooting.md)
