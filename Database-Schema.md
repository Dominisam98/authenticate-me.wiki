# Database Schema
## `users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| username    | string    | not null, unique      |
| role        | string    | not null              |
| email       | string    | not null, unique      |
|hashedPassword| string   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

## `pastries`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| title       | string    | not null, unique      |
| description | text      | not null              |
| user_id     | integer   | foreign key, not null |
| cookBook_id | integer   | foreign key           |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

## `cookBooks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| title       | string    | not null               |
| description | text      | not null              |
| user_id     | integer	  |not null, foreign key  |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

