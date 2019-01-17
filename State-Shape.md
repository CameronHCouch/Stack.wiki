```js
{
  entities: {
    users: {
      24: {
        id: 24,
        username: "stack_master_flex",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        workspace_ids: [1,2],
        channel_ids: [1]
      },
      42: {
        id: 42,
        username: "how_many_roads",
        imgUrl: "https://i.imgur.com/RMx8Xsz.gif",
        workspace_ids: [1,2],
        channel_ids: [1,2]
      },
      4: {
        id: 4,
        username: "some_kinda_reference",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        workspace_ids: [1],
        channel_ids: [2]
      }
    },
    messages: {
      10: {
        id: 10,
        body: "hello there",
        authorId: 24,
        channelId: 1
      },
      11: {
        id: 11,
        body: "welcome to Stack!",
        authorId: 24,
        channelId: 1
      },
      12: {
        id: 12,
        body: "thanks for welcoming!",
        authorId: 42,
        channelId: 2
      },
      13: {
        id: 13,
        body: "wait, is this the right channel??",
        authorId: 42,
        channelId: 2
      },
      14: {
        id: 14,
        body: "thanks for welcoming! :)",
        authorId: 42,
        channelId: 1
      }
    },
    channels: {
      1: {
        id: 1,
        name: "#StackLaunchParty",
        description: "Celebrating the release of Stack!",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        is_dm: false,
        workspace_id: 1,
      },
      2: {
        id: 2,
        name: "#SecretParty",
        description: "The real party is here tho",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        is_dm: true,
        workspace_id: 1,
      }
    },
    workspaces: {
      1: {
        id: 1,
        name: "Stack DevTeam",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
      },
      2: {
        id: 2,
        name: "Stack Fans, Friends, and Family",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
      }
    }
  },
  ui: {
    loading: ["Customizeable loading messages"]
  },
  errors: {
    login: ["Incorrect username/password combination"],
    not-permitted: ["You don't have access to this channel."]
  },
  session: { currentUserId: 24 }
}
```