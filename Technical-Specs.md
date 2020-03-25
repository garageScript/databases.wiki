# Intro
This page shows the technology stack that our app uses

* [Passport](http://www.passportjs.org/docs/username-password/) - Used for handling user signup, login, and user sessions. 
  * We picked this because in the future we may want to support other providers like Github, Google, etc.
* [Validator.js](https://github.com/validatorjs/validator.js) - Used for validating user inputs like email, username, etc.
* [expressJS](https://expressjs.com/) - Used to power our backend http server. 
* [becrypt](https://www.npmjs.com/package/bcrypt) - Encrypting and salting user provided credentials
* [Sequelize](https://sequelize.org/v5/) - For managing our database model
* [node-postres](https://node-postgres.com/api/client) - We need this to create users in the PostGres service. Sequelize seems to help us maintain our application database, does not seem help us create new databases and allocate new users within PostGres.
* [Bootstrap](https://getbootstrap.com/) - Opensource UI framework. Our alternative was [Tailwind UI](https://tailwindui.com/pricing) but we don't want our users to clone our repo and can't run the app because they don't have Tailwind UI licenses.
* TODO - Find MailGun's npm module for sending email
* TODO - Find MongoDB's npm module for creating new database and user accounts
* TODO - Find Neo4J's npm module for creating new database and user accounts

Under the hood
* [Postgres](https://www.postgresql.org/docs/12/index.html) - Our main database.
  * Used under the hood by either `pg` or `sequelize` npm modules.
* [NodeJS](https://nodejs.org/en/) - To power our application
* [mongoDB](https://www.mongodb.com/) - Our example NOSQL database
* [Neo4J](https://neo4j.com/) - Our example graph database
* [MailGun](https://www.mailgun.com/) - For sending emails

Testing
* [Jest](https://jestjs.io/docs/en/getting-started) - Unit & Integration Testing
* [cypress](https://www.cypress.io/) - Functional test