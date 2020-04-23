### `user`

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

### `comment`

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `body` | text      |    not null |
| `author_id` | integer      |    not null |
| `video_id` | integer      |    not null |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

- `author_id` is a foreign key that points to the user that authored the comment
- `video_id` is a foreign key that points to the video that houses the comment

### `video`

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `creator_id` | integer      |    not null,  |
| `title` | string      |    not null, unique, indexed |
| `description` | text      |   |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

`creator_id` is a foreign key that refers to the user that uploaded the video

### `topic_inclusion`

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `topic_id`      | integer | not null |
| `video_id`      | integer | not null |

- joins table that joins `videos` to `topics`
- `video_id` is a foreign key that points to the video that houses the comment
- `tag_id` is a foreign key that points to the tag that the video has

### `topics`

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `name`      | integer | not null |

### `subscriptions`

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `subscribable_type`      | string | not null |
| `subscribable_id`      | integer | not null |
| `subscriber_id`      | integer | not null |

- `subscribable_type` is a string that refers to either the `topic` subscribed to or the `creator`
- `subscriber_id` is a foreign key that refers to the `user` that is subscribed to either the `topic` or the `creator`


### `likes`

| column name        | data type           | details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | not null, primary key |
| `likable_id`      | integer | not null |
| `likable_type`      | string | not null |
| `liker_id`      | integer | not null |


<!-- - index on `[:likable_type, :likable_id, :liker_id], unique: true` ????? -->
- `likable_id` is a foreign key that points to the video or comment that is liked
- `likable_type` points to what is being liked, `video` or `comment`
- `liker_id` is a foreign key that points to the user that liked the video or comment