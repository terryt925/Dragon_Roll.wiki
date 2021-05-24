# Postgres Database Schema

## `Users`
|  __column name__  | __data type__ |        __details__        |
|:-----------------:|:-------------:|:-------------------------:|
|        `id`       |    integer    |   not null, primary key   |
|     `username`    |    string     | not null, indexed, unique |
| `password_digest` |     string    |          not null         |
|  `session_token`  |     string    | not null, indexed, unique |
|    `created_at`   |    datetime   |          not null         |
|    `updated_at`   |    datetime   |          not null         |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ index on `list`

## `Animes`
| __column name__ | __data type__ |        __details__        |
|:---------------:|:-------------:|:-------------------------:|
|       `id`      |    integer    |   not null, primary key   |
|     `title`     |     string    | not null, indexed, unique |
|    `synopsis`   |      text     |          not null         |
|   `created_at`  |    datetime   |          not null         |
|   `updated_at`  |    datetime   |          not null         |
+ index on `title, unique: true`

## `Episodes`
| ––column name__ | __data type__ |           __details__          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|     `title`     |     string    |        not null, indexed       |
|    `anime_id`   |    integer    | not null, indexed, foreign key |
|   `video_link`  |     string    |    not null, indexed, unique   |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
+ index on `title, unique: true`
+ index on `anime_id`
+ index on `video_link, unique: true`
+ `anime_id` references `Animes`

## `Genres`
| __column name__ | __date type__ |        __details__        |
|:---------------:|:-------------:|:-------------------------:|
|       `id`      |    integer    |   not null, primary key   |
|    `category`   |     string    | not null, indexed, unique |
|   `created_at`  |    datetime   |          not null         |
|   `updated_at`  |    datetime   |          not null         |
+ index on `category, unique: true`

## `Bookmarks`
| __column name__ | __data type__ |               __details__               |
|:---------------:|:-------------:|:---------------------------------------:|
|       `id`      |    integer    |          not null, primary key          |
|    `user_id`    |    integer    | not null, indexed, unique, foreign key  |
|    `episode_id`   |    integer    |      not null, indexed, foreign key     |
|   `created_at`  |    datetime   |                 not null                |
|   `updated_at`  |    datetime   |                 not null                |
+ `user_id` references `Users`
+ `anime_id` references `Animes`
+ index on `user_id, unique: true`
+ index on `anime_id`

## `Anime_genres`
| __column name__ | __date type__ |           __details__          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|    `anime_id`   |    integer    | not null, indexed, foreign key |
|    `genre_id`   |    integer    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
+ index on `anime_id`
+ index on `genre_id`
+ `anime_id` references `Animes`
+ `genre_id` references `Genres`

# Bonus (if time permits)

## `Comments`
| __column name__ | __data type__ |           __details__          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|    `user_id`    |    integer    | not null, indexed, foreign key |
|    `anime_id`   |    integer    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
+ index on `user_id`
+ index on `anime_id`
+ `user_id` references `Users`
+ `anime_id` references `Animes`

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