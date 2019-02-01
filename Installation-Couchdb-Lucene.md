## Couchdb-lucene (rnewson)

This is the installation for the rnewson implementation of lucene for Couchdb.<br>

There are some guidelines [here](https://smartregister.atlassian.net/wiki/spaces/Documentation/pages/33259522/CouchDB-Lucene+installation+guideline+for+Full-Text+search)<br>

### Build couchdb-lucene application from sources
1. Checkout the repository by git clone https://github.com/rnewson/couchdb-lucene.git ( Some breakage likely on master for a while. Use 1.1.0 release (https://github.com/rnewson/couchdb-lucene/releases/tag/v1.1.0) if you want stable.)
1. Enter into the application root directory by the command : cd couchdb-lucene
1. Run the command:  mvn install
1. Run the command: mvn
1. Enter into the target folder you will find a tar and a zip folder.

### Install from the kwantu installation environment.
1. The kwantu environment is on our server kwantu10.kwantu.net.
2. The folder is /opt/_installation/couchdb-lucene
3. Copy the file `couchdb-lucene.tar.gz` to the database server where couchdb is running
4. Extract the contents of `couchdb-lucene.tar.gz` to the /opt/couchdb-lucene
5. Copy the startup script `start-couchdb-lucene.sh` to /opt
6. Create the data directory where the index data will be stored: `/usr/local/data/couchdb-lucene`
7. Update the configuration file in `/opt/couchdb-lucene/conf/couchdb-lucene.ini`


