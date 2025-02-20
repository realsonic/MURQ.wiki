# Синтаксическая диаграмма
![image](https://github.com/user-attachments/assets/61c522e3-2a36-45e7-a89f-48a6e486ff80)

## Адаптация рекурсий
### `statements`
![image](https://github.com/user-attachments/assets/3b3c516a-8d2c-41db-8280-6458853313ad)

# Токены
```mermaid
classDiagram
    class Token {
        +string Lexeme
        +Position Position
    }
    <<abstract>> Token

    Token <|-- StatementToken
    <<abstract>> StatementToken
    note for StatementToken "Общий токен инструкции"

    StatementToken <|-- PrintToken
    class PrintToken {
        +string Text
    }
    note for PrintToken "Токен p/pln"
```

# Лексемы

| Токен | Значение | Лексема | Пример | Комментарий |
| --- | --- | --- | --- | --- |
| Print | Инструкция `p`/`pln` | `p` или `pln` и любые символы до новой строки | `p Привет!` | Пока это простая версия выражения - не учитываются комментарии (`;`), переносы строк (`_`), объединение инструкций (`&`). |