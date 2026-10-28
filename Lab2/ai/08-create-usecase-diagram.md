# AI-трасування: створення PlantUML Use Case діаграми

## Вхідний промпт

переходимо до створення PlantUML діаграми:

1. створи новий файл usecase.puml, використовуючи стандарний синтаксис PlantUML:

налаштуй напрямок зліва направо

додай 2 акторів: User і Customer

покажи успадкування акторів, додай 5 прецедентів з spec.md, додай звязки акторів з юзер кейсами і міжпрецендентні звязки



зафіксуй роботу в журнал ai

## Повна відповідь

Створено PlantUML-діаграму [`Lab2/model/usecase.puml`](/home/kirill/Projects/University/software_engineering_components/Lab2/model/usecase.puml):

- налаштовано напрямок діаграми зліва направо;
- додано акторів `User` і `Customer` та узагальнення `User <|-- Customer`;
- додано п’ять Use Cases `UC-01`–`UC-05` відповідно до `spec.md`;
- додано зв’язки акторів із прецедентами;
- додано міжпрецедентні зв’язки `include` та `extend`, зокрема таймаут 15 хвилин для автоматичного скасування бронювання.

Роботу зафіксовано в [`Lab2/ai/08-create-usecase-diagram.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/08-create-usecase-diagram.md), а реєстр оновлено в [`Lab2/ai/README.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/README.md).

Git commit і push не виконувалися.
