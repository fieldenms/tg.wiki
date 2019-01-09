This article describes steps one-by-one how to install Polymer 3.0.

Before you install Polymer you should make sure that all prerequisites were properly installed and their versions are supported by Polymer.

### Install the Polymer 3.0 prerequisites

1. Install Git the detail information about how to install git is here: [Install Git](https://git-scm.com/download/)

2. Install npm and Node.js. Currently Polymer supports node 8.x and 10.x versions and npm v3 or newer. If you have previously installed node and npm, please make sure that your version is supported, and update them if it is not. There are two options how you can install Node.js and npm:
    * Download and install binaries. Detail documentation can be found here: [Download Node](https://nodejs.org/en/download/) and here: [Node installation instruction](https://github.com/nodejs/help/wiki/Installation). If you follow this instruction please do create links as it was described here: [Create node links](https://github.com/nodejs/help/wiki/Installation#to-create-a-sudo-link)
    * Install Node.js using Node Version Manager. The detail documentation is here: [Install Node via nvm](https://nodesource.com/blog/installing-node-js-tutorial-using-nvm-on-mac-os-x-and-ubuntu/).

   For those who has previously installed node and wants to update to newer version please see this instruction:[Update node and npm](https://www.hostingadvice.com/how-to/update-node-js-latest-version/). To make sure that you have installed supported versions of Node.js and npm please run next commands and see the versions:

    `node -v`

    `npm -v`

### Install Polymer CLI
Install Polymer CLI using the following command: `npm install -g polymer-cli`. In some cases when you encountered with problem during polymer installation, you should try this command: `sudo npm install -g polymer-cli` and as the last resort, if the previous command didn't work, use this one: `sudo npm install --unsafe-perm=true -g polymer-cli`.

In order to install polymer on windows please follow this [Instruction in section: Installing Polymer CLI pre-requisites on Windows 10](https://polymer-library.polymer-project.org/3.0/docs/tools/polymer-cli) 