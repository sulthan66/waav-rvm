# Validation plan

**No measured performance claims are made in this release.** This plan specifies what evidence should be collected before advancing the prototype.

| Test area | Evidence to collect | Current status |
| --- | --- | --- |
| Image reading | Successful load and recorded dimensions | Historical initial test documented |
| Material recognition | Labelled held-out test set, confusion matrix, false acceptance/rejection counts | Pending |
| Live tracking | Counts against known sample batches, repeated-frame and removal behaviour | Pending verified run |
| Transaction integrity | Duplicate submission, failure and retry test results using synthetic records | Tests described; execution unverified |
| Backend resilience | Expected behaviour on local service interruption and restoration | Pending |
| Embedded performance | Measured inference latency and resource use | Planned |
| Physical safety and reliability | Supervised inspection and safety validation before use | Planned |

Keep a record of the test date, code/model revision, test conditions, expected behaviour, actual behaviour and supporting evidence. Report failures as well as successes. Use only consented or synthetic data. Do not use real payments to validate the prototype.

The private system design proposes 100 test batches without duplicate payouts and a 98% controlled acceptance-decision target. These are **proposed targets**, not measured outcomes; an appropriate test protocol and acceptance criteria must be defined before relying on them.
