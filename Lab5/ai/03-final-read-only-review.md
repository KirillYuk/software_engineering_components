# AI-трасування: фінальне рев’ю Lab5

## Вхідний промпт

Проведи фінальне read-only рев’ю 5 лаби перед здачею. звірся зі спекою дефенсом завданням ДоД та минулими лабами\
\
Перевір посилання, відповідність компонентів та інтерфейсів,\
а також чи коректно позначені відкриті розбіжності з ЛР1-4.\
Окремо назви суттєві проблеми й дрібні правки. Для кожної\
вкажи файл і рядок, якщо можливо.\
\
Запиши повний промпт і відповідь у ШІ журнал Решту файлів залиш як є.\
Комітів не роби.

## Проміжне повідомлення

Перевірю комплект Lab5 за завданням і DoD, звірю посилання в `DEFENSE.md` та перевірю, чи точно описані відкриті розбіжності з Lab1–Lab4. Результат запишу в журнал ШІ.

## Повна відповідь

**Компонентна діаграма готова. Перед здачею варто уточнити статуси аудиту в `DEFENSE.md` і додати докази виправлень за DoD.** У PlantUML є всі 8 внутрішніх компонентів і зовнішній `Payment Service`. Усі 8 зв’язків із постачальниками та 13 залежностей споживачів збігаються з таблицею специфікації. `Web UI` звертається лише до `Backend API`, а `Database` використовує лише `Data Access`. Повторний рендер дав SVG, ідентичний збереженому. Усі три відносні посилання з `DEFENSE.md` ведуть до наявних файлів. [Діаграма](/home/kirill/Projects/University/software_engineering_components/Lab5/model/components.puml:15) · [Таблиця інтерфейсів](/home/kirill/Projects/University/software_engineering_components/Lab5/spec.md:28)

### Суттєві проблеми

1. **У захисті частково простежується, що виправлено і чим це підтверджено.** Коміт `2d812be` існує й справді звузив критерій 7 до повторної оплати, як у FR-09 Lab2 і моделях Lab3–Lab4. У захисті наведено хеш звичайним текстом. Для критерію 8 той самий коміт підтверджує уточнення серверного джерела даних, але відповідні моделі Lab3–Lab4 залишилися без синхронізації. Крім того, захист каже, що клієнт передає `bookingId`, тоді як критерій 8 визначає лише внутрішнє отримання даних за `bookingId` і залишає склад клієнтського запиту неявним. **Перед здачею:** явно позначити «виправлено в Lab5», «відкрито між моделями» й «успадковано», додати клікабельне посилання на коміт і прив’язати кожен пункт до конкретного критерію, запису ШІ та фактичного відгуку студента. DoD просить три виправлення. Наявні матеріали підтверджують уточнення критеріїв і фіксацію відкритих розбіжностей. [DEFENSE.md](/home/kirill/Projects/University/software_engineering_components/Lab5/DEFENSE.md:7) · [Критерії 7–8](/home/kirill/Projects/University/software_engineering_components/Lab5/spec.md:49) · [DoD](/home/kirill/Projects/University/software_engineering_components/DEFINITION-OF-DONE.md:13)
2. **Перелік відкритих обмежень у захисті неповний.** Ціна, місце до оплати й мінімум один `Ticket` позначені правильно. Це видно в `lab1:Lab1/model/er.mmd:36` і `:63` у зіставленні з FR-01/04/05 та S-01/S-04 Lab2. Окремо від них у `lab2:Lab2/DEFENSE.md:15` зафіксовано відсутність механізму унікальності `Event + Seat`. Ця прогалина є в аудиті Lab5, але з тексту захисту її статус не видно. **Перед здачею:** додати коротку згадку або точне посилання на пункт аудиту як на відкрите обмеження попередньої моделі. [DEFENSE.md](/home/kirill/Projects/University/software_engineering_components/Lab5/DEFENSE.md:12) · [Успадковані прогалини в аудиті](/home/kirill/Projects/University/software_engineering_components/Lab5/ai/02-audit-component-diagram.md:57)

Порядок створення `Payment` і `Ticket` відрізняється в попередніх моделях. Lab3 S-02/S-05 показує послідовність, а `lab4:Lab4/model/activity-uc03.mmd:78` — паралельні дії. Критерій 9 Lab5 задає спільну умову успіху після обох дій, тож компонентна схема узгоджується з обома варіантами. Відсутність відповіді шлюзу в Lab4 позначена як запропонована поведінка. Обидва нюанси в аудиті класифіковано коректно. [Критерій 9](/home/kirill/Projects/University/software_engineering_components/Lab5/spec.md:51) · [Аудит](/home/kirill/Projects/University/software_engineering_components/Lab5/ai/02-audit-component-diagram.md:61)

### Дрібні правки

- У критерії 8 в `IBookingServiсe` стоїть кирилична `с` (U+0441). У таблиці й діаграмі використано латинське `IBookingService`. У сусідніх критеріях варто виправити «підтввердження», «Data Acses», «обоїх» і «силка». [spec.md](/home/kirill/Projects/University/software_engineering_components/Lab5/spec.md:50)
- Посилання журналу `00`–`02` з абсолютними шляхами `/home/kirill/…` працюють у цій копії. Для перегляду з іншої машини або на GitHub варто додати відносні посилання в реєстрі чи примітках поряд з історичними відповідями. Посилання захисту на аудит можна уточнити приміткою, що його висновок про таймаут стосувався попередньої редакції специфікації. [Історичний висновок](/home/kirill/Projects/University/software_engineering_components/Lab5/ai/02-audit-component-diagram.md:53) · [Посилання із захисту](/home/kirill/Projects/University/software_engineering_components/Lab5/DEFENSE.md:14)
- У захисті варто виправити «діараму», «бізне операції», «Data Accses» і «хто перевіряю». У ADR варто однаково писати `Web UI` та виправити «достатьно». ADR містить контекст, рішення, альтернативу та наслідки, які узгоджуються зі специфікацією. [DEFENSE.md](/home/kirill/Projects/University/software_engineering_components/Lab5/DEFENSE.md:5) · [Перевірка в захисті](/home/kirill/Projects/University/software_engineering_components/Lab5/DEFENSE.md:21) · [ADR](/home/kirill/Projects/University/software_engineering_components/Lab5/adr/001-component-architecture.md:13)

Усі типи артефактів із DoD присутні, а критерії, PlantUML, SVG, ADR і захист є в історії Git. Ліміт однієї сторінки для `spec.md` і `DEFENSE.md` залежить від оформлення. Його не перевіряв у друкованому вигляді. Повний промпт і відповідь додано до журналу ШІ. Змінено лише журнал. Комітів немає. [Запис рев’ю](/home/kirill/Projects/University/software_engineering_components/Lab5/ai/03-final-read-only-review.md)
