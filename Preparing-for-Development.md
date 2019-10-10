This document helps you get started developing code for Istio.
If you follow this guide and find some problem, please take
a few minutes to update this page.

Istio components only have few external dependencies you
need to set up before being able to build and run the code.

- [Setting up Go](#setting-up-go)
- [Setting up Docker](#setting-up-docker)
- [Setting up fpm](#setting-up-fpm)
- [Other dependencies](#other-dependencies)
- [Setting up Kubernetes](#setting-up-kubernetes)
    - [IBM Cloud Container Service](#ibm-cloud-container-service)
    - [Google Kubernetes Engine](#google-kubernetes-engine)
    - [Minikube](#minikube)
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

## Setting up fpm

Istio uses [fpm](https://fpm.readthedocs.io/en/latest/) to build some packages. You will need to follow [fpm install instructions](http://fpm.readthedocs.io/en/latest/installing.html) to setup it.

## Other Dependencies

The Istio GitHub repository contains an up-to-date `vendor` directory, which contains all of the dependencies for Istio. See the [Vendor FAQ](https://github.com/istio/istio/wiki/Vendor-FAQ) for questions related to dependencies.

## Setting up Kubernetes

If you are working on Istio in a Kubernetes environment, we require
Kubernetes version 1.7.3 or higher. Follow the steps outlined 
[here](https://istio.io/docs/setup/kubernetes/prepare/)
to setup a Kubernetes cluster with Minikube, or launch a cluster in IBM
Cloud Container Service, Google Kubernetes Engine or OpenShift.

### Additional steps for GKE

- For GKE clusters running 1.6 or 1.7, add `--no-enable-legacy-authorization`
to the list of gcloud flags to fully enable RBAC in GKE. (This is the default
in 1.8 or later).

- Update your kubeconfig file with appropriate credentials to point kubectl
to the cluster created in GKE.

    ```bash
    gcloud container clusters get-credentials NAME --zone=ZONE
    ```

#### Additional notes for Minikube

Minikube version >= v0.25.0 is required for proper certificate
configuration for GenericAdmissionWebhook feature. Get the latest version
from
[minikube release page](https://github.com/kubernetes/minikube/releases)
for your platform.

If you are using kubernetes with version >= v1.8.0 for kubeadm, the
extra-config and RBAC flags will be enabled by default. Explicitly
enabling them will actually cause errors. Please run:

```bash
minikube start --bootstrapper kubeadm
```

If you are using kubernetes with version < v1.8.0, you need to specify
the extra-config and RBAC flags explicitly. Please run:

```bash
minikube start \
	--extra-config=controller-manager.ClusterSigningCertFile="/var/lib/localkube/certs/ca.crt" \
	--extra-config=controller-manager.ClusterSigningKeyFile="/var/lib/localkube/certs/ca.key" \
	--extra-config=apiserver.Admission.PluginNames=NamespaceLifecycle,LimitRanger,ServiceAccount,PersistentVolumeLabel,DefaultStorageClass,DefaultTolerationSeconds,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,ResourceQuota \
	--kubernetes-version=v1.9.0
```

To enable RBAC, add `--bootstrapper kubeadm --extra-config=apiserver.Authorization.Mode=RBAC` to `minikube start` command, in addition to the flags above.

### Setting up environment variables

Set up your GOPATH, add a path entry for Go binaries to your PATH, set the ISTIO
path, and set your GITHUB_USER used later in this document. These exports are
typically added to your `~/.profile`:

```shell
export GOPATH=~/go
export PATH=$PATH:$GOPATH/bin
export ISTIO=$GOPATH/src/istio.io # eg. ~/go/src/istio.io

# Note that you can also set many variables used by the project Makefiles in
# $ISTIO/.istiorc.mk, which in some circumstances may be more convenient.

# Please change HUB to the desired HUB for custom docker container
# builds.
export HUB="docker.io/$USER"

# The Istio Docker build system will build images with a tag composed of
# $USER and timestamp. The codebase doesn't consistently use the same timestamp
# tag. To simplify development the development process when later using
# updateVersion.sh you may find it helpful to set TAG to something consistent
# such as $USER.
export TAG=$USER

# If your github username is not the same as your local user name (saved in the
# shell variable $USER), then replace "$USER" below with your github username
export GITHUB_USER=$USER

# Specify which Kube config you'll use for testing. This depends on whether
# you're using Minikube or your own Kubernetes cluster for local testing
# For a GKE cluster:
export KUBECONFIG=${HOME}/.kube/config
# Alternatively, for Minikube:
# export KUBECONFIG=${GOPATH}/src/istio.io/istio/.circleci/config

```

Execute once, to create a directory for the Istio source trees.

```shell
mkdir -p $ISTIO
```

As the steps recommended in this section change the $PATH and environment,
you will need to reload the environment.

### Enabling bash completion for `make`

The default bash-completion for make does not look for files called anything other than `Makefile`.
Add the following to your `~/.profile` to see all make targets provided by Istio repos:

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