# User Stories


# New account creation
## User: Sign Up
*  As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    *  When I am on a `/signup` page:
          * I would like to be able to enter my name, email, username, and password on a registration form. 
          * I would like the website to log me in upon successful completion of the sign-up form. 
               * So I am able to access the site and its functionality 
   
     * When I enter invalid data on a sign-up form:
          * The website will inform me that I have failed to pass the validations, and the website will repopulate the valid entries in the form except for my password.       
          * I am able to try to sign up again without having to refill the data in the form. 


## User: Login 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my username and password on a form.
        * I would like the website to log me in upon successful completion of the log-in form.
             * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
             * So that I can try again without needing to refill forms I entered valid data into.

## Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
    * While on any page of the site:
         * I can log out of my account and be redirected to a page displaying recent questions.
              * So that I can easily log out to keep my information secure.


**************

# Ask Questions 
* As logged in user, I want to be able to ask a new question via a button on the navigation bar.
     * While on `/questions/ask` page:
          * I can submit a new question 
               * So that I can get help with my plants.
* As a logged in user, I want to be able to edit my previously asked questions.
     * While on `/questions/:questionId` page:
          * I can edit my question
               *  So that I can fix any mistakes or rephrase my question
* As a logged in user, I want to be able to delete my previously asked questions.
     * While on the `/questions/:questionId` page: 
          * I can delete my question
               * So that there is no history of this previously asked question

**************

# Answer Questions 
* As a logged in user, I want to be able to answer questions.
     * While on the `/questions/:questionId` page:
          * I can answer that specific question
               * So that I can help other users with their plants. 
* As a logged in user, I want to be able to edit my previous answers. 
     * While on the `/questions/:questionId/answers/:answerId` page: 
          * I can edit my previous answer 
               * So that I can fix any mistakes or rephrase my answer
* As a logged in user, I want to be able to delete my previous answers.
     * While on the `/questions/:questionId/answers/:answerId` page: 
          * I can delete my previous answer
               * So that there is no history of that answer 

**************

# Search Questions 
* As a user, logged in or not, I want to be able to search for questions from the navigation bar.
     * While on any page of the site:
          * I can search for questions 
               * So that I can find questions similar to mine or questions I'd like to help answer


**************
 
#  Upvote/Downvote  
* As a logged in user, I want to be able to upvote and downvote answers.
     * While on `/questions/:questionId/` page:
          * I am able to locate two buttons, upvote and downvote, on the answer, and vote on the answer
               * So that I can indicate if I think the it was a good answer to the question
* (Bonus): As a logged in user, I want to be able to upvote and downvote questions.
     * While on `/questions/:questionId/` page:
          * I am able to locate two buttons, upvote and downvote, on the question, and vote on the question
               * So that I can indicate if I think the it was a good question






