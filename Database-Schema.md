## `users`
| Col Name        | data type | details                  |
|-----------------|-----------|--------------------------|
| id              | int       | not null, primary key    |
| username        | string    | not null, unique, indexed|
| password_digest | string    | not null                 |
| session_token   | string    | not null, unique, indexed| 
| online          | boolean   | default: false           |
| profile_pic     | string    |                          |
| email           | string    | not null, unique         |
| time stamp      | datetime  |                          |
* index on `username, unique: true`
* index on `session_token, unique: true`

## `servers`
| Col Name   | data type | details                       |
|------------|-----------|-------------------------------|
| id         | int       | not null, primary key|
| owner_id   | int       | not null, indexed, foreign key         |
| name       | string    | not null, indexed             |
| url        | string    | not null, unique              |
| server_pic | string    |                               |
| private    | boolean   | default: false                |
| time stamp | datetime  |                               |
* index on `ownerId`
* index on `name`
* `owner_id` references `users`

## `channels`
| Col Name   | data type | details               |
|------------|-----------|-----------------------|
| id         | int       | not null, primary key |
| server_id  | int       | not null, foreign key |
| name       | string    | not null              |
| time stamp | datetime  |                       |
* `server_id` references `servers`

## `messages`
| Col Name   | data type | details              |
|------------|-----------|----------------------|
| id         | int       | not null, primary key|
| sender_id  | string    | not null, foreign key|
| message    | string    | not null             |
| channel_id | int       | not null, foreign key|
| time stamp | datetime  |                      |
* `sender_id` references `users`
* `channel_id` references `channels`

## `user_in_servers`
| Col Name   | data type | details               |
|------------|-----------|-----------------------|
| id         | int       | not null, primary key |
| user_id    | int       | not null, foreign key |
| server_id  | id        | not null, foreign key |
| time stamp | datetime  |                       |

* `user_id` references `users`
* `server_id` references `servers`

## `user_in_channels`
| Col Name   | data type | details               |
|------------|-----------|-----------------------|
| id         | int       | not null, primary key |
| user_id    | int       | not null, foreign key |
| channel_id | id        | not null, foreign key |
| time stamp | datetime  |                       |
* `user_id` references `users`
* `channel_id` references `channels`
