## Native

To run HuePlex natively, you will need to install [Node JS](https://nodejs.org/) on to your machine. Node 18.15.0 LTS is the version this application was created to be run on, but it is possible that older versions could still work.

Even though HuePlex was meant to be ran through a Docker container, it can still be ran natively on Windows, Linux, and MacOS. Shell scripts have been included to aid in the running of the application

### Windows

To install HuePlex on Windows you will need to clone the GitHub repository to your local machine. This can either be done by installing [Git for Windows](https://gitforwindows.org/) and cloning through the command line, or by downloading the latest commit from either the [main](https://github.com/chadwpalm/HuePlex/archive/refs/heads/main.zip) or [develop](https://github.com/chadwpalm/HuePlex/archive/refs/heads/develop.zip) branch. You may also choose a method of your choice for obtaining the source code (i.e. [GitHub Desktop](https://desktop.github.com/)).

If you wish to install git and clone from the command line, navigate to the parent directory of where you want to install HuePlex and enter into the terminal:

Mainline Branch:

`git clone https://github.com/chadwpalm/HuePlex.git -b main`

Development Branch:

`git clone https://github.com/chadwpalm/HuePlex.git -b develop`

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

`git clone https://github.com/chadwpalm/HuePlex.git -b main`

Development Branch:

`git clone https://github.com/chadwpalm/HuePlex.git -b develop`

Once you have cloned or unzipped HuePlex into the HuePlex directory, you will need to install the necessary node modules for both the frontend and the backend of the application. Then you will need to build the frontend into a single static page which will be served by the backend Node server.

```
$ cd HuePlex
$ cd frontend
$ npm install
$ npm run build
$ cd ..
$ npm install
$ sh start.sh
```