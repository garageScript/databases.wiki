# Intro

Information about production app servers

# General notes
When generating passwords, use a tool like [passwordsgenerator.net](https://passwordsgenerator.net/) to generate strong passwords!

## PostgreSQL setup
* Create user with ability to create databases and other users:
  * `create user learndb with password 'wQhw6XHxacds9sX4' CREATEDB CREATEROLE;`
* Create a database with the user as owner
  * `create database learndb owner learndb;`