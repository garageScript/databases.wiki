# Database
## Node-Postgres
Node-postgres [click here](https://node-postgres.com/) is used to perform the queries on the tables. 

## Postgres Tables
### User 
![database1](https://user-images.githubusercontent.com/29881336/76583314-1f3a2e00-6496-11ea-8f74-5ae853137617.PNG)

![sessionId](https://user-images.githubusercontent.com/29881336/76664253-e905b880-6540-11ea-9afb-e62ba673253f.PNG)

The User table contains the `id`, `username`, `email`, `databaseId`, `emailToken`, `databaseTypeId`, `emailConfirmed`, `passwordSet` of the user. when a user is created the databaseId and email token empty until email is confirmed and databaseId will also remain null until a database is created. The `databaseId` and databaseTypeId are foreign keys. 

### Database
![database3](https://user-images.githubusercontent.com/29881336/76583322-22cdb500-6496-11ea-9cda-eda9d60e7628.PNG)

The database contains a `name`and the `password` to get access to that database. A user will have to create a password and name for their database once they're signed up. 

### Type
![database2](https://user-images.githubusercontent.com/29881336/76583317-2103f180-6496-11ea-9c09-8cf95e4b6ef6.PNG)

Database type will be linked with the user table and will help us prevent duplicates. The database type table will only require a `name` and unique id (primary key).
