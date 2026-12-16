# UC-03 — Оплата бронювання: sequence-діаграми

Цей артефакт містить три окремі Mermaid sequence-діаграми для сценаріїв `S-02`, `S-04` і `S-05`.

SVG-render можна повторити через Mermaid CLI:

```bash
npx --yes @mermaid-js/mermaid-cli -i Lab3/model/sequence-s02.mmd -o Lab3/model/sequence-s02.svg
npx --yes @mermaid-js/mermaid-cli -i Lab3/model/sequence-s04.mmd -o Lab3/model/sequence-s04.svg
npx --yes @mermaid-js/mermaid-cli -i Lab3/model/sequence-s05.mmd -o Lab3/model/sequence-s05.svg
```

`PaymentController` — application participant, який координує процес оплати. Він не є actor і не є сутністю ER-моделі. `Payment Service` показано як технічний participant, а не як actor.

Клієнт надсилає лише `bookingId`. Контролер отримує `fixedPrice` і `seatId` з бронювання перед викликом шлюзу. Ціна шлюзу й квитка відповідає `fixedPrice`. Механізм унікальності `Event+Seat` залишається відкритим.

## S-02 — успішна оплата

Діаграма: [`sequence-s02.mmd`](sequence-s02.mmd)

Render: [`sequence-s02.svg`](sequence-s02.svg)

Фрагмент `alt` показує дві вже наявні альтернативи результату платежу. У гілці `paymentConfirmed` створюються фінальні `Payment` і `Ticket`. У гілці `paymentRejected` коротко показано збереження `Pending` і відсутність створення `Payment` та `Ticket`; повна деталізація цієї поведінки наведена в `S-04`.

Покриття Gherkin `S-02`:

- `Customer` має `Pending Booking`;
- клієнт передає `bookingId`, а контролер отримує ціну й місце з бронювання;
- успішне підтвердження платежу;
- створення фінального `Payment`;
- видача `Ticket` для `Booking` і `Seat`;
- передавання `unitPrice` як даних повідомлення.

Виконані вимоги: `FR-02`, `FR-03`, бізнес-правила 2, 3 і 9.


## S-04 — відхилена оплата

Діаграма: [`sequence-s04.mmd`](sequence-s04.mmd)

Render: [`sequence-s04.svg`](sequence-s04.svg)

Фрагмент `alt` показує два результати. Після відхилення `Booking` залишається `Pending` без `Payment` і `Ticket`. Успішна альтернатива посилається на повний потік `S-02`.

Покриття Gherkin `S-04`:

- оплата виконується для `Pending Booking`;
- `Payment Service` повертає `paymentRejected`;
- `Booking` залишається `Pending`;
- `Payment` для невдалої спроби не створюється;
- `Ticket` не видається.

Виконані вимоги: `FR-07`, `FR-08`, бізнес-правила 7 і 9.


## S-05 — повторна успішна оплата

Діаграма: [`sequence-s05.mmd`](sequence-s05.mmd)

Render: [`sequence-s05.svg`](sequence-s05.svg)

Фрагмент `alt` визначає результат за return-повідомленням `paymentWindowResult`. Якщо `Booking is Pending and age is less than 15 minutes`, виконується повторна оплата, створюються `Payment` і `Ticket`. Якщо `timeout expired`, повторна оплата відхиляється; автоматичне скасування Booking не додається, бо воно належить до `S-03`. Попереднє відхилення є передумовою, а не окремим записом `Payment`.

Покриття Gherkin `S-05`:

- `Booking` має статус `Pending`;
- попередня відмова платежу враховується як передумова;
- перевіряється вік бронювання менше 15 хвилин;
- Customer повторно ініціює оплату;
- після успіху створюються фінальний `Payment` і `Ticket`;
- `Ticket` отримує `seatId` і `unitPrice` як дані повідомлення.

Виконані вимоги: `FR-09`, `FR-02`, `FR-03`, бізнес-правила 7, 8 і 9; `UC-05` є розширенням `UC-03`.
