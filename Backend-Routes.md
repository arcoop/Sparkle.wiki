# Backend Routes
## HTML
- ```GET /``` - ```StaticPagesController#root```
## API Endpoints
###```users```
   - ```GET /api/user/:id``` - user show page
   - ```POST /api/users``` - sign up
   - ```GET /api/users``` - user search

```quizzes```
   - ```GET /api/games/:id``` - quiz show page
   - ```POST /api/games``` - create new quiz
   - ```DELETE /api/games``` - delete a quiz

```categories```
  - ```GET /api/games/category/:id``` - category show page, renders all quizzes in that category

```comments```
  - ```POST /api/comments``` - create new comment
  - ```DELETE /api/comments``` - delete comment
  - ```PATCH /api/comments/:id``` - edit comment

```follows```
  - ```POST /api/games/:id/follows``` - follow quiz
  - ```DELETE /api/follows/:id``` - unfollow
