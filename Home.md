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

