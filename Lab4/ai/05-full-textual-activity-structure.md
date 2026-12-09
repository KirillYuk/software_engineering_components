# AI-трасування: повна текстова структура UC-03

## Повний вхідний промпт

ппокажи мені всю структуру

Потрібно показати повну узгоджену текстову структуру Activity-процесу `UC-03 — Оплата бронювання`, не створюючи Mermaid-діаграму та змінюючи лише AI-журнал.

## Повна відповідь

### Учасники процесу

Swimlanes:

- `Customer`
- `PaymentController`
- `Booking`
- `Payment Service`

`Payment` і `Ticket` не є swimlanes. Вони представлені діями `Create final Payment` та `Issue Ticket`.

### Повний процес

1. `Start`.

2. **Вибір типу оплати**:
   - `Initial payment`;
   - `Retry payment`.

### Гілка Initial payment

3. `Customer → PaymentController: payBooking(bookingId, amount, seatId, unitPrice)`.

4. `PaymentController → Booking: validatePending(bookingId)`.

5. `Booking → PaymentController: pendingConfirmed`.

6. `PaymentController → Payment Service: processPayment(bookingId, amount)`.

7. Перехід до очікування результату від `Payment Service`.

Перевірка віку бронювання 15 хвилин для цієї гілки не виконується.

### Гілка Retry payment

3. `Customer → PaymentController: retryPayment(bookingId, amount, seatId, unitPrice)`.

4. `PaymentController → Booking: validatePending(bookingId)`.

5. `Booking → PaymentController: pendingConfirmed`.

6. `PaymentController → Booking: checkPaymentWindow(bookingId, createdAt)`.

7. `Booking → PaymentController: paymentWindowResult`.

8. **Перевірка: Booking має статус Pending і його вік < 15 хвилин?**

   - **Ні:**
     1. `PaymentController → Customer: retryPaymentRejected(timeoutExpired)`.
     2. `End`.

   - **Так:**
     1. `PaymentController → Payment Service: processPayment(bookingId, amount)`.
     2. Перехід до очікування результату від `Payment Service`.

### Результат Payment Service

9. `Payment Service → PaymentController: paymentConfirmed або paymentRejected`.

### Гілка paymentConfirmed

10. `paymentConfirmed`.

11. `fork`.

12. Паралельна дія в `PaymentController`: **Create final Payment(bookingId, amount)**.

13. Паралельна дія в `PaymentController`: **Issue Ticket(bookingId, seatId, unitPrice)**.

14. Обидві дії завершені.

15. `join`.

16. Визначення типу оплати:

   - для `Initial payment`:
     1. `PaymentController → Customer: paymentCompleted(ticketId)`;
     2. `End`.

   - для `Retry payment`:
     1. `PaymentController → Customer: retryPaymentCompleted(ticketId)`;
     2. `End`.

### Гілка paymentRejected

10. `paymentRejected`.

11. `PaymentController → Booking: keepPendingStatus(bookingId)`.

12. `Booking → PaymentController: pendingPreserved`.

13. `Payment` і `Ticket` не створюються.

14. `PaymentController → Customer: paymentFailed()`.

15. `End`.

### Технічна гілка без відповіді Payment Service

Це **запропонована технічна поведінка для повноти процесу. У Lab2 така ситуація не визначена.**

Після кроку `processPayment(bookingId, amount)`:

1. Відповідь від `Payment Service` не отримана.
2. `PaymentController: keep booking pending`.
3. `Payment` і `Ticket` не створюються.
4. `PaymentController: payment status unresolved`.
5. `End`.

Ця гілка не додає timeout, retry policy, новий бізнес-статус `Booking` або автоматичне скасування.

### Узгоджені дані повідомлень

`amount`, `seatId` і `unitPrice` є payload повідомлень, а не новими полями ER-моделі:

- `payBooking(bookingId, amount, seatId, unitPrice)`;
- `retryPayment(bookingId, amount, seatId, unitPrice)`;
- `processPayment(bookingId, amount)`;
- `Create final Payment(bookingId, amount)`;
- `Issue Ticket(bookingId, seatId, unitPrice)`.

### Відповідність попереднім артефактам

- `UC-03` має actor `Customer` і описує оплату бронювання.
- `Initial payment` відповідає `S-02` та `sequence-s02.mmd`.
- `paymentRejected`, `keepPendingStatus`, `pendingPreserved`, `paymentFailed` відповідають `S-04` та `sequence-s04.mmd`.
- `Retry payment` відповідає `S-05` та `sequence-s05.mmd`.
- Перевірка 15 хвилин виконується лише для retry.
- `Payment` і `Ticket` створюються тільки після `paymentConfirmed`, відповідно до `FR-02`, `FR-03` і бізнес-правила 9 Lab2.
- `fork/join` є структурним рішенням Lab4 для вимоги про паралельну гілку, а не новою функціональною вимогою.
