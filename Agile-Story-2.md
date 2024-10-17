Epic:
As a registered user, I need to be able to log into my Esports page account.

User Story:
As a registered user, I want to log into my account with my username and password so that I can access my MGM Rewards benefits.

Acceptance Criteria:

Valid Username and Password:

Given that I am on the login page,
When I enter my valid username and password,
Then I should be successfully logged in and redirected to my account dashboard.
Invalid Username or Password:

Given that I am on the login page,
When I enter an invalid username or password,
Then I should receive an error message indicating that the login information is incorrect,
And I should remain on the login page without being logged in.
Locked Account after Multiple Failed Attempts:

Given that I enter the wrong password 5 times,
Then my account should be temporarily locked,
And I should receive a message explaining that my account is locked and to try again later or reset my password.
Forgot Password:

Given that I am on the login page,
When I click on "Forgot Password",
Then I should be redirected to the password reset page,
And I should be able to initiate the password recovery process by entering my email address.
Session Management:

Given that I am logged in,
When I close my browser or remain inactive for 30 minutes,
Then I should be automatically logged out and required to log in again to access my account.
