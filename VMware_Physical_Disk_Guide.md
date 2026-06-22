
# Guide: Mapping a Physical External HDD in VMware Workstation Player

This guide outlines how to use your existing Ubuntu Server installation from an external HDD as a Virtual Machine on your Windows laptop.

## Prerequisites
1. **VMware Workstation Player** installed.
2. **External HDD** connected via USB (preferably USB 3.0/3.1).
3. **Administrator Privileges** on Windows.

---

## Step 1: Identify the Physical Drive Number
Windows assigns a "PhysicalDrive" number to every storage device.
1. Right-click the **Start** button and select **Disk Management**.
2. Look for your external HDD in the list (e.g., Disk 1, Disk 2).
3. Note the number assigned to it.

## Step 2: Launch VMware as Administrator
To access physical hardware directly, VMware must have elevated permissions.
1. Close VMware if it is open.
2. Right-click the **VMware Workstation Player** icon.
3. Select **Run as administrator**.

## Step 4: Map the Physical HDD
1. Select your new VM and click **Edit virtual machine settings**.
2. Select the **Hard Disk (SCSI/NVMe)** that was created by default and click **Remove**.
3. Click **Add...** at the bottom.
4. Select **Hard Disk** and click Next.
5. Choose the recommended Disk Type (usually **SCSI** or **NVMe**).
6. Select **"Use a physical disk (for advanced users)"** and click Next.
7. Under **Device**, select the drive that matches the number from Step 1 (e.g., `PhysicalDrive1`).
8. Select **"Use entire disk"** and click Next.
9. Click **Finish**.

## Step 5: Final Performance Tweaks
Before booting, adjust these settings for a smoother experience on your laptop:
- **Memory:** Set this to at least **4GB (4096 MB)**. Since you have 16GB total, you can safely go up to 8GB if you aren't running heavy Windows apps simultaneously.
- **Processors:** Assign **4 cores** to the VM to match your laptop's power.
- **USB Compatibility:** Under "USB Controller," ensure it is set to **USB 3.1** (or the highest available) so the HDD doesn't bottleneck.

---

## Troubleshooting Boot Issues
- **"Device in use":** If you get an error that the disk is in use, ensure no Windows programs (like File Explorer or a Disk Utility) are actively accessing the HDD partitions.
- **Drivers:** Once booted, your server might need to update drivers for your laptop's hardware. Use `sudo ubuntu-drivers autoinstall`.
