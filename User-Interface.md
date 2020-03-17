![UI](https://user-images.githubusercontent.com/29881336/76466020-09e4d700-63a4-11ea-97ef-49c0666fa115.PNG)
![image](https://user-images.githubusercontent.com/34151463/76809581-87478780-67a8-11ea-9044-e08ed983a876.png)


## Login Page

* Has a Username Input and Password Input

* Login Button
 1. Authentication and Authorization Middleware, take username Input and Password Input, get the user and user access level from session, and check against the user and user access level from a database on the server
2. Login endpoint. Use post request and pass in the data in the post form. Check the incoming user and password against the user and password stored in a database on there server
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
 4. if UN doesn't exist, post UN and pw in db, render Sign UP Confirmation page


** Sign Up Confirmation Page
1. Button to resend email confirmation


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