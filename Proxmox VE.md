## Installing Proxmox VE

Proxmox VE is installed directly on a dedicated PC. The installer uses the selected disk, so any existing data on that disk will be erased.

### What you need

- A dedicated PC for the Proxmox host
- An Ethernet connection to your local network
- A USB drive for the installer
- A monitor and keyboard for the installation
- A second computer on the same network to access the web interface

### 1. Download the installer

Download the Proxmox VE ISO from the [official Proxmox download page](https://www.proxmox.com/en/downloads/proxmox-virtual-environment).

### 2. Create the installation USB

Use a USB imaging tool to write the Proxmox ISO to the USB drive. **This will erase the USB drive.**

### 3. Boot the PC from the USB drive

1. Connect the USB drive, monitor, keyboard, and Ethernet cable to the Proxmox PC.
2. Turn on the PC and open its boot menu.
3. Select the USB drive.
4. Choose **Install Proxmox VE** and follow the installer.

### 4. Select the installation disk

Choose the disk where Proxmox VE should be installed. The installer will erase the selected disk, so verify that it does not contain files you need.

### 5. Set the location and root password

Choose your country, time zone, and keyboard layout. Set a strong password for the `root` account and provide an email address for system notifications.

### 6. Configure the management network

Connect the Proxmox PC to your router using Ethernet. During installation, configure the management network:

- **Hostname:** A name for the Proxmox host, such as `pve1.lab.local`
- **IP address:** A fixed address for the Proxmox host, such as `192.168.1.50/24`
- **Gateway:** The IP address of your router, such as `192.168.1.1`
- **DNS server:** Usually your router's IP address or another DNS server you use

Use values that match your own network. The example addresses above may not match your router.

### Why give Proxmox a fixed IP?

The web interface is reached through the Proxmox host's IP address. A fixed IP makes it easier to find the host after a reboot and prevents its address from changing unexpectedly.

Before choosing an address, check your router's network range and DHCP settings. Choose an unused address and, if possible, reserve it for the Proxmox host in the router's DHCP settings. This helps prevent another device from receiving the same address.

### 7. Finish the installation

Review the settings and start the installation. When it finishes, remove the USB drive and reboot the PC. Proxmox VE will start from the installed disk.

### 8. Open the Proxmox web interface

On another computer connected to the same local network:

1. Open a web browser.
2. Go to `https://192.168.1.50:8006`, replacing `192.168.1.50` with the IP address configured during installation.
3. If the browser displays a certificate warning, this is expected on a new installation using Proxmox's default certificate. Continue only if you are connecting to your own Proxmox host.
4. Sign in with:
   - **Username:** `root`
   - **Password:** The password created during installation
   - **Realm:** `Linux PAM standard authentication`

You can now manage the Proxmox host and create virtual machines from the browser.
