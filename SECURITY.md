# ZION Blackout security policy and threat model

Last reviewed: 26 December 2026.

## Scope

ZION Blackout is an actively developed communication project. This public repository provides design and project documentation; it is not a complete, independently audited application or protocol release. Do not rely on an experimental build for high-risk communications without your own assessment and a verified security review.

## Design goals

- Protect private message and file contents in transit and in local storage.
- Bind private conversations to verified cryptographic contact identities.
- Authenticate packets and reject invalid, expired or replayed messages.
- Keep cryptographic protection separate from transport choice.
- Fail safely when identity or message protection cannot be verified.

## What the design does not guarantee

- No absolute anonymity or absence of metadata: network operators and relays may observe connections, timing or traffic volume.
- No universal offline availability: devices, permissions, range and operating-system background restrictions affect delivery.
- No identical privacy guarantees for public channels, directories and private chats.
- No protection against every compromised endpoint, physical access, malicious participant or software vulnerability.
- No claim of independently audited or fully post-quantum security. The documented UPL development implementation currently uses classical cryptography; the PQC scope of newer clients must be verified for each particular release before a post-quantum security claim is made.
- No claim that Tor browser routing covers all application/device traffic, guarantees anonymity or provides the same protections as Tor Browser; onion access and PQC messaging must be assessed separately.

## Verify contacts

Verify contact fingerprints or identity information through a separate trusted channel. A familiar display name, public directory entry or successful transport connection is not sufficient proof of identity.

## Reporting a vulnerability

Please report suspected vulnerabilities privately through GitHub's **Security → Report a vulnerability** option if it is available for this repository. If private reporting is unavailable, use an official project contact method if provided; avoid posting sensitive proof-of-concept details, keys, credentials or personal data in public issues.

Include the affected client/build, a concise description, expected and observed behavior, and safe reproduction steps. Use non-sensitive test accounts and data. Public issues are appropriate for ordinary, non-security bugs.

Do not test other people's accounts, devices or infrastructure without permission. Please allow time for a fix before publishing sensitive vulnerability details.
