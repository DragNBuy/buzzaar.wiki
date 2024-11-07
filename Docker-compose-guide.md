The purpose of this guide is to walk the developer through the installation process of Docker, a containerization tool used in deployment of Buzzaar.

# Prerequisites
- [Node.js v18+](https://nodejs.org/en)
- [PostgreSQL](https://www.postgresql.org/download/)
# Docker installation
## Windows
[Refer to the official documentation to install Docker Desktop.](https://docs.docker.com/desktop/setup/install/windows-install/#system-requirements)

Feel free to pick whichever virtualization backend (WSL or Hyper-V) suits your needs best.
## Linux
1. Enable KVM module

KVM kernel module is needed for Docker to make full use of your hardware. It acts as a type-1 hypervisor, allowing your VMs to run directly on your hardware, and thus ensuring highest performance.

Before running these steps, make sure hardware support for virtualization is enabled. Usually, this is done in BIOS settings and therefore is highly OEM-specific. You will need to consult your laptop/motherboard's manufacturer's manuals on this topic.
To enable KVM module:
```
modprobe kvm
```
Then, depending on your chipset:
```
modprobe kvm_intel
```
```
modprobe kvm_amd
```
Verify whether the KVM kernel module is loaded by running:
```
lsmod | grep kvm
```
You should be able to see the KVM module, as well as all modules depending on it.

The following steps concern installation of Docker itself. They should work on deriviative distros (Ubuntu -> Kubuntu, Xubuntu, etc., Arch -> Manjaro, Garuda, etc.) as well.
### Ubuntu
The best way to install Docker and keep it up to date for future use is to use official Docker's `apt` repository.
1. Set up Docker's `apt` repository.
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
2. Install the Docker packages.
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
3. Verify that the Docker Engine installation is successful by running the `hello-world` image.
```
sudo docker run hello-world
```
If installation process was successful, you should see the following printed on your terminal:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
### Arch Linux
1. Install Docker from the official Arch repository:
```
sudo pacman -S docker
```
2. Enable/start the systemd socket that comes with docker:
```
sudo systemctl enable docker.socket
```
```
sudo systemctl start docker.socket
```

You may also enable the Docker service instead, but this might result in more resources being used on your machine, as Docker is running all the time.
### Debian
The steps are all the same as installing on Ubuntu, but the repository info differs.

Here is the official Docker repo for Debian:
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
### Fedora
1. Install the `dnf-plugins-core` package (which provides the commands to manage your DNF repositories) and set up the repository.

```
sudo dnf -y install dnf-plugins-core
sudo dnf-3 config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
```
2. Install the Docker packages.
```
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
3. Start/enable the Docker socket.
```
sudo systemctl start docker.socket
```
### Other distros
There are other distros supported by Docker, see them [here.](https://docs.docker.com/engine/install/)

Docker also provides statically linked binaries for manual installation of Docker, in case your distro is not listed in the previous link, however, this process is much more involved. Follow the instructions [here.](https://docs.docker.com/engine/install/binaries/#install-daemon-and-client-binaries-on-linux)

### Permissions
You may receive permission errors after trying to run Docker. In such case, you need to add your system user to `kvm` and `docker` groups. To do so, run the following command:
```
sudo usermod -aG kvm,docker user
```
Do keep in mind, however, that adding a user to a docker group effectively gives them root privileges to your machine, as they can run any command using `docker run --privileged`.
## MacOS
[Refer to the official documentation to install Docker Desktop.](https://docs.docker.com/desktop/setup/install/mac-install/)
# Preparation
Before launching Buzzaar, we need to install all the neccessary dependencies which can then be included to Docker containers afterwards.

1. Sync the whole Buzzaar repository and navigate to it if you have not done so already.
```
git clone https://github.com/DragNBuy/buzzaar.git && cd buzzaar
```
2. Go to the folder where the Angular project of Buzzaar's frontend is located.
```
cd buzzaar-frontent/buzzaar_client
```
3. Install all neccessary Node modules for the frontend using npm.
```
npm install
```
4. Navigate to the folder where the root of Buzzaar repo is located.
```
cd ../..
```
5. Create a .env file in the root directory of Buzzaar repo using your text editor of choice.
```
DEBUG=True
SECRET_KEY=A Django secret key, that needs to be generated using from django.core.management.utils import get_random_secret_key

POSTGRES_DB=buzzaar_db
POSTGRES_USER=buzzaar_user
POSTGRES_PASSWORD=secure password
POSTGRES_HOST_AUTH_METHOD=md5
DATABASE_PORT=5432
```
`POSTGRES_USER` and `POSTGRES_PASSWORD` may be adjusted to your taste.

6. Generate the secret key for Django and update your .env file to use it. [Follow the steps from 2 to 7 in these instructions](https://github.com/DragNBuy/buzzaar/wiki/Backend-setup-instructions), but skip the .env file creation, as we already have one in our project root.

# Running the Docker images
You are now ready to run the Docker project. To do so, you need to run the following command:
```
docker compose down && docker compose up --build
```
This command takes down any images currently running on Docker, builds them again if they are not cached, and starts them. After running this command, Buzzaar should be up and running.