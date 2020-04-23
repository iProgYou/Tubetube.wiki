Frontend routes

* `Root`
    * `App`
        * `NavBar`
        * `Sidebar`
        * `Tube` (main component)

The following routes are defined in `Tube`

* `/`
    * `VideoIndex`
        * `VideoIndexItem`

* `/login`
    * `LoginModal`
* `/signup`
    * `SignupModal`
* `/videos/:videoId`
    * `VideoPage`
        * `VideoItem`
            * `VideoDisplay`
            * `VideoInfo`
        * `CommentIndex`
            * `CommentForm`
            * `CommentIndexItem`
        * `ReccomendedVideoIndex`
            * `VideoIndexItem`
* `/users/:userName`
    * `UserPage`
        * `UserBanner`
        * `UserHome`
        * `UserVideoIndex`
            * `VideoIndexItem`
* `/tags/tagName`
    * `TagPage`
        * `TagVideosIndex`
            * `VideoIndexItem`