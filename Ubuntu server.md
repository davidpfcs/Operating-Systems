## Creating an Ubuntu Server VM in Proxmox VE

This guide creates an Ubuntu Server virtual machine (VM) on a Proxmox VE host. The VM will have its own operating system, virtual disk, and network identity.

### What you need

- A working Proxmox VE host
- Access to the Proxmox web interface
- An Ubuntu Server ISO from the [official download page](https://ubuntu.com/download/server)
- A computer on the same network for managing the VM

Ubuntu Server 24.04 LTS is a good starting point for this lab. Ubuntu LTS releases are intended for long-term use. Check the official download page for the current release.

### 1. Download the Ubuntu Server ISO

Download the **64-bit (AMD64)** server ISO from [ubuntu.com/download/server](https://ubuntu.com/download/server).

### 2. Upload the ISO to Proxmox

1. Sign in to the Proxmox web interface.
2. Select the Proxmox host in the left panel.
3. Select the storage that holds ISO images, often named `local`.
4. Open **ISO Images** and select **Upload**.
5. Choose the Ubuntu Server ISO and upload it.

### 3. Create a virtual machine

1. Select **Create VM**.
2. Enter a VM ID and a name, such as `ubuntu-server`.
3. Under **OS**, select the Ubuntu ISO you uploaded.
4. Under **System**, keep the default settings unless your hardware or installation guide requires a change.
5. Under **Disks**, create a virtual disk. For a basic practice server, 32 GB is a reasonable starting point.
6. Under **CPU**, assign 2 virtual cores to start.
7. Under **Memory**, assign 4 GB to start. You can adjust this later based on the services you run.
8. Under **Network**, use the `vmbr0` bridge so the VM can connect to the same LAN as the Proxmox host.
9. Finish creating the VM.

These are starter values for a basic Ubuntu VM. A VM running Wazuh or other memory-intensive services will need more resources.

### 4. Install Ubuntu Server

1. Select the new VM and click **Start**.
2. Open **Console**.
3. Follow the Ubuntu installer:
   - Choose a language and keyboard layout.
   - Use the default network configuration initially, or configure a static IPv4 address as described below.
   - Select the VM's virtual disk for installation.
   - Create a username, computer name, and strong password.
   - On the SSH screen, select **Install OpenSSH server** if you want to manage the VM remotely.
4. Complete the installation and reboot the VM.
5. If prompted, remove the ISO from the VM's virtual CD/DVD drive or change the boot order so it starts from the virtual disk.

### 5. Assign a fixed IP address

A fixed IP makes the server easier to find after a reboot. It is useful for SSH connections and for services or monitoring tools that need to contact this server.

During Ubuntu installation, the network interface can initially use DHCP. For a stable address, either:

- **Recommended for beginners:** create a DHCP reservation in your router for the VM's MAC address; or
- Configure a static IPv4 address in Ubuntu's network settings.

For a static address, use an unused IP address in your LAN's subnet and provide the correct subnet prefix, gateway, and DNS server. For example:

- IP address: `192.168.1.60/24`
- Gateway: `192.168.1.1`
- DNS server: `192.168.1.1`

These values are examples only. Check your router's LAN settings first. Do not choose an address already used by another device.

### 6. Find the VM's IP address

Log in through the Proxmox **Console** and run:

bash
ip addr
Look for the IPv4 address on the VM's network interface. You can also check the router's connected-device list.
7. Connect to Ubuntu Server
Ubuntu Server does not include a desktop web interface by default. You can manage it in either of these ways:
- Proxmox Console: select the VM and open Console in the Proxmox interface.
- SSH: from another computer on the same network, run:
ssh YOUR_USERNAME@y.o.u.r.i.p