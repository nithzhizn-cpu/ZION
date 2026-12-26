# ZION Blackout · Verification and release evidence

Last reviewed: 26 December 2026. This page distinguishes **design**, **reported development**, **verified release results**, and **independent audit**.

The Build 530 source archive, signed build metadata and reproducible run records have not been verified for this public documentation. No Build 530 test below is represented as passed. A previous build's test is not transferable to a newer build.

## Release evidence matrix

| Capability | Known development context | Build 530 evidence status | Acceptance criterion |
|---|---|---|---|
| Identity and contact verification | Documented UPL development core | Pending evidence | Valid contact accepted; mismatched key rejected; no silent trust change |
| UPL packet protection | Classical primitives documented; newer PQC development reported | Pending evidence | Authenticated decryption; invalid, modified and replayed packets rejected |
| Direct local delivery | Nearby transport development | Pending physical test | Two test devices exchange messages over the intended path without internet |
| Bluetooth-only delivery | Bluetooth adapter development | Pending physical test | Explicitly disable other paths; record actual transport, permissions and result |
| Queued delivery and reconnect | Queue, receipts and retry intended | Pending physical test | Pending remains pending without a route; valid receipt updates state; no duplicates |
| Restart recovery | Development track | Pending physical test | Queued synthetic data persists and is sent once after a successful reconnect |
| File transfers | Packet type documented | Pending physical test | Verify checksum and final size; interrupted/resumed transfer integrity |
| Mesh / multi-hop | Experimental development | Pending separate multi-device test | Show actual relay hops and failure outcome; direct delivery does not count |
| Ghost Browser / Tor | Tor-oriented browser development | Pending separate test | Verified browser network route under supported conditions and documented failure behavior |
| Onion browser navigation | Development direction | Pending separate test | Successful public onion test page and no silent direct-route fallback |
| PQC | Reported in newer client development | Pending exact source and runtime evidence | Identify actual enabled algorithms and negotiated suite; verify exchange and reject downgrade |
| Platform coverage | iOS development, web and prior desktop work | Pending platform-specific tests | Record supported OS/build, device and capabilities separately |

## Minimum evidence record

For each test publish an approved, sanitized record: build/version, date, device models and OS, test type (unit/integration/physical), setup, expected result, observed result, pass/fail/blocked, and a link to approved evidence if available. Use synthetic identities and content; remove personal details, sensitive endpoints and secrets. Mark total counts and denominator, not just percentages.

Example record template (not an executed test):

```text
Test ID: ZB-DELIVERY-01
Build / OS:
Devices:
Internet / local connectivity:
Expected: recipient displays the message exactly once; delivery state matches receipt
Observed:
Result: NOT RUN
Evidence: pending
```

## Release gates

- Physical transport, reconnect and failure tests on the exact distributed build.
- Security review of implemented cryptography and trust boundaries; distinguish test coverage from independent audit.
- Browser routing, onion access and message encryption validated independently.
- Privacy review of public screenshots and trace excerpts.
- Evidence linked in a release-specific report; unresolved defects and unsupported paths disclosed.

Do not call the project fully post-quantum, anonymous, production-certified or independently audited without evidence for those statements.

**Українською:** це матриця критеріїв перевірки, не звіт про пройдені тести. Для 530 потрібні ідентифікований білд, перевірка на пристроях і безпечні матеріали для публікації.

[Home](README.md) · [Demo](DEMO.md) · [Security](SECURITY.md)
