# User Stories


# New account creation
## User: Sign Up
*  As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    *  When I am on a `/signup` page:
          * I would like to be able to enter my email, username, and password on a registration form. 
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



## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the `/signup` or `/login` pages:
         * I can click on a Demo User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.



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
               * So that I can fix any mistakes in or rephrase my previously asked question


* I am also allowed to delete my question, `/questions/:questionId`. 


**************

# Answer Questions 
* As a logged-in user, I am able to locate a question `/questions/:questionId` and answer the question. 
* Once I submitted my answer `/questions/:questionId/answers/:answerId`, I am able to edit and rephrase my own answer. 
* I am also allowed to delete my answer, `/questions/:questionId/answers/:answerId`. 

**************

# Search Questions 
* As a user (logged in or not), I am able to search for questions from the navbar. 
* (Bonus): As a user (logged in or not), I am able to search for questions by category in the navbar. 

**************
 
#  Upvote/Downvote  
* As a logged-in user, I am able to locate two buttons, upvote and downvote, and vote on an answer at `/questions/:questionId/answers/:answerId`.   
* (Bonus): As a logged-in user, I am able to locate two buttons, upvote and downvote, and vote on a comment at `/questions/:questionId`.
* (Bonus): As a logged-in user, I am able to locate two buttons, upvote and downvote, and vote on a question at `/questions/:questionId`.

**************

# Add Comments 
* (Bonus): As a logged-in user, I am able to locate a question `/questions/:questionId` and comment on the question or answers. 
* (Bonus): Once I submitted my comment `/comments/:commentId`, I am able to edit and rephrase my own commment. 
* I am also allowed to delete my comment, `/comments/:commentId`. 



