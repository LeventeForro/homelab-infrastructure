
# Home Lab Architecture

## Overview

This project is a self-hosted infrastructure lab
built using Ubuntu Server and Oracle VirtualBox.

## Infrastructure

- Host OS: Windows 11
- Hypervisor: VirtualBox 7.2
- Guest OS: Ubuntu Server 24.04 LTS
- CPU: 2 virtual CPUs
- RAM: 4 GB
- Storage: 40 GB virtual disk

## Network

- NAT interface: enp0s3
- Host-only interface: enp0s8
- Host-only IP: 192.168.56.101

## Services

| Service | Technology | Port |
|---|---|---|
| Web server | Nginx | 8080 |
| Monitoring | Uptime Kuma | 3001 |
| Container engine | Docker | - |

## Security

- UFW firewall enabled
- SSH access allowed
- Docker services bound to Host-only IP
- Persistent Docker volumes configured
