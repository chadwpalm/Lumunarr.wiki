Lumunarr comes pre-built as a Docker image and is the preferred way to run the application, but there are also instructions included if you wish to download the source and run it natively on your device.

> Note: Lumunarr has been tested and is fully supported for native and Docker installations on Linux and Windows operating systems. Use on virtualized environments—such as VMs, LXCs, or other hypervisor-based setups—may not be supported, as issues in these environments are likely to stem from the user’s setup rather than Lumunarr itself.

## Docker

### Location

Docker images for Lumunarr can be found at: [chadwpalm/Lumunarr](https://hub.docker.com/repository/docker/chadwpalm/lumunarr)

### Tags

|Tags|Description|
|--|--|
|latest|The latest stable release|
|#.#.#.#|Stable releases by version number|
|latest-arm|The latest stable release for ARM v7 (Raspberry Pi)|
|#.#.#.#-arm|Stable releases by version number for ARM v7 (Raspberry Pi)|
|develop|The latest development release|
|develop-#.#.#.#|Development release by version number|

The **latest** tag will always be the latest stable release. You can also run images that are of a particular version number. These will simply show the version number. The **develop** tag will be the latest development release. Development releases will have newer features to be tested, but cannot be guaranteed to be stable. Earlier development releases can be also be used and they contain a version number preceded by the word **develop**.

### Usage

#### docker cli
```
docker run -d \
  --name=lumunarr \
  --network host
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=America/Los_Angeles \
  -v /path/to/config:/config \
  --restart unless-stopped \
  chadwpalm/lumunarr:latest
```
|Param|Description|
|----|---|
|--name|The name you want to give to the container.|
|-e PUID|The user id for the settings file.|
|-e GUID|The group id for the settings file.|
|-e TZ|Sets the time zone for the logs and is also essential for using the sunrise/sunset schedule.|
|-v|\<path to config on host>:\<path to config in container><br />The left of the colon will be the path to the config on the host machine. The right of the colon<br />will be the path of the config in the container. This should always be **/config**.|
|-p|\<host port>:\<container port><br />The port on the left of the colon will be the port the browser and Plex will see when accessing<br />the UI and webhooks. The right of the colon is the port within the container. This should always<br />be **3939** as that is the port the Node server runs on.|
|--restart|Docker [restart behavior](https://docs.docker.com/engine/reference/commandline/run/#restart).|

Note: Even though the config file is typically not accessed by any other software (though this does not discourage anyone who wants to write one), setting the `PUID` and `GUID` variables to match the host's user and group can help resolve any permission issues.

#### docker compose
```
  lumunarr:
    image: chadwpalm/lumunarr:develop
    container_name: lumunarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/Los_Angeles
    network_mode: "host"
    volumes:
      - /path/to/config:/config
    restart: unless-stopped
```

Using `--network host` (CLI) or `network_mode: "host"` (Docker Compose) forces the Docker container to use the host's network configuration which includes the host's IP address, Netmask, Gateway, etc. This will allow the Hue Bridge discovery to be able to use mDNS for its search. Otherwise Lumunarr will use Hue Discovery and grab the bridge IP address from the Hue Cloud.

If you want to use a different port to access Lumunarr you will not be able to use host mode with the Docker container. Consult with Docker's documentation on how to re-route ports.

## Native

To run Lumunarr natively, you will need to install [Node JS](https://nodejs.org/) on to your machine.

Even though Lumunarr was meant to be ran through a Docker container, it can still be ran natively on Windows, Linux, and MacOS.

### Windows

To install Lumunarr on Windows you will need to clone the GitHub repository to your local machine. This can either be done by installing [Git for Windows](https://gitforwindows.org/) and cloning through the command line, or by downloading the latest commit from either the [main](https://github.com/chadwpalm/Lumunarr/archive/refs/heads/main.zip) or [develop](https://github.com/chadwpalm/Lumunarr/archive/refs/heads/develop.zip) branch. You may also choose a method of your choice for obtaining the source code (i.e. [GitHub Desktop](https://desktop.github.com/)).

If you wish to install git and clone from the command line, navigate to the parent directory of where you want to install Lumunarr and enter into the terminal:

Mainline Branch:

    git clone https://github.com/chadwpalm/Lumunarr.git -b main

Development Branch:

    git clone https://github.com/chadwpalm/Lumunarr.git -b develop

Once you have cloned or unzipped Lumunarr into the Lumunarr directory, you will need to install the necessary node modules for both the frontend and the backend of the application. Then you will need to build the frontend into a single static page which will be served by the backend Node server.

```
C:\> cd Lumunarr
C:\Lumunarr> cd frontend
C:\Lumunarr\frontend> npm install
C:\Lumunarr\frontend> npm run build
C:\Lumunarr\frontend> cd ..
C:\Lumunarr\> npm install
C:\Lumunarr\> npm start
```

### Linux

To install Lumunarr on Linux you will need to clone the GitHub repository to your local machine. This can either be done by installing Git through your Linux distro's package manager and cloning through the command line, or by downloading the latest commit from either the [main](https://github.com/chadwpalm/Lumunarr/archive/refs/heads/main.zip) or [develop](https://github.com/chadwpalm/Lumunarr/archive/refs/heads/develop.zip) branch.

If you wish to install git and clone from the command line, navigate to the parent directory of where you want to install Lumunarr and enter into the terminal:

Mainline Branch:

    git clone https://github.com/chadwpalm/Lumunarr.git -b main

Development Branch:

    git clone https://github.com/chadwpalm/Lumunarr.git -b develop

Once you have cloned or unzipped Lumunarr into the Lumunarr directory, you will need to install the necessary node modules for both the frontend and the backend of the application. Then you will need to build the frontend into a single static page which will be served by the backend Node server.

```
$ cd Lumunarr
$ cd frontend
$ npm install
$ npm run build
$ cd ..
$ npm install
$ mkdir /config
$ npm start
```

Lumunarr stores its settings file in the /config of your system. This may cause permission issues when starting up the application for the first time. Lumunarr will first attempt to create the /config directory and then create the settings initial file in that directory. The application may not be able to create the folder if it is ran by a non-root account. You may need to create the directory manually first before starting the application for the first time. Lumunarr will take in PUID and PGID environment variables on start up and set the settings file to those IDs. If you don't supply IDs, Lumunarr will set the settings file to the same account IDs that the application is ran from.

### Run as Background Process

Running Lumunarr using the instructions above will start up the application, but the terminal window it is ran from will need to stay open. You can run Lumunarr as a background process, but this document will not go into details on how to set it up to do that.

Here are some suggested solutions that might help you in this matter:

* [Systemd](https://stackoverflow.com/a/29042953/339122) (Linux)
* [Launchd](https://stackoverflow.com/a/25998406/339122) (Mac)
* [node-windows](https://stackoverflow.com/a/15616912/339122) (Windows)
* [PM2](https://stackoverflow.com/a/17005935/339122) (Node.js)