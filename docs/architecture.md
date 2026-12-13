# System architecture

The present system is a single-container software simulation, not a deployed machine. The [overview diagram](../assets/system-overview.svg) separates experimental camera input from the synthetic transaction path.

## Implemented software layers

| Layer | Responsibility |
| --- | --- |
| Recognition | Structured observations of detected objects and their visual evidence |
| Eligibility | Separates generic object recognition from material eligibility; unknown evidence does not qualify |
| State controller | Requires stable evidence, confirmation and explicit clearance; supports cancellation, maintenance and fault recovery |
| Transaction service | Commits one logical deposit, fictional reward and optional delivery state atomically |
| SQLite | Authoritative local record of transactions and delivery state |
| CSV | Derived export for review; not the source of truth |
| Synchronization | Persistent pending work, bounded retries and acknowledgement validation |
| Local backend | Idempotent receipt storage, separate machine and administrator authorization, operations dashboard |

## Two separate input paths

- Camera research: phone or local camera → generic object detection → structured evidence and diagnostic display. No reward authorization.
- Simulation: explicitly synthetic eligible observation → state controller → manual confirmation → atomic local transaction → derived CSV and optional background delivery → local backend and dashboard.

A committed logical deposit requires explicit simulated clearance before another deposit can be confirmed. This protects the logical workflow, not physical object passage. Backend delivery can recover after interruption without duplicating the receipt in the tested cases.

## Planned physical boundary

Independent material and deposit verification, a controlled inspection environment, supervised collection, safe fault handling and validated physical integration remain future requirements. A camera detection by itself must never authorize a real reward. See [hardware concept](hardware-concept.md).

## Design trade-offs

A laptop-first approach isolates software correctness from mechanical complexity. Single-container processing simplifies reasoning about deposit identity. Local persistence permits controlled offline simulation, and the backend is an independently reconciled reporting system. None of these choices establishes production safety, fraud resistance or physical throughput.
