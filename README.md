# Operating Systems
### This repository guides you through preparing the operating systems for a homelab, so you can practice working with different platforms.

## Getting Started

Download operating systems from their official websites. I keep the installation ISOs I expect to use on my main PC, and I keep USB installation drives ready for recovery or bare-metal installs.

For a basic lab, consider starting with:

- Windows Server
- A Windows client OS
- Ubuntu Server
- Parrot OS (optional, for security testing in an isolated lab)
With those systems, you’ll be able to cover a wide range of topics.

## Virtualization

I use Proxmox VE to run and manage virtual machines from one physical host. It lets me create separate Windows and Linux systems, take snapshots before making changes, and keep the lab organized.

Other virtualization options include VirtualBox, VMware Workstation, and Hyper-V. The best choice depends on your hardware and whether you want to run virtual machines on your everyday computer or dedicate a PC to the lab.

## My Current Infrastructure

My current lab has two physical PCs. One runs Proxmox VE and hosts my virtual servers. I’m building the lab with limited hardware, so this guide focuses on getting the most out of the equipment you already have.

Depending on your hardware, you can run multiple virtual machines on one Proxmox host. I recommend starting with:

- One Windows Server VM
- One Ubuntu Server VM

These can provide a starting point for learning about Active Directory, user and permissions management, endpoint monitoring, and SIEM tools.

## Templates

Proxmox templates for selected lab systems are planned. I’ll add them here as they become available.