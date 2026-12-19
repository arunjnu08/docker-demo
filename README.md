# Docker Demo – Spring Boot Application

A simple Spring Boot HelloWorld application created to understand Docker fundamentals and containerize a Java application.

## Technology Stack

- Java
- Spring Boot
- Maven
- Docker
- IntelliJ IDEA

## Prerequisites

- JDK installed
- Maven installed
- Docker Desktop installed and running

## Running the application locally

### 1. Build the application

```bash
mvn clean package
```

This generates the executable JAR inside the `target` directory.

### 2. Run the application

```bash
java -jar target/docker-demo.jar
```

### 3. Access the application

Open the following URL:

```text
http://localhost:8080
```

## Running the application using Docker

### 1. Build the JAR

```bash
mvn clean package
```

### 2. Build the Docker image

```bash
docker build -t arun/docker-demo:v1 .
```

### 3. Run the Docker container

```bash
docker run -d \
  --name docker-demo \
  -p 8080:8080 \
  arun/docker-demo:v1
```

### 4. Access the application

Open:

```text
http://localhost:8080
```

### 5. View application logs

```bash
docker logs -f docker-demo
```

### 6. Stop the container

```bash
docker stop docker-demo
```

### 7. Remove the container

```bash
docker rm docker-demo
```

## Docker Documentation

Detailed explanations of Docker concepts, commands, experiments and learning progress are maintained separately.

See [DOCKER_NOTES.md](DOCKER_NOTES.md).