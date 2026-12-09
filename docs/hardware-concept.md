# Hardware concept — planned

WAAV RVM aims to progress from a software prototype to a purpose-built physical reverse vending machine. The current source material describes a proposed embedded computer, camera, inspection lighting, sensing, a microcontroller and collection mechanism. None is claimed to be assembled or tested as a complete machine.

| Subsystem | Intended responsibility |
| --- | --- |
| Inspection chamber | Provide repeatable image capture conditions |
| Edge computer | Run validated recognition and high-level application logic |
| Independent sensing | Support material and deposit eligibility checks beyond images |
| Embedded controller | Interface with supervised physical-machine controls |
| Collection enclosure | Separate accepted material from rejected items and protect users |
| Fault handling | Detect unsafe or unavailable states and prevent further operation |

Raspberry Pi and ESP32 were considered in the concept research. Selection and integration remain subject to measured requirements, safety review and practical testing. Mechanical design, electrical installation and powered actuation should be undertaken with qualified supervision and proper guarding. This document is a system concept, not a construction or wiring guide.

## Success criteria before integration

The vision model must be evaluated against relevant labelled samples, the software state transitions must be repeatable, the transaction flow must be verified using simulated data, and the physical design must pass a competent safety review before operation.
