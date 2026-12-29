# Prerequisites for Learning Docker

Welcome! This guide explains the basic ideas you need before starting Docker. It uses simple language and everyday examples.

## 1. What is Docker?

Docker is a tool that packages an application and everything it needs—code, libraries, settings, and dependencies—into a single unit called a **container**.

A container starts quickly and behaves almost the same on every computer where Docker is installed.

### Real-time example

Imagine a food delivery app. It needs:

- Python or Node.js
- A database
- A specific library version
- Application configuration

With Docker, you put all of these into a container. When a teammate receives the container, they can start the app without separately installing and configuring every dependency.

A simple example is:

```bash
docker run --name hello nginx
```

This downloads and starts an Nginx web server container. Docker automatically provides the files and runtime needed to run Nginx.

## 2. Why do we need Docker?

Docker helps developers and operations teams solve common problems.

| Problem | Docker solution |
|---|---|
| "It works on my computer" | The app runs in a repeatable container environment |
| Setup takes many hours | An environment can be created with one command |
| Applications need different versions | Separate containers can run different versions on the same machine |
| Manual deployment causes mistakes | The same container image can move from testing to production |
| Scaling is slow | New containers can start quickly when traffic increases |

### Real-time example

Suppose your team builds an online shop. During checkout, many users place orders at the same time.

Without containers, you might:

1. Install software manually on several servers.
2. Copy files to every server.
3. Check the settings on each server.

With Docker, you create one image and start multiple containers from that image. This makes setup faster and more consistent.

## 3. Docker vs Virtual Machines

Both Docker and virtual machines (VMs) isolate applications, but they work differently.

### Virtual machine

A VM includes:

- A complete guest operating system
- A virtual CPU and memory
- A hypervisor
- Your application

It is like getting a separate computer inside your computer.

### Docker container

A Docker container includes:

- Your application
- Required libraries and dependencies
- Container configuration

Containers share the host operating system kernel. They do not normally include a complete operating system.

### Comparison

| Feature | Docker container | Virtual machine |
|---|---|---|
| Startup time | Usually seconds | Usually minutes |
| Size | Small, often megabytes | Large, often gigabytes |
| Operating system | Shares the host kernel | Includes a guest operating system |
| Resource use | Lower | Higher |
| Isolation | Process-level isolation | Strong hardware-level isolation |
| Best for | Microservices and fast deployments | Running separate operating systems or workloads needing stronger isolation |

### Simple picture

```text
Virtual Machines
┌────────────┐ ┌────────────┐
│ App + Guest OS │ App + Guest OS │
├────────────┤ ├────────────┤
│ Virtual Hardware │ Virtual Hardware │
└─────────────────────────────┘
            Hypervisor
        Host Operating System

Docker Containers
┌────────────┐ ┌────────────┐
│ App + Libraries │ App + Libraries │
├────────────┤ ├────────────┤
│     Docker Engine      │
└─────────────────────────────┘
        Host Operating System
```

Docker and VMs are not always competitors. They can work together. For example, Docker Desktop may run its Linux environment inside a VM on Windows or macOS.

## 4. Docker installation

Choose the instructions for your operating system.

### Before you begin

You need:

- A 64-bit computer
- Internet access
- Permission to install software
- Administrator or `sudo` access
- Free disk space

Before installation, check whether Docker is already installed:

```bash
docker --version
docker compose version
```

If both commands print version information, Docker is ready to use.

### Windows 11 or Windows 10

Docker Desktop is the recommended option for Windows learners.

1. Check that Windows 10 or 11 is 64-bit.
2. Open **Settings > Apps > Optional features**.
3. Install **Virtual Machine Platform** and **Windows Subsystem for Linux** if they are not already installed.
4. Restart your computer.
5. Open PowerShell as Administrator and enable WSL 2:

```powershell
wsl --install
wsl --set-default-version 2
```

6. Download Docker Desktop from the official Docker website.
7. Run the installer and keep the **Use WSL 2 based engine** option enabled.
8. Start Docker Desktop and wait until it shows **Docker Desktop is running**.
9. Open PowerShell or Windows Terminal and verify:

