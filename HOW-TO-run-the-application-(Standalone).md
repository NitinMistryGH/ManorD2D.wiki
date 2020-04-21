# Application Components
* **MongoDB** Database
* **Node** REST api
* **React** Webapp
## Running the Database
1. Start the Mongo Daemon (this will start the mongo server):
```bash
# Windows
C:\path\to\mongodb\bin\mongod.exe
# Mac OS
~/mongodb/bin/mongod
# Linux
./path/to/mongodb/bin/mongod
```
2. Start a Mongo Shell (connect to the mongo server):
```bash
# Windows
C:\path\to\mongodb\bin\mongo.exe
# Mac OS
~/mongodb/bin/mongo
# Linux
./path/to/mongodb/bin/mongo
```
## Running the REST api
In a terminal, run the following commands:
```bash
# Change to the REST api folder
cd ./manor-d2d-api
# Start the application
node index.js
```
## Running the Webapp
In a terminal, run the following commands:
```bash
# Change to the webapp folder
cd ./manor-d2d-ui
# Start the application
npm start
```