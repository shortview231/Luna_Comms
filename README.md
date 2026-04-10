# Luna_Comms

This repository is now dedicated to `Luna_Comms` only.

`Luna_Comms` is a JSON-first outbound communication workflow for:

- Gmail report delivery
- Google Calendar outbound sync
- Cross-device notification/update feeds

## Runtime State

All runtime state is under:

- `luna_comms/state/inbox/`
- `luna_comms/state/jobs/{detected,prepared,queued,sent,acknowledged,archived,failed,dead_letter}/`
- `luna_comms/state/receipts/{gmail,calendar,notifications}/`
- `luna_comms/state/ledger/*.jsonl`
- `luna_comms/state/feeds/device_updates/`

## Core Scripts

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

Calendar live send remains explicitly gated:

```bash
python3 scripts/luna_comms_send_jobs.py --enable-calendar-live --limit 50 --json
```

Without `--enable-calendar-live`, calendar jobs remain retryable and are not sent.

## Docs

- `luna_comms/README.md`
- `luna_comms/docs/architecture.md`
- `luna_comms/docs/portfolio-demo.md`
- `luna_comms/docs/resume-snippets.md`
