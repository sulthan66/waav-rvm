# System architecture

## Scope

The current software concept and proposed physical machine are distinct. The diagram in the README illustrates that boundary, not a verified deployed system.

## Current documented prototype

| Layer | Responsibility |
| --- | --- |
| Input | Phone camera stream or local image capture for laboratory experimentation |
| Vision | YOLOv8 detection and, where available, ByteTrack tracking identities |
| Decision/UI | Stable batch display and manual confirmation in the prototype interface |
| Reward | Simulated reward; a sandbox integration is described in the private project |
| Records | SQLite and CSV transaction logging; unique transaction identifiers |
| Optional local backend | FastAPI transaction service and operations dashboard |

The documented workflow is camera input → detection and tracking → stable batch → manual confirmation → simulated reward → record. An optional backend receives transaction submissions. The design intends retries to be idempotent. These are implementation descriptions, not independently verified reliability results.

## Intended machine

The physical RVM would introduce an inspection zone, independent container validation, acceptance/rejection decisions, controlled collection and a confirmed-deposit transaction. Edge inference is a design goal so routine recognition need not depend entirely on connectivity.

A successful visual detection alone must not authorise a real reward. Physical deposit confirmation, validated material eligibility and error handling are prerequisites. Hardware safety, secure control and independently reviewed integration are future work.

## Design trade-offs

- Laptop-first prototyping reduces early hardware expenditure and separates model behaviour from mechanical complexity.
- A general object detector supports initial experiments but cannot reliably establish material type or liquid content.
- Unique transaction IDs address duplicate submission risks at the software level; physical duplicate-deposit prevention requires separate validation.
- Local records support experimentation when a backend is unavailable; secure reconciliation is required before a live service.
