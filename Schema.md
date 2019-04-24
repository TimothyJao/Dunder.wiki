| ## 'Users'           |           |                  |
|-----------------|-----------|------------------|
| Col Name        | data type | details          |
| id              | int       | not null         |
| username        | string    | not null, unique |
| password digest | string    | not null         |
| session token   | string    | not null, unique |
| online          | boolean   | default: false   |
| time stamp      | datetime  |                  |