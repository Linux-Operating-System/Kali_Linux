# 🍎 How to Download Kali Linux on macOS

> **Section:** 02 — Download  
> **Platform:** macOS (Intel & Apple Silicon M1/M2/M3)  
> **Next:** [Install in VirtualBox (Mac) →](../03_Installation/install_virtualbox_mac.md)

---

## ⚠️ Important: Intel Mac vs Apple Silicon Mac

This is the **most important thing** to know before downloading:

| Your Mac | Chip | Download Type |
|---------|------|--------------|
| **Mac before 2020** | Intel (x86_64) | `amd64` image |
| **Mac 2020 and later (M1/M2/M3)** | Apple Silicon | `arm64` image or UTM |

> 💡 To check: Click  → **About This Mac** → Look at **Chip** or **Processor**  
> - "Intel Core i_" = Intel Mac → download `amd64`  
> - "Apple M1/M2/M3" = Apple Silicon → download `arm64`

---

## 📋 System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **macOS Version** | macOS 10.15 Catalina | macOS 12+ Monterey |
| **RAM** | 4 GB | 8 GB or more |
| **Storage** | 25 GB free | 50 GB or more |
| **CPU** | Dual-core | Quad-core or better |

---

## 🛤️ Choose Your Path

| Method | Difficulty | Best For |
|--------|-----------|---------|
| **VirtualBox (Intel Mac)** | ⭐⭐ Easy | Intel Mac users |
| **UTM (Apple Silicon)** | ⭐⭐ Easy | M1/M2/M3 Mac users |
| **Dual Boot (Intel Mac)** | ⭐⭐⭐⭐ Hard | Power users (not recommended) |
| **VMware Fusion** | ⭐⭐ Easy | Commercial alternative to VirtualBox |

> 💡 **Apple Silicon users:** VirtualBox has limited support on M1/M2/M3. Use **UTM** (free) or **VMware Fusion** (free for personal use) instead.

---

## 🔽 Method 1: Download for VirtualBox (Intel Mac)

### Step 1: Go to the Official Website
```
https://www.kali.org/get-kali/#kali-virtual-machines
```

### Step 2: Download the VirtualBox Image
- Click **"Virtual Machines"**
- Select **"VirtualBox"**
- Architecture: **amd64** (for Intel Mac)
- Download the `.7z` archive (~3-4 GB)

### Step 3: Download Oracle VirtualBox for Mac
```
https://www.virtualbox.org/wiki/Downloads
```
- Click **"macOS / Intel hosts"** or **"macOS / ARM64 hosts"** depending on your Mac
- Install the `.dmg` file

### Step 4: Verify Your Download
Open **Terminal** (Cmd+Space → type "Terminal") and run:
```bash
# Navigate to Downloads
cd ~/Downloads

# Check SHA256 hash
shasum -a 256 kali-linux-2024.1-virtualbox-amd64.7z
```
Compare with the hash on kali.org.

---

## 🔽 Method 2: Download for UTM (Apple Silicon M1/M2/M3) ✅ Recommended

**UTM** is a free, open-source virtual machine app for Mac that works great on Apple Silicon.

### Step 1: Download UTM
```
https://mac.getutm.app/
```
- Click **"Download"** — it's free
- Or install via Mac App Store (paid version — same app, supports developer)

### Step 2: Download Kali Linux ARM Image
```
https://www.kali.org/get-kali/#kali-virtual-machines
```
- Click **"Virtual Machines"**
- Look for **"QEMU"** option
- Architecture: **arm64**
- Download the `.7z` file

### Step 3: Alternative — UTM Gallery (Easiest!)
UTM has a built-in gallery with pre-configured Kali Linux:
1. Open UTM
2. Click **"+"** → **"Browse UTM Gallery"**
3. Find **Kali Linux** and click **"Try"** or **"Open in UTM"**
4. UTM will download and configure it automatically!

---

## 🔽 Method 3: Download for VMware Fusion (Intel + Apple Silicon)

**VMware Fusion** is now **free for personal use** and supports both Intel and Apple Silicon Macs.

### Step 1: Download VMware Fusion
```
https://www.vmware.com/products/fusion.html
```
- Create a free Broadcom account
- Download **VMware Fusion Pro** (now free for personal use)

### Step 2: Download Kali Linux VMware Image
```
https://www.kali.org/get-kali/#kali-virtual-machines
```
- Select **"VMware"** option
- Choose correct architecture:
  - Intel Mac → `amd64`
  - Apple Silicon → `arm64` (if available) or use installer image

---

## 🔽 Method 4: Download Installer ISO (Dual Boot — Intel Mac Only)

> ⚠️ **Not recommended for most users.** Dual booting on Mac is complex. Apple Silicon Macs cannot run Kali as a dual boot in the traditional sense.

### Step 1: Download the ISO
```
https://www.kali.org/get-kali/#kali-installer-images
```
- Choose **"Installer"** image
- Architecture: **amd64**

### Step 2: Create Bootable USB on Mac
You'll need **balenaEtcher** (free, easy to use):
```
https://www.balena.io/etcher/
```

Or use Terminal (advanced):
```bash
# Find your USB drive device (VERY CAREFULLY!)
diskutil list

# Unmount the USB (replace diskN with your USB disk number)
diskutil unmountDisk /dev/diskN

# Write the ISO to USB (replace paths accordingly — THIS ERASES THE USB)
sudo dd if=~/Downloads/kali-linux-2024.1-installer-amd64.iso \
         of=/dev/rdiskN \
         bs=4m \
         status=progress
```

---

## 📦 Required Software Summary (Mac)

| Software | Purpose | Download |
|---------|---------|---------|
| **Kali Linux OVA/Image** | The OS | https://www.kali.org/get-kali/ |
| **UTM** (Apple Silicon) | Virtual Machine | https://mac.getutm.app |
| **VirtualBox** (Intel Mac) | Virtual Machine | https://www.virtualbox.org |
| **VMware Fusion** (both) | Virtual Machine | https://www.vmware.com/products/fusion.html |
| **The Unarchiver** | Extract `.7z` files | Mac App Store (free) |
| **balenaEtcher** | Create bootable USB | https://www.balena.io/etcher/ |

---

## ✅ Download Checklist (Mac)

- [ ] Identified my Mac type (Intel or Apple Silicon)
- [ ] Chose my method (VirtualBox / UTM / VMware Fusion)
- [ ] Downloaded correct Kali image for my architecture
- [ ] Verified SHA256 checksum
- [ ] Downloaded virtualization software (UTM / VirtualBox / VMware)
- [ ] Installed The Unarchiver or 7-Zip to extract `.7z` files

---

*← [Official Sources](./official_sources.md) | [Next: VirtualBox Setup on Mac →](../03_Installation/install_virtualbox_mac.md)*
