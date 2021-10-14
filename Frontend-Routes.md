# Frontend Routes

# Sign-Up
* GET `/sign-up`
* POST `/sign-up`

******

# Log In
* GET `/login`
* POST `/login`

******

# Home
* GET `/`

******

# Ask Question
* GET `/questions/ask`
* POST `/questions/ask`
* PUT `question/:questionId`
* DELETE `question/:questionId`

******

# Search For Question
* GET `/questions/search`

******

# Answer Question
* GET `questions/:questionId/answers`
* POST `questions/:questionId/answers`
* PUT `answers/:answerId`
* DELETE `answers/:answerId`

******

# Upvote/Downvote
* POST `answers/:answerId/votes` OR `questions/:questionId/votes`
* PUT `answers/:answerId/votes` OR `questions/:questionId/votes`
* DELETE `answers/:answerId/votes` OR `questions/:questionId/votes`

******

# Comments
* POST `answers/:answerId/comments` OR `questions/:questionId/comments`
* PUT `answers/:answerId/comments/:commentId` OR `questions/:questionId/comments/:commentId`
* DELETE `answers/:answerId/comments/:commentId` OR `questions/:questionId/comments/:commentId`
