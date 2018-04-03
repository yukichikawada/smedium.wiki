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


image url of wireframes in case slow propagation
https://drive.google.com/open?id=0B7s9nQ3IxumlbkJSemM2eFNST1hUYVUyMUt2T25Jd1QxOHAw
https://drive.google.com/open?id=0B7s9nQ3IxumlUFlfczlwY2t6dTg3WDAzUVBBT0ZmeThCWDg4
https://drive.google.com/open?id=0B7s9nQ3IxumlbHBGamF2WDNvWElvTG9kaVB5cFpBdzRaSzVN
![alt text](https://drive.google.com/open?id=0B7s9nQ3IxumlbkJSemM2eFNST1hUYVUyMUt2T25Jd1QxOHAw "home")
![alt text](https://drive.google.com/open?id=0B7s9nQ3IxumlUFlfczlwY2t6dTg3WDAzUVBBT0ZmeThCWDg4 "story")
![alt text](https://drive.google.com/open?id=0B7s9nQ3IxumlbHBGamF2WDNvWElvTG9kaVB5cFpBdzRaSzVN "profile")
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