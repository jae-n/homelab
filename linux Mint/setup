# Linux Mint Installation Guide

A step-by-step guide to installing Linux Mint, from downloading the ISO to completing the initial system setup.

## Video Tutorial

[Watch the Linux Mint Installation Tutorial](PASTE_YOUTUBE_LINK_HERE)

**Video duration:** 15 minutes, 36 seconds

---

## Chapter 1: Preparation

### Step 1: Gather Requirements

You will need:

- USB flash drive (8 GB or larger recommended).
- Computer with internet access.
- Linux Mint ISO file.
- Rufus (for Windows).
- Backup of important files.

### Step 2: Configure BIOS/UEFI

Before installation, check the following settings:

| Setting | Recommended Configuration |
|---|---|
| Fast Boot | Disabled |
| Secure Boot | Disable if necessary |
| Intel RST | AHCI |
| SATA Mode | AHCI |
| CSM/Legacy Boot | Disabled for UEFI |
| USB Boot | Enabled |

**Important:** Changing Intel RST/RAID to AHCI can prevent an existing Windows installation from booting. Make sure you understand your storage configuration before changing this setting.

---

## Chapter 2: Download Linux Mint

### Step 3: Download the ISO

1. Visit the official Linux Mint website.
2. Click Download.
3. Choose your preferred edition.
4. Select a download mirror.
5. Download the ISO file.

Official website: https://linuxmint.com/

### Available Editions

| Edition | Description |
|---|---|
| Cinnamon | Modern desktop environment. Recommended for most users. |
| Xfce | Lightweight edition for older or less powerful computers. |
| MATE | Traditional desktop environment with modest resource requirements. |

**Recommendation:** Choose Cinnamon unless your computer has limited hardware resources.

---

## Chapter 3: Verify the ISO File

### Step 4: Calculate the SHA-256 Checksum

1. Download and install 7-Zip.
2. Open your Downloads folder.
3. Right-click the Linux Mint ISO file.
4. Select `7-Zip`.
5. Select `CRC SHA`.
6. Select `SHA-256`.
7. Wait for the checksum calculation.
8. Visit the Linux Mint website and locate the official checksum.
9. Compare the calculated checksum with the official checksum.

Download 7-Zip: https://www.7-zip.org/

**Expected Result:**

- Matching checksums: The downloaded file passes the integrity check.
- Different checksums: Download the ISO again and repeat the verification.

---

## Chapter 4: Create a Bootable USB

### Step 5: Download Rufus

1. Visit https://rufus.ie/
2. Download Rufus.
3. Open the downloaded application.
4. Insert your USB flash drive.

### Step 6: Configure Rufus

1. Select your USB drive under `Device`.
2. Click `SELECT`.
3. Locate and select the Linux Mint ISO.
4. Choose the partition scheme.

| Partition Scheme | Intended System |
|---|---|
| MBR | Older BIOS/Legacy systems |
| GPT | Modern UEFI systems |

5. Leave other settings at their defaults unless you have a specific reason to change them.
6. Click `START`.
7. If prompted, choose `ISO Image Mode`.
8. Confirm that the USB drive can be formatted.
9. Wait for Rufus to finish.

**Important:** Rufus will erase the USB drive. Back up any important files before continuing.

**Expected Result:** Rufus displays `READY`, indicating that the bootable USB is complete.

---

## Chapter 5: Boot Into Linux Mint

### Step 7: Boot From the USB

1. Shut down the computer.
2. Insert the bootable USB.
3. Turn on the computer.
4. Immediately press the boot menu key repeatedly.
5. Select the USB drive.
6. Press Enter.
7. Select `Start Linux Mint`.

### Common Boot Menu Keys

| Manufacturer | Boot Menu Key |
|---|---|
| Lenovo | F12 |
| Dell | F12 |
| HP | F9 or Esc |
| ASUS | F8 or Esc |
| Acer | F12 |
| Toshiba | F12 |

### Step 8: Start the Live Environment

Linux Mint will load directly from the USB drive.

The live environment allows you to test Linux Mint without installing it.

Check the following:

- Keyboard functionality.
- Mouse functionality.
- Wi-Fi connectivity.
- Display and graphics.
- General hardware compatibility.

