Epic:
As a new user, I need to be able to create a username and password for my esports site.

User Story 1:
As a new user, I want a simple registration process so that I can easily create my MGM Rewards account.

Acceptance Criteria:

Username Uniqueness:

Given that I am on the registration page,
When I enter a username,
Then the system should verify that the username is unique, and
Then if the username already exists, I should receive a message to choose another username.
And the unique username should be added to the database upon successful registration.
And the username must be between 5 and 20 characters long.
Password Requirements:

Given that I am on the registration page,
When I create a password,
Then the password must meet the following requirements:
At least one uppercase letter.
At least one lowercase letter.
At least one number.
At least one special character (such as !, @, #).
And if the password does not meet these criteria, an error message should be displayed explaining the requirements.
And the password must be between 8 and 16 characters long.
