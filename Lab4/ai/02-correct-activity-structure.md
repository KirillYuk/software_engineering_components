# AI-трасування: виправлена структура Activity-процесу UC-03

## Повний вхідний промпт

Виправити запропоновану структуру:

- залишити swimlanes тільки `Customer`, `PaymentController`, `Booking`, `Payment Service`;
- `Payment` і `Ticket` показати як дії створення, а не swimlanes;
- на початку розділити `initial payment` і `retry payment`;
- перевірку 15 хвилин виконувати тільки для retry;
- якщо `Payment Service` не відповідає: `keep booking pending` → `Payment` і `Ticket` не створюються → `payment status unresolved` → `End`;
- позначити цю поведінку як запропоновану, бо її немає в Lab2;
- пояснити, що `fork/join` для створення `Payment` і `Ticket` — структурне рішення Lab4, а не нова вимога;
- `amount`, `seatId`, `unitPrice` вважати даними повідомлень, а не новими полями ER-моделі;
- перевірити відповідність UC-03 і діаграмам Lab3;
- не змінювати файли, окрім AI-журналу.

## Повна відповідь

### Виправлена структура

Swimlanes залишаються тільки такими:

1. `Customer` — ініціює початкову або повторну оплату та отримує результат.
2. `PaymentController` — координує процес.
3. `Booking` — підтверджує `Pending` і для retry повертає результат перевірки часового вікна.
4. `Payment Service` — приймає запит на оплату та повертає `paymentConfirmed` або `paymentRejected`.

`Payment` і `Ticket` не є swimlanes. У підтвердженій гілці вони представлені діями:

- `Create final Payment`;
- `Issue Ticket`.

### Початкове розгалуження

Після `Start` потрібно розділити процес на два входи:

#### Initial payment

1. `Customer → PaymentController: payBooking(bookingId, amount, seatId, unitPrice)`.
2. `PaymentController → Booking: validatePending(bookingId)`.
3. `Booking → PaymentController: pendingConfirmed`.
4. `PaymentController → Payment Service: processPayment(bookingId, amount)`.

Для initial payment перевірка 15 хвилин не виконується окремим кроком у Activity-структурі.

#### Retry payment

1. `Customer → PaymentController: retryPayment(bookingId, amount, seatId, unitPrice)`.
2. `PaymentController → Booking: validatePending(bookingId)`.
3. `Booking → PaymentController: pendingConfirmed`.
4. `PaymentController → Booking: checkPaymentWindow(bookingId, createdAt)`.
5. `Booking → PaymentController: paymentWindowResult`.
6. Decision: `Booking is Pending and age is less than 15 minutes?`
   - **Так:** `PaymentController → Payment Service: processPayment(bookingId, amount)`.
   - **Ні:** `PaymentController → Customer: retryPaymentRejected(timeoutExpired)` → `End`.

Отже, правило 15 хвилин застосовується тільки до retry-гілки, відповідно до `S-05` і `sequence-s05.mmd`.

### Спільна відповідь Payment Service

Після `processPayment(...)`:

`Payment Service → PaymentController: paymentConfirmed або paymentRejected`.

#### `paymentConfirmed`

1. `fork`.
2. Паралельна дія `Create final Payment(bookingId, amount)`.
3. Паралельна дія `Issue Ticket(bookingId, seatId, unitPrice)`.
4. `join`.
5. Для initial payment: `PaymentController → Customer: paymentCompleted(ticketId)`.
6. Для retry: `PaymentController → Customer: retryPaymentCompleted(ticketId)`.
7. `End`.

#### `paymentRejected`

1. `PaymentController → Booking: keepPendingStatus(bookingId)`.
2. `Booking → PaymentController: pendingPreserved`.
3. `PaymentController → Customer: paymentFailed()`.
4. `End`.

У цій гілці `Payment` і `Ticket` не створюються. `Booking` залишається `Pending`.

### Відсутність відповіді Payment Service

Це **запропонована поведінка для структури Lab4**, а не підтверджена вимога Lab2:

1. Після `PaymentController → Payment Service: processPayment(...)` не отримано відповіді.
2. `PaymentController: keep booking pending`.
3. `Payment` і `Ticket` не створюються.
4. `PaymentController: payment status unresolved`.
5. `End`.

Цей варіант не додає timeout, retry policy, новий статус `Booking` або автоматичне скасування. Він лише явно показує, що без `paymentConfirmed` або `paymentRejected` процес не може перейти до успішного створення `Payment` і `Ticket`.

### Fork/join як рішення Lab4

`fork/join` для дій `Create final Payment` і `Issue Ticket` — це структурне рішення для виконання вимоги Lab4 про паралельну гілку. Це не нова функціональна вимога і не зміна UC-03.

У Lab3 ці дії показані послідовно:

- `createFinalPayment(...)` → `paymentCreated(...)`;
- `issueTicket(...)` → `ticketIssued(...)`.

Activity-діаграма змінює спосіб представлення виконання, але зберігає ті самі умови: обидві дії можливі тільки після `paymentConfirmed`, а Customer отримує результат після `join`.

### Дані повідомлень, а не нові поля ER

`amount`, `seatId` і `unitPrice` слід показувати як payload повідомлень:

- `payBooking(bookingId, amount, seatId, unitPrice)`;
- `retryPayment(bookingId, amount, seatId, unitPrice)`;
- `processPayment(bookingId, amount)`;
- `Issue Ticket(bookingId, seatId, unitPrice)`.

Це не означає додавання відповідних полів до `Booking` або інших сутностей ER-моделі Lab1. Такий підхід прямо відповідає приміткам у sequence-діаграмах Lab3.

### Перевірка відповідності UC-03 і Lab3

| Елемент виправленої Activity-структури | Відповідність |
|---|---|
| Customer є ініціатором | Actor `Customer` у Lab2 UC-03 |
| Initial payment | `S-02`, `sequence-s02.mmd` |
| Retry payment | `S-05`, `sequence-s05.mmd`, `UC-05 extends UC-03` |
| `validatePending` / `pendingConfirmed` | Усі три sequence-діаграми Lab3 |
| Перевірка 15 хв | Тільки `S-05` і `sequence-s05.mmd` |
| `processPayment` | `sequence-s02/s04/s05.mmd` |
| `paymentConfirmed` | Успішні гілки `S-02` і `S-05` |
| `paymentRejected` | `S-04` і альтернативна гілка `S-02` |
| `keepPendingStatus` / `pendingPreserved` | `S-04` і `sequence-s02/s04.mmd` |
| Створення Payment і Ticket після успіху | `FR-02`, `FR-03`, бізнес-правило 9 Lab2 |
| Видача результату Customer | `paymentCompleted`, `paymentFailed`, `retryPaymentCompleted`, `retryPaymentRejected` |

Висновок: виправлена структура відповідає UC-03, враховує retry як extension-поведінку UC-05 і зберігає повідомлення Lab3. Доданою є лише запропонована гілка без відповіді `Payment Service` та структурний `fork/join`, прямо необхідний умовами Lab4.
