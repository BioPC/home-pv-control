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

**Smart PV optimization for dynamic electricity contracts with optional battery and EV coordination.**

Home PV Control (HPVC) automatically limits and restores solar inverter output through Home Assistant and Node-RED, optimizing solar energy usage based on electricity prices and household consumption.

- Reduce unwanted or uneconomic PV export.
- Maximize solar self-consumption.
- Automatically restore inverter output when conditions improve.
- Coordinate battery charging with HBC / HBC+, OmniBattery or Universal / Manual.
- Support EV solar charging through EVCC, EV-Control Pro (HESC), OmniBattery or Universal / Manual.
- Protect against negative electricity prices.

> [!IMPORTANT]
> HPVC requires at least one controllable PV inverter. It supports Home Assistant Number entities, Action/service control and automatic discovery of compatible Hoymiles/OpenDTU and Enphase DPEL controllers. Power limits can be configured in Watts or Percent, depending on the adapter. All inverter control operates through Home Assistant integrations.

See [Inverter compatibility](docs/05-inverter-compatibility.md) and [Configuration](docs/02-configuration.md) for the four compatibility statuses, current brand/integration matrix and configuration.

<p align="center">
  <img src="assets/screenshots/dashboard_main.png" alt="Home PV Control dashboard" width="70%">
</p>

## Contents

