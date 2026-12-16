# AI-трасування: семантичне очищення Use Case діаграми

## Вхідний промпт

Онови PlantUML у usecase.puml: Перепиши застосувавши семантично чисту Use Case модель:
   - Залиш межі системи rectangle "Система бронювання квитків" as TicketSystem та стилізацію skinparam linetype ortho.
   - Залиш узагальнення акторів User <|-- Customer.
   - Залиш зв'язки акторів із прецедентами:
User -right-> UC01
Customer -right-> UC02
Customer -right-> UC03
Customer -right-> UC04
   - ВИДАЛИ всі помилкові sequence-зв'язки <<include>> між прецедентами (UC02..>UC01, UC03..>UC02, UC03..>UC04, UC05..>UC02).
   - ДОДАЙ правильне умовне розширення:
     UC04 ..> UC03 : <<extend>> (Отримання квитка розширює Оплату за умови успішного платежу).
   - Додай примітку для UC04:
     note right of UC04: Умова розширення:\nоплату успішно підтверджено
   - Додай примітку для UC05:
     note right of UC05: Умова:\nбронювання не оплачено\nпротягом 15 хвилин
Зафіксуй оновлення у журналі ai

## Повна відповідь

Оновлено PlantUML-діаграму [`Lab2/model/usecase.puml`](/home/kirill/Projects/University/software_engineering_components/Lab2/model/usecase.puml):

- збережено межу системи `rectangle "Система бронювання квитків" as TicketSystem` і `skinparam linetype ortho`;
- збережено узагальнення `User <|-- Customer` та всі задані зв’язки акторів із прецедентами;
- видалено всі помилкові міжпрецедентні `include`-зв’язки;
- додано умовний зв’язок `UC04 ..> UC03 : <<extend>>` для видачі квитка після успішного підтвердження оплати;
- додано примітки-умови для `UC04` і `UC05`.

Роботу зафіксовано в [`Lab2/ai/10-clean-usecase-semantics.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/10-clean-usecase-semantics.md), а реєстр оновлено в [`Lab2/ai/README.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/README.md).

Git commit і push не виконувалися.
