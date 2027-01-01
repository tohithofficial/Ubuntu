# Complete Ubuntu Installation Guide

A practical, beginner-friendly guide to downloading, installing, configuring, and verifying Ubuntu Desktop on a physical computer.

> **Important:** Installing an operating system can erase data. Back up important files before changing partitions or installing Ubuntu. If you are unsure which disk or partition to select, stop and ask for help rather than guessing.

## 1. What is Ubuntu?

Ubuntu is a free, Linux-based operating system. Ubuntu Desktop provides a graphical interface and is suitable for learning Linux, software development, cybersecurity labs, and everyday computing.

This guide focuses on Ubuntu Desktop on a PC or laptop. Menu wording can vary slightly by Ubuntu release.

## 2. What you need

- A supported 64-bit computer.
- At least 4 GB RAM (8 GB or more is recommended).
- At least 25 GB of free storage (more is recommended).
- A USB flash drive, 8 GB or larger. It will be erased when you create the installer.
- A stable internet connection (recommended).
- Access to the computer's firmware/boot menu.
- A backup of all important files.

For a smooth experience, check the system requirements for the exact Ubuntu release you plan to install.

## 3. Download the official Ubuntu ISO

1. Visit the official Ubuntu Desktop download page: https://ubuntu.com/download/desktop
2. Choose the current supported Ubuntu Desktop release.
3. Download the 64-bit ISO image.
4. Save the ISO somewhere easy to find, such as your Downloads folder.

Only download Ubuntu from the official Ubuntu website or an officially documented mirror. Avoid unofficial repackaged ISO files.

### Optional: verify the ISO checksum

Ubuntu publishes checksum information alongside its release downloads. Verification helps confirm that the downloaded ISO has not been corrupted or altered.

1. Open the checksum file linked from the official download/release page.
2. On Windows, open PowerShell and run:

```powershell
Get-FileHash .\ubuntu-*.iso -Algorithm SHA256
```

3. Compare the displayed SHA256 value with the official value for that exact ISO. They must match.

On Linux, use:

```bash
sha256sum ubuntu-*.iso
```

## 4. Create a bootable USB installer

### On Windows using Rufus

1. Back up anything on the USB drive; creating the installer erases it.
2. Download Rufus from https://rufus.ie/
3. Insert the USB drive.
4. Open Rufus and confirm that **Device** is the correct USB drive.
5. Under **Boot selection**, choose **Disk or ISO image**, then select the Ubuntu ISO.
6. Use the recommended settings Rufus selects for the ISO. For most modern PCs, the target system is UEFI.
7. Select **Start**.
8. If prompted, choose the recommended write mode and confirm the warning that the USB contents will be erased.
9. Wait until Rufus reports that the process is complete, then safely eject the USB.

Do not select your internal SSD or hard drive as the USB device.

### On Ubuntu using Startup Disk Creator

1. Insert the USB drive.
2. Open **Startup Disk Creator**.
3. Select the downloaded Ubuntu ISO as the source image.
4. Select the correct USB device as the destination.
5. Review the selection carefully; the USB will be erased.
6. Start the creation process and wait for completion.

## 5. Boot the computer from the USB

1. Leave the USB installer connected.
2. Restart the computer.
3. Open the one-time boot menu during startup. The key varies by manufacturer; common keys include F12, F9, F10, Esc, or F8. Check your PC manufacturer's instructions.
4. Select the USB device, preferably the entry marked UEFI if your computer uses UEFI.
5. Wait for the Ubuntu startup screen.
6. Choose **Try or Install Ubuntu** (wording may vary by release).

If the USB does not appear, check the firmware boot settings and recreate the installer. Do not change Secure Boot or storage-controller settings casually; consult the computer manufacturer's guidance first.

## 6. Try Ubuntu before installing (recommended)

If the live environment offers **Try Ubuntu**, use it to check that:
- The display and resolution work.
- The keyboard, touchpad, and mouse work.
- Wi-Fi and audio are detected.
- The computer can access the USB environment reliably.

The live session is temporary. Changes made there are generally not saved after reboot unless you use a specially configured persistent USB.

## 7. Install Ubuntu

1. Start **Install Ubuntu** from the welcome screen or live desktop.
2. Select your preferred language and keyboard layout.
3. Connect to Wi-Fi if available.
4. Choose the normal/default installation or the minimal option, depending on your needs and the options shown.
5. Review optional third-party software and media-format choices. Select them only if you understand and want them.
6. Continue to the **Installation type** or disk setup screen.

### Choose the installation method carefully

The available options depend on your computer's existing operating system and disk layout.

- **Install alongside another operating system:** Choose this only if the installer explicitly detects the existing OS and offers a suitable option. Review the proposed disk-space allocation.
- **Erase disk and install Ubuntu:** This deletes data and partitions on the selected disk. Use it only when you intentionally want a clean installation and have verified the target disk and backup.
- **Manual partitioning / Something else:** Intended for experienced users. Incorrect partition selection or formatting can make existing systems and data unusable.

If you want to keep Windows, do not choose **Erase disk**. Back up Windows first and make free space using a reliable, documented process. If you are unfamiliar with EFI System Partitions, recovery partitions, or Linux mount points, use the installer's supported alongside option or get assistance.

### Optional manual partitioning overview

Partition layouts vary by firmware, existing operating systems, and installer release. A typical UEFI installation uses:
- An EFI System Partition (often already present on a dual-boot computer). It is normally mounted at `/boot/efi` and should not be formatted when sharing it with an existing OS.
- A Linux root filesystem mounted at `/`.
- Optional swap configuration. Current Ubuntu installations can use a swap file, so a separate swap partition is not always necessary.
- An optional separate `/home` partition for personal files.

These are concepts, not universal sizes or instructions to modify a particular disk. Do not format or delete partitions unless you have positively identified them and understand the consequences.

7. Confirm the disk changes only after reviewing the summary. This is the point at which data may be erased.
8. Select your time zone.
9. Create your user account and a strong password. Keep the password private.
10. Start installation and wait for it to finish.
11. When prompted, restart the computer and remove the USB installer when instructed.

## 8. First boot and initial setup

After restarting:

1. Sign in with the account you created.
2. Connect to the internet.
3. Open **Software Updater** if it appears and install available updates.
4. Restart if requested.
5. Open **Settings** and review display, sound, keyboard, power, privacy, and network settings.
6. Open **Software & Updates** or the release's equivalent to review available drivers. Install additional drivers only when needed and from trusted sources.

### Update Ubuntu from Terminal

Open Terminal with Ctrl+Alt+T and run:

```bash
sudo apt update
sudo apt upgrade
```

- `sudo apt update` refreshes package information.
- `sudo apt upgrade` installs available package upgrades.

Read the proposed changes before confirming. Restart when a system update requests it.

## 9. Essential Linux commands

Open Terminal with Ctrl+Alt+T.

| Command | Purpose |
|---|---|
| `pwd` | Show the current directory |
| `ls` | List files and folders |
| `ls -la` | List all entries, including hidden files |
| `cd foldername` | Move into a directory |
| `cd ..` | Move to the parent directory |
| `mkdir lab` | Create a directory named lab |
| `touch notes.txt` | Create an empty file |
| `cp source.txt copy.txt` | Copy a file |
| `mv old.txt new.txt` | Move or rename a file |
| `cat notes.txt` | Display a text file |
| `less notes.txt` | Read a file page by page |
| `grep "text" file.txt` | Search for text in a file |
| `find . -name "*.log"` | Find matching files below the current directory |
| `whoami` | Show the current username |
| `hostname` | Show the computer name |
| `ip addr` | Show network interfaces and addresses |
| `ping -c 4 example.com` | Send four network test packets |
| `df -h` | Show filesystem free space |
| `free -h` | Show memory usage |
| `top` | View running processes |
| `uname -a` | Show kernel/system information |
| `sudo apt install package-name` | Install a package from configured repositories |
| `sudo apt remove package-name` | Remove an installed package |
| `man command` | Read a command's manual |

