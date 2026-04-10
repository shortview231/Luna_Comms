# Luna_Comms Portfolio Demo

This project is designed to be demoed manually rather than running continuously.

## What To Showcase

- Gmail report delivery job generation from finalized intake events + push confirmation
- Google Calendar outbound sync job generation and send path
- End-to-end traceability from source event to receipt and transition ledger

## One Command Demo (Safe)

Run a full dry-run cycle that creates realistic receipts without sending provider API calls:

```bash
python3 scripts/luna_comms_seed_demo.py --json
python3 scripts/luna_comms_prepare_jobs.py --json
python3 scripts/luna_comms_queue_jobs.py --json
python3 scripts/luna_comms_send_jobs.py --dry-run --limit 50 --json
```

## Live Gmail Demo

```bash
python3 scripts/luna_comms_seed_demo.py --json
python3 scripts/luna_comms_prepare_jobs.py --json
python3 scripts/luna_comms_queue_jobs.py --json
python3 scripts/luna_comms_send_jobs.py --limit 50 --json
```

Requirements:

- `GOOGLE_OAUTH_TOKEN_PATH` with `gmail.send` scope
- `LUNA_DAILY_REPORT_EMAIL_TO`

## Live Calendar Demo

```bash
python3 scripts/luna_comms_seed_demo.py --json
python3 scripts/luna_comms_prepare_jobs.py --json
python3 scripts/luna_comms_queue_jobs.py --json
python3 scripts/luna_comms_send_jobs.py --enable-calendar-live --limit 50 --json
```

Requirements:

- `GOOGLE_OAUTH_TOKEN_PATH` with calendar events scope

## Files To Show In Demo

- Source events: `luna_comms/state/inbox/*.json`
- Prepared jobs: `luna_comms/state/jobs/prepared/*.json`
- Receipts: `luna_comms/state/receipts/*/*.json`
- Transitions: `luna_comms/state/ledger/job_transitions.jsonl`
- Attempts: `luna_comms/state/ledger/send_attempts.jsonl`
- Dedupe index: `luna_comms/state/ledger/dedupe_index.jsonl`
- Device feed: `luna_comms/state/feeds/device_updates/latest.json`
