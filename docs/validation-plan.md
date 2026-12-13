# Validation plan

This page distinguishes evidence already collected from requirements for future work. See [validation results](validation-results.md) for recorded software measurements.

| Area | Current evidence | Next requirement |
| --- | --- | --- |
| Software regression | 107 unique tests passed | Independent review and repeatable runs on a replacement development system |
| Transaction integrity | Controlled endurance and restart tests | Longer soaks, additional storage failure and operator acceptance tests |
| Backend resilience | Controlled retries and local recovery | Secure transport, server identity and wider operational validation |
| Human acceptance | Partial manual reconciliation | Complete witnessed workflow and responsiveness checks |
| Camera tracking | Exploratory live-camera observations | Controlled labelled scenes, repeated trials and false-detection analysis |
| Material recognition | Generic detector only | Grouped held-out evaluation, confusion matrix, false acceptance/rejection analysis |
| Embedded performance | Not established | Measure on selected target hardware under controlled conditions |
| Physical safety | Concept only | Qualified safety review and supervised validation |
| Pilot | No deployment | Site permission, operational responsibility, security and economic assessment |

Record the test date, code/model revision, conditions, expected behavior and actual outcomes. Report failures as well as successes. Use synthetic transaction data and consented imagery. Do not use real payments to test the simulation.

No production or physical acceptance threshold has been demonstrated. Define suitable criteria and independent review before relying on any future target.
