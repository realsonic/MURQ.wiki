# Основная диаграмма игры
```mermaid
---
title: Основная диаграмма игры
---
classDiagram
    class Game {
        +OnLocationChanged
        +Start()
    }

    Game --> Quest : ссылается
    Quest "1" o-- "0..*" Statement : содержит
    class Statement{
        +Run(IGameContext)
    }
    <<abstract>> Statement
    
    Game *-- CurrentLocation : вычисляет
    class CurrentLocation{
        +string Name
        +string Text
    }
    
    CurrentLocation "1" o-- "0..*" Button : содержит
    class Button{
        +String Caption
        +Press()
    }
```

# Виды инструкций URQ
```mermaid
---
title: Виды инструкций URQ
---
classDiagram
    class Statement {
        +Run(IGameContext)
    }
    <<asbtract>> Statement
    
    Statement <|-- LabelStatement
    LabelStatement : +string Label
    
    Statement <|-- PrintStatement
    class PrintStatement {
        +string Text
        +bool IsNewLineAtEnd
    }

    Statement <|-- ButtonStatement
    class ButtonStatement {
        +string Caption
        +LabelStatement Label
    }

    Statement <|-- EndStatement

    Statement <|-- ClearScreenStatement
```

