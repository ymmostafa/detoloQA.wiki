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
* Verify the user ability to create claims of all the types when clicking on "Neue Kostenerstattung" button>> the user should be able to see & use all the claims' types available for the used account.

## Step 3. Research the claim upload for the teeth cleaning and write the test cases!
* The user should be able to upload the claim by clicking on the "Add/+" button.
* The user should be able upload the claim by drag & drop the claim file to the upload area.
* The user should be able to upload all the supported files types & formats supported for the claim. 
* The user should be able to upload any claim file with size less than or equal the max supported file size.
       > 1- The hint written in the upload area doesn't mention the supported file types [PDF, images,....] & the supported file formats [if image, png, jpg,.....]or even the max. supported file size)>> this needs to be added as an improvement.
         2- The max. allowed number of claim files is not mentioned on the hint which needs to be as an improvement also. 
* The user shouldn't be able to upload claim file in an unsupported format.>> the website should fire a message that "The uploaded claim file doesn't meet the supported specifications" with mentioning what are those specifications or highlighting the those specs (in case they will be mentioned in the page).
* The user shouldn't be able to upload claim file in a size more than the supported one.>> (same expected result as the previous one).
* The user should be able to upload several files for the current claim or reimbursement (as long as they meet the supported files rules).
* The user should be able to remove or add files as long as the upload is not confirmed (before clicking on the "Weiter" button).
* The user shouldn't be able to provide any characters except for numbers in the "Date of the document" screen.>> Either not to enable the user to write or don't activate the "Weiter" button after providing wrong characters.
* The user shouldn't be able to continue in case of providing wrong date (wrong dates examples: "00/00/0000", "11/11/1111", "55/55/5555", "10/10/12345" ).>> the website should fire a message requesting the user to provide a valid date.
* The user shouldn't be able to provide an invalid claim date (as per my understanding, there are 2 types of invalid claim date:1- a future date [as the claims are most probably for something already done os it can't be in the future]. 2- A date in a closed financial year/financial period)
* Apply the 2 previous TCs on the "First day of treatment" page.
* The date of the claim should be retrieved if the user selected the "Vorheriges Datum übernehmen" box.
* The "Claim Amount" page should be validated against the numbers data types >> the page should accept only numbers & not alphabets or special characters.
* The "Dentist name" screen should enable filter the user according to the user's provided letters.
* The user shouldn't be able to enter a new dentist in the dentist name screen but only select from the list of dentisits.
* All the provided data during the claim adding process should be listed in the "Confirmation page".
* The user should be able to review/edit the data provided for any of the claiming process in the "Confirmation page".
* The modifications performed by the user should be present in the "Confirmation page" & the old data shouldn't be there anymore.
   >> It would be better if we get the user back to the "Confirmation page" after editing any of the claiming steps instead of forcing to go through the same workflow again.
* After completing the claim addition process, the user should be able to see the details/status of his claim under "Meine Kostenerstattungen" page.
* Navigating back using the "Zurück" button then forward using the "Weiter" button should keep the data provided (including the uplaoded files) before navigating back (general point, in all pages).



