```
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "this is not a dance",
        user_id: 11,
        image_url: 'sample.com',
        likes: [55,96,12,44],
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        user_id: 25,
        image_url: 'sample.com',
        likes: [155,706,12,44],
        current_user_likes: true
      },
      3: {
        id: 3,
        body: "mayhaps I will sleep for the winter",
        user_id: 25,
        image_url: 'sample.com',
        likes: [2,999,1,444],
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        bio: "hit me up, tried to link but i'm not a bio",
        img_url: "https://sample.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        bio: "hit me up, tried to link but i'm not a bio",
        img_url: "https://sample.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        bio: "hit me up, tried to link but i'm not a bio",
        img_url: "https://sample.jpg"
      },
      57: {
        id: 57,
        username: "blue_hawk",
        bio: "hit me up, tried to link but i'm not a bio",
        img_url: "https://sample.jpg"
      }
    }
  },
  ui: {
    modal: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    postForm: ["Must include an image"],
  },
  session: { 
    id: 57 
  }
}
```