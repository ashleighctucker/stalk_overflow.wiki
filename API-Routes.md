# API ROUTES

**********

# Asking Questions
* As a logged in user, can ask a question
     * POST `/questions`
* As a logged in user, can edit a question
     * POST `/questions/edit/:questionId`
* As a logged in user, can delete a question
     * POST `/questions/delete/:questionId`

**********

# Answering Questions
* As a logged in user, I can answer a question
     * POST `/questions/:questionId/answers`
* As a logged in user, I can edit my answer
     * POST `/answers/edit/:answerId`
* As a logged in user, I can delete my answer
     * POST `/answers/delete/:answerId`

**********

# Search Questions
* As a user, can search for questions
     * All `/search/:searchTerm`

**********

# Upvotes & Downvotes
* As a logged in user, can vote on a answer
     * POST `/answers/:answerId/votes`
* As a logged in user, can change vote on an answer
     * PUT `/answers/:answerId/votes` 
* As a logged in user, can delete a vote on an answer
     * DELETE `/answers/:answerId/votes` 

* (Bonus): As a logged in user, can vote on a question
     * POST `/questions/:questionId/votes`
* (Bonus): As a logged in user, can change vote on an question
     * PUT `/questions/:questionId/votes` 
* (Bonus): As a logged in user, can delete a vote on an question
     * DELETE `/questions/:questionId/votes` 



