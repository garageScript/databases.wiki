## Login Page

* Has a Username Input and Password Input

* Login Button
 - takes username Input and Password Input, sends post request with login info in JSON form to database, checks if username 
   and password match
 - cookies authentication (secondary feature)
 - if Username / password mach, render the database directory page
 - if Username / password don't match, alert credentials don't match

* Sign Up Button
 - renders sign up page


## Sign Up Page

* Has a username input
 - use lodash for timing to check username length requirements

* Has Password Input
- use lodash for timing to check password requirements

* Sign Up Button
 - Takes UN and PW input
 - Sends post request to db, checks if UN exists in db
 - if UN exists, alert user to enter new UN
 - if UN doesn't exist, post UN and pw in db, render Database Directory Page


## Database Directory Page

* displays databases created by user

* Logout Button
 - Changes status of user to logged out
 - renders login page

* New Database Button
 - renders Create Database Page


## New Database Page

* Has inputs for Database Name and Database type

* Create Database Button
 - Depending on DB type, create that database using the db name
 - post DB, get list of active DB and render Database directory page 