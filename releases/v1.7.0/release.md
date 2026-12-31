# Home PV Control v1.7.0 — Release notes

Standalone PV optimization for dynamic energy contracts. Optional HBC and EV ECO integration.

**Unpublished development archive:** v1.7.0 was not released on GitHub. All its changes were incorporated into [v2.0.0](../v2.0.0/release.md). Upgrade directly from v1.6.2 using the current [installation guide](../../docs/01-installation.md); do not install this intermediate candidate.

**Important — upgrading to v1.7.0 from v1.6.2 or an earlier unpatched build:** do not use the old Smart Updater, automatic Remove HPVC flows or Full uninstall actions. Their HTTP helpers can silently corrupt Unicode in unrelated Node-RED flows. Back up all flows and HPVC files, disable HPVC, independently verify safe PV restoration and HBC override release, then remove only verified HPVC tabs in the native Node-RED editor and follow the manual upgrade instructions. Stop if safe shutdown or ownership cannot be verified.

### EV ECO and PV coordination
- Optional Universal / Manual, EVCC and HESC integrations; EV First and Battery First priority, with price and battery-demand safeguards. HPVC grants PV allowance rather than controlling EV charging current directly.
- Supports two configured chargers; HESC request, acknowledgement, lease and single-owner safeguards. Independent Home Assistant safety and recovery automations remain available if Node-RED stops.
- Five Node-RED tabs (Inputs, Engine, Outputs, Reports, Maintenance); routine automation migration retains 14 HA automations. Manual OFF, removed-inverter restore obligations, Enphase DPEL protection and independent cancellation of automatic resume remain in place.

### Insights and reports
- Report audit: no-sample accuracy metrics display an em dash rather than zero; inverter write reasons use actual retained write results. Source freshness ages use valid HA report timestamps where available, with state timestamp fallback. The report adds battery power and individual SOC, explicit price-zone and restore context, compact conditional HTML safety details, expandable battery diagnostics, attribution retention coverage, counter coverage notes and Insight category/severity filters. Explicit matching recovery events annotate historical faults without rewriting history; unmatched warnings are not assumed active. HTML and TXT use a synchronized section order and the native embedded TXT download is retained. Display-only priority labels use EV First / Battery First; stored option values are unchanged.
- Report download uses a native UTF-8 TXT download link embedded in the HTML, preserving the timestamped filename and supporting saved reports without a separate TXT file.

- Battery freshness: the existing 30-second source freshness snapshot includes M1–M6 AC power and SOC last_reported timestamps and values. Valid recent matching snapshots supplement legacy change timestamps in battery eligibility and physical attribution; unchanged values can be confirmed without new entities. Existing timeouts and recovery delay remain. Same-cycle single-battery HBC safety duplicates are consolidated; distinct or multi-battery faults remain visible. HA reports must originate from genuine device reads; cached republishes cannot prove device communication.
- Canonical classification with separate functional category and severity; newest ten grouped dashboard entries, grouped HTML and raw TXT report history. Legacy history migration preserves available metadata; missing raw occurrences cannot be recovered.
- Persistent inverter write failure episodes, structured core-input fault deduplication and shared event identity. Targeted events use specific IDs and affected entities; other legacy events retain normalized IDs. Diagnostic ownership transfers tolerate interruptions of up to 30 seconds.
- Compact conditional EV Monitoring & Status in both reports; unverified telemetry is identified, owners use EV1/EV2 labels, HESC lease age is checked and the engine reason is labeled as the HPVC control reason. Report authorization does not prove charging power was delivered.
- The Executive Summary includes EV ECO and selected integration, with solar priority when enabled. Live Status adds configured charger power (marked unverified when appropriate) and EV ECO PV Release status. Decision Evaluation shows release demand, priority, authorization and authorization owner; HESC acknowledgement is distinct from authorization. These conditional overview rows share the EV report model and are checked in both renderers.

### Deployment and maintenance
- Updater ownership: replacement, fingerprinting and rollback share verified tab IDs/anchors or exact versioned labels with matching anchor names; ambiguous ownership is refused. Unrelated similarly named tabs are preserved. Offline regression coverage added; live maintenance verification remains pending.
- Maintenance HTTP responses are decoded as a continuous UTF-8 stream before accumulating chunks, preventing silent corruption of multibyte characters in downloaded files and Node-RED flow JSON. All eight affected exec nodes and the standalone uninstall finalizer are corrected; a split-byte regression test runs in release validation.
- Corrected five Home Assistant version-3 event listeners and downstream guards. The earlier Deployment Fix was confirmed working by the user; this final candidate needs its own live deployment check.
- Full uninstall retains verified safe shutdown before deletion. The detached finalizer verifies five tabs absent, waits for package helpers to unload after the user restarts Core (leave Node-RED running), retries registry cleanup and rechecks states and tabs. Ambiguous ownership fails closed; completion is reported only after verification. Only inventoried default-store global context keys are cleared; recorder history and alternate context stores are not purged.
- Supervisor API access is required for automatic detached cleanup; if unavailable or verification fails, follow troubleshooting instructions and do not reinstall until cleanup is checked.

### Release validation
- Offline release validator, eleven JavaScript regression test files, GitHub Actions, issue templates and security reporting guidance. Flow export uses Home Assistant WebSocket 0.82.0; Node.js 22 is recommended for standalone installations and used in CI.
- Screenshots are illustrative and may predate this version. Current YAML and flow are authoritative. Live full uninstall, restart/recovery and end-to-end report generation are not certified by offline tests.
