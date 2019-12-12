The container build system works well on Macintosh. These screenshots
show the preferences that should be set to enable smooth operation of
Istio development on the Mac platform. At this time please do not run
Docker `edge` but instead run a stable version of Docker.

[[/images/docker-general-tab.png|Docker General Tab]]

Mandatory:
- Unset Security store Docker logins in MacOS keychian

Optional:
- Set Start Docker Desktop when you log in
- Set Automatically check for updates
- Unset send usage statistics

[[/images/docker-file-sharing-tab.png|Docker File Sharing Tab]]

Mandatory:
- Do not modify

[[/images/docker-disk-tab.png|Docker Disk Tab]]

Mandatory:
- Do not modify

[[/images/docker-advanced-tab.png|Docker Advanced Tab]]

Mandatory:
- Set 4 or more CPUs
- Set 8GB of Memory
- Set 4GB of Swap

[[/images/docker-daemon-tab.png|Docker Daemon Tab]]

Mandatory:
- Do not modify

[[/images/docker-kubernetes-tab.png|Docker Kubernetes Tab]]

Mandatory:
- Enable Kubernetes

Optional:
- Disable Deploy Docker Stacks to Kubernetes by default
- Show system containers

After enabling Kubernetes, you will be presented with a confirmation
screen. Please confirm the installation of Kubernetes and brew some coffee.

[[/images/docker-kubernetes-install-tab.png|Docker Kubernetes Tab]]

Sign into Docker Hub:
[[/images/docker-sign-in-menu.png|Docker Signin Menu]]

Enter your Docker Hub login and password:
[[/images/docker-enter-password.png|Docker Password Entry Dialog]]
