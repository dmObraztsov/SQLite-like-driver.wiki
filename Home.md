# Software architecture document for project <SQL-Lite like DB>

## Authors 
* Sidorenko Sofia, 24215
* Munkuev Vladislav, 24215
* Obraztsov Dmitry, 24214
* Romanenko Nikita, 24214

## 1. Goals and limitations

### 1.1 Key functional requirements

Use-Case 5.1.1: Changing the DB structure

Actors: CLI User

Goals: Changing DB structural components.

Preconditions: The system environment is installed and running correctly.

Trigger condition: The actor enters a valid DDL query (CREATE, DROP, etc.)

Main success scenario:

1. The actor inputs a valid query.
2. The system parses the query and returns a query object.
3. The query object is passed to the core driver.
4. The core driver creates the internal representation of the query.
5. The driver passes control to the file manager.
6. The file manager updates the required file structure.
7. On success, control is returned to the parser, which waits for the
next query.

Alternative scenario A — Invalid query:

Trigger: The actor enters an invalid query.

1. The parser detects a syntax or semantic error.
2. The parser displays an error message.
3. The system continues working normally.

Alternative scenario B — File system error:

Trigger: A failure occurs during file system operations.

1. The error is displayed.
2. The system continues working normally.

![](file:///Users/sofasidorenko/Downloads/photo_2026-02-16%2022.06.30.jpeg)
)

