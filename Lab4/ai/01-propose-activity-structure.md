# AI-трасування: пропозиція структури Activity-процесу UC-03

## Повний вхідний промпт

Працюємо лаба 4.

На основі Lab1, Lab2, Lab3 і вимог ЛР4 запропонувати детальну структуру одного процесу для Activity-діаграми Mermaid flowchart: процес `UC-03 — Оплата бронювання`.

Визначити ролі та swimlanes, початок і кінець, послідовність дій, `if/else` для `paymentConfirmed` і `paymentRejected`, `fork/join` для паралельного створення `Payment` і `Ticket`, повідомлення та реакцію на відповідь, поведінку без відповіді `Payment Service` без вигадування нової вимоги, а також відповідність повідомлень sequence-діаграмам Lab3.

Врахувати напрям взаємодії: `Customer -> PaymentController -> Payment Service`, `Payment Service -> PaymentController: paymentConfirmed` або `paymentRejected`, `PaymentController -> Customer: результат`.

Пояснити врахування трьох розбіжностей Lab1↔Lab2. Відділяти підтверджені вимоги від запропонованих рішень. Не створювати діаграму, `spec.md` або `DEFENSE.md` і не змінювати файли, крім AI-журналу.

## Повна відповідь

### 1. Підтверджена основа процесу

Процес деталізує `UC-03 — Оплата бронювання` з Lab2. Його доречно обмежити одним запуском оплати для вже створеного `Pending Booking`, охопивши три узгоджені результати:

- `S-02`: успішна оплата;
- `S-04`: відхилена оплата;
- `S-05`: повторна успішна оплата до завершення 15 хвилин.

У Lab2 `Customer` є actor. `Payment Service` не є actor Use Case-моделі, але може бути зовнішнім технічним учасником процесу, який повертає результат платіжної операції.

### 2. Запропоновані swimlanes

Для Mermaid `flowchart` swimlanes можна представити через `subgraph`:

1. `Customer` — ініціює оплату й отримує фінальний результат.
2. `PaymentController` — application-координатор, який у Lab3 приймає запит, перевіряє `Booking`, викликає `Payment Service`, координує domain objects і відповідає Customer.
3. `Booking` — перевірка існування/статусу `Pending`, а для повторної оплати — перевірка часового вікна.
4. `Payment Service` — приймає запит на обробку платежу та повертає `paymentConfirmed` або `paymentRejected`.
5. `Payment` — створюється тільки у підтвердженій гілці як фінальний успішний платіж.
6. `Ticket` — створюється/видається тільки у підтвердженій гілці.

Це не означає, що `PaymentController` або `Payment Service` додаються до ER-моделі Lab1. Це ролі/учасники процесного опису, узгоджені з ADR Lab3.

### 3. Початок і кінець

Запропонований початок:

`Start → Customer initiates payBooking(bookingId, amount, seatId, unitPrice)`.

Далі `PaymentController` перевіряє `Booking` зі статусом `Pending`. Для `S-05` перед відправленням платежу додається перевірка `createdAt` і умови «15 хвилин ще не минули»; при простроченні процес завершується повідомленням `retryPaymentRejected(timeoutExpired)`.

Нормальні кінці:

- успіх: після `join` Controller надсилає `paymentCompleted(ticketId)` або `retryPaymentCompleted(ticketId)` Customer;
- відмова: після збереження `Pending` Controller надсилає `paymentFailed()` Customer;
- прострочення повторної оплати: Controller надсилає `retryPaymentRejected(timeoutExpired)` Customer.

Для всіх завершень потрібен окремий `End`, щоб не залишати гілки без виходу.

### 4. Послідовність дій

1. `Customer` надсилає до `PaymentController` `payBooking(bookingId, amount, seatId, unitPrice)`; для повторної оплати — `retryPayment(bookingId, amount, seatId, unitPrice)`.
2. `PaymentController` надсилає до `Booking` `validatePending(bookingId)`.
3. `Booking` повертає `pendingConfirmed`.
4. Якщо це повторна оплата, Controller надсилає `checkPaymentWindow(bookingId, createdAt)` і отримує `paymentWindowResult`.
5. Якщо бронювання не `Pending` або для retry вікно завершилося, процес іде до відповідного відхилення й завершується без створення `Payment` і `Ticket`.
6. Controller надсилає `Payment Service` `processPayment(bookingId, amount)`.
7. `Payment Service` повертає `paymentConfirmed` або `paymentRejected`.
8. За `paymentConfirmed` виконується fork: паралельно створюються фінальний `Payment` і `Ticket`.
9. Після join Controller надсилає Customer успішний результат із `ticketId`.
10. За `paymentRejected` Controller надсилає до `Booking` `keepPendingStatus(bookingId)`, отримує `pendingPreserved` і повідомляє Customer про невдалу оплату.

### 5. If/else для результату платежу

Розгалуження має бути після відповіді `Payment Service`:

`paymentConfirmed?`

- **Так:** fork → `createFinalPayment(bookingId, amount)` і `issueTicket(bookingId, seatId, unitPrice)` → join → результат Customer → End.
- **Ні (`paymentRejected`):** `keepPendingStatus(bookingId)` → `pendingPreserved` → `paymentFailed()` Customer → End.

У відхиленій гілці не створюються `Payment` і `Ticket`, а `Booking` залишається `Pending`. Це підтверджено Lab2 і S-04 Lab3.

### 6. Fork/join

