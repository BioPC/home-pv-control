<p align="center">
  <img src="assets/banner.png" alt="Home PV Control banner">
</p>

<p align="center">
  <a href="releases/v2.0.0/release.md"><img src="https://img.shields.io/badge/release-v2.0.0-blue" alt="Release v2.0.0"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-ready-41BDF5" alt="Home Assistant ready"></a>
  <a href="https://nodered.org/"><img src="https://img.shields.io/badge/Node--RED-flow-8F0000" alt="Node-RED flow"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue" alt="GPL-3.0-or-later"></a>
  <a href="https://github.com/BioPC/home-pv-control/stargazers"><img src="https://img.shields.io/github/stars/BioPC/home-pv-control?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://ko-fi.com/mperez"><img src="https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://paypal.me/MPerezCabrera"><img src="https://img.shields.io/badge/PayPal-Support%20me-003087?logo=paypal&logoColor=white" alt="Support with PayPal"></a>
</p>

# Home PV Control

Standalone PV optimization for dynamic energy contracts. Optional Battery and EV integration.

Home PV Control (HPVC) dynamically controls, limits and restores PV inverter output in Home Assistant through Node-RED. It is designed for dynamic electricity contracts and can run as a standalone PV controller or integrate with Home Battery Control (HBC), OmniBattery or Universal / Manual batteries.

- Reduce unwanted or uneconomic PV export.
- Preserve useful PV for household consumption.
- Restore inverter output automatically when conditions improve.
- Coordinate available PV with optional HBC battery charging.
- Optionally coordinate PV release for EV ECO charging using EVCC, EV-Control Pro (HESC), OmniBattery, or Universal / Manual.
- Protect against negative all-in prices with minimum-PV control and optional HBC grid charging.

> [!IMPORTANT]
> HPVC requires at least one usable inverter controller. Controllers can be configured manually through a writable Home Assistant `number` entity or a stable Home Assistant Action/service adapter, or discovered automatically for supported Enphase DPEL and Hoymiles/OpenDTU integrations. Limits can use Watts or Percent where the adapter supports them. HPVC controls through Home Assistant integrations; it does not communicate with inverter hardware directly.

See [Inverter compatibility](docs/05-inverter-compatibility.md) and [Configuration](docs/02-configuration.md) for the four compatibility statuses, current brand/integration matrix and configuration.

<p align="center">
  <img src="assets/screenshots/dashboard_main.png" alt="Home PV Control dashboard" width="70%">
</p>

Explicit manual OFF and the Cancel automatic resume button record a Home Assistant restore request. HPVC can then restore verified inverter limits even while unrelated required grid, price or PV sensors are unavailable; pending automatic resume and Smart Update still gate that path.

## Contents

