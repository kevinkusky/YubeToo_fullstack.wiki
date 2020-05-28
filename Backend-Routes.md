### HTML

* GET / StaticPageController#root

### API

**users**
* GET /api/users/:id
* POST /api/users/_new
* DELETE /api/users/:id

**session**
* POST /api/session
* DELETE /api/session

**videos**
* GET (show) /api/videos/:id
* GET (index) /api/videos
* POST /api/videos/_new
* PATCH /api/videos/:id
* DELETE /api/videos/:id

**comments**
* GET api/comments/videos/:videoid
* POST api/comments/_new
* PATCH api/comments/:id
* DELETE api/comments/:id

**likes**
* POST api/likes/{likeableType}/:likable_id
* PATCH api/likes/{likeableType}/:likable_id
* DELETE api/likes/:id




