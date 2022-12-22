```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Andrea",
        name: "Andrea Cano", 
        email: "andreacano@gmail.com", 
        profile_picture: TBD,
        bio: "SF/Valencia"
      },
      2: {
        id: 2,
        username: "AppAcademy",
        name: "App Academy - SF", 
        email: "support@appacademy.io", 
        profile_picture: TBD,
        bio: "Learn how to code with us!" 
      },
      3: {
        id: 3,
        username: "sfbucketlist", 
        name: "San Francisco Bucket List", 
        email: "sfbucketlist@sf.io", 
        profile_picture: "TBD", 
        bio: "Follow us to discover the best things to do in SF",
        posts_ids: [5,8],
        followers_ids: [1,2,6,8,10],
        following_ids: [2,9,10]
      }
    },
    posts: {
      1: {
        id: 1,
        user_id: 2,
        title: "Welcome the new Bootmcap students!",
        media_url: TBD,
        
      },
      2: {
        id: 2,
        user_id: 2,
        title: "Happy Holidays!",
        media_url: TBD, 
      },
      3: {
        id: 3,
        user_id: 1,
        media_url: TBD
      }
    },
    likes: {
        1: {
           id: 1, 
           user_id: 2,
           post_id: 1
        }
    },
    follows: {
      1: {
        id: 1,
        user_id: 2,
        following_id: 1,
      },
      2: {
        id: 2,
        user_id: 1,
        following_id: 3,
      },
      3: {
        id: 3,
        user_id: 3,
        following_id: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 1,
        post_id: 1,
        content: "So excited to meet everyone!"
      },
      2: {
        id: 2,
        user_id: 2,
        post_id: 3,
        content: "So happy for you"
      },
      3: {
        id: 3,
        user_id: 1,
        post_id: 2,
        content: "Merry Christmas, see you next year!"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```