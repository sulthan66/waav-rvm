# WAAV RVM

**An independent reverse vending machine engineering project.**

`WAAV / RESEARCH & DEVELOPMENT` · `BUILD / TEST / LEARN`

WAAV RVM explores how computer vision, custom software and purpose-built hardware could make returning recyclable beverage containers more convenient and rewarding in Nigeria. The goal is to develop a machine from first principles, rather than purchase and rebrand an existing one.

The project follows a software-first approach: investigate recognition, establish a reliable transaction workflow, validate the software and only then pursue physical integration.

> **Current milestone — Reliable Single-Container Simulation.** Six implementation sprints and a subsequent vision research sprint are documented. Development is paused at a recoverable checkpoint. There is no completed physical machine, validated material-classification accuracy, real payment service or pilot deployment.

## Engineering at a glance

| Evidence | Recorded result |
| --- | ---: |
| Unique automated tests passed | 107 |
| Controlled synthetic deposit attempts | 1,600 |
| Expected accepted / rejected attempts | 1,280 / 320 |
| Duplicate simulated rewards in the endurance runs | 0 |
| Pending deliveries after controlled recovery | 0 |
| Scripted desktop demonstration stages passed | 11 |

These are internal software test results under documented conditions, not physical-machine performance, real payment volume or an independent certification. The same automated suite ran using two test runners in two macOS environments; the results are not additive. Human acceptance remains incomplete.

## Development at a glance

| Workstream | Current evidence | Status |
| --- | --- | --- |
| Recognition | Generic object detection, structured observations and separate eligibility decisions | Experimental; material validation pending |
| Desktop workflow | Single-container state controller, confirmation, clearance and fault recovery | Implemented and tested in simulation |
| Transactions | Atomic SQLite records, fictional rewards and duplicate prevention | Implemented and tested in simulation |
| Backend | Authenticated local API, persistent delivery state and dashboard | Tested locally; production security pending |
| Vision research | Live phone-camera observations and proposed local dataset | Research documented; training and evaluation pending |
| Physical integration | Inspection, sensing and collection concepts | Planned |
| Deployment | Possible controlled campus pilot | Future; no site or partnership claimed |

## Architecture

![Separate camera research and synthetic transaction paths, with planned physical integration outside the current system](assets/system-overview.svg)

The general YOLOv8 detector cannot establish PET identity, liquid content or physical deposit completion. Camera detections cannot trigger rewards in the tested simulation; only explicitly synthetic eligible input can progress through confirmation.

## Explore the project

| Document | What it covers |
| --- | --- |
| [Development journey](docs/development-journey.md) | From the first vision experiment to six engineering sprints and vision research |
| [Architecture](docs/architecture.md) | Software boundaries and data flow |
| [Software development](docs/software-development.md) | Implementation and engineering decisions |
| [Validation results](docs/validation-results.md) | Recorded test evidence and limitations |
| [Validation plan](docs/validation-plan.md) | Evidence still needed |
| [Vision research](docs/vision-research.md) | Camera findings and proposed dataset workflow |
| [Hardware concept](docs/hardware-concept.md) | Intended physical subsystems, not a built machine |
| [Roadmap](docs/roadmap.md) | Current stopping point and future priorities |
| [Demonstrations](demonstrations/README.md) | Evidence register and publication boundaries |
| [Security and privacy](SECURITY.md) | Local controls and future requirements |
| [Changelog](CHANGELOG.md) | Public documentation history |

## Technology

Python · OpenCV · YOLOv8 · ByteTrack · Tkinter · FastAPI · SQLite · CSV. TensorFlow and TensorFlow Lite were explored during early research. Embedded computing and physical inspection remain future work.

## Publication boundary

This repository contains selected public engineering documentation only. Private source, runtime records, credentials, model files and recovery materials are not distributed here. No open-source licence is granted by this documentation package; publication and licensing remain the project owner's decisions.
