This document helps you get started developing code for Istio.
If you follow this guide and find some problem, please take
a few minutes to update this page.

Istio components only have few external dependencies you
need to set up before being able to build and run the code.

- [Setting up Go](#setting-up-go)
- [Setting up Docker](#setting-up-docker)
- [Setting up Kubernetes](#setting-up-kubernetes)
- [Setting up environment variables](#setting-up-environment-variables)
- [Setting up personal access token](#setting-up-a-personal-access-token)
- [Issues](#issues)

## Setting up Go

Many Istio components are written in the [Go](https://golang.org) programming language.
To build, you'll need a Go development environment. If you haven't set up a Go development
environment, please follow [these instructions](https://golang.org/doc/install)
to install the Go tools.

Istio currently builds with Go 1.14

## Setting up docker

Istio has a docker build system for creating and publishing Docker images.
To use docker to build you will need:

- **docker tools:** To download and install Docker follow
[these instructions](https://docs.docker.com/install/).

- **docker hub ID:** If you do not yet have a docker ID account you can follow
[these steps](https://docs.docker.com/docker-id/) to create one. This ID will
 be used in a later step when setting up the environment variables.

- **Docker credential storage:** Istio has moved to a build system which
[builds inside a container](https://docs.google.com/document/d/1vBEt4RyHu2Ywqx6CQk8pHm6wrJCIi4UNLw3xrJdHFtA).
Credential transfer into the container is a work in progress. Credential transfer
works well on Linux, but not so well on Mac. To workaround Mac environmental problems:

    - Turn off secure storage of credential in Docker. This creates a
      plaintext-passwords.json which contains the encoded credentials
      needed to login to docker hub. The build tooling will find the password
      and pass it into the build container. MacOS specific instructions can
      be found [here](https://github.com/istio/istio/wiki/Preparing-for-Development-Mac).

    - If you don't want to store the password in the file or are unable to disable
      the option above, you can run the makefile `docker.push` target locally and
      not within the container. To do this

      ```shell
      BUILD_WITH_CONTAINER=0 make docker.push
      ```

## Setting up Kubernetes

If you are working on Istio in a Kubernetes environment, we require
Kubernetes version 1.16 or higher. Follow the steps outlined 
[here](https://istio.io/docs/setup/platform-setup/)
to setup a Kubernetes cluster.

## Setting up environment variables

Set up your HUB, TAG, and ISTIO. These environment variables are typically added to your `~/.profile`:

```shell
# This defines the docker hub to use when running integration tests and building docker images
# eg: HUB="docker.io/istio", HUB="gcr.io/istio-testing"
export HUB="docker.io/$USER"

# This defines the docker tag to use when running integration tests and building docker images
# eg: TAG=1.5.4, TAG=1.6.0-beta.1
export TAG=$TAG

# This defines a shortcut to change directories to $HOME/istio/istio.io
export ISTIO=$HOME/istio/istio.io
```

## Setting up a personal access token

This is only necessary for core contributors in order to push changes to the main repos.
You can make pull requests without two-factor authentication
but the additional security is recommended for everyone.

To be part of the Istio organization, we require two-factor authentication, and
you must setup a personal access token to enable push via HTTPS. Please follow
[these instructions](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/)
for how to create a token.
Alternatively you can [add your SSH keys](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

## Enabling bash completion for `make`

The default bash-completion for make does not look for files called anything other than `Makefile`.
Add the following to your `~/.profile` to see all make targets provided by Istio repos:

    complete -W "\`find . -iname \"?akefil*\" | xargs -I {} grep -hoE '^[a-zA-Z0-9_.-]+:([^=]|$)' {} | sed 's/[^a-zA-Z0-9_.-]*$//' | sort -u\`" make

## Issues

## What's next?

Once you've set up the prerequisites, continue with [Using the Code Base](https://github.com/istio/istio/wiki/Using-the-Code-Base)
for more details about how to build & test Istio. You can also check out the
wiki sidebar for lots of other useful resources.
