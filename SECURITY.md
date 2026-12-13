# Security and privacy

This repository contains public documentation only. The current software is a local simulation and is not production-ready.

## Implemented local controls

The tested software includes separate machine and administrator authorization, fail-closed credential handling, input validation, atomic transaction persistence, idempotent receipt handling and private local storage practices. Tests cover selected unauthorized requests and recovery cases.

These controls are limited to a trusted local development environment. They do not establish production security, authenticated remote transport, cross-platform access control or resistance to physical fraud.

## Future deployment requirements

Before external operation, establish authenticated encrypted transport, credential lifecycle management, least privilege, monitoring, auditability, retention and reconciliation policies, backup and restore procedures, and independent security and physical safety review. No real payment service runs in the tested simulation.

## Publication boundary

Do not publish private source or history, credentials, private datasets, identifying camera recordings, model files with unclear redistribution rights, payment details, databases, raw transaction ledgers or recovery materials. Use reviewed, redacted evidence and synthetic data.

Report sensitive findings privately where a suitable channel exists rather than exposing them in public issues. No dedicated security reporting service is configured here.
