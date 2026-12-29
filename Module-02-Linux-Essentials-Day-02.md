# Module 2: Linux Essentials (Day 2)

## Contents
1. Operating System
2. Linux and Distributions
3. Linux Features
4. Linux Architecture
5. Virtualization
6. Lab Setup

---

## 1. Operating System (OS)
The **middleman between the user and the hardware**. Examples: Windows, Linux, Android, macOS.

| Function | What it does | Example |
|---|---|---|
| Process management | Creates, manages and ends processes | Opening a browser creates processes (see Task Manager) |
| Memory management | Allocates RAM to processes | Each app gets its own share of RAM |
| File system management | Organises data on HDD/SSD | Drives, folders, files |
| I/O device management | Manages connected devices | Keyboard, mouse, headphones, monitor |

## 2. What is Linux?
- Linux is a **kernel**, created by **Linus Torvalds** (1991). The word is also used for the whole OS.
- **Free and open source:** source code is publicly available (kernel.org).

### Why Linux for cyber security?
- Security distributions come with many tools pre-installed.
- Many company servers run Linux, so you must understand it to secure or test them.

**Course approach:** Building → Breaking → Defending

### Distributions (distros)
Linux kernel + selected software, packaged under a name. (Plain ice cream + flavour.)

| Distro | Mainly used for |
|---|---|
| Debian | Stable; personal and server use |
| Fedora | General use |
| SUSE | Servers and enterprise |
| Red Hat (RHEL) | Enterprise; paid subscription |
| Ubuntu | Beginners; also popular on servers |
| Kali | Pentesting (Debian-based) |
| Parrot Security | Pentesting (Debian-based), alternative to Kali |

This course mainly uses **Debian, Ubuntu and Kali**.

## 3. Linux Features
- **Portable:** runs on small devices such as Raspberry Pi.
- **Open source:** anyone can read, modify and share the code.
- **Multi-user:** many users can be logged in and working at the same time.
- **Hierarchical file system:** tree structure starting at root `/`.
- **Shell:** most work can be done from the terminal.
- **Security:** many people can review the code and fix bugs. It still needs updates and proper configuration.

## 4. Linux Architecture

```
Applications / Utilities   (browser, image viewer)
          ↓
        Shell              (takes commands)
          ↓
        Kernel             (core of the OS)
          ↓
       Hardware            (CPU, RAM, disk)
```

Example: you open a photo → the app asks for it → the kernel reads it from disk → the app shows it.

> The shell is one way to reach the kernel. Applications can also call the kernel through system libraries, without a shell.

## 5. Virtualization
Running **multiple operating systems on one computer**.

- **Host:** your real machine (for example Windows)
- **Guest:** the virtual machine (for example Kali)
- **Platforms:** VirtualBox, VMware, Hyper-V
- **Course choice:** VirtualBox (free, easy for beginners). VMware Workstation is now free too.
- The number of VMs you can run depends on your RAM and CPU.

**Why not replace Windows with Kali?** Kali is built for security work, not daily use, and mistakes may force a reinstall.

---

## 6. Lab Setup

### Install VirtualBox
1. Download from **virtualbox.org**: the platform package for your host OS, and the Extension Pack.
2. Right-click the installer → **Run as administrator** → Next → Install.
3. If asked for **Microsoft Visual C++ 2019 Redistributable**, install it from Microsoft (x64), then run the installer again.
4. Double-click the Extension Pack → Install → accept the licence.
5. Check under **File → Tools → Extensions**.

The Extension Pack adds extra features, such as webcam passthrough. Its version must match VirtualBox. (USB 2.0/3.0 support is already built into VirtualBox 7.x.)

### VM file formats

| Format | Meaning | Includes VM settings? | How to use |
|---|---|---|---|
| OVA | Open Virtualization Archive | Yes | Import |
| VDI | VirtualBox Disk Image | No | Attach to a new VM |
| VMDK | Virtual Machine Disk (VMware) | No | Attach to a new VM |
| ISO | Installer image | No | Install step by step |

### A. Kali using VDI
1. Extract the `.7z` file (7-Zip or WinRAR).
2. **New** → Name: `Kali Linux`, Type: Linux, Subtype: Debian, Version: Debian 64-bit → Finish.
3. **Settings → Storage** → remove the empty virtual disk under SATA.
4. **Add hard disk → Add** → select the extracted `.vdi` → Choose → OK.
5. Start. Default login: `kali` / `kali`

### B. Parrot using OVA (easiest)
1. Double-click the `.ova` file.
2. Click **Finish** and wait for the import.

### C. Metasploitable 2 using VMDK
1. Download from SourceForge and extract.
2. **New** → Name: `Metasploitable 2`, Type: Linux, Subtype: Ubuntu, Version: Ubuntu 64-bit.
3. **Specify virtual hard disk → Use an existing virtual hard disk file** → add the `.vmdk` → Choose → Finish.
4. Default login: `msfadmin` / `msfadmin`

> ⚠️ Metasploitable 2 is intentionally vulnerable. Set its network to **Host-only** or **Internal** before starting it. Never use Bridged.

### D. Parrot using ISO
**Create the VM**

| Setting | Value |
|---|---|
| Type / Version | Linux, Debian 64-bit |
| RAM | 2048 MB (8 GB host) or 4096 MB (16 GB host) |
| CPU | 4 if the host has more than 8 cores, otherwise 1–2 |
| Disk | 50 GB |

**Install**
1. **Settings → Storage** → Controller IDE → disk icon → choose the Parrot ISO.
2. Start → **Try / Install** → log in.
3. You are now in **live mode** (changes are lost at power off).
4. Double-click **Install Parrot**.
5. Region: Asia, Zone: Kolkata → keep the default keyboard.
6. Partitions: **Erase disk** (this erases the virtual disk only).
7. Set name, username, computer name and password → Install.
8. When done, power off → **Settings → Storage** → remove the ISO → start again.

---

## Safety rule
Attack only machines you own or have **written permission** to test. Practise on lab targets such as Metasploitable 2.

## Quick revision questions
1. What are the four main functions of an OS?
2. Is Linux a kernel or an OS?
3. What is a distribution? Name three.
4. What is the difference between shell and kernel?
5. What is virtualization? Host vs guest?
6. OVA vs VDI vs VMDK vs ISO?
7. Why should Metasploitable 2 not be on a bridged network?
