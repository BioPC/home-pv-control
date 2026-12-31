# Home PV Control v2.0.0 — Release notes

Smart PV optimization for dynamic energy contracts, with optional battery and EV coordination in Home Assistant and Node-RED.

v2.0.0 is a major expansion of HPVC. It introduces multiple battery integrations, EV ECO charging support, improved dashboard monitoring and safer integration switching, while preserving standalone PV control.

You can upgrade directly from v1.6.2 using the manual upgrade procedure.

> [!IMPORTANT]
> When upgrading from v1.6.2 or earlier unpatched versions, do **not** use the old Smart Update, automatic Remove HPVC flows or Full uninstall actions. They can corrupt Unicode text in unrelated Node-RED flows. Back up your configuration and flows, disable HPVC, verify inverter restoration and release any HPVC-owned HBC override. Follow the [manual upgrade procedure](../../docs/01-installation.md#manual-upgrade).

## Battery integration

| Source | Support |
| --- | --- |
| HBC / HBC+ | Charge Priority and optional negative-price charging |
| OmniBattery 2.1.0 | Native charging demand, capacity and taper-aware PV release |
| Universal / Manual | Up to six independently configured batteries |

- The shared **HBC / HBC+** option supports original HBC and automatically detects HBC+ v1.4 when its runtime and permissions are valid. The original controller remains supported.
- Universal / Manual accepts actual AC power, SOC, charging demand or automatic power detection, maximum charging power and target SOC. Automatic detection requires measured charging; an explicit demand entity can enable PV release before charging starts.
- OmniBattery retains responsibility for battery operation and native voltage-taper protection. HPVC observes eligible demand and releases additional PV when verified conditions allow.
- **Enable Batteries** is independent of the selected EV source. It controls HPVC coordination, not the battery controller itself.

See [Battery configuration](../../docs/02-configuration.md#battery-configuration).

## EV ECO

EV ECO releases eligible solar power for EV charging. The charging integration or charger remains responsible for actual current and charging decisions.

| Source | Support |
| --- | --- |
| EVCC | Up to two loadpoints |
| EV-Control Pro (HESC) | Full PV release or Adaptive, up to two cars |
| OmniBattery | One native EV charger |
| Universal / Manual | Up to two configured chargers |

EV-Control Pro 5.1.0 supports an Adaptive mode with independent solar control and automatically detected charging-power bounds where available, or manual fallback values. Full PV release retains the verified full-output acknowledgement. Adaptive mode permits one eligible ECO release owner at a time, even with two configured cars.

Universal / Manual supports fixed or adjustable charging power and connection/status mapping, including comma-separated connected values.

Choose **EV First** or **Battery First** as the solar priority. HPVC preserves existing price, grid, battery-demand and inverter safety protections. It never directly sets EV charging current.

See [EV ECO configuration](../../docs/02-configuration.md#ev-eco-setup-and-solar-priority) and [EV-Control Pro release modes](../../docs/01-installation.md#ev-control-pro-release-modes).

## Dashboard and monitoring

- Independent battery and EV selectors, with Disabled first and the available sources listed alphabetically.
- Consistent setup messages and Master Control switches. Valid settings are distinguished from active coordination, and invalid activation is rejected.
- Automatic pause, verification and safe resumption when changing integrations. Temporary battery readiness gaps during HA restart or reload preserve the previous enabled preference.
- A single battery-count badge, with individual battery SOC and power and provider-specific status cards.
- Native OmniBattery price intervals with charging/discharging colours and available next-day prices. Missing data remains unavailable rather than being replaced with invented values.
- Independent Power Flow graph toggles for import, export, solar, battery and EV curves.

See [Configuration](../../docs/02-configuration.md) for dashboard settings.

## Insights and reports

- Consistent battery, EV, PV, price and system Insight categories across the dashboard and HTML/TXT reports.
- Purple battery, blue EV, yellow PV and green price information; genuine warnings and faults are shown in red.
- Provider-specific telemetry, status changes, capacity, recovery and PV-release events. Inactive-provider Insights are hidden from the selected-provider view without deleting the retained history.
- Improved Daily Control Accuracy, sensor freshness, inverter write results and decision diagnostics.
- Expanded battery and EV report sections, individual battery health, native taper information and separate authorization/acknowledgement indicators.
- Improved report navigation and native TXT download from the HTML report.

PV-release authorization is not proof of charging or a confirmed inverter response. Unverified or missing telemetry is identified rather than treated as zero.

## Safety and maintenance

- Independent authority checks prevent exceptional PV release when competing controllers, stale data or ambiguous ownership are detected.
- Additional PV release is revalidated against live conditions before inverter writes. Ordinary PV regulation, negative-price protection and safety restoration remain independent.
- Smart Update accepts newer versions only and preserves existing settings and unrelated Node-RED flows. Recovery now verifies the running Maintenance flow, managed package and live Home Assistant installed version before clearing stale activation gates.
- Improved verified inverter restoration, HBC/HBC+ override release and safe uninstall. Cleanup removes only HPVC-owned items and stops when restoration or ownership cannot be verified.
- Corrected UTF-8 handling during update and flow removal.

Automatic maintenance requires verified inverter readback and the supported Supervisor/Node-RED access. During full uninstall, restart Home Assistant Core only when instructed and leave Node-RED running until verified completion.

See [How HPVC works](../../docs/03-how-it-works.md) and [Troubleshooting](../../docs/04-troubleshooting.md).

## Upgrading from v1.6.2

1. Back up Home Assistant configuration, the complete Node-RED flows, HPVC dashboard and saved data.
2. Disable HPVC and independently verify full inverter restoration and release of any owned HBC override.
3. Remove only the verified old HPVC tabs in the native Node-RED editor.
4. Install the matching v2.0.0 package, dashboard and complete Node-RED flow. Restart Home Assistant and deploy the flow as required.
5. Verify the inverter settings, sensor mappings and selected integrations before enabling control. If a previously saved HBC or HESC source becomes Disabled, reselect the correct provider and enable coordination only after readiness is confirmed.

If activation fails, keep HPVC disabled and follow the documented recovery procedure using the matched previous files from backup.

See [Installation and upgrading](../../docs/01-installation.md) for the complete instructions.

## Requirements

- Home Assistant Core 2025.12 or newer.
- Supported Node-RED runtime and Home Assistant WebSocket 0.82.0, with Global Context Store enabled. Node.js 22 is recommended for standalone installations.
- At least one usable PV inverter controller and the required grid, PV and price sensors.
- ApexCharts Card 3.0.0 or later for the supplied dashboard.
- Battery and EV integrations are optional and installed independently.

Verify the release on your own installation, particularly inverter restoration, integration handover, update recovery and full uninstall. Screenshots are illustrative; the supplied dashboard, package and flow are authoritative.

[Main README](../../README.md) · [Configuration guide](../../docs/02-configuration.md) · [Full changelog](../../CHANGELOG.md)
