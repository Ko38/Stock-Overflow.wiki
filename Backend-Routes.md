# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* GET /api/users - Fetches all users
* POST /api/users - Sign up

### session

* POST /api/session - sign in
* DELETE /api/session - sign out

### questions

* GET /api/questions - All questions
* GET /api/questions/:id - returns a specific question
* POST /api/questions - creates a  question
* PATCH /api/questions/:id - updates a question
* DELETE /api/questions/:id - deletes a question