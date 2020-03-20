# Database
## Node-Postgres
Node-postgres [click here](https://node-postgres.com/) to setup and perform queries on the tables. 

## Postgres Tables
### User 
![1](https://user-images.githubusercontent.com/29881336/77126647-15b94480-6a07-11ea-92f0-25f4d6c4a741.PNG)
![2](https://user-images.githubusercontent.com/29881336/77126649-17830800-6a07-11ea-9dc0-44144e84d342.PNG)

The User table contains the `id` (primary key), `username`, `email`, `databaseId`, `emailToken`, `databaseTypeId`, `emailConfirmed`, `passwordSet` of the user. when a user is created the `databaseId` and `emailToken` remains empty until `email` is confirmed and `databaseId` will also remain null until a database is created. The `emailConfirmed` and `passwordSet` will be false initially. The `databaseId` (foreign key) and `databaseTypeId` (foreign key) are foreign keys for the Database and Database Type tables.

### Database
![4](https://user-images.githubusercontent.com/29881336/77126653-1b168f00-6a07-11ea-894e-db3977889667.PNG)

The Database will create a unique `id` (primary key). A database requires a `password` to create and get access to a database. A user will have to create a `password` for their database once they're signed up and login. The `password` will be used to when running the server for that specific database. The `databaseId` in User table is the `id` here. 

### Database Type
![database2](https://user-images.githubusercontent.com/29881336/76583317-2103f180-6496-11ea-9c09-8cf95e4b6ef6.PNG)

Database type will be linked with the User table and will help us prevent duplicates. Otherwise, there would be duplicate text for postgres and mongoDB in the User table. The database type table will only require a `name` and unique id (primary key). The `databaseTypeId` in User table is the `id` here. 
