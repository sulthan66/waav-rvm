# Software development

## Stage 1 — Vision MVP

The initial project, WAAV RVM-01, was designed around laptop-based PET versus non-PET experimentation. The development history records resolving Python/TensorFlow compatibility issues with a separate Python environment, loading a bottle image successfully, and running initial model and decision scripts. The recorded image shape was 3024 × 3024 × 3.

That confirms an image-reading test, not successful PET classification. A lightweight quantised TensorFlow Lite model is a deployment goal; trained-model accuracy and embedded performance have not been established.

## Stage 2 — WAAV Smart Bin

The next software workstream uses a laptop and phone camera rather than a finished physical machine. Its project README and system design describe:

- YOLO-based bottle detection and model-supported classes.
- Tracking IDs and stable-batch handling to avoid repeatedly counting the same visible object.
- A confirmation interface and simulated batch rewards.
- Local CSV and SQLite transaction records.
- An optional FastAPI service and local dashboard.
- Test coverage intended for ledger writes, payout configuration and backend idempotency.

No tests were executed for this documentation release. The presence of tests or a documented feature is not evidence that it passes every case.

## Known limitations

The general-purpose model has a bottle class, but does not reliably identify aluminium cans and cannot establish PET material identity or whether a bottle contains liquid. A validated custom model and complementary inspection are needed. There is no verified physical intake, sorting or compaction mechanism. No production payout or user account service is claimed.

## Engineering decisions

Keep inference, user confirmation, transaction persistence and backend reporting logically separate. Use explicit states and measurable tests to establish reliability. Prefer simulated transaction data for demonstrations. Do not present synthetic output as operational data.
