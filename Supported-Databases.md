# Databases

* [PostgreSQL](https://www.postgresql.org/) - World's most advanced database.

# Disqualified
* [Neo4j](https://neo4j.com/) - We started our GraphQL journey with Neo4j. Unfortunately, we realized after integration that their database does not support role based management unless you have an enterprise license key. Since our users should not interfere with other user's database, community version does not fit our needs. We had to look at alternatives like [cayley](https://cayley.io/) and [ArangoDB](https://github.com/arangodb/arangodb)