User Story 2:
As a new user, I want to be able to upload a profile picture, so that I can personalize my Esports account.

Acceptance Criteria:
Upload Profile Picture:

Given that I am logged into my account,
When I navigate to the profile picture section,
Then I should see an option to upload an image from my device.
Image File Requirements:

Given that I am uploading a profile picture,
When I select an image,
Then the system should verify that the file is a valid image format (e.g., .jpg, .png),
And the image file size should not exceed 5MB.
Successful Image Upload:

Given that I have selected a valid image,
When I upload the image,
Then the profile picture should be successfully added to my account,
And I should see the new picture displayed on my profile page.
Error Handling for Invalid Files:

Given that I try to upload an invalid file (e.g., unsupported format or too large),
When I attempt the upload,
Then I should see an error message explaining the file requirement