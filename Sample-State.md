```
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "its so nice out today",
        user_id: 5,
        image_url: 'sample.com',
        likes: [55,96,12,44],
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "I love fullstack project",
        user_id: 55,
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
        username: "malaguna",
        bio: "little girl in a big city",
        img_url: "https://sample.jpg"
      }
      23: {
        id: 13,
        username: "black_panther",
        bio: "little girl in a big city",
        img_url: "https://sample.jpg"
      },
      25: {
        id: 87,
        username: "touch_down_123",
        bio: "little girl in a big city",
        img_url: "https://sample.jpg"
      },
      57: {
        id: 66,
        username: "tide_blue",
        bio: "little girl in a big city",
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