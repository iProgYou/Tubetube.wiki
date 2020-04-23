`users`
* `GET /api/user/:id` - returns the user page and the users videos
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - sign out

`video`
* `GET /api/videos` - returns all of the videos
* `GET /api/videos/:id` - returns a video and its comments, likes, and comment likes
* `POST /api/videos/:id` - likes/dislikes a video
* `POST /api/videos/:id/comments` - leaves a comment on video
* `POST /api/videos/:id/comments/:id` - likes/dislikes video
* `POST /api/users/:id/videos` - creates a new video

`tags`
* `GET /api/tags/:id` - gets all the videos for a specific tag