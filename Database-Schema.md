### ```users```

|    column_name    |    data_type    |    details                                 |
|-----------------|---------------|-------------------------------------------|
|```id```         | integer       | not null, unique, indexed, primary key    |
|```username```   | string        | not null, unique, indexed                 |
|```email```      | string        | not null, unique                          |
|```password_digest```| string        | not null                                  |
|```session_token```| string        | not null, unique, indexed                 |
|```date_of_birth```| date          | not null                                  |

* Users are followers and streamers. They will have many followers, and have many games_following, and have many streamers_following.
* 

### ```games```

|    column_name   | ```data_type``` | ```details```                               |
|-----------------|---------------|-------------------------------------------|
| ```id```        | integer       | not null, unique, indexed, primary key    |
| ```title```     | string        | not null, unique, indexed                 |
| ```streamers``` | integer       |                                           |
| ```viewers```   | integer       | not null                                  |
| ```category```  | string        | not null, indexed                         |

* Each Game will have a title, belong to a category, and have many streamers and viewers.

### ```videos```

|    column_name   | ```data_type``` | ```details```                               |
|-----------------|---------------|-------------------------------------------|
| ```id```        | integer       | not null, unique, indexed, primary key    |
| ```title```     | string        | not null                                  |
| ```streamer```  | integer       | not null, indexed                         |

* Each video will have a title, and a foreign key indicating that it belongs to a streamer.

### ```follows```

|    column_name   | ```data_type``` | ```details```                               |
|-----------------|---------------|-------------------------------------------|
| ```id```        | integer       | not null, unique, indexed, primary key    |
| ```follower_id```  | integer       | not null                                  |
| ```streamer_id```  | integer       | not null                                  |

* Joins table linking followers to streamers.