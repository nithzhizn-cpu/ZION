# ZION · Universal Packet Layer (UPL)

**Private communication. Even when connectivity is limited.**

[![Status](https://img.shields.io/badge/status-development%20alpha-orange)](ROADMAP.md)
[![Protocol](https://img.shields.io/badge/protocol-UPL-blue)](ARCHITECTURE.md)
[![Security](https://img.shields.io/badge/security-verify%20keys-success)](SECURITY.md)
[![Website](https://img.shields.io/badge/website-zionmessenger.org-111827)](https://zionmessenger.org/)

| [Project website](https://zionmessenger.org/) | [Architecture](ARCHITECTURE.md) | [Roadmap](ROADMAP.md) | [Security](SECURITY.md) |
|---|---|---|---|

> Trust no server. Verify keys. Own your identity.

ZION is a Ukrainian-developed privacy-focused communication project. **ZION UPL (Universal Packet Layer)** is its transport-independent packet layer, designed to move authenticated, encrypted messages between verified contacts over available network paths without changing the underlying message format.

The project began with a web interface and a Linux-first local-agent concept. Its current direction includes native mobile communication, resilient delivery and a shared core for multiple platforms.

## What makes ZION different

- **Identity under user control:** cryptographic identities and contact verification rather than trusting a display name alone.
- **Transport-independent communication:** one packet model for online relays, nearby Wi-Fi and Bluetooth, with local-network and mesh-oriented development.
- **Resilient delivery:** encrypted queues, delivery receipts, retry and transfer recovery when connectivity returns.
- **Local-first privacy:** encryption of private message payloads and protected local storage, with clear boundaries between private conversations and public channels.
- **Crypto agility:** a design intended to support future cryptographic upgrades, including hybrid post-quantum protection.

## Development status · December 2026

The following describes the development implementation and roadmap, not a claim that every feature is available in every released client.

| Area | Status |
|---|---|
| UPL packet format, signatures and authenticated encryption | Implemented in the development core |
| Contact verification, encrypted local history and outbound queues | Implemented in the development core |
| Messages, files, documents and delivery receipts | Implemented packet types; end-to-end client testing continues |
| Server relay and nearby Wi-Fi/Bluetooth transports | Development adapters; physical-device and background behavior require validation |
| Mesh, alternative paths and packet recovery | Experimental development; multi-hop reliability requires broader testing |
| iOS client | Native application development and testing |
| Web client | [Project website](https://zionmessenger.org/) |
| Desktop and Android | Earlier desktop/local-agent work and cross-platform development; platform parity is not yet established |
| Groups, rooms, Blackout, nearby sharing and collaboration features | Client development tracks; availability varies by build |
| Hybrid ML-KEM and post-quantum signatures | Roadmap; the documented UPL core currently uses classical cryptographic primitives |

## How UPL fits together

```mermaid
flowchart LR
  A[ZION client] --> B[Identity and verified contacts]
  B --> C[UPL message protection]
  C --> D[Encrypted delivery queue]
  D --> E{Available transport}
  E --> F[Relay]
  E --> G[Nearby Wi-Fi]
  E --> H[Bluetooth / local transport]
  F --> I[Recipient UPL]
  G --> I
  H --> I
  I --> J[Verified recipient client]
```

The diagram is a conceptual architecture, not a promise that all paths interoperate today. Sending without internet requires a working local connection or a suitable relay path; it is not guaranteed in all conditions.

## Security and transparency

ZION UPL's documented development core uses Curve25519-based identity and key agreement, authenticated encryption and replay/expiry protections. It is not a certified, independently audited or fully post-quantum protocol. Hybrid key exchange is a separate development goal, and implementation or platform claims must be validated for the specific build.

Public broadcast channels are not equivalent to private end-to-end encrypted chats. Relays and network providers may observe connection metadata. See [SECURITY.md](SECURITY.md) for the threat model and reporting guidance.

## Documentation and contributions

- [Architecture and packet lifecycle](ARCHITECTURE.md)
- [Development roadmap and validation](ROADMAP.md)
- [Security boundaries and responsible disclosure](SECURITY.md)

This public repository contains project documentation and selected public materials. It is not a complete distribution of the messenger application or the UPL implementation. Review license terms for separately distributed code before reuse.

Constructive feedback, reproducible bug reports and protocol review are welcome. Please use [Issues](https://github.com/nithzhizn-cpu/ZION/issues) for non-sensitive feedback, and the security policy for vulnerabilities.

---

### Українською

**ZION UPL — універсальний транспортний рівень ZION Messenger.** Мета проєкту — захищені повідомлення з локальним керуванням ідентичністю, передаванням через доступні маршрути та відновленням доставки після втрати з'єднання.

Проєкт перебуває в активній розробці. Підтримка Bluetooth, багатохопової mesh-мережі, фонової доставки та постквантового захисту потребує окремої перевірки для кожної версії. Публічний репозиторій описує архітектуру та напрям розвитку, а не поширює повний вихідний код застосунку.

**ZION · Private by design. Verify keys.**
