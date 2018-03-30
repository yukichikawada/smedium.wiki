session: currentUser
stories: feed
comments:
follows:
likes:
````javascript
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: "Miller's Tale",
        body: "An insult",
        authorId: 1,
        imageUrl: "",
        comments: [1, 2, 3],
        likes: [4, 5, 66]
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Crazy classic"
        authorId: 1,
        storyId: 1
      }
    },
    users: {
      1: {

      }
    },
    follows: {
      1: {

      }
    },
    likes: {
      1: {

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