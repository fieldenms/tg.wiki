## Introduction
HAProxy is an excellent reverse proxy server as well as load balancer. The use of HAProxy when deploying TG applications is highly recommended as it decouples several important concerns away from the application itself:

* _TLS termination proxy_ -- handles TLS infrastructure, including integration with Let's Encrypt.
* _HTTP/2 front-end_ -- provides a simple way to take advantage of HTTP/2 multiplexing.
* _Load balancing_ -- can be used for application load balancing.

Running TG applications behind HAProxy in production makes it also extremely desirable, if not required, to do the same in development. This article discusses how HAProxy and self-signed certificates can be stablished for the local development purposes.

Some assumptions/prerequisites:
* macOS and Ubuntu are the OS of choice.
* Docker is installed.
* Chrome is the browser of choice. 

Please note that much of the covered material should be transferrable to Windows.



