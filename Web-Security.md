Web facing applications are exposed to a lot more risk than Intranet applications, and thus require a lot more resilient to hacking security system that could withstand both eavesdropping and interrogative adversaries. This document provides a detailed description of the security systems for TG-based applications as provided as part of the platform. 

##Server Authentication for User Protection

Application users should be certain that they are accessing the right application on the correct server, and that their communication with the server is secure. This basically means three things:

* The server is **authentic**
* The **data integrity** of the communicated information is ensured
* The communication channel is **encrypted**

The HTTP protocol over TSL (Transport Layer Security, aka SSL, Secure Sockets Layer) provides a complete solution to the above requirements.

##Client Authentication for Server Protection