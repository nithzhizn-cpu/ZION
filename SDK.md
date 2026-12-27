# ZION Blackout · UPL SDK

**Developer preview direction — no general SDK release or commercial license is offered by this repository today.**

ZION UPL is a candidate for a transport-independent communication component in civilian applications that need meaningful delivery states under intermittent connectivity. A first SDK pilot would evaluate a narrowly defined integration rather than promise broad cross-platform parity.

## Proposed first pilot: iOS work handoff

For example, an existing field-service, event coordination or inventory app whose users sometimes lose internet access can test exchanging a short work note between two authorized test devices. Use non-sensitive synthetic data and ordinary civilian workflows.

| Pilot scope | Proposed deliverable |
|---|---|
| Platform | One iOS host app, agreed supported OS and test devices |
| Interface | Versioned Swift-facing API, event stream and explicit delivery state |
| Messaging | Small text payloads, verified test identities and queued delivery |
| Network | One supported local route, plus reconnect where supported |
| Acceptance | Reproducible two-device tests, no duplicate messages, clear failures |
| Handoff | Integration guide, sample host app, versioned package and support notes |

## Conceptual API surface

The following pseudocode is an illustration of an integration contract, **not actual Swift API names, executable sample code, or a published package**.

```text
configure(approvedTransportPolicy)
verifyContact(testIdentity)
send(message, to: verifiedContact) -> messageID
observeDelivery(messageID) -> pending | delivered | failed
```

A real SDK must identify why a packet is pending or failed and report delivered only after appropriate evidence. A payment or license check must not interrupt offline delivery. First activation/provisioning and offline operation must be tested separately. No security claim is conferred by an interface sketch.

## Distribution and commercial model

Proposed release format: a versioned binary XCFramework wrapped in a Swift package, with a small integration demo, documented supported platforms, dependency notices and migration guidance. Release binaries and implementation source are **not** supplied by this public documentation repository.

Commercial options to discuss, subject to availability and negotiated written terms:

- Developer evaluation: limited, non-production test package.
- Paid pilot: fixed scope, acceptance criteria, integration support and a defined review period.
- Production license: agreed application/platform scope, distribution rights, updates and support.
- Enterprise integration: negotiated support, private deployment requirements and separately scoped review.

There is no published price, warranty, availability promise or grant of commercial-use rights on this page. This is a proposed model to validate with prospective partners. Any distribution must be separately authorized after reviewing third-party dependency terms, security, implementation ownership and regulatory obligations.

## Discuss an integration

Begin with a **non-sensitive** inquiry through the [project repository issues](https://github.com/nithzhizn-cpu/ZION/issues), or the [project website](https://zionmessenger.org/) if it provides an appropriate contact. Include host platform, target user experience and offline use case. Do not post proprietary code, credentials, private identities, security vulnerabilities or commercial terms in a public issue.

## Пропозиція SDK українською

Перший пілот передбачає обмін короткими робочими повідомленнями у цивільному застосунку iOS. Два авторизовані тестові пристрої мають передавати вигадані дані локальним маршрутом і відновлювати чергу без дублів. Інтерфейс має показувати очікування, підтверджену доставку або помилку. Приклад вище — псевдокод.

Можливий формат — версійований XCFramework із пакетом Swift, демонстрацією, інструкцією інтеграції, переліком залежностей та умовами підтримки. Перед інтеграцією потрібно погодити платформи, перевірки та ліцензію. Оцінка, платний пілот, ліцензія для випуску та корпоративна інтеграція обговорюються окремо. Репозиторій не надає готового пакета чи комерційних прав.

Для першого звернення вкажіть платформу, сценарій без інтернету та користь для користувача. Залишайте закритий код, угоди й дані користувачів поза публічними Issues. Про вразливості [пишіть приватно](SECURITY.md#uk).

[Home](README.md) · [Demo](DEMO.md) · [Validation](VALIDATION.md) · [Security](SECURITY.md) · [Privacy](PRIVACY.md)
