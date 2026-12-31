# Core/Hub consolidation — M0

31 December 2026. This is implementation evidence for the repository consolidation,
not a claim that the full evolution or commercial release gates are complete.

## Source and repository layout

| Source | Imported revision | Destination in each edition |
| --- | --- | --- |
| `mercantis.hub.flutter` | `4b69b2160503dc106c8fa375c39184277f6481dd` | Application, ERP modules, workflows, tests, native runners and existing documentation |
| `mercantis.core.flutter` | `8c5645f7fd3ddaf0e194c57b3b2087b85945db43` | `lib/platform/core`, `lib/platform/core_ui`, `test/platform` |

Hub's pinned Core revision was `539c634635ca5c1772a1360878abdbeef7684498`.
Its package source matches the imported Core main revision exactly. The change
integrates that source; it does not upgrade the engine or replace the ledger rules.
See `tool/source_baseline.json`. The existing Team backend pin is retained.

Each edition has one `pubspec.yaml`, one package (`neuradix_atlas_app`) and one
normal `lib/main.dart` entry point. There is no Git dependency on the former Core
packages. Internal class, manifest, DocType, database and backup identifiers are
preserved. Their Mercantis/Hub names do not signify a separate deployed framework.
The legacy repositories retain the original sources and history.

## Implemented behaviour

| Area | Solo | Team |
| --- | --- | --- |
| Default experience | Owner view, plain business language | Business overview with financial and operational navigation; owner view remains available |
| Home | Today, invoicing, receipts/payments, expenses and accountant reports; stock action when enabled | Overview, sales, finance, financial reports, ledger in accountant view and approvals when connected |
| First setup | Local business setup, no Team invitation prerequisite | Prepare a company then connect it, or join an existing company by invitation |
| Financial authority | Existing local engine, usable offline | Existing server authority; missing session cannot enable local submit/cancel; configured offline POS contract retained |
| Accountant handover | Preselected reports behind a simple Prepare my reports action | Existing detailed reports and export options |
| Installation | `com.neuradix.atlas.solo` | `com.neuradix.atlas.team` |

Edition is fixed by `lib/edition/edition_defaults.dart` in its repository. It is
not a user-selectable financial-authority switch. View preferences affect
presentation, not server permissions. Both interfaces are retained in the common
source so paired fixes can be reviewed and ported without a new framework repo.

## Validation

<!-- VALIDATION_RESULTS: Final executed evidence is added before publication. -->

Linux tests do not establish native installation, physical-device usability or
live Team server acceptance. Existing `team-e2e` tests require the pinned backend
and its database/environment; the manual full-acceptance workflow preserves them.

The combined validation exposed a pre-existing setup-checklist date boundary: the final fiscal day was compared with the current time of day. The checklist now compares calendar dates, with an explicit last-day/next-day regression test. Financial posting calculations are unchanged.

## Storage and deployment transition

The new bundle/package/product identities allow separate installation and data
directories. They do not automatically read or overwrite the legacy app's data.
For an existing Solo book, create a verified backup in the legacy app, retain
the original installation, restore into Solo and reconcile it before switching.
Do not copy a live SQLite database between applications.

For Team, reconnect/adopt the existing server company using the existing recovery
and device-registration flow. Do not seed a second company over an existing
remote book. A Solo-to-Team move with posted history must use the existing
explicit migration flow; the new Team shell does not authorise local posting.
Native signing, store records and entitlements for the new identifiers require
separate release configuration and validation. No store release or server
deployment is part of M0.

## Next work and honest limits

1. **P0.7, then P4.9:** observe non-finance business owners completing setup,
   an invoice, receiving money, recording a bill/expense, paying it, correcting
   a mistake and preparing their accountant's reports. They must succeed using
   the app's guidance without a finance person. Record assistance and confusing
   terms; automated UI tests cannot prove this requirement.
2. **P4.10:** complete accountant handover coverage. The current CSV export's date
   range filters the transaction list only; balance/profit summaries are current
   records. The interface states this explicitly. Period-qualified sales,
   purchase, tax, balance and attachment packages remain work to implement and
   reconcile; they are not claimed complete by the simpler export screen.
3. **P0.1–P0.6:** establish the complete preservation, accounting, stock, offline,
   compatibility and performance baseline. Imported tests plus M0 validation
   are evidence inputs, not completion of the full baseline catalogue.
4. Validate the new native identities, first-run/offline behaviour, backup restore
   and separate installation on each release platform. Obtain Team integration
   and representative device/pilot evidence before commercial release.
5. Continue P1–P7 in dependency order. Rust integration, new cost/closing models,
   visible stock adjustment history and other future financial capabilities
   remain governed by the revised plan. M0 does not implement those targets.

For every future shared fix, port it to the companion edition, link both commits
and run `python3 tool/check_shared_sources.py /path/to/companion`. The allowlist
covers financial/runtime/protocol source and shared architecture documents.
Edition defaults, native identities and edition-specific copy may differ.
