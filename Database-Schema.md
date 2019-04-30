**## `users`**
| Col Name        | data type | details          |
|-----------------|-----------|------------------|
| id              | int       | not null, unique |
| username        | string    | not null, unique |
| password digest | string    | not null         |
| session token   | string    | not null, unique |
| online          | boolean   | default: false   |
| profile_pic     | string    |                  |
| channel_id      | int       |                  |
| email           | string    | unique           |
| time stamp      | datetime  |                  |

**## `servers`**
| Col Name   | data type | details        |
|------------|-----------|----------------|
| id         | int       | not null       |
| owner_id   | int       | not null       |
| name       | string    | not null       |
| url        | string    | not null       |
| server_pic | string    |                |
| private    | boolean   | default: false |
| time stamp | datetime  |                |

**## `channels`**
| Col Name   | data type | details  |
|------------|-----------|----------|
| id         | int       | not null |
| server_id  | int       | not null |
| name       | string    | not null |
| time stamp | datetime  |          |

**## `messages`**
| Col Name   | data type | details          |
|------------|-----------|------------------|
| id         | int       | not null         |
| sender_id  | string    | not null, unique |
| message    | string    | not null         |
| server_id  | int       | not null         |
| time stamp | datetime  |                  |

**## `user_in_servers`**
| Col Name   | data type | details  |
|------------|-----------|----------|
| id         | int       | not null |
| user_id    | int       | not null |
| server_id  | id        | not null |
| time stamp | datetime  |          |

**## `user_in_channels`**
| Col Name   | data type | details  |
|------------|-----------|----------|
| id         | int       | not null |
| user_id    | int       | not null |
| channel_id | id        | not null |
| time stamp | datetime  |          |
