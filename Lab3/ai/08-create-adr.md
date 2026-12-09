# AI-трасування: створення ADR для учасників sequence-діаграм

## Повний вхідний промпт

Створи ADR\
Опиши рішення для діаграм:\
PaymentController як application participant\
Payment Service як технічний participant, а не actor\
Booking, Payment і Ticket як об’єкти предметної області\
Event і Seat не показуються окремими lifeline у спрощених діаграмах.\
\
Додай розділи:\
Контекст\
Рішення\
Розглянуті альтернативи\
Наслідки\
Перевірка\
\
Спирайся на Lab1, Lab2, діаграмиБ дод. Не вигадуй вимог. Зазнач, що ADR не змінює Lab1 і Lab2, а PaymentController є технічним рішенням для Lab3.\
\
Онови тільки цей ADR і ЩІ журнал Інші файли не змінюй.

## Повна відповідь

Створено `Lab3/adr/001-sequence-participants.md` за структурою MADR/DoD із розділами `Контекст`, `Рішення`, `Розглянуті альтернативи`, `Наслідки` та `Перевірка`.

В ADR зафіксовано `PaymentController` як application participant і технічне рішення Lab3, `Payment Service` як технічний participant, а `Booking`, `Payment` і `Ticket` як domain objects. Пояснено, чому `Event` і `Seat` не показуються окремими lifeline у спрощених діаграмах.

Описано альтернативи та наслідки рішення, перевірено відповідність Lab1 ER-моделі, Lab2 actor/UC/Gherkin і актуальним sequence-діаграмам. Зазначено, що ADR не змінює Lab1 і Lab2 та не додає нових вимог, полів або зв’язків.

Інші файли не змінювалися. Git commit і push не виконувалися.
