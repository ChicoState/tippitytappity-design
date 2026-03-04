# tippitytappity-design

tippitytappity is a program to practice typing


## Data model
<!-- ref: https://mermaid.js.org/syntax/classDiagram.html -->
```mermaid
classDiagram

  UserManager o-- PlayerInformation
  class UserManager{
        - userList unorded_map~string, RunesArray~
        + getUserStats(userName : string) RunesArray 
  }

  RunesArray o-- Rune
  class RunesArray{
        # Runes unordered_map~character, Rune~
        - wpm uint
        - startTest()
        + addRune(rune: char)
        + removeRune(rune: char)
        + printRunes()
        + getStatsByRune(rune: char) float
        + getAllRuneStats() unorded_map~character, float~
        + updateWPM()
        + getWPM() uint
  }

  RunesArray <|-- PlayerInformation
  class PlayerInformation{
        - pastTests vector~RunesArray~
        + updatePlayerStats(levelArray : RunesArray&)        
        + updatePlayerWPM(levelArray : RunesArray&)
        + listPastTests()
        + getPastTest(level_num : uint)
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
