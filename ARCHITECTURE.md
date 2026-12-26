# ZION Blackout architecture · UPL

Last reviewed: 26 December 2026.

ZION Blackout separates the user interface, identity and message protection from underlying delivery transports. UPL stands for Universal Packet Layer. This document is a high-level description of the design and documented development core, not a wire-format specification or independently validated security proof.

## Layers

| Layer | Responsibility |
|---|---|
| Client interface | Conversations, contacts, files, rooms and delivery status |
| Identity and trust | Local identity, verified contact keys and explicit peer authorization |
| Packet protection | Authenticated headers and payloads, authenticated encryption for private messages, packet validity |
| Delivery queue | Durable encrypted outgoing state, retry, deduplication and receipts |
| Transport selection | Availability-aware adapters for relay, nearby Wi-Fi/Bluetooth and local networking |
| Receiver | Authentication, replay/expiry validation, decryption and delivery to the correct client |

```mermaid
sequenceDiagram
  participant A as Sender
  participant P as UPL core
  participant T as Available transport
  participant R as Recipient UPL
  A->>P: Message for verified contact
  P->>P: Protect packet and queue
  P->>T: Send through selected adapter
  T->>R: Deliver protected packet
  R->>R: Authenticate, validate, decrypt
  R-->>P: Delivery receipt
  P-->>A: Update delivery status
```

The sequence is illustrative. A queued or relayed packet is not necessarily delivered or read. The client should report the state accurately.

## Transport model

- **Relay:** asynchronous delivery through an available server, with no need to grant it access to private plaintext.
- **Nearby network:** direct or local-network delivery where peer discovery, permissions and mutual trust are available.
- **Bluetooth:** short-range development adapters subject to device and operating-system restrictions.
- **Mesh and multipath:** experimental routing and packet-repair work; direct links and verified multi-hop delivery are not interchangeable.

An offline message can only reach a recipient if there is a usable communication path. A local queue preserves pending delivery, not a guarantee of transmission. Interoperability, background operation, energy use and large transfers require repeatable device tests.

## Private and public communication

Private messages and files are designed around verified recipient identities and authenticated encryption. Public rooms, directories and broadcast may have different visibility and trust assumptions. Applications must not label public messages as private E2EE or silently fall back to an unauthenticated path.

## Browser and onion network boundary

Ghost Browser is a separate client component for privacy-oriented web browsing. Tor transport for browsing and onion services is distinct from UPL message protection. A successful Tor connection is not evidence that all client or device traffic uses Tor; verify routing and fail-closed behavior for each supported release. The browser does not inherit PQC properties merely by sharing an application with the messenger.

## Cryptographic development boundary

The documented UPL core uses classical Curve25519 family primitives, HKDF-SHA256, AES-256-GCM and ratcheted keys. This is a design summary only. Algorithm selection alone does not establish security of the complete protocol. PQC is a separate, newer-client development area. The documented UPL core description does not establish which post-quantum algorithms or hybrid exchanges are enabled in a particular client release; validate them separately.

See [Security](SECURITY.md) and [Roadmap](ROADMAP.md).
