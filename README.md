# oradiag_lenovo

## الحالة الفعلية / Actual status

**Configuration-only repository.** The default branch contains README, a configuration example, Git ignore rules, and a GitHub Actions workflow. It **does not** contain an application, services, binaries, database migrations, or tests of a live JOJO integration.

This repository is **not a deployment** of JOJO, OmniRoute or Al-Wakra Fort. Claims of a working connection require a deployed service and verified end-to-end requests.

## Configuration example

`.env.example` contains proposed local endpoints. `127.0.0.1` refers to the **machine running the client** and will not reach BOSS or TITAN from another machine automatically. `REAL_MODE=1` and `SLOT_ROUTING_ENABLED=1` are declarative settings and do not themselves implement service connectivity.

Never commit .env, credentials, personal data or databases. Link to a verified service implementation and add genuine build, test and integration checks before treating this as runnable.

## What CI verifies

The workflow verifies that this repository is correctly identified as configuration-only and checks the required documentation and configuration keys. It does **not** claim to test JOJO runtime availability or business-slot functionality.

© 2026 Sovereign Al-Wakra Fort Ecosystem.
