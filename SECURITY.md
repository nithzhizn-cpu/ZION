# ZION Blackout · Безпека / Security policy

[Українська](#uk) · [English](#en) · [Приватність / Privacy](PRIVACY.md) · [Перевірки / Validation](VALIDATION.md)

<a id="uk"></a>
## Українською

Оновлено 27 грудня 2026 року.

### Як надіслати звіт приватно

1. Напишіть на [zionpi@icloud.com](mailto:zionpi@icloud.com?subject=ZION%20security) з темою **ZION security**. Якщо для репозиторію доступна [приватна форма GitHub](https://github.com/nithzhizn-cpu/ZION/security/advisories), можна скористатися кнопкою **Report a vulnerability**. Не залишайте технічні деталі в публічних Issues.
2. Укажіть компонент, платформу, версію ОС, версію ZION і номер збірки. Опишіть вплив, очікувану й фактичну поведінку та безпечні кроки відтворення на вигаданих даних.
3. Не надсилайте паролів, приватних ключів, кодів прив’язки, токенів, вмісту чатів, необроблених журналів або резервних копій. Звичайна електронна пошта працює поза ZION. Для чутливих матеріалів спершу узгодьте канал передачі.

Використовуйте власні тестові пристрої й окреме середовище або отримайте явний дозвіл власника. Не взаємодійте з чужими обліковими записами чи робочою інфраструктурою без дозволу. Будь ласка, узгодьте розкриття деталей, щоб команда могла перевірити звіт і підготувати виправлення.

### Версії та компоненти

У цьому перегляді описано iOS і macOS **5.18.0 (531)**, пов’язані пристрої, UPL, реле повідомлень і дзвінків, браузер та публічний сайт. Для попередніх збірок також указуйте точний номер і чи відтворюється проблема в останній доступній версії. Опис перевірки не встановлює строків підтримки старих гілок чи гарантованого часу відповіді.

### Межі захисту

- Звірте відбиток ключа незалежним каналом. Якщо ключ несподівано змінився, повторіть перевірку перед обміном чутливими даними. Нік і наявність з’єднання самі по собі не підтверджують особу.
- Клієнт перевіряє автентичність пакетів, строк дії та повтори. У сумісному сеансі можливий гібридний обмін ключами X25519 і ML-KEM-512. Перевіряйте фактичний стан у «Паспорті захисту». Голос має окремі ключі. Цей статус не підтверджує постквантового захисту аудіо, браузера чи всього протоколу.
- Хостинг і мережеві оператори можуть спостерігати метадані. Tor не гарантує анонімності. Служби Apple й локальні з’єднання працюють поза маршрутом Tor у ZION. Звичайний автоматичний режим допускає реле, коли це дозволено налаштуваннями.
- Доступність залежить від мережі, дозволів і фонових обмежень ОС. Публічний каталог і публікації для спільноти мають іншу видимість, ніж приватний чат. Компрометація пристрою, доступ до пов’язаного Mac або дії співрозмовника можуть розкрити дані.
- Публічні матеріали не містять повного коду застосунку. Внутрішні тести не засвідчують незалежного аудиту. Для ситуацій із високим ризиком оцініть конкретну збірку та її обмеження з незалежним фахівцем.

[Політика приватності](https://zionmessenger.org/privacy) · [Підтримка](https://zionmessenger.org/support#report)

<a id="en"></a>
## English

Reviewed 27 December 2026.

### Report a vulnerability privately

1. Email [zionpi@icloud.com](mailto:zionpi@icloud.com?subject=ZION%20security) with the subject **ZION security**. If GitHub offers **Report a vulnerability** on this repository’s [advisories page](https://github.com/nithzhizn-cpu/ZION/security/advisories), you can use that private form. Keep technical details out of public issues.
2. Include the component, platform, OS version, ZION version and build number. Describe the impact, expected and observed behaviour, and safe reproduction steps using synthetic data.
3. Omit passwords, private keys, pairing codes, tokens, chat content, raw logs and backups. Ordinary email operates outside ZION. Agree on a channel first if you have sensitive evidence.

Use your own test devices and isolated environment or obtain explicit permission from the owner. Do not test other people’s accounts or live infrastructure without authorisation. Please coordinate disclosure to allow time to verify the report and prepare a fix.

### Versions and scope

This review covers iOS and macOS **5.18.0 (531)**, linked devices, UPL, message and call relays, the browser and the public website. For older builds, include the exact number and whether the issue persists on the latest version available to you. This scope makes no maintenance or response-time commitments.

### Protection and limits

- Compare fingerprints through an independent channel. Reverify unexpected key changes before sharing sensitive information. Nicknames and successful connections alone cannot establish identity.
- The client checks packet authenticity, expiry and replay. Compatible sessions can negotiate X25519 and ML-KEM-512 hybrid key exchange. Check the active state in the chat security details. Calls use separate keys. A chat indicator cannot establish post-quantum protection for audio, web browsing or the entire protocol.
- Hosting and network operators may observe metadata. Tor cannot guarantee anonymity. Apple services and local connections operate outside ZION’s Tor route. Automatic routing can use relays where settings permit.
- Availability depends on connectivity, permissions and OS background limits. Directory entries and community posts have different visibility from private chats. A compromised endpoint, access to a linked Mac or a participant’s actions can expose content.
- This repository omits the full application source. Internal testing cannot establish independent assurance. For high-risk situations, assess the specific build and its limits with an independent reviewer.

[Privacy policy](https://zionmessenger.org/privacy#en) · [Support](https://zionmessenger.org/support#en-report) · [GitHub reporting guidance](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)
