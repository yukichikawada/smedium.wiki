*Complete component list bottom of page*
## Functional Component Hierarchy
---
* ```Root```
  * ```App```
    * ```Navbar```
    * ```Main``` - home, story, new-story, user, BONUS: category
    * ```Footer```

### Navbar
---
* ```Navbar```
  * State: ```session```
  * Components:
    * ```SessionContainer``` + ```SessionButtons```
    * ```LoginModal```

### Home
---
* ```HomeContainer```
  * Route: ```/#/home```
  * State: ```feed```
  * Components:
    * ```MainStreamIndex```
    * ```SignUpAboutAd```
    * ```FeaturedStreamIndex```
    * ```PopularStreamIndex```
    * ```Footer```

### Story
---
* ```StoryContainer```
  * Route: ```/#/:username/:storySlug```
  * State: ```story```
  * Components:
    * ```AuthorPreview```
    * ```StoryBody```
    * BONUS ```CategoryTags```
    * ```LikeContainer``` + ```LikeButton```
    * repeat ```AuthorPreview```
    * ```RelatedContainer``` + ```StoryCard```
    * ```CommentsContainer```
      * ```CommentForm``` + ```CommentItem```
### New Story
---
* ```StoryFormContainer```
  * Route: ```/#/newStory```
  * Route: ```/#/:storyId/edit```
  * State: ```story```
  * Component:
    * ```StoryForm```
### User
---
* ```UserContainer```
  * Route: ```/#/:username```
  * State: ```user```
  * Components:
    * ```ProfileCard```
    * ```ActivityContainer```
      * ```ActivityTabs``` - profile, recent, likes, comments


Home
![alt text](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/home.jpg =250x)
Story
![alt text](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/story.jpg "story" =250x250)
NewStory
![alt text](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/newStory.jpg "newStory" =300x400)
User
![alt text](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/user.jpg =200x300)
## BONUS
### Categories
---
* ```CategoryContainer```
  * Route: ```/#/category/:name```
  * State: ```category```
  * Components:
    * ```CategoryFollow```
    * ```StoryCardContainer```
      * ```StoryCardItems``` left/right orientation + small/medium sized cards


Component List:
* Root
* App
* Navbar
* Home
* Footer
* Button - login, signup, follow, like
* SessionContainer
* LoginModal (signup)
* LoginForm
* StoryCardsContainer
* StoryCardItem - left/right, large, medium, small
* FeedContainer - mainIndex, featuredIndex, popularIdex: all a storyIndex simply dif filter
* AuthorPreview - large, medium, small
* BONUS: RelatedStoriesContainer
* CommentsContainer - commentsIndex
* CommentForm
* CommentItem
* StoryFormContainer
* StoryForm
* SignupAboutAd (on home page)