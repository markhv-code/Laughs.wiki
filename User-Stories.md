# User Stories

- [Authorization](https://github.com/markhv-code/Laughs/wiki/User-Stories#authorization)
- [Sign Up](https://github.com/markhv-code/Laughs/wiki/User-Stories#sign-up)
- [Nav Bar](https://github.com/markhv-code/Laughs/wiki/User-Stories#nav-bar)
- [Messaging](https://github.com/markhv-code/Laughs/wiki/User-Stories#messaging)

# User Story Stretch Goals


## Register
### As an unauthorized user, I want to be able to create an account, so that I can access my own Quests on QuestTrackr.
### Questions

* How will a user login?
    * User will login via email or username and password
* Will we confirm their password during signup?
    * Yes
* What routes should we use for login?
    * POST: log in user
    * DELETE: log out user
    * GET: restore session user
* Where should the user be redirected after signup?
    * Take them to the post a joke page
* Where should the user be redirected after login?
    * Personal Joke Newsfeed Page 
* Will we allow OAuth authentication via a third party?
    * No
* What will be different on the home view for the logged in user vs not logged in?
    * The navbar will give the option to sign up or log in if there is no user in session
* What happens if the user with the username or email already exists?
    * We redirect them back to the `/register` page and let them know
* What happens if the user enters the wrong password confirmation?
    * We redirect them back to the `/register` page and let them know

### Acceptance Criteria
1. **Given** that I'm a user who has not signed up yet and
    * **When** I'm on the `/register` route
    * **Then** there will be a signup form with an email, username, and password field and a "Register" button to submit the form.
2. **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Register" button
    * **Then** at the top of the form, I will see a red message `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Register" button
    * **Then** at the top of the form, I will see a red message `Password must be at least 6 characters long.`
4. **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Register" button
    * **Then** I will be redirected to the "Make a Quest" page at the `/quests/new`
5. **Given** that I am a user that just signed up
    * **When** I refresh the homepage at the `/` route
    * **Then** I will still be logged in

## Login
### As an unauthorized user, I want to be able to log in to my account, so that I can access my information on QuestTrackr.
### Questions

* Will the user use a username or email address to log in?
    * User will login via username and password
* What routes should we use for log in?
    * User will login via `/login` route
* Where should the user be redirected after login?
    * User will be redirected to `/users/:id`
* Will we allow OAuth authentication via a third party?
    * No
* What happens if the user doesn't exist yet?
    * Display the message Invalid Login :( please try again.
* What happens if the user enters the wrong password?
    * Display the message Invalid Login :( please try again.
* Should this story include allowing a user to reset their password?
    * Not yet -- maybe in a future story
* Should logging in use session-based or use token-based authentication?
    * We will use token-based auth for now

### Acceptance Criteria
1. **Given** that I'm a logged-out user and
    * **When** I'm on the `/login` route
    * **Then** there will be a login form with a username and password field and a "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    * **Then** at the top of the form, I will see a red message `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    * **Then** at the top of the form, I will see a red message `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press Enter to press the "Login" button
    * **Then** I will be redirected to the user's homepage at the `/users/:id` route.
5. **Given** that I am a logged-in user
    * **When** I refresh the homepage at the `/` route
    * **Then** I will still be logged in
6. **Given** that I am a logged-out user
    * **When** I try to navigate to the homepage at the `/` route
    * **Then** I will be redirected to the `/login` route

## Logout
### As an authorized user, I want to be able to log out of my account, so that I can hide my account information to the rest of the users on this device.
### Questions

* What happens when the user logs out?
    * User will be redirected to the `/login` page with a message at the top telling them the log out was successful.
* How will the user log out?
    * User will click the `Log out` button to log out

### Acceptance Criteria

1. **Given** that I'm a logged-in user and
    * **When** I'm on any route
    * **Then** I should be able to log out of my account
2. **Given** that I'm a logged-in user and
    * **When** I click the `Log out` button
    * **Then** the server will redirect to the `/login` route

## Demo User
### As a prospective user who just wants to demo QuestTrackr, I want to be able to try out the site with a demo user login via a single click on the login and signup form, so that I can access QuestTrackr without having to go through the trouble of creating a new account.
### Questions

* Will the user enter a username or an email address to login?
    * User will login via username 'demo' and password 'password'
* What routes should we use for login?
    * User will login via `/login` route
* Where should the user be redirected after login?
    * User will be redirected to `/users/:id`

### Acceptance Criteria

1. **Given** that I am a logged-out user
    * **When** I'm on the `/login` or `/register` routes
    * **Then** there will be a button that will let me login as a demo user
2. **Given** that I am logged in as the demo user
    * **When** I refresh any page
    * **Then** I should still be logged in

## See all Quests
### As a logged in user, I want to be able to see all of the quests, so that I can know what I can do next.
### Questions

* What quests will a logged in user be able to see on the homepage `/`?
    * A logged-in user will be able to see all the quests anyone has made that are still incomplete.
* How will a user narrow down the quests shown on the homepage?
    * The logged-in user will be able to select a Category from a dropdown to filter results

### Acceptance Criteria

1. **Given** that I am a logged in user
    * **When** I am on the homepage `/`
    * **Then** I should see all the quests that fit into the category selected (defaults to `incomplete`)
2. **Given** that I am a logged in user
    * **When** I am on the homepage `/`
    * **Then** I should be able to choose a Category to narrow the results with a dropdown menu

## Create a Quest
### As a logged in user, I want to be able to make a quest, so that I can keep track of the quests I want to do.
### Questions

* How will a logged in user create a quest?
    * A logged-in user will be able to go to the `/quests/new` route to create a quest
* What will a logged in user see at the `/quests/new` route?
    * A logged-in user will see a form that requires the following fields:
        * Name
        * Description
        * Start Date
        * Deadline
        * XP Value
        * Whether or not the quest is a Raid or Solo
* How will the user submit the new quest?
    * The user will click on a `Create Quest` button on the `/quests/new` route

### Acceptance Criteria

1. **Given** that I am a logged in user
    * **When** I am on any page
    * **Then** I should be able to click a link that directs me to the `/quests/new` route to make a new quest
2. **Given** that I am a logged in user
    * **When** I am on the `/quests/new` route
    * **Then** I should be able to submit a new quest by filling out the required fields and clicking the `Create Quest` button

## Delete a Quest
### As a logged in user, I want to be able to delete my quests, so that I can remove any quests I no longer want to do.
### Questions

* How will a user delete their quests?
    * Users will see a `Delete Quest` button on each of the quests they have made
* Which quests can a user delete?
    * Users will only be able to delete the quests they have created.

### Acceptance Criteria

1. **Given** that I am a logged in user
    * **When** I am on any page that shows some number of quests created by me
    * **Then** I should be able to see `Delete Quest` buttons on the quests that I created
2. **Given** that I am a logged in user
    * **When** I click on a `Delete Quest`
    * **Then** I should see a popup asking me to confirm the deletion of the quest
3. **Given** that I am a logged in user and I have clicked on a `Delete Quest` button
    * **When** I click on the `Confirm` button
    * **Then** the quest I have choosen should get deleted

## Mark a Quest as Completed
### As a logged in user, I want to be able to mark a quest as completed if I have completed all the subquests for it (if any exist), so that I know which quests are done and I can get the XP points.
### Questions

* How will a logged in user mark a quest they have signed up for as completed?
    * The user will be able to click on a `Mark Completed` button
* What happens after the user clicks on the `Mark Completed` button
    * If all the steps are completed, then the quest's status will update to have a `Completed Date` and the user will gain the amount of XP points that was registered with the quest at the time of its creation.

### Acceptance Criteria

1. **Given** that I am a logged in user
    * **When** I click on the `Mark Completed` button on one of my quests and I have completed the requirements for it
    * **Then** the Quest should update to show that it is completed and my XP should increase by the appropriate amount
2. **Given** that I am a logged in user
    * **When** I click on the `Mark Completed` button on one of my quests and I have not completed the requirements for it
    * **Then** the Quests should not update and I should see a message that lets me know that I have not completed the requirements for the quest

## See people signed up for a Quest
### As a logged in user, I want to be able to see who else is doing
### Questions

* 

<!-- ### Acceptance Criteria -->

## See User's Quest
### As a logged in user, I want to be able to see the quests that I have signed up for on my page, so that I can keep track of the quests I want to do.
<!-- ### Questions -->

<!-- ### Acceptance Criteria -->

## See User's XP Status
### As a logged in user, I want to be able to see the amount of XP I currently have, so that I know my level and general quest summary.
### Questions

## See User's Quest Completion Summary
### As a logged in user, I want to be able to see my own quest summary, so that I know how many quests I have completed and how many I have incomplete.

## See the Categories
### As a logged in user, I want to be able to see all the Categories available to me when I create a quest, so that I know what I can categorize my quests as.
