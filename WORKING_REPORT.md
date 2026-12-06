# Timeless privacy site — current snapshot

Updated 2026-12-06T22:40:35+07:00. Latest [privacy-011](docs/working-log/2026-12.md#privacy-011).

- Identity: public xuanthienufm/timeless-privacy/main; static privacy-only Pages. Never publish application source, credentials, private paths or customer records.
- Current app: signed91/0.38.2. Owner chose GooglePlayConsole aggregates only. Unreleased92custom activity measurement was withdrawn; it was never shipped by the agent. All3policy pages restored byte-for-byte to pre-experiment91policy ea029c06a40c206b8eb4ac81f9ac74bba34501e9.
- No added app-open/foreground-pulse collector. Existing purpose-scoped quota identifiers, signed receipt reconciliation, encrypted operational billing tokens and optional push remain disclosed. Local photo/EXIF/filename/edit processing retained. Support tesseractlab.studio@gmail.com.
- Prior008–009describe an unreleased experiment, superseded by010without rewriting history. Both experimental activity tables verified empty after owned QA cleanup; no customer app release. No extra app update or App interactions declaration is required for91.
- Validation: static escaped EN/VIHTML matches91source and previous public91pages, no scripts. All3live HTTPS pages200/byte-exact verified 2026-12-06T22:47:54+07:00. Prior head aedd6ab9cd232e755a0a68e353250aba2664e685.
- Preserve logs: [December](docs/working-log/2026-12.md), [November](docs/working-log/2026-11.md).
