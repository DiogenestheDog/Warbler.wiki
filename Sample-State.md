```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bob",
      },
      2: {
        id: 2,
        username: "jane",
      }
    },
    followings: {
      1: {
        id: 1,
        follower_id: 1,
        followee_id: 2
      }
    }
    posts: {
      1: {
        id: 1,
        user_id: 2,
        type: "text",
        body: "what's for lunch"
      },
      2: {
        id: 2,
        user_id: 1,
        type: "text",
        body: "biscuits"
      }
    },
    likes: {
      1: {
        user_id: 2,
        post_id: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}
```