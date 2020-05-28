### Component Organization

* Root
    * App
        * navBar
        * sideBar
        * main component


### Routes
_The Below routes will render our components while our nav and side bars remain static._

* /
* /watch/videos/:videoid
    * VideoComponent (Show)
        * CommentsComponent (Index)
* /videos/:id/:comment_id/edit
    * CommentForm
* /videos/:id/edit
    * VideoForm
* /signup
    * SessionForm
* /login
    * SessionForm
* /users/:id
    * UserComponent (Show)
    * VideosComponent (Index)
* /users/:id/_newVideo
    * VideoForm
* /?=
    * Search Component
        * VideosComponent (Index)
        * UsersComponent (Index)
    