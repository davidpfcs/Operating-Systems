## Creating a Parrot Security VM in Proxmox VE

This guide creates a Parrot Security virtual machine (VM) for authorized security testing in an isolated lab.

### What you need

- A working Proxmox VE host
- Access to the Proxmox web interface
- A Parrot Security ISO from the [official Parrot download page](https://www.parrotsec.org/download/)
- Enough free memory and storage on the Proxmox host

Parrot Security includes a large collection of security tools. Parrot Home is a lighter alternative without those tools preinstalled.

### 1. Download the Parrot Security ISO

Download the **Security Edition ISO** from the [official Parrot website](https://www.parrotsec.org/download/).

### 2. Upload the ISO to Proxmox

1. Sign in to the Proxmox web interface.
2. Select the Proxmox host in the left panel.
3. Select the storage used for ISO images, often named `local`.
4. Open **ISO Images** and select **Upload**.
5. Choose the Parrot Security ISO and upload it.

### 3. Create a virtual machine

1. Select **Create VM**.
2. Enter a VM ID and a name, such as `parrot-security`.
3. Under **OS**, select the Parrot Security ISO.
4. Choose the Linux guest operating system type.
5. Under **System**, keep the default settings unless your hardware or Proxmox version requires a change.
6. Under **Disks**, create a virtual disk of at least 40 GB. Parrot recommends 40 GB or more for Security Edition.
7. Under **CPU**, assign 2 virtual cores to start.
8. Under **Memory**, assign at least 4 GB; 8 GB gives more room to run tools alongside the desktop.
9. Under **Network**, select the bridge for the lab network.
10. Finish creating the VM.

These are starting values. Adjust them to fit your host and the number of VMs running at the same time.

### 4. Install Parrot OS

1. Start the VM and open **Console**.
2. In the Parrot boot menu, select **Try/Install**.
3. When the desktop loads, open **Install Parrot**.
4. Follow the installer:
   - Choose your language, region, and keyboard layout.
   - Select guided partitioning for the VM's virtual disk.
   - Create a user account and a strong password.
   - Review the summary and start the installation.
5. When installation finishes, restart the VM.
6. Eject or detach the ISO from the VM's virtual CD/DVD drive so it boots from the virtual disk.

The installer will format the VM's virtual disk. Confirm that you are installing to the VM, not to a physical disk on your Proxmox host.

### 5. Update Parrot

After signing in, open a terminal and run:
sudo apt update
sudo parrot-upgrade
Restart the VM if the update process requires it.
6. Configure the lab network safely
For initial setup, the VM can use DHCP on your lab network. To make it easier to find, you can create a DHCP reservation in your router for the VM's MAC address.

For security testing, connect Parrot and the target VMs to an isolated lab network or a dedicated lab VLAN. Avoid running tests against systems you do not own or have permission to assess.
7. Take a clean snapshot
After updating Parrot and confirming it starts correctly:
1. Shut down the VM.
2. In Proxmox, select the VM and open Snapshots.
3. Create a snapshot named clean-install.
You can use this snapshot to return the VM to a clean state after a practice session.
8. Access Parrot
Open the VM's Console in Proxmox to use its desktop. Parrot is managed through the VM console by default; the Proxmox web interface remains separate from Parrot.