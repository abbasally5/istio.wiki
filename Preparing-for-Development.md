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

## Setting up Go

Many Istio components are written in the [Go](https://golang.org) programming language.
To build, you'll need a Go development environment. If you haven't set up a Go development
environment, please follow [these instructions](https://golang.org/doc/install)
to install the Go tools.

Istio currently builds with Go 1.13

## Setting up Docker

Istio has a Docker build system for creating and publishing Docker images.
To leverage that you will need:

- **Docker platform:** To download and install Docker follow [these instructions](https://docs.docker.com/install/).

- **Docker Hub ID:** If you do not yet have a Docker ID account you can follow [these steps](https://docs.docker.com/docker-id/) to create one. This ID will be used in a later step when setting up the environment variables.

- **Docker credential storage:** Istio is also moving to a build system which [builds inside containers](https://docs.google.com/document/d/1vBEt4RyHu2Ywqx6CQk8pHm6wrJCIi4UNLw3xrJdHFtA). If you are using Docker's
ability to store your credentials securely, the build container does not have access to your credentials
and the Docker push of images will fail. There are two ways to get around this issue:
  1. Turn off the secure storing of your credentials in Docker:
      * Click on the Docker icon in the menu bar, go to Preferences.
      * The option “Securely store Docker logins in macOS keychain” is enabled by default. Disable it. Then restart Docker and login using ‘docker login’.
      * This creates a plaintext-passwords.json which contains the encoded credentials needed to login to Docker hub. The build tooling will find the password and pass it into the build container.
  2. If you don't want to store the password in the file or are unable to disable the option above, you can run the makefile `docker.push` target locally and not within the container. To do this

      ```shell
      BUILD_WITH_CONTAINER=0 make docker.push
      ```

## Setting up Kubernetes

If you are working on Istio in a Kubernetes environment, we require
Kubernetes version 1.13 or higher. Follow the steps outlined 
[here](https://istio.io/docs/setup/platform-setup/)
to setup a Kubernetes cluster.

### Setting up environment variables

Set up your GOPATH, add a path entry for Go binaries to your PATH, set the ISTIO
path, and set your GITHUB_USER used later in this document. These exports are
typically added to your `~/.profile`:

```shell
# This defines the docker hub to use when running integration tests and building docker images
export HUB="docker.io/$USER"

# This defines the docker tag to use when running integration tests and building docker images
export TAG=$USER
```

### Enabling bash completion for `make`

The default bash-completion for make does not look for files called anything other than `Makefile`.
Add the following to your `~/.profile` to see all make targets provided by Istio repos:

    complete -W "\`find . -iname \"?akefil*\" | xargs -I {} grep -hoE '^[a-zA-Z0-9_.-]+:([^=]|$)' {} | sed 's/[^a-zA-Z0-9_.-]*$//' | sort -u\`" make

### [Down level versions of `make`](https://github.com/istio/istio/issues/19381)

Some people have older versions of `make` on their development machines. MacOS is one known instance of having an older version of `make`. If the build is running locally, and not in the build container which has a version of `make` that works, the build may fail with messages like:

```shell
make: *** No rule to make target `/Users/someuser/work/go/out/linux_amd64/release/pilot-discovery', needed by `docker.pilot'.  Stop.
```

To get around the issue, add the `build-linux` target into your list of targets or make that target before your run.


    complete -W "\`find . -iname \"?akefil*\" | xargs -I {} grep -hoE '^[a-zA-Z0-9_.-]+:([^=]|$)' {} | sed 's/[^a-zA-Z0-9_.-]*$//' | sort -u\`" make

### Setting up a personal access token

This is only necessary for core contributors in order to push changes to the main repos.
You can make pull requests without two-factor authentication
but the additional security is recommended for everyone.

To be part of the Istio organization, we require two-factor authentication, and
you must setup a personal access token to enable push via HTTPS. Please follow
[these instructions](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/)
for how to create a token.
Alternatively you can [add your SSH keys](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

### What's next?

Once you've set up the prerequisites, continue with [Using the Code Base](https://github.com/istio/istio/wiki/Using-the-Code-Base)
for more details about how to build & test Istio. You can also check out the
wiki sidebar for lots of other useful resources.