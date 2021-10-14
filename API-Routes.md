# API ROUTES

**********

# Asking Questions
* As a logged in user, can ask a question
     * POST `/questions`
* As a logged in user, can edit a question
     * PUT `/questions/:questionId`
* As a logged in user, can delete a question
     * DELETE `/questions/:questionId`

**********

# Answering Questions
* As a logged in user, I can answer a question
     * POST `/questions/:questionId/answers`
* As a logged in user, I can edit my answer
     * PUT `/questions/:questionId/answers/:answerId`
* As a logged in user, I can delete my answer
     * DELETE `/questions/:questionId/answers/:answerId`

**********

# Search Questions
* As a user, can search for questions
     * GET `/questions`

**********

# Upvotes & Downvotes
* As a logged in user, can vote on a answer
     * POST `/answers/:answerId/votes`
* As a logged in user, can change vote on an answer
     * PUT `/answers/:answerId/votes/:voteId` (do we need the id?)
* As a logged in user, can delete a vote on an answer
     * DELETE `/answers/:answerId/votes/:voteId` (do we need the id?)

* (Bonus): As a logged in user, can vote on a question
     * POST `/questions/:questionId/votes`
* (Bonus): As a logged in user, can change vote on an question
     * PUT `/questions/:questionId/votes/:voteId` (do we need the id?)
* (Bonus): As a logged in user, can delete a vote on an question
     * DELETE `/questions/:questionId/votes/:voteId` (do we need the id?)

**********

# Adding Comments 
* (Bonus): As a logged in user, I can add a comment on a question
     * POST `/questions/:questionId/comments`
* (Bonus): As a logged in user, I can edit my comment on a question
     * PUT `/questions/:questionId/comments/:commentId`
* (Bonus): As a logged in user, I can delete my comment on a question
     * DELETE `/questions/:questionId/comments/:commentId`

* (Bonus): As a logged in user, I can add a comment on an answer
     * POST `/answers/:answerId/comments`
* (Bonus): As a logged in user, I can edit my comment on an answer
     * PUT `/answers/:answerId/comments/:commentId`
* (Bonus): As a logged in user, I can delete my comment on an answer
     * DELETE `/answers/:answerId/comments/:commentId`

