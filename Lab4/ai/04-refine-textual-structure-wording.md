# AI-трасування: уточнення формулювань текстової структури

## Повний вхідний промпт

У текстовій структурі:

1. Заміни «Розділення на Initial payment / Retry payment» на «Вибір типу оплати».
2. Перепиши перевірку як: «Booking має статус Pending і його вік < 15 хвилин?».
3. Заміни формулювання «Запропонована поведінка, якої немає в Lab2» на: «Це запропонована технічна поведінка для повноти процесу. У Lab2 така ситуація не визначена».

## Повна відповідь

Уточнена текстова структура:

### Початок

1. `Start`.
2. `Вибір типу оплати`:
   - `Initial payment`;
   - `Retry payment`.

### Retry payment — перевірка часу

Після `validatePending(bookingId)` і відповіді `pendingConfirmed`:

`Перевірка: Booking має статус Pending і його вік < 15 хвилин?`

- **Ні:** `PaymentController → Customer: retryPaymentRejected(timeoutExpired)` → `End`.
- **Так:** `PaymentController → Payment Service: processPayment(bookingId, amount)`.

Ця перевірка виконується лише для `Retry payment`.

### Відсутність відповіді Payment Service

**Це запропонована технічна поведінка для повноти процесу. У Lab2 така ситуація не визначена.**

1. `PaymentController → Payment Service: processPayment(...)`.
2. Відповідь не отримана.
3. `keep booking pending`.
4. `Payment` і `Ticket` не створюються.
5. `payment status unresolved`.
6. `End`.

Це формулювання не додає нову функціональну вимогу, timeout або новий бізнес-статус `Booking`.
