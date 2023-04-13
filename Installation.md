HuePlex comes pre-built as a Docker image and is the preferred way to run the application, but there are also instructions included if you wish to download the source and run it natively on your device.

## Docker

### Location

Docker images for HuePlex can be found at: [chadwpalm/HuePlex](https://hub.docker.com/repository/docker/chadwpalm/hueplex)

### Tags

|Tags|Description|
|--|--|
|latest|The latest stable release|
|#.#.#.#|Stable releases by version number|
|develop|The latest development release|
|develop-#.#.#.#|Development release by version number|

The **latest** tag will always be the latest stable release. You can also run images that are of a particular version number. These will simple show the version number. The **develop** tag will be the latest development release. Development releases will have newer features to be tested, but cannot be guaranteed to be stable. Earlier development releases can be also be used and they contain a version number preceded by the word **develop**.

### Usage

#### docker cli
```
docker run -d \
  --name=hueplex \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=America/Los_Angeles \
  -v /path/to/config:/config \
  -p 3939:3939 \
  --restart unless-stopped \
  chadwpalm/hueplex:latest
```
|Param|Description|
|----|---|
|--name|The name you want to give to the container.|
|-e PUID|The user id for the settings file.|
|-e GUID|The group id for the settings file.|
|-e TZ|Sets the time zone for the logs.|
|-v|\<path to config on host>:\<path to config in container><br />The left of the colon will be the path to the config on the host machine. The right of the colon<br />will be the path of the config in the container. This should always be **/config**.|
|-p|\<host port>:\<container port><br />The port on the left of the colon will be the port the browser and Plex will see when accessing<br />the UI and webhooks. The right of the colon is the port within the container. This should always<br />be **3939** as that is the port the Node server runs on.|
|--restart|Docker [restart behavior](https://docs.docker.com/engine/reference/commandline/run/#restart).|

Note: Even though the config file is typically not accessed by any other software (though this does not discourage anyone who wants to write one), setting the `PUID` and `GUID` variables to match the host's user and group can help resolve any permission issues.

#### docker compose
```
  hueplex:
    image: chadwpalm/hueplex:develop
    container_name: hueplex
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/Los_Angeles
    ports:
      - 3939:3939
    volumes:
      - /path/to/config:/config
    restart: unless-stopped
```


## Native

To run HuePlex natively, you will need to install [Node JS](https://nodejs.org/) on to your machine. Node 18.15.0 LTS is the version this application was created to be run on, but it is possible that older versions could still work.

Even though HuePlex was meant to be ran through a Docker container, it can still be ran natively on Windows, Linux, and MacOS. Shell scripts have been included to aid in the running of the application.

### Windows

To install HuePlex on Windows you will need to clone the GitHub repository to your local machine. This can either be done by installing [Git for Windows](https://gitforwindows.org/) and cloning through the command line, or by downloading the latest commit from either the [main](https://github.com/chadwpalm/HuePlex/archive/refs/heads/main.zip) or [develop](https://github.com/chadwpalm/HuePlex/archive/refs/heads/develop.zip) branch. You may also choose a method of your choice for obtaining the source code (i.e. [GitHub Desktop](https://desktop.github.com/)).

If you wish to install git and clone from the command line, navigate to the parent directory of where you want to install HuePlex and enter into the terminal:

Mainline Branch:

    git clone https://github.com/chadwpalm/HuePlex.git -b main

Development Branch:

    git clone https://github.com/chadwpalm/HuePlex.git -b develop

Once you have cloned or unzipped HuePlex into the HuePlex directory, you will need to install the necessary node modules for both the frontend and the backend of the application. Then you will need to build the frontend into a single static page which will be served by the backend Node server.

```
C:\> cd HuePlex
C:\HuePlex> cd frontend
C:\HuePlex\frontend> npm install
C:\HuePlex\frontend> npm run build
C:\HuePlex\frontend> cd ..
C:\HuePlex\> npm install
C:\HuePlex\> run
```

### Linux

To install HuePlex on Linux you will need to clone the GitHub repository to your local machine. This can either be done by installing Git through your Linux distro's package manager and cloning through the command line, or by downloading the latest commit from either the [main](https://github.com/chadwpalm/HuePlex/archive/refs/heads/main.zip) or [develop](https://github.com/chadwpalm/HuePlex/archive/refs/heads/develop.zip) branch.

If you wish to install git and clone from the command line, navigate to the parent directory of where you want to install HuePlex and enter into the terminal:

Mainline Branch:

    git clone https://github.com/chadwpalm/HuePlex.git -b main

Development Branch:

    git clone https://github.com/chadwpalm/HuePlex.git -b develop

Once you have cloned or unzipped HuePlex into the HuePlex directory, you will need to install the necessary node modules for both the frontend and the backend of the application. Then you will need to build the frontend into a single static page which will be served by the backend Node server.

```
$ cd HuePlex
$ cd frontend
$ npm install
$ npm run build
$ cd ..
$ npm install
$ mkdir /config
$ sh start.sh
```

HuePlex stores its settings file in the /config of your system. This may cause permission issues when starting up the application for the first time. HuePlex will first attempt to create the /config directory and then create the settings initial file in that directory. The application may not be able to create the folder if it is ran by a non-root account. You may need to create the directory manually first before starting the application for the first time. HuePlex will take in PUID and PGID environment variables on start up and set the settings file to those IDs. If you don't supply IDs, HuePlex will set the settings file to the same account IDs that the application is ran from.

### Run as Background Process

Running HuePlex using the instuction above will start up the application, but the terminal window it is ran from will need to stay open. You can run HuePlex as a background process, but this document will not go into details on how to set it up to do that.

Here are some suggested solutions that might help you in this matter:

* [Systemd](https://stackoverflow.com/a/29042953/339122) (Linux)
* [Launchd](https://stackoverflow.com/a/25998406/339122) (Mac)
* [node-windows](https://stackoverflow.com/a/15616912/339122) (Windows)
* [PM2](https://stackoverflow.com/a/17005935/339122) (Node.js)

## Setting Up Webhooks

HuePlex is dependent on the use of webhooks coming from a Plex Media Server to function.

> Currently, the use of webhooks requires a Plex Pass

You must be a Plex Media Server admin to access the webhooks setting on the server. From you Plex settings under your account name, select the **Webhooks** menu item to open up the webhooks page. Click the **Add Webhook** button. You will be prompted to enter a URL. The format for the URL is as follows:

    http://<ip_address>:<port>/webhook

The IP address will be the address where HuePlex is running. The port number will depend on whether HuePlex is running natively or within a Docker container. If running natively, the default port will be 3939. If running in a Docker container, the port will be what was set as the _external_ port when the Docker container was initiated. Unless changed this will probably also be port 3939.

It is also important that the URL has /webhook includes as that is the landing URL where webhooks are processed within HuePlex.

Once changes are saved all webhooks will be sent to HuePlex and will start processing client profiles.