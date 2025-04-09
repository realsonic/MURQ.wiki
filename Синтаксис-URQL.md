На странице представлен формальный синтаксис URQL. Он находится в стадии разработки и будет дополняться.

> [!NOTE]
> Актуальная версия Markdown-файла с описанием синтаксиса находится в [репозитории](https://github.com/realsonic/MURQ/blob/645da037455c9cf5b75def53ef3bb135fb563804/Application/MURQ.URQL/docs/URQL%20Syntax.md). Но PlantUML-диаграммы там приведены в виде исходников, GitHub их пока не умеет рендерить.\
> Данная страница включает уже рендеры диаграмм, но обновляется значительно реже.

> [!TIP]
> Получить рендер PlantUML-диаграммы можно скопировав код диаграммы из блока и вставав на [онлайн-сервисе](https://www.plantuml.com/plantuml/).

# Синтаксическая диаграмма
![image](https://github.com/user-attachments/assets/36ee1df3-a4a0-4aa2-9912-187970e2cfd7)

## Адаптация рекурсий
### `statements`
![image](https://github.com/user-attachments/assets/38ba38a9-b5e7-4626-ae5f-0c6040733254)

# Токены
```mermaid
---
title: Токены URQL
---
classDiagram
    class Token {
        +string Lexeme
        +Location Location
    }
    <<abstract>> Token
    note for Token "Общий токен"

    Token <|-- Statement
    <<abstract>> Statement
    note for Statement "Общий токен инструкции"

    Statement <|-- Label
    class Label {
        +string Label
    }
    note for Label "Метка"

    Statement <|-- Print
    class Print {
        +string Text
        +bool IsNewLineAtEnd
    }
    note for Print "p/pln"

    Statement <|-- Button
    class Button {
        +string Label
        +string Caption
    }
    note for Button "Кнопка"
```

# Лексемы

| Токен | Значение | Лексема | Пример | Комментарий |
| --- | --- | --- | --- | --- |
| | Пробельные символы, не создают токена | пробел ` `, табуляция `\t`, новая строка `\n`, возврат каретки `\r` | ` \t \n ` | Не отображаемые символы табуляции, новой строки и возврата каретки показаны экранированными спецсимволами. |
| Label | Метка | `:` и любые символы до конца строки | `:Локация1` | Пока это простая версия выражения - текстом считается всё до новой строки или конца файла - т.е. не учитываются комментарии (`;`), объединение инструкций (`&`). |
| Print | Инструкции `p` и `pln` | `p` или `pln`, пробел и любые символы до конца строки | `p Привет!` | Пока это простая версия выражения - текстом считается всё до новой строки или конца файла - т.е. не учитываются комментарии (`;`), переносы строк (`_`), объединение инструкций (`&`). |
| Button | Кнопка | `btn`, пробел ` `, имя метки, запятая `,` и текст надписи | `btn 1,В лес` | |