Epic: As a new user, I need to be able to set up my Esports profile after creating my account.
User Story 1:
As a new user, I want to be able to add personal details to my profile, so that I can complete my account setup.

Acceptance Criteria:
Profile Setup Access:

Given that I have successfully created my account,
When I log in for the first time,
Then I should be prompted to complete my profile with additional details, such as name, birthdate, and contact information.
Mandatory Fields:

Given that I am completing my profile,
When I try to submit the form,
Then the system should verify that all required fields (such as name and birthdate) are completed,
And I should see an error message if any required field is missing.
Successful Profile Completion:

Given that I have entered all required information,
When I submit the form,
Then my profile should be successfully updated,
And I should see a confirmation message that my profile has been completed.
Error Handling for Invalid Data:

Given that I enter invalid data (e.g., an incorrectly formatted phone number),
When I try to submit the form,
Then I should see an error message explaining what needs to be corrected.
