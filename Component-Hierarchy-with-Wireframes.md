*Complete component list bottom of page*
## Functional Component Hierarchy
---
* ```Root```
  * ```Index```
    * ```Modal```
    * ```NavbarContainer```
    * ```HomeContainer``` /* - home, story, new-story, user, BONUS: category */

### NavbarContainer
---
* ```NavbarContainer```
  * State: ```session```
  * Components:
    * ```Navbar```
      * ```SessionContainer```
        * ```LoginContainer``` + ```SignupContainer```
      * ```UserDropdownContainer```
        * Link to ```UserContainer```
        * Link to ```StoryFormContainer```


### Home
---
* ```HomeContainer```
  * Route: ```/#/home```
  * State: ```stories```
  * Components:
    * ```StoryIndexContainer```
      * ```StoryIndex```
        * ```StoryItem```
    * ```Footer```

### Story
---
* ```StoryContainer```
  * Route: ```/#/:username/:storyId```
  * State: ```stories```
  * Components:
    * ```AuthorPreviewContainer```
      * ```AuthorPreview```
    * ```StoryDetail```
    * BONUS ```CategoryTags```
    * ```LikeContainer``` + ```LikeButton```
    * repeat ```AuthorPreviewContainer```
    * ```RelatedContainer``` + ```StoryItemCard```
    * ```CommentsContainer```
      * ```CommentForm```
      * ```CommentIndex```
        * ```CommentItem```

### New Story
---
* ```StoryFormContainer```
  * Route: ```/#/newStory```
  * Route: ```/#/:storyId/edit```
  * State: ```stories```
  * Component:
    * ```StoryForm```

### User
---
* ```UserContainer```
  * Route: ```/#/:username```
  * State: ```users```
  * Components:
    * ```ProfileDetails```
    * ```ActivityContainer```
      * ```ActivityTabs``` - profile, recent, likes, comments
        * ```ActivityIndex```
          * ```ActivityItem```

Home
![](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/home.jpg)
Story
![](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/story.jpg)
NewStory
![](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/newStory.jpg)
User
![](https://github.com/yukichikawada/smedium/blob/master/vendor/wireframes/user.jpg)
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
