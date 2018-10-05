```
{
  entities: {
    images: {
      10: {
        id: 10,
        user_id: 1,
        image_file_name: "https://image1.jpg",
        image_caption: "Life's a Beach",
        likerIds: [2, 3]
      },
      11: {
        id: 11,
        user_id: 2,
        image_file_name: "https://image2.jpg",
        image_caption: "Only a Sith deals in absolutes" 
        likerIds: []
      },
      12: {
        id: 12,
        user_id: 3,
        image_file_name: "https://image3.jpg",
        image_caption: "" 
        likerIds: [1]
      }
    },
    users: {
      1: {
        id: 1,
        username: "Death Star",
        full_name: Apocalypse III,
        email: "wentlikeBOOM@starwars.com",
        bio: ""
        imagePostedIds: [10],
        likedIds: [12],
        
      },
      2: {
        id: 2,
        username: "Darth_Vader66",
        full_name: "Anakin Skywalker",
        email: "raginginferno@starwars.com",
        bio: "I hate lava",
        imagePostedIds: [11],
        likedIds: [10],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      3: {
        id: 3,
        username: "EmoKid21",
        full_name: "Kylo Ren"
        email: "kyloBen@starwars.com"
        bio: "Suicide if you eva try to let go..I'm sad and low.."
        imagePostedIds: [12],
        likedIds: [10],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 1,
        body: "Blew me up once, shame on you; blew me up twice, shame on me; blow me up again, who
        keeps building a vulnerable spot in me?"
      },
      2: {
        id: 2,
        user_id: 2,
        body: "Luke, I am yo father."
        
      },
      3: {
        id: 3,
        user_id: 3,
        body: "AHHHHHHHHHHHHH!!!"
      }
    },
    stories: {
      1: {
        id: 1,
        user_id: 1,
        video_url: "https://somevideourl.jpeg",
        file_size: 66
      },
      2: {
        id: 2,
        user_id: 2,
        video_url: "https://somevideourl.jpeg",
        file_size: 43
      },
      3: {
        id: 3,
        user_id: 3,
        video_url: "https://somevideourl.jpeg",
        file_size: 12
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 3 }
}
```