# Специфікація Lab3: UC-03 «Оплата бронювання»

## Мета

Описати взаємодію під час оплати бронювання для трьох сценаріїв Lab2: успішна оплата, відхилена оплата та повторна оплата до завершення 15 хвилин.

## Use Case і учасники

**UC-03 — Оплата бронювання.** Ініціатор — ідентифікований `Customer`.

| Учасник | Роль у взаємодії |
|---|---|
| `Customer` | ініціює оплату або повторну оплату |
| `PaymentController` | application participant, координує сценарій; не actor і не ER-сутність |
| `Booking` | перевірка статусу `Pending` і часового вікна |
| `Payment Service` | технічний participant, повертає результат платежу; не actor |
| `Payment` | фінальний успішний платіж |
| `Ticket` | квиток після успішної оплати |

`amount`, `seatId` і `unitPrice` передаються як дані повідомлень. Це не означає, що відповідні поля або зв’язки є в `Booking`.

## Сценарії та діаграми

### S-02 — успішна оплата

Передумови: Customer ідентифікований; Booking має статус Pending, пов’язаний з Event і вибраним Seat; ціна для Booking зафіксована.

Кроки: `Customer` передає дані оплати; `Booking` підтверджує `Pending`; `Payment Service` повертає `paymentConfirmed`; система створює фінальний `Payment`, видає `Ticket` і повертає результат Customer. Альтернативна гілка `paymentRejected` залишає `Booking` у `Pending` без `Payment` і `Ticket`.

Діаграма: [sequence-s02.mmd](model/sequence-s02.mmd), render: [sequence-s02.svg](model/sequence-s02.svg).

Вимоги: `FR-02`, `FR-03`; бізнес-правила 2, 3, 9 Lab2.

### S-04 — відхилена оплата

Передумови: Customer ідентифікований; Booking має статус Pending і пов’язаний із вільним місцем.

Кроки: `Customer` передає оплату; `Booking` підтверджує `Pending`; `Payment Service` повертає `paymentRejected`; `Booking` зберігає `Pending`; `Payment` і `Ticket` не створюються. Гілка `paymentConfirmed` показана лише як коротке успішне завершення.

Діаграма: [sequence-s04.mmd](model/sequence-s04.mmd), render: [sequence-s04.svg](model/sequence-s04.svg).

Вимоги: `FR-07`, `FR-08`; бізнес-правила 7, 9 Lab2.

### S-05 — повторна оплата

Передумови: Customer ідентифікований; Booking має статус Pending; попередній платіж відхилено; від створення Booking не минуло 15 хвилин.

Кроки: `Customer` повторно ініціює оплату; `Booking` повертає `paymentWindowResult`; якщо бронювання `Pending` і йому менше 15 хвилин, створюються фінальні `Payment` і `Ticket`; якщо таймаут завершено, повертається `retryPaymentRejected(timeoutExpired)`.

Діаграма: [sequence-s05.mmd](model/sequence-s05.mmd), render: [sequence-s05.svg](model/sequence-s05.svg).

Вимоги: `FR-09`, `FR-02`, `FR-03`; бізнес-правила 7, 8, 9 Lab2; `UC-05` — extension до `UC-03`.

## Аудит Top-3 розбіжностей

1. У Lab1 `Booking` не має атрибута для збереження зафіксованої ціни, хоча Lab2 вимагає відповідності `Ticket.unitPrice` цій ціні. У діаграмах ціна є лише даними повідомлень.
2. У Lab1 немає зв’язку `Booking–Seat` для Pending-утримання. У діаграмах `seatId` є даними повідомлень; новий зв’язок не додається.
3. Правило унікальності `Event+Seat` є в специфікації, але механізм його забезпечення відсутній у ER-моделі. Діаграми не називають неіснуючий constraint.

Розбіжності підтверджені в `Lab2/DEFENSE.md` та `Lab2/ai/25-confirm-top3-audit.md`. Lab1 і Lab2 не змінюються.

## Критерії приймання

- Для `S-02`, `S-04` і `S-05` є окрема Mermaid sequence-діаграма та SVG-render.
- Кожна діаграма містить `Customer`, координацію через `PaymentController`, технічний `Payment Service`, повідомлення, return-повідомлення, activation bars і `alt`.
- `S-02` та успішна гілка `S-05` створюють `Payment` і `Ticket` лише після `paymentConfirmed`.
- `S-04` та відхилена гілка `S-02` залишають `Booking` у `Pending` і не створюють `Payment` та `Ticket`.
- Гілка таймауту `S-05` відхиляє повторну оплату без додавання поведінки `S-03`.
- Учасники, кроки та результати узгоджені з Lab1, Lab2 і Gherkin; нові вимоги, поля та зв’язки не додані.
- SVG можна повторно створити через `npx @mermaid-js/mermaid-cli`; команди наведені в `model/sequence.md`.

## Використання AI

AI використано для read-only аудиту Lab1/Lab2, перевірки узгодженості Gherkin, пропозиції структури sequence-діаграм і Mermaid-render. Рішення не змінювати Lab1/Lab2 та залишити три розбіжності в аудиті визначив студент. Повний prompt trail: `ai/00`–`ai/07`.
