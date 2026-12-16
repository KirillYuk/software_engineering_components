# AI-трасування: уточнення FR-05 і передумов успішної оплати

## Вхідний промпт

Виправ тільки дві проблеми
У FR-05 уточни, що система утримує вибрані місця, поки Booking має статус Pending і 15-хвилинний термін не завершився, а після завершення терміну звільняє їх разом зі скасуванням Booking не пізніше ніж через 1 хвилину.

У сценарії успішної оплати додай до передумов, що Booking пов’язаний із подією та вибраним місцем.
Перевір, щоб зміни не суперечили FR-06, критеріям приймання та сценарію таймауту.
Не змінюй Lab1.
Після роботи покажи змінені файли та коротко поясни виправлення. Створи новий запис ШІ журналі

## Повна відповідь

Виправлено лише дві зазначені проблеми:

- у [`Lab2/spec.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/spec.md) FR-05 уточнено: місця утримуються, поки `Booking` має статус `Pending` і 15-хвилинний термін не завершився; після завершення терміну місця звільняються разом зі скасуванням `Booking` не пізніше ніж через 1 хвилину;
- у [`Lab2/scenarios.feature`](/home/kirill/Projects/University/software_engineering_components/Lab2/scenarios.feature) до передумов успішної оплати додано зв’язок `Booking` із подією та вибраним місцем.

Перевірено узгодженість FR-05 з FR-06, критерієм приймання та сценарієм таймауту: усі вони описують однаковий 15-хвилинний термін і максимальну затримку скасування 1 хвилина. Lab1 не змінювалася.

Роботу зафіксовано в [`Lab2/ai/18-refine-pending-booking-condition.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/18-refine-pending-booking-condition.md), а реєстр оновлено в [`Lab2/ai/README.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/README.md).

Git commit і push не виконувалися.
