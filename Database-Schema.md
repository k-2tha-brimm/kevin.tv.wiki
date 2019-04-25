```Users```

| ```column_name``` | ```data_type``` | ```details```                              |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| username        | string        | not null, unique, indexed                 |
| email           | string        | not null, unique                          |
| password_digest | string        | not null                                  |
| session_token   | string        | not null, unique, indexed                 |
| date_of_birth   | date          | not null                                  |

* Users are followers and streamers. They will have many followers, and have many games_following, and have many streamers_following.

```Games```
| ```column_name``` | ```data_type``` | ```details```                               |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| title           | string        | not null, unique, indexed                 |
| streamers       | integer       |                                           |
| viewers         | integer       | not null                                  |
| category        | string        | not null, indexed                         |


```Videos```
| ```column_name``` | ```data_type``` | ```details```                               |
|-----------------|---------------|-------------------------------------------|
| id              | integer       | not null, unique, indexed, primary key    |
| title           | string        | not null                                  |
| streamer        | integer       | not null, indexed                         |