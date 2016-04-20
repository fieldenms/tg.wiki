### Load balancing with HAProxy in Docker.

## Contents

1. [Abstract](#abstract)
2. [Install Docker](#install-docker)
3. [Create application image](#create-application-image)
4. [Create HAProxy image](#create-haproxy-image)
5. [Transfer containers to Docker environment](#transfer-containers-to-docker-environment)
6. [Run the containers](#run-the-containers)
7. [Connect to the application](#connect-to-the-application)
8. [Monitoring HAProxy](#monitoring-haproxy)
9. [References](#references)
10. [TODO](#todo)

-----------------------------------------------------------------------------

## Abstract

This document provides some brief notes that may be useful for configuring a load balancer (HAProxy) in a Docker container.

TridentFleet is used as the target application, and HAProxy is configured with SSL termination (i.e. HAProxy is listening for SSL connections, but the TridentFleet instances are listening for HTTP connections).

-----------------------------------------------------------------------------

## Install Docker

1. It is assumed that Docker is already installed, configured and running.  For this example Docker is running under CoreOS in a XenServer environment, however any Docker environment should suffice.

-----------------------------------------------------------------------------

## Create application image

_TridentFleet will be used as a target image, and two instances will be created - one to serve import utility requests, and one to serve all other requests._

_These TridentFleet instances will also be configured to support JMX remote monitoring._

1. Create a new directory on your local workstation, for example `TridentFleet`.

2. Copy the latest application deployment files into a directory inside this directory, called, for example, `parc-web-server-1.0-test`.

3. Create a Dockerfile (a text file named `Dockerfile`) inside the TridentFleet directory.  Contents should be similar to the following:

   ```
   FROM isuper/java-oracle:jdk_8
   EXPOSE 9092 9999
   COPY parc-web-server-1.0-test /home/fleet/parc-web-server-1.0-test
   WORKDIR /home/fleet/parc-web-server-1.0-test
   ENTRYPOINT ["java", "-server", "-Dcom.sun.management.jmxremote.port=9999", "-Dcom.sun.management.jmxremote.authenticate=false", "-Dcom.sun.management.jmxremote.ssl=false", "-Djava.net.preferIPv4Stack=true", "-Dcom.sun.management.jmxremote.rmi.port=9999", "-Djava.rmi.server.hostname=192.168.1.143", "-Djava.system.class.loader=ua.com.fielden.platform.classloader.TgSystemClassLoader", "-Dcom.sun.management.jmxremote=", "-XX:+UseConcMarkSweepGC", "-Xms1024m", "-Xmx2048m", "-cp", ".:lib/*", "fleet.webapp.StartHTTP", "application.properties"]
   ```

   `FROM isuper/java-oracle:jdk_8` - indicates the parent image to use as the basis for this image, in this case an image from user isuper with Oracle Java 8 JDK installed.

   `EXPOSE 9092 9999` - specifies, which ports this image will expose.  TridentFleet will listen on 9092 (as configured in application.properties) and remote monitoring will listen on 9999.

   `COPY parc-web-server-1.0-test /home/fleet/parc-web-server-1.0-test` - copies the *contents* of the `parc-web-server-1.0-test` directory (and *not* the directory itself) into the specified directory in the new image.

   `WORKDIR /home/fleet/parc-web-server-1.0-test` - sets the working directory for processes once a container is created from the image.

   `ENTRYPOINT ["java", ..., "application.properties"]` - specifies the default entrypoint i.e. the default command to run when a container is created from the image.

   - `"java"` - the command to run
   - `"-server"` - run as a server
   - `"-Dcom.sun.management.jmxremote.port=9999"` - specifies the remote monitoring port
   - `"-Dcom.sun.management.jmxremote.authenticate=false"` - omits remote monitoring authentication, not recommended for production deployments
   - `"-Dcom.sun.management.jmxremote.ssl=false"` - omits remote monitoring authentication, not recommended for production deployments
   - `"-Djava.net.preferIPv4Stack=true"` - prefer IPv4 (in contradistinction to IPv6)
   - `"-Dcom.sun.management.jmxremote.rmi.port=9999"` - specifies the second remote monitoring port, should be the same as above
   - `"-Djava.rmi.server.hostname=192.168.1.143"` - the IP address of the *Docker host*
   - `"-Djava.system.class.loader=ua.com.fielden.platform.classloader.TgSystemClassLoader"` - TG-specific argument
   - `"-Dcom.sun.management.jmxremote="` - enables remote monitoring
   - `"-XX:+UseConcMarkSweepGC"` - TG-specific argument
   - `"-Xms1024m"` - TG-specific argument
   - `"-Xmx2048m"` - TG-specific argument
   - `"-cp", ".:lib/*"` - Java class path
   - `"fleet.webapp.StartHTTP"` - startup class - note: **StartHTTP starts the application listening for non-SSL connections**
   - `"application.properties"` - TG-based application configuration file
   
   The new directory should now look something like this:
   
   ```
   $ ls -l
   total 5
   -rw-r--r-- 1 Rowdy 197121 421 Mar 24 16:39 Dockerfile
   drwxr-xr-x 1 Rowdy 197121   0 Mar 29 09:49 parc-web-server-1.0-test/
   ```

4. Instruct Docker to create the new image (note the trailing dot, which refers to the current directory i.e. the TridentFleet directory where the Dockerfile is located):

   ```
   docker build -t <user>/<application>:<version> .
   ```

   For example:

   ```
   docker build -t rowdy/tridentfleet:http .
   ```

   The `-t` option specifies a tag to identify the image.  By default the version will be "latest", however this example uses a specific "http" tag to differentiate from other images based on the same application.

5. List images to ensure that the new image was successfully created:

   ```
   $ docker images
   REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
   rowdy/tridentfleet   http                4af5de501693        41 hours ago        777.3 MB
   rowdy/tridentfleet   latest              4af5de501693        41 hours ago        777.3 MB
   isuper/java-oracle   jdk_8               0b3415f56206        13 days ago         594.3 MB
   ```

   _Note that both rowdy/tridentfleet:latest and rowdy/tridentfleet:http images exist - the :http one was created during this exercise._

-----------------------------------------------------------------------------

## Create HAProxy image

_HAProxy is a well known open source load balancer used by companies like GitHub, Stack Overflow, Reddit, Tumblr and Twitter.  Alternative load balancers can be used, however this exampe will focus on HAProxy._

_HAProxy will be configured to perform SSL termination i.e. HAProxy will decrypt the incoming HTTPS connections from web browsers, then perform filtering and/or load balancing based on the request URL, and pass unencrypted HTTP requests to the application server containers.  As all containers should be deployed within a local network environment, the only external access should be via the HAProxy incoming interface, which is encrypted._

1. Create a new directory on your local workstation, for example `HAProxy`.

2. As HAProxy will be decrypting incoming HTTPS requests, it needs the key file for the configured domain.  In this example it is listening for connections to domain test.fleet.com and needs a certificate registered to that domain.  Although a paid certificate could be obtained from a well known certificate authority (CA), for this example FMS has been declared as a CA and a certificate generated under that CA.  Thus HAProxy needs a CA file to indicate that certificates signed by FMS can be trusted, as well as the certificate itself.

   This CA file and certificate should be generated by a suitable application, in this instance they were generated by an application called xca running under OS X.

   [[haproxy_images/xca.png]]

   - the certificate authority was exported as CA.crt
   - the key chain was exported as TestFleetCom_chain.pem
   - the private key was exported as TestFleetCom_prv.pem

3. It is recommended that HAProxy be provided with a single concatenated key file (for all key files except the CA), so concatenate the test.fleet.com files into a single file:

   `$ cat TestFleetCom_chain.pem TestFleetCom_prv.pem > cert.pem`

4. The directory should now look like:

   ```
   $ ls -l
   total 96
   -rw-r--r--  1 rowdy  staff  2078 18 Apr 17:14 CA.crt
   -rw-r--r--  1 rowdy  staff  4310 19 Apr 16:00 TestFleetCom_chain.pem
   -rw-r--r--  1 rowdy  staff  3247 19 Apr 15:55 TestFleetCom_prv.pem
   -rw-r--r--  1 rowdy  staff  7557 19 Apr 16:01 cert.pem
   ```

5. As TestFleetCom_chain.pem and TestDleetCom_prv.pem are no longer required, they can be deleted or added to a `.dockerignore` file.

6. Create a Dockerfile (a text file named `Dockerfile`) inside the HAProxy directory.  Contents should be similar to the following:

   ```
   FROM haproxy:1.6
   COPY haproxy.cfg /usr/local/etc/haproxy/haproxy.cfg
   COPY CA.crt /usr/local/etc/haproxy/CA.crt
   COPY cert.pem /usr/local/etc/haproxy/cert.pem
   EXPOSE 9090 9000
   ```

   `FROM haproxy:1.6` - indicates the parent image to use as the basis for this image, in this case version 1.6 of the offical HAProxy image.

   `COPY haproxy.cfg /usr/local/etc/haproxy/haproxy.cfg` - copies a local (yet to be created) HAProxy configuration file into the image.

   `COPY CA.crt /usr/local/etc/haproxy/CA.crt` - copies the CA file into the image.

   `COPY cert.pem /usr/local/etc/haproxy/cert.pem` - copies the certificate file into the image.

   `EXPOSE 9090 9000` - exposes two ports - 9090 for HAProxy to listen for application connections, and 9000 to listen for HAProxy web monitoring interface.

   The directory should now look like:

   ```
   $ ls -la
   total 96
   -rw-r--r--  1 rowdy  staff   114 19 Apr 16:01 .dockerignore
   -rw-r--r--  1 rowdy  staff  2078 18 Apr 17:14 CA.crt
   -rw-r--r--  1 rowdy  staff   174 19 Apr 09:55 Dockerfile
   -rw-r--r--  1 rowdy  staff  4310 19 Apr 16:00 TestFleetCom_chain.pem
   -rw-r--r--  1 rowdy  staff  3247 19 Apr 15:55 TestFleetCom_prv.pem
   -rw-r--r--  1 rowdy  staff  7557 19 Apr 16:01 cert.pem
   ```

7. Create a HAProxy configuration file (called haproxy.cfg) in the directory.  This file can be complicated, but a simple example was constructed, and appears as follows:

   ```
   global
       maxconn 4096
       log 192.168.1.143 local0
       tune.ssl.default-dh-param 1024

   defaults
       log global
       option dontlognull
       retries 3
       option redispatch
       maxconn 2000
       timeout connect 5000
       timeout client 50000
       timeout server 50000

   frontend localhost
       log global
       bind *:9090 ssl ca-file /usr/local/etc/haproxy/CA.crt crt /usr/local/etc/haproxy/cert.pem
       option httplog
       mode http

       acl is_import_util path_sub import_util

       use_backend import_util if is_import_util
       default_backend everything_else

   backend import_util
       log global
       mode http
       balance roundrobin
       server server1 192.168.1.143:9092 check

   backend everything_else
       log global
       mode http
       balance roundrobin
       server server1 192.168.1.143:9093 check

   listen stats
       bind *:9000
       mode http
       stats enable
       stats hide-version
       stats realm Haproxy\ Statistics
       stats uri /
       stats auth admin:passw0rd
   ```

   Points of specific note:
   - the `global` section `log` command sends log messages to a separate syslog container.  This is outside the scope of this document.
   - the `frontend localhost` section:
      - the `bind` line indicates that HAProxy should listen on port 9090 for incoming SSL connections.  The CA file (to confirm FMS is a recognised certificate authority) is specified.  The certificate file (containing keys for domain test.fleet.com) is identified.
      - the `mode http` line indicates that HAProxy should forward requests on to the application servers in unencrypted HTTP mode.
      - the `acl` line specifies a filter based on a substring of the URI path (`path_sub`) containing the literal 'import_util'.  If found the `is_import_util` ACL will be set to TRUE.
      - `use_backend` specifies that the `import_util` backend (described below) should be used if the `is_import_util` ACL is TRUE i.e. if the URI contains 'import_util'.
      - `default_backend` specifies that the `everything_else` backend (described below) should be used if the `is_import-util` ACL is FALSE i.e. if the URI does not contain 'import_util'.
   - `backend import_util` and `backend everything_else` define groups of servers:
      - `mode http` specifies that traffic should be sent to the servers unencrypted.
      - `balance roundrobin` indicates the load balancing algorithm - HAProxy provides 9 different algorithms.
      - the `server` line specifies one application server at the **Docker host IP address** listening on a particular port.  In this example the import_util server is listening on port 9092 and the everything_else server is listening on port 9093.  `check` indicates that HAProxy should periodically check the server's health.
      - note that more than one server would usually be specified in each backend - this example specifies only one each.  The different srvers would either listen on the same port on different IP addresses, or on different ports on the same IP address.
   - `listen stats` enables HAProxy's built-in monitoring facility:
      - `bind *:9000` listens for incoming connections on port 9000 (not encrypted).
      - other options enabls stats, hide the version (recommended for production), set the realm and URI, and specify the username and password.

   The way this works is basically:
      - HAProxy receives and decrypts an HTTPS request.
      - If the URI contains 'import_util', it is processed by the import_util backend.
      - If the URI does not contain 'import_util', it is processed by the everything_else backend.
      - Whichever backend proceses the request will select one of its servers based on the load balancing algorithm.

   More ACLs and backends can be created to separate requests based on finer-grained URI filtering.

   More servers can be defined in each backend to share the load.

   The directory should now look like:

   ```
   $ ls -la
   total 96
   -rw-r--r--  1 rowdy  staff   114 19 Apr 16:01 .dockerignore
   -rw-r--r--  1 rowdy  staff  2078 18 Apr 17:14 CA.crt
   -rw-r--r--  1 rowdy  staff   174 19 Apr 09:55 Dockerfile
   -rw-r--r--  1 rowdy  staff  4310 19 Apr 16:00 TestFleetCom_chain.pem
   -rw-r--r--  1 rowdy  staff  3247 19 Apr 15:55 TestFleetCom_prv.pem
   -rw-r--r--  1 rowdy  staff  7557 19 Apr 16:01 cert.pem
   -rw-r--r--  1 rowdy  staff   969 19 Apr 16:18 haproxy.cfg
   ```

8. Instruct Docker to create the new image (note the trailing dot, which refers to the current directory i.e. the HAProxy directory where the Dockerfile is located):

   ```
   docker build -t <user>/<application>:<version> .
   ```

   For example:

   ```
   docker build -t rowdy/haproxy:sslterm .
   ```

   The `-t` option specifies a tag to identify the image.  By default the version will be "latest", however this example uses a specific "sslterm" tag to differentiate from other images based on the same application.

5. List images to ensure that the new image was successfully created:

   ```
   $ docker images
   REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
   rowdy/haproxy        sslterm             f6b1d3c54439        18 hours ago        139 MB
   rowdy/haproxy        latest              58d5c8850263        41 hours ago        139 MB
   rowdy/tridentfleet   http                4af5de501693        43 hours ago        777.3 MB
   rowdy/tridentfleet   latest              4af5de501693        43 hours ago        777.3 MB
   isuper/java-oracle   jdk_8               0b3415f56206        13 days ago         594.3 MB
   ```

   _Note that both rowdy/haproxy:latest and rowdy/haproxy:sslterm images exist - the :sslterm one was created during this exercise._

-----------------------------------------------------------------------------

## Transfer containers to Docker environment

_At present FMS does not have a private Docker image registry, and as the images contain confidential information they will be deployed manually to the target environment._

_In this example, the target environment is Docker running on a CoreOS VM running inside XenServer._

_Although the Docker images could have been created in the target environment, it is more likely that each consultant will have their own Docker environment.  This example also mirrors a potential deployment scenario to a client._

1. Export both containers (the HAProxy container created in this exercise and a TridentFleet image created separately) from the Docker environment where they were created:

   ```
   $ docker save -o <filename> <image name>
   ```

   For example:

   ```
   $ docker save -o tridentfleet.tar rowdy/tridentfleet:http
   $ docker save -o haproxy.tar rowdy/haproxy:sslterm
   ```

   This example will create two tar balls as follows:

   ```
   $ ls -l
   -rw-r--r--   1 rowdy  staff  145165312 19 Apr 16:19 haproxy.tar
   -rw-r--r--   1 rowdy  staff  790067200 19 Apr 09:10 tridentfleet.tar
   ```

   _Tip: Do not save the tar balls in the Docker image working directory (HAProxy in this example), as that will clutter future attempts to rebuild the image._

2. Transfer the tar balls to the target environment.  In this case the target environment is a CoreOS VM in the FMS private cloud, and the files can be copied like:

   ```
   $ scp haproxy.tar tridentfleet.tar core@192.168.1.143:
   haproxy.tar                                     100%  138MB  69.2MB/s   00:02
   tridentfleet.tar                                100%  753MB  94.2MB/s   00:08
   ```

   _Note that this requires your public SSH key to be registered on the target server._

3. On the target server, remove the images in case they already exist:

   ```
   core@coreos2 ~ $ docker rmi <image name>
   ```

   For example:

   ```
   core@coreos2 ~ $ docker rmi rowdy/haproxy:sslterm
   core@coreos2 ~ $ docker rmi rowdy/tridentfleet:http
   ```

4. On the target server, import the images from the tar balls:

   ```
   core@coreos2 ~ $ docker load -i <filename>
   ```

   For example:

   ```
   core@coreos2 ~ $ docker load -i haproxy.tar
   core@coreos2 ~ $ docker load -i tridentfleet.tar
   ```

5. On the target server, verify that the images were imported:

   ```
   core@coreos2 ~ $ docker images
   REPOSITORY           TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
   rowdy/haproxy        sslterm             9db3bb897b01        19 hours ago        139 MB
   rowdy/haproxy        latest              8d44809f7de4        43 hours ago        139 MB
   rowdy/tridentfleet   http                11a4a12b1391        43 hours ago        777.2 MB
   rowdy/tridentfleet   latest              11a4a12b1391        43 hours ago        777.2 MB
   rowdy/nginx          latest              12b5de8577d3        43 hours ago        182.6 MB
   google/cadvisor      latest              cbb44ae342ab        7 weeks ago         46.31 MB
   bobrik/syslog-ng     latest              3045ad2efc9d        10 months ago       17.39 MB
   ```

-----------------------------------------------------------------------------

## Run the containers

_This should be performed on the target server, in this instance on a CoreOS VM running in the FMS private cloud._

1. Start the application servers:

   ```
   core@coreos2 ~ $ docker run -d --name trifleethttp9092 -p 9092:9092 rowdy/tridentfleet:http
   core@coreos2 ~ $ docker run -d --name trifleethttp9093 -p 9093:9092 rowdy/tridentfleet:http
   ```

   `docker run` - tells Docker to run a container.

   `-d` - runs the container daemonised i.e. in the background.

   `--name trifleethttp9092` and `--name trifleethttp9093` - names the container, in this case the names include the respective port for easy reference.

   `-p 9092:9092` - specifies that port 9092 on the Docker host (CoreOS VM) should be mapped to port 9092 inside the container.  Reviewing the HAProxy configuration file, this is the application server container to, which import_util requests will be directed (via backend import_util).

   `-p 9093:9092` - specifies that port 9093 on the Docker host (CoreOS VM) should be mapped to port 9092 inside the container.  Reviewing the HAProxy configuration file, this is the application server conainer to, which all other requests will be directed (via backend everything_else).

   `rowdy/tridentfleet:http` - the image from, which to construct the container.  Note that the tag explicitly includes the ':http' version to avoid using the default ':latest' version.

   As both servers are running from the same Docker image, and that image is configured in application.properties for TridentFleet to listen on port 9092, the port must be mapped when the container is created.  The first instance above actually maps to port 9092, but the second instance maps to a different port as it is challenging for two applications to bind to the same port at the same address.

2. Check to ensure that the application containers are running:

   ```
   core@coreos2 ~ $ docker ps
   CONTAINER ID        IMAGE                     COMMAND                  CREATED             STATUS              PORTS                                            NAMES
   894c85fe69ee        rowdy/tridentfleet:http   "java -server -Dcom.s"   26 hours ago        Up 26 hours         9999/tcp, 0.0.0.0:9093->9092/tcp                 trifleethttp9093
   c3603df91286        rowdy/tridentfleet:http   "java -server -Dcom.s"   26 hours ago        Up 26 hours         0.0.0.0:9092->9092/tcp, 9999/tcp                 trifleethttp9092
   b6cf327087cd        bobrik/syslog-ng          "/usr/sbin/syslog-ng "   4 days ago          Up 4 days           514/tcp, 0.0.0.0:514->514/udp                    syslog-ng
   59023cd50d48        google/cadvisor:latest    "/usr/bin/cadvisor -l"   4 days ago          Up 4 days           0.0.0.0:8080->8080/tcp                           cadvisor
   ```

   _Note that this list of running containers includes a syslog-ng container (for remote logging) and cadvisor, which is a Google container for monitoring Docker._

3. Start the HAProxy container:

   ```
   core@coreos2 ~ $ docker run -d --name haproxy_sslterm -p 9090:9090 -p 9000:9000 rowdy/haproxy:sslterm
   ```

   `docker run` - tells Docker to run a container.

   `-d` - runs the container daemonised i.e. in the background.

   `--name haproxy_sslterm` - names the container.

   `-p 9090:9090` - maps port 9090 on the CoreOS host to 9090 in the container - used for application connections.

   `-p 9000:9000` - maps port 9000 on the CoreOS host to 9000 in the container - used for HAProxy monitoring.

   `rowdy/haproxy:sslterm` - the image from, which to construct the container.  Note that the tag explicitly includes the ':sslterm' version to avoid using the default ':latest' version.

4. Check to ensure that the application containers are running:

   ```
   core@coreos2 ~ $ docker ps
   CONTAINER ID        IMAGE                     COMMAND                  CREATED             STATUS              PORTS                                            NAMES
   67dfbf439bdb        rowdy/haproxy:sslterm     "/docker-entrypoint.s"   18 hours ago        Up 18 hours         0.0.0.0:9000->9000/tcp, 0.0.0.0:9090->9090/tcp   haproxy_sslterm
   894c85fe69ee        rowdy/tridentfleet:http   "java -server -Dcom.s"   26 hours ago        Up 26 hours         9999/tcp, 0.0.0.0:9093->9092/tcp                 trifleethttp9093
   c3603df91286        rowdy/tridentfleet:http   "java -server -Dcom.s"   26 hours ago        Up 26 hours         0.0.0.0:9092->9092/tcp, 9999/tcp                 trifleethttp9092
   b6cf327087cd        bobrik/syslog-ng          "/usr/sbin/syslog-ng "   4 days ago          Up 4 days           514/tcp, 0.0.0.0:514->514/udp                    syslog-ng
   59023cd50d48        google/cadvisor:latest    "/usr/bin/cadvisor -l"   4 days ago          Up 4 days           0.0.0.0:8080->8080/tcp                           cadvisor
   ```

   _Note that this list of running containers includes a syslog-ng container (for remote logging) and cadvisor, which is a Google container for monitoring Docker._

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

## Logging to a remote syslog server

_Although logging can occur within an application container, those logs are less convenient to inspect, and will be lost when the container is deleted.  log4j supports logging to a remote syslog server._

1. Instantiate a syslog container, for example:

   ```
   docker run -d -p 514:514/udp \
              -v /var/log/syslog-ng:/var/log/syslog-ng \
              --name syslog-ng bobrik/syslog-ng
   ```

   `docker run` - specifies that Docker should create a container and run it.

   `-d` - runs in background mode.

   `-p 514:514/udp` - maps port 514 to 514 on the Docker machine (UDP) - this is the standard syslog port.

   `-v /var/log/syslog-ng:/var/log/syslog-ng` - mounts a local directory within the container.  Logs can be inspected on the Docker machine under /var/log/syslog-ng.

   `--name syslog-ng` - gives the container a meaningful name

   `bobrik/syslog-ng` - specifies the image from, which to create the container

2. Enhance log4j.xml in the TG-based application directory, for example define a syslog appender:

   ```
   <appender name="syslog" class="org.apache.log4j.net.SyslogAppender">
       <param name="syslogHost" value="192.168.99.100" />
       <param name="facility" value="USER" />
       <param name="threshold" value="debug" />
       <param name="facilityPrinting" value="true" />
       <layout class="org.apache.log4j.PatternLayout">
           <param name="conversionPattern" value="%d{ISO8601} %-5p [%t] %c{2} %x - %m%n" />
       </layout>
   </appender>
   ```

   Note that this example specifically identifies syslog host 192.168.99.100 - yours will probably be different.

   Note that facility can be one of KERN, USER, MAIL, DAEMON, AUTH, SYSLOG, LPR, NEWS, UUCP, CLOCK DAEMON, AUTHPRIV, FTP, NTP SYSTEM, LOG AUDIT, LOG ALERT, CRON, LOCAL0, LOCAL1, LOCAL2, LOCAL3, LOCAL4, LOCAL5, LOCAL6, LOCAL7.  Most of these are used (and in principal reserved) for system processes, so one should be selected from USER, LOCAL0, LOCAL1, LOCAL2, LOCAL3, LOCAL4, LOCAL5, LOCAL6, LOCAL7.

   Enhance the require loggers to also log to the syslog appender:

   ```
   <logger name="ua.com.fielden.platform" additivity="false">
       <level value="error" />
       <appender-ref ref="file" />
       <appender-ref ref="syslog" />
   </logger>
   ```

3. Build a new image based on this revised log4j.xml configuration file.  At present this is fixed within the image and thus within containers created from the image.  See above for information about creating an image.

4. Run a container based on the new image.  See above for information about running a TG-based application container.

5. Do something in the application to cause log messages to be generated.

6. Login to the Docker machine:

   ```
   docker-machine ssh default
   ```

   Note that this assumes the Docker machine is called 'default' - adjust as required if your Docker machine is named differently.

7. Inspect the contents of /var/log/syslog-ng in your Docker machine:

   ```
   root@default:~# ls -l /var/log/syslog-ng/user/
   total 20
   -rw-------    1 root     root         18331 Mar 29 03:48 user.log
   ```

   Note that the 'facility' defined in log4j.xml is used as both the log subdirectory name and the log filename.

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
