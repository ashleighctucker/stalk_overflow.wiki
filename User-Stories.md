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
* As a logged-in user, I am able to locate a `/askAQuestion` button and ask any questions I want. 
* Once I submitted my question `/question/:id`, I am able to edit and rephrase my own question. 
* I am also allowed to delete my question, `/question/:id`. 


**************

# Answer Questions 
* As a logged-in user, I am able to locate a question `/question/:id` and answer the question. 
* Once I submitted my answer `/question/:id/:id`, I am able to edit and rephrase my own answer. 
* I am also allowed to delete my answer, `/question/:id/:id`. 

**************
 
#  Upvote/Downvote  
* As a logged-in user, I am able to locate two buttons, like and dislike, and vote on an answer.   
* (Bonus): As a logged-in user, I am able to locate two buttons, like and dislike, and vote on a comment.
* (Bonus): As a logged-in user, I am able to locate two buttons, like and dislike, and vote on a question.




