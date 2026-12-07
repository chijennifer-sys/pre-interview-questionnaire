# CHI Summer 2027 questionnaire lookup page

This is the link CHI sends to Summer 2027 students.

A student types their first name, last name and birth date. The page asks the CHI lookup script which questionnaire is theirs and opens the right Google Form with their job code filled in.

It lives here, outside Google Apps Script, because the script.google.com address fails with "Sorry, unable to open the file at this time" when a browser is signed in to more than one Google account. This page involves no Google sign-in.

The page stores nothing. If the lookup script is redeployed with a new address, update `API_URL` in `index.html`.
