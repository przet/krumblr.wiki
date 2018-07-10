1. Sign in/sign up
User will have the option to either sign up if they don't haven't before, or sign in if they are returning users. Mixing the model and controller perspectives for now, this suggests at least the following behaviors which we can write up with RSpec (where controller and model RSpec files will be in their own folder)
* If selects to sign up, their first name, last name and email will be stored in the database, but only if the _email_ is unique in the database - otherwise throw an error to the user. The former is for the model, the latter for controller aspect.
* If user selects to log in as an existing user, their email will be checked in the database. If its a match (and the password provided is correct), user is logged in. Else, prompt for user to sign up.




