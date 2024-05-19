```mermaid
classDiagram
    class Game{
        
    }
    
    Game --> Quest : ссылается
    class Quest{
    }
    
    Quest "1" o-- "0..*" Instruction : содержит
    class Instruction{

    }
    
    Game *-- CurrentLocation : вычисляет
    class CurrentLocation{
        +string Text
    }
```