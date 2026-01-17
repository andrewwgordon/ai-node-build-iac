# AI Node Build Infrastructure as Code

An Ansible-based infrastructure automation project for provisioning AI/ML compute nodes with NVIDIA CUDA drivers and Docker on Ubuntu 22.04.5 LTS.

## Overview

This project automates the deployment of essential AI/ML infrastructure components on Ubuntu 22.04.5 LTS servers. It follows official documentation and best practices from NVIDIA and Docker to ensure reliable, reproducible installations.

### Features

- **NVIDIA CUDA 12.9**: Full CUDA toolkit and driver installation with proper environment configuration
- **Docker CE**: Latest Docker Community Edition with Compose plugin
- **Headless Configuration**: Automatic disabling of Xorg/display services for compute-focused deployments
- **Idempotent**: Safe to run multiple times without side effects

## Prerequisites

### Control Node Requirements

- Ansible 2.20+ installed
- SSH access to target hosts
- Python 3.10+

### Target Node Requirements

- Ubuntu 22.04.5 LTS (Jammy Jellyfish)
- NVIDIA GPU (for CUDA playbook)
- Minimum 20GB free disk space
- Internet connectivity for package downloads
- Sudo privileges for the Ansible user

### Installing Ansible

```bash
pip install --upgrade ansible
```

Verify installation:

```bash
ansible --version
```

## Project Structure

```
ai-node-build-iac/
├── README.md                    # This documentation file
├── LICENSE                      # Project license
├── inventory/
│   └── ai-ref.yml              # Inventory file defining target hosts
├── playbooks/
│   ├── nvidia-cuda.yml         # NVIDIA CUDA 12.9 installation playbook
│   ├── docker.yml              # Docker CE installation playbook
│   ├── README-nvidia-cuda.md   # NVIDIA CUDA playbook documentation
│   └── README-docker.md        # Docker playbook documentation
├── group_vars/                  # Group-specific variables
├── host_vars/                   # Host-specific variables
├── roles/                       # Reusable Ansible roles
│   └── example_role/           # Example role template
├── files/                       # Static files for deployment
├── templates/                   # Jinja2 templates
├── filter_plugins/              # Custom filter plugins
├── library/                     # Custom modules
└── module_utils/                # Module utilities
```

## Inventory

### `inventory/ai-ref.yml`

Defines the target hosts for AI reference infrastructure deployment.

```yaml
---
all:
  children:
    ai-ref:
      hosts:
        ai-ref-1:
        ai-ref-2:
```

| Group | Description |
|-------|-------------|
| `ai-ref` | AI reference nodes for GPU compute workloads |

| Host | Description |
|------|-------------|
| `ai-ref-1` | Primary AI reference node |
| `ai-ref-2` | Secondary AI reference node |

### Customizing the Inventory

To add host-specific variables, create files in `host_vars/`:

```yaml
# host_vars/ai-ref-1.yml
ansible_host: 192.168.1.100
ansible_user: ubuntu
ansible_ssh_private_key_file: ~/.ssh/ai-nodes.pem
```

To add group-wide variables, create files in `group_vars/`:

```yaml
# group_vars/ai-ref.yml
ansible_user: ubuntu
docker_users:
  - ubuntu
```

### Verifying Inventory

```bash
# List all hosts
ansible-inventory -i inventory/ai-ref.yml --list

# Graph view
ansible-inventory -i inventory/ai-ref.yml --graph

# Test connectivity
ansible -i inventory/ai-ref.yml ai-ref -m ping
```

## Playbooks

| Playbook | Description | Documentation |
|----------|-------------|---------------|
| `nvidia-cuda.yml` | Installs NVIDIA CUDA 12.9 drivers and toolkit | [README-nvidia-cuda.md](playbooks/README-nvidia-cuda.md) |
| `docker.yml` | Installs Docker CE with Compose plugin | [README-docker.md](playbooks/README-docker.md) |

### NVIDIA CUDA 12.9 Installation

Installs NVIDIA drivers and CUDA toolkit 12.9 following the official NVIDIA documentation. Includes automatic disabling of display services for headless compute nodes.

**Quick Start:**

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml
```

**Key Variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `cuda_version` | `"12-9"` | CUDA version to install |
| `nvidia_clean_install` | `false` | Remove existing NVIDIA packages first |

📖 **[Full Documentation →](playbooks/README-nvidia-cuda.md)**

---

### Docker CE Installation

Installs Docker Community Edition from the official Docker repository with Docker Compose plugin.

**Quick Start:**

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml
```

**Key Variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_users` | `[]` | Users to add to docker group |
| `docker_daemon_config` | See docs | Docker daemon configuration |

📖 **[Full Documentation →](playbooks/README-docker.md)**

## Quick Start

### Deploy Complete AI Node Infrastructure

```bash
# 1. Install NVIDIA CUDA drivers (requires reboot)
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml

# 2. Reboot nodes to load NVIDIA kernel modules
ansible -i inventory/ai-ref.yml ai-ref -m reboot -b

# 3. Install Docker
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml

# 4. Verify installations
ansible -i inventory/ai-ref.yml ai-ref -m command -a "nvidia-smi" -b
ansible -i inventory/ai-ref.yml ai-ref -m command -a "docker --version" -b
```

### Common Ansible Options

```bash
# Dry run (check mode)
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml --check

# Verbose output
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml -vvv

# Limit to specific hosts
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml --limit ai-ref-1

# Ask for sudo password
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml --ask-become-pass

# Use specific SSH key
ansible-playbook -i inventory/ai-ref.yml playbooks/docker.yml \
  --private-key ~/.ssh/ai-nodes.pem
```

## Variables

Variables can be set in multiple locations (in order of precedence):

1. **Command line** (`-e` or `--extra-vars`)
2. **Host variables** (`host_vars/<hostname>.yml`)
3. **Group variables** (`group_vars/<groupname>.yml`)
4. **Playbook vars section**
5. **Role defaults**

### Example: `group_vars/ai-ref.yml`

```yaml
---
# Connection settings
ansible_user: ubuntu
ansible_ssh_private_key_file: ~/.ssh/ai-nodes.pem

# CUDA settings
cuda_version: "12-9"
nvidia_clean_install: false

# Docker settings
docker_users:
  - ubuntu
docker_daemon_config:
  log-driver: "json-file"
  log-opts:
    max-size: "50m"
    max-file: "5"
  storage-driver: "overlay2"
```

## Troubleshooting

### SSH Connection Failures

```bash
# Test SSH connectivity
ansible -i inventory/ai-ref.yml ai-ref -m ping -vvv

# Check SSH key permissions
chmod 600 ~/.ssh/ai-nodes.pem
```

### Ansible Debugging

```bash
# Maximum verbosity
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml -vvvv

# Check syntax only
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml --syntax-check
```

For playbook-specific troubleshooting, see:
- [NVIDIA CUDA Troubleshooting](playbooks/README-nvidia-cuda.md#troubleshooting)
- [Docker Troubleshooting](playbooks/README-docker.md#troubleshooting)

## License

See [LICENSE](LICENSE) file for details.

## References

- [NVIDIA CUDA Installation Guide for Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)
- [Docker Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Ansible Documentation](https://docs.ansible.com/)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/overview.html)
