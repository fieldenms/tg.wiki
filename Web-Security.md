Web facing applications are exposed to a lot more risk than Intranet applications, and thus require a lot more resilient to hacking security system that could withstand both eavesdropping and interrogative adversaries. This document provides a detailed description of the security systems for TG-based applications as provided as part of the platform. 

##Server Authentication for User Protection

Application users should be certain that they are accessing the right application on the correct server, and that their communication with the server is secure. This basically means three things:

* The server is **authentic**
* The **data integrity** of the communicated information is ensured
* The communication channel is **encrypted**

The HTTP protocol over TLS (Transport Layer Security, aka SSL, Secure Sockets Layer) provides a complete solution to the above requirements. Thus, the HTTPS protocol support by the TG Application Server is the most rigorous solution to the problem of Server Authentication.

Jetty, which is a Servlet Engine and a HTTP Server used as the basis for TG Application Server, together with Restlet (a framework used for implementing Resource Oriented architecture of TG Application Server) support TLS infrastructure, and can be configured to enable communication of HTTPS. 

A Java KeyStore (JKS) infrastructure is used for that (as in case of any Java application to establish TLS infrastructure). The Public/Private Keys and Certificates, which are used to establish a HTTPS communication, are stored in a keystore file. A keystore file should be protected by a password. Access to Private Keys, which are stored there, are protected by yet another password.

The keystore file password is mainly used to check file integrity when accessing it in order to make sure that it was not tempered with. Also, it provides an additional layer of protection is case the keystore file gets leaked. The Private Key password is there to protect the Private Keys that are stored in a keystore file. This introduces yet another security layer to protect the most essential information, which is used for establishing secure communication between client and server software. It a keystore gets stolen and cracked then eavesdropping adversaries in possession of this information would easily ready all communications, and could even set up a fake server to obtain user names and passwords by redirecting users to thus set up service.

In most cases, the keystore file is located on the same physical server as the application server, and is protected by the underlying OS. Thus, if the server security is sound there would be no way to steal the keystore file.

##Client Authentication for Server Protection