# Research & Testcases preparation
## Step 1. Login to the beta server
### In the "Login" screen
* Click on the "Anmeldelink senden" without providing data >> The website should fire a message asking the user to provide a valid email
* Click on the "Anmeldelink senden" with wrong email (an email that is not linked to an account) >> The website should fire a message asking the user to provide a valid email.
* Click on the "Anmeldelink senden" with a valid email but without checking the "Login-Daten merken" checkbox >> The user should receive one time login link through an email.
* Click on the "Anmeldelink senden" with a valid email with checking the "Login-Daten merken" checkbox >> 
> 1. The user should receive one time login link through an email.
> 2. The user should be remembered (not asked to go through the login process) when navigating to the same page again.
### In the "Birth Date" screen
* Click on the "Login" button without providing any data >> The website should fire a message asking the user to provide a valid date of birth.
* Click on the "Login" button while providing a birth date that not matching the user >> The website should fire a message asking the user to provide a valid date of birth.
* Click on the "Login" button while providing a valid birth date (matching the user) >> The website should fire a message asking the user to provide a valid date of birth.

## Step 2. Select teeth cleaning as a claim category
* Verify the user ability to navigate between the account tabs>> the user should be able to navigate freely between the tabs & perform all the functions allowed to the used account type.
* Verify the user ability to skip the info introduction for the "Kostenerstattungen" >> the user should be navigated (redirected) to the next page directly.
* Verify the user ability to check all info introduction steps for the "Kostenerstattungen" >> the user should be navigated (redirected) to the next page after checking the last step of the info introduction.
* Verify the user ability to create claims of all the types when clicking on "Neue Kostenerstattung" button>> the user should be able to see & use all the calims' types available for the used account.

## Step 3. Research the claim upload for the teeth cleaning and write the test cases!

