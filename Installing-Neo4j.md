# Steps to install neo4j in your pc(Ubuntu)
## Installing Neo4j

### 1)First we’ll add the repository key to our keychain.

wget --no-check-certificate -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -

### 2)Then add the repository to the list of apt sources.

echo 'deb http://debian.neo4j.org/repo stable/' | sudo tee /etc/apt/sources.list.d/neo4j.list

### 3)Finally update the repository information

sudo apt update
### 4)now Install Neo4j

sudo apt install neo4j

* The server should have started automatically or you can start it with

sudo service neo4j start

* If necessary the server can be stopped with

sudo service neo4j stop