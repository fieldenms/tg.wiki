# This page is deprecated.  Please refer to the [Using Docker](https://github.com/fieldenms/docker-deployment/wiki/Using-Docker) page in the [docker-deployment repository](https://github.com/fieldenms/docker-deployment).

### Docker deployment recipe (using TridentFleet as an example).

## Contents

1. [Abstract](#abstract)
2. [Install Docker](#install-docker)
3. [Create image](#create-image)
4. [Run container](#run-container)
5. [Connect to a running container](#connect-to-a-running-container)
6. [References](#references)
7. [TODO](#todo)

-----------------------------------------------------------------------------

## Abstract

This document provides some brief notes that may be useful for the deployment of TG-based applications within Docker, and uses TridentFleet as an example.

Note that all the commands shown below should be executed within the Docker Quickstart Terminal.

-----------------------------------------------------------------------------

## Install Docker

1. Visit the [Docker](https://www.docker.com/) web site and download and run the installer suitable for your operating system.  Note that a Linux host can run Docker natively, and it should be available via your package manager.  Microsoft and other non-supported operating systems currently need to run the Docker engine inside a VirtualBox virtual machine.

-----------------------------------------------------------------------------

## Create image

_An image is a template from, which multiple containers can be created.  Images are created by selecting a base image and specifying changes to make.  Each change creates a new layer, and the resultant layers are packaged into an image._

1. Create a new directory on your local workstation, for example `TridentFleet`.

2. Copy the latest application deployment files into a directory inside this directory, called, for example, `parc-web-server-1.0-test`.

3. Create a Dockerfile (a text file named `Dockerfile`) inside the TridentFleet directory.  Contents should be similar to the following:

   ```
   FROM isuper/java-oracle:jdk_8
   EXPOSE 9092
   COPY parc-web-server-1.0-test /home/fleet/parc-web-server-1.0-test
   WORKDIR /home/fleet/parc-web-server-1.0-test
   ENTRYPOINT ["java", "-server", "-Djava.system.class.loader=ua.com.fielden.platform.classloader.TgSystemClassLoader", "-XX:+UseConcMarkSweepGC", "-Xms1024m", "-Xmx2048m", "-cp", ".:lib/*", "fleet.webapp.Start", "application.properties"]
   ```

   `FROM isuper/java-oracle:jdk_8` - indicates the parent image to use as the basis for this image, in this case an image from user isuper with Oracle Java 8 JDK installed.

   `EXPOSE 9092` - specifies, which port/s this image will expose.  This should match what is configured in application.properties.

   `COPY parc-web-server-1.0-test /home/fleet/parc-web-server-1.0-test` - copies the *contents* of the `parc-web-server-1.0-test` directory (and *not* the directory itself) into the specified directory in the new image.

   `WORKDIR /home/fleet/parc-web-server-1.0-test` - sets the working directory for processes once a container is created from the image.

   `ENTRYPOINT ["java", "-server", "-Djava.system.class.loader=ua.com.fielden.platform.classloader.TgSystemClassLoader", "-XX:+UseConcMarkSweepGC", "-Xms1024m", "-Xmx2048m", "-cp", ".:lib/*", "fleet.webapp.Start", "application.properties"]` - specifies the default entrypoint i.e. the default command to run when a container is created from the image.
   
   The new directory should now look something like this:
   
   ```
   $ ls -l
   total 5
   -rw-r--r-- 1 Rowdy 197121 421 Mar 24 16:39 Dockerfile
   drwxr-xr-x 1 Rowdy 197121   0 Mar 29 09:49 parc-web-server-1.0-test/
   ```

4. Instruct Docker to create the new image (note the trailing dot, which refers to the current directory i.e. the TridentFleet directory where the Dockerfile is located):

   ```
   docker build -t <user>/<application> .
   ```

   For example:

   ```
   docker build -t rowdy/tridentfleet .
   ```

   The `-t` option specifies a tag to identify the image.  By default it will be tagged as "latest", however specific and/or multiple tags can be specified, for example:

   ```
   docker build -t rowdy/tridentfleet:latest -t rowdy/tridentfleet:v1.0 .
   ```

5. List images to ensure that the new image was successfully created:

   ```
   $ docker images
   REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
   rowdy/tridentfleet   latest              ea48e06744ef        4 days ago          755.4 MB
   isuper/java-oracle   jdk_8               f8ca3b3d2fd5        10 days ago         587.4 MB
   google/cadvisor      latest              a56e3f67a48d        3 weeks ago         46.33 MB
   ```

-----------------------------------------------------------------------------

## Run container

1. Run a container based on the new image:

   ```
   docker run -d --name <name> -P <user>/<application>
   ```

   For example:

   ```
   docker run -d --name tridentfleet -P rowdy/tridentfleet
   ```

   `docker run` - a command to create and run a new container based on an image.

   `-d` - daemonise the container i.e. run it in the background.

    `--name tridentfleet` - specifies the name of the container, which is sometimes more convenient to use than the auto-generated id, or the auto-generated random name.

    `-P` - instructs the Docker engine to expose all ports that are configured in the Dockerfile.

    `rowdy/tridentfleet` - specifies the image from, which the container will be created, in this case the user `rowdy`'s image called `tridentfleet` (by default the "latest" version/tag).

-----------------------------------------------------------------------------

## Connect to a running container

_As the container runs within the Docker machine, you need to connect to the Docker machine.  Ports on the Docker machine are mapped to exposed ports within each container._

1. Determine the IP address of the Docker machine:

   ```
   docker-machine env
   ```

   For example:
   ```
   $ docker-machine env
   export DOCKER_TLS_VERIFY="1"
   export DOCKER_HOST="tcp://192.168.99.100:2376"
   export DOCKER_CERT_PATH="C:\Users\Rowdy\.docker\machine\machines\default"
   export DOCKER_MACHINE_NAME="default"
   ```

   This indicates that the current Docker machine has IP address 192.168.99.100.  Note that this may change if the Docker mechine is stopped and restarted, and obtains a new IP address via DHCP.

2. Determine what port on the Docker machine the image's ports are mapped to:

   ```
   docker ps
   ```

   For example:

   ```
   $ docker ps
   CONTAINER ID        IMAGE                    COMMAND                  CREATED              STATUS              PORTS                     NAMES
   d6a7e474384d        rowdy/tridentfleet       "java -server -Djava."   About a minute ago   Up 2 minutes        0.0.0.0:32771->9092/tcp   tridentfleet
   21dd74f97138        google/cadvisor:latest   "/usr/bin/cadvisor -l"   6 days ago           Up 15 minutes       0.0.0.0:8080->8080/tcp    cadvisor
   ```

   This indicates that two containers are running, `google/cadvisor:latest` and `rowdy/tridentfleet`.  For the latter, `0.0.0.0:32771->9092/tcp` shows that port 32771 on the Docker machine is mapped to port 9092 within the container.

3. Start your web browser and point to:

   ```
   192.168.99.100:32771
   ```

-----------------------------------------------------------------------------

## References

* [Docker](https://www.docker.com/)
* [`docker build` command line reference](https://docs.docker.com/engine/reference/commandline/build/)
* [`docker images` command line reference](https://docs.docker.com/engine/reference/commandline/images/)
* [`docker run` command line reference](https://docs.docker.com/engine/reference/commandline/run/)
* [`docker-machine env` command line reference](https://docs.docker.com/machine/reference/env/)
* [`docker ps` command line reference](https://docs.docker.com/engine/reference/commandline/ps/)
* [`Dockerfile` reference](https://docs.docker.com/engine/reference/builder/)
* [`Dockerfile` writing best practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)

-----------------------------------------------------------------------------

## TODO

- [x] Nothing.