- [Main features](#main-features)
- [Safety](#safety)
- [Requirements](#requirements)
- [Quick install](#quick-install)
- [How HPVC works](#how-hpvc-works)
- [Architecture](#architecture)
- [Home Battery Control integration](#home-battery-control-integration)
- [EV ECO (new in v2.0.0)](#ev-eco-new-in-v200)
- [Dashboard](#dashboard)
- [Shipped defaults](#shipped-defaults)
- [Accuracy, Insights and reports](#accuracy-insights-and-reports)
- [Screenshots](#screenshots)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)
- [Documentation](#documentation)
- [Support](#support)
- [Repository structure](#repository-structure)
- [Support the project](#support-the-project)
- [Credits](#credits)
- [License](#license)
- [Disclaimer](#disclaimer)

## Main features

HPVC v2.0.0 supports standalone PV control with optional battery and EV coordination. Battery and EV sources are selected independently. HPVC controls PV inverter output while external controllers retain authority over battery strategy, battery power and EV charging current.

### ☀️ PV control

- Standalone PV export control with dynamic limiting and automatic import recovery.
- Multi-inverter support with independent minimum and maximum power limits in Watts or Percent.
- Generic Home Assistant Number entity and Action/service adapters.
- Automatic Enphase Envoy DPEL and Hoymiles/OpenDTU discovery.
- Negative all-in-price minimum-PV protection and Night Restore with hysteresis.

### 🧠 Reliability

- Healthy inverters continue operating when another configured inverter becomes unavailable.
- Degraded-mode grid-target correction uses only controllable inverter capacity.
- Automatic proportional rebalance when an unavailable inverter recovers, accounting for command step size.
- Inverter telemetry freshness, write/readback verification and bounded automatic safety recovery.
- Safe shutdown, restoration and independent recovery paths.

### 🔋 Battery integration

- **HBC / HBC+**, **OmniBattery 2.1.0** and **Universal / Manual** battery sources.
- Up to six manually configured batteries with signed AC power, SOC, charging demand or automatic power detection, maximum charging power and optional taper/availability mapping.
- HBC Charge Priority and optional grid charging during negative prices.
- Battery eligibility, verified charging headroom, SOC cutoffs and taper-aware coordination.
- **Enable Batteries** is independent of EV ECO. Switching battery sources automatically pauses coordination, verifies release of the previous authority and resumes only when the new source is ready.
- The dashboard displays one battery count badge and the selected provider's live status, individual battery information and applicable price intervals.
- OmniBattery price intervals use its native timeline, including tomorrow when available. Colours represent charging, discharging and combined or overlapping actions. Missing prices remain gaps.
- Provider-aware battery Insights and HTML/TXT reports include battery telemetry, capacity, native operating status, taper and recovery information.

Multiple providers may be installed, but only one verified active manager per function may receive coordination. Conflicting or unavailable ownership evidence blocks exceptional PV release while ordinary PV regulation and safe restoration remain available.

See [battery configuration](docs/02-configuration.md#omnibattery-21-setup-v200) and [manual battery setup](docs/02-configuration.md#universal--manual-batteries-v200) for source requirements and detailed behavior.

### 🚗 EV ECO integration

- EVCC, EV-Control Pro (HESC), OmniBattery and Universal / Manual, supporting up to two chargers where the provider permits it. OmniBattery supports one native EV charger.
- EV First / Battery First priority for PV release without commanding charger current.
- EV-Control Pro supports verified Full PV release and Adaptive PV release using independent solar control and measured charging power.
- Bounded solar discovery, measured charging-power tracking, verified ownership and price/inverter safety gates.
- Separate **Battery PV Release** and **EV ECO PV Release** indicators can both be On without implying guaranteed power allocations.

### 📊 Visibility and diagnostics

- Today's Insights and Power Control history.
- Daily Control Accuracy with four loss factors.
- Ready-to-import dashboard with live status, Power Flow and provider-specific cards.
- On-demand HTML and TXT support reports using the same provider filters and event classification.

### 🔄 Maintenance

- Smart Update from the HPVC dashboard on supported installations.
- Home Assistant websocket dependency verification and transaction-safe update, rollback and recovery.
- Manual upgrade and verified safe uninstall workflows.
- Five managed Node-RED tabs, including **HPVC Maintenance v2.0.0** for updater, persistence, recovery and removal logic.

## Safety

Exceptional Battery and EV ECO PV Release writes are authorized by short-lived (30-second) evaluation leases. Live source freshness, provider identity, current charging eligibility and applicable capacity/price/grid gates are rechecked before dispatch. Ordinary limiting/restoration is independent of these leases. Every new provider selection requires a current-session restoration/drain witness. Manual battery status mappings require recent reports unless they are HA input helpers.


HPVC validates required inputs, inverter control paths and configuration before sending writes, and uses bounded recovery, telemetry freshness checks and safe shutdown/restore behavior.

See [How HPVC works](docs/03-how-it-works.md) for the safety model and [Troubleshooting](docs/04-troubleshooting.md) for recovery cases.

## Requirements

- Home Assistant Core **2025.12 or newer** with package support. Earlier versions may work but are outside the documented support baseline.
- A supported Node-RED runtime and `node-red-contrib-home-assistant-websocket` 0.82.0 (the exported flow version). Use the supported add-on’s bundled runtime; Node.js 22 is recommended for standalone use. Earlier palette versions and newer versions require compatibility testing.
- One or more usable PV controllers. HPVC supports manually configured writable `number.*` active-power limits and Home Assistant Action/service adapters, plus auto-detected Enphase Envoy DPEL controllers (Enphase Envoy Installer 0.10.2+) and Hoymiles/OpenDTU controllers exposed through MQTT Auto Discovery.
- A valid grid-power sensor, market/export-price sensor, all-in-price sensor and PV-power sensor.
- ApexCharts Card 3.0.0 or later for the supplied dashboard graphs and native Power Flow header toggles.
- Home Battery Control only for optional HBC execution tracking and Charge Priority.

## Quick install

1. Copy `home assistant/hpvc_config.yaml` to `/config/packages/hpvc_config.yaml`.

   Make sure packages are enabled in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Copy `home assistant/hpvc_dashboard.yaml` to `/config/hpvc_dashboard.yaml`, then add this to `configuration.yaml`:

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

3. Check the Home Assistant configuration and restart Home Assistant.

4. Import `node-red/hpvc_flow.json` into Node-RED and deploy it.

5. Open **Home PV Control → Settings** and configure the sensors. Manual inverter slots support Number entities or Action/service controllers. Compatible Enphase DPEL and OpenDTU/Hoymiles controllers are auto-detected. For OpenDTU, rated power comes from `/api/limit/status` `max_power`; otherwise, set **Full Limit** manually (never inferred from the Number entity's `max`). For Enphase, always configure **Max power** and **Min power** manually; DPEL `min`/`max` attributes define command limits, not rated power.

HPVC enables automatically when the required configuration and live inputs are valid. Auto-detected Enphase and OpenDTU/Hoymiles controllers share the same maximum of ten effective controller slots as manual controllers.

For dependencies, existing `homeassistant:` / `lovelace:` sections, custom dashboards and first-run verification, see the [full installation guide](docs/01-installation.md).

## How HPVC works

HPVC schedules normal evaluations at the configured **PV Cooldown** cadence, from **2–60 seconds** with a shipped default of **10 seconds**. Startup, settings changes and safety/recovery events can trigger immediate evaluations independently of that normal cadence.

It dynamically limits or restores PV output while respecting configured deadband, cooldown, inverter availability and optional HBC Charge Priority. Multi-inverter systems continue operating with healthy inverters if another becomes unavailable, and recovered inverters are automatically rebalanced.

See [How HPVC works](docs/03-how-it-works.md) for the complete control sequence, target calculations, inverter recovery, safety gates, HBC coordination and runtime behavior.

## Architecture

```mermaid
flowchart LR
    subgraph HA["Home Assistant"]
        PRICE["Market / all-in price"]
        GRID["Grid power"]
        PV["Total PV power"]
        HBC["Optional HBC / OmniBattery"]
        BAT["Battery telemetry"]
        CFG["HPVC settings"]
    end

    HPVC["Home PV Control<br/>Node-RED"]

    ALLOC["Per-inverter target allocation"]

    subgraph INV["PV inverters"]
        INV1["Inverter 1"]
        INVN["Inverter ..."]
    end

    PRICE --> HPVC
    GRID --> HPVC
    PV --> HPVC
    HBC <--> HPVC
    BAT --> HPVC
    CFG --> HPVC

    HPVC --> ALLOC
    ALLOC -->|"Number entity / Action service"| INV1
    ALLOC -->|"Number entity / Action service"| INVN
```

Node-RED runs the HPVC control engine while Home Assistant provides live sensors, configuration, helpers and the dashboard. HPVC can coordinate optional HBC control and dynamically distribute the calculated PV target across multiple inverter control paths.

See [How HPVC works → Node-RED flow architecture](docs/03-how-it-works.md#node-red-flow-architecture) for the detailed control architecture, recovery behavior and runtime model.

## Home Battery Control integration

HPVC optionally coordinates PV control with Home Battery Control (HBC), including Charge Priority, negative-price charging, multi-battery eligibility, taper handling and degraded operation. It observes HBC's executing `active_sub_strategy`; only `Charge` or `Charge PV` activates Charge Priority. HBC retains control of its normal strategy.

**HBC+ v1.4 compatibility:** Select the shared **HBC / HBC+** battery option for original HBC or [HBC+ v1.4.0](https://github.com/CodeRubbere/HASS-HBC-Plus/releases/tag/v1.4.0). HPVC detects the active controller and shares the existing HBC telemetry, graphs and Insights. HBC+ requires verified health, supported versions, a live heartbeat and no conflicting or duplicate runtime. The v1.4.0 contract was audited; later compatible 1.x versions require live validation. Run only one active HBC-family controller.

For HBC+, negative-price charging uses the native strategy arbiter with a renewable 30-minute hold and acknowledged release. HPVC restores the original charge goal only if it still owns the change and respects manual or higher-priority changes. Unverified release retains the restoration lock. Original HBC retains its existing strategy and goal restoration path.

Battery First rechecks live battery readings before queued EV increases. Changed battery power, SOC or settings invalidate the increase.

OmniBattery and Universal / Manual batteries are also supported as independent alternatives. See [HBC configuration](docs/02-configuration.md#hbc-integration), [OmniBattery configuration](docs/02-configuration.md#omnibattery-21-setup-v200) and [HBC Charge Priority](docs/03-how-it-works.md#hbc-battery-charge-priority).

## EV ECO (new in v2.0.0)

EV ECO provides optional PV-release coordination. The charger or external integration retains control of charging current and vehicle charging.

- **Enable EV ECO:** Starts OFF on a fresh installation. Configure the selected source in **Settings → Optional EV ECO Setup**. Switching an enabled source pauses coordination and resumes only after verified handover. A previously OFF switch stays OFF.
- **Universal / Manual:** Map ECO mode, actual charging power and reliable connection/status information. EV1 and EV2 have independent settings, including optional waiting-for-solar mappings and fixed or dynamic power bounds.
- **EVCC:** Uses read-only loadpoint, solar mode, connection and charging-power data.
- **EV-Control Pro (HESC):** Supports [Full PV release and Adaptive](docs/01-installation.md#ev-control-pro-release-modes). Adaptive supports up to two controlled cars, one eligible release owner, native power estimates and manual fallback where appropriate. Invalid native installer limits block release.
- **OmniBattery:** Uses native solar mode, connection, power and verified charging authority for one charger.
- **Solar charging priority:** EV First favors eligible EV demand. Battery First respects verified battery demand and measured charging, even with HBC Strategy Control OFF.
- **Safety:** Nonpositive all-in import prices veto EV-driven full-PV release. Price, telemetry and inverter safety checks remain active.

Both PV release indicators may be On simultaneously. They describe PV allowance decisions rather than guaranteed allocation to either load.

See [Configuration](docs/02-configuration.md#ev-eco-setup-and-solar-priority-v170), [How it works](docs/03-how-it-works.md#ev-eco-pv-priority-coordinator-v170) and [Troubleshooting](docs/04-troubleshooting.md#ev-eco-and-source-switching-v170).

## Dashboard

The supplied dashboard provides three main working areas:

- **Main** — HPVC status, Power Flow, prices, control states and selected battery/EV live status. Tap a coloured Power Flow header value to show or hide its curve. Header and graph readings share the same five-minute averages in kW (negative export and battery charging).
- **Settings** — sensor selection, inverter controls, thresholds, battery and EV setup, and maintenance. Both optional selectors default to Disabled. Setup messages use blue for unconfigured/pending, green for validated and amber for warnings. Master switches retain their preferences across reloads while invalid activation is rejected or paused by the safety and readiness checks.
- **Report** — on-demand HTML/TXT diagnostics for installation checks, troubleshooting and support.

See [Installation](docs/01-installation.md) and [Configuration](docs/02-configuration.md) for setup details.

## Shipped defaults

HPVC ships with conservative starting values for price control, grid thresholds, cooldown, deadband and HBC behavior. They are starting points rather than universal recommendations.

See [Configuration → Shipped defaults](docs/02-configuration.md#shipped-defaults) for the authoritative defaults table, price-sensor guidance and adjustment notes.

## Accuracy, Insights and reports

HPVC provides Daily Control Accuracy, operational Insights, Power Control history and HTML/TXT reports covering inverter, sensor, battery, EV and runtime diagnostics. Both report formats share the same data model, provider filters and event classification.

Reports include the Executive Summary, live readings, release demand, priority, authorization and ownership. Unverified readings are identified. The dashboard displays the newest ten Insight groups, with retained current-day history available in reports.

**Insight colors:** 🟡 PV control and release · 🟣 Battery · 🔵 EV · 🟢 Price · ⚪ System · 🔴 Warnings and critical failures.

A logged **+W requested** entry describes inverter allowance, not confirmed charging power.

See [Accuracy and factor attribution](docs/03-how-it-works.md#accuracy-and-factor-attribution) and [Report generation and diagnostics](docs/03-how-it-works.md#report-generation-and-diagnostics).

## Screenshots

> Screenshots illustrate the dashboard layout; they were not recaptured from a live installation of this final audit candidate. The current YAML and regression-tested conditional cards are authoritative.

The bundled screenshots are retained for orientation and may show an earlier HPVC version. The shipped v2.0.0 Home Assistant YAML and Node-RED flow are authoritative.

### Settings

<p align="center">
  <img src="assets/screenshots/dashboard_settings.png" alt="Home PV Control settings" width="50%">
</p>

### Report

<p align="center">
  <img src="assets/screenshots/hpvc_report.png" alt="HPVC report" width="50%">
</p>

### Node-RED flow

![Home PV Control Node-RED flow](assets/screenshots/node_red_flow.png)

## Upgrading

**Direct upgrade: v1.6.2 → v2.0.0.** The unpublished v1.7.0 development work is included. No intermediate installation is required.

**Important — upgrading from v1.6.2 or an earlier unpatched build:** do not use the old Smart Updater, automatic Remove HPVC flows or Full uninstall actions. Their HTTP helpers can corrupt Unicode in unrelated Node-RED flows. Back up all flows and HPVC files, disable HPVC, verify safe PV restoration and HBC override release, then remove only verified HPVC tabs using the native Node-RED editor. Stop if safe shutdown or ownership cannot be verified. Follow the [manual upgrade procedure](docs/01-installation.md#manual-upgrade).

### Smart Update

Supported on Home Assistant OS / Supervised with the Node-RED add-on and patched maintenance helpers. Other installations should use the manual update method.

Use **Settings → Maintenance → HPVC updates**. Smart Update preserves configuration and saved data and provides verified replacement, rollback and recovery. Use **Quick Reload Home Assistant** when prompted.

See [Smart Update](docs/01-installation.md#smart-update-from-v153-onward) for prerequisites and recovery instructions.

### v2.0.0 install notes

Replace the package, managed dashboard and complete five-tab Node-RED flow together. Back up the previous installation and avoid duplicate active HPVC tabs. Battery and EV integrations remain optional.

See [v2.0.0 release notes](releases/v2.0.0/release.md) and the [installation guide](docs/01-installation.md).

## Uninstalling

Full uninstall checks the managed data and report directories before removing tabs and again before deleting files. Unexpected files, directories or symbolic links stop cleanup. Inspect the Node-RED log and back up unexpected content outside the managed directories before retrying. An interrupted update may leave recovery files that require review.

On patched installations only, use **Settings → Uninstall HPVC** for the supplied safe uninstall workflow. If you only need to rebuild the Node-RED side, use **Settings → Maintenance → Manual upgrade → Remove HPVC flows** instead.

See [Installation → Full uninstall](docs/01-installation.md#full-uninstall) for the authoritative uninstall procedure, owned-file behavior and recovery guidance.

## Documentation

- [Installation](docs/01-installation.md)
- [Configuration](docs/02-configuration.md)
- [How it works](docs/03-how-it-works.md)
- [Troubleshooting](docs/04-troubleshooting.md)
- [Inverter compatibility](docs/05-inverter-compatibility.md)
- [Documentation index](docs/README.md)
- [Changelog](CHANGELOG.md)
- [v2.0.0 release notes](releases/v2.0.0/release.md)

For Home Battery Control itself, see the [HBC documentation](https://docs.homebatterycontrol.com/).

## Support

The HTML support report is published at `/local/hpvc/support-report.html`. With **Enable Insights** on, the dashboard keeps the **Generate report → Generating… → View report** workflow.

Before opening an issue:

1. Generate an HPVC support report.
2. Remove private entity names or data you do not want to share.
3. Include the HPVC, Home Assistant and Node-RED versions.
4. Describe the expected behavior and what actually happened.

Use [GitHub Issues](https://github.com/BioPC/home-pv-control/issues) for reproducible bugs and feature requests.

## Repository structure

```text
home assistant/
  hpvc_config.yaml      # Home Assistant package and helpers
  hpvc_dashboard.yaml   # Dashboard source; may be copied to /config/hpvc_dashboard.yaml or pasted into a HA dashboard/view

node-red/
  hpvc_flow.json        # Importable Node-RED flow with five managed tabs
  insight-classifier.js # Canonical source
  uninstall-finalizer.js # Detached cleanup source

tests/                  # Offline validator and regression suites
.github/                # CI and issue templates

examples/
  hoymiles-opendtu.reference.json
  enphase-envoy-dpel.reference.json

assets/
  banner.png
  logo.png
  screenshots/
    dashboard_main.png
    dashboard_settings.png
    hpvc_report.png
    node_red_flow.png

docs/
  01-installation.md
  02-configuration.md
  03-how-it-works.md
  04-troubleshooting.md
  05-inverter-compatibility.md
  README.md

releases/
  v1.0.0/
  ...
  v1.7.0/  # Unpublished development archive
  v2.0.0/
```

## Support the project

Home PV Control is free and open source. If you find it useful, you can support continued development.

<p align="left">
  <a href="https://ko-fi.com/mperez"><img src="https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://paypal.me/MPerezCabrera"><img src="https://img.shields.io/badge/PayPal-Support%20me-003087?logo=paypal&logoColor=white" alt="Support with PayPal"></a>
</p>

## Credits

Inspired by the Home Assistant and Node-RED workflow of [Home Battery Control](https://github.com/gitcodebob/marstek-venus-rs485-node-red) by gitcodebob.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

## Disclaimer

Home PV Control modifies PV inverter power limits through Home Assistant and Node-RED integrations.

By using this software, you acknowledge that:

- You are responsible for verifying that your inverter, Home Assistant and Node-RED configuration are compatible and correctly configured.
- Incorrect configuration may reduce solar production, produce unexpected inverter behavior or fail to achieve the intended energy-management strategy.
- The software is provided “as is” without warranty of any kind.
- Always verify configuration changes safely before using them in a production energy system.
- The author is not responsible for financial loss, equipment damage, data loss, regulatory issues or other consequences resulting from use of this project.

Use this project at your own risk.

### v1.7.0 battery telemetry freshness
- Battery freshness: the existing 30-second source freshness snapshot includes M1–M6 AC power and SOC last_reported timestamps and values. Valid recent matching snapshots supplement legacy change timestamps in battery eligibility and physical attribution; unchanged values can be confirmed without new entities. Existing timeouts and recovery delay remain. Same-cycle single-battery HBC safety duplicates are consolidated; distinct or multi-battery faults remain visible. HA reports must originate from genuine device reads; cached republishes cannot prove device communication.

- Report audit: no-sample accuracy metrics display an em dash rather than zero; inverter write reasons use actual retained write results. Source freshness ages use valid HA report timestamps where available, with state timestamp fallback. The report adds battery power and individual SOC, explicit price-zone and restore context, compact conditional HTML safety details, expandable battery diagnostics, attribution retention coverage, counter coverage notes and Insight category/severity filters. Explicit matching recovery events annotate historical faults without rewriting history; unmatched warnings are not assumed active. HTML and TXT use a synchronized section order and the native embedded TXT download is retained. Display-only priority labels use EV First / Battery First; stored option values are unchanged.

EV Insights share the same provider-aware event and color rules in the dashboard and HTML/TXT reports. Explicit charger states are used where available; idle power does not establish a completed session. Only the selected EV provider’s events are shown, with the full journal retained.
