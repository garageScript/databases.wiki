# Database
## Node-Postgres
Node-postgres [click here](https://node-postgres.com/) to setup and perform queries on the tables. 

## Postgres Tables
### User 
password will be encrypted with bcrypt
| id | username | password | dbpassword | email | email_confirmation | password_reset | databases (array?) |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | alopez | ##(COEAUO | mywonderful | alopez@wonder.net | raoheuroacheu4 | (empty) | mongodb,postgres |
| 2 | paul   | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | mongodb |
| 3 | kimong | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | neo4j |
| 4 | song   | ##(COEAUO | mywonderful | alopez@wonder.net | (empty) | (empty) | mongodb, neo4j, postgres |

The User table contains the `id` (primary key), `username`, `password`, `dbpassword`, `email`, `email_confirmation`, `password_reset`, `databases (array?)` of the user. 