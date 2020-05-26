{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dojobuns",
        email: "dojobuns@gmail.com",
        first_name: "cliff",
        last_name: "yan",
        gender: "M",
        weight: "200",
        age: "25",
        authoredCommentIds: [1,3],
        authoredWalkIds: [1],
      },
      2: {
        id: 2,
          username: "potato",
          email: "potato@gmail.com",
          first_name: "Jess",
          last_name: "Potato",
          gender: "F",
          weight: "110",
          age: "20",
          authoredCommentIds: [2],
          authoredWalkIds: [2],
      },
    cheers: {
      1: {
        cheererId: 1,
        walkId: 2
      },
      2: {
        cheererId: 2,
        walkId: 1
      }
    },
    comments: {
      1: {
        id: 1,
        commenterId: 1,
        walkId: 2,
        body: 'Nice walk!'
      }
      2: {
        id: 2,
        commenterId: 2,
        walkId: 2,
        body: 'ty!'
      }
      3: {
        id: 3,
        commenterId: 1,
        walkId: 2,
        body: 'np'
      }
    },
    walks: {
      1: {
        id: 1,
        walkerId: 1,
        map: montville,
        start_lat: 15.12423,
        start_long: 35.1241,
        end_lat: 16.13513,
        end_long: 38.9539
      }
      2: {
        id: 2,
        walkerId: 2,
        map: paris,
        start_lat: 48.85664,
        start_long: 2.35223,
        end_lat: 47.12404,
        end_long: 4.23890
      }
    },
    favorite_walks: {
      1: {
        favoriterId: 1,
        favoriteWalkId: 1
      }
      2: {
        favoriterId: 2,
        favoriteWalkId: 1
      }
    },
    friends: {
      1: {
        frienderId: 1,
        friendedId: 2
      }
    }
  },
  errors: {
    login: ["wrong username/password combination"],
    comment: ["body left blank"]
  },
  ui: {
    loading: true/false
  },
  session: { currentUser: 1}
}
 