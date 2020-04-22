### user

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, unique, indexed |
| `password_digest` | string      |    not null |
| `email` | string      |    not null, unique, indexed |
| `session_token` | string      |    not null, indexed, unique |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

### comment

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `body` | text      |    not null |
| `author_id` | integer      |    not null, foreign_key |
| `video_id` | integer      |    not null, foreign_key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

- `author_id` is a foreign key that points to the user that authored the comment
- `video_id` is a foreign key that points to the video that houses the comment

### video

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `creator_id` | integer      |    not null, foreign_key  |
| `title` | string      |    not null, unique, indexed |
| `description` | text      |    not null |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

`creator_id` is a foreign key that refers to the user that uploaded the video

### likes

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `video_id`      | integer | not null, foreign_key |
| `liker_id`      | integer | not null, foreign_key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

- index on `[:video_id, :liker_id], unique: true`
- `video_id` is a foreign key that points to the video that is liked
- `liker_id` is a foreign key that points to the user that liked the video
