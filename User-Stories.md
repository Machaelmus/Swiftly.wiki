# Users
## Signup
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a signup form.
  * While on the `/signup` page:
    * I would like to use a form to sign up for an account using an email, username, and password.
    * Upon successful form submission, I'd like to be logged in to the site and redirected to the `/home` page.
* When I enter erroneous information into the signup form
  * I would like to be know what information was incorrect
    * So that I can signup again, entering the proper information
## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log in form.
  * While on the `/login` page
    * I would like to be able to enter my username and/or email and password into a form
    * Upon successful form submission, I'd like to be logged in to the site and redirected to the `/home` page.
* When I enter erroneous information into the log in form
  * I would like to know what information was incorrect
    * So that I can log in again, entering the correct information
## Log Out
* As a registered and authorized user, I want to be able to log out of the website via a button
  * While on any page of the site:
    * I would like to have access to click a button to log out of my account and be redirected to the `splash` page
      * So that I can protect my privacy and keep my information secure
## Demo User
* As an unregistered and unauthorized user, I would like to have easy access to a button that allows me access to the site without signing up or logging in.
  * While on the `splash` page:
    * I can click on the `Demo User` button to log in and access the site as a registered and authorized user.
      * So that I can test the site without entering credentials.
# Posts
## Create
* As a logged in user, I should be able to create a post
  * While on the `/home` & `/users/profile` pages:
    * I can type into the clearly marked text box
      * So that I can create a post
## Read
* As a logged in user, I should be able to view all posts created by myself and others
  * While on the `/home` page:
    * I can view all posts 
## Update
* As a logged in user, I should be able to update any and all posts I have created
  * While on the `/home` & `users/profile` pages:
    * I can edit any of my posts 
## Delete
* As a logged in user, I should be able to erase any and all posts I have created
  * While on the `/home` & `/users/profile` pages:
    * I can erase any of my posts
# Replies
## Create
* As a logged in user, I should be able to create a reply to a post I or others have made
  * While on the `/posts/:id` page:
    * I can create replies to the post
## Read
* As a logged in user, I should be able to read replies to all posts created by anyone
  * While on the `/posts/:id` page:
    * I can read all replies to the post
## Update
* As a logged in user, I should be able to update a reply that I have made
  * While on the `/posts/:id` page:
    * I can update any and all replies I have made to the post
## Delete
* As a logged in user, I should be able to erase a reply that I have made
  * While on the `/posts/:id` page:
    * I can delete any and all replies that I have made to the post
# Likes of Posts
## Create
* As a logged in user, I should be able to like a post that either I or others have made
  * While on the `/home` & `/posts/:id` pages:
    * I can like a post
## Read
* As a logged in user, I should be able to see any and all posts that I have liked, as well as have my like reflected visually on the individual post
  * While on the `/home` & `/posts/:id` pages:
    * I can view all likes I have made
## Delete 
* As a logged in user, I should be able to retract any likes I have given
  * While on the `/home` & `/posts/:id` pages:
    * I can remove any and all likes I have made
# Following and Followers
## Create
* As a logged in user, I should be able to follow another user and other users should be able to follow me
  * While on the `/users/:id` page:
    * I can click the `follow` button
      * So that I or others can follow a user
## Read 
* As a logged in user, I should be able to view all follows I have given and received
  * While on the `/users/:id` page:
    * I can view all follows I have given and followers that I have
## Delete
* As a logged in user, I should be able to retract any follows I have given
  * While on the `/users/:id` page:
    * I can remove any and all follows that I have given