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
    likes: {
        1: {
           id: 1, 
           user_id: 2,
           video_id: 1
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