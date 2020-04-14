Istio provides a build system that uses containers build Istio components. This 
document helps you get started developing code for Istio on a Mac using the container 
build system. 

To use the container build system to build and run Istio code, the only dependencies 
that need to be satisfied are `make` and `docker`.


### Setting up Docker

* To download and install Docker, follow the instructions. 
  
  **Note:** At this time please do not run Docker Edge as the steps to disable secure storing of credentials don't seem to work. Instead run a stable version of Docker. I do notice the latest Stable version, 2.2.0.0, doesn't allow me to disable the setting. I'm not sure if it's because I had it enabled previously and maybe it's finding passwords in the Keychain.

* If you do not yet have a Docker ID account, you can follow these steps to create 
one. This ID will be used in a later step when setting up the Docker HUB environment 
variable.
* Update the following settings under Docker Preferences to enable the smooth 
operation of Istio development on a Mac platform (Click on the Docker icon and 
select Preferences). 

1. If you are using Docker's ability to store your credentials securely, the build
 container does not have access to your credentials and the Docker push of images 
 will fail. To get around this issue: 

   Turn off the secure storing of your credentials in Docker:

   * Click on the _General tab_ under _Preferences_
   * The option _Securely store Docker logins in macOS keychain_ is enabled by 
     default. Disable it. 
   * This creates a plaintext-passwords.json under your Docker home directory 
     which contains the encoded credentials needed to login to Docker hub. The build 
     tooling will find the password and pass it into the build container.

    [[/images/docker-general-tab.png|Docker General Tab]]

    Optional

    * Set _Start Docker Desktop _when you log in
    * Set _Automatically check for updates_
    * Unset _Send usage statistics_

2. Keep default settings under _File Sharing_
  
   [[/images/docker-file-sharing-tab.png|Docker File Sharing Tab]]

3. Keep default settings under _Disk_

   [[/images/docker-disk-tab.png|Docker Disk Tab]]

4. Update the following settings under _Advanced_

   * Set 4 or more CPUs
   * Set 8GB of Memory
   * Set 4GB of Swap

   [[/images/docker-advanced-tab.png|Docker Advanced Tab]]

5. Keep default settings under _Daemon_

   [[/images/docker-daemon-tab.png|Docker Daemon Tab]]

6. Enable _Kubernetes_.

   [[/images/docker-kubernetes-tab.png|Docker Kubernetes Tab]]

   Optional:

   * Disable Deploy Docker Stacks to Kubernetes by default
   * Show system containers

   After enabling Kubernetes, you will be presented with a confirmation
   screen. Please confirm the installation of Kubernetes and brew some coffee.

   [[/images/docker-kubernetes-install-tab.png|Docker Kubernetes Tab]]

6. Login to Docker through the web UI using the Docker hub login credentials you 
created earlier.

   [[/images/docker-sign-in-menu.png|Docker Signin Menu]]

   Enter your `Docker Hub` login and password:

   [[/images/docker-enter-password.png|Docker Password Entry Dialog]]

7. In addition to logging in to Docker through the Web UI, also login to Docker
   from the command using the command: 

   `docker login` 

   Enter the Docker hub credentials when prompted.



### Setting up Environment Variables

* Set `GOPATH` variable (add a path entry for Go binaries to your PATH)

    ```
     export GOPATH=$HOME/go
     export PATH=$PATH:$GOPATH/bin
    ```

* Set the `ISTIO` path

    `export ISTIO=$GOPATH/src/istio.io`

* Set your `GITHUB_USER` 

    `export GITHUB_USER=mariamj`

  The above exports(`GOPATH`, `ISTIO`, `GITHUB_USER`) are typically added to
  your `~/.bash_profile`.

* Set the docker `HUB` and `TAG` variables

     ```
     export USER=mariamj
     export HUB="docker.io/${USER}"
     export TAG=$USER
     ```

### Building the code with build container

* Clone the Istio repository to the `$ISTIO/istio` directory for the below
  commands to work correctly. 

     `cd $ISTIO/istio`

* To build all Istio components (e.g: Pilot, Mixer, Citadel and Galley) run
  the following command:

     `BUILD_WITH_CONTAINER=1 make docker`

* To build a specific Istio component (e.g Pilot), run the following command:

     `BUILD_WITH_CONTAINER=1 make docker.pilot`

* To push Istio images to Docker, run the following command:

     `BUILD_WITH_CONTAINER=1  make docker.push`

  Once the command completes successfully, verify that the images have 
  been uploaded correctly to your private Docker hub repository by 
  signing in to your Docker hub account at hub.docker.com using your 
  Docker credentials.
* To build and push Istio images, run the following target:

     `BUILD_WITH_CONTAINER=1 make docker`
	
  Doing a `docker images` will list all the Istio images created. Verify these
  images have been pushed to your private Docker hub repository by logging into
  Docker Hub using your Docker hub credentials.

* To remove any build artifacts, run the following command:  
 
    `BUILD_WITH_CONTAINER=1 make clean`
