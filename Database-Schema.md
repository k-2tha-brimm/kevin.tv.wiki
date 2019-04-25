### Users

| ```__column_name__ | __data_type__ | __details__                               |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| username        | string        | not null, unique, indexed                 |
| email           | string        | not null, unique                          |
| password_digest | string        | not null                                  |
| session_token   | string        | not null, unique, indexed                 |
| date_of_birth   | date          | not null                                  |


### Games
| __column_name__ | __data_type__ | __details__                               |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| title           | string        | not null, unique, indexed                 |
| streamers       | integer       |                                           |
| viewers         | integer       | not null                                  |
| category        | string        | not null, indexed                         |


### Videos
| __column_name__ | __data_type__ | __details__                               |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| title           | string        | not null                                  |
| streamer        | integer       | not null, indexed                         |