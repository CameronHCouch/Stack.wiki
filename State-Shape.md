```js
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "hello there",
        authorId: 24
      },
      2: {
        id: 2,
        body: "welcome to Stack!",
        authorId: 24
      },
      3: {
        id: 3,
        body: "thanks for welcoming!",
        authorId: 42,
      }
    },
    users: {
      24: {
        id: 24,
        username: "stack_master_flex",
        authoredMessageIds: [1, 2],
        img_url: "https://i.imgur.com/vDhnBJU.gif"
      },
      42: {
        id: 42,
        username: "how_many_roads",
        authoredMessageIds: [3],
        imgUrl: "https://i.imgur.com/RMx8Xsz.gif"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: # }
}
```