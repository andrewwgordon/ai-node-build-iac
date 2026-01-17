# Docker CE Installation Playbook

**File:** `docker.yml`

Installs Docker Community Edition on Ubuntu 22.04.5 LTS following the [official Docker installation guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/).

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [What It Does](#what-it-does)
- [Variables](#variables)
- [Usage](#usage)
- [Post-Installation](#post-installation)
- [Troubleshooting](#troubleshooting)

## Overview

This playbook automates the complete installation of Docker CE (Community Edition) on Ubuntu 22.04.5 LTS servers using the official Docker repository. It includes Docker Compose plugin and configures the Docker daemon with sensible defaults.

### Features

- Docker CE installation from official Docker repository
- Docker Compose plugin (v2) included
- Docker Buildx plugin for multi-platform builds
- Configurable daemon settings (logging, storage driver)
- Optional user group management
- Idempotent execution (safe to run multiple times)

## Prerequisites

### Target Node Requirements

- Ubuntu 22.04.5 LTS (Jammy Jellyfish)
- Minimum 5GB free disk space
- Internet connectivity for package downloads
- Sudo privileges for the Ansible user

### Conflicting Packages

The playbook automatically removes conflicting packages:
- `docker`
- `docker-engine`
- `docker.io`
- `containerd`
- `runc`

## What It Does

### 1. Pre-flight Validation

- Verifies target is Ubuntu 22.04.x
- Fails gracefully with clear error message if OS check fails

### 2. Cleanup

| Task | Description |
|------|-------------|
| Remove old packages | Removes docker, docker-engine, docker.io, containerd, runc |

### 3. Repository Setup

| Task | Description |
|------|-------------|
| Install dependencies | apt-transport-https, ca-certificates, curl, gnupg, lsb-release |
| Create keyrings directory | Creates `/etc/apt/keyrings` for GPG keys |
| Download GPG key | Fetches Docker GPG key to `/etc/apt/keyrings/docker.asc` |
| Add repository | Adds official Docker apt repository |

### 4. Docker Installation

| Task | Description |
|------|-------------|
| Install Docker CE | docker-ce, docker-ce-cli, containerd.io |
| Install plugins | docker-buildx-plugin, docker-compose-plugin |

### 5. Configuration

| Task | Description |
|------|-------------|
| Create config directory | Ensures `/etc/docker` exists |
| Configure daemon | Creates `/etc/docker/daemon.json` |
| Enable services | Enables docker and containerd services |
| Start services | Starts docker and containerd services |
| Add users to group | Optionally adds users to docker group |

### 6. Verification

| Task | Description |
|------|-------------|
| Check Docker version | Displays installed Docker version |
| Check Compose version | Displays Docker Compose version |
| Run hello-world | Tests Docker with hello-world container |

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_users` | `[]` | List of users to add to the docker group |
| `docker_compose_install` | `true` | Install Docker Compose plugin |
| `docker_daemon_config` | See below | Docker daemon configuration object |

### Default `docker_daemon_config`

```yaml
docker_daemon_config:
  log-driver: "json-file"
  log-opts:
    max-size: "10m"
    max-file: "3"
  storage-driver: "overlay2"
```

### Variable Details

#### `docker_users`

List of system users to add to the `docker` group. Users in this group can run Docker commands without `sudo`.

```yaml
docker_users:
  - ubuntu
  - deploy
  - admin
```

**Security Note:** Adding users to the docker group grants them root-equivalent privileges on the host system.

#### `docker_daemon_config`

Docker daemon configuration written to `/etc/docker/daemon.json`. Common options:

```yaml
docker_daemon_config:
  # Logging configuration
  log-driver: "json-file"
  log-opts:
    max-size: "50m"
    max-file: "5"
  
  # Storage driver
  storage-driver: "overlay2"
  
  # Default address pools for networks
  default-address-pools:
    - base: "172.17.0.0/16"
      size: 24
  
  # Registry mirrors
  registry-mirrors:
    - "https://mirror.gcr.io"
  
  # Insecure registries (use with caution)
  insecure-registries:
    - "registry.internal:5000"
  
  # Enable experimental features
  experimental: true
  
  # Live restore (keep containers running during daemon downtime)
  live-restore: true
  
  # Default runtime (useful for NVIDIA GPU support)
  default-runtime: "nvidia"
  runtimes:
    nvidia:
      path: "nvidia-container-runtime"
      runtimeArgs: []
```

## Usage

### Basic Installation

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml
```

### Add Users to Docker Group

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml \
  -e '{"docker_users": ["ubuntu", "admin"]}'
```

### Custom Daemon Configuration

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml \
  -e '{"docker_daemon_config": {"log-driver": "syslog", "storage-driver": "overlay2", "live-restore": true}}'
```

### Target Specific Hosts

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml \
  --limit ai-ref-1
```

### Dry Run (Check Mode)

Preview changes without applying them:

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml --check
```

### Verbose Output

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml -vvv
```

### Using Group Variables

Create `group_vars/ai-ref.yml`:

```yaml
---
docker_users:
  - ubuntu
  - deploy

docker_daemon_config:
  log-driver: "json-file"
  log-opts:
    max-size: "100m"
    max-file: "5"
  storage-driver: "overlay2"
  live-restore: true
```

Then run:

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml
```

## Post-Installation

### 1. Verify Docker Installation

```bash
# Using Ansible
ansible -i inventory/ai-ref.yml ai-ref -m command -a "docker --version" -b

# Or manually
docker --version
```

Expected output:

```
Docker version 27.x.x, build xxxxxxx
```

### 2. Verify Docker Compose

```bash
docker compose version
```

Expected output:

```
Docker Compose version v2.x.x
```

### 3. Test Docker

```bash
docker run --rm hello-world
```

### 4. Apply Group Membership (for added users)

Users added to the docker group need to log out and back in, or run:

```bash
newgrp docker
```

### 5. Install NVIDIA Container Toolkit (Optional)

For GPU-accelerated containers, install NVIDIA Container Toolkit:

```bash
# Add NVIDIA repository
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Install toolkit
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

# Configure Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Test GPU access
docker run --rm --gpus all nvidia/cuda:12.9.0-base-ubuntu22.04 nvidia-smi
```

## Troubleshooting

### Permission Denied

**Symptom:** `Got permission denied while trying to connect to the Docker daemon socket`

**Solution:**
1. Add user to docker group:
   ```bash
   sudo usermod -aG docker $USER
   ```
2. Apply changes:
   ```bash
   newgrp docker
   # Or log out and back in
   ```

### Docker Service Won't Start

**Symptom:** Docker service fails to start.

**Solution:**
1. Check service status:
   ```bash
   sudo systemctl status docker
   ```
2. Check logs:
   ```bash
   sudo journalctl -xeu docker
   ```
3. Validate daemon.json:
   ```bash
   sudo cat /etc/docker/daemon.json | python3 -m json.tool
   ```

### Cannot Connect to Docker Daemon

**Symptom:** `Cannot connect to the Docker daemon at unix:///var/run/docker.sock`

**Solution:**
1. Start Docker service:
   ```bash
   sudo systemctl start docker
   ```
2. Check if socket exists:
   ```bash
   ls -la /var/run/docker.sock
   ```

### Storage Driver Issues

**Symptom:** Errors related to storage driver.

**Solution:**
1. Check current storage driver:
   ```bash
   docker info | grep "Storage Driver"
   ```
2. Verify overlay2 support:
   ```bash
   cat /proc/filesystems | grep overlay
   ```

### Network Conflicts

**Symptom:** Container networking issues or IP conflicts.

**Solution:**
1. Configure custom address pools in daemon.json:
   ```json
   {
     "default-address-pools": [
       {"base": "172.30.0.0/16", "size": 24}
     ]
   }
   ```
2. Restart Docker:
   ```bash
   sudo systemctl restart docker
   ```

### Disk Space Issues

**Symptom:** No space left on device.

**Solution:**
1. Clean up unused resources:
   ```bash
   docker system prune -a --volumes
   ```
2. Check disk usage:
   ```bash
   docker system df
   ```

## Files Modified

| File | Purpose |
|------|---------|
| `/etc/apt/keyrings/docker.asc` | Docker GPG key |
| `/etc/apt/sources.list.d/docker.list` | Docker apt repository |
| `/etc/docker/daemon.json` | Docker daemon configuration |

## Security Considerations

### Docker Group Privileges

Users in the `docker` group have root-equivalent access to the host system. Only add trusted users to this group.

### Rootless Docker

For enhanced security, consider [rootless Docker](https://docs.docker.com/engine/security/rootless/) which runs the Docker daemon as a non-root user.

### Content Trust

Enable Docker Content Trust for image signature verification:

```bash
export DOCKER_CONTENT_TRUST=1
```

## References

- [Docker Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Post-installation Steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker Daemon Configuration](https://docs.docker.com/engine/reference/commandline/dockerd/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/overview.html)
