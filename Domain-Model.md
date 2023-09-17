## KU Polls Project Domain Model

![Domain Model for Iteration 3](https://github.com/J-Jullaphong/ku-polls/assets/111471511/5be5dc6d-8424-4933-be5b-51f5c7666dfc)

### Description

- `User` - A voter who can submit vote, contains username, and password for authentication.
- `Vote` - A vote made by a voter, contains the user who vote, and their selected choice.
- `Choice` - A choice from a question, contains the text of that choice.
- `Question` - A poll question, contains the text of that question.

### Relationships

- A `Vote` is voted by a `User`. A `Vote` has only one `User`, but A `User` can have multiple `Vote`.
- A `Choice` is selected by a `Vote`. A `Vote` has only one `Choice` that is selected by a `User`. 
- A `Question` contains multiple `Choice`.