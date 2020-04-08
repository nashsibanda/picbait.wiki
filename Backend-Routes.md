# Backend Routes

## HTML

- `GET /` `StaticPagesController#root`

---

## API Endpoints

### `users`

- `GET /api/users` - returns user information for displayed posts and comments
- `GET /api/users/:id` - returns user information for user profile, with user bio
- `POST /api/users` - sign up new user
- `PATCH /api/users/:id` - edit user information
- `DELETE /api/users/:id` - delete user profile

### `session`

- `POST /api/session` - log in user
- `DELETE /api/session` - log out current user

### `posts`

- `GET /api/posts` - returns posts, filtered by `data` and/or `params`
- `GET /api/posts/:id` - returns a post
- `POST /api/posts` - create a new post
- `PATCH /api/posts/:id` - edit post
- `DELETE /api/posts/:id` - delete post

### `comments`

- `GET /api/posts/:id/comments` - get post comments
- `POST /api/posts/:id/comments` - add comment to post
- `DELETE /comments/:id` - delete comment
- `PATCH /comments/:id` - edit comment

### `likes`

- `POST /api/:resource_type/:id/likes` - like a post, message or comment
- `DELETE /api/:resource_type/:id/likes` - unlike a post, message or comment

### `direct_messages`

- `GET /api/direct_messages` - get direct messages for current_user
- `POST /api/direct_messages` - post a direct message
- `DELETE /api/direct_messages/:id` - delete a message (retains record, but blanks out content)
