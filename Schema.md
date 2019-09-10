## Users ##

| name            | datatype | options                       |
|-----------------|----------|-------------------------------|
| id              | int      | not null, unique, primary key |
| username        | string   | not null, unique, indexed     |
| session_token   | string   | not null, indexed             |
| password_digest | string   | not null                      |
| email           | string   | not null, unique, indexed     |
| age             | int      | not null                      |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

* index on `username, unique: true`
* index on `session unique: true`
* index on `email, unique: true`

## Followings ##

| name        | type     | options                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, unique, primary key  |
| follower_id | int      | not null, indexed, foreign_key |
| followee_id | int      | not null, indexed, foreign_key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

* self joins table on `users`
* `follower_id` references `users`
* `followee_id` references `users`
* index on `[follower_id, followee_id], unique: true`

## Posts ##

| name       | type     | options                                     |
|------------|----------|---------------------------------------------|
| id         | int      | not null, unique, primary key               |
| type       | str      | not null, in [text, quote, img, conv, link] |
| body       | text     |                                             |
| user_id    | int      | not null, indexed, foreign_key              |
| created_at | datetime | not null                                    |
| updated_at | datetime | not null                                    |

* `user_id` references `users`

## Likes ##

| name       | type     | options                    |
|------------|----------|----------------------------|
| id         | int      | not null, unique, primekey |
| user_id    | int      | not null, indexed          |
| post_id    | int      | not null, indexed          |
| created_at | datetime | not null                   |
| updated_at | datetime | not null                   |

* basically a joins table on `users` and `posts`
* `user_id` references `users`
* `post_id` references `posts`
* index on `[user_id, post_id] unique: true`