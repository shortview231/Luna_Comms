# Luna_Comms

Luna_Comms is the outbound communication subsystem in this repository.

It owns outbound job preparation, queueing, sending, retries, dedupe, and traceability for:

- Gmail report delivery
- Google Calendar outbound sync
- Notification/update feeds for cross-device visibility

Runtime state is JSON-first under `luna_comms/state/`.

Portfolio demo references:

- `luna_comms/docs/portfolio-demo.md`
- `luna_comms/docs/resume-snippets.md`