| 🚀 Getting started | ⚙️ Features & operation | 📚 Project & support |
| --- | --- | --- |
| [Main features](#main-features) | [How HPVC works](#how-hpvc-works) | [Upgrading](#upgrading) |
| [Safety](#safety) | [Architecture](#architecture) | [Uninstalling](#uninstalling) |
| [Requirements](#requirements) | [Battery integration](#battery-integration) | [Documentation](#documentation) |
| [Quick install](#quick-install) | [EV ECO integration](#ev-eco-integration) | [Support](#support) |
|  | [Dashboard](#dashboard) | [Repository structure](#repository-structure) |
|  | [Shipped defaults](#shipped-defaults) | [Support the project](#support-the-project) |
|  | [Accuracy, Insights and reports](#accuracy-insights-and-reports) | [Credits & Thanks](#credits--thanks) |
|  | [Screenshots](#screenshots) | [License](#license) |
|  |  | [Disclaimer](#disclaimer) |

## Main features

### ☀️ PV control

- Dynamic export limiting, import recovery and automatic PV restoration.
- Up to ten inverter controllers with individual Watt or Percent limits.
- Manual Number entity and Action/service control.
- Automatic Hoymiles/OpenDTU and Enphase Envoy DPEL discovery.
- Negative-price protection and Night Restore.

### 🧠 Reliability

- Inverter availability checks and automatic power redistribution.
- Verified inverter writes, safe shutdown and automatic recovery.

### 🔋 Battery integration

- HBC / HBC+, OmniBattery and Universal / Manual.
- Up to six manually configured batteries.
- Charge Priority, charging headroom, SOC and taper protection.
- Optional battery grid charging during negative prices.

### 🚗 EV ECO integration

- EVCC, EV-Control Pro (HESC), OmniBattery and Universal / Manual.
- Up to two chargers where supported by the selected integration.
- Adaptive PV release and EV First / Battery First solar priority.
- Automatic, verified integration switching for batteries and EVs.

### 📊 Visibility and diagnostics

- Live dashboard, Power Flow, price graphs and Daily Control Accuracy.
- Provider-specific Insights and downloadable HTML/TXT reports.

### 🔄 Maintenance

- Smart Update, manual upgrade, rollback and safe uninstall.

## Safety

HPVC includes built-in safeguards to ensure reliable inverter control:

- Configuration and live sensor validation.
- Protection against unavailable or outdated data.
- Battery and EV PV release eligibility checks.
- Automatic inverter recovery and rebalancing.
- Safe shutdown and inverter restoration.

See [How HPVC works](docs/03-how-it-works.md) and [Troubleshooting](docs/04-troubleshooting.md) for details.

## Requirements

- **Home Assistant Core 2025.12 or newer** with package support.
- **Node-RED** with `node-red-contrib-home-assistant-websocket` 0.82.0 and Global Context Store enabled. Node.js 22 is recommended for standalone installations.
- At least one [compatible PV inverter controller](docs/05-inverter-compatibility.md).
- Grid power, PV power, market/export price and all-in import price sensors.
- **ApexCharts Card 3.0.0 or newer** for the supplied dashboard.
- Battery and EV integrations are optional and only required when using their respective coordination features.

Other software versions may work but require compatibility testing.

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

5. Open **Home PV Control → Settings** and configure your sensors and inverter controllers. Compatible Enphase DPEL and Hoymiles/OpenDTU controllers are detected automatically. Other inverters can be configured manually.

HPVC supports up to ten inverter controllers and enables automatically once the required configuration and live inputs are valid.

For inverter configuration, dependencies, dashboard setup and first-run verification, see the [full installation guide](docs/01-installation.md).

## How HPVC works

HPVC continuously evaluates electricity prices, grid power, solar production and available battery and EV demand to determine the appropriate PV inverter output.

- Dynamically limits or restores PV output.
- Distributes power across available inverters.
- Coordinates solar energy with optional battery and EV charging.
- Automatically adapts to changing conditions and inverter availability.

Normal evaluations run every **10 seconds** by default, configurable from **2–60 seconds**. Safety events can trigger immediate evaluations.

See [How HPVC works](docs/03-how-it-works.md) for detailed control logic, safety limits and recovery behavior.

## Architecture

```mermaid
flowchart TD
    subgraph HA["Home Assistant"]
        S["Electricity prices<br/>Grid power · PV power · Settings"]
        B["Optional battery integration<br/>HBC / HBC+ · OmniBattery · Manual"]
        EV["Optional EV integration<br/>EVCC · EV-Control Pro · OmniBattery · Manual"]
    end

    HPVC["Home PV Control<br/>Node-RED"]

    S --> HPVC
    B -->|Battery telemetry| HPVC
    EV -->|EV telemetry| HPVC

    HPVC -. HBC strategy coordination .-> B
    HPVC -. HESC Full PV acknowledgement .-> EV

    HPVC --> A["Per-inverter target allocation"]
    A --> C["Home Assistant inverter controls"]
    C --> I1["Inverter 1"]
    C --> IN["Inverters 2–10 (optional)"]

    HPVC --> D["Dashboard · Insights · Reports"]
```

Node-RED runs the HPVC control engine using Home Assistant sensors and settings. Battery and EV integrations are optional and selected independently. HPVC controls PV inverter output through Home Assistant and coordinates additional solar power using verified battery and EV demand. HBC strategy coordination and the HESC Full PV release acknowledgement are specific to those integrations.

See [How HPVC works → Node-RED flow architecture](docs/03-how-it-works.md#node-red-flow-architecture) for the detailed control architecture, recovery behavior and runtime model.

## Battery integration

HPVC coordinates available solar power with the selected battery integration while the battery controller manages charging and discharging.

| Integration | Support |
| --- | --- |
| HBC / HBC+ | Charge Priority and negative-price grid charging |
| OmniBattery | Native charging demand and taper-aware PV release |
| Universal / Manual | Up to six manually configured batteries |

Configure the desired source in **Settings → Optional Battery Setup** before enabling Batteries.

See [Battery configuration](docs/02-configuration.md).

## EV ECO integration

HPVC releases additional PV output for solar charging while the selected charging integration manages charging current.

| Integration | Support |
| --- | --- |
| EVCC | Up to two loadpoints |
| EV-Control Pro (HESC) | Full PV release or Adaptive, up to two cars |
| OmniBattery | One native EV charger |
| Universal / Manual | Up to two manually configured chargers |

Choose **EV First** or **Battery First** as the solar priority. Configure the desired source in **Settings → Optional EV ECO Setup** before enabling EV ECO.

See [EV ECO configuration](docs/02-configuration.md#ev-eco-setup-and-solar-priority-v170).

## Dashboard

- **Main** — live power flow, prices, inverter status, battery and EV coordination, accuracy and Insights.
- **Settings** — configuration, integrations and maintenance.
- **Report** — diagnostics and HTML/TXT reports.

Only the selected battery and EV integrations are displayed.

## Shipped defaults

HPVC includes conservative default settings for price thresholds, grid control, cooldown and battery coordination. Adjust them to suit your installation.

See [Shipped defaults](docs/02-configuration.md#shipped-defaults) for all default values.

## Accuracy, Insights and reports

Daily Control Accuracy measures grid-target tracking. Insights record meaningful control decisions, integration activity, faults and recoveries.

**Insight colors:** 🟡 PV · 🟣 Battery · 🔵 EV · 🟢 Price · ⚪ System · 🔴 Warnings

Generate a report in Master Control for current-day history and detailed diagnostics in HTML or TXT.

See [accuracy and factor attribution](docs/03-how-it-works.md#accuracy-and-factor-attribution) and [reporting](docs/03-how-it-works.md#report-generation-and-diagnostics).

## Screenshots

*Screenshots may show an earlier HPVC version.*

<details>
<summary><strong>⚙️ Settings</strong></summary>

<p align="center">
  <img src="assets/screenshots/dashboard_settings.png" alt="Home PV Control settings" width="50%">
</p>

</details>

<details>
<summary><strong>📊 HTML report</strong></summary>

<p align="center">
  <img src="assets/screenshots/hpvc_report.png" alt="Home PV Control report" width="50%">
</p>

</details>

<details>
<summary><strong>🔄 Node-RED flow</strong></summary>

![Home PV Control Node-RED flow](assets/screenshots/node_red_flow.png)

</details>

## Upgrading

**Direct upgrade: v1.6.2 → v2.0.0.** No intermediate release is needed.

> [!WARNING]
> On v1.6.2 and earlier unpatched builds, do not use Smart Update, automatic Remove HPVC flows or Full uninstall. They can corrupt Unicode text in unrelated Node-RED flows. Back up your files and flows, disable HPVC, verify inverter restoration and release any HPVC-owned HBC override before removing the old HPVC tabs. Follow the [manual upgrade procedure](docs/01-installation.md#manual-upgrade).

### Smart Update

Available on supported Home Assistant OS / Supervised installations with the Node-RED add-on and patched maintenance helpers.

Go to **Settings → Maintenance → HPVC updates**. See [Smart Update instructions](docs/01-installation.md#smart-update-from-v153-onward).

### v2.0.0 install notes

Always replace the package, dashboard and complete Node-RED flow together. See [release notes](releases/v2.0.0/release.md).

## Uninstalling

HPVC includes a safe uninstall procedure that restores inverter limits, releases any HPVC-owned HBC override and removes HPVC-owned flows, entities and saved data.

- Go to **Settings → Uninstall HPVC** on a patched installation.
- Follow the on-screen instructions and wait for completion.
- Keep Node-RED running until the uninstall has been verified.

> [!IMPORTANT]
> On v1.6.2 or earlier unpatched versions, follow the manual removal instructions. Never delete the HPVC package before safe shutdown is complete.

For detailed instructions, see [Full uninstall](docs/01-installation.md#full-uninstall).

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

<details>
<summary><strong>View repository files</strong></summary>

```text
home assistant/
├── hpvc_config.yaml
└── hpvc_dashboard.yaml

node-red/
└── hpvc_flow.json

docs/
├── README.md
├── 01-installation.md
├── 02-configuration.md
├── 03-how-it-works.md
├── 04-troubleshooting.md
└── 05-inverter-compatibility.md

examples/
├── hoymiles-opendtu.reference.json
└── enphase-envoy-dpel.reference.json

assets/
├── banner.png
├── logo.png
└── screenshots/
    ├── dashboard_main.png
    ├── dashboard_settings.png
    ├── hpvc_report.png
    └── node_red_flow.png

releases/
├── ...
└── v2.0.0/
    └── release.md

README.md
CHANGELOG.md
RELEASE_NOTES.md
SECURITY.md
LICENSE
```

</details>

**For installation, only the Home Assistant package, dashboard and `hpvc_flow.json` are required.**

## Support the project

Home PV Control is free and open source. If you find it useful, you can support continued development.

<p align="left">
  <a href="https://ko-fi.com/mperez"><img src="https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://paypal.me/MPerezCabrera"><img src="https://img.shields.io/badge/PayPal-Support%20me-003087?logo=paypal&logoColor=white" alt="Support with PayPal"></a>
</p>

## Credits & Thanks

Home PV Control was inspired by the Home Assistant and Node-RED workflow of [Home Battery Control](https://github.com/gitcodebob/marstek-venus-rs485-node-red) by **gitcodebob**.

Special thanks to the creators, maintainers and contributors of:

- [Home Battery Control (HBC)](https://github.com/gitcodebob/marstek-venus-rs485-node-red)
- [HBC+](https://github.com/CodeRubbere/HASS-HBC-Plus)
- [OmniBattery](https://github.com/ffunes/Omnibattery)
- [EV-Control Pro (HESC)](https://github.com/satscan1/ev-control-pro)
- [EVCC](https://github.com/evcc-io/evcc)
- [Home Assistant](https://www.home-assistant.io/)
- [Node-RED](https://nodered.org/)

Their work helps make open-source home energy management possible.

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