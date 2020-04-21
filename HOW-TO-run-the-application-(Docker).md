# Application Components
* **MongoDB** Database
* **Node** api
* **React** webapp
## Dockerfile 
Each application component has its own dockerfile inside the folder. The following commands can be used to start each of the containers:
```bash
# MongoDB container
docker run -d -p 27017:27017 --name mongodb mongo:latest
# api container
cd ./manor-d2d-api
docker build --tag manord2dapi:1.0 .
docker run -d -p 5000:5000 ---name manord2dapi manord2dapi:1.0
# webapp container
cd ./manor-d2d-ui
docker build --tag manord2dui:1.0 .
docker run -d -p 3000:3000---name manord2dui manord2dui:1.0
``` 
## docker-compose
The `docker-compose.yaml` contains containers for each of the application components. The following command can be used to run the application:
```bash
docker-compose up -d --build
```
