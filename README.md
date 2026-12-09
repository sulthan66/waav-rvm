# WAAV RVM

**An independent reverse vending machine engineering project.**

`WAAV / RESEARCH & DEVELOPMENT` · `BUILD / TEST / LEARN`

WAAV RVM explores how computer vision, custom software and purpose-built hardware could make returning recyclable beverage containers more convenient and rewarding in Nigeria. The goal is to develop a complete machine rather than purchase and rebrand an existing one.

The project takes a software-first approach: investigate the recognition problem, prototype the transaction workflow, validate the software, and then integrate a physical machine.

> **Current status:** early software prototype and hardware concept. No completed physical RVM, validated material-classification accuracy, live reward service or pilot deployment is claimed.

## Development at a glance

| Workstream | Current evidence | Status |
| --- | --- | --- |
| Vision research | Initial image loading, model and decision-script experiments | Experimentation |
| Software prototype | Documented laptop/phone camera workflow, object tracking and confirmation UI | Prototype implementation |
| Transaction system | Local ledger, simulated rewards, optional local API and dashboard | Prototype implementation; validation pending |
| Embedded and mechanical systems | Concept and component research | Planned |
| Deployment | Potential campus pilot, subject to validation and permissions | Future |

## Architecture

![Conceptual architecture of the current software and planned machine](assets/system-overview.svg)

The current prototype uses a general YOLOv8 detector. Recognising an object as a bottle does not establish that it is PET, empty or eligible for a reward. The project still needs a validated container model and complementary inspection methods before making real acceptance decisions.

## Engineering documentation

| Document | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | Current software boundary and intended machine system |
| [Software development](docs/software-development.md) | Vision research, tracking, records, known limitations |
| [Hardware concept](docs/hardware-concept.md) | Proposed inspection, collection and control responsibilities |
| [Validation plan](docs/validation-plan.md) | Evidence required to establish reliability |
| [Roadmap](docs/roadmap.md) | Milestones and proposed pilot strategy |
| [Demonstrations](demonstrations/README.md) | Evidence register and safe sharing requirements |
| [Changelog](CHANGELOG.md) | Public documentation history |
| [Security and privacy](SECURITY.md) | Release boundaries and deployment prerequisites |

## Technology explored

Python · OpenCV · YOLOv8 · TensorFlow / TensorFlow Lite · ByteTrack · Tkinter · FastAPI · SQLite · CSV

Embedded computing and physical inspection are planned work, not technologies claimed as deployed.

## Inspiration and ownership

The initial idea was inspired by [ReLoopAI](https://reloopai.vercel.app/), an independent project. WAAV RVM is a separate initiative with its own implementation and development goals. No affiliation, ownership of ReLoopAI or use of its code is implied.

This repository is intended to contain selected public documentation only. The underlying development repositories, private records, model files and credentials are not distributed here. No open-source licence is granted by this documentation package; publication and licensing remain the project owner's decisions.
