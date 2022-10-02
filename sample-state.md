```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        uploader_id: 1,
        title: "Unit 3 Lesson 1: Newton's First Law",
        video_url: "./ayce/plz/help",
        description: "Explaining Newton's First Law"
      },
      1: {
        id: 1,
        uploader_id: 1,
        title: "Unit 3 Lesson 2: Newton's Second Law",
        video_url: "./ayce/plz/help",
        description: "Explaining Newton's Second Law"
      },
      1: {
        id: 1,
        uploader_id: 1,
        title: "Unit 3 Lesson 3: Newton's Third Law",
        video_url: "./ayce/plz/help",
        description: "Explaining Newton's Third Law"
      },
    },
    users: {
      1: {
        id: 1,
        username: "lamby",    
        email: "brianrlam@gmail.com"   
      },
      2: {
        id: 2,
        username: "bunny",
        email: "huiwen.v.yang@gmail.com"
      }
    },
    comments: {
        1: {
          id: 1,
          commenter_id: 2,
          video_id: 1,
          timestamp: 123,
          parent_id: null,
          body: "What about a ball? After I throw it, it stops."
        }
        2: {
          id: 2,
          commenter_id: 1,
          video_id: 1,
          timestamp: 123,
          parent_id: 1,
          body: "There are external forces, gravity and friction. In space, it would keep going."
        }
    }
    likes: {
        1: {
           id: 1, 
           user_id: 2,
           video_id: 1
        }
        2: {
           id: 2, 
           user_id: 2,
           video_id: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 1 }
}