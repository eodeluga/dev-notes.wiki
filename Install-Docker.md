## Install using the repository
Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository.

#### Set up the repository
1. Update the apt package index and install packages to allow apt to use a repository over HTTPS:


 ````
 sudo apt-get update
 sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
 ````
2. Add Docker’s official GPG key:
 ````
 sudo mkdir -m 0755 -p /etc/apt/keyrings
 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
 ````
3. Use the following command to set up the repository:
 ````
 echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
 ````
#### Install Docker Engine
1. Update the _apt_ package index:
````
sudo apt-get update
````
> #### Receiving a GPG error when running ```apt-get update```?
>
> Your default _umask_ may be incorrectly configured, preventing detection of the repository public key file. Try granting read permission for the Docker public key file before updating the package index:
>
> ````
> sudo chmod a+r /etc/apt/keyrings/docker.gpg
> sudo apt-get update
> ````

2. Install Docker Engine, containerd, and Docker Compose.

To install the latest version, run:

    sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

3. Verify that the Docker Engine installation is successful by running the _hello-world_ image:

````
sudo docker run hello-world
````
This command downloads a test image and runs it in a container. When the container runs, it prints a confirmation message and exits.


## Linux post-installation steps for Docker Engine
These optional post-installation procedures shows you how to configure your Linux host machine to work better with Docker.














### Manage Docker as a non-root user
The Docker daemon binds to a Unix socket, not a TCP port. By default it’s the _root_ user that owns the Unix socket, and other users can only access it using _sudo_. The Docker daemon always runs as the _root_ user.

If you don’t want to preface the _docker_ command with _sudo_, create a Unix group called _docker_ and add users to it. When the Docker daemon starts, it creates a Unix socket accessible by members of the _docker_ group. On some Linux distributions, the system automatically creates this group when installing Docker Engine using a package manager. In that case, there is no need for you to manually create the group.

Warning

The docker group grants root-level privileges to the user. For details on how this impacts security in your system, see [Docker Daemon Attack Surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface).

Note

To run Docker without root privileges, see [Run the Docker daemon as a non-root user (Rootless mode)](https://docs.docker.com/engine/security/rootless/).

To create the docker group and add your user:

Create the docker group.


 sudo groupadd docker
Add your user to the docker group.


 sudo usermod -aG docker $USER
Log out and log back in so that your group membership is re-evaluated.

If you’re running Linux in a virtual machine, it may be necessary to restart the virtual machine for changes to take effect.

You can also run the following command to activate the changes to groups:


 newgrp docker
Verify that you can run docker commands without sudo.


 docker run hello-world
This command downloads a test image and runs it in a container. When the container runs, it prints a message and exits.

If you initially ran Docker CLI commands using sudo before adding your user to the docker group, you may see the following error:

WARNING: Error loading config file: /home/user/.docker/config.json -
stat /home/user/.docker/config.json: permission denied
This error indicates that the permission settings for the ~/.docker/ directory are incorrect, due to having used the sudo command earlier.

To fix this problem, either remove the ~/.docker/ directory (it’s recreated automatically, but any custom settings are lost), or change its ownership and permissions using the following commands:


 sudo chown "$USER":"$USER" /home/"$USER"/.docker -R
 sudo chmod g+rwx "$HOME/.docker" -R
Configure Docker to start on boot with systemd
Many modern Linux distributions use systemd to manage which services start when the system boots. On Debian and Ubuntu, the Docker service starts on boot by default. To automatically start Docker and containerd on boot for other Linux distributions using systemd, run the following commands:


 sudo systemctl enable docker.service
 sudo systemctl enable containerd.service
To stop this behavior, use disable instead.


 sudo systemctl disable docker.service
 sudo systemctl disable containerd.service