# AI-трасування: створення й аудит Activity-діаграми UC-03

## Повний вхідний промпт

На основі текстової структури створити Activity-діаграму Mermaid flowchart для `UC-03 — Оплата бронювання`. Звірити її з Lab1, Lab2 і Lab3, не додавати нових вимог і нічого не вигадувати. `spec.md` і `DEFENSE.md` не створювати.

## Повна відповідь

Створено:

- модель: `Lab4/model/activity-uc03.mmd`;
- render: `Lab4/model/activity-uc03.svg`.

Mermaid CLI використано для генерації SVG. Після рендеру перевірено відсутність старих/невизначених посилань у Mermaid-файлі. `spec.md` і `DEFENSE.md` не створювалися.

## Структура діаграми

- Swimlanes залишено тільки для `Customer`, `PaymentController`, `Booking`, `Payment Service`.
- `Payment` і `Ticket` показані як дії `Create final Payment` та `Issue Ticket`.
- На початку є decision `Вибір типу оплати` з гілками `Initial payment` і `Retry payment`.
- Перевірка `Booking має статус Pending і його вік < 15 хвилин?` виконується тільки в retry-гілці.
- Після `processPayment(bookingId, amount)` `Payment Service` повертає до `PaymentController` `paymentConfirmed`, `paymentRejected` або відсутність відповіді.
- `paymentConfirmed` веде до `fork/join` із паралельними діями створення `Payment` і видачі `Ticket`.
- `paymentRejected` веде до `keepPendingStatus`, `pendingPreserved`, `paymentFailed()` і `End`.
- Відсутність відповіді показана як запропонована технічна поведінка для повноти процесу: `keep booking pending` → `Payment` і `Ticket` не створюються → `payment status unresolved` → `End`. У Lab2 така ситуація не визначена.

## Звірка з Lab1

- Використані domain objects і зв'язки не розширюють ER-модель.
- `Payment` створюється тільки після успішної оплати, що відповідає семантиці фінального успішного платежу.
- `Ticket` створюється для `Booking` і використовує `seatId` у payload повідомлення.
- `amount`, `seatId`, `unitPrice` показані як дані повідомлень, а не як нові атрибути ER.
- Не додано `fixedPrice` до `Booking`, `Booking–Seat` зв'язок або database constraint `Event+Seat`.

## Звірка з Lab2

- Процес деталізує `UC-03`, actor — `Customer`.
- `Payment Service` не зроблено actor; він є технічним учасником, який повертає результат.
- Після `paymentRejected` `Booking` залишається `Pending`.
- `Payment` і `Ticket` створюються тільки після успішної оплати.
- Повторна оплата проходить лише для `Pending Booking` до завершення 15 хвилин.
- Автоматичне скасування після 15 хвилин не включено до retry-процесу; retry завершується `retryPaymentRejected(timeoutExpired)`.
- Технічна поведінка без відповіді явно позначена як запропонована, оскільки Lab2 її не визначає.

## Звірка з Lab3

- `Initial payment` відповідає `S-02`: `payBooking`, `validatePending`, `processPayment`, `paymentConfirmed`/`paymentRejected`, створення `Payment` і `Ticket`, результат Customer.
- `paymentRejected` відповідає `S-04`: `keepPendingStatus`, `pendingPreserved`, `paymentFailed`, відсутність `Payment` і `Ticket`.
- `Retry payment` відповідає `S-05`: `retryPayment`, `validatePending`, `checkPaymentWindow`, `paymentWindowResult`, перевірка 15 хвилин, `retryPaymentCompleted` або `retryPaymentRejected`.
- Напрям відповідей змодельовано явно: `Payment Service → PaymentController: paymentConfirmed/paymentRejected/відповідь не отримана`.
- `fork/join` є структурним рішенням Lab4 для вимоги про паралельну гілку. Це не нова вимога; у sequence Lab3 ті самі дії були показані послідовно.

## Результат аудиту

Діаграма містить початок і кінці всіх гілок, `if/else` для результату платежу, retry-only перевірку 15 хвилин, повідомлення між учасниками, реакцію на відповідь і запропоновану технічну гілку без відповіді. Нові бізнес-вимоги, ER-поля та сутності не додавалися.
