# ZION Blackout

**Приватні чати та дзвінки на iPhone і Mac · Private messaging and calls on iPhone and Mac**

[Українською](#uk) · [English](#en) · [Сайт / Website](https://zionmessenger.org/) · [Безпека / Security](SECURITY.md) · [Приватність / Privacy](PRIVACY.md) · [Підтримка / Support](https://zionmessenger.org/support)

<a id="uk"></a>
## Українською

ZION Blackout — український проєкт приватного зв’язку. Пристрій створює ключ ідентичності. Для початку спілкування номер телефону та пошта не потрібні. Перевірте ключ співрозмовника через окремий довірений канал. Нік у каталозі є публічним і добровільним.

Цей репозиторій містить публічну документацію й вибрані матеріали проєкту. Повного коду застосунку та реалізації UPL у цьому репозиторії немає. Опис функцій стосується розробки **5.18.0 (531)**. Доступність залежить від конкретної збірки й платформи.

### Як проходить повідомлення

UPL (Universal Packet Layer) захищає пакет для перевіреного контакту. Застосунок ставить його в чергу й вибирає дозволений маршрут. Отримувач перевіряє пакет і надсилає підтвердження. Рядок маршруту показує шлях передачі. За станом доставки стежте в самому чаті.

| Сценарій | Що варто знати |
|---|---|
| Поруч | Прямий Wi-Fi та Bluetooth залежать від дозволів, відстані й фонових обмежень. Передача через кілька пристроїв потребує окремої перевірки. |
| На відстані | Інтернет-реле тимчасово зберігає зашифровані конверти. Спарені контакти можуть використовувати Onion Direct. Режим Onion Only вимикає реле чатів. |
| Втрата Wi-Fi | Сумісні передачі до 512 МіБ можуть продовжитися через реле, якщо маршрут дозволено. Це може витрачати мобільні дані. |
| Пов’язаний Mac | Дозволена синхронізація передає дані між пристроями. Перевіряйте список у «Пов’язаних пристроях». |
| Дзвінки | Голос використовує окремі ключі. Перенесення дзвінка потребує сумісних пристроїв і підтвердженої прив’язки. |
| Ghost Browser | Перевірка маршруту Tor стосується конкретного з’єднання. Локальний зв’язок і служби Apple працюють поза Tor. |

### Що перевіряти у «Паспорті захисту»

Сумісні сеанси підтримують гібридний обмін ключами X25519 і ML-KEM-512 для пакетів повідомлень. Перевірте, чи активний цей обмін у конкретному сеансі. Окремо показано стан Double Ratchet, готовність ключів вкладень та узгодження тимчасового ключа голосу. Гібридний статус чату не поширюється на голос, браузер чи весь пристрій.

Шифрування захищає вміст. Час, розмір і напрямок трафіку можуть розкривати метадані. Доступ до розблокованого пристрою або збереженої одержувачем копії теж має значення. Проєкт не заявляє про повну анонімність чи незалежну сертифікацію.

[Політика приватності](https://zionmessenger.org/privacy) · [Видалення даних](https://zionmessenger.org/privacy#rights) · [Приватне повідомлення про вразливість](SECURITY.md#uk) · [Перевірки 531](VALIDATION.md#uk)

<a id="en"></a>
## English

ZION Blackout is a Ukrainian communication project for iPhone and Mac. Your device creates your identity key. You can start without a phone number or email address. Verify a contact’s key through a separate trusted channel. A directory nickname is public and optional.

This repository publishes project documentation and selected materials. It does not include the complete messenger or UPL implementation. The feature descriptions refer to **5.18.0 (531)** development. Availability varies by build and platform.

### How messages travel

UPL (Universal Packet Layer) protects a packet for a verified contact. The app queues it, chooses a permitted route and waits for the recipient to validate it and acknowledge receipt. Check the chat for delivery status. A route indicator alone cannot confirm receipt.

| Scenario | What to know |
|---|---|
| Nearby | Direct Wi-Fi and Bluetooth depend on permissions, range and OS background rules. Multi-hop delivery needs separate validation. |
| Remote | Internet relays temporarily queue encrypted envelopes. Paired contacts can use Onion Direct. Onion Only disables chat relays. |
| Losing Wi-Fi | Eligible transfers up to 512 MiB can resume over a permitted relay. Mobile data charges may apply. |
| Linked Mac | Authorised sync transfers data between devices. Review the Linked Devices list regularly. |
| Calls | Voice uses separate keys. Moving a call requires compatible devices and a verified link. |
| Ghost Browser | A Tor route check covers a specific connection. Nearby traffic and Apple services run outside Tor. |

### What to check in the chat security details

Compatible sessions support X25519 and ML-KEM-512 hybrid key exchange for message packets. Check whether it is active in the current session. The app reports Double Ratchet status, attachment key readiness and the ephemeral voice key separately. Hybrid chat status does not apply to voice, web browsing or the whole device.

Encryption protects content. Traffic timing, size and direction can expose metadata. An unlocked device or a recipient’s saved copy can also expose content. We make no claim of complete anonymity or independent certification.

[Privacy policy](https://zionmessenger.org/privacy#en) · [Delete data](https://zionmessenger.org/privacy#en-rights) · [Report privately](SECURITY.md#en) · [Build 531 checks](VALIDATION.md#en) · [Support](https://zionmessenger.org/support#en)

## UPL · Схема доставки / Delivery flow

```mermaid
flowchart LR
 A[Verified contact] --> B[Protect packet]
 B --> C[Encrypted queue]
 C --> D{Permitted route}
 D --> E[Internet relay]
 D --> F[Direct Wi-Fi or Bluetooth]
 D --> G[Onion Direct]
 E --> H[Recipient validates packet]
 F --> H
 G --> H
 H --> I[Receipt]
```

## Документація / Documentation

[Архітектура / Architecture](ARCHITECTURE.md) · [Демонстрація / Demo](DEMO.md) · [SDK](SDK.md) · [Перевірки / Validation](VALIDATION.md) · [План / Roadmap](ROADMAP.md) · [Участь / Contributing](CONTRIBUTING.md) · [Зміни / Changelog](CHANGELOG.md)

[Issues](https://github.com/nithzhizn-cpu/ZION/issues) — лише для публічних пропозицій і звичайних помилок. Use public issues only for non-sensitive feedback and ordinary bugs. See [SECURITY.md](SECURITY.md) for private reporting.
