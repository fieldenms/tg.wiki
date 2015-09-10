### Deployment recipes, initially focussed on the TridentFleet pilot.

## Contents

1. [Abstract](#abstract)
2. [Linux server configuration - firewall](#linux-server-configuration---firewall)
3. [Linux server configuration - systemd](#linux-server-configuration---systemd)
4. [Deployment to Linux](#deployment-to-linux)
5. [References](#references)
6. [TODO](#todo)

-----------------------------------------------------------------------------

## Abstract

This document provides some brief notes that may be useful for the deployment of TG-based applications, and were initially created whilst deploying the TridentFleet pilot.

-----------------------------------------------------------------------------

## Linux server configuration - firewall

_This only needs to be done once per server - provided the changes are made permanent they will take effect each time the server is rebooted._

Open a firewall port:

    Get active zones:

        firewall-cmd --get-active-zones

        [root@rowdy3 ~]# firewall-cmd --get-active-zones
        public
          interfaces: eth0

    Determine if a port is already open:

        firewall-cmd --zone=public --query-port=80/tcp

        firewall-cmd --zone=public --query-service=http

        [root@rowdy3 ~]# firewall-cmd --zone=public --query-port=80/tcp
        no
        [root@rowdy3 ~]# firewall-cmd --zone=public --query-service=http
        no

    Add a specific port:

        firewall-cmd --permanent --zone=public --add-port=80/tcp

    Add a specific service:

        firewall-cmd --permanent --zone=public --add-service=http

    Reload firewall to take effect:

        firewall-cmd --reload









1. Define the name you want attached to your commit transactions:

   ```
   $ git config --global user.name "<name>"
   ```

2. Define the email you want attached to your commit transactions:

   ```
   $ git config --global user.email "<email address>"
   ```

3. Enables helpful colorization of command line output:

   ```
   $ git config --global color.ui auto
   ```

4. Define the conflict resolution utility (kdiff3 has been recommended, and should be installed first):

   ```
   $ git config --global merge.tool kdiff3
   ```

5. Define the default push behaviour:

   ```
   $ git config --global push.default simple
   ```

_Note that git configuration is stored in ~/.gitconfig (Linux) or C:\Users\<username>\.gitconfig (Microsoft)._

-----------------------------------------------------------------------------

## Linux server configuration - systemd

* To create a new local repository for local commits only:

  ```
  $ mkdir my-project
  $ cd my-project
  $ git init
  ```

* To create a new repository on a server, for others to clone and/or push to (note the .git extension to the directory name, used as a convention):

  ```
  $ mkdir my-project.git
  $ cd my-project.git
  $ git init --bare
  ```

-----------------------------------------------------------------------------

## Deployment to Linux


1. Identify the project URL, for example on GitHub visit the main project page and find the "SSH clone URL" to the right of the page.

2. Change to the parent directory e.g. C:\eclipse_workspace or ~/git

3. Issue command:

   ```
   $ git clone <url>
   ```

   For example:

   ```
   $ git clone git@github.com:fieldenms/t64airways.git
   ```

4. Alternatively find/select the "HTTPS clone URL" on the project's GitHub page, and issue a similar command, for example:

   ```
   $ git clone https://github.com/fieldenms/t64airways.git
   ```

-----------------------------------------------------------------------------

## References

* None yet.

-----------------------------------------------------------------------------

## TODO

- [x] Nothing.

