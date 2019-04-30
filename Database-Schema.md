## `users`
| Col Name        | data type | details                               |
|-----------------|-----------|---------------------------------------|
| id              | int       | not null, unique, indexed, primary key|
| username        | string    | not null, unique, indexed             |
| password digest | string    | not null                              |
| session token   | string    | not null, unique                      | 
| online          | boolean   | default: false                        |
| profile_pic     | string    |                                       |
| email           | string    | not null, unique                      |
| time stamp      | datetime  |                                       |

## `servers`
| Col Name   | data type | details                       |
|------------|-----------|-------------------------------|
| id         | int       | not null, indexed, primary key|
| owner_id   | int       | not null, foreign key         |
| name       | string    | not null, indexed             |
| url        | string    | not null, unique              |
| server_pic | string    |                               |
| private    | boolean   | default: false                |
| time stamp | datetime  |                               |

## `channels`
| Col Name   | data type | details               |
|------------|-----------|-----------------------|
| id         | int       | not null, primary key |
| server_id  | int       | not null, foreign key |
| name       | string    | not null              |
| time stamp | datetime  |                       |

## `messages`
| Col Name   | data type | details              |
|------------|-----------|----------------------|
| id         | int       | not null, primary key|
| sender_id  | string    | not null, foreign key|
| message    | string    | not null             |
| channel_id | int       | not null, foreign key|
| time stamp | datetime  |                      |

## `user_in_servers`
| Col Name   | data type | details               |
|------------|-----------|-----------------------|
| id         | int       | not null, primary key |
| user_id    | int       | not null, foreign key |
| server_id  | id        | not null, foreign key |
| time stamp | datetime  |                       |

## `user_in_channels`
| Col Name   | data type | details               |
|------------|-----------|-----------------------|
| id         | int       | not null, primary key |
| user_id    | int       | not null, foreign key |
| channel_id | id        | not null, foreign key |
| time stamp | datetime  |                       |
