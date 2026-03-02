# tippitytappity-design

tippitytappity is a program to practice typing


## Data model

```mermaid
classDiagram
  Words *-- Word
  class Words{
        - words: vector~Word~
        - index: int
        + get_current_word(index: int) Word
        + get_current_char() string
  }
  class Word{
        - correct_word: vector~char~
        - typed_word: vector~char~
        - error_count: int
        + keystroke(key: char) 
        + get_accuracy() int
  }
  class Performance{
        - errors:
        - time:
        + inc_errors(int)
        + inc_time(int)
        + get_wpm(Words) int
        + get_accuracy(Words) int
  }
```