Fork потрібно розмістити лише після `paymentConfirmed`, оскільки Lab2 вимагає створювати `Payment` і `Ticket` тільки після успішної оплати.

Паралельні гілки:

- `Payment`: `PaymentController -> Payment: createFinalPayment(bookingId, amount)` → `paymentCreated(paymentId)`;
- `Ticket`: `PaymentController -> Ticket: issueTicket(bookingId, seatId, unitPrice)` → `ticketIssued(ticketId)`.

Обидві гілки завершуються перед `join`. Після join Controller повідомляє Customer про завершення. Паралельність є запропонованим процесним рішенням для вимоги ЛР4; набір повідомлень і умови їхнього виконання взято з Lab3. У sequence-діаграмах Lab3 ці два виклики показані послідовно, тому це треба явно зазначити як відмінність рівня представлення, а не як нову бізнес-вимогу.

### 7. Повідомлення й реакція

Обов'язкова лінія повідомлення:

`Customer → PaymentController → Payment Service: processPayment(...)`.

Відповідь:

`Payment Service → PaymentController: paymentConfirmed` або `paymentRejected`.

Подальша реакція:

- після `paymentConfirmed` Controller запускає створення `Payment` і `Ticket`, очікує їхні результати через join і повідомляє Customer;
- після `paymentRejected` Controller зберігає `Pending`, не створює `Payment`/`Ticket` і повідомляє Customer про невдачу.

### 8. Payment Service не відповідає

Підтверджені артефакти Lab2/Lab3 не визначають окремий timeout, retry політику або зміну статусу `Booking` через відсутність відповіді `Payment Service`. Тому не можна подавати таку поведінку як уже затверджену вимогу.

Безпечний запропонований варіант для діаграми: додати після відправлення `processPayment` пояснювальну гілку `response received?` лише як технічне представлення невизначеного результату:

- **Так:** обробити `paymentConfirmed` / `paymentRejected` за основним `if/else`;
- **Ні:** `PaymentController` не створює `Payment` або `Ticket` і не надсилає Customer повідомлення про успішну оплату. Гілку завершити позначкою `payment result unresolved — no specified continuation`.

Це не новий доменний статус і не вимога про timeout; це явне позначення відсутності визначеного продовження. Якщо для здачі потрібен повністю бізнес-завершений шлях, цю гілку слід позначити як відкритий пункт для рішення студента, а не вигадувати автоматичну відмову, повторну оплату чи скасування Booking.

### 9. Відповідність sequence-діаграмам Lab3

| Activity-крок | Повідомлення Lab3 | Джерело |
|---|---|---|
| Запуск оплати | `payBooking(bookingId, amount, seatId, unitPrice)` | `sequence-s02.mmd` |
| Повторний запуск | `retryPayment(bookingId, amount, seatId, unitPrice)` | `sequence-s05.mmd` |
| Перевірка бронювання | `validatePending(bookingId)` → `pendingConfirmed` | `sequence-s02/s04/s05.mmd` |
| Перевірка retry-вікна | `checkPaymentWindow(...)` → `paymentWindowResult` | `sequence-s05.mmd` |
| Запит зовнішньої оплати | `processPayment(bookingId, amount)` | `sequence-s02/s04/s05.mmd` |
| Результат оплати | `paymentConfirmed` / `paymentRejected` | `sequence-s02/s04.mmd` |
| Успішний Payment | `createFinalPayment(...)` → `paymentCreated(...)` | `sequence-s02/s05.mmd` |
| Ticket | `issueTicket(...)` → `ticketIssued(...)` | `sequence-s02/s05.mmd` |
| Невдала оплата | `keepPendingStatus(...)` → `pendingPreserved` | `sequence-s02/s04.mmd` |
| Результат Customer | `paymentCompleted(...)`, `paymentFailed()`, `retryPaymentCompleted(...)`, `retryPaymentRejected(...)` | `sequence-s02/s04/s05.mmd` |

Нових повідомлень у цій пропозиції не потрібно. Єдина запропонована структурна відмінність — fork/join для двох уже наявних успішних дій замість їхнього послідовного показу в sequence.

### 10. Три розбіжності Lab1↔Lab2

| Розбіжність | Підтверджений факт | Як врахувати в Activity | Запропоноване рішення, не підтверджена вимога |
|---|---|---|---|
| Ціна `Booking` | Lab2 вимагає зафіксовану ціну, але Lab1 не має відповідного атрибута в `Booking` | Передавати `amount` і `unitPrice` як дані повідомлень, як у Lab3; не називати `fixedPrice` атрибутом ER | У тексті діаграми позначити джерело ціни як відкриту модельну прогалину; не додавати поле без окремого рішення |
| `Booking–Seat` для Pending | Lab2 вимагає утримувати місце до оплати, але Lab1 не моделює цей зв'язок до `Ticket` | Використовувати `seatId` у payload `payBooking`/`issueTicket`, як у Lab3; не створювати нову сутність/зв'язок у діаграмі | Позначити, що Activity показує поведінку, але не вирішує структуру зберігання Pending-місця |
| `Event+Seat` uniqueness | Правило є у специфікації, але механізм забезпечення відсутній у ER-моделі | Не називати перевірку database constraint; за потреби показати лише як передумову «вибране місце є вільним» із посиланням на правило | Окремо вирішити, чи потрібне структурне обмеження; у Lab4 не вигадувати його реалізацію |

Таким чином, підтверджена поведінка зберігається, а три прогалини не маскуються додаванням непогоджених полів, зв'язків чи технічних гарантій.
