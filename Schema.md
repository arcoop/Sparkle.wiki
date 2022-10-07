# Postgres Database Schema 
## `users`
| **Column Name** | **Data Type** | **Details**               |
|-----------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `image_url`       | string        |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many quizzes_created` (inverse of creator)
* `has_many quizzes_followed` (inverse of follower)
* `has_many comments` (inverse of commenter)

## `quizzes`
| **Column Name** | **Data Type** | **Details**                        |
|-----------------|---------------|------------------------------------|
| `id`            | integer       | not null, primary key              |
| `title`         | string        | not null, indexed, unique          |
| `description`   | text          |                                    |
| `category`      | string        | not null                           |
| `creator_id`    | string        | not null, indexed, foreign_key     |
| `follower_id`   | string        | not null, indexed, foreign_key     |
* `creator_id` references `users`
* index on `creator_id`
* `follower_id` references `users`
* index on `follower_id`
* `belongs_to creator`
* `belongs_to user`
* `has_many comments`

## `comments`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed, unique      |
| `body`          | text          | not null                       |
| `quiz_id`       | string        | not null, indexed, foreign_key |
| `commenter_id`  | string        | not null, indexed, foreign_key |
* index on `title, unique: true`
* `quiz_id` references `quizzes`
* `commenter_id` references `users`
* `belongs_to quiz` 
* `belongs_to commenter`

## `follows`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `quiz_id`       | string        | not null, indexed, foreign_key |
| `follower_id`   | string        | not null, indexed, foreign_key |
* `quiz_id` references `quizzes`
* `follower_id` references `users`
* `belongs_to quiz` 
* `belongs_to follower`


 