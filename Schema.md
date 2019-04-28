## User 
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