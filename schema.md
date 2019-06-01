# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ user has many notebooks
+ user has many notes through notebooks
  
## `notes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `notebook_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `notebook_id` references `notebooks`
+ index on `notebook_id`
+ belongs to notebook
  
## `notebooks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed, unique      |
| `user_id`         | integer   | not null, indexed, foreign key |          
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `user_id`
+ belongs to user
+ has many notes

## `tags`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `name`            | string    | not null, primary key, unique          |
| `user_id`         | integer   | not null, indexed, foreign key, unique |             
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ 'user_id' references 'users'
+ belongs to user

## `taggings`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `note_id`         | string    | not null, indexed, foreign key, unique |
| `tag_id`          | integer   | not null, indexed, foreign key, unique |             
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ join table between tags and the notes they belong to.
+ many to many relationship
