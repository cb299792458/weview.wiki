# Sample State

```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        uploaderId: 1,
        title: "Unit 3 Lesson 1: Newton's First Law",
        videoUrl: "./ayce/plz/help",
        description: "Explaining Newton's First Law"
      },
      1: {
        id: 1,
        uploaderId: 1,
        title: "Unit 3 Lesson 2: Newton's Second Law",
        videoUrl: "./ayce/plz/help",
        description: "Explaining Newton's Second Law"
      },
      1: {
        id: 1,
        uploaderId: 1,
        title: "Unit 3 Lesson 3: Newton's Third Law",
        videoUrl: "./ayce/plz/help",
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
      3: {
        id: 3,
        username: "random",
        email: "randy.rando@gmail.com"
      }
    },
    comments: {
        1: {
          id: 1,
          commenterId: 2,
          videoId: 1,
          timestamp: 123,
          parentId: null,
          body: "What about a ball? After I throw it, it stops."
        }
        2: {
          id: 2,
          commenterId: 1,
          videoId: 1,
          timestamp: 123,
          parentId: 1,
          body: "There are external forces, gravity and friction. In space, it would keep going."
        }
    }
    likes: {
        1: {
           id: 1, 
           userId: 2,
           videoId: 1
        }
        2: {
           id: 2, 
           userId: 2,
           videoId: 2
        }
    }
    votes: {
        1: {
           id: 1, 
           userId: 2,
           commentId: 1,
           type: "W"
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}