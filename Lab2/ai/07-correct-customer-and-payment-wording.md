# AI-трасування: уточнення Customer і правила успішного платежу

## Вхідний промпт

Виконай виправлення spec.md:\
У розділі "Актори та їхні цілі": Уточни опис Customer: заміни "фінансовими та юридичними діями" на "персональними та фінансовими діями\
У розділі "Основні бізнес-правила" та "Критерії приймання":

- У бізнес-правилі номер 6 заміни "від Payment Service" на "і фіксації успішного платежу (Payment)"
- У відповідному критерії приймання зроби аналогічну заміну.

Зафіксуй роботу у журналі ai

## Повна відповідь

Виправлено [`Lab2/spec.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/spec.md):

- в описі `Customer` замінено «фінансовими та юридичними діями» на «персональними та фінансовими діями»;
- у бізнес-правилі №6 уточнено, що квиток видається після успішного підтвердження платежу і фіксації успішного платежу `(Payment)`;
- аналогічно оновлено відповідний критерій приймання.

Роботу зафіксовано в [`Lab2/ai/07-correct-customer-and-payment-wording.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/07-correct-customer-and-payment-wording.md), а реєстр оновлено в [`Lab2/ai/README.md`](/home/kirill/Projects/University/software_engineering_components/Lab2/ai/README.md).

Git commit і push не виконувалися.
