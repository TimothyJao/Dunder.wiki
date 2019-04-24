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

