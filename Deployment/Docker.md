# Docker File

**Instruction for creating a Docker image.**

# Docker Image

**Collections of file systems and metadata** stored in a Docker image.

Docker images are stored in a **Docker registry** such as **Docker Hub**.

Docker Hub contains a Docker Repository which contains the multiples of Docker images with a different version of the same application.

```text
Docker Hub
  |
  |-- Vrajesh's Account
        |
        |-- User Service Repository
        |       |
        |       |-- User Service Image:1.0
        |       |-- User Service Image:1.1
        |       |-- User Service Image:2.0
        |
        |-- Order Service Repository
                |
                |-- Order Service Image:1.0
                |-- Order Service Image:1.1
                |-- Order Service Image:2.0
```

Docker image contains multiples of layers. Layer is a read-only file system.

When we download a Docker image with an another version of the same application, Docker will only download the layers which are not present in the local machine.

Base layer is a linux distribution such as Ubuntu.

# Docker Container

**A running instance of a Docker image**.

`<image_name>` comes from registery such as Docker Hub.

# Docker Commands

## docker pull <image_name>

Pull a docker image.

## docker start <image_name>

Start a docker container.

## docker run <image_name>

Create a new container from a given image.

`docker pull` + `docker start`

### docker run -p <host_port>:<container_port> <image_name>

Run a docker conatiner with a host port.

### docker run -d <image_name>

Run a docker image in a detached mode.

### docker run --name <docker_name>

Run a docker container with a provided docker name.

And we can perfrom an operation using `<docker_name>`.

## docker ps

Gives all the running docker containers.

### docker ps -a

Gives all the running and stopped containers.

## docker stop <container_id>

Stop a running docker container.

## docker start <container_id>

Start a container again.

# Container Port vs Host Port

Container port is inside the container & Host port is on your computer.

Containers can have same container ports because conainer ports belongs to each container's own network namespace.

But host port for a container will never be the same, because host port belongs to your machine and it has only 1 IP.

```text
docker run -p 8081:8080 user-service
```

```text
-p HOST_PORT:CONTAINER_PORT <SERVICE_NAME>
```

In docker compose:

```text
user-service:
    build: ./user-service
    ports:
        - "8081:8080"
```

Conatiners can communicate with each others using the container ports, host port is mainly for accessing containers from outside the Docker network.

# Docker network

## Commands

### docker network ls

Lists the docker network available on your machine.

### docker network create <network_name>

Create a new docker network.

All the containers contains in a **docker compose** runs on a same docker network.

All the containers inside a same docker network can communicate using the **container name** + **port**.

For example, `http://user-service:8080`

Docker's internal DNS resolves `user-service` to the container's IP.

For example, If we have a `mysql` DB image along with a `phpmyadmin` web UI for managing a mySQL DB.

```command
docker run 
    --name mysql-container 
    --network my-project-network 
    -e MYSQL_ROOT_PASSWORD=vrajesh@123 
    -e MYSQL_DATABASE=vrajeshDB 
    -p 3307:3306 
    -d mysql:latest

docker run 
    --name phpmyadmin-container 
    --network my-project-network 
    -e PMA_HOST=mysql-container 
    -p 8081:80 
    -d phpmyadmin
```

# Docker Compose

Run every docker image with their params is too hectic. Solution is docker compose.

Docker compose is a run commands of all the containers in a structured way.

Example:

`MySQLProject.yaml`

```yaml
version: '3'                # Version of docker-compose
services:
    mysql-container:        # Container name
        image: mysql:latest # image name
        ports:              # post mapping
            - 3307:3306
        environment:        # environment variables
            MYSQL_ROOT_PASSWORD: vrajesh@123
            MYSQL_DATABASE: vrajeshDB

    phpmyadmin-container:
        image: phpmyadmin
        ports:
            - 8081:80
        environment:
            PMA_HOST: mysql-container
```

Need not for a network configuration, all the services inside the compose file runs on a same network.

```
docker-compose -f MySQLProject.yaml up
```

# Docker File

Docker file contains instructions telling Docker how to build an image for your application.

```yml
FROM eclipse-temurin:21-jre             # Starting/base image

WORKDIR /app                            # Sets the working directory inside the image/container.

COPY target/user-service.jar app.jar    # Copy .jar from Host to Container (COPY <source> <destination>)

EXPOSE 8080                             # Application inside the container listens on post 8080

ENTRYPOINT ["java", "-jar", "app.jar"]  # Defines the main command that runs when the container starts
```

Project:

```
user-service/
├── pom.xml
├── src/
├── target/
│   └── user-service.jar
└── Dockerfile
```

Build Docker image command :

```
Docker File
    ↓
docker build -t user-service .
    ↓
user-service image
```

`docker build`: build an image

`-t user-service`: Creates a Docker image names `user-service`.

`.`: Use the current directory where DockerFile exist

After it, Docker image stores it in Docker's local image storage on your machine.

Now Docker Compose can use this image as below when image was already built:

```yml
services:

    user-service:
        image: user-service
        ports:
            - "8081:8080"

    mysql:
        image: mysql-latest

    redis:
        image: redis: 7
```

When image was not built and If you're actively developing user-service and changing the code frequently, and need to test it after every code changes, then use below:

```yml
services:

    user-service:
        build: ./user-service
        ports:
            - "8081:8080"

    mysql:
        image: mysql-latest

    redis:
        image: redis: 7
```

Command for it:

```
docker compose up --build
```

# Push a built Docker image to Docker Hub

In DockerHub:

```text
registry_name/image_name:version
```

```text
// In DockerHub
docker push registry_name/image_name:version

docker pull registry_name/image_name:version
```

```text
// In AWS
docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/registry_name/image_name:version

docker pull <aws_account_id>.dkr.ecr.<region>.amazonaws.com/registry_name/image_name:version
```

# Deploy a Application

- After development has been done, we built an image.
- Image is pushed to **DockerHub** or **AWS ECR**.
- Now Docker compose file contains the image path from DockerHub or AWS ECR along with the port mapping and environment variables.
- Docker compose file also contains an another service used into the application like MySQL, Redis, etc.
- Now server contains that Docker compose file and Docker compose command `docker-compose up` is run on the server to deploy the application.


# Docker Volumes

Use docker volumes to persist data generated by and used by Docker containers.

Container has a virtual file system to store the data. So, when container is stopped or deleted, all the data inside the container will be lost.

So we need physical host file system to mount inside the virtual file system of the container to persist the data.

## 3 types

## Host Volume

```
docker run -v <host_path>:<container_path>
```

You decide where to store the data on your host machine and mount it inside the container.

### Anonymous Volumes

```
docker run -v <container_path>
```

For each container a folder is generated that gets mounted.

### Named Volumes

```
docker run -v <volume_name>:<container_path>
```

Volume name is a reference of a host folder that gets mounted inside the container.

## Volume in Docker Compose

```yml
services:
    mysql:
        image: mysql:latest
        ports:
            - "3307:3306"
        environment:
            MYSQL_ROOT_PASSWORD: vrajesh@123
            MYSQL_DATABASE: vrajeshDB
        volumes:                        # Mount a volume inside the container
            - mysql-data:/var/lib/mysql

volumes:    # It's just a reference of a host folder that gets mounted inside the container.
    mysql-data:
        driver: local