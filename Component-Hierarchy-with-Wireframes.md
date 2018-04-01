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
  * Components:
    * ```SessionContainer``` + ```SessionButtons```
    * ```LoginModal```

### Home
---
* ```HomeContainer```
  * Route: ```/#/home```
  * State: ```stories```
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
  * Route: ```/#/new-story```
  * State: ```user```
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
# Component List
* Root
* App
* Navbar
* Main
* Footer
* Button - login, signup, follow, like
* SessionContainer
* LoginModal (signup)
* LoginForm
* StoryCardsContainer
* StoryCardItem - left/right, large, medium, small
* StreamsContainer - mainIndex, featuredIndex, popularIdex
* AuthorPreview - large, medium, small
* BONUS: RelatedStoriesContainer
* CommentsContainer
* CommentForm
* CommentItem
* StoryFormContainer
* StoryForm
* SignupAboutAd (on home page)