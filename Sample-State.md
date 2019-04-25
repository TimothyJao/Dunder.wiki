```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "HairyChicken",
        online: True,
        profile_pic: "assets/pictures/profile/1"
      },
      25: {
        id: 2,
        username: "YoBoyTeemoy",
        online: True,
        profile_pic: "assets/pictures/profile/2"
      },
      30: {
        id: 3,
        username: "azdragonhero",
        online: True,
        profile_pic: "assets/pictures/profile/3"
      }
    },
    Servers: {
      1: {
        id: 1,
        owner_id: 4,
        name: "My group",
        url: "/h5te354",
        server_pic: "assets/pictures/server/3"
        private: false
      },
      2: {
        id: 2,
        owner_id: 8,
        name: "Party here!",
        url: "/t82jd2r",
        server_pic: "assets/pictures/server/8"
        private: false
      }
      73: {
        id: 73,
        owner_id: 11,
        name: null
        url: null
        server_pic: null
        private: true
      }

    },
    Channels: {
      1: {
        id: 1,
        server_id: 1,
        name: "My Channel",
      },
      8: {
        id: 8,
        server_id: 2,
        name: "jk no party",
        private: false
      },
    }
    Private Messages: {
      176: {
        id: 176,
        sender_id: 11,
        message: "What's up hottie",
        chat_room_id: 73
      },
      177: {
        id: 177,
        sender_id: 25,
        message: "nothin much u?",
        chat_room_id: 73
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