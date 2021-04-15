### Deployment recipes, initially focussed on the TridentFleet pilot.

_Note that much of this is now irrelevant since deployment under Docker has become more widespread._

## Contents

1. [Abstract](#abstract)
1. [Linux server configuration - firewall](#linux-server-configuration---firewall)
1. [Linux server configuration - systemd](#linux-server-configuration---systemd)
1. [Deployment to Linux](#deployment-to-linux)
1. [References](#references)
1. [TODO](#todo)

-----------------------------------------------------------------------------

## Abstract

This document provides some brief notes that may be useful for the deployment of TG-based applications, and were initially created whilst deploying the TridentFleet pilot.

-----------------------------------------------------------------------------

## Linux server configuration - firewall

_This is suitable for CentOS 7.1._

_This only needs to be done once per server - provided the changes are made permanent they will take effect each time the server is rebooted._

1. Login as, or become, root:

   ```
   $ su -
   ```

1. Identify the active firewall zones:

   ```
   # firewall-cmd --get-active-zones
   ```

   For example:

   ```
   # firewall-cmd --get-active-zones
   public
     interfaces: eth0
   ```

1. Determine if the port is already open:

   ```
   # firewall-cmd --zone=public --query-port=<port>/<protocol>
   ```

   Or if it is a known service:

   ```
   # firewall-cmd --zone=public --query-service=<service>
   ```

   For example:

   ```
   # firewall-cmd --zone=public --query-port=80/tcp
   no
   # firewall-cmd --zone=public --query-service=http
   no
   ```

1. Add the specific port:

   ```
   # firewall-cmd --permanent --zone=public --add-port=<port>/<protocol>
   ```

   Or if it is a known service:

   ```
   # firewall-cmd --permanent --zone=public --add-service=<service>
   ```

1. Reload the firewall to take effect:

   ```
   # firewall-cmd --reload
   ```

-----------------------------------------------------------------------------

## Linux server configuration - systemd

_This is suitable for CentOS 7.1, but should also work for any other system using systemd._

_This only needs to be done once per server - provided the service is appropriately configured it will start automatically each time the server is rebooted._

1. Login as, or become, root:

   ```
   $ su -
   ```

1. Create a user &lt;username&gt;, which will be used to run the service:

   ```
   # useradd -m <username>
   ```

   _Note that the -m option will create the user's login directory under /home. To create a user with a specific login directory:_

   ```
   # useradd -d /path/to/dir <username>
   ```

1. Create the file /etc/systemd/system/&lt;name&gt;.service with content like:

   ```
   [Unit]
   Description=<name> Service
   After=network.target

   [Service]
   Type=simple
   User=<username>
   ExecStart=/path/to/executable --options
   Restart=on-abort

   [Install]
   WantedBy=multi-user.target
   ```

   `After=network.target` - specifies that the service should start after the network is available.

   `Type=simple` - other options are `forking`, `oneshot`, `dbus`, `notify` or `idle`.

   `ExecStart=...` - specifies the executable file or script that should be used to start the service.  This does not set the working directory, so it is suggested to use a shell script that initially sets the working directory, then starts the application as required.

   `Restart=on-abort` - specifies that the service should be automatically restarted should it terminate uncleanly.  Other options are `no`, `on-success`, `on-failure`, `on-abnormal`, `on-watchdog`, or `always`. `no` is probably the only other suggested option, which does not restart the service should it terminate for any reason.

   `WantedBy=multi-user.target` - starts the service when the system boots into multi-user mode (i.e. boots normally).

1. Configure the service to start at boot:

   ```
   # systemctl enable <name>
   ```

1. Start the service immediately:

   ```
   # systemctl start <name>
   ```

1. Allow the service sufficient time to start, and check its status:

   ```
   # systemctl status <name>
   ```

-----------------------------------------------------------------------------

## Deployment to Linux

_This is suitable for CentOS 7.1._

1. Receive a zip file for deployment.

1. Transfer the zip file to the server.

1. As root, stop the service:

   ```
   # systemctl stop <name>
   ```

1. Rename or archive the old version.

1. Extract the new version into the same directory or, if extracted into a different directory, ensure that the startup script is altered accordingly.

   _This document does not cover changing the systemd service configuration to cater for placement of the startup script in a different location._

1. As root, start the service:


   ```
   # systemctl start <name>
   ```

1. Allow the service sufficient time to start, and check its status:

   ```
   # systemctl status <name>
   ```

-----------------------------------------------------------------------------

## References

* [systemd](http://www.freedesktop.org/wiki/Software/systemd/)

-----------------------------------------------------------------------------

## TODO

- [x] Nothing.

