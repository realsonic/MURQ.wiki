```mermaid
classDiagram
    Game --> Quest : ссылается
    
    Quest "1" o-- "0..*" Instruction : содержит

    Instruction <|-- LabelInstruction
    LabelInstruction : +String Label
    
    Instruction <|-- PrintInstruction
    PrintInstruction : +String Text
    PrintInstruction <|-- PrintWithoutLineIntruction
    PrintInstruction <|-- PrintWithLineInstruction

    Instruction <|-- ButtonInstruction
    class ButtonInstruction {
        +LabelInstruction Label
        +String Text
    } 

    Instruction <|-- EndInstruction
    
    Game *-- CurrentLocation : вычисляет
    class CurrentLocation{
        +string Text
    }
```