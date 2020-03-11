# Databases
Three database implementations will be covered here. 
##  Postgres
### Create database for user
Creating a database for a user requires sending a request to a server to create a new database. The library implemented here is node-postgres which allows for using postgres commands in a string. Once the database is created a user can freely create tables.
### Delete database 
They will not have the ability to delete their own database, for that they will need to use our service which will give them the ability using our admin user. 
### Delete user
A user will not have the ability to delete themselves they will again need admin access through our UI. 
### General usage
