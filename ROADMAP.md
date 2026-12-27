# ZION Blackout roadmap

Reviewed 27 December 2026. The phase labels are planning identifiers. For current client evidence, see [build 531](VALIDATION.md#en).

## План розвитку

Позначення етапів у таблиці стосуються планування. Результати конкретних версій дивіться у [перевірках 531](VALIDATION.md#uk).

- Повторити фізичні тести після зміни мережі та перезапуску. Окремо перевірити Bluetooth, передачу через кілька пристроїв, роботу у фоні й витрату заряду.
- Перевірити перенесення реального дзвінка з третім пристроєм та доступ пов’язаного Mac після відкликання.
- Окремо перевірити маршрути Ghost Browser та Onion Direct, поведінку черги за відсутності дозволеного маршруту й узгодження гібридного сеансу.
- Продовжити розвиток кімнат, локальних функцій, спільного ядра, Android і сумісності між платформами. Дати релізів не визначено.
- Перед публікацією матеріалів перевірити їх на наявність чутливих даних. Для незалежної оцінки потрібен окремий аудит.

## Development plan

Priorities after 531 include a live three-device handoff, physical Wi-Fi to cellular transition during a transfer, linked-device revocation and separate Onion Direct checks.

| Phase | Main focus | Validation before release |
|---|---|---|
| 1.6 · Stability | Delivery queues, deduplication, retry, reconnect, file recovery and visibility of delivery state | Repeated two-device tests, restart recovery and error handling |
| 1.7 · Privacy | Verified keys, local key protection, sensitive-preview controls and transport-policy clarity | Threat-model review, negative authentication and replay tests |
| 1.8 · Rooms 2.0 | Group communication, room membership, file organization and collaborative tools | Membership and access-control tests; consistency after reconnect |
| 1.9 · Blackout 2.0 | Connectivity-aware nearby communication, offline queues, low-power operation and accurate transport status | Physical-device Bluetooth/local Wi-Fi tests, battery and background behavior |
| 2.0 · Shared core | Cross-platform core, Android development and protocol compatibility | Platform build and interoperability tests; migration and data-recovery checks |

## Additional development tracks

- Personal/self-hosted relay options and reliable multi-hop transport.
- ZION Touch, Nearby, Identity and shared collaboration surfaces.
- Desktop/local-agent architecture and cross-platform client parity.
- Ghost Browser and onion service support, with platform-specific Tor route and fail-closed validation.
- PQC development, including validation of hybrid post-quantum key establishment and any post-quantum signatures enabled in newer clients, with migration design and independent review.

These are roadmap targets or experimental development areas, not claims of availability in a particular App Store build.

## Release checklist

- [ ] Each promised transport confirmed on supported physical devices.
- [ ] Delivery status verified across network loss, restarts and reconnection.
- [ ] Contact/key validation, replay rejection, downgrade resistance and private-storage behavior verified.
- [ ] Background capabilities align with the supported operating-system behavior.
- [ ] Accessible, reproducible application demo and test instructions.
- [ ] Independent security review before making audited, production-grade or fully post-quantum claims.

[Architecture](ARCHITECTURE.md) · [Security](SECURITY.md)
