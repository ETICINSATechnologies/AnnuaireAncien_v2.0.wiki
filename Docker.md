# Docker 

## Introduction
We use *Docker* in order to facilitate the deployment on the server and to allow a quicker development, without needed installing many packages.

## Prerequisites
You need to have docker installed on your computer :
- **Windows** You can download [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows)
- **Linux** You can follow this [tutorial](https://docs.docker.com/install/linux/docker-ce/ubuntu).
When it's down, on windows you have to execute Docker toolbox.

## Dockerfile
```Dockerfile
FROM node

ENV NPM_CONFIG_LOGLEVEL warn
ARG app_env
ENV APP_ENV $app_env

RUN mkdir -p /src/app
WORKDIR /src/app
COPY . ./

RUN npm install

CMD if [${APP_ENV} = production]; \
    then \
    npm install -g http-server &&  \
    npm run build &&  \
    cd build &&  \
    hs -p 3000; \
    else \
    npm run start; \
    fi

EXPOSE 3000
```

## Development

### Build docker image
You need to be in the app's directory to execute the following command (this can take a while).
```console
$ docker build ./ -t annuaire
```
The `-t` is used to tagged the build and facilitates its identification.

### Start the container
Type the following and get the id of the correct image
```console
$ docker images
```

## Deployment

### Build docker image

### Start the deployment

