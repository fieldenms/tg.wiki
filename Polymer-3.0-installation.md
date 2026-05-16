This article describes how to install Polymer 3.0.

Before you install Polymer you should make sure that all prerequisites were properly installed and their versions are supported by Polymer.

### Install the Polymer 3.0 prerequisites

1. Install Git, the detail information about how to install git can be fond here: [Install Git](https://git-scm.com/download/)

2. Install npm and Node.js. Currently Polymer supports node 8.x => 22.x versions and npm 3.x => 10.x versions. If you have previously installed node and npm, please make sure that their versions are supported, and update them otherwise. You can choose one of the options below to install Node.js and npm:
    * Download and install binaries. Detail documentation can be found here: [Download Node](https://nodejs.org/en/download/) and here: [Node installation instruction](https://github.com/nodejs/help/wiki/Installation). If you followed this instruction please do create links as it was described here: [Create node links](https://github.com/nodejs/help/wiki/Installation#to-create-a-sudo-link)
    * Install Node.js using Node Version Manager. The detail documentation is here: [Install Node via nvm](https://nodesource.com/blog/installing-node-js-tutorial-using-nvm-on-mac-os-x-and-ubuntu/).

   For those who has previously installed node and wants to update to newer version please see this instruction:[Update node and npm](https://www.hostingadvice.com/how-to/update-node-js-latest-version/). To make sure that you have installed supported versions of Node.js and npm please run next commands and see the versions:

    `node -v`

    `npm -v`

[Installing through `nvm`](https://github.com/nvm-sh/nvm?tab=readme-ov-file#manual-install) is a recommended way. If you want to have `node / npm / rollup / terser etc.` on the path everywhere, place the following snippet into both `.profile` and `.bashrc|.zshrc`.

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

Also add the following snippet to `.profile` to eliminate the need to specify `NODE_PATH` and `NODE_OPTIONS` in `Vulcanize` launchers (in this case only `[src/main/resources/]application-*.properties` will be needed).

```bash
export NODE_PATH="$(npm root -g)"
export NODE_OPTIONS="--max-old-space-size=3072"
```

### Install Polymer CLI
Install Polymer CLI using the following command: `npm install -g polymer-cli`. If the previous command caused an exception, then please try this command: `sudo npm install -g polymer-cli` and as the last resort, use this one: `sudo npm install --unsafe-perm=true -g polymer-cli`. After that please make sure that polymer was installed properly, to do that please restart the terminal and type: `polymer --version`. If you can see the Polymer-CLI version then everything is fine, otherwise you can create a link for the installed polymer. In order to do that you should know where it was installed. The next command: `npm root -g` will print out the path to the global npm directory where all global packages should be installed. Then create link using this command:

`sudo ln -s $GLOBAL_NPM_PATH/polymer-cli/bin/polymer.js /usr/bin/polymer`

replacing `$GLOBAL_NPM_PATH` with the path received by the previous command.

In order to install polymer on windows please follow this [Instruction in section: Installing Polymer CLI pre-requisites on Windows 10](https://polymer-library.polymer-project.org/3.0/docs/tools/polymer-cli)

### Install / Update Polymer components and other dependencies

In order to install or update Polymer and its components and all other Javascript dependencies `cd` to `platform-web-ui/src/main/resources` directory and run `install-polymer.sh` (for linux) or `install-polymer.sh1` (for Windows) script.

### Install building tools

Install the following tools, which are required: `npm install -g @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-json rollup-plugin-import-css`.

### Update building tools

1. Check current versions: `npm list -g npm @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-json rollup-plugin-import-css --depth=0`.
2. Update: `npm install -g npm @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-json rollup-plugin-import-css`.
3. Check current versions again: `npm list -g npm @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-json rollup-plugin-import-css --depth=0`.

The following versions were checked (at the time of [#2739](https://github.com/fieldenms/tg/issues/2739)):
```
├── @rollup/plugin-commonjs@29.0.2
├── @rollup/plugin-json@6.1.0
├── @rollup/plugin-node-resolve@16.0.3
├── npm@11.14.1
└── rollup-plugin-import-css@4.2.1
```

### Install vulcanisation tools

Three node components are required: `rollup`, `rollup-plugin-root-import` and `terser`. 
Install them by running `npm install -g rollup@^2 terser rollup-plugin-root-import`.

### Update vulcanisation tools

It is recommended to update vulcanisation tools to support newer JavaScript features, such as [Optional chaining](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining), [Import attributes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import/with) etc.

To update
1. Check current versions: `npm list -g rollup terser rollup-plugin-root-import --depth=0`.
2. Update: `npm install -g rollup@^2 terser rollup-plugin-root-import`.
3. Check current versions again: `npm list -g rollup terser rollup-plugin-root-import --depth=0`.

Please note, that currently Rollup 2.x is used for vulcanisation. The migration to 4.x is on the [roadmap](https://github.com/fieldenms/tg/issues/2350) (68.).

The following versions were checked (at the time of [#2739](https://github.com/fieldenms/tg/issues/2739)):
```
├── rollup-plugin-root-import@1.0.0
├── rollup@2.80.0
└── terser@5.47.1
```

### Running vulcaniser
In order to run vulcanise, two environment variables need to be specified as parameters to the Java process:
1. `NODE_PATH` -- for Ubuntu this could be `/usr/local/lib/nodejs/node-v10.15.0/lib/node_modules`, for macOS this could be `/usr/local/lib/node_modules`, for Windows this could be `C:\Users\<user>\AppData\Roaming\npm\node_modules`.

2. `NODE_OPTIONS` -- vulcanisation is memory hangry; need to specify this variable as `--max-old-space-size=3072`.

Please refer two screen captures below as an example for configuring a runner in Eclipse.

![Run Configuration->Main](https://github.com/fieldenms/tg/blob/3d085c7779d1578f8600916a19147ae5a79fec54/platform-doc/screencaptures/01-eclipse-run-vulcaniser.png)

![Run Configuration->Arguments](https://github.com/fieldenms/tg/blob/19f02f922f2dacb75669c68b3207244cef7e3962/platform-doc/screencaptures/02-eclipse-run-vulcaniser.png)

The following program arguments worked under Windows:
```
application.properties C:\Progra~1\nodejs;C:\Users\<user>\AppData\Roaming\npm NODE_PATH=C:\Users\<user>\AppData\Roaming\npm\node_modules NODE_OPTIONS="--max-old-space-size=3072"
```

The following is not required since #2567:
~In addition, if an application is intended to be run in the "time-zone independent" mode, vulcanisation must be performed with the same time-zone as intended for deployment. A time-zone should be specified as a JVM parameters. For example, `-Duser.timezone=America/New_York`. The time-zone value gets encoded into the vulcanised resource.~