Be careful with commands that delete or overwrite data, especially when run with `sudo`. Do not paste commands from untrusted sources without understanding them.

## 10. Install commonly used software

Use Ubuntu's Software application for a graphical installation experience, or use APT in Terminal.

For example:

```bash
sudo apt update
sudo apt install curl git vim
```

Check package availability before installing. Prefer Ubuntu's official repositories or the software publisher's official installation instructions. Avoid running random shell scripts as administrator.

## 11. Basic system and network checks

Use these commands to confirm that the system is running and identify common configuration details:

```bash
lsb_release -a
uname -r
hostnamectl
ip addr
ip route
df -h
free -h
```

To check whether the system can resolve a domain name and reach a network destination:

```bash
getent hosts ubuntu.com
ping -c 4 ubuntu.com
```

A failed ping alone does not prove that the internet is down; some networks block ICMP. Check the browser, Wi-Fi connection, DNS, and gateway as well.

## 12. Common installation problems

### USB does not appear in the boot menu
- Recreate the installer using the official ISO and a trusted USB-writing tool.
- Try another USB port.
- Check the manufacturer's boot-menu instructions.
- Confirm whether the computer uses UEFI or legacy boot and use a compatible installer configuration.

### Installer cannot see the internal drive
- Check whether the drive is detected in firmware settings.
- Some systems use storage modes or controller settings that require manufacturer-specific guidance.
- Do not change RAID, AHCI, Intel RST, or other storage settings without understanding the impact on an existing OS and its ability to boot.

### Wi-Fi is not working
- Connect temporarily using Ethernet or a supported USB network adapter if available.
- Check **Settings → Wi-Fi** and **Software & Updates → Additional Drivers** where available.
- Identify the wireless adapter before following driver instructions.

### No sound or incorrect display resolution
- Check the selected output device and display settings.
- Install supported updates.
- Check the computer manufacturer's Linux support information for the specific hardware.

### Computer boots into Windows instead of Ubuntu
- Open the one-time boot menu and check whether an Ubuntu boot entry exists.
- Review the UEFI boot order.
- Avoid deleting EFI files or changing partitions as a first troubleshooting step.

### Not enough disk space
- Review the installer's disk summary.
- Back up files and free space safely.
- Do not delete unfamiliar system, recovery, or EFI partitions.

## 13. Security and maintenance basics

- Install updates regularly.
- Use a strong, unique login password.
- Lock the screen when away.
- Install software from trusted sources.
- Keep backups of important files on a separate device or trusted cloud service.
- Avoid using the administrator account for routine tasks beyond the normal `sudo` workflow.
- Review application permissions and remove software you no longer need.
- Do not expose remote administration services to the internet unless you understand how to secure them.

## 14. Installation verification checklist

After installation, confirm each item:

- [ ] Ubuntu starts successfully without the USB installer.
- [ ] You can sign in using your account.
- [ ] The correct Ubuntu release is installed (`lsb_release -a`).
- [ ] Keyboard, mouse/touchpad, and display work.
- [ ] Wi-Fi or Ethernet works.
- [ ] Audio works.
- [ ] System updates complete successfully.
- [ ] Available disk space looks correct (`df -h`).
- [ ] Important files and any retained operating system are still accessible.
- [ ] A backup plan is in place.

## 15. Official resources

- Ubuntu Desktop download: https://ubuntu.com/download/desktop
- Ubuntu installation tutorial: https://ubuntu.com/tutorials/install-ubuntu-desktop
- Ubuntu documentation: https://help.ubuntu.com/
- Ubuntu community help: https://discourse.ubuntu.com/
- Rufus (Windows USB creator): https://rufus.ie/

---

**Note:** Installer screens and options change between Ubuntu releases. Always follow the instructions for the exact release you downloaded, read each disk-change summary carefully, and back up data before installation.
