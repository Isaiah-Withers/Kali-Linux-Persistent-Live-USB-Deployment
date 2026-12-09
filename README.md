# Kali-Linux-Persistent-Live-USB-Deployment

## Project Overview

The purpose of this project was to create a bootable Kali Linux configuration that does not require access to your machine's internal storage device(s). This repository is intended to act as project documentation as well as a tutorial for others who would like to create their own portable Kali Linux configuration and start their journey by following the same steps I will be documenting.

**Project Type:** Operating System Deployment & Configuration  
**Difficulty:** Beginner  
**Operating System:** Kali Linux 2026.3  
**Deployment Method:** Live USB with Persistence  
**Project Status:** Completed  

---

## Table of Contents

1. [Understanding the Different Deployment Methods](#understanding-the-different-deployment-methods)
   - [Why I Chose a Persistent Live USB](#why-i-chose-a-persistent-live-usb)
2. [Hardware and Software Requirements](#hardware-and-software-requirements)
3. [Preparing the Bootable USB](#preparing-the-bootable-usb)
4. [UEFI and Secure Boot Configuration](#uefi-and-secure-boot-configuration)
5. [Initial Kali Linux Boot](#initial-kali-linux-boot)
6. [Configuring Persistent Storage](#configuring-persistent-storage)
   - [Identifying Storage Devices](#identifying-storage-devices)
   - [Creating the Persistence Partition](#creating-the-persistence-partition)
   - [Formatting the Partition](#formatting-the-partition)
   - [Configuring the Persistence Filesystem](#configuring-the-persistence-filesystem)
7. [Deployment Validation](#deployment-validation)
8. [Troubleshooting](#troubleshooting)
   - [Secure Boot Compatibility](#secure-boot-compatibility)
   - [Windows and Linux Time Discrepancy](#windows-and-linux-time-discrepancy)
   - [Package Repository Errors](#package-repository-errors)
9. [Security Considerations](#security-considerations)
10. [Skills Acquired](#skills-acquired)
11. [Lessons Learned](#lessons-learned)
12. [Future Improvements](#future-improvements)
13. [Conclusion](#conclusion)

---

## Understanding the Different Deployment Methods

| Deployment Method | Advantages | Limitations |
| --- | --- | --- |
| Standard Live USB | Boots directly from removable storage | Changes are lost every time you reboot |
| Persistent Live USB (I chose this one) | Boots from removable storage with a writable persistence partition | USB performance & durability |
| Local Virtual Machine | Runs Linux through a hypervisor | Shares host system resources |
| Remotely Hosted Virtual Machine | Runs on a separate host and can be accessed over a network | Requires connectivity |
| Dual Boot | Installs Linux alongside Windows (Sounds cool, right?) | Internal storage modification |
| Portable VM on External Storage | Stores virtual machine files on removable storage | Requires a compatible hypervisor |

### Why I Chose a Persistent Live USB:

I chose this method because it is low risk for unintended issues with my PC's internal storage AND it allowed me to take my progress with me when I leave the house without requiring an internet connection.

[Back to Table of Contents](#table-of-contents)

---

## Hardware and Software Requirements

This is for people currently on a Windows OS. Other OS's use a similar process from what I've seen, but may require different software. Below are the details of my setup.

### Hardware

- USB storage device (Preferably with a high storage capacity with decent speeds.)
  - I used an SSK flash drive with 64GB storage capacity and 450MB/s. Found it on Amazon for around $25
  - Depending on how much you intend to do with this, and because you will only be utilizing the storage capacity of the flash drive, you may opt for higher capacity.
- PC operating on Windows

Simple.

### Software

- qBittorrent
- Rufus

[Back to Table of Contents](#table-of-contents)

---

## Preparing the Bootable USB

Finding the correct ISO is simple. For this specific configuration, the installation is a little side-step away from just clicking download.

### Step 1: Downloads

- Get qBittorrent: Navigate to the official [qBittorrent Download Page](https://www.qbittorrent.org/download) and download the latest version.
- Get Rufus: You can install this from the [Rufus Download Page](https://rufus.ie/en/#download) OR from the Microsoft Store.
  - I installed it from the Microsoft Store.
- Get Kali: Navigate to the official [Kali Linux download page](https://www.kali.org/get-kali/).
  - Scroll down until you see the option called Live Boot and select it.
  - You will notice that this one doesn't have a direct download option. Click "torrent". (This will download the .iso.torrent file.)

### Step 2: qBittorrent

- You should now have the torrent file for the latest Kali Live Boot ISO.
- Launch qBittorrent
  - Once it's opened, click "File" in the top left corner.
  - Select "Add Torrent File" and select the Kali ISO torrent file.
  - Select the location you want to save the file at. (Typically just \Downloads)
  - Under "Torrent options, check the box next to "Start Torrent".
  - Click "OK" and wait. Once finished, you can click the big orange square on the top to stop.

Before continuing, we will cross-check the SHA-256 hash of the download to ensure no corruption or modification has taken place. This is important.

- In File Explorer, find your new Kali ISO file in the location you selected to download it to when using qBittorrent.
  - Right click the file and click "Copy as path"
  - Open Windows PowerShell and paste this command:

```powershell
Get-FileHash -Path "PASTE YOUR FILE PATH HERE" -Algorithm SHA256
```

- This will output the hash of the install file.
- Navigate back to the [Kali Live Boot page](https://www.kali.org/get-kali/#kali-live) and select "sum".
- Compare the hash that PowerShell shows you to the one on Kali's website.
  - It is okay if kali shows lowercase letters and your PowerShell output is ALL CAPS so long as they are they match otherwise.

> [!IMPORTANT]
> If the hashes don't match, don't continue. First make sure you're comparing the hash to the correct version of Kali. If they still don't match, something is wrong with the file we downloaded.

You can also take this a step further by verifying the signature of the checksum file. Kali explains how to do that [here](https://www.kali.org/docs/introduction/download-official-kali-linux-images/).

### Step 3: Rufus

- Plug in your USB storage device launch Rufus.

> [!WARNING]
> Ensure that there is nothing on this USB storage device that you don't want to be deleted.

- Select your USB storage device at the top under "Device"
- Under "Boot Selection" you will want to select the file that we just finished torrenting.
  - It may not appear in the dropdown box. Just click "SELECT" to the right of the Boot selection dropdown and select the .iso file we torrented.
- Partition scheme: MBR is fine.
- You shouldn't have to change anything else. Click "START".
- A popup should appear after clicking "START" that says something like "The image you have selected is an 'ISOHybrid' image.
  - Select "Write in DD Image mode" and click "OK"

<img width="760" height="200" alt="DD Image Mode Selection" src="https://github.com/user-attachments/assets/0c5fb576-0c64-4940-8255-da13ec09e3c0" />

*Illustration of DD Image mode selection.*

- Let it do its thing and then... Congrats! We're ready to boot up Kali! Kinda...

[Back to Table of Contents](#table-of-contents)

---

## UEFI and Secure Boot Configuration

This step will walk through a hurdle that you will likely face during your initial boot. We'll fix it before it happens.

When I initially tried to boot up my Kali configuration, I booted back into Windows. Dummy moment. I then changed my boot drive preference order in BIOS/UEFI and I was good right??? NO!

I was faced with an error. "Secure Boot Violation! Invalid signature detected. Check Secure Boot Policy in Setup." No biggie. We'll just turn off secure boot in the BIOS/UEFI settings.

> [!WARNING]
> While disabling Secure Boot reduces protection against unauthorized bootloaders and boot-level malware, this is a necessary step to boot Kali Linux. Kali's official documentation states "The Kali Linux kernel is not signed and will not be recognized by Secure Boot." While it's technically possible to configure custom signing and trusted keys, we're not doing that right now.

Reference: [Official Kali Linux Installation Documentation](https://www.kali.org/docs/installation/hard-disk-install/).

### Step 1: Secure Boot

> [!IMPORTANT]
> If you're using BitLocker or Windows Device Encryption, make sure you have access to your recovery key before messing with your BIOS/UEFI settings.

This is different for every motherboard manufacturer, but they are all somewhat similar. I am running an ASUS ROG STRIX Z690-A.

- Shut down your system.
- Plug in your USB Live Boot storage device that we just configured
- Power on your system and start pressing your BIOS/UEFI key. (Mine is DEL)
- Once inside BIOS/UEFI, you may find that you are on basic settings. We need to go to advanced settings.
- Once there, you will need to navigate to the Secure Boot settings. Typically this is under "Security" or "Boot". Use your brain and try to make sense of it until you find "Secure Boot".
- Once you've located the setting, make sure it's "Disabled".

Before you click exit and click "Apply settings and restart", you should take a look at Step 2.

### Step 2: Boot order

There are 2 methods for this. I performed the second method because it seemed easier in the long-run. There is no additional navigation needed and I am able to choose which OS to boot into simply by plugging my Kali flash drive in before powering on. Official terminology for this is "Boot order fallback". The only downside, unfortunately, affects both options. It's that I still have to manually re-enable secure boot when I want it enabled for Windows.

#### Method 1: One-Time Boot Menu

This option doesn't permanently change your boot priority.

From what I could find, this should be the key you should press to open your One-Time Boot Menu.

| Manufacturer | Common boot menu Key |
| --- | --- |
| MSI, ASRock | F11 |
| ASUS | F8 or ESC |
| Dell, Lenovo, Acer, Gigabyte | F12 |
| HP | ESC, then F9 |

- Locate your USB storage device from the options and press enter.

#### Method 2: Change Boot Priority in your BIOS/UEFI

- While still in your BIOS/UEFI settings, navigate to the "Boot" tab.
- Locate "Boot Priority, Boot Order, or Boot Options"
- Locate "Option #1" and set it to your USB storage device.
- Option #2 can be left as your Windows Boot Manager.

<img width="760" height="200" alt="UEFI Boot Order Configuration" src="https://github.com/user-attachments/assets/48ceff59-6a67-4894-b73e-1b962c1a752d" />

*Illustration of the boot priority configuration.*

What this method does is allow you to boot into Kali Linux just by having your Kali USB device plugged in before you power on. Otherwise, it just boots into Windows like normal. Once again, you'll have to re-enable secure boot when you want but Windows doesn't require it to be on to boot.

### Step 3: Save your settings

- Once your configuration is good, navigate to the exit tab in your BIOS/UEFI.
- Save and exit (Save and Restart)

[Back to Table of Contents](#table-of-contents)

---

## Initial Kali Linux Boot

Once "Kali Linux live menu (UEFI)" is on our screen, we need to select the correct option. While we are going to use USB persistence, we first need to configure the persistence partition (Where your saved changes will be stored... on your USB storage device with Kali).

- Select the Live SYSTEM (amd64) option.

<img width="760" height="255" alt="Kali Linux Live Boot Menu" src="https://github.com/user-attachments/assets/3479a8dc-c5fa-4501-9525-e5a3920628b4" />

*Illustration of the Kali Linux Live Boot menu.*

> [!NOTE]
> I'm doing this on an x86-64 Windows PC. If you're on an ARM-based device or an Apple Silicon Mac, this process may be different.

Once Kali finishes booting, you should be looking at your new desktop.

Technically, you could start using Kali right now. The issue is that any changes we make in this mode won't normally be there the next time we boot up. That kinda defeats the purpose of what we're trying to do here.

Open up your terminal. We're going to be spending some time in there.

[Back to Table of Contents](#table-of-contents)

---

## Configuring Persistent Storage

We've got Kali running on our flash drive, but we still need somewhere for Kali to save the changes we make. We're going to use the remaining space on our flash drive to do that.

### Identifying Storage Devices

Before we start typing in commands that change things on our storage devices, we need to make sure we know which storage device we're actually working with.

- Open the terminal and type:

```bash
lsblk
```

This will show you the storage devices connected to your machine and the partitions on them.

If you're having trouble figuring out which one is your USB, try this:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS
```

This gives us a little more information to work with.

| Column | Meaning |
| --- | --- |
| NAME | Name of the device or partition |
| SIZE | Storage capacity |
| MODEL | Model of the storage device |
| TRAN | How the device is connected (USB, SATA, etc.) |
| FSTYPE | Filesystem type |
| MOUNTPOINTS | Where the filesystem is mounted |

I used a 64GB flash drive. Your terminal may show something closer to 58-60 GiB. That's normal. GB and GiB are measured differently.

If your USB shows up as `sda`, the path to that storage device would be `/dev/sda`.

If you see `sda1` and `sda2` underneath it, those are partitions on that same storage device.

For the remainder of this walkthrough, I'm going to be using `/dev/sdX` as the device path. The "X" needs to be replaced with whatever YOUR USB is actually identified as.

> [!CAUTION]
> PLEASE make sure you have the correct storage device before continuing. The whole point of me choosing this method was to avoid messing with my internal storage. Selecting the wrong drive here would be a pretty counterproductive way of doing that.

### Creating the Persistence Partition

Now that we know which storage device we're working with, we're going to create another partition on it.

We will be using `fdisk` for this.

```bash
sudo fdisk /dev/sdX
```

- Replace `/dev/sdX` with the path to your USB storage device.

The `sudo` at the beginning allows us to run the command with elevated privileges. We're making changes to the partition table, so we need those privileges.

Once you're in fdisk:

- Type `p` and press ENTER. This will show you the partitions that are already on the USB.
- Type `n` and press ENTER to create a new partition.
- If prompted for the partition type, select `p` (Primary).
- If partitions 1 and 2 are already occupied, select `3` for the new partition.
- For the first and last sectors, we want to use the remaining unallocated space on the USB. If the defaults reflect that, you can press ENTER for both.
- Type `p` again to look over the changes we're about to make.
- Once you're sure everything looks right, type `w` and press ENTER.

If you think you've messed something up BEFORE saving, type `q` to exit without writing the changes.

Here's a quick reference for the commands we just used.

| Command | What it does |
| --- | --- |
| `p` | Shows the partition table |
| `n` | Creates a new partition |
| `w` | Writes our changes and exits |
| `q` | Exits without saving our changes |

Now let's run this again:

```bash
lsblk
```

You should have another partition underneath your USB storage device. If you started with two partitions, you should now have three.

<img width="760" height="255" alt="USB Partition Layout Before and After Persistence Configuration" src="https://github.com/user-attachments/assets/b234744e-5cd4-4f85-8120-fb390efe4336" />

*Illustration of what we just did. The partition sizes aren't to scale.*

If the partition isn't showing up, you may need to reboot back into the standard Live system for Kali to recognize the changes. Don't continue until you can see the new partition.

### Formatting the Partition

Cool. We've got our new partition. Now we need to format it.

We're going to format it using ext4 (A commonly used Linux filesystem) and give it the name "persistence" so Kali knows what it's for.

```bash
sudo mkfs.ext4 -L persistence /dev/sdX3
```

Once again, replace the device path with the one for the partition YOU just created.

Here's what we're telling Kali to do with that command.

| Part of the command | What it does |
| --- | --- |
| `sudo` | Runs the command with elevated privileges |
| `mkfs.ext4` | Creates an ext4 filesystem |
| `-L persistence` | Gives the filesystem the label "persistence" |
| `/dev/sdX3` | Specifies which partition we're formatting |

> [!CAUTION]
> Notice how the device path ends in a number this time? We're formatting the NEW partition we created. NOT the entire flash drive. NOT your Windows drive.

Once that's finished, type:

```bash
lsblk -f
```

Look for your new partition. You should see `ext4` under the filesystem type and `persistence` under the label.

### Configuring the Persistence Filesystem

We're almost there. We just need to tell Kali how we want this partition to be used.

First, we need to create a directory to mount the partition to.

```bash
sudo mkdir -p /mnt/persistence
```

Now we're going to mount our new partition to that directory.

```bash
sudo mount /dev/sdX3 /mnt/persistence
```

Basically, mounting the partition gives us access to its contents through that directory.

Make sure the mount command was successful before continuing.

Now we're going to create a file called `persistence.conf` on that partition.

```bash
echo "/ union" | sudo tee /mnt/persistence/persistence.conf
```

The only thing we need inside that file is:

```text
/ union
```

What this does is allow Kali to store the changes we make on our new partition without having to change the original Live image.

When we boot into persistence mode, Kali combines the original system files with the changes we've saved.

<img width="760" height="255" alt="Kali Linux Persistence Filesystem Overlay" src="https://github.com/user-attachments/assets/bd6e61ac-91ab-4894-8da9-a7b7ae82a763" />

*Illustration of how Kali uses the persistence partition alongside the original Live image.*

Let's double-check that the file actually contains what we want it to.

```bash
cat /mnt/persistence/persistence.conf
```

Your output should be:

```text
/ union
```

If that's what you see, we're good. We can unmount the partition now.

```bash
sudo umount /mnt/persistence
```

And that's it. Let's reboot and find out if all of that was worth our time.

Reference: [Official Kali Linux USB Persistence Documentation](https://www.kali.org/docs/usb/usb-persistence/).

[Back to Table of Contents](#table-of-contents)

---

## Deployment Validation

Remember when we selected the normal Live system option earlier? We're NOT doing that this time.

- Restart your system with your Kali USB still plugged in.
- Once you're back at the Kali boot menu, select "Live system (USB persistence)".
- Once you're at the desktop, open the terminal.

We're going to create a text file. Nothing fancy.

```bash
echo "Persistence works" > ~/test.txt
```

This creates a file called `test.txt` in your home directory with "Persistence works" written inside of it.

Restart your system AGAIN and make sure you select the USB persistence option.

Once you're back in Kali, type:

```bash
cat ~/test.txt
```

If all went well, you should see:

```text
Persistence works
```

Still there? Good. That means we can save files and come back to them after rebooting.

Remember that you need to select the USB persistence option every time you want to retain the changes you make. Booting into the normal Live system won't give you the same functionality.

### Validation Checklist

- [ ] USB storage device recognized by BIOS/UEFI
- [ ] Kali Linux successfully boots
- [ ] Persistence partition created
- [ ] Persistence partition formatted as ext4
- [ ] Filesystem labeled "persistence"
- [ ] persistence.conf configured correctly
- [ ] Kali successfully boots into persistence mode
- [ ] Test file is still there after rebooting

If you have another compatible computer available, you can take this a step further by trying to boot your USB on that computer and checking for the same file.

[Back to Table of Contents](#table-of-contents)

---

## Troubleshooting

These are some of the issues I ran into while setting this up. Some of them weren't necessarily issues with Kali itself, but things that came up as a result of switching between operating systems.

### Secure Boot Compatibility

We've already gone over this one, but it was one of the first issues I ran into.

After changing my boot priority, my PC still wouldn't boot into Kali because of Secure Boot.

Had I assumed something was wrong with the flash drive or the ISO, I probably would've wasted my time rewriting the USB just to end up with the same error.

Disabling Secure Boot allowed me to get past the error and actually boot into Kali.

### Windows and Linux Time Discrepancy

This one was a little annoying.

I noticed that the time on my PC was wrong when switching between Windows and Kali. It turns out that Windows and Linux don't normally interpret the hardware clock the same way.

Windows typically expects the hardware clock to be set to local time. Linux typically expects it to be set to UTC.

Same clock. Different interpretations.

Here are a few terms that will make this a little easier to understand.

| Term | Meaning |
| --- | --- |
| RTC | Real-Time Clock (Your hardware clock) |
| UTC | Coordinated Universal Time |
| Local Time | The time in your current time zone |
| NTP | Network Time Protocol (Used to synchronize time over a network) |

To check the current UTC time in Kali:

```bash
date -u
```

To get a little more information about the system clock:

```bash
timedatectl status
```

This shows us the local time, UTC time, hardware clock time, time zone, and whether or not the system clock is synchronized.

If network time synchronization is supported, we can enable it with:

```bash
sudo timedatectl set-ntp true
```

This can help correct the time in Kali when connected to the internet, but that doesn't necessarily mean Windows will have the correct time the next time we boot into it.

The issue came back after restarting Windows, so this is something I'm still working on getting permanently sorted out.

### Package Repository Errors

Believe it or not, the clock being wrong can also cause issues when trying to update Kali.

When running:

```bash
sudo apt update
```

You may get an error saying that the repository data isn't valid yet.

If Kali thinks it's earlier than it actually is, the update information may appear to have come from the future.

Before you go messing with your repositories or reinstalling anything, check your system clock.

Once the time is correct, try running the update command again.

```bash
sudo apt update
```

Another thing worth mentioning is that we can see what a full system upgrade would do BEFORE actually doing it.

```bash
sudo apt full-upgrade --simulate
```

This will show you what Kali wants to install, upgrade, and remove without actually making those changes.

Remember, we're working with a flash drive here. We don't have unlimited storage.

If you want to see how much storage is available:

```bash
df -h
```

It's probably a good idea to check that before committing to a massive upgrade.

[Back to Table of Contents](#table-of-contents)

---

## Security Considerations

While this method works for what I wanted to accomplish, it isn't without its downsides. Here are some things to keep in mind if you're going to use this configuration yourself.

### ISO Integrity

There's a reason we didn't just torrent the ISO and immediately throw it on the flash drive.

We compared the SHA-256 hash of our downloaded file to the one published by Kali to make sure they matched.

Matching hashes tell us that our downloaded file matches the file represented by the official checksum. We can also verify the signature of the checksum file itself to help make sure that the checksum actually came from a trusted source.

### Secure Boot

Like I mentioned earlier, Secure Boot doesn't magically turn itself back on when we unplug our Kali USB.

If you disable it to boot Kali, it will still be disabled when you go back into Windows unless you change it yourself.

This means we're giving up some protection against unauthorized bootloaders and boot-level malware for the convenience of using this configuration.

### USB Boot Priority

I chose to have my USB take priority over Windows Boot Manager because it's easier for me.

The downside to doing this is that, depending on your BIOS/UEFI configuration, other bootable USB devices may also take priority over Windows.

Something to keep in mind, especially with Secure Boot disabled.

### Unencrypted Persistent Storage

We didn't encrypt the persistence partition in this walkthrough.

If someone gets their hands on your USB, don't assume that your Kali login password will keep them from accessing the files on it.

Kali does have an encrypted USB persistence option. That's something I'd like to mess with in the future.

### Internal Storage Devices

Just because we aren't installing Kali on our internal storage devices doesn't mean Kali can't access them.

You probably noticed your internal drives show up when we ran `lsblk` earlier.

If you don't intend to do anything with those drives, leave them alone.

### USB Storage Reliability

All of our progress is being stored on a little flash drive.

If it breaks or gets lost and you haven't backed anything up, there goes your progress.

Keep a backup of anything you don't want to lose. USB flash drives also aren't necessarily going to hold up as well as an SSD with constant read/write activity.

[Back to Table of Contents](#table-of-contents)

---

## Skills Acquired

### Operating System Deployment

- Bootable media creation
- ISO disk imaging
- Linux Live environment deployment
- Persistent storage configuration
- BIOS/UEFI configuration
- Boot priority management

### Linux Administration

- Linux command-line navigation
- Block storage device identification
- Disk partition management using fdisk
- ext4 filesystem creation
- Filesystem labeling
- Mounting and unmounting filesystems
- Configuration file management
- Elevated privilege usage

### Cybersecurity Fundamentals

- SHA-256 file integrity verification
- Understanding file integrity and authenticity
- Secure Boot functionality
- Boot-level security considerations
- Physical security of removable storage
- Understanding the risks of unencrypted storage

### System Troubleshooting

- Secure Boot compatibility troubleshooting
- Windows and Linux interoperability
- Hardware clock and UTC configuration
- Network Time Protocol synchronization
- APT repository troubleshooting
- Package upgrade impact assessment

### Technical Documentation

- Deployment method comparison
- Step-by-step procedural documentation
- Technical troubleshooting documentation
- Deployment validation
- Technical risk identification

[Back to Table of Contents](#table-of-contents)

---

## Lessons Learned

When I initially decided to do this, my main goal was just to have a way to take my Kali configuration with me without having to start over every time I wanted to use it on another computer.

It ended up being a good way for me to get some more experience working in the Linux terminal and understanding what goes into setting up a bootable operating system.

The partitioning process was probably the part that required the most attention. It's not necessarily difficult, but you REALLY need to know which device you're working with before you start formatting things.

I also got to see some of the downsides of the deployment method I chose. Secure Boot and the clock issue are two things I hadn't really taken into consideration when I started.

Could I have just set up a VM? Sure. But I wanted something that I could plug into my computer, boot into, and take with me without needing an internet connection. This does what I wanted it to do.

[Back to Table of Contents](#table-of-contents)

---

## Future Improvements

There are a few things I'd like to do with this configuration and some other deployment methods I'd like to try.

- Look into encrypted USB persistence using LUKS.
- Test this configuration on more computers.
- Set up a way to back up the persistence partition.
- Get the Windows/Linux clock issue permanently sorted out.
- Set up a Kali VM on my desktop that I can remotely access from my laptop.
- Compare the performance of Kali running on a flash drive, an external SSD, and a VM.

The remotely hosted VM will likely be a separate project. I'd like to be able to access the same environment from my laptop while I'm away from home without having to physically carry the storage device with me.

[Back to Table of Contents](#table-of-contents)

---

## Conclusion

The end result of this project is a portable Kali Linux configuration that allows me to retain my progress without having to install Linux on my PC's internal storage or rely on a connection to another computer.

While it's a relatively simple project, I got to learn a little more about Linux, storage configuration, and some of the issues that can come up when working with multiple operating systems on the same machine.

If you're just getting into Linux or cybersecurity and want to have an environment to mess around in without installing another OS on your PC, this is one way to do it.

Hopefully this walkthrough saves you some of the time I spent figuring things out myself.

[Back to Table of Contents](#table-of-contents)
