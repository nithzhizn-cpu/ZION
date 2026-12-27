# ZION Blackout · Перевірки / Validation

[Українська](#uk) · [English](#en) · [530](#previous) · [Security](SECURITY.md)

<a id="uk"></a>
## 5.18.0 (531) · Внутрішня перевірка 26 грудня 2026 року

Джерело — зведені лічильники діагностичної збірки на фізичних iPhone та Mac. Використано тестові профілі й синтетичний звук. Мікрофон, особисті контакти та Tor не використовувалися. Моделі пристроїв, версії ОС і первинні журнали тут не опубліковано. Вимірювання не підтверджують поведінку всіх клієнтів TestFlight.

| Сценарій | Спостереження |
|---|---|
| Регресійний набір | 237 із 237 тестів пройдено |
| Голос через інтернет-реле, близько 6 секунд | В обох напрямках прийнято по 240 із 240 кадрів |
| Реле повідомлень | В обох напрямках звірено та підтверджено по 64 КіБ синтетичних даних |
| Прямий Wi-Fi, п’ять раундів за близько 5 хвилин | Mac → iPhone отримано 13 403 із 13 403 аудіокадрів. iPhone → Mac отримано 13 238 із 13 238. Помилок декодування не зафіксовано |
| Дані Mac → iPhone | 25 повідомлень у правильному порядку й 5 файлів загальним обсягом 10 900 000 байтів |
| Відновлення | На Mac програмно призупинили маршрут на 1,5 с. Від повторного дозволу до підтвердження повідомлення минуло 4,961 с |
| Збирання блоку | В обох напрямках відновлено по одному блоку 2 МіБ із фрагментів у зворотному порядку |
| Перенесення дзвінка | Сім локальних модельних сценаріїв пройдено. Перевірено сумісність, підтвердження, відмову, скасування, запізнілу відповідь і відкликання довіри з обох боків |

Лічильники характеризують надіслані кадри, а не тривалість пауз під час розриву. Ще потрібні окремі перевірки переходу Wi-Fi → LTE посеред передачі, живого перенесення дзвінка з третім пристроєм, CallKit, Tor та Onion Direct. Незалежний аудит і вимірювання економії заряду поза межами цього тесту.

<a id="en"></a>
## 5.18.0 (531) · Internal checks on 26 December 2026

Results summarise diagnostic build counters from a physical iPhone and Mac using synthetic profiles and audio. No microphone, personal contacts or Tor. Device models, OS versions and raw logs are unpublished. Results cannot establish behaviour across all TestFlight clients.

| Scenario | Observation |
|---|---|
| Regression suite | 237 of 237 tests passed |
| Voice relay, about 6 seconds | 240 of 240 synthetic audio frames received in each direction |
| Message relay | 64 KiB verified and acknowledged in each direction |
| Direct Wi-Fi, five rounds in about 5 minutes | Mac → iPhone received 13,403 of 13,403 frames. iPhone → Mac received 13,238 of 13,238. Zero decode errors recorded |
| Mac → iPhone data | 25 messages in order and 5 files totalling 10,900,000 bytes |
| Recovery | After a 1.5 s software pause on Mac, acknowledgement arrived 4.961 s after the route was enabled again |
| Reassembly | One 2 MiB block restored from reverse-order fragments in each direction |
| Call handoff | Seven local model scenarios passed, covering compatibility, confirmation, refusal, cancellation, late response and trust revocation on either side |

Counters measure transmitted frames and cannot establish audible gap duration. A physical Wi-Fi → LTE transition during a transfer, live handoff with a third device, CallKit, Tor and Onion Direct still require separate checks. The run did not assess battery savings or provide independent assurance.

<a id="previous"></a>
## 530 · Архів критеріїв / Archived acceptance criteria

The Build 530 source archive, signed build metadata and reproducible run records have not been verified for this public documentation. No Build 530 test below is represented as passed. A previous build's test is not transferable to a newer build.

### Build 530 evidence matrix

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

Для 530 збережено початкові критерії. Дані 531 не зараховуються як докази для 530.

[Home](README.md) · [Demo](DEMO.md) · [Security](SECURITY.md)
