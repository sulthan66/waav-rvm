# Software development

## Early vision experimentation

The project began with a laptop-based vision experiment. A bottle image was loaded successfully and initial model and decision scripts were explored. That demonstrated image processing, not accurate PET classification. TensorFlow Lite was considered for future lightweight deployment.

## Integrated software development

The subsequent Smart Bin workstream evolved into a reliable single-container simulation. See the [development journey](development-journey.md) for sprint outcomes.

- A reproducible macOS dependency environment and isolated tests established a baseline.
- Atomic local transactions and persistent logical deposit identity reduced duplicate-record risks.
- Explicit machine states separated observation, confirmation, clearance, cancellation and recovery.
- Recognition evidence was separated from material eligibility. The generic detector does not verify PET; camera input cannot authorize a simulated reward.
- Persistent background synchronization and idempotent backend receipts support controlled offline recovery.
- Separate local machine and administrator authorization restricts reporting and submission access.
- Integration, failure-recovery and desktop tests exercised the combined simulation.

Only explicitly synthetic eligible input can create a fictional reward. No real payment integration runs in the tested system. SQLite is authoritative; CSV is a derived review export.

## Evidence and limitations

The [validation results](validation-results.md) record 107 unique automated tests and controlled endurance experiments. These support confidence in the tested software paths, not a claim of complete correctness or physical-machine performance. Human acceptance remains incomplete.

The camera model has a generic bottle class and cannot establish material, condition, liquid content or actual deposit completion. A custom dataset, held-out evaluation and independently validated inspection are required before real acceptance decisions. See [vision research](vision-research.md).