```powershell
docker --version
docker compose version
docker run hello-world
```

If virtualization is disabled, enable Intel VT-x or AMD-V in your computer's BIOS or UEFI settings.

### macOS

Docker Desktop is the recommended option for macOS.

1. Open **Apple menu > About This Mac** to identify your chip:
   - Apple chip (M1, M2, M3, or newer)
   - Intel chip
2. Download Docker Desktop for the matching chip from the official Docker website.
3. Open the downloaded file and drag Docker to **Applications**.
4. Start Docker from **Applications**.
5. Approve any system permission requests.
6. Wait until Docker Desktop says Docker is running.
7. Open Terminal and verify:

```bash
docker --version
docker compose version
docker run hello-world
```

On Apple silicon, Docker can run both native ARM containers and, with configuration, other architectures.

### Linux

You can install Docker Engine directly on Linux. Docker Desktop is also available for supported Linux distributions.

The following commands use Ubuntu or Debian.

#### Ubuntu or Debian

Update the package index:

```bash
sudo apt update
```

Install recommended dependencies:

```bash
sudo apt install -y ca-certificates curl
```

Create Docker's key directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official signing key:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

For Debian, replace `ubuntu` with `debian` in the key URL and repository setup steps below.

Add Docker's package repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker Engine and Docker Compose:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker:

```bash
sudo systemctl enable --now docker
```

To run Docker without typing `sudo` for every command:

```bash
sudo groupadd docker 2>/dev/null || true
sudo usermod -aG docker "$USER"
```

Log out and log back in, then verify:

```bash
docker --version
docker compose version
docker run hello-world
```

#### Fedora

Install Docker from the official Docker repository:

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Add your user to the Docker group:

```bash
sudo groupadd docker 2>/dev/null || true
sudo usermod -aG docker "$USER"
```

Log out and log back in, then verify:

```bash
docker --version
docker compose version
docker run hello-world
```

#### Linux distribution guidance

Official Docker installation packages are also available for other supported distributions. For CentOS Stream, RHEL, SLES, and Raspberry Pi OS, use the matching instructions in the official Docker documentation.

## 5. Test your Docker installation

Run this command:

```bash
docker run hello-world
```

A working installation prints a message similar to:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

## 6. Basic Docker terms

| Term | Simple meaning |
|---|---|
| Image | A read-only template containing an app and its dependencies |
| Container | A running instance of an image |
| Dockerfile | Instructions for building an image |
| Docker Engine | The software that builds and runs containers |
| Docker Desktop | A desktop application for Windows and macOS, and supported Linux systems |
| Registry | A service that stores Docker images, such as Docker Hub |
| Volume | Storage that persists beyond the life of a container |
| Docker Compose | A tool for defining and running multi-container applications |

## 7. Try a practical example

Run an Nginx web server:

```bash
docker run --name learning-nginx -d -p 8080:80 nginx
```

Open a browser and visit:

```text
http://localhost:8080
```

You should see the Nginx welcome page.

Stop and remove the container:

```bash
docker stop learning-nginx
docker rm learning-nginx
```

## Common troubleshooting

### Docker command is not found

- Restart the terminal after installation.
- Restart Docker Desktop.
- Confirm Docker is included in your system `PATH`.

### Docker Desktop is stopped

- Start Docker Desktop manually.
- Wait for the Docker engine status to become healthy.
- Restart the computer if virtualization or WSL did not initialize correctly.

### Permission denied on Linux

- Make sure you are in the `docker` group.
- Log out and log back in after adding the group membership.
- Run `docker info` to verify that Docker is reachable.

### Port 8080 is already in use

Choose another host port:

```bash
docker run --name learning-nginx -d -p 8081:80 nginx
```

Then open `http://localhost:8081`.

## Next step

After Docker is installed and `docker run hello-world` succeeds, continue with **01-fundamentals/01-images-and-containers**.
