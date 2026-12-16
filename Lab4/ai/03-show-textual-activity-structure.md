# AI-трасування: текстова структура Activity-процесу UC-03

## Повний вхідний промпт

покажи текстову структуру; файли не міняй, тільки AI-журнал.

Контекст: потрібна виправлена структура Activity-діаграми для `UC-03 — Оплата бронювання` з чотирма swimlanes (`Customer`, `PaymentController`, `Booking`, `Payment Service`), початковим розділенням `initial payment`/`retry payment`, перевіркою 15 хвилин тільки для retry, діями створення `Payment` і `Ticket`, `if/else`, `fork/join` та запропонованою поведінкою без відповіді `Payment Service`.

## Повна відповідь

### Учасники процесу

- `Customer`
- `PaymentController`
- `Booking`
- `Payment Service`

`Payment` і `Ticket` є діями створення/видачі, а не swimlanes.

### Спільний початок

1. `Start`.
2. Розгалуження на два варіанти:
   - `Initial payment`;
   - `Retry payment`.

### Initial payment

1. `Customer → PaymentController: payBooking(bookingId, amount, seatId, unitPrice)`.
2. `PaymentController → Booking: validatePending(bookingId)`.
3. `Booking → PaymentController: pendingConfirmed`.
4. `PaymentController → Payment Service: processPayment(bookingId, amount)`.
5. Очікування відповіді `Payment Service`.

Перевірка 15 хвилин у цьому варіанті не виконується.

### Retry payment

1. `Customer → PaymentController: retryPayment(bookingId, amount, seatId, unitPrice)`.
2. `PaymentController → Booking: validatePending(bookingId)`.
3. `Booking → PaymentController: pendingConfirmed`.
4. `PaymentController → Booking: checkPaymentWindow(bookingId, createdAt)`.
5. `Booking → PaymentController: paymentWindowResult`.
6. Перевірка: `Booking is Pending and age is less than 15 minutes?`.
   - **Ні:** `PaymentController → Customer: retryPaymentRejected(timeoutExpired)` → `End`.
   - **Так:** `PaymentController → Payment Service: processPayment(bookingId, amount)`.
7. Очікування відповіді `Payment Service`.

### Відповідь Payment Service

`Payment Service → PaymentController: paymentConfirmed або paymentRejected`.

#### Гілка `paymentConfirmed`

1. `fork`.
2. Паралельна дія: `Create final Payment(bookingId, amount)`.
3. Паралельна дія: `Issue Ticket(bookingId, seatId, unitPrice)`.
4. Обидві дії завершені.
5. `join`.
6. Якщо це initial payment: `PaymentController → Customer: paymentCompleted(ticketId)`.
7. Якщо це retry payment: `PaymentController → Customer: retryPaymentCompleted(ticketId)`.
8. `End`.

#### Гілка `paymentRejected`

1. `PaymentController → Booking: keepPendingStatus(bookingId)`.
2. `Booking → PaymentController: pendingPreserved`.
3. `PaymentController → Customer: paymentFailed()`.
4. `Payment` і `Ticket` не створюються.
5. `End`.

### Payment Service не відповідає

Це **запропонована поведінка Lab4**, оскільки Lab2 не визначає окремий сценарій відсутності відповіді:

1. `PaymentController → Payment Service: processPayment(...)`.
2. Відповідь не отримана.
3. `PaymentController: keep booking pending`.
4. `Payment` і `Ticket` не створюються.
5. `PaymentController: payment status unresolved`.
6. `End`.

Ця гілка не додає timeout, нову політику повторної оплати або новий статус `Booking`.

### Дані повідомлень

`amount`, `seatId` і `unitPrice` є даними повідомлень, а не новими полями ER-моделі:

- `payBooking(bookingId, amount, seatId, unitPrice)`;
- `retryPayment(bookingId, amount, seatId, unitPrice)`;
- `processPayment(bookingId, amount)`;
- `Issue Ticket(bookingId, seatId, unitPrice)`.

### Перевірка узгодженості

Структура відповідає `UC-03` і повідомленням Lab3:

- initial payment відповідає `S-02` і `sequence-s02.mmd`;
- retry payment відповідає `S-05` і `sequence-s05.mmd`;
- `paymentRejected`, `keepPendingStatus`, `pendingPreserved`, `paymentFailed` відповідають `S-04` і `sequence-s04.mmd`;
- `validatePending`, `processPayment`, `paymentConfirmed`, створення Payment і Ticket взяті з sequence-діаграм Lab3;
- retry є extension-поведінкою `UC-03`, а перевірка 15 хвилин не поширюється на initial payment.

`fork/join` для `Create final Payment` і `Issue Ticket` — структурне рішення Lab4 для виконання вимоги про паралельну гілку, а не нова функціональна вимога.
