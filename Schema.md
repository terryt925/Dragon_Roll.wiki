# Postgres Database Schema

## `Users`
|  __column name__  | __data type__ |        __details__        |
|:-----------------:|:-------------:|:-------------------------:|
|        `id`       |    integer    |   not null, primary key   |
|     `username`    |    string     | not null, indexed, unique |
|      `email`      |     string    | not null, indexed, unique |
|      `list`       |     array     |      indexed, unique      |
| `password_digest` |     string    |          not null         |
|  `session_token`  |     string    | not null, indexed, unique |
|    `created_at`   |    datetime   |          not null         |
|    `updated_at`   |    datetime   |          not null         |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ index on `list`

## `Shows`
| __column name__ | __data type__ |        __details__        |
|:---------------:|:-------------:|:-------------------------:|
|       `id`      |    integer    |   not null, primary key   |
|     `title`     |     string    | not null, indexed, unique |
|     `genres`    |     array     |     not null, indexed     |
|    `synopsis`   |      text     |          not null         |
|   `created_at`  |    datetime   |          not null         |
|   `updated_at`  |    datetime   |          not null         |
+ index on `title, unique: true`
+ index on `genres`

## `Genres`
| __column name__ | __date type__ |        __details__        |
|:---------------:|:-------------:|:-------------------------:|
|       `id`      |    integer    |   not null, primary key   |
|    `category`   |     string    | not null, indexed, unique |
|   `created_at`  |    datetime   |          not null         |
|   `updated_at`  |    datetime   |          not null         |
+ index on `category, unique: true`

## `Lists`
| __column name__ | __data type__ |               __details__               |
|:---------------:|:-------------:|:---------------------------------------:|
|       `id`      |    integer    |          not null, primary key          |
|    `user_id`    |    integer    | not null, indexed, unique, foreign key  |
|    `show_id`    |    integer    |      not null, indexed, foreign key     |
|   `created_at`  |    datetime   |                 not null                |
|   `updated_at`  |    datetime   |                 not null                |
+ `user_id` references `Users`
+ `show_id` references `Shows`
+ index on `user_id, unique: true`
+ index on `show_id`

## `Show_genres`
| __column name__ | __date type__ |           __details__          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|    `show_id`    |    integer    | not null, indexed, foreign key |
|    `genre_id`   |    integer    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
+ index on `show_id`
+ index on `genre_id`
+ `show_id` references `Shows`
+ `genre_id` references `Genres`

# Bonus (if time permits)

## `Comments`
| __column name__ | __data type__ |           __details__          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|    `user_id`    |    integer    | not null, indexed, foreign key |
|    `show_id`    |    integer    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
+ index on `user_id`
+ index on `show_id`
+ `user_id` references `Users`
+ `show_id` references `Shows`

## `Profiles`
| __column name__ | __data type__ |               __details__              |
|:---------------:|:-------------:|:--------------------------------------:|
|       `id`      |    integer    |          not null, primary key         |
|    `user_id`    |    integer    | not null, indexed, unique, foreign_key |
|    `list_id`    |    integer    | not null, indexed, unique, foreign_key |
|   `created_at`  |    integer    |                not null                |
|   `updated_at`  |    integer    |                not null                |
+ `user_id` references `Users`
+ `list_id` references `Lists`
+ index on `user_id, unique: true`
+ index on `list_id`