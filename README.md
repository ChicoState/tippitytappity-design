# tippitytappity-design

tippitytappity is a program to practice typing


## Data model
<!-- ref: https://mermaid.js.org/syntax/classDiagram.html -->
```mermaid
classDiagram

  RunesArray o-- Rune
  class RunesArray{
        # Runes unordered_map~character, Rune~
        + addRune(rune: char)
        + removeRune(rune: char)
        + printRunes()
        + getStatsByRune(rune: char) float
        + getAllRuneStats() unorded_map~character, float~
  }

  RunesArray <|-- PlayerInformation
  class PlayerInformation{
        + updatePlayerStats(levelArray : RunesArray&)        
  }

  class Rune{
        - rune: char
        - ratioCorrect: float
        + printRune()
        + getRune() 
        + updateRatioCorrect(Instance : bool)
        + getRatioCorrect()
  }

```
