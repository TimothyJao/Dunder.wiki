## `Users`

| Col Name        | data type | details          |
|-----------------|-----------|------------------|
| id              | int       | not null         |
| username        | string    | not null, unique |
| password digest | string    | not null         |
| session token   | string    | not null, unique |
| online          | boolean   | default: false   |
| time stamp      | datetime  |                  |


## `Server`
| Col Name   | data type | details  |
|------------|-----------|----------|
| id         | int       | not null |
| owner_id   | int       | not null |
| name       | string    | not null |
| url        | string    | not null |
| time stamp | datetime  |          |

## `Channel`
| Col Name  | data type | details  |
|-----------|-----------|----------|
| id        | int       | not null |
| server_id | int       | not null |
| title     | string    | not null |

## `User_Server`
| Col Name  | data type | details  |
|-----------|-----------|----------|
| id        | int       | not null |
| user_id   | int       | not null |
| server_id | string    | not null |

## `Private Messages`
| Col Name | data type | details  |
|----------|-----------|----------|
| id       | int       | not null |
| user_id  | int       | not null |
| user_id  | string    | not null |

## `User_Channel`
| Col Name   | data type | details  |
|------------|-----------|----------|
| id         | int       | not null |
| user_id    | int       | not null |
| channel_id | string    | not null |




