# Requirements: bizkit

## Measurement tier

MS-1 of the measurement standard (audit 2026-12-09 wave 2). One row per workspace member.

| crate | tier | why | N/A items |
|-------|------|-----|-----------|
| bizkit | T2 | EDGAR crawler CLI over external network input | MS-6 (batch tool, no service latency) |
| bizkit-core | T2 | filing signals, idea taxonomy, sector scoring | MS-6 (no service), MS-7 (no distributed binary), MS-12 (no telemetry) |
