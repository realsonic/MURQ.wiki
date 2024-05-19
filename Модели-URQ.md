```mermaid
---
title: Основная диаграмма плеера
---
classDiagram
    Game --> Quest : ссылается
    
    Quest "1" o-- "0..*" Instruction : содержит
    
    Game *-- CurrentLocation : вычисляет
    class CurrentLocation{
        +string Text
    }
    
    CurrentLocation "1" --> "0..*" Button : содержит
    class Button{
        +String Text
        +LabelInstruction Label
    }
```

```mermaid
---
title: Виды инструкций URQ
---
classDiagram
    Instruction <|-- LabelInstruction
    LabelInstruction : +String Label
    
    Instruction <|-- PrintInstruction
    PrintInstruction : +String Text
    PrintInstruction <|-- PrintWithoutLineInstruction
    PrintInstruction <|-- PrintWithLineInstruction

    Instruction <|-- ButtonInstruction
    class ButtonInstruction {
        +LabelInstruction Label
        +String Text
    } 

    Instruction <|-- EndInstruction
```

