Learning Docker:

I have followed the below steps so far. Please help me to create the notes for my docker learning. 

1. Docker Installation
2. We have two things - image and container. Images are in small size and used to run large size container
3. Installed jdk-29 in Docker: first command - docker search jdk, then selected the official one and pulled that with command - docker pull jdk-29.....
4. In the next step, I have created a sample HelloWorld spring-boot project in IntelliJ.
5. In Docker we use jar, so created jar of our spring-boot project by running command - mvn package
6. A jar can be run with command: java -jar target/docker-demo.jar
7. Now we need to copy this jar into docker. For that I am doing further steps
8. This command created and kept running the conatainer: docker run -dit openjdk:29-ea-oraclelinux9. where "openjdk:29-ea-oraclelinux9" is image name. Output of this command showed the container name - funny_mirzakhani, which I have used in the next command
9. This command showed the folder structure of the container: docker exec funny_mirzakhani ls -a
10. we can see a folder named "tmp" in the folder structure. this is where we need to copy our jar file. To copy we used this command: docker cp target/docker-demo.jar funny_mirzakhani:/tmp.  funny_mirzakhani is container name and then colon is used then folder name is mentioned.
11. To share the container with anyone, we'll need to create docker image. This is the command for image creation:  "docker commit <image name we want to use>:<version we want to use>". But in this case its default command will be jshell only, it means if anyone will try to run this image, it will be opened in jshell command line.
12. In out case, we need to run the container using java (openjdk). So, we'll need to change its default command from jshell to openjdk(which is already available in our docker). For this we use the same command with extra argument: "docker commit --change='CMD ["java", "-jar", "/tmp/docker-demo.jar"]' funny_mirzakhani arun/docker-demo:v1"
13. Verify the created image by the command: "docker images"
14. Finally run the image: "docker run arun/docker-demo:v1"
15. try localhost:8080 in browser, but it won't run. Because localhost is for local machine, and docker would have its separate ip address, and this application will run on 8080 port of docker network. So we can use the same command to run but with extra arguments for port mapping
16. Use command: "docker run -p 8080:8080 arun/docker-demo:v1". here we have used extra -p 8080:8080, by this we are exposing docker's 8080 port to our local system's 8080 port.
17. Now try localhost:8080, and it'll work
18. After that I have created "Dockerfile" containing some steps in it. Then use this command to build project: "docker build -t arun/docker-demo:v2 ."
19. Finally used the same run command to run the application: "docker run -p 8080:8080 arun/docker-demo:v1"


these are some important docker commands.
1. docker search <image name> - search images in the docker hub
2. docker pull <image> - pull the image
3. docker create <image name or image id> - creating a container from image
4. docker start <container> - start running given container
5. docker ps: to see all the running containers
6. docker ps -a: to see all the containers
7. docker images - list of all images
8. docker run <image name or id> : create and run a new container for the given image id
9. docker run -dit <image name or id> : create container and keep it running in background
10. docker run -it <image name or id> : create container and keep it running in foreground (jshell command would be started in the terminal where java commands could be executed)
11. docker rm <container> - deleting container
12. docker rmi <image> - deleting image