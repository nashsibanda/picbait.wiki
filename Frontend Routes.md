# Front End Routes

## Root

Root components are organised thusly:

- `Root`
  - `App [with router]`
    - `NavBar`
    - `[Main Component Here]`
    - `Footer`

## Routes

`App` will contain and define the main `HashRouter`, which will render components as described above, according to the following routes.

- `/`
  - `Splash`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/feed`
  - `PostsIndex`
    - `PostsIndexItem`
- `/users/:userId`
  - `UserProfile`
  - `PostsIndex`
    - `PostsIndexItem`
- `/posts/new`
  - `PostForm`
- `/posts/:postId`
  - `PostShow`
    - `TagsIndex`
      - `TagsIndexItem`
    - `LocationDisplay`
      - `LocationMap`
    - `CommentsIndex`
      - `CommentForm`
      - `CommentsIndexItem`
- `/posts/:postId/edit`
  - `PostForm`
- `/messages`
  - `MessageThreadsIndex`
    - `MessageThreadsIndexItem`
- `/messages/:recipientId`
  - `MessagesIndex`
    - `MessagesIndexItem`

[continue...]
