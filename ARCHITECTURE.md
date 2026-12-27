# ZION Blackout architecture · UPL

Reviewed 27 December 2026.

ZION Blackout separates the user interface, identity and message protection from underlying delivery transports. UPL stands for Universal Packet Layer. This document is a high-level description of the design and documented development core, not a wire-format specification or independently validated security proof.

[Українська](#uk) · [Privacy](PRIVACY.md)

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

## Client boundaries in 5.18.0 (531)

The documented UPL design includes Curve25519-family keys, HKDF-SHA256, AES-256-GCM and ratcheted keys. Compatible chat sessions can negotiate a hybrid X25519 and ML-KEM-512 exchange for message packets. Support, active negotiation, ratchet state, attachment readiness and the ephemeral voice key are distinct states. A voice stream uses separate media keys. This description makes no independent audit or system-wide post-quantum claim.

A linked Mac is an additional endpoint. The link can carry encrypted snapshots, updates, messages and attachments. Disconnecting a device can leave copies it previously saved. A call transfer exchanges control signals and negotiates new media keys.

Onion Direct connects paired peers via Tor. Automatic mode can use permitted relays. Onion Only disables chat relays and can leave messages queued. Eligible automatic transfers up to 512 MiB can request missing encrypted file blocks over a permitted relay after the recipient receives the manifest via direct Wi-Fi. Larger direct transfers and nearby-only transfers wait for Wi-Fi.

<a id="uk"></a>
## Архітектура українською

UPL відокремлює захист пакета від маршруту доставки. Клієнт перевіряє ключ контакту, захищає пакет і ставить його до зашифрованої черги. Доступність прямого Wi-Fi, Bluetooth, інтернет-реле або Onion Direct залежить від налаштувань і мережі. Отримувач перевіряє пакет перед обробкою та підтверджує отримання. Готовність каналу не підтверджує доставку.

У 5.18.0 (531) сумісні чати підтримують гібридний обмін ключами X25519 і ML-KEM-512 для пакетів повідомлень. Стан сеансу, Double Ratchet, готовність вкладень та ключ голосу показано окремо. Ключі голосу узгоджуються окремо, зокрема під час перенесення виклику. Пов’язаний Mac — додаткова кінцева точка із доступом до синхронізованих даних. Від’єднання не забезпечує видалення всіх збережених копій.

Після отримання маніфесту через прямий Wi-Fi сумісні автоматичні передачі до 512 МіБ можуть запросити відсутні зашифровані блоки через дозволене реле. Більші прямі передачі й режим «Лише поруч» очікують Wi-Fi. Onion Only вимикає реле чатів. Окремо перевіряйте маршрути браузера, Onion Direct і доставки повідомлень. Публічні записи каталогу й публікації для спільноти відрізняються від приватних чатів за видимістю.

[Безпека / Security](SECURITY.md) · [Приватність / Privacy](PRIVACY.md) · [Перевірки / Validation](VALIDATION.md)
