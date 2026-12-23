# Порядок дій

**Процес платежу** - це все, що відбувається з одним платежем від "Оплатити" до фінального статусу. Його ведуть Temporal Server та Payment Worker разом. Окремо їх показано в [components.md](components.md).

**Повідомлення процесу** - новина для процесу, який уже триває та чогось чекає. У Temporal це називається Signal.

## 1. Успішна оплата

Крок 12 є лише в PreAUTH. В AUTH провайдер списує кошти сам, тому після кроку 11 одразу настає крок 13.

```mermaid
sequenceDiagram
  participant FE as Сторінка оплати
  participant API as Payments API
  participant DB as База
  participant W as Процес платежу
  participant P as Провайдер
  participant WH as Webhook Service
  participant L as Зарахування
  participant N as Сповіщення
  FE->>API: (1) Оплатити
  API->>W: (2) Запустити процес платежу
  W->>P: (3) Створити платіж
  P-->>W: (4) Посилання на 3DS
  W->>DB: (5) Зберегти посилання на 3DS
  loop Кожні 2 секунди
    FE->>API: (6) Який статус?
    API->>DB: (7) Взяти посилання на 3DS
  end
  API-->>FE: (8) Посилання на 3DS
  FE->>P: (9) Пройти 3DS
  P->>WH: (10) Вебхук: підтверджено
  WH->>W: (11) Повідомлення процесу: підтверджено
  opt Лише PreAUTH, після підтвердження продавця
    W->>P: (12) Списати кошти
  end
  W->>L: (13) Зарахувати продавцю
  W->>DB: (14) Записати COMPLETED
  W->>N: (15) Сповістити продавця
  loop Кожні 2 секунди
    FE->>API: (16) Який статус?
    API->>DB: (17) Взяти статус
  end
  API-->>FE: (18) Оплачено
```

Посилання на 3DS іде через базу: кроки 4, 5, 7 та 8. Temporal та Payments API не передають його напряму, рішення R-04.

Між кроками 10 та 11 Webhook Service перевіряє підпис, зберігає подію та лише потім відповідає провайдеру, R-27.

У PreAUTH сторінка перестає питати статус, коли бачить AUTHORIZED, R-35.

Worker записує в базу кожну зміну статусу. На схемі показано лише записи, які потрібні сторінці.

## 2. PreAUTH: рішення продавця

Рішення R-14, R-15 та R-16. Сценарій починається після кроку 11, коли кошти вже заблоковано.

```mermaid
sequenceDiagram
  participant M as Продавець
  participant API as Payments API
  participant W as Процес платежу
  participant P as Провайдер
  participant DB as База
  participant N as Сповіщення
  W->>DB: Записати AUTHORIZED
  W->>N: Сповістити продавця: кошти заблоковано
  alt Продавець підтвердив, повністю або частково
    M->>API: POST /payments/{id}/capture
    API->>W: Списати, дочекатися перевірки залишку холду
    W->>P: (12) Списати кошти
    P-->>W: Списання підтверджено
    W->>DB: CAPTURED
    opt Списано частину, провайдер не знімає решту сам
      W->>P: Reversal на решту холду
    end
    Note over W: Далі крок 13
  else Продавець скасував, повністю або частково
    M->>API: POST /payments/{id}/reversal
    API->>W: Скасувати, дочекатися перевірки залишку холду
    W->>P: Reversal
    P-->>W: Холд знято
    W->>DB: REVERSED, якщо скасовано всю суму
  else Продавець не відповідає
    W->>N: Строк нагадування: нагадати продавцю
    W->>P: Строк холду минає: reversal
    W->>DB: REVERSED
  end
```

Процес обробляє команди по одній. Якщо залишку холду не вистачає, продавець отримує 422, R-29. Якщо провайдер відмовив у списанні, платіж лишається AUTHORIZED, R-30.

Строки задаємо для кожного провайдера окремо. Типово: нагадати на 5-й день, зняти холд на 6-й. Процес може чекати кілька днів, стан та таймери тримає Temporal.

## 3. Вебхук не прийшов

Рішення R-01 та R-06. Сценарій починається після кроку 9.

```mermaid
sequenceDiagram
  participant FE as Сторінка оплати
  participant API as Payments API
  participant W as Процес платежу
  participant P as Провайдер
  FE->>API: Покупець повернувся з 3DS
  API->>W: Повідомлення процесу: перевірити зараз
  W->>P: Який статус платежу?
  alt Підтверджено
    P-->>W: Успіх
    Note over W: AUTH: далі крок 13. PreAUTH: сценарій 2
  else Відмова або збій
    P-->>W: Код відмови
    Note over W: REJECTED, DECLINED або FAILED
  else Покупець скасував
    P-->>W: Скасовано
    Note over W: Статус CANCELLED
  else Статус невідомий
    P-->>W: Незнайомий код
    Note over W: MANUAL_REVIEW, дивиться payment manager
  else Ще обробляється
    P-->>W: В обробці
    Note over W: Чекаємо вебхук або кінець 15 хвилин
    W->>P: Після таймера: який статус?
    Note over W: Оплати немає, статус EXPIRED
  end
```

Якщо покупець закрив вкладку, повернення не буде. Тоді спрацює вебхук або таймер.

## 4. Успішний вебхук прийшов після EXPIRED або CANCELLED

Рішення R-03, R-03.1 та R-19. Після EXPIRED або CANCELLED процес платежу лишається відкритим ще 24 години, тому може прийняти повідомлення.

```mermaid
sequenceDiagram
  participant P as Провайдер
  participant WH as Webhook Service
  participant W as Процес платежу
  participant DB as База
  participant PM as Payment manager
  P->>WH: Вебхук: успіх
  WH->>WH: Перевірити підпис, зберегти подію
  WH-->>P: Відповідь у форматі провайдера
  WH->>W: Повідомлення процесу: успіх
  W->>DB: RETURN_PENDING
  alt AUTH, кошти вже списано
    W->>P: Refund
    W->>DB: REFUNDED
  else PreAUTH, кошти заблоковано
    W->>P: Reversal
    W->>DB: REVERSED
  else Повернення не пройшло
    W->>DB: MANUAL_REVIEW
    W->>PM: Передати на перевірку
  end
```

## 5. Refund на запит

Рішення R-08, R-09, R-22 та R-22.1.

```mermaid
sequenceDiagram
  participant B as Продавець
  participant API as Payments API
  participant W as Процес refund
  participant DB as База
  participant PM as Payment manager
  participant P as Провайдер
  B->>API: POST /refunds, Idempotency-Key
  API->>W: Запустити refund та дочекатися перевірки
  W->>DB: Перевірити статус платежу, зарезервувати суму
  alt Не можна повернути
    W-->>API: Відмова та причина
    API-->>B: 422, код помилки
  else Можна
    W-->>API: Прийнято
    API-->>B: 201, PENDING або MANUAL_REVIEW
    opt Сума вища за поріг продавця
      W->>PM: Передати на перевірку
      PM->>W: Рішення
      break Відхилено, процес завершено
        W->>DB: REJECTED, резерв знято
      end
    end
    W->>P: Повернути кошти
    alt Банк підтвердив
      P-->>W: Успіх
      W->>DB: SUCCEEDED
    else Банк остаточно відмовив
      P-->>W: Відмова
      W->>DB: FAILED, резерв знято
    else Немає відповіді
      Note over W,P: PENDING, питаємо статус, резерв лишається
    end
  end
```

Суму резервує процес refund, а не API. Тому два одночасні запити не повернуть більше, ніж сплачено.
