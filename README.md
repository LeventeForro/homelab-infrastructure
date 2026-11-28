
# Home Lab Infrastructure

A personal home lab project built to develop practical
Linux system administration, networking, Docker and
infrastructure monitoring skills.

## Project Overview

The environment runs Ubuntu Server 24.04 LTS inside
Oracle VirtualBox on a Windows 11 host.

## Technologies

- Ubuntu Server 24.04 LTS
- Oracle VirtualBox 7.2
- Docker Engine
- Docker Compose
- Nginx
- Uptime Kuma
- UFW Firewall
- Git

## Infrastructure

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualization | VirtualBox |
| Guest OS | Ubuntu Server 24.04 LTS |
| RAM | 4 GB |
| CPU | 2 vCPU |
| Disk | 40 GB |
| Host-only IP | 192.168.56.101 |

## Services

| Service | Technology | Port |
|---|---|---|
| Web server | Nginx | 8080 |
| Monitoring | Uptime Kuma | 3001 |
| Container engine | Docker | - |

## Networking

Two network interfaces are configured:

- NAT: Internet access for the Ubuntu VM
- Host-only: Communication between Windows and Ubuntu

## Security

- UFW firewall enabled
- SSH access allowed
- Docker services bound to the Host-only IP
- Persistent application data stored separately
- Sensitive data excluded using .gitignore

## Project Structure

```text
homelab/
├── docker/
│   ├── nginx/
│   └── uptime-kuma/
├── docs/
├── screenshots/
├── ubuntu-server/
├── .gitignore
└── README.md
```

## Learning Objectives

- Linux command-line administration
- Network configuration and troubleshooting
- Firewall configuration
- Docker container management
- Service monitoring
- Log analysis
- Technical documentation

## Disclaimer

This is a personal learning project.
The infrastructure is designed for a local lab environment.
