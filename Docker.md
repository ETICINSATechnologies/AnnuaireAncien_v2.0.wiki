# Docker 

## Introduction
We use *Docker* in order to facilitate the deployment on the server and to allow a quicker development, without needed installing many packages. This tutorial is based in its major part on this [tutorial](https://mherman.org/blog/dockerizing-a-react-app/).

## Prerequisites
You need to have docker installed on your computer :
- **Windows** You can download [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows)
- **Linux** You can follow this [tutorial](https://docs.docker.com/install/linux/docker-ce/ubuntu).
When it's down, on windows you have to execute Docker toolbox.

## Development

### Dockerfile-dev
```Dockerfile
# base image
FROM node:alpine

# set working directory
RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

# install and cache app dependencies
COPY . ./
RUN yarn install

# start app
CMD ["npm", "start"]

EXPOSE 3000
```

This image is based on a light version of node. We have created the directory `/usr/src/app` in which all the files of the application will be located. We made this directory the working directory. Then we copy all the files and directories from the root, except those who are excluded (in `.dockerignore`). We also install the needed packages. When we will execute the container it will run `npm start` and the app will be available from the port `3000` of the container.

### Build docker image
You need to be in the app's directory to execute the following command (this can take a while).
```console
$ docker build ./ -f Dockerfile-dev -t annuaire-dev
```
- The `-t <image-name>` option is used to tagged the build and facilitates its identification.
- The `-f <dockerfile>` option is used to precise the dockerfile needed to construct the image. If you have only one dockerfile call `dockerfile`, no need to add this.

### Start the container

**Warning** The shared folder will not work with this config on windows because we use a virtual machine to run the docker commands. We then need to execute some more commands:
```console
$ docker-machine create -d virtualbox annuaire
$ eval $(docker-machine env annuaire)
```

Type the following to launch the container.
```
$ docker run -it -v ${PWD}:/usr/src/app -p 3000:3000 -e CHOKIDAR_USEPOLLING=true annuaire-dev
```
- The `-v` option is used to create a share folder between the src folders of your computer and of the container in order to recompile the project when this folder is modified.
- The `-p` option is used to define the ports of the machine and of the container on which the app will be available.
- The `-e` option is used to have the hot-reloading with the virtual machine.

## Production

### Dockerfile-prod
```Dockerfile
### STAGE 1: Build ###
FROM node:alpine as build
RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app
ENV PATH /usr/src/app/node_modules/.bin:$PATH
COPY package.json /usr/src/app/package.json
RUN yarn install --silent
COPY . /usr/src/app
RUN npm run build

### STAGE 2: Production Environment ###
FROM nginx:alpine
RUN rm -rf /etc/nginx/conf.d
COPY conf /etc/nginx
COPY --from=build /usr/src/app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

For the production we only need to use the build folder. This is the goal of stage 1. The first image will be used only to get this folder and will be deleted afterward. It is also based on a light version of node and we almost use the same commands used in dev. 

We uses [nginx](https://www.nginx.com/) as a server for the application and the second image will thus be based on a light version of nginx. The default `conf.d` will be replaced by those in the `conf` folder in the root of the project. It is configured to handle request to the back-end and avoid a classical problem with `react-router`: because we have only one entry-point `/` in the app, the server cannot redirect properly to the good component as defined in `index.js`. So we need to tell him to redirect all the uri to `/`. 

The app will be available on the port 80. The `-g daemon off` indicates that the server will stay in first-ground. 

### Build docker image
You need to be in the app's directory to execute the following command (this can take a while).
```console
$ docker build ./ -f Dockerfile-prod -t annuaire-prod
```

### Start the container
Type the following to launch the container.
```
$ docker run -it -p 80:80 annuaire-prod
```