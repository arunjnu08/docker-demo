# Docker Learning Notes

## 1. Introduction to Docker

Docker is a platform used to package and run applications in isolated environments called containers.

It helps ensure that an application runs consistently across different environments, irrespective of the underlying machine configuration.

For example, we can run an Oracle Database inside a Docker container without installing Oracle Database directly on our MacBook.

### Docker architecture: Important concepts

**Docker Image**
- An image is a read-only template used to create containers.
- It contains the application, required dependencies, libraries and configuration.
- Images are generally built using multiple layers.
- An image itself is not a running application.

**Docker Container**
- A container is a runnable instance of a Docker image.
- It provides an isolated environment in which an application runs.
- Multiple containers can be created from the same image.
- Containers can be started, stopped, deleted and recreated independently.

Remember:

Image = Template  
Container = Running instance of the template

An image is not necessarily small, and a container is not necessarily large. Their sizes depend on the application and its dependencies.

---

## 2. Installing Docker

Installed Docker Desktop on macOS.

Docker Desktop provides the Docker Engine and command-line tools needed to work with containers.

On macOS, Docker Desktop uses a lightweight Linux virtual machine because Linux containers require a Linux kernel.

---

## 3. Searching and downloading a Docker image

Before running Java applications inside Docker, we need a Java image.

Docker Hub is a public registry where we can search for available images.

Search for an image:

```bash
docker search jdk
```

Download an image:

```bash
docker pull openjdk:29-ea-oraclelinux9
```

Here:
- `openjdk` = Image repository/name.
- `29-ea-oraclelinux9` = Image tag.
- `docker pull` = Downloads the image to the local machine.

Note: Always check the image publisher, maintenance status and official documentation before choosing an image for a project.

---

## 4. Creating a Spring Boot HelloWorld application

Created a sample HelloWorld Spring Boot project using IntelliJ IDEA.

The application runs on port 8080.

Before deploying it to Docker, we need to package the application into a JAR file.

### Generate JAR

Execute the following command from the project root directory:

```bash
mvn package
```

This generates the JAR file inside the target directory.

Example:

```text
target/docker-demo.jar
```

### Run the JAR locally

```bash
java -jar target/docker-demo.jar
```

The application should now be accessible at:

```text
http://localhost:8080
```

---

## 5. Creating and running a Docker container

We need a running Java environment inside Docker to execute our Spring Boot JAR.

Execute:

```bash
docker run -dit openjdk:29-ea-oraclelinux9
```

Explanation:

- `docker run` = Creates and starts a new container.
- `-d` = Runs the container in detached/background mode.
- `-i` = Keeps STDIN open.
- `-t` = Allocates a terminal (TTY).
- `openjdk:29-ea-oraclelinux9` = Image used to create the container.

Docker generates a container ID and assigns a random name if we don't provide one.

Example container name:

```text
funny_mirzakhani
```

We can use either the container ID or its name in subsequent commands.

Note: The container stays running only while its main process is running. In this case, the interactive Java image starts JShell.

### Inspect the container's directory structure

```bash
docker exec funny_mirzakhani ls -a
```

Explanation:

- `docker exec` = Executes a command inside an already running container.
- `ls -a` = Lists files and directories, including hidden entries.

We can see directories such as `/tmp` inside the container.

---

## 6. Copying the Spring Boot JAR into the container

Docker provides the `docker cp` command to copy files between the host machine and a container.

Execute:

```bash
docker cp target/docker-demo.jar funny_mirzakhani:/tmp
```

Explanation:

- `target/docker-demo.jar` = Source file on the MacBook.
- `funny_mirzakhani` = Destination container.
- `/tmp` = Destination directory inside the container.

The JAR is now available inside the container at:

```text
/tmp/docker-demo.jar
```

---

## 7. Creating a Docker image using docker commit

A container can be used to create a new Docker image.

The `docker commit` command creates an image from the current state of a container.

General syntax:

```bash
docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]
```

For our project, we want the container to execute the Spring Boot JAR when someone starts a container from our new image.

By default, the OpenJDK image starts JShell.

We need to override its default command.

Execute:

```bash
docker commit \
  --change='CMD ["java", "-jar", "/tmp/docker-demo.jar"]' \
  funny_mirzakhani \
  arun/docker-demo:v1
```

Explanation:

- `--change` = Applies a Dockerfile instruction while creating the new image.
- `CMD` = Specifies the default command to execute when a container starts.
- `java -jar /tmp/docker-demo.jar` = Starts our Spring Boot application.
- `funny_mirzakhani` = Source container.
- `arun/docker-demo:v1` = New image name and tag.

The resulting image contains the copied JAR and the updated default command.

Important: `docker commit` is useful for learning and experimentation, but Dockerfile is the recommended and reproducible approach for building application images.

---

## 8. Verifying the Docker image

List all locally available images:

```bash
docker images
```

We should see our newly created image:

```text
arun/docker-demo    v1
```

---

## 9. Running the newly created image

Execute:

```bash
docker run arun/docker-demo:v1
```

Docker creates a new container and executes its default command:

```bash
java -jar /tmp/docker-demo.jar
```

Our Spring Boot application starts inside the container.

However, opening `http://localhost:8080` on the MacBook will not necessarily work yet.

Why?

The application is listening inside the container, but we have not published its port to the host machine.

---

## 10. Docker port mapping

To access the application from our MacBook, we need to map the container's port to the host machine's port.

Execute:

```bash
docker run -p 8080:8080 arun/docker-demo:v1
```

Explanation:

```text
-p HOST_PORT:CONTAINER_PORT
```

In our example:

```text
-p 8080:8080
```

- First `8080` = Port on our MacBook (host).
- Second `8080` = Port inside the Docker container.

Docker forwards incoming connections on the host's port 8080 to port 8080 inside the container.

Now open:

```text
http://localhost:8080
```

The Spring Boot application should be accessible!

Important: The container has its own network environment, but we don't need to know its internal IP address to access this application. Port publishing provides the connection from our host.

---

# 2. Important Docker Commands

## Image management

| Command | Purpose |
|---|---|
| `docker search <image>` | Search for images on Docker Hub |
| `docker pull <image>` | Download an image |
| `docker images` | List local images |
| `docker image ls` | Alternative to docker images |
| `docker rmi <image>` | Remove an image |
| `docker image inspect <image>` | View image details |
| `docker image history <image>` | View image layers and build history |

## Container management

| Command | Purpose |
|---|---|
| `docker create <image>` | Create a container without starting it |
| `docker start <container>` | Start an existing container |
| `docker stop <container>` | Stop a running container |
| `docker restart <container>` | Restart a container |
| `docker run <image>` | Create and start a new container |
| `docker run -d <image>` | Run a container in detached mode |
| `docker run -it <image>` | Run interactively with a terminal |
| `docker run -dit <image>` | Run detached with interactive input and TTY |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker rm <container>` | Remove a stopped container |
| `docker rm -f <container>` | Force-remove a container |
| `docker logs <container>` | View container logs |
| `docker logs -f <container>` | Follow container logs |
| `docker exec -it <container> bash` | Open a shell inside a running container |
| `docker exec <container> <command>` | Execute a command inside a running container |
| `docker inspect <container>` | View detailed container information |
| `docker stats` | View live container resource usage |
| `docker cp <source> <destination>` | Copy files between host and container |

## Networking and cleanup

| Command | Purpose |
|---|---|
| `docker port <container>` | Display published port mappings |
| `docker network ls` | List Docker networks |
| `docker network inspect <network>` | Inspect a network |
| `docker volume ls` | List Docker volumes |
| `docker volume inspect <volume>` | Inspect a volume |
| `docker system df` | Show Docker disk usage |
| `docker system prune` | Remove unused Docker resources |
| `docker version` | Display Docker version |
| `docker info` | Display Docker system information |

## Important command examples

Run a container with a custom name:

```bash
docker run --name my-app -p 8080:8080 arun/docker-demo:v1
```

Run a container in the background:

```bash
docker run -d --name my-app -p 8080:8080 arun/docker-demo:v1
```

View application logs:

```bash
docker logs my-app
```

Follow logs continuously:

```bash
docker logs -f my-app
```

Open a shell inside a running container:

```bash
docker exec -it my-app bash
```

Stop the container:

```bash
docker stop my-app
```

Remove the container:

```bash
docker rm my-app
```

Remove the image:

```bash
docker rmi arun/docker-demo:v1
```

---
