```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "HairyChicken",
        online: True,
        profilePic: "assets/pictures/profile/1"
      },
      25: {
        id: 2,
        username: "YoBoyTeemoy",
        online: True,
        profilePic: "assets/pictures/profile/2"
      },
      30: {
        id: 3,
        username: "azdragonhero",
        online: True,
        profilePic: "assets/pictures/profile/3"
      }
    },
    servers: {
      1: {
        id: 1,
        ownerId: 4,
        name: "My group",
        url: "/h5te354",
        serverPic: "assets/pictures/server/3"
        private: false
      },
      2: {
        id: 2,
        ownerId: 8,
        name: "Party here!",
        url: "/t82jd2r",
        serverPic: "assets/pictures/server/8"
        private: false
      }
      73: {
        id: 73,
        ownerId: 11,
        name: null
        url: null
        serverPic: null
        private: true
      }

    },
    channels: {
      1: {
        id: 1,
        serverId: 1,
        name: "My Channel",
      },
      8: {
        id: 8,
        serverId: 2,
        name: "jk no party",
        private: false
      },
    }
    privateMessages: {
      176: {
        id: 176,
        senderId: 11,
        message: "What's up hottie",
        chatRoomId: 73
      },
      177: {
        id: 177,
        senderId: 25,
        message: "nothin much u?",
        chatRoomId: 73
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}