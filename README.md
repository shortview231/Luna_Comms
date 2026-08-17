# Luna_Comms

**Reliable outbound workflow orchestration for reports, calendar updates, and cross-device notifications.**

## Recruiter snapshot

**Problem:** automated systems need a safe, inspectable way to move outbound work from detection to delivery without silently losing jobs or sending them before they are ready.

**Solution:** Luna_Comms uses an explicit JSON-first job lifecycle with retryable states, receipts, ledgers, dead-letter handling, and live-send gates.

**Flow:**

`detected -> prepared -> queued -> sent -> acknowledged -> archived`

Failure paths remain visible through `failed` and `dead_letter` states.

**Demonstrates:** Python workflow automation, state machines, JSON/JSONL data contracts, failure handling, auditability, Gmail/Calendar integration patterns, and safety-first operational design.

## What it does

Luna_Comms supports:

- Gmail report delivery
- Google Calendar outbound sync
- cross-device notification/update feeds
- retryable job preparation and queueing
- delivery receipts and append-only ledgers
- explicit live-send safeguards
- failed-job and dead-letter visibility

## Why this matters

A communication workflow is more than an API call. The system needs to know what was detected, what was prepared, what is safe to send, what actually left the system, what was acknowledged, and what failed.

Luna_Comms makes those states inspectable instead of hiding them inside one opaque script.

## Runtime state

All runtime state is filesystem-visible:

- `luna_comms/state/inbox/`
- `luna_comms/state/jobs/{detected,prepared,queued,sent,acknowledged,archived,failed,dead_letter}/`
- `luna_comms/state/receipts/{gmail,calendar,notifications}/`
- `luna_comms/state/ledger/*.jsonl`
- `luna_comms/state/feeds/device_updates/`

## Core scripts

```bash
python3 scripts/luna_comms_detect_events.py --json
python3 scripts/luna_comms_seed_demo.py --json
python3 scripts/luna_comms_prepare_jobs.py --json
python3 scripts/luna_comms_queue_jobs.py --json
python3 scripts/luna_comms_send_jobs.py --dry-run --limit 50 --json
python3 scripts/luna_comms_archive_jobs.py --json
```

Single-cycle runner:

```bash
python3 scripts/run_luna_comms_cycle.py --dry-run --limit 50 --json
```

## Safety control

Calendar live send remains explicitly gated:

```bash
python3 scripts/luna_comms_send_jobs.py --enable-calendar-live --limit 50 --json
```

Without `--enable-calendar-live`, calendar jobs remain retryable and are not sent.

## Portfolio relevance

This project is most relevant to roles involving:

- data operations
- workflow automation
- business systems
- technical operations
- SaaS/support engineering
- integration and reliability work

## Docs

- `luna_comms/README.md`
- `luna_comms/docs/architecture.md`
- `luna_comms/docs/portfolio-demo.md`
- `luna_comms/docs/resume-snippets.md`
