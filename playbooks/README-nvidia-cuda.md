# NVIDIA CUDA 12.9 Installation Playbook

**File:** `nvidia-cuda.yml`

Installs NVIDIA drivers and CUDA toolkit 12.9 on Ubuntu 22.04.5 LTS following the [official NVIDIA CUDA Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/).

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [What It Does](#what-it-does)
- [Variables](#variables)
- [Usage](#usage)
- [Post-Installation](#post-installation)
- [Troubleshooting](#troubleshooting)

## Overview

This playbook automates the complete installation of NVIDIA CUDA 12.9 drivers and toolkit on Ubuntu 22.04.5 LTS servers. It is designed for headless/compute-focused deployments and automatically disables graphical display services.

### Features

- Full CUDA 12.9 toolkit and driver installation
- Automatic disabling of Xorg/display services for compute nodes
- Nouveau driver blacklisting
- Environment variable configuration
- Idempotent execution (safe to run multiple times)

## Prerequisites

### Target Node Requirements

- Ubuntu 22.04.5 LTS (Jammy Jellyfish)
- NVIDIA GPU compatible with CUDA 12.9
- Minimum 10GB free disk space
- Internet connectivity for package downloads
- Sudo privileges for the Ansible user

### Supported GPUs

CUDA 12.9 supports NVIDIA GPUs with compute capability 5.0 and higher, including:

- NVIDIA Tesla (V100, A100, H100)
- NVIDIA Quadro series
- NVIDIA GeForce (GTX 900 series and newer)
- NVIDIA RTX series

## What It Does

### 1. Pre-flight Validation

- Verifies target is Ubuntu 22.04.x
- Fails gracefully with clear error message if OS check fails

### 2. Display Service Disabling

Prepares the system for headless compute operation:

| Task | Description |
|------|-------------|
| Stop display managers | Stops gdm3, lightdm, sddm services |
| Disable display managers | Disables and masks display manager services |
| Set multi-user target | Changes systemd default to non-graphical mode |
| Kill Xorg processes | Terminates any running X server processes |
| Disable X auto-start | Clears default display manager configuration |

### 3. Driver Preparation

| Task | Description |
|------|-------------|
| Install dependencies | build-essential, dkms, kernel headers, wget, gnupg |
| Blacklist nouveau | Creates `/etc/modprobe.d/blacklist-nouveau.conf` |
| Update initramfs | Regenerates initial ramdisk |

### 4. CUDA Installation

| Task | Description |
|------|-------------|
| Download keyring | Fetches NVIDIA CUDA keyring package |
| Install keyring | Adds NVIDIA GPG key for apt |
| Update apt cache | Refreshes package lists with CUDA repository |
| Install CUDA | Installs `cuda-toolkit-12-9` and `cuda-drivers` |

### 5. Environment Configuration

| Task | Description |
|------|-------------|
| Configure PATH | Creates `/etc/profile.d/cuda.sh` with CUDA paths |
| Configure ldconfig | Adds CUDA libraries to `/etc/ld.so.conf.d/cuda-12-9.conf` |

### 6. Verification

| Task | Description |
|------|-------------|
| Check reboot required | Detects if system needs restart |
| Run nvidia-smi | Verifies driver installation (if no reboot needed) |

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `cuda_version` | `"12-9"` | CUDA version to install (format: major-minor) |
| `cuda_keyring_version` | `"1.1-1"` | NVIDIA CUDA keyring package version |
| `ubuntu_version` | `"2204"` | Ubuntu version identifier for repository URL |
| `architecture` | `"x86_64"` | System architecture (x86_64 or sbsa for ARM) |
| `nvidia_clean_install` | `false` | Remove existing NVIDIA packages before install |

### Variable Details

#### `cuda_version`

The CUDA toolkit version in `major-minor` format with hyphen separator.

```yaml
cuda_version: "12-9"  # Installs CUDA 12.9
```

#### `nvidia_clean_install`

When set to `true`, removes all existing NVIDIA packages before installation. Useful for:
- Upgrading from older CUDA versions
- Fixing corrupted installations
- Switching between driver branches

```yaml
nvidia_clean_install: true
```

## Usage

### Basic Installation

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml
```

### Clean Install

Remove existing NVIDIA packages before installing:

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml \
  -e nvidia_clean_install=true
```

### Target Specific Hosts

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml \
  --limit ai-ref-1
```

### Dry Run (Check Mode)

Preview changes without applying them:

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml --check
```

### Verbose Output

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml -vvv
```

### Custom CUDA Version

```bash
ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml \
  -e cuda_version="12-8"
```

## Post-Installation

### 1. Reboot the System

A reboot is required to load the NVIDIA kernel modules:

```bash
# Using Ansible
ansible -i inventory/ai-ref.yml ai-ref -m reboot -b

# Or manually on each node
sudo reboot
```

### 2. Verify NVIDIA Driver

```bash
# Using Ansible
ansible -i inventory/ai-ref.yml ai-ref -m command -a "nvidia-smi" -b

# Or manually
nvidia-smi
```

Expected output:

```
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 550.xx.xx    Driver Version: 550.xx.xx    CUDA Version: 12.9     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla V100-SXM2...  Off  | 00000000:00:1E.0 Off |                    0 |
| N/A   32C    P0    24W / 300W |      0MiB / 16384MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
```

### 3. Verify CUDA Installation

```bash
# Check CUDA compiler version
/usr/local/cuda/bin/nvcc --version

# Or after sourcing environment
source /etc/profile.d/cuda.sh
nvcc --version
```

### 4. Test CUDA Samples (Optional)

```bash
# Install CUDA samples
sudo apt install cuda-samples-12-9

# Compile and run deviceQuery
cd /usr/local/cuda/samples/1_Utilities/deviceQuery
sudo make
./deviceQuery
```

## Troubleshooting

### Nouveau Driver Still Loaded

**Symptom:** `lsmod | grep nouveau` shows nouveau is loaded after installation.

**Solution:**
1. Verify blacklist file exists:
   ```bash
   cat /etc/modprobe.d/blacklist-nouveau.conf
   ```
2. Regenerate initramfs:
   ```bash
   sudo update-initramfs -u
   ```
3. Reboot the system

### nvidia-smi: Command Not Found

**Symptom:** `nvidia-smi` command not available after installation.

**Solution:**
1. Reboot the system if not done already
2. Check if driver is loaded:
   ```bash
   lsmod | grep nvidia
   ```
3. Check installation logs:
   ```bash
   cat /var/log/apt/history.log | grep -i nvidia
   ```

### CUDA Not in PATH

**Symptom:** `nvcc` command not found.

**Solution:**
1. Source the environment file:
   ```bash
   source /etc/profile.d/cuda.sh
   ```
2. Or add to your shell profile:
   ```bash
   echo 'source /etc/profile.d/cuda.sh' >> ~/.bashrc
   source ~/.bashrc
   ```

### Driver/Library Version Mismatch

**Symptom:** Error about driver/library version mismatch.

**Solution:**
1. Run clean install:
   ```bash
   ansible-playbook -i inventory/ai-ref.yml playbooks/nvidia-cuda.yml \
     -e nvidia_clean_install=true
   ```
2. Reboot after installation

### GPU Not Detected

**Symptom:** `nvidia-smi` shows no GPU.

**Solution:**
1. Verify GPU is visible to system:
   ```bash
   lspci | grep -i nvidia
   ```
2. Check kernel messages:
   ```bash
   dmesg | grep -i nvidia
   ```
3. Ensure UEFI Secure Boot is disabled (if applicable)

### Installation Fails on Kernel Headers

**Symptom:** Error about missing kernel headers.

**Solution:**
1. Install correct kernel headers:
   ```bash
   sudo apt install linux-headers-$(uname -r)
   ```
2. Re-run the playbook

## Files Modified

| File | Purpose |
|------|---------|
| `/etc/modprobe.d/blacklist-nouveau.conf` | Blacklists nouveau driver |
| `/etc/profile.d/cuda.sh` | CUDA environment variables |
| `/etc/ld.so.conf.d/cuda-12-9.conf` | CUDA library paths for ldconfig |
| `/etc/X11/default-display-manager` | Disabled display manager |
| `/etc/apt/sources.list.d/` | NVIDIA CUDA repository |

## References

- [NVIDIA CUDA Installation Guide for Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)
- [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx)
- [CUDA Toolkit Documentation](https://docs.nvidia.com/cuda/)
- [NVIDIA GPU Compute Capability](https://developer.nvidia.com/cuda-gpus)
