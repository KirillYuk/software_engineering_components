# Lab4 - Activity Diagram

## Процес

UC-03 "Оплат бронювання"

Процес описує оплату бронювання: звичайну оплату, повторну оплату після відхилення, успішний і невдалий результат
Обрана форма - Activity Diagram Mermaind flowchart, тому що процес має послідовні дії, умовні переходи та паралельне виконання.

## Учасники

- Customer - ініціює оплату й отримує результат
- PaymentController - координує процес
- Booking - перевіряє стан бронювання та часові обмеження
- Payment Service - обробляє платіж

Payment та Ticket показані я дії створення а не як окремі учасники

## Основний процес

1. Початок процесу
2. Вибір типу оплати: initial або retry
3. Customer надсилає `payBooking()` або `retryPayment()`
4. PaymentController перевіряє, що Booking має статус Pending
5. Для retry додатково перевіряється, що вік бронювання менший за 15 хвилин
6. PaymentController надсилає Payment Service повідомлення `processPayment()`
7. Payment Service повертає `paymentConfirmed` або `paymentRejected`
8. При успішній оплаті паралельно створюються Payment і Ticket
9. Після join Customer отримує повідомлення про успішну оплату
10. При відхиленні Booking залишається Pending, а Customer отримує повідомлення про помилку
11. Якщо відповіді Payment Service немає, Payment і Ticket не створюються, а результат позначається як unresolved

## Повідомлення та реакції

|Повідомлення|Відправник|Отримувач|Реакція|
|---|---|---|---|
|payBooking()|Customer|PaymentController|Початок initial payment|
|retryPayment()|Customer|PaymentController|Початок retry payment|
|validatePending()|PaymentController|Booking|Перевірка статусу Pending|
|checkPaymentWindow()|PaymentController|Booking|Перевірка обмеження 15 хвилин|
|processPayment()|PaymentController|Payment Service|Обробка платежу|
|paymentConfirmed|Payment Service|PaymentController|Створення Payment і Ticket|
|paymentRejected|Payment Service|PaymentController|Booking залишається Pending|
|paymentCompleted()|PaymentController|Customer|Повідомлення про успішну оплату|
|paymentFailed()|PaymentController|Customer|Повідомлення про відхилену оплату|

Якщо Payment Service не відповідає, Payment і Ticket не створюються, Booking залишається Pending, а результат позначається як `unresolved`. Це запропонована технічна поведінка, якої немає в Lab2.

## Аудит

- Усі переходи мають початок і завершення
- У діаграмі є if/else для результату платежу
- Є перевірка 15 хвилин для retry
- Є fork/join для паралельного створення Payment і Ticket
- Усі повідомлення мають визначених відправника й отримувача
- Для відсутності відповіді показано, що Payment і Ticket не створюються
- Повідомлення відповідають UC-03 і sequence-діаграмам Lab3


## Топ 3 розбіжності

1. У Booking ER-моделі Lab1 немає окремого атрибута зафіксованої ціни. `amount` і `unitPrice` використовуються лише як дані повідомлень
2. У Lab1 не змодельований зв’язок Booking-Seat до створення Ticket. `seatId` передається як payload
3. Правило унікальності Event+Seat є у вимогах, але не має окремого механізму в ER-моделі. У процесі використовується лише передумова вільного місця
