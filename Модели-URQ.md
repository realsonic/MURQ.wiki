```mermaid
---
title: Основная диаграмма плеера
---
classDiagram
    class Game {
        +OnLocationChanged
        +Start()
    }

    Game --> Quest : ссылается
    Quest "1" o-- "0..*" Instruction : содержит
    class Instruction{
        +Run(IGameContext)
    }
    <<abstract>> Instruction
    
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

```mermaid
---
title: Виды инструкций URQ
---
classDiagram
    class Instruction {
        +Instruction? Previous
        +Instruction? Next
    }
    
    Instruction <|-- LabelInstruction
    LabelInstruction : +string Label
    
    Instruction <|-- PrintInstruction
    class PrintInstruction {
        +string Text
        +bool IsNewLine
    }

    Instruction <|-- ButtonInstruction
    class ButtonInstruction {
        +LabelInstruction Label
        +string Text
    }

    Instruction <|-- EndInstruction
```

