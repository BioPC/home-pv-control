# Home PV Control v2.0.1 — Release notes

This patch improves compatibility with EVCC, EV-Control Pro, HBC+, OmniBattery and manually configured batteries.

- **EVCC** detects custom installation prefixes and checks for active loadpoints before switching providers.
- **EV-Control Pro** respects both the configured ECO mode and the optional solar switch during Adaptive PV release.
- **HBC+** uses a recent heartbeat to verify unchanged health reports and explains when its strategy arbiter is initializing.
- **OmniBattery** checks current telemetry before accepting steady idle or charger indicators.
- **Manual batteries and EV-Control Pro Adaptive** can confirm unchanged zero power from recent supporting readings.
- Smart Update, rollback, flow removal and uninstall recognize renamed HPVC tabs when their original tab and function IDs are intact.
- **Smart Update** verifies the installed version during activation recovery.

## Upgrading

From v2.0.0, back up your configuration and flows, then follow the [Smart Update](../../docs/01-installation.md#smart-update) or [manual upgrade](../../docs/01-installation.md#manual-upgrade) instructions. Keep the Home Assistant package, dashboard and all five Node-RED tabs on the same release. Verify the selected integrations and inverter readback after restarting.

> [!WARNING]
> From v1.6.2 or earlier unpatched builds, follow the [manual upgrade procedure](../../docs/01-installation.md#manual-upgrade). The old Smart Update, automatic flow removal and Full uninstall actions can corrupt Unicode text in unrelated Node-RED flows.

See [Configuration](../../docs/02-configuration.md#evcc), [Troubleshooting](../../docs/04-troubleshooting.md#ev-eco-and-source-switching) and the [Changelog](../../CHANGELOG.md#v201).
