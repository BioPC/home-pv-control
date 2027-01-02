[← README](../README.md) · [Installation](01-installation.md) · [Configuration](02-configuration.md) · [How it works](03-how-it-works.md) · [Troubleshooting](04-troubleshooting.md) · [Inverter compatibility](05-inverter-compatibility.md)

## Installation

Home PV Control is a Home Assistant + Node-RED package, not a HACS integration. Install the matching package, dashboard and complete five-tab flow together.

For a fresh installation, follow steps 1–6. To upgrade v1.6.2 or earlier unpatched builds, use [Manual upgrade](#manual-upgrade) rather than the old Smart Update, automatic flow-removal or uninstall actions. See the [full uninstall](#full-uninstall) procedure before removing HPVC.

### Requirements

Before installing HPVC, make sure you have:

- Home Assistant Core **2025.12 or newer** with package support. Earlier versions may work but are outside the documented support baseline.
- A supported Node-RED runtime. Use the add-on bundled runtime, or Node.js 22 for standalone installations.
- `node-red-contrib-home-assistant-websocket` **0.82.0** (exported flow version; other versions require compatibility testing).
- Global Context Store enabled in the Node-RED Home Assistant server configuration.
- At least one PV inverter with either a writable Home Assistant `number` entity or a stable Home Assistant action/service that can apply an active-power limit.
- A valid grid-power sensor, market/export-price sensor, all-in-price sensor and PV-power sensor.
- **ApexCharts Card 3.0.0 or later** installed through HACS for the supplied HPVC dashboard graphs.
- Home Battery Control only if you want optional HBC execution tracking and Charge Priority.

### Step 1 — Enable Home Assistant packages and install the HPVC package file

Open `configuration.yaml` in the Home Assistant configuration root and make sure package loading is enabled:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

If your `configuration.yaml` already contains a `homeassistant:` section, add the `packages:` line under that existing section instead of creating a second `homeassistant:` key.

Copy:

```text
home assistant/hpvc_config.yaml
```

from the HPVC release to:

```text
/config/packages/hpvc_config.yaml
```

Do **not** restart Home Assistant yet. Complete Step 2 first so all Home Assistant YAML/file changes can be applied with one restart.

### Step 2 — Install and register the HPVC dashboard

For the recommended managed dashboard, copy:

```text
home assistant/hpvc_dashboard.yaml
```

to the Home Assistant configuration root — the same folder that contains `configuration.yaml`:

```text
/config/hpvc_dashboard.yaml
```

Do **not** place `hpvc_dashboard.yaml` inside `packages/`, `hpvc-data/`, or `www/`.

Register the dashboard in `configuration.yaml`:

```yaml
lovelace:
  mode: storage
  dashboards:
    hpvc-dashboard:
      mode: yaml
      title: Home PV Control
      icon: mdi:solar-power-variant
      show_in_sidebar: true
      filename: hpvc_dashboard.yaml
```

If your `configuration.yaml` already contains a `lovelace:` section, **do not add a second `lovelace:` key**. Merge only the `hpvc-dashboard:` entry under the existing `dashboards:` section.

This file-backed dashboard is recommended because Smart Update can keep `/config/hpvc_dashboard.yaml` current automatically.

If you intentionally prefer a custom/storage dashboard, you can instead create a dashboard or view in Home Assistant and paste the supplied YAML manually. Custom/pasted dashboards are not modified by Smart Update and must be updated manually after a release.

### Step 3 — Check configuration and restart Home Assistant

After the package file and dashboard registration are both in place:

1. Check the Home Assistant configuration.
2. Fix any reported YAML/configuration errors.
3. **Restart Home Assistant once.**

This is the single Home Assistant restart required for the normal first-install sequence.

After restart, the managed HPVC dashboard is loaded from:

```text
/config/hpvc_dashboard.yaml
```

Future Smart Updates can replace that file automatically. A later dashboard-file update normally does **not** require another full Home Assistant restart just because the dashboard YAML changed; reopen or refresh the dashboard to load the updated YAML.

### Step 4 — Import and deploy the Node-RED flow

Import:

```text
node-red/hpvc_flow.json
```

into Node-RED and deploy it.

Importing and deploying the flow **after** the Home Assistant restart is recommended because the HPVC package helpers/entities are already loaded when Node-RED starts evaluating the flow.

### Step 5 — Configure HPVC

Open the always-visible **Settings** tab and configure the required control inputs:

- grid-power sensor;
- market/export-price sensor;
- all-in-price sensor;
- PV-power sensor;
- each manual Number-entity or Action/service inverter path.

A complete supported Enphase DPEL triplet is discovered automatically; an Enphase-only installation does not need a placeholder/manual inverter entity. Supported Hoymiles/OpenDTU inverters can also be discovered automatically when OpenDTU MQTT and **Home Assistant MQTT Auto Discovery** are enabled and Home Assistant exposes the inverter's non-persistent absolute limit as a Watt `number.*`. Auto-detected Envoys and OpenDTU inverter devices share the same ten-controller maximum as manual slots.

Review the shipped thresholds and optional HBC settings before enabling any behavior that depends on them.

#### Shipped defaults

HPVC starts with conservative defaults so the installation is usable immediately, but these values are only starting points.

The authoritative defaults table, price-sensor guidance and tuning notes are maintained in [Configuration → Shipped defaults](02-configuration.md#shipped-defaults).

#### Optional EV ECO setup

After confirming standalone PV control, open **Settings → Optional EV ECO Setup**. Select EVCC, EV-Control Pro (HESC), OmniBattery or Universal / Manual, verify readiness and choose EV First or Battery First before enabling EV ECO. The switch is OFF on a fresh install.

See [EV ECO configuration](02-configuration.md#ev-eco-setup-and-solar-priority) for provider-specific mappings and [integration handover](02-configuration.md#automatic-integration-handover) for source changes. The charger integration remains responsible for charging current.

#### EV-Control Pro release modes

In **Settings → Optional EV ECO Setup**, select **EV-Control Pro (HESC)**. Pause **Enable EV ECO** before changing modes. In EV-Control Pro, enable the controller, turn **Shadow mode** off and enable control for the intended car or cars.

| HPVC mode | Use HPVC in EV-Control Pro | What to verify |
|---|---|---|
| Full PV release | On | During a full-output request, check that HPVC verifies the inverter limits before acknowledging the request. |
| Adaptive | Off | Turn **Charge on sun** on. Verify connection, solar mode, fresh actual charging power and power bounds for each controlled car. Adaptive operates without a full-output acknowledgement. |

For Adaptive, check any manual fallback fields against your charger settings. If native charger bounds or a planning sensor are present, HPVC also requires a valid installer ceiling. See [EV-Control Pro troubleshooting](04-troubleshooting.md#ev-control-pro-release-checks) if release remains blocked. Re-enable **Enable EV ECO** after verifying readiness.

<a name="optional-omnibattery-setup-v200"></a>
#### Optional battery setup

In **Settings → Optional Battery Setup**, select HBC / HBC+, OmniBattery or Universal / Manual, configure the selected source and verify readiness before enabling Batteries in Master Control. A fresh setup can remain Disabled.

- [HBC / HBC+](02-configuration.md#hbc--hbc-integration)
- [OmniBattery 2.1](02-configuration.md#omnibattery-21-setup)
- [Universal / Manual batteries](02-configuration.md#universal--manual-batteries)

Before switching, stop competing managers and verify [controller ownership](02-configuration.md#controller-ownership-and-coexistence). To migrate HBC to HBC+, disable HPVC, verify the previous override is released, stop/remove the old HBC runtime, install HBC+ using its own instructions, then enable Batteries when ready. Keep a backup of the previously installed version. Battery and EV sources are independent.

### Step 6 — Verify installation

Wait for first-install validation to complete.

Confirm that:

- the HPVC package entities/helpers are available;
- the **Home PV Control** dashboard opens;
- Node-RED is deployed without missing HPVC helper/entity errors;
- the configured live inputs are valid;
- each effective inverter control path is valid; for Enphase DPEL, confirm the native enable switch, Watt limit number and Production/Export mode select are all present.
- for automatic OpenDTU/Hoymiles discovery, confirm OpenDTU MQTT Auto Discovery is enabled, the MQTT integration is connected, and the inverter device exposes a writable non-persistent absolute limit number in watts.

HPVC enables automatically once all required live inputs and effective controller paths are valid.

For additional verification, generate an HPVC support report from the dashboard and review the live status, sensor health, inverter status and current control settings.

### Manual upgrade

For the direct upgrade from v1.6.2, use the native Node-RED editor rather than the old maintenance buttons. On an already patched installation, the supplied flow-removal action is available.

> [!WARNING]
> **Direct upgrade: v1.6.2 → v2.0.2.** No intermediate release is needed. Do not use Smart Update, automatic Remove HPVC flows or Full uninstall on v1.6.2 or earlier unpatched builds: they can corrupt Unicode text in unrelated Node-RED flows. Back up the complete Node-RED flow configuration, HPVC files and saved data. Disable HPVC and independently verify full-limit restoration on every inverter and release of any HPVC-owned HBC override. Only then remove the old managed HPVC tabs using the native Node-RED editor (not unrelated tabs), and follow steps 2–6 below. If safe shutdown or ownership cannot be verified, stop and resolve it first. Compare unrelated flows with the backup.

On v2.0.0 or later with patched maintenance helpers, use **Settings → Maintenance → Manual upgrade → Remove HPVC flows** when Smart Update is unavailable or when you intentionally want to install a release manually. This is an upgrade workflow, not a full uninstall: HPVC configuration, entities/helpers, dashboard registration and saved `hpvc-data` are preserved while only the five managed HPVC Node-RED tabs are removed: Inputs, Engine, Outputs, Reports, and Maintenance.

Before starting, back up the current `hpvc_config.yaml`, dashboard, Node-RED flow and `hpvc-data`. Then:

1. **For the direct v1.6.2 → v2.0.2 upgrade, do not press Remove HPVC flows.** Follow the manual native-editor removal precaution above, and then continue with step 2. On v2.0.0 or later with patched maintenance helpers, press **Remove HPVC flows**. HPVC disables normal control, performs the same verified safe PV/HBC shutdown used by Smart Update/Full uninstall, removes only the five managed HPVC Node-RED tabs, and verifies that they are absent.
2. Install the new release [`home assistant/hpvc_config.yaml`](../home%20assistant/hpvc_config.yaml) at your HPVC package location.
3. Import the complete new [`node-red/hpvc_flow.json`](../node-red/hpvc_flow.json). Do not mix Node-RED tabs from different HPVC releases.
4. Update the dashboard from [`home assistant/hpvc_dashboard.yaml`](../home%20assistant/hpvc_dashboard.yaml), either by replacing the managed file or updating your custom/pasted dashboard.
5. Reload packages or restart Home Assistant as required by that release, deploy Node-RED, and confirm **Node-RED flows: Ready**.
6. Verify preserved inverter settings, source and readback entities and thresholds. New optional source selectors are Disabled when no valid selection exists. If you used HBC in v1.6.2, select HBC / HBC+ under Optional Battery Setup and verify readiness before enabling Batteries. Configure and enable EV ECO only if wanted. Check inverter readiness and turn HPVC back on manually.

Maintenance shows **Node-RED flows: Removed** after the automatic flow-removal step succeeds. Re-importing the supplied flow changes the state to **Ready**. If the flows were removed manually or their state cannot be confirmed, Maintenance shows **Not detected**. A failed or inconsistent automatic removal shows **Needs attention**.

The flow-removal action blocks overlapping update/uninstall/removal runs, waits for a post-disable engine evaluation, active inverter write/verification work to finish, every configured inverter to be independently verified at full limit, and any HPVC-owned HBC override to be released. It then launches a detached remover so deleting the Inputs tab cannot terminate the operation. If safe shutdown cannot be verified within the bounded wait, no HPVC tab is removed. For **Action/service** inverter control, the same numeric readback requirement used by Smart Update/Full uninstall applies.

Do not run the full uninstaller for a normal upgrade: Full uninstall intentionally removes HPVC entities and saved data, while Manual upgrade preserves them.

### Upgrade from v1.2.0 or earlier

Version 1.3.0 renames active legacy helper entity IDs from `pv_ems_*` to `hpvc_*`. Upgrade the Home Assistant package, Node-RED flow, and dashboard together:

1. Replace [`home assistant/hpvc_config.yaml`](../home%20assistant/hpvc_config.yaml).
2. Import and replace the existing flow with [`node-red/hpvc_flow.json`](../node-red/hpvc_flow.json).
3. Replace or re-import [`home assistant/hpvc_dashboard.yaml`](../home%20assistant/hpvc_dashboard.yaml).
4. Review **Force charge at negative price**. HPVC seeds it **On** once on both fresh installations and upgrades. After that, a manual Off choice survives normal Home Assistant restarts and package/automation reloads. **Restore defaults** turns it On again.
5. Reload packages or restart Home Assistant, then deploy Node-RED.
6. Copy or re-enter your sensor entities, inverter entities, limits, thresholds, and HBC integration preference in the new `hpvc_*` helpers.

Do not mix files from different HPVC releases. Home Assistant may keep obsolete `pv_ems_*` helpers visible until their old package definitions are removed and Home Assistant is restarted.

<a name="smart-update-from-v153-onward"></a>
### Smart Update

**Important:** Smart Update is for installations already using patched maintenance helpers (v2.0.0 onward). For v1.6.2 or earlier unpatched builds, follow the [manual upgrade warning](#manual-upgrade) instead.

Smart Update accepts only a strictly newer release. For installations with patched maintenance helpers, the preferred update path is **Settings → Maintenance → HPVC updates**. HPVC checks `BioPC/home-pv-control` through the GitHub Releases API and compares the latest release tag with `sensor.hpvc_installed_version`. Maintenance records the last completed GitHub check in `input_text.hpvc_last_update_check` as a standard ISO timestamp; the dashboard renders it using the Home Assistant local timezone. It also exposes the latest release notes while an update is available and shows a compact health summary for configuration, required inputs, and HPVC Node-RED flow state (`Ready`, `Removed`, `Not detected`, or `Needs attention`). 

The periodic check runs at Node-RED startup, every six hours, and whenever **Check for updates** is pressed. When a newer release is detected, HPVC shows **Update HPVC** and, when `input_boolean.hpvc_notifications` is enabled, sends one persistent notification for that newly detected release. The same release is not re-notified on each six-hour check. If the installed version is newer than GitHub's latest published release, Maintenance reports that explicitly instead of treating it as an error.

When **Update HPVC** is confirmed, HPVC:

1. disables normal HPVC control and runs the same verified safe-shutdown path used before uninstall, including a post-disable engine evaluation and PV full-limit restoration;
2. resolves the latest release tag to its immutable Git commit, downloads `hpvc_config.yaml`, `hpvc_flow.json`, and `hpvc_dashboard.yaml` from that commit, validates the expected HPVC package/dashboard/version-matched flow tabs, and confirms that the installed `node-red-contrib-home-assistant-websocket` version reported by Node-RED meets the downloaded flow's minimum version before replacing anything;
3. starts a detached updater process before the current HPVC Node-RED tabs are replaced, so deleting/replacing the old flows cannot terminate the updater itself;
4. keeps all existing HPVC entity-registry entries, helper values, inverter/HBC configuration, `hpvc-data`, report/history data and other saved runtime data;
5. atomically replaces `/config/packages/hpvc_config.yaml`; Smart Update requires this standard managed package path and falls back to manual upgrade when the package is stored elsewhere;
6. replaces `/config/hpvc_dashboard.yaml` only when that exact managed dashboard file existed before the update; a custom/pasted dashboard is never deleted or overwritten;
7. atomically replaces the five HPVC-managed Node-RED tabs (Inputs, Engine, Outputs, Reports, and Maintenance) while preserving unrelated user flows and the shared Home Assistant server/global configuration;
8. verifies that all five new version-matched HPVC tabs are present; and
9. reports completion and enables **Quick Reload Home Assistant**; after that reload, HPVC automatically resumes only when it was enabled before the update.

If the managed dashboard file was not present, HPVC reports that the custom/pasted dashboard must be updated manually. The downloaded dashboard file is not installed in that case.

**Quick Reload Home Assistant** calls `homeassistant.reload_all`. Home Assistant performs its own basic configuration check first and reloads the YAML domains that support reload without a full restart.

The Smart Updater is designed for the Home Assistant OS/Supervised Node-RED add-on environment, because it needs the Home Assistant config mount, `SUPERVISOR_TOKEN`, Supervisor API access, and Node-RED Admin API/ingress access. Other Node-RED/Home Assistant deployment types, and installations using a custom `hpvc_config.yaml` package path, should use the manual upgrade path.

<details>
<summary>Advanced update recovery, validation and restoration requirements</summary>

#### Historical inverter restoration obligations

Removing an inverter from HPVC's active configuration immediately removes it from the active controller map and the ten-slot count. It does **not** silently discharge a pre-existing disable/maintenance restoration obligation. Before Smart Update, Remove HPVC flows or Full uninstall, each original obligation must match an independently verified full-output controller with the same adapter identity and rated power, or the original controller's own fresh limit/readback must prove full output. 

A replacement occupying the old slot is not proof of restoration. For removed controllers, a numeric readback without a fresh Home Assistant `last_reported` timestamp does not authorize destructive cleanup. If this evidence is absent, the 180-second shutdown gate times out and no destructive maintenance is authorized; troubleshoot or explicitly reconcile the old hardware before retrying. This does not recreate a deleted inverter slot or permit commands to an unconfigured inverter.

#### Smart Update recovery and rollback

Smart Update uses Node-RED API v2 revision checks and deploys modified flows. Concurrent deployments are refused rather than overwritten. Rollback restores only HPVC tabs against a fresh revision, preserving intervening unrelated changes. A lost response is reconciled by reading the active HPVC flows. File and flow rollback must be verified before automatic resume.

Update recovery metadata and backup files are kept in `/config/hpvc-data/update-recovery/`. If an update is interrupted or rollback cannot be verified, HPVC remains disabled and the backups remain available. Retrying Smart Update first attempts recovery of an unfinished transaction; after verified recovery, retry again to perform a fresh update. If the detached updater terminates after safe shutdown has authorized launch but before flow replacement, a later button press uses a recovery-only path. 

Repeated clicks while safe shutdown is still restoring/confirming PV or HBC state are ignored and cannot reach the installer. Recovery-only mode cannot start a fresh installation when no interrupted transaction exists. The launch guard reconciles terminal HA status with its local latch, and a filesystem process lock prevents a second updater writer from starting while another updater process is still active. If HPVC files/flows were changed outside the transaction, recovery refuses to overwrite them. Inspect the notification and backups before making a manual repair.

If an update gate remains active after a manual reinstall or partial restore and `transaction.json` is missing, HPVC uses a separate conservative orphan-state recovery. The running Maintenance tab version, the managed package’s installed-version sensor marker and the live HA installed version must agree. No active destructive phase, transaction or uncertain lock may exist. Both update helpers must report valid states. HPVC clears in-progress first, verifies it, clears the reload gate last and verifies both are Off. On refusal or failure, preserve the recovery files and logs, keep control safely disabled and investigate; do not force helpers or delete locks.

#### Quick Reload package-entity readiness

Smart Update automatically identifies newly introduced HPVC entities in the downloaded package.

Version 2.0.2 includes separate battery and EV recovery sensors and scripts plus a shared automation. Install all three matching files. After Quick Reload, verify that **HPVC Optional Recovery** is enabled and that your selected integrations show the expected status. No manual helper setup is needed.

The v2.0.2 package also supplies four internal text helpers for controller warnings and recovery expiry. They are created automatically. If you installed an earlier v2.0.2 draft, replace all three files manually because Smart Update accepts only newer versions.

After **Quick Reload Home Assistant**, HPVC waits for Home Assistant to expose those newly added entities. The check starts immediately and polls once per second for up to 20 seconds using one Home Assistant states API request per cycle. HPVC checks the installed version separately. For newly added entities, only their existence is required. runtime states such as `unknown` or `unavailable` do not block package activation. Each activation attempt owns an exclusive transaction-bound lease, so repeated button presses and the periodic recovery probe cannot run the same activation concurrently. 

After activation, HPVC confirms the installed version and both update flags with Home Assistant. The dashboard shows **Quick Reload complete; installed v2.0.2 verified.** while Node-RED waits up to 10 seconds for matching states. HPVC then checks GitHub automatically. If the versions match, the message changes to **Up to date (v2.0.2)**. You do not need to press **Check for updates** to finish activation.

A persisted `checking` phase is retried only after that lease is no longer live, which makes a process/add-on/host interruption recoverable without crossing the initial `awaiting_quick_reload` boundary automatically. HPVC restores the saved pre-update enabled/disabled helper while `hpvc_update_reload_required` still acts as a runtime control gate, verifies that preparation, records durable activation completion, and then reconciles the final reload/status cleanup idempotently. Stale or duplicate results cannot undo a newer completed activation. If readiness cannot be confirmed, HPVC keeps control gated and reports **Restart Home Assistant required**.

Recovery information is saved in `/config/hpvc-data/update-recovery/`. Do not delete these files to bypass an incomplete update.

HPVC also reconciles a completed transaction if Home Assistant restores `hpvc_update_reload_required` or `hpvc_update_in_progress` stale, or if Node-RED retains its local update latch. The durable transaction remains authoritative: HPVC reruns the existing idempotent finalizer only when a finalized transaction still has stale activation/update state, verifies both HA update booleans are Off, restores the saved master intent, and clears the local Node-RED update phase/timestamps. Genuine incomplete transactions and `awaiting_quick_reload` are not bypassed.

#### Smart Update validation and trust

<a name="smart-update-trust-model"></a>

Smart Update retrieves the release tag from the GitHub Releases API, resolves that tag through the GitHub Git API to an immutable 40-character commit SHA, and downloads `hpvc_config.yaml`, `hpvc_flow.json`, and `hpvc_dashboard.yaml` over HTTPS from `raw.githubusercontent.com/BioPC/home-pv-control/<commit>/`. This removes the tag-movement/TOCTOU window between release discovery and the managed-file downloads. HPVC strictly parses both YAML files with duplicate-key rejection, validates required structure and actual package/dashboard version fields, validates the Node-RED JSON/tab labels and Home Assistant websocket dependency, then re-parses the exact staged files and calls Home Assistant's own configuration check before Node-RED deployment. A failed Home Assistant configuration check enters the same verified rollback path and the new Node-RED flow is not deployed. 

Smart Update requires a complete YAML parser, using the available Node-RED runtime dependency. If unavailable, it stops before disabling HPVC or changing installed files. Updates rely on the official GitHub repository and HTTPS delivery; they are not independently signature-verified. If this trust model is unsuitable, download and independently verify the release files, then use manual upgrade.

Smart Update does **not** automatically change Node-RED palette dependencies. If the downloaded HPVC flow requires a newer `node-red-contrib-home-assistant-websocket` version than the installed Node-RED module reports, the update stops before file/flow replacement and tells you to update the Home Assistant Node-RED integration manually first.

For **Action/service** inverter control, automatic Smart Update also requires a valid numeric readback entity for every configured inverter. The readback is what lets HPVC confirm the live limit has returned to full before destructive replacement begins. Without it, the update stops safely and identifies the affected inverter; use the manual upgrade path after verifying/restoring the inverter limit yourself.

If download, validation, file replacement or flow deployment fails, HPVC leaves its entities and saved data intact, reports the failure, attempts to restore the previous managed files/flows when replacement had already started, and restores the pre-update HPVC enabled state when rollback succeeds. A safe-shutdown timeout or update-path exception stops the update **before** managed HPVC replacement when possible. When the safe-shutdown/update path fails before the detached updater takes over, HPVC remains disabled; verify inverter limits before enabling HPVC or retrying.

</details>

#### Managed dashboard behavior

Smart Update replaces `/config/hpvc_dashboard.yaml` only when that managed file already exists. Pasted/custom dashboards remain manual and are not overwritten automatically.

After a successful Smart Update, use **Quick Reload Home Assistant** when prompted. HPVC uses Home Assistant reload services where possible; a full restart is only required when the release or local configuration requires it.

#### Maintenance inverter warning

When one or more configured PV inverters are unavailable or invalid, the Maintenance section shows an **Inverter unavailable** warning before destructive maintenance actions. An **Action/service** adapter without a valid numeric readback is also warned in advance as **Maintenance verification unavailable**, because automatic maintenance cannot prove that it returned to full output. Smart Update, **Remove HPVC flows**, and **Uninstall HPVC** still use the verified safe-shutdown path: HPVC waits up to **180 seconds** for every configured inverter to be restored and verified at full output. If that cannot be confirmed, the maintenance action cancels safely instead of continuing with an uncertain inverter state.

Action/service maintenance verification also requires fresh readback from the shared HPVC source-freshness snapshot. A cached numeric full-limit value is not accepted after telemetry becomes stale.

Nighttime Maintenance can use a full-output confirmation from the current Night Restore episode if the inverter later goes to sleep. A fresh partial limit, an inverter-configuration change, or Night Restore ending invalidates that proof; without valid proof the normal 180-second safe wait/cancel remains.

For Night Restore Maintenance proof, Action/service inverters require a valid fresh numeric readback. Command-cache and startup-full assumptions are never accepted as full-output verification. Number-entity inverters may use their live numeric limit state.

A Night Restore Maintenance confirmation is invalidated immediately if any independently verifiable configured inverter is later observed below its full-limit tolerance, even when another inverter is offline. A new confirmation is created only after every configured inverter is independently confirmed full again. The proof is also bound to the complete effective Action/service adapter configuration, including payload/target/value-field and pre/post actions.

#### Report Ready-state fallback

After a report is generated, the dashboard shows **View report**. Opening it locally clears that Ready state immediately through the local-only reset webhook. For trusted remote access paths that cannot call the local-only webhook, HPVC automatically returns the tile to **Generate report** after **60 seconds**. The generated report file remains available until a newer report replaces it.

#### v2.0.2 replacement and rollback

Upgrade directly from v1.6.2 using the [manual upgrade procedure](#manual-upgrade). Keep the existing HBC package and entities. Verify the selected sources, EV mappings and inverter readback before enabling optional coordination. If activation fails, restore the matching previous Home Assistant package, dashboard and complete Node-RED flow together; do not mix versions.

#### EV setup and upgrade compatibility

Deploy the matching package, dashboard and all five Node-RED tabs together, and restart Home Assistant. If an old HESC or HBC selection becomes Disabled, reselect the corresponding EV-Control Pro (HESC) or HBC / HBC+ option, verify readiness and enable coordination manually. Existing HESC identifiers and saved mappings are retained. For runtime ownership of scripts and independent protections, see [Node-RED architecture](03-how-it-works.md#node-red-flow-architecture).

### Full uninstall

**For v2.0.0 or later with patched maintenance helpers:** use **Settings → Uninstall HPVC** from the supplied dashboard. Do not run automatic uninstall on v1.6.2 or earlier unpatched builds; see the [upgrade warning](#manual-upgrade) and use verified manual removal instead. Do not manually delete the package first, because HPVC needs its inverter configuration during the safe-shutdown stage.

For **Action/service** inverter control, automatic Full uninstall requires a valid numeric readback entity for each configured inverter so HPVC can verify that the live limit is back at full. If readback is missing or unavailable, uninstall stops before destructive cleanup and identifies the affected inverter.

The uninstall sequence is:

1. prevent overlapping uninstall runs;
2. disable only `input_boolean.hpvc_enabled` first;
3. wait for any active inverter write/verification to finish;
4. restore configured inverter limits to full when a usable control path exists;
5. release any HPVC-owned HBC negative-price override;
6. continue without a PV restore when no inverter is configured; if any configured inverter is sleeping/offline/unavailable or otherwise cannot be verified at its full limit, wait only within the bounded safe-shutdown window and then abort cleanup while identifying the affected inverter(s);
7. reset the complete HPVC helper set to fresh-install defaults;
8. wait **15 seconds** for Home Assistant RestoreEntity persistence;
9. verify removal of the HPVC Engine/Outputs/Reports Node-RED tabs; stop package deletion if automatic removal fails;
10. delete the exact HPVC-owned package/data/report paths and clear explicitly owned global context in the default store;
11. remove Inputs and Maintenance through the detached finalizer and verify all five tabs absent;
12. restart Home Assistant Core (keep the Node-RED add-on running) when prompted; the finalizer waits for helper states to unload, then removes and verifies exact owned registry entries and dismisses old HPVC notifications.

Wait for the verified completion notification before reinstalling. The finalizer waits up to 30 minutes for package unload. If verification fails, follow the failure notification and inspect the finalizer log.

Full uninstall checks the managed data and report directories before removing tabs and again before deleting files. Unexpected files, directories or symbolic links stop cleanup. Inspect the Node-RED log and back up unexpected content outside the managed directories before retrying. An interrupted update may leave recovery files that require review.

The automatic cleanup removes these HPVC-owned paths when present:

- `/config/packages/hpvc_config.yaml`
- `/config/hpvc_dashboard.yaml`
- `/config/hpvc-insight-history.json`
- `/config/hpvc-data/`
- `/config/www/hpvc/`

HPVC does **not** remove shared Node-RED server configuration or external inverter, battery, HBC, P1/grid-meter entities.

Full uninstall uses an explicit inventory of HPVC-owned entities, automations and scripts, including recognized legacy identifiers. It does not delete entities by wildcard and refuses cleanup when ownership cannot be verified.

Node-RED tab cleanup tries local Admin API access, direct access with `SUPERVISOR_TOKEN`, and Supervisor ingress. Under normal conditions the HPVC Node-RED tabs are removed automatically. Only if all automatic paths fail does HPVC report a manual follow-up. A Node-RED access failure stops automatic package deletion and requires manual follow-up.

Automatic Node-RED/file cleanup is designed for the Home Assistant OS/Supervised Node-RED add-on environment, where the Home Assistant configuration mounts, Supervisor access, and add-on API are available. Home Assistant Container/Core or other custom Node-RED deployments may require the documented manual cleanup fallback.

If you installed `hpvc_config.yaml` anywhere other than `/config/packages/hpvc_config.yaml`, remove that custom package file manually after uninstall. If you created the dashboard/view by pasting the supplied YAML into Home Assistant, remove that dashboard/view manually afterward. If you used a custom dashboard file path, remove that custom file manually. If a YAML dashboard registration was added separately to `configuration.yaml`, remove that external registration yourself after uninstall.

#### Verified uninstall lifecycle

Follow the authoritative [Full uninstall](#full-uninstall) steps. The detached finalizer retries exact registry cleanup three times and verifies a fresh registry list after Core unload. Completion is not announced early. On failure, review the notification and `/tmp/hpvc-uninstall-final.failed` / `/tmp/hpvc-uninstall-final.log`. Default-store cleanup targets only inventoried HPVC context keys; alternate context stores and recorder history are not purged. If Supervisor access is unavailable, verify cleanup manually before reinstalling.

### Next steps

- [Configure sensors and thresholds](02-configuration.md)
- [Understand the control sequence](03-how-it-works.md)
- [Diagnose problems](04-troubleshooting.md)
