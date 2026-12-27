# ZION Blackout · Demonstration guide

This page describes a planned demonstration. For completed checks see [Validation](VALIDATION.md#en). Publish recordings only after reviewing them for private data.

## 90-second product walkthrough

| Scene | What to show | What the viewer should be able to verify |
|---|---|---|
| 1 · Prepare | Two ordinary test iPhones, trusted test identities and a fresh conversation | Exact app build, iOS versions and whether identities were provisioned before the demo |
| 2 · Disconnect | Disable internet connectivity on both devices while keeping the selected local transport available | Internet unavailable; distinguish Bluetooth from Wi-Fi/LAN |
| 3 · Send | Send a harmless test message and observe both devices | Sender state and recipient content; never treat a queued item as delivered |
| 4 · Recover | Temporarily remove the local route, queue a second test message, restore a valid route | Pending state, subsequent delivery, no duplicate displayed message |
| 5 · Browser | If available in the tested build, show Ghost Browser connecting and opening a public onion-service test page | Browser route and onion reachability, not device-wide anonymity |

For the first showcase, prioritize the messaging path on two actual devices. Do not claim that a successful local-network demo proves Bluetooth-only, mesh, locked-screen or background operation. Record these separately.

## Illustrative interaction

```mermaid
sequenceDiagram
  participant A as Test device A
  participant Q as Delivery queue
  participant B as Test device B
  A->>Q: Compose test message
  Note over Q: No usable path → pending
  Q->>B: Available permitted local path
  B->>B: Verify and display
  B-->>Q: Valid delivery receipt
  Q-->>A: Delivered
```

This is the intended user experience. It is not a screenshot, test result, or promise of all transport combinations.

## Recording and evidence checklist

- [ ] Record exact version/build and OS on both devices.
- [ ] Show connectivity settings and the selected transport before sending.
- [ ] Use synthetic contacts, non-sensitive text and test destinations; redact personal identifiers, device names, addresses, tokens and key material.
- [ ] Keep the relevant sender and recipient states visible, including failures.
- [ ] Record each test once with the date and result in [VALIDATION.md](VALIDATION.md).
- [ ] Review original screenshots/video for accidental disclosure before publishing approved media.

## Демонстрація українською

1. На двох тестових iPhone підготуйте вигадані контакти. Запишіть версії ОС, номер збірки та умови перевірки.
2. Вимкніть інтернет і залиште вибраний локальний канал. Покажіть, яким каналом пішло повідомлення, і звірте стан на обох пристроях.
3. Тимчасово перервіть локальний зв’язок. Переконайтеся, що друге повідомлення чекає в черзі. Відновіть зв’язок і перевірте одноразове отримання та підтвердження.
4. Перевіряйте Ghost Browser, Tor, Bluetooth, передачу через кілька пристроїв, роботу у фоні й гібридне узгодження окремо.
5. Запишіть дату, результат і обмеження кожної перевірки. Перед публікацією приберіть адреси, імена, токени, ключі й персональні дані з кадрів.

Це сценарій демонстрації. Фактично виконані перевірки наведено в [окремому звіті](VALIDATION.md#uk).

[Home](README.md) · [Validation](VALIDATION.md) · [SDK](SDK.md) · [Privacy](PRIVACY.md)
