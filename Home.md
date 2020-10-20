# Introduction
This app helps users acquire databases quickly so they can learn it. 
To familiarize yourself, start with the [User Interface](https://github.com/garageScript/databases/wiki/User-Interface)

# Sprint Updates
Mondays at 3pm PST at on [Google Hangouts](https://hangouts.google.com/call/J-jfy9otHgnSPBlvg1S6AEEE).
Sprint names are named after scientists, from A to Z

# October 27, 2020 [Sergei Winogradsky](https://www.famousscientists.org/sergei-winogradsky/)
* Good Readme
* Docker image - come with all the databases.
* MongoDB
* Integration Doc - db ppl to add their db into our service.
* MISC - Content
  * User Onboarding - Email Problems (Outlook, yahoo) - sz
  * [In progress board](https://github.com/garageScript/databases/projects/1)

# October 5-20, 2020 [Leonardo Da Vinci](https://en.wikipedia.org/wiki/Leonardo_da_Vinci)
* ArangoDB Complete!

# September 28, 2020 [Harold Urey](https://www.famousscientists.org/harold-urey/)
* [Launched](https://news.ycombinator.com/item?id=24554675) - 
* 11 PRs
  * Link, text, and credential cleanup for the launch.
  * Working ElasticSearch
  * HN Launch banner
  * See and create databases w/o login
  * Code highlighting
  * Refactored databases page to avoid code duplication
  * Update Readme.
* Finish other databases - Wrapped up ElasticSearch & Postgres.
* Remove Neo4J - replaced with arangodb.
* Setup Arangodb

# September 21, 2020 [Nikola Tesla](https://en.wikipedia.org/wiki/Nikola_Tesla)
1 PR merged - We now have analytics.
Launch on HN in 15 hours! ( September 22, 2020 at 7am )

# September 14, 2020 [Erwin Schrödinger](https://en.wikipedia.org/wiki/Erwin_Schr%C3%B6dinger)
* End to end Postgres Works - soft launch.
* 3 PRs - Postgres complete. Started Elastic Search and MongoDB

# September 7, 2020 [Ernest Rutherford](https://en.wikipedia.org/wiki/Ernest_Rutherford)
* 7 PRs merged
  * Conditional create postgres
  * Working postgres end to end!
* Try Postgres DB

# August 31, 2020 [Blaise Pascal](https://www.famousscientists.org/blaise-pascal/)
* 3 PRS
  * Fix Pg module (solves bug with node 14)
  * Neo4J Service
  * ElasticSearch DB

# August 24, 2020 [Robert Oppenheimer](https://en.wikipedia.org/wiki/J._Robert_Oppenheimer)
* Goal: Allow c0d3.com students to try out PostGres Database / Tutorial + Get Feedback.
* Blockers:
  * ~~remove setdb page~~
  * ~~[bug] - after setting password, user is not logged in~~
  * ~~Prefill in markdown~~
  * ~~Create Database Button (conditional)~~
  * ~~Indentation fixes.~~

# August 17, 2020 [Isaac Newton](https://en.wikipedia.org/wiki/Isaac_Newton)
* 1 PR - create database button

# August 10, 2020 [Samuel Morse](https://www.famousscientists.org/samuel-morse/)
* 3 PRs
  * bug - connect to postgres port issue.
  * consistent landing pages
  * easier signup process without username

# August 3, 2020 [Ada Lovelace](https://en.wikipedia.org/wiki/Ada_Lovelace)
* 3 PRS Merged
  * Create Postgres Account
  * Routing

# July 27, 2020 [Johannes Kepler](https://en.wikipedia.org/wiki/Johannes_Kepler)
* 6 PRs
  * Display signup errors 
  * Functional setDBPassword
  * Postgres Tutorial Page
  * Fixed issue where users are falsely logged in just by requesting for a resetPasswordEmail.

# July 20, 2020 [John Jameson](https://en.wikipedia.org/wiki/Jameson_Irish_Whiskey)
* 9 PRs
  * Landing page, Database page, reset password page, 
  * Fix signin, signup bugs.
  * Signout functionality

# July 13, 2020 [Keisuke Ito](https://www.famousscientists.org/keisuke-ito/)
* 4 PRs
  * Add User Sessions
  * EJS Partials
  * Lowercase username and email user inputs

# July 6, 2020 [Hippocrates](https://en.wikipedia.org/wiki/Hippocrates)
* Goal - Core User Experience
* 3 PRs
  * Fix PG Module (remove unsupported commands to get the functions to work)
  * Signup Page (with issues)
  * Set DB Page

# June 29, 2020 [Galileo Galilei](https://en.wikipedia.org/wiki/Galileo_Galilei)
* 4 PRs
  * Signin UI
  * Continuous Integration (CI) - Continuous Deployment (CD) Complete
  * Database Content - Postgres

# June 22, 2020 [Benjamin Franklin](https://en.wikipedia.org/wiki/Benjamin_Franklin)
- 0 PRs
- [Postgres Content](https://github.com/garageScript/databases/issues/97)

# June 15, 2020 [Albert Einstein](https://en.wikipedia.org/wiki/Albert_Einstein)
Most productive sprint in the history of this project, 9 PRs merged!
* Majority of the API functionality is complete (Signup, Login, logout, delete user, reset password). 
* API Response codes are standardized.
* Front End Integration tests are setup, which kicks off this sprint to build out the Front End

This sprint's goal is to build Front End and write out content for students to learn about the different databases that are used in production: PostGres, MongoDB, Neo4j. Each Database covers a different spectrum: SQL DB, NOSQL DB, Graph DB, respectively.

# June 8, 2020 [Charles Darwin](https://en.wikipedia.org/wiki/Charles_Darwin)
* 0 PRs merged

# June 1, 2020 [Anders Celcius](https://www.biography.com/scientist/anders-celsius)
* New student! Alice
* 6 PRs merged
  * Start / Stop server
  * setDBPassword function
  * Signup function completely working

# May 25, 2020 [George Berkeley](https://en.wikipedia.org/wiki/George_Berkeley)
* 3 PRs merged
  * setDBPassword function
  * sendPasswordReset Email function
  * userSignup

# Sprint Kickoff (Scientists)! [Aristotle](https://en.wikipedia.org/wiki/Aristotle)
* 4 PRs merged
  * Signup / login helper functions + validations
  * SQL injection security bug fix

---

# ZML - May 11
* 1 PR merged in - [Mailer module complete](https://github.com/garageScript/databases/pull/41)

# YAML - May 4
* 1 PR merged in - [Logger update, takes in more arguments](https://github.com/garageScript/databases/pull/38/files).

# XML - April 27
* 1 Pr merged in - Readme update

# [Wolfram Language](https://en.wikipedia.org/wiki/Wolfram_Language) - April 20
* 3 Prs
* Logging Module! [Documentation](https://github.com/garageScript/databases/wiki/Logging-Module)

# [VimScript](https://en.wikipedia.org/wiki/Vim_(text_editor)#Vim_script) - April 13
* 1 PR merged - precommit and prepush hooks.

# [UnrealScript](https://en.wikipedia.org/wiki/Unreal_Engine#UnrealScript) - April 6
* Code coverage - 100%
* 1st PR Merged!

# Typescript - March 30, 2020
* 0 Merge. Sync / Discussion
* [Technology specs doc](https://github.com/garageScript/databases/wiki/Technical-Specs)

# Swift - Mar 23, 2020
* Finished [UX Spec](https://github.com/garageScript/databases/wiki/User-Interface)
* Finished [API design](https://github.com/garageScript/databases/wiki/Routes-and-APIs)
* Finished [Database Design](https://github.com/garageScript/databases/wiki/Database-Schema)

# Rust - Mar 16, 2020
* Project Kickoff! Updates will be on this WIKI Page