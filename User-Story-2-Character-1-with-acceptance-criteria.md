User Story 2:
As a registered user, I want to be able to change my password, so that I can maintain the security of my account.

Acceptance Criteria:
Access to Password Change:

Given that I am logged into my account,
When I navigate to my account settings,
Then I should see an option to change my password.
Password Change Requirements:

Given that I want to change my password,
When I enter my new password,
Then the system should verify that it meets the following criteria:
At least one uppercase letter,
At least one lowercase letter,
At least one number,
At least one special character,
And is between 8 and 16 characters long.
Password Update Confirmation:

Given that I have entered a valid new password,
When I confirm the password change,
Then I should see a message that my password has been successfully updated,
And I should be logged out and required to log in again with my new password.
Error Handling for Invalid Passwords:

Given that I enter a password that does not meet the criteria,
When I try to save the password,
Then I should see an error message explaining the password requirements.
