```{
  entities: {
    games: {
      1: {
        id: 1,
        title: "Halo 5: Guardians",
        categoryId: 1,
      },
      2: {
        id: 2,
        title: "League of Legends",
        categoryId: 5,
      },
      3: {
        id: 3,
        title: "Grand Theft Auto 3",
        categoryId: 7,
      }
    },
    users: {
      14: {
        id: 14,
        username: "kevy_kev",
        email: kevin@kevin.tv,        
      },
      15: {
        id: 15,
        username: "therealdevin",
        email: devin@hotmail.com, 
      }
    },
    follows: {
      10: {
        followerId: 230,
        streamerId: 14,
      },
      11: {
        followerId: 1,
        streamerId: 14,
      },
      12: {
        followerId: 36,
        streamerId: 14,
      },
    },
    streams: {
      1: {
        streamerId: 6,
        gameId: 1,
      },
      2: {
        streamerId: 87,
        gameId: 6,
      },
      3: {
        streamerId: 44,
        gameId: 314,
      },
    },
    videos: {
      106: {
        title: "NO SCOPE HEADSHOT FTW,
        streamerId: 14,
      },
      107: {
        title: "Hanging out and chatting. :)",
        streamerId: 59,
      },
      108: {
        title: "kevin.tv > twitch.tv",
        streamerId: 743,
      },
    },
    views: {
      222: {
        viewerId: 892,
        streamId: 2,
      },
      223: {
        viewerId: 19,
        streamId: 14,
      },
      224: {
        viewerId: 90,
        streamId: 111,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 4 }
}