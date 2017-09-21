# Creating a Docker image.
The docker image will be used do build our project to latter be deployed.

## Docker image building blocks explanation.

### FROM
The FROM instruction in a dockerfile tells which image to start the building of this new image.
In our case we are going to use an Ubuntu image, specifically the the Xenial (16.04) version.
So, in our dockerfile file we write

> FROM ubuntu:xenial # From Ubuntu operating system the image tagged xenial, which means xenial version.

### RUN
Now, in order to have all our application operating system dependencies, we need to run some commands to install them.
So, now is the moment to update the system and install other programs too. For example we could have a RUN command as follows:

> RUN apt update

This way we update the system. Or if you want to break the command in several lines just do it with '\':

> RUN apt update && apt install -y \

>    git \

>    vim \

>    wget \

### CMD
This instruction is used to run a command after all the RUN instructions have been executed. One could run an echo:

> CMD ["echo", "Shit is done!"]

Docker, by default, runs /bin/bash as I'm aware of.

## Building a docker file image

If your dockerfile image has the name 'dockerfile':

> docker build -t your-tag .

If your dockerfile image has another name:

docker build -f your-dockerfile-name -t your-tag .
