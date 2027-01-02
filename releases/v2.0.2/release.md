# Home PV Control v2.0.2 — Release notes

## Battery and EV ECO recovery

-If a previously enabled integration loses readiness, HPVC pauses its PV coordination and keeps the selected source. After two minutes offline, the affected switch turns off and Master Control shows a pending recovery. When the same integration is ready and Node-RED is healthy for 30 continuous seconds, HPVC restores the switch.
-Battery and EV ECO recovery run independently. Turn the affected switch off during the grace period or cancel pending recovery in Master Control. A failed manual enable attempt never schedules recovery. EV-Control Pro (HESC) stays selected during outages.
-Insights and HTML and TXT reports show recovery events for the selected provider. The package includes the recovery sensors, scripts and automation. No manual configuration is required.

## Recovery timeout and controller conflicts

-Automatic recovery expires 24 hours after the first fault, even if the integration briefly reconnects. HPVC leaves the switch off and keeps your selected source and settings. After resolving the issue, enable the switch manually. Master Control, Insights and reports show the expiry.
-When an integration still controls a device, HPVC names the competing controller and explains what to check. This also applies when both sources are set to Universal / Manual. You can keep other integrations installed if their control is verifiably inactive.

## Smart Update status after Quick Reload

-After a successful update, the dashboard could keep showing “Verifying installed version” until you pressed **Check for updates**. HPVC now confirms the installed version with Home Assistant and waits for Node-RED to receive the updated states before checking GitHub automatically.
-When the installed and latest versions match, the dashboard shows **Up to date (v2.0.2)**. If the release check is delayed, the local verification message can remain visible.

## Upgrading

From v2.0.0 or v2.0.1, back up your configuration and flows, then follow the [Smart Update](../../docs/01-installation.md#smart-update) or [manual upgrade](../../docs/01-installation.md#manual-upgrade) instructions. Keep the Home Assistant package, dashboard and all five Node-RED tabs on the same release. Verify the selected integrations and inverter readback after restarting.

> [!WARNING]
> From v1.6.2 or earlier unpatched builds, follow the [manual upgrade procedure](../../docs/01-installation.md#manual-upgrade). The old Smart Update, automatic flow removal and Full uninstall actions can corrupt Unicode text in unrelated Node-RED flows.

See [Smart Update troubleshooting](../../docs/04-troubleshooting.md#smart-update-troubleshooting) and the [Changelog](../../CHANGELOG.md#v202).
