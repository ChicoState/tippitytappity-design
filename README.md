# tippitytappity-design

tippitytappity is a program to practice typing


## Data model

```mermaid
classDiagram
  Words *-- Word
  User *-- History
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
  class User{
        - user_name: string
        - password: string
        - history
        + get_user_name() string
        + login(user_name: string, password: string)
        + get_history() History
  }
  class History{
        - past_wpm: vector~int~
        - past_accuracy vector~int~
        - get_past_wpm() vector~int~ 
        - get_past_accuracy() vector~int~
  }
```
