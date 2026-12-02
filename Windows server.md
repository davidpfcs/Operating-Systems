## Creating a Windows Server VM in Proxmox VE

This guide creates a Windows Server virtual machine (VM) on a Proxmox VE host. Use the VM to practice Windows Server administration and, later, connect it to other lab systems.

### What you need

- A working Proxmox VE host
- Access to the Proxmox web interface
- A Windows Server ISO from the [Microsoft Evaluation Center](https://www.microsoft.com/evalcenter/download-windows-server-2025)
- A computer on the same network to access Proxmox

The Windows Server 2025 Evaluation edition is for testing and expires after 180 days. For ongoing use, you need a valid Windows Server license.

### 1. Download the installation files

1. Download the Windows Server ISO from the [Microsoft Evaluation Center](https://www.microsoft.com/evalcenter/download-windows-server-2025).
2. Download the VirtIO driver ISO from the [virtio-win project](https://github.com/virtio-win/virtio-win-pkg-scripts/releases). Windows may need these drivers to use virtual storage and network devices efficiently.

### 2. Upload the ISOs to Proxmox

Upload both ISO files to Proxmox:

1. Select the Proxmox host in the left panel.
2. Select the storage used for ISO images, often named `local`.
3. Open **ISO Images** and select **Upload**.
4. Upload the Windows Server ISO.
5. Repeat for the VirtIO driver ISO.

### 3. Create the virtual machine

1. Select **Create VM**.
2. Enter a VM ID and a name, such as `windows-server`.
3. Under **OS**, select the Windows Server ISO.
4. Select the Windows guest operating system type offered by your Proxmox version.
5. Under **System**, use the recommended Windows settings.
6. Under **Disks**, create a virtual disk. Around 60 GB is a practical starting point for a basic lab server.
7. Under **CPU**, assign 2–4 virtual cores to start.
8. Under **Memory**, assign 4–8 GB, depending on what else is running on your Proxmox host.
9. Under **Network**, select the `vmbr0` bridge to connect the VM to the lab network.
10. Finish creating the VM.

These are starting values, not universal requirements. Leave enough memory and storage for the Proxmox host and other VMs.

### 4. Install Windows Server

1. Start the VM and open **Console**.
2. Follow the Windows installer:
   - Choose the language and keyboard settings.
   - Select **Install now**.
   - Choose **Windows Server 2025 Standard Evaluation (Desktop Experience)** for a graphical interface.
   - Accept the license terms.
   - Select **Custom: Install Windows only**.
3. Select the virtual disk as the installation destination.

If the disk does not appear, select **Load driver** and browse the VirtIO driver ISO for the storage driver that matches the Windows Server version and architecture. Then select the disk and continue.

4. Complete the installation and set the Administrator password when prompted.
5. Sign in through the Proxmox Console.

### 5. Install the VirtIO drivers

After Windows starts:

1. Open **File Explorer** and select the VirtIO CD drive.
2. Run the VirtIO guest tools installer.
3. Follow the prompts to install the drivers and guest tools.
4. Restart the VM if requested.

The VirtIO drivers allow Windows to use Proxmox's virtual storage and network devices.

### 6. Configure the network

Start with DHCP so Windows can get network settings from your router. To keep the server at a consistent address, either:

- **Recommended for beginners:** create a DHCP reservation in your router for the VM's MAC address; or
- Set a static IPv4 address in Windows.

A fixed address makes the server easier to find for remote administration and lab services. Check your router's LAN range first, use an unused address, and make sure the subnet, gateway, and DNS settings match your network.

### 7. Update and verify the server

1. Open **Settings → Windows Update** and install available updates.
2. Open PowerShell and check the network configuration:

powershell
ipconfig

3. Confirm that the VM has an IP address and can reach the network.
4. Record the VM's hostname, IP address, Windows Server edition, and allocated resources in your lab notes.
You can manage the VM from the Proxmox Console. Remote Desktop can be configured later if needed; keep it limited to your lab network.
Windows Client VM
To create a Windows client instead, download the Windows 11 ISO from the official Microsoft download page and select it when creating the VM. Windows 11 has additional virtual hardware requirements, including UEFI and TPM 2.0. Follow the Proxmox options for Windows 11 when creating that VM.