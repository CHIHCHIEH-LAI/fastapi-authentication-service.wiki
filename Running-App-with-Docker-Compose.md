# Running App with Docker Compose
This guide explains how to use Docker Compose to run a containerized application with separate MySQL database service. The application and database services are defined in the [docker-compose.yml](https://github.com/CHIHCHIEH-LAI/fastapi-authentication-service/blob/main/docker-compose.yml) file.

## Prerequisites
Before you begin, ensure you have the following installed:

- `Git`: Ensure Git is installed on your machine. If not, you can download and install it from Git's official site.
- `Docker`: Download and install Docker from Docker's official website.
- `Docker Compose`: Typically installed with Docker Desktop for Windows and Mac, but may require separate installation on Linux.

## Getting Started
1. Clone the Repository 

This command downloads the project files into a directory named fastapi-authentication-service and changes into that directory.
```
git clone https://github.com/CHIHCHIEH-LAI/fastapi-authentication-service.git
cd fastapi-authentication-service
```

2. Review the Project Structure 

Make sure the project directory is structured properly. Here is an overview
```
|-- docker-compose.yml # The Docker Compose configuration file.
|-- db/
    |-- init.sql       # SQL script to initialize the database schema
```
Other files in the repo are not needed.

## Running the Containers
1. Start the Services 

Run the following command in the directory containing docker-compose.yml to start all configured services:
```
docker compose up
```
This command pulls the necessary Docker images and starts the containers.

2. Access the Application Docs 

After the containers have started, access the FastAPI application docs via:
```
http://localhost:8000/docs
```

3. Manage the Services

To stop all services without removing them:
```
docker compose stop
```
To restart the services:
```
docker compose restart
```
To stop and remove all related Docker containers, networks, and volumes:
```
docker compose down
```

## Troubleshooting
- `Port Conflicts`: Ensure no other service is using the ports specified in docker-compose.yml.