## Introduction
HAProxy is an excellent reverse proxy server as well as load balancer. The use of HAProxy when deploying TG applications is highly recommended as it decouples several important concerns away from the application itself:

* _TLS termination proxy_ -- handles TLS infrastructure, including integration with Let's Encrypt.
* _HTTP/2 front-end_ -- provides a simple way to take advantage of HTTP/2 multiplexing.
* _Load balancing_ -- can be used for application load balancing.

Running TG applications behind HAProxy in production makes it also extremely desirable, if not required, to do the same in development. This article discusses how HAProxy and self-signed certificates can be stablished for the local development purposes.

Some assumptions/prerequisites:
* macOS or Ubuntu is the OS of choice.
* Docker is installed.
* Chrome is the browser of choice. 

Please note that much of the covered material should be transferrable to Windows.

The following steps are required:

1. Generate public/private keys and a self-signed certificate to be used by HAProxy to establish TLS for HTTP(S) and HTTP/2.
2. Install and configure HAProxy.
3. Register the certificate as trusted with the operating system.

## Generate public/private keys and a self-signed certificate
This steps involves the use of `openssl`, which needs to be installed if it isn't to proceed with this step.

In the past Chrome was looking at "commonName" of the certificate to match the domain name and the certificate in use. Since some version (58?) this has changed to look at the certificate's extension "subjectAltName", but the fact of that change is not properly disseminated. Therefore, certificate generation needs to take this into account.

Here is a command that can be used as a template to generate a certificate that will be usable with Chrome:

``` 
openssl req \
    -x509 -sha256 \
    -newkey rsa:4096 \
    -days 1024 \
    -nodes \
    -subj "/C=AU/ST=VIC/O=Fielden/CN=localhost" \
    -extensions SAN \
    -reqexts SAN \
    -config <(cat /etc/ssl/openssl.cnf \
            <(printf "\n[SAN]\nsubjectAltName=DNS:localhost,DNS:tgdev.com")) \
    -keyout "localhost.key" \
    -out "localhost.pem"
```
The three critical options to generate `subjectAltName` are:
* `-extensions SAN ` -- declares extension `SAN` (arbitrary name, which stands for Subject Alt Name).
* `-reqexts SAN ` -- declares that extension `SAN` is used for `req` extensions.
* `-config <(cat /etc/ssl/openssl.cnf \
           <(printf "\n[SAN]\nsubjectAltName=DNS:localhost,DNS:tgdev.com")) \` -- appends section `[SAN]` with entry `subjectAltName=DNS:localhost,DNS:tgdev.com` to the content of the default `openssl.cnf` configuration file.

Having both values `DNS:localhost`and `DNS:tgdev.com` for `subjectAltName` ensures that accessing either `https://localhost` or `https://tgdev.com` should correctly domain names by Chrome. Naturally, value `DNS:tgdev.com` can be changed to any other appropriate domain name that you may use for local development. However, remember to use that consistently throughout in all places where `tgdev.com` is referenced in this article.

There should be two files generates as the result of running the above command -- `localhost.key` and `localhost.pem`. It is a good idea to very that certificate contains the `subjectAltName`. This can be done by running the following command:

```
openssl x509 -in ./localhost.pem -text -noout
```

The output should look like a screen capture below:

![The result of inspecting a pem file.](https://github.com/fieldenms/tg/blob/develop/platform-doc/images-for-wikis/TLS%20and%20HAProxy%20for%20development/01-openssl-inspect-pem.png)