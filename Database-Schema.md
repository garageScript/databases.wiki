# Database
## Node-Postgres
Node-postgres [click here](https://node-postgres.com/) to setup and perform queries on the tables. 

## Postgres Tables
### User 
password will be encrypted with bcrypt
| id | username | password | dbpassword | email | email_confirmation | password_reset | databases (array?) |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | alopez | ##(COEAUO | mywonderful | alopez@wonder.net | raoheuroacheu4 | (empty) | mongodb,postgres |
| 2 | alopez | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | mongodb |
| 3 | alopez | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | neo4j |
| 4 | alopez | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | mongodb, neo4j, postgres |

The User table contains the `id` (primary key), `username`, `password`, `dbpassword`, `email`, `email_confirmation`, `password_reset`, `databases (array?)` of the user. when a user is created the `databaseId` and `emailToken` remains empty until `email` is confirmed and `databaseId` will also remain null until a database is created. The `emailConfirmed` and `passwordSet` will be false initially. The `databaseId` (foreign key) and `databaseTypeId` (foreign key) are foreign keys for the Database and Database Type tables.

### Database
![4](https://user-images.githubusercontent.com/29881336/77126653-1b168f00-6a07-11ea-894e-db3977889667.PNG)

The Database will create a unique `id` (primary key). A database requires a `password` to create and get access to a database. A user will have to create a `password` for their database once they're signed up and login. The `password` will be used to when running the server for that specific database. The `databaseId` in User table is the `id` here. 

### Database Type
![database2](https://user-images.githubusercontent.com/29881336/76583317-2103f180-6496-11ea-9c09-8cf95e4b6ef6.PNG)

Database type will be linked with the User table and will help us prevent duplicates. Otherwise, there would be duplicate text for postgres and mongoDB in the User table. The database type table will only require a `name` and unique id (primary key). The `databaseTypeId` in User table is the `id` here. 
