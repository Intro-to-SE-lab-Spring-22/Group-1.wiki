# Core Feature 1: User Account
## User Story 1: Register New Account
As a user, I want to create an account so that I can access the social media website. 
* Priority: High
* Risk: High
* Story Points: 10
* Acceptance Criteria & Testing: 
    * User needs to provide an email that is not associated with an account, first name, last name, and date of birth
    * User needs to provide a password with a length of at least 6 characters 
    * User needs to submit the information by clicking register

## User Story 2: Login 
As a user, I want to be able to login at any time so that I can access my timeline. 
* Priority: High
* Risk: High
* Story Points: 10
* Acceptance Criteria & Testing: 
    * User needs to provide a registered email
    * User needs to provide the correct, coinciding password that is stored in the database
    * User needs to click Login. A successful login will bring them to their homepage. 

## User Story 3: Delete Account
As a user, I want to be able to delete my account so that I can remove my information from the web application. 
* Priority: High
* Risk: Medium
* Story Points: 7
* Acceptance Criteria & Testing: 
    * User needs to navigate to the user options drop down menu.
    * User needs to click delete account.
    * User needs to confirm that they want to delete their account by clicking "Confirm"
    * A successful delete-account action will delete the user from the database and re-route them to the login page. 

## User Story 4: Edit Account Information
As a user, I want to be able to edit my account information so that it may store accurate or desired information.
* Priority: Medium
* Risk: Medium
* Story Points: 5
* Acceptance Criteria & Testing: 
    * User needs to determine which information they want to change and click the specified field. 
    * User needs to fill the updated information in the provided text box. 
    * A successful attempt at updating the information will change the information in the database and reroute the user to the login page. 
    

## User Story 5: Logout 
As a user, I want to be able to logout of my account so that I can close my session with the website.
* Priority: High 
* Risk: Medium
* Story Points: 5
* Acceptance Criteria & Testing: 
    * User will need to navigate to the account options dropdown menu.
    * User will need to click on the Logout button. 
    * A successful attempt at logging out will clear the local window storage and reroute the user to the login page. 

# Core Feature 2: User Timeline
## User Story 6: Post a Status
As a user, I want to be able to post a status so that I can share what I am thinking.
* Priority: High
* Risk: Medium
* Story Points: 8
* Acceptance Criteria & Testing: 
    * User will type the desired status into the box that says "What's on your mind (user's username)?"
    * User will click share. 
    * A successful attempt will refresh the page with the new, just-shared status at the top. Username and profile picture should be display in the post. 

## User Story 7: Edit a Status
As a user, I want to be able to post a status so that I can change what is on my page.
* Priority: Medium
* Risk: Low
* Story Points: 5
* Acceptance Criteria & Testing: 
    * The user will click on the edit post of their status that they want to update.
    * A new dialog box will pop up with a text box. User should type the updated-status into text box. 
    * User needs to confirm "Yes" to edit the status.
    * An "alert" box that confirms "Yes" will be at the top. The user will need to click OK. 
    * A successful attempt will refresh the page and updated status will be at the top. 

## User Story 8: Delete a Status
As a user, I want to be able to delete a status so that I can control what is on my page.
* Priority: Medium
* Risk: Low
* Story Points: 3
* Acceptance Criteria & Testing: 
    * User will need to navigate to their status that they would like to delete. 
    * User will click delete status. 
    * A confirmation dialog box will pop up to confirm deletion. User needs to click "Yes". 
    * A successful attempt will refresh the page, and the status will no longer be in any user's timeline. It will also be removed from the database. 

# Core Feature 3: Friend Interactions
## User Story 9: Accept a Friend Request
As a user, I want to be able to accept friend requests so that I can connect with other peers.
* Priority: Low
* Risk: Low
* Story Points: 3
* Acceptance Criteria & Testing: 

## User Story 10: Send a Friend Request
As a user, I want to be able to send friend requests so that I can grow my network.
* Priority: Low
* Risk: Low
* Story Points: 10
* Acceptance Criteria & Testing: 

## User Story 11: Like a Friend's Post
As a user, I want to be able to like a friend's post so that I can show support.
* Priority: Low
* Risk: Low
* Story Points: 5
* Acceptance Criteria & Testing: 
    * User will need to navigate to the status that they would like to interact with. 
    * User will need to click the "like" button shaped like a circle and a thumbs up. 
    * A successful attempt will increase the number of people like this post by 1. 

## User Story 12: Comment on Friend's Post
As a user, I want to be able to comment on a friend's post so that I can share my thoughts.
* Priority: Medium
* Risk: Low
* Story Points: 4
* Acceptance Criteria & Testing: 
    * User will need to navigate to the status that they would like to interact with. 
    * User will type what they would like to comment in the text box that says "Make a comment on (post's username) post?"
    * User needs to click on the "Submit your comment" button.
    * A successful attempt at this will generate the comment underneath the line below the submit your comment button. 

## User Story 13: Share a Friend's Post
As a user, I want to be able to share a friend's post so that it will be viewable on my profile.
* Priority: Medium
* Risk: Medium
* Story Points: 7
* Acceptance Criteria & Testing: 
    * User will need to navigate to the status that they would like to share. 
    * User will click on the "Share" button in the top right corner of the post. 
    * A dialog box will appear to confirm that the user wants to share the status. User needs to click "Yes"
    * A successful attempt at sharing a status will alert the user, refresh the page, and will appear as the user's post at the top of the page. 
