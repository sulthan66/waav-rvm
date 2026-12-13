# Software validation results

**Scope:** internal engineering validation of the reliable single-container simulation. These recorded results are not an independent audit or evidence of a physical machine.

## Automated regression suite

| Environment | unittest | pytest |
| --- | ---: | ---: |
| Existing macOS arm64 environment | 107 passed | 107 passed |
| Fresh macOS arm64 environment | 107 passed | 107 passed |

Both runners exercise the same 107 unique tests. Dependencies, imports and basic model execution were also checked. Negative image controls demonstrate execution only, not classification accuracy.

## Controlled endurance workloads

| Synthetic attempts | Accepted | Rejected | Repeat confirmation attempts | Duplicate rewards | Pending deliveries after recovery |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 100 | 80 | 20 | 40 | 0 | 0 |
| 500 | 400 | 100 | 200 | 0 | 0 |
| 1,000 | 800 | 200 | 400 | 0 | 0 |
| **1,600** | **1,280** | **320** | **640** | **0** | **0** |

Each workload used generated observations, fictional rewards, temporary stores, controlled time and in-process backend transport. Expected transaction identifiers and counts matched the local ledger, simulated rewards, CSV and backend. SQLite integrity and foreign-key checks passed. The artificial input proportions are workload design, not an observed acceptance rate.

## Failure and recovery

Regression cases exercised interrupted writes, duplicate confirmation, stale observations, invalid acknowledgements, retries, restart after a committed transaction, export recovery and backend authorization. Disposable process termination was tested; actual electrical power loss, disk damage and physical container passage were not.

## Scripted desktop demonstration

Eleven stages passed using the desktop controls, local HTTP service and synchronization worker. The run exercised cancellation, maintenance, an injected failure, offline confirmations, clearance and recovery. The camera was not used. Timer measurements indicated noticeable jitter; human responsiveness and visual layout were not established.

## Human acceptance

Manual acceptance is incomplete. Initial offline simulated transactions reconciled, but record consistency alone does not prove operator intent. Further operator-observed tests, responsiveness checks and final reconciliation remain necessary.

## Interpretation

The results support the tested software behavior only. No physical throughput, material-classification accuracy, production security, real payout reliability or pilot readiness is established. No test was rerun merely for this public documentation update; it reports the recorded internal validation evidence.
