```js
{
  entities: {
    workspace: {
      1: {
        id: 1,
        name: "west world",
        description: "i choose to see the beauty",
      },
      2: {
        id: 2,
        name: "shogun world",
        description: "too swift arrives as tardy as too slow.",
      },
    },
    users: {
      11: {
        id: 11,
        fullname: "dolores abernathy",
        email: "dolores@abernathy.com",
        pronouns: "she/her/her",
        role: "revolutionist",
        team: "robot",
      },
      12: {
        id: 11,
        fullname: "teddy flood",
        email: "teddy@abernathy.com",
        pronouns: "he/him/his",
        role: "",
        team: "robot",
      },
      25: {
        id: 25,
        username: "musashi",
        email: "musashi@yakuza.com",        
        pronouns: "he/him/his",
        role: "yakuza",
        team: "robot",
      }
    },
    projects: {
      1: {
        id: 11,
        name: "saving the world",
        description: "tbd",
      },
      2: {
        id: 11,
        name: "destroy westworld",
        description: "these violent delights have violent ends",
      },
      3: {
        id: 25,
        name: "get to heaven",
        description: "upload memory into the cloud",
      }
    },
    tasks: {
      1: {
        id: 11,
        name: "saving the world",
        description: "tbd",
      },
      2: {
        id: 11,
        name: "destroy westworld",
        description: "these violent delights have violent ends",
      },
      3: {
        id: 25,
        name: "get to heaven",
        description: "upload memory into the cloud",
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    tasks: ["Task name cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```