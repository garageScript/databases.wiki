Follow [these steps](https://neo4j.com/docs/operations-manual/current/installation/linux/debian/#debian-installation)

1) Install java on your machine. The commands for this may be different depending on operating system.
2) Install neo4j
   `sudo apt-get install neo4j=VERSION_NUMBER`
   * Don't trust the version number it says on the installation guide. Always look up online to make sure you are using the latest version.

3) After you have installed neo4j, you need to grant admin rights to the `neo4j` user. Or else no one has admin rights. Go [here](https://neo4j.com/docs/operations-manual/current/configuration/password-and-user-recovery/) and follow steps
   * At the time of this guide, the command to grant a role to a user is wrong. The correct command is `GRANT role admin TO neo4j`; 