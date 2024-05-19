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
    class Instruction {
        +Instruction? Previous
        +Instruction? Next
    }
    Instruction <|-- LabelInstruction
    LabelInstruction : +string Label
    
    Instruction <|-- PrintInstruction
    PrintInstruction : +URQString? Text
    PrintInstruction <|-- PrintWithoutLineIntruction
    PrintInstruction <|-- PrintWithLineInstruction

    Instruction <|-- ButtonInstruction
    class ButtonInstruction {
        +LabelInstruction Label
        +URQString Text
    } 

    Instruction <|-- EndInstruction
```

