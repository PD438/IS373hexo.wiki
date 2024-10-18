Epic: As a registered user, I need to be able to securely manage my account settings and personal information on my Esports page.
User Story 1:
As a registered user, I want to be able to update my profile information, so that my personal details stay accurate and up-to-date.

Acceptance Criteria:
Profile Update Access:

Given that I am logged into my account,
When I navigate to my account settings,
Then I should see an option to edit my profile details (such as name, email, and contact information).
Profile Update Process:

Given that I want to update my profile,
When I enter new information in the relevant fields,
Then I should be able to save the changes and see a confirmation message that my profile has been successfully updated.
Error Handling for Invalid Information:

Given that I enter invalid information (e.g., an incorrectly formatted email address),
When I try to save the changes,
Then I should receive an error message explaining what needs to be corrected,
And the changes should not be saved until the issue is resolved.
Successful Changes in the Database:

Given that I have updated my profile,
When I log out and log in again,
Then the changes should be reflected in my account.