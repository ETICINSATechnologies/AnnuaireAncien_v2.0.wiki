# Docker 

## Introduction
We use *Docker* in order to facilitate the deployment on the server and to allow a quicker development, without needed installing many packages.

## Prerequisites
You need to have docker installed on your computer :
- **Windows** You can download [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows)
- **Linux** You can follow this [tutorial](https://docs.docker.com/install/linux/docker-ce/ubuntu).
When it's down, on windows you have to execute Docker toolbox.

## Development

### Dockerfile
```Dockerfile
FROM node:alpine

ENV NPM_CONFIG_LOGLEVEL warn

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

COPY package.json /usr/src/app/

RUN npm install

ADD src/ /usr/src/app/src
ADD public /usr/src/app/public

CMD ["npm", "start"]

EXPOSE 3000
```

### Build docker image
You need to be in the app's directory to execute the following command (this can take a while).
```console
$ docker build ./ -t annuaire-dev
```
The `-t` option is used to tagged the build and facilitates its identification.

### Start the container
Type the following to launch the container.
```console
$ docker run -it -p 3000:3000 -v $(pwd)/src:/app/src annuaire-dev
```
The `-v` option is used to create a share folder between the src folders of your computer and of the container in order to recompile the project when this folder is modified.



