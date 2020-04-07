# Sample State

```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "What a sunset!",
        description: "Taken on my phone during a wonderful hike",
        tags: ["sunset", "landscape", "nofilter"],
        author_id: 3
      }
      31: {
        id: 31,
        title: "Not such a good sunset...",
        description: "Taken on my new phone during a drunken stupor",
        tags: ["sunset", "blandscape", "dontdrinkandsnap"],
        author_id: 3
      }
    },
    users: {
      3: {
        id: 3,
        username: "nash123"
      },
      16: {
        id: 16,
        username: "someone_else"
      }
    },
    likes: {
      12: {
        liker_id: 3,
        postId: 31 / null,
        commentId: null / 22
      },
      15: {
        liker_id: 16,
        postId: 1 / null,
        commentId: null / 24
      }
    },
    comments: {
      22: {
        id: 22,
        commenter_id: 16,
        body: "Wow, this is awesome!",
        parent_comment_id: null
      },
      24: {
        id: 24,
        commenter_id: 3,
        body: "Thanks a lot!!",
        parent_comment_id: 22
      },
    },
    locations: {
      2: {
        id: 2,
        name: "Rocky Bluffs Alpine Bar",
        address: "244 Mountain Drive, Sacramento, California",
        lat: 38.4939,
        lng: -121.442
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Username or password incorrect"],
    postForm: ["Post title must not be blank"],
    commentForm: ["Comment body must not be blank"]
  },
  session: {
    currentUserId: 2
  }
}
```
