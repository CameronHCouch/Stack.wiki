```js
{
  entities: {
    users: {
      24: {
        id: 24,
        username: "stack_master_flex",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        workspaceIds: [1,2],
        channelIds: [1],
        dmChannelIds: [],
      },
      42: {
        id: 42,
        username: "how_many_roads",
        imgUrl: "https://i.imgur.com/RMx8Xsz.gif",
      },
      4: {
        id: 4,
        username: "some_kinda_reference",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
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
        workspaceId: 1,
        userIds:[4, 24, 42],
        messageIds: [10, 11],
      },
      2: {
        id: 2,
        name: "#SecretParty",
        description: "The real party is here tho",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        is_dm: true,
        workspaceId: 1,
        userIds:[4, 42],
        messageIds: [12, 13],
      }
    },
    workspaces: {
      1: {
        id: 1,
        name: "Stack DevTeam",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        channels: [1, 2],
      },
      2: {
        id: 2,
        name: "Stack Fans, Friends, and Family",
        img_url: "https://i.imgur.com/vDhnBJU.gif",
        channels: [],
      }
    }
  },
  ui: {
    loading: ["Customizable loading messages"]
  },
  errors: {
    login: ["Incorrect username/password combination"],
    notPermitted: ["You don't have access to this channel."]
  },
  session: { currentUserId: 24 }
}
```