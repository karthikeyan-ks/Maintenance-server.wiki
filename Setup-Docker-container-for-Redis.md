# Installing Docker on Ubuntu

To install Docker on Ubuntu, follow these steps to ensure you get the latest version from the official Docker repository.

### Step 1: Update Package List

First, update your existing list of packages:

```bash
sudo apt update
```

### Step 2: Install Prerequisite Packages

Install prerequisite packages that allow apt to use packages over HTTPS:

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

### Step 3: Add Docker GPG Key

Add the GPG key for the official Docker repository to your system using the following command:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### Step 5: Update Package List Again

Update your existing list of packages again for the addition to be recognized:

```bash
sudo apt update
```
### Step 7: Install Docker

Finally, install Docker using the following command:

```bash
sudo apt install docker-ce
```

### Step 8: Verify Docker Installation

Docker should now be installed, and the daemon started. Check that it's running using the following command:

```bash
sudo systemctl status docker
```

# Executing the Docker Command Without `sudo`

By default, the `docker` command can only be run by the root user or by a user in the `docker` group, which is automatically created during Docker’s installation process. If you attempt to run the `docker` command without prefixing it with `sudo` or without being in the `docker` group, you’ll get an output like this:

```bash
docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.
See 'docker run --help'.
```

**Add your username to the `docker` group**

To avoid typing `sudo` whenever you run the `docker` command, you can add your username to the `docker` group. Follow these steps:

```bash
sudo usermod -aG docker ${USER}
```

To apply the new group membership after adding your username to the `docker` group, you have two options:

1. **Log Out and Log Back In:**
    ```bash
    logout
    ```
   Log out of the server, and when you log back in, the new group membership will take effect.

2. **Use `su` Command:**
    ```bash
    su - ${USER}
    ```
   This command allows you to switch to your user account with the updated group membership. You will be prompted to enter your user’s password to continue.

# Create Docker Container

To create a Docker container, you can use the following `docker run` command:

```bash
docker run -d --restart always -p 6379:6379 --name rediscon redis
```

- `docker run`: This command is used to create and start a new container based on a specified image.

- `-d`: It runs the container in the background (detached mode).

- `--restart always`: This option ensures that the container restarts automatically, regardless of the exit status.

- `-p 6379:6379:` It maps the host machine's port 6379 to the container's port 6379. This is important for accessing services running inside the container.

- `--name rediscon`: It assigns the name "rediscon" to the container, making it easier to reference.

- `redis`: This specifies the image to be used for the container. In this case, it's the official Redis image.
