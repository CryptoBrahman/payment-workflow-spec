# Стани платежу та refund

Є два типи платежу, рішення R-14:

- **AUTH** - одноетапний. Провайдер списує кошти одразу після підтвердження.
- **PreAUTH** - двоетапний. Провайдер блокує кошти, а списує їх лише після підтвердження продавця.

**Дія та стан - різні речі.** Capture, reversal та refund - це дії. CAPTURED, REVERSED та REFUNDED - стани після них. RETURN_PENDING означає, що повернення вже почалось, але ще не підтверджене.

## 1. AUTH

```mermaid
stateDiagram-v2
  [*] --> CREATED
  CREATED --> PENDING_3DS: потрібен 3DS
  CREATED --> PROCESSING: 3DS не потрібен
  CREATED --> NOT_PAID: шлюз відхилив або збій
  PENDING_3DS --> PROCESSING: 3DS пройдено
  PENDING_3DS --> CANCELLED: покупець скасував
  PENDING_3DS --> EXPIRED: 15 хвилин минуло, оплати немає
  PROCESSING --> CAPTURED: кошти списано
  PROCESSING --> NOT_PAID: відмова або збій
  PROCESSING --> MANUAL_REVIEW: статус невідомий
  state "Не оплачено" as NOT_PAID {
    REJECTED
    DECLINED
    FAILED
  }
  CANCELLED --> RETURN_PENDING: пізній вебхук про успіх
  EXPIRED --> RETURN_PENDING: пізній вебхук про успіх
  CAPTURED --> COMPLETED: зараховано продавцю
  CAPTURED --> RETURN_PENDING: зарахування остаточно не вдалося
  CAPTURED --> MANUAL_REVIEW: результат зарахування невідомий
  RETURN_PENDING --> REFUNDED: refund пройшов
  RETURN_PENDING --> MANUAL_REVIEW: refund не пройшов
  COMPLETED --> REFUNDED: повернуто всю списану суму
  MANUAL_REVIEW --> CAPTURED: оплату підтверджено
  MANUAL_REVIEW --> NOT_PAID: оплати немає
  MANUAL_REVIEW --> COMPLETED: зарахування підтверджено
  MANUAL_REVIEW --> REFUNDED: кошти повернуто
```

## 2. PreAUTH

```mermaid
stateDiagram-v2
  [*] --> CREATED
  CREATED --> PENDING_3DS: потрібен 3DS
  CREATED --> PROCESSING: 3DS не потрібен
  CREATED --> NOT_PAID: шлюз відхилив або збій
  PENDING_3DS --> PROCESSING: 3DS пройдено
  PENDING_3DS --> CANCELLED: покупець скасував
  PENDING_3DS --> EXPIRED: 15 хвилин минуло, оплати немає
  PROCESSING --> AUTHORIZED: кошти заблоковано
  PROCESSING --> NOT_PAID: відмова або збій
  PROCESSING --> MANUAL_REVIEW: статус невідомий
  state "Не оплачено" as NOT_PAID {
    REJECTED
    DECLINED
    FAILED
  }
  CANCELLED --> RETURN_PENDING: пізній вебхук про успіх
  EXPIRED --> RETURN_PENDING: пізній вебхук про успіх
  AUTHORIZED --> CAPTURED: провайдер підтвердив списання
  AUTHORIZED --> RETURN_PENDING: продавець скасував або строк минув
  CAPTURED --> COMPLETED: зараховано продавцю
  CAPTURED --> RETURN_PENDING: зарахування остаточно не вдалося
  CAPTURED --> MANUAL_REVIEW: результат зарахування невідомий
  RETURN_PENDING --> REVERSED: холд знято
  RETURN_PENDING --> REFUNDED: списані кошти повернуто
  RETURN_PENDING --> MANUAL_REVIEW: повернення не пройшло
  COMPLETED --> REFUNDED: повернуто всю списану суму
  MANUAL_REVIEW --> AUTHORIZED: холд підтверджено
  MANUAL_REVIEW --> NOT_PAID: оплати немає
  MANUAL_REVIEW --> REVERSED: холд знято
  MANUAL_REVIEW --> COMPLETED: зарахування підтверджено
  MANUAL_REVIEW --> REFUNDED: кошти повернуто
```

## 3. Refund на запит

Це стани окремого refund, а не платежу. Джерело: R-22 та R-22.1.

**Коли потрібне схвалення:** сума refund вища за поріг, який задано для продавця. Приклад: поріг 10 000, refund на 3 000 іде одразу в банк, refund на 15 000 спершу перевіряє payment manager.

```mermaid
stateDiagram-v2
  state "PENDING" as R_PENDING
  state "MANUAL_REVIEW" as R_REVIEW
  state "SUCCEEDED" as R_OK
  state "FAILED" as R_FAILED
  state "REJECTED" as R_REJECTED
  [*] --> R_PENDING: сума в межах порогу
  [*] --> R_REVIEW: сума вища за поріг
  R_REVIEW --> R_PENDING: payment manager схвалив
  R_REVIEW --> R_REJECTED: payment manager відхилив
  R_PENDING --> R_OK: банк підтвердив
  R_PENDING --> R_FAILED: банк остаточно відмовив
  R_OK --> [*]
  R_FAILED --> [*]
  R_REJECTED --> [*]
```

| Стан refund | Що далі | Що із зарезервованою сумою |
|---|---|---|
| MANUAL_REVIEW | PENDING або REJECTED | Зарезервована, щоб продавець не створив дубль |
| PENDING | SUCCEEDED або FAILED | Зарезервована до остаточної відповіді банку |
| SUCCEEDED | Кінцевий | Додається до `refundedAmount` |
| FAILED | Кінцевий | Резерв знято, продавець може спробувати ще раз |
| REJECTED | Кінцевий | Резерв знято |

Немає відповіді від банку - це ще не FAILED. Refund лишається в PENDING, процес питає статус, резерв не знімаємо.

## Що означає кожен стан платежу

| Стан | Значення | Де кошти покупця | Тип |
|---|---|---|---|
| CREATED | Платіж створено | У покупця | Обидва |
| PENDING_3DS | Чекаємо на 3DS | У покупця | Обидва |
| PROCESSING | Провайдер обробляє запит | Ще невідомо | Обидва |
| AUTHORIZED | Кошти заблоковано, чекаємо рішення продавця. Інші назви: HOLD, REQUIRES_CAPTURE | Заблоковані | PreAUTH |
| CAPTURED | Кошти списано | Списані, ще не зараховані | Обидва |
| COMPLETED | Продавець отримав кошти | Зараховані | Обидва |
| REJECTED | Відхилив платіжний шлюз або антифрод | У покупця | Обидва |
| DECLINED | Відмовив банк покупця | У покупця | Обидва |
| FAILED | Технічний збій, провайдер підтвердив, що оплати немає | У покупця | Обидва |
| CANCELLED | Покупець скасував оплату | У покупця | Обидва |
| EXPIRED | Покупець не пройшов 3DS вчасно | У покупця | Обидва |
| RETURN_PENDING | Повернення почалось: refund або reversal | Списані або заблоковані | Обидва |
| REVERSED | Холд знято до списання | Розблоковані | PreAUTH |
| REFUNDED | Повернуто після списання | Повернуті | Обидва |
| MANUAL_REVIEW | Рішення ухвалює payment manager | Треба з'ясувати | Обидва |

## Правила

- Невідомий статус провайдера не вважаємо відмовою. Платіж іде в MANUAL_REVIEW, його перевіряє payment manager.
- FAILED ставимо лише тоді, коли провайдер підтвердив, що оплати немає. До цього платіж лишається в PROCESSING.
- Старий вебхук не змінює новіший стан. Наприклад, PENDING_3DS після CAPTURED ігноруємо.
- До списання діє reversal, після списання - refund.
- CAPTURED ставимо лише після підтвердження провайдера. Якщо провайдер відмовив у списанні, PreAUTH лишається AUTHORIZED, а продавець отримує сповіщення, R-30.
- Команди одного платежу процес обробляє по одній, R-29.
- Частковий reversal лишає AUTHORIZED, але зменшує суму холду. Частковий refund лишає COMPLETED, але збільшує `refundedAmount`.
- Джерела: час 3DS - R-01, зарахування - R-02, пізній вебхук - R-03.1 та R-19, refund - R-09, R-10 та R-22, типи платежу - R-14, дії продавця - R-15, строк холду - R-16, назви станів - R-20, відмови - R-21.
