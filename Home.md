Welcome to the ember-zli wiki!

# Installation

## From NPM

You will need to setup NodeJS (>= 22.22.0) and npm first.

Then you can install `ember-zli`:
```bash
npm install -g ember-zli
```

`ember-zli` command should then be available globally.

## From release tarballs

You can find standalone tarballs in https://github.com/Nerivec/ember-zli/releases. Several architectures are supported. NodeJS is packed in, so these should require no additional installation.

You can execute `ember-zli` inside the `bin` folder.

> [!NOTE]
> `*.tar.gz` and `*.tar.xz` contain the same data, just archived in different formats.

> [!IMPORTANT]
> Windows OS: You may see some errors while extracting the archive because it cannot create some symbolic links. You should be able to safely ignore these.

# Usage

Most commands for `ember-zli` have/require no argument and instead rely on interactive menus that will ask for required information as necessary. Navigation is done through the usual keys in a command line program: UP/DOWN arrows, Y (yes), N (no), SPACEBAR (check/uncheck), ENTER (validate), etc.

> [!NOTE]
> Menus that alter the state of the EmberZNet stack may prompt for a restart after executing, to reload the stack.

> [!IMPORTANT]
> `ember-zli` uses the `ember` driver from [zigbee-herdsman](https://github.com/Koenkk/zigbee-herdsman) under the hood. As such, it roughly has the same firmware requirements as [Zigbee2MQTT ember](https://www.zigbee2mqtt.io/guide/adapters/emberznet.html); firmware 7.4.x minimum.

# Data folder

The data folder is located in your home directory by default.
You can change that path with the environment variable `EMBER_ZLI_DATA_DIR`.

Inside the `ember-zli` folder, you will find log files from previous/current executions, configuration files, and the various files saved, from various menus, in "default location".

# Serial drivers

- CH9102: https://www.wch-ic.com/search?q=CH9102&t=downloads
- CP210x: https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads
