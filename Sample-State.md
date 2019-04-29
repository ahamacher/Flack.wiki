### Slice of State

```js
{
  entities: {
    users: {
      id: 6,
      email: "MarioM@gmail.com",
      username: "mister mario" 
    },
    channels: {
      id: 325,
      default: true,
      message_ids: [3, 4, 6, 17, 19]
    },
    messages: {
      3: {
        id: 3,
        parentId: null,
        body: "Does anyone know where I can get some coins?",
        authorId: 6
      },
      4: {
        id: 4,
        parentId: 3,
        body: "Have you checked in the '?' box?",
        authorId: 21
      },
      6: {
        id: 6,
        parentId: 3,
        body: "Just checked and found some, thanks!",
        authorId: 6
      },
      17: {
        id: 17,
        parentId: null,
        body: "@bowser where are those TPS reports?",
        authorId: 7
      },
      19: {
        id: 19,
        parentId: null,
        body: "Anyone know where Peach went?",
        authorId: 11
      }
    }
  },
  ui: {
    loading: false
  },
  errors: {
    session: ["User with that username / password doesn/'t not exist"],
    user: ["Invalid username / password"],
    workspace: ["You do not have access to this Workspace"],
  },
  session: { currentUser: 6 }
}
```