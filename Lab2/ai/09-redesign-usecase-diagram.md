# AI-трасування: перероблення Use Case діаграми

## Вхідний промпт

погана діаграма
перепиши діаграму usecase.puml:

додай межі системи (rectangle "Система бронювання квитків"), стилізацію skinparam та вирівнювання напрямку зв'язків між прецедентами, щоб діаграма була чистою та не мала перехрещених ліній.

Зафіксуй оновлення у журналі ai

## Повна відповідь

Переписано PlantUML-діаграму [`Lab2/model/usecase.puml`](/home/kirill/Projects/University/software_engineering_components/Lab2/model/usecase.puml):

- додано явну межу системи `rectangle "Система бронювання квитків"`;
- додано стилізацію `skinparam`, зокрема ортогональний тип ліній `linetype ortho`;
- вирівняно основний напрямок Use Cases зліва направо та розміщено `UC-05` під `UC-02`;
- збережено акторів, узагальнення, п’ять Use Cases і міжпрецедентні зв’язки `include`/`extend`;
- додано приховані напрямні зв’язки для стабільного розташування елементів і зменшення перетинів.

Локальний PlantUML CLI недоступний, тому виконано перевірку структури вихідного `.puml`-файлу без рендерингу.

Роботу зафіксовано в [`Lab2/ai/09-redesign-usecase-diagram.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/09-redesign-usecase-diagram.md), а реєстр оновлено в [`Lab2/ai/README.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/README.md).

Git commit і push не виконувалися.