When ready, double-click `Install Linux Mint` on the desktop.

---

## Chapter 6: Install Linux Mint

### Step 9: Select Language

1. Choose your preferred language.
2. Click Continue.

### Step 10: Select Keyboard Layout

1. Choose your keyboard layout.
2. Test the keyboard if the option is available.
3. Click Continue.

### Step 11: Connect to Wi-Fi

1. Select your wireless network.
2. Enter your Wi-Fi password.
3. Click Connect.
4. Click Continue.

### Step 12: Install Multimedia Codecs

Select the option to install multimedia codecs if offered.

These codecs provide support for common audio and video formats.

### Step 13: Choose Installation Type

Linux Mint provides several installation options.

| Option | Description |
|---|---|
| Erase disk and install Linux Mint | Completely replaces the existing operating system on the selected disk. |
| Install alongside Windows | Creates a dual-boot configuration. |
| Something else | Allows manual partition configuration. |

**WARNING: Erase Disk**

Selecting `Erase disk and install Linux Mint` will delete existing data on the selected disk.

Make sure you have backed up important files and selected the correct drive.

### Step 14: Confirm Installation

1. Review the proposed disk changes.
2. Click `Install Now`.
3. Confirm the changes when prompted.

### Step 15: Select Time Zone

1. Select your geographical location.
2. Click Continue.

### Step 16: Create Your User Account

Enter the following information:

- Full name.
- Computer username.
- Password.
- Password confirmation.

This account will be used to log into Linux Mint and authorize administrative operations.

### Step 17: Complete Installation

Linux Mint will begin installing.

The installation usually takes approximately 10–20 minutes, depending on hardware and storage speed.

### Step 18: Restart

1. Wait for installation to finish.
2. Click `Restart Now`.
3. Remove the USB drive when prompted.
4. Press Enter if necessary.

---

## Chapter 7: First Startup and Configuration

### Step 19: Log In

1. Wait for the Linux Mint login screen.
2. Select your account.
3. Enter your password.
4. Log in.

Linux Mint is now installed.

### Step 20: Update the System

1. Open Update Manager using the shield icon in the system tray.
2. Install any available Update Manager updates.
3. Click `Install Updates`.
4. Enter your password when prompted.
5. Wait for the updates to finish.

You can also update through the terminal:

```bash
sudo apt update
sudo apt upgrade
```

### Step 21: Install Additional Drivers

1. Open the Linux Mint menu.
2. Search for `Driver Manager`.
3. Open Driver Manager.
4. Allow it to detect available hardware drivers.
5. Install recommended additional drivers if needed.
6. Restart if requested.

Drivers may include:

- Graphics drivers.
- Wireless drivers.
- Proprietary hardware drivers.

### Step 22: Install Applications

Open Software Manager from the Linux Mint menu.

Use it to browse, download, and install applications.

### Step 23: Customize the Desktop

Open System Settings to customize:

- Desktop themes.
- Icons.
- Wallpapers.
- Appearance.
- Other desktop preferences.

### Step 24: Explore Linux Mint

Learn basic terminal commands to maintain your system.

Useful commands:

Update package information:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Clean up unnecessary packages:

```bash
sudo apt autoremove
```

---

## Final Installation Checklist

- [ ] Download Linux Mint ISO.
- [ ] Verify SHA-256 checksum.
- [ ] Download Rufus.
- [ ] Create bootable USB.
- [ ] Check BIOS/UEFI settings.
- [ ] Boot from USB.
- [ ] Test Linux Mint live environment.
- [ ] Launch installer.
- [ ] Select installation type.
- [ ] Confirm the correct installation drive.
- [ ] Complete installation.
- [ ] Remove USB and restart.
- [ ] Log into Linux Mint.
- [ ] Install system updates.
- [ ] Check Driver Manager.
- [ ] Install desired applications.
- [ ] Customize desktop.

---

## Official Resources

- Linux Mint: https://linuxmint.com/
- Rufus: https://rufus.ie/
- 7-Zip: https://www.7-zip.org/
- Linux Mint Installation Guide: https://linuxmint-installation-guide.readthedocs.io/

---

**Installation Complete!**

Linux Mint is now installed and ready to use.
