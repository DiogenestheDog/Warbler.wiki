
## Component Hierarchy ##
* `Root`
  * `App`
    * `NavBar`
    * `Component`
* `/`
  * `Splash`
* `/signup`
  * `SessionForm`
* `/login`
  * `SessionForm`
* `/feed`
  * `PostForms`
  * `FeedIndex`
    * `PostItem`
* `/posts/new/:format`
  * `PostForm`
* `/posts/:postId/edit`
..* `PostEditForm`
* `/posts/:postId`
..* `PostShow`
* `/users`
  * `UserIndex`
    * `UserIndexItem`
* `/users/:userId`
  * `UserFeedIndex`
    * `UserFeedIndexItem`
* `/users/:userId/followees`
  * `FolloweeIndex`
    * `FolloweeIndexItem`

* `/users/:userId/likes`
  * `LikeFeed`
    * `PostItem`

* `/likes`
  * `LikeFeed`
    * `PostItem`

* `/followers`
  * `FollowersIndex`
    * `FollowersIndexItem`

