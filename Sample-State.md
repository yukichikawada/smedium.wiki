````javascript
{
  entities: {
    feed: {
      1: {
        id: 1,
        title: "Miller's Tale",
        body: "Timeless classic",
        authorId: 1,
        authorName: "Geoffrey Chaucer",
        imageUrl: "",
        publishDate: 2018/03/31,
        readTime: 14 minutes,
        likesCount: 1476,
        liked: true
        /*comments: [1, 2, 3],*/
        /*likes: [4, 5, 66]*/
      }
    },
    story: {
      id: 12,
      title: "NB",
      body: "Touching, raw, heartwarming.",
      authorId: 2,
      authorName: "CS",
      authorImage: "",
      storyImage: "",
      comments: [2],
      likesCount: 2016,
      liked: true
    },
    user: {
      2: {
        id: 2,
        username: "Yves Smith",
        imageUrl: "",
        following: [110, 097, 107, 101, 100],
        followers: [099, 097, 112, 105, 116, 108, 105, 115, 109],
        stories: [64, 75, 90],
        storyLikes: [60, 61, 94, 97],
        commentLikes: [23, 25, 22, 27]
      }
    },
    comments: {
      17: {
        id: 17,
        authorId: 38,
        storyId:  369,
        body: "I'll be in the kitchen baking pies",
        likesCount: 1738
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Fields cannot be blank"],
  },
  session: {
    id: 51,
    username: 'Jonathan Franzen',
    imgUrl: 'http://pics.com.biz',
    followers: [],
    following: [],
    storyLikes: [],
    commentLikes: []
  },
}
````

### BONUS
categories

bookmarks