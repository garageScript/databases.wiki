## Login Page
![alt text](https://docs.google.com/presentation/d/1bk_BsbVcZFeWuymsMEg8sJisGQInMGT3dJqVkORQEa8/edit#slide=id.g81483ca1ab_0_26 "Logo Title Text 1")

* Has a Username Input and Password Input

* Login Button
 1. takes username Input and Password Input, sends post request with login info in JSON form to database, checks if 
    username and password match
 2. cookies authentication (secondary feature)
 3. if Username / password mach, render the database directory page
 4. if Username / password don't match, alert credentials don't match

* Sign Up Button
 1. renders sign up page


## Sign Up Page

* Has a username input
 1. use lodash for timing to check username length requirements

* Has Password Input
1. use lodash for timing to check password requirements

* Sign Up Button
 1. Takes UN and PW input
 2. Sends post request to db, checks if UN exists in db
 3. if UN exists, alert user to enter new UN
 4. if UN doesn't exist, post UN and pw in db, render Database Directory Page


## Database Directory Page

* displays databases created by user

* Logout Button
 1. Changes status of user to logged out
 2. renders login page

* New Database Button
 1. renders Create Database Page


## New Database Page

* Has inputs for Database Name and Database type

* Create Database Button
 1. Depending on DB type, create that database using the db name
 2. post DB, get list of active DB and render Database directory page 