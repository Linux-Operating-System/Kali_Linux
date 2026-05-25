# 🪟 How to Download Kali Linux on Windows

> **Section:** 02 — Download  
> **Platform:** Windows 10 / 11  
> **Next:** [Install in VirtualBox (Windows) →](../03_Installation/install_virtualbox_windows.md)

---

## 📋 What You'll Need

Before downloading, make sure your Windows PC meets these requirements:

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **OS** | Windows 10 | Windows 10/11 (64-bit) |
| **RAM** | 4 GB | 8 GB or more |
| **Storage** | 20 GB free | 50 GB or more |
| **CPU** | Dual-core | Quad-core or better |
| **Internet** | Required | Broadband recommended |
| **Virtualization** | VT-x/AMD-V enabled | Required for VirtualBox |

---

## 🛤️ Choose Your Path

There are **3 ways** to run Kali Linux on Windows:

| Method | Difficulty | Best For |
|--------|-----------|---------|
| **VirtualBox (VM)** | ⭐⭐ Easy | Beginners — safest option |
| **Dual Boot** | ⭐⭐⭐ Medium | Power users wanting full performance |
| **WSL2** | ⭐ Easiest | Developers who just need the terminal |

---

## 🔽 Method 1: Download for VirtualBox (Recommended for Beginners)

### Step 1: Go to the Official Website
Open your browser and navigate to:
```
https://www.kali.org/get-kali/#kali-virtual-machines
```

### Step 2: Select VirtualBox Image
- Click on **"Virtual Machines"** tab
- Select **"VirtualBox"** option
- Choose architecture: **amd64** (for most Windows PCs)
- Click the **download button** (`.7z` file, ~3-4 GB)

### Step 3: Download VirtualBox (if not installed)
You also need Oracle VirtualBox:
```
https://www.virtualbox.org/wiki/Downloads
```
- Click **"Windows hosts"** to download the installer
- File will be named: `VirtualBox-7.x.x-Win.exe`

### Step 4: Verify Your Download (Recommended)
Open **PowerShell** and run:
```powershell
# Navigate to your Downloads folder
cd ~\Downloads

# Check the hash (replace filename with your actual file)
Get-FileHash "kali-linux-2024.1-virtualbox-amd64.7z" -Algorithm SHA256
```
Compare the hash with the one shown on kali.org.

---

## 🔽 Method 2: Download Installer ISO (for Dual Boot)

### Step 1: Go to the Official Website
```
https://www.kali.org/get-kali/#kali-installer-images
```

### Step 2: Select Installer Image
- Click **"Installer Images"** tab
- Choose **"Installer"** (recommended over NetInstaller)
- Architecture: **amd64** (64-bit)
- Click download — file is ~4 GB (`.iso` format)

### Step 3: Download Rufus (to create bootable USB)
You'll need Rufus to write the ISO to a USB drive:
```
https://rufus.ie/en/
```
- Download **Rufus** (portable version recommended — no install needed)

### Step 4: Prepare a USB Drive
- Minimum **8 GB USB drive**
- ⚠️ **ALL data on the USB will be erased!**

---

## 🔽 Method 3: Download for WSL2 (Windows Subsystem for Linux)

### Step 1: Install WSL2
Open **PowerShell as Administrator** and run:
```powershell
wsl --install
```
Restart your computer when prompted.

### Step 2: Install Kali Linux from Microsoft Store
Option A — via Microsoft Store:
1. Open **Microsoft Store**
2. Search for **"Kali Linux"**
3. Click **"Get"** or **"Install"**

Option B — via PowerShell:
```powershell
wsl --install -d kali-linux
```

### Step 3: Launch and Set Up
After installation, open Kali Linux from the Start Menu:
```powershell
# Or launch from PowerShell
wsl -d kali-linux
```
Set your **username** and **password** when prompted.

### Step 4: Update and Install Tools
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y kali-linux-default
```

---

## 🔧 Enable Virtualization on Windows (For VirtualBox)

If VirtualBox shows errors about virtualization, you need to enable it in BIOS:

### Check if Virtualization is Enabled
Open **Task Manager** → **Performance** tab → Look for **"Virtualization: Enabled"**

### Enable in BIOS/UEFI (if disabled)
1. Restart your PC
2. Press **F2, F10, DEL, or F12** during boot (depends on your PC brand)
3. Find **"Intel VT-x"** or **"AMD-V"** or **"SVM Mode"** in CPU settings
4. Set it to **Enabled**
5. Save and exit (usually F10)

| PC Brand | BIOS Key |
|---------|---------|
| Dell | F2 or F12 |
| HP | F10 or Esc |
| Lenovo | F1 or F2 |
| ASUS | F2 or DEL |
| MSI | DEL |
| Acer | F2 |
| Toshiba | F2 |

---

## 📦 Required Software Summary

| Software | Purpose | Download Link |
|---------|---------|--------------|
| **Kali Linux ISO/OVA** | The OS itself | https://www.kali.org/get-kali/ |
| **Oracle VirtualBox** | Run Kali in a VM | https://www.virtualbox.org |
| **VirtualBox Extension Pack** | USB 3.0, better display | Same VirtualBox page |
| **7-Zip** | Extract `.7z` files | https://www.7-zip.org |
| **Rufus** | Create bootable USB | https://rufus.ie |

---

## ✅ Download Checklist

- [ ] Chose my method (VM / Dual Boot / WSL2)
- [ ] Downloaded Kali Linux from **kali.org** (official site only)
- [ ] Verified the SHA256 checksum
- [ ] Downloaded VirtualBox (if using VM method)
- [ ] Downloaded Rufus (if doing dual boot)
- [ ] Have 8GB+ USB drive ready (if doing dual boot)
- [ ] Enabled virtualization in BIOS (if using VirtualBox)

---

*← [Official Sources](./official_sources.md) | [Next: VirtualBox Setup on Windows →](../03_Installation/install_virtualbox_windows.md)*
