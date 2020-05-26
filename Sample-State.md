{<br/>
  entities: {<br/>
    users: {<br/>
      1: {<br/>
        id: 1,<br/>
        username: "dojobuns",<br/>
        email: "dojobuns@gmail.com",<br/>
        first_name: "cliff",<br/>
        last_name: "yan",<br/>
        gender: "M",<br/>
        weight: "200",<br/>
        age: "25",<br/>
        authoredCommentIds: [1,3],<br/>
        authoredWalkIds: [1],<br/>
      },<br/>
      2: {<br/>
        id: 2,<br/>
          username: "potato",<br/>
          email: "potato@gmail.com",<br/>
          first_name: "Jess",<br/>
          last_name: "Potato",<br/>
          gender: "F",<br/>
          weight: "110",<br/>
          age: "20",<br/>
          authoredCommentIds: [2],<br/>
          authoredWalkIds: [2],<br/>
      },<br/>
    cheers: {<br/>
      1: {<br/>
        cheererId: 1,<br/>
        walkId: 2<br/>
      },<br/>
      2: {<br/>
        cheererId: 2,<br/>
        walkId: 1<br/>
      }<br/>
    },<br/>
    comments: {<br/>
      1: {<br/>
        id: 1,<br/>
        commenterId: 1,<br/>
        walkId: 2,<br/>
        body: 'Nice walk!'<br/>
      }<br/>
      2: {<br/>
        id: 2,<br/>
        commenterId: 2,<br/>
        walkId: 2,<br/>
        body: 'ty!'<br/>
      }<br/>
      3: {<br/>
        id: 3,<br/>
        commenterId: 1,<br/>
        walkId: 2,<br/>
        body: 'np'<br/>
      }<br/>
    },<br/>
    walks: {<br/>
      1: {<br/>
        id: 1,<br/>
        walkerId: 1,<br/>
        map: montville,<br/>
        start_lat: 15.12423,<br/>
        start_long: 35.1241,<br/>
        end_lat: 16.13513,<br/>
        end_long: 38.9539<br/>
      }<br/>
      2: {<br/>
        id: 2,<br/>
        walkerId: 2,<br/>
        map: paris,<br/>
        start_lat: 48.85664,<br/>
        start_long: 2.35223,<br/>
        end_lat: 47.12404,<br/>
        end_long: 4.23890<br/>
      }<br/>
    },<br/>
    favorite_walks: {<br/>
      1: {<br/>
        favoriterId: 1,<br/>
        favoriteWalkId: 1<br/>
      }<br/>
      2: {<br/>
        favoriterId: 2,<br/>
        favoriteWalkId: 1<br/>
      }<br/>
    },<br/>
    friends: {<br/>
      1: {<br/>
        frienderId: 1,<br/>
        friendedId: 2<br/>
      }<br/>
    }<br/>
  },<br/>
  errors: {<br/>
    login: ["wrong username/password combination"],<br/>
    comment: ["body left blank"]<br/>
  },<br/>
  ui: {<br/>
    loading: true/false<br/>
  },<br/>
  session: { currentUser: 1}<br/>
}<br/>
 