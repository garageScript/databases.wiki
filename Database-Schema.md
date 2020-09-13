# Database
## Node-Postgres
Node-postgres [click here](https://node-postgres.com/) to setup and perform queries on the tables. 

## Postgres Tables
### User 
| id | username | password | dbpassword | email | email_confirmation | password_reset | databases (array?) |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | alopez | ##(COEAUO | mywonderful | alopez@wonder.net | raoheuroacheu4 | (empty) | mongodb,postgres |
| 2 | paul   | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | mongodb |
| 3 | kimong | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | neo4j |
| 4 | song   | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | mongodb, neo4j, postgres |

### Column Descriptions
* `id`: Primary key
* `username`: string > 1 characters
* `password`: Encrypted and salted with bcrypt
* `dbpassword`: Stored in plain text string
* `email`: Stored in plain text string
* `email_confirmation`: 
* `password_reset`: token string encrypted by server secret. We encrypt it with user's email and expiration timestamp (24 hours) for security.
* `databases`: comma separated string of the databases we support. To allow for unlimited growth, use TEXT data type. 

Indexes - Create indexes on these columns to make lookups fast.
* email: users are logging in with email

# MongoDB
* [How to create admin user](https://docs.mongodb.com/manual/tutorial/enable-authentication/)