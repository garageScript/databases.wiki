# Database
## Node-Postgres
Node-postgres [click here](https://node-postgres.com/) to setup and perform queries on the tables. 

## Postgres Tables
### User 
![1](https://user-images.githubusercontent.com/29881336/77126299-e1915400-6a05-11ea-894e-2bb73df5becd.PNG)
![2](https://user-images.githubusercontent.com/29881336/77126313-ece47f80-6a05-11ea-8604-9ca6c7a666f1.PNG)

The User table contains the `id` (primary key), `username`, `email`, `databaseId`, `emailToken`, `databaseTypeId`, `emailConfirmed`, `passwordSet` of the user. when a user is created the `databaseId` and `emailToken` remains empty until `email` is confirmed and `databaseId` will also remain null until a database is created. The `emailConfirmed` and `passwordSet` will be false initially. The `databaseId` (foreign key) and `databaseTypeId` (foreign key) are foreign keys for the Database and Database Type tables.

### Database
![4](https://user-images.githubusercontent.com/29881336/77126319-f0780680-6a05-11ea-8caf-b1d28bb752f4.PNG)

The Database will create a unique `id` (primary key). A database requires a `password` to create and get access to a database. A user will have to create a `password` for their database once they're signed up and login. The `password` will be used to when running the server for that specific database. The `databaseId` in User table is the `id` here. 

### Database Type
![database2](https://user-images.githubusercontent.com/29881336/76583317-2103f180-6496-11ea-9c09-8cf95e4b6ef6.PNG)

Database type will be linked with the User table and will help us prevent duplicates. Otherwise, there would be duplicate text for postgres and mongoDB in the User table. The database type table will only require a `name` and unique id (primary key). The `databaseTypeId` in User table is the `id` here. 
