[← Main README](../README.md)

# HPVC documentation

These guides document **Home PV Control v2.0.0**. Start with the installation guide, then configure the required sensors and inverter controllers before enabling optional battery or EV coordination.

> **Upgrading?** You can upgrade directly from v1.6.2 to v2.0.0 using the [manual upgrade guide](01-installation.md#manual-upgrade).

<a name="guide-map"></a>
## Guides

| Guide | What it covers |
|---|---|
| [Installation](01-installation.md) | Requirements, fresh installation, verification, upgrades, maintenance and full uninstall |
| [Configuration](02-configuration.md) | Sensors, inverter setup, battery and EV sources, solar priority, thresholds and shipped defaults |
| [How it works](03-how-it-works.md) | PV control, release coordination, safety, runtime architecture, Insights and reports |
| [Troubleshooting](04-troubleshooting.md) | Configuration, inverter, battery, EV, dashboard, report and maintenance problems |
| [Inverter compatibility](05-inverter-compatibility.md) | Supported controller methods, discovery, compatibility matrix and readback requirements |

<a name="what-do-you-want-to-do"></a>
## Common tasks

- [Configure batteries](02-configuration.md#battery-configuration)
- [Configure EV ECO](02-configuration.md#ev-eco-setup-and-solar-priority)
- [Switch integration safely](02-configuration.md#automatic-integration-handover)
- [Manual upgrade from v1.6.2](01-installation.md#manual-upgrade)
- [Full uninstall](01-installation.md#full-uninstall)

<a name="release-information"></a>
## Releases

- [v2.0.0 release notes](../RELEASE_NOTES.md)
- [Full changelog](../CHANGELOG.md)
- [v2.0.0 release document](../releases/v2.0.0/release.md)
