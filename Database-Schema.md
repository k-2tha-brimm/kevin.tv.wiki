  /***
| __column_name__ | __data_type__ | __details__                               |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| username        | string        | not null, unique, indexed                 |
| email           | string        | not null, unique                          |
| password_digest | string        | not null                                  |
| session_token   | string        | not null, unique, indexed                 |
| date_of_birth   | date          | not null                                  |
***/