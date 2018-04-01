session: currentUser
stories: feed
comments:
follows:
likes:
````javascript
{
  entities: {
    stories: [
      1: {
        id: 1,
        title: "Miller's Tale",
        body: "Timeless classic",
        authorId: 1,
        authorName: "Geoffrey Chaucer",
        imageUrl: "",
        publishDate: 2018/03/31,
        readTime: 14 minutes,
        /*comments: [1, 2, 3],*/
        /*likes: [4, 5, 66]*/
      }
    ],
    story: {
      id: 12,
      title: "NB",
      body: "Touching, raw, heartwarming.",
      authorId: 2,
      authorName: "CS",
      authorImage: "",
      storyImage: "",
      comments: [
        2: {
          id: 2,
          body: "Crazy funny"
          authorId: 17,
          storyId: 12
        }
      ]
    },
    user: {
      2: {
        id: 2,
        username: "Yves Smith",
        imageUrl: "",
        following: n,
        followers: m,
        stories: [64, 75, 90],
        likes: [60, 61, 94, 97]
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
    img_url: 'http://pics.com.biz'
  },
}
````

### BONUS
categories:
bookmarks: