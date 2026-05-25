# 🌐 Where to Download Kali Linux — Official Sources

> **Section:** 02 — Download  
> **Part:** Official Sources  
> **⚠️ ALWAYS download from official sources only to avoid malware!**

---

## ✅ The ONLY Official Download Location

```
https://www.kali.org/get-kali/
```

**There is only ONE official source: www.kali.org**  
Any other website claiming to offer Kali Linux downloads may be distributing **modified or malware-infected ISOs.**

---

## 📥 What to Download

When you visit the official page, you'll see several download options:

### 1. Installer Images (Recommended for full installation)
| Type | Size | Best For |
|------|------|---------|
| **Installer** | ~4 GB | Full installation on PC/Mac |
| **NetInstaller** | ~600 MB | Minimal install — downloads packages during install |
| **Everything** | ~9 GB | Complete installer with all tools pre-downloaded |

### 2. Live Images (Run without installing)
| Type | Size | Best For |
|------|------|---------|
| **Live** | ~3.5 GB | Boot from USB without installing |

### 3. Virtual Machine Images (Easiest for VirtualBox/VMware)
| Type | Format | Best For |
|------|--------|---------|
| **VirtualBox** | `.vbox` / `.ova` | Oracle VirtualBox |
| **VMware** | `.vmx` | VMware Workstation/Player |
| **QEMU** | `.qcow2` | Linux QEMU/KVM |
| **Hyper-V** | `.vhdx` | Windows Hyper-V |

### 4. ARM Images
For Raspberry Pi, Apple Silicon, and other ARM devices.

### 5. Cloud Images
For AWS, Azure, Google Cloud deployments.

### 6. Mobile (NetHunter)
For Android devices (requires rooted phone).

---

## 🏗️ Architecture Options

| Architecture | Use Case |
|-------------|---------|
| **amd64** | 64-bit Intel/AMD PCs and laptops (MOST COMMON) |
| **i386** | 32-bit systems (older hardware) |
| **arm64** | 64-bit ARM (Apple Silicon M1/M2, Raspberry Pi 4) |
| **armhf** | 32-bit ARM (Raspberry Pi 3 and older) |

> 💡 **Most users should choose `amd64`** unless you have a Mac with Apple Silicon (M1/M2/M3) or a Raspberry Pi.

---

## 🔐 Verifying Your Download (IMPORTANT!)

Always verify the integrity of your downloaded file to ensure it hasn't been tampered with.

### Step 1: Download the SHA256 checksum file
On the download page, each image has a corresponding **SHA256 checksum** listed next to it.

### Step 2: Verify on Windows (PowerShell)
```powershell
# Replace filename with your actual downloaded file name
Get-FileHash "kali-linux-2024.1-installer-amd64.iso" -Algorithm SHA256
```
Compare the output hash with the one listed on the official website.

### Step 3: Verify on macOS (Terminal)
```bash
shasum -a 256 kali-linux-2024.1-installer-amd64.iso
```

### Step 4: Verify on Linux (Terminal)
```bash
sha256sum kali-linux-2024.1-installer-amd64.iso
```

> ✅ If the hashes **match exactly** — your download is legitimate and uncorrupted.  
> ❌ If they **don't match** — delete the file and re-download from the official site.

---

## 🪞 Official Mirror Network

Kali Linux maintains official mirrors worldwide for faster downloads:

| Region | Mirror URL |
|--------|-----------|
| **Global (CDN)** | https://kali.download/base-images/ |
| **USA** | http://http.kali.org/ |
| **Europe** | https://mirror.kali.org/ |
| **Asia** | Various regional mirrors listed on kali.org |

> The official download page automatically selects the best mirror for your location.

---

## ⚠️ What to AVOID

| ❌ Avoid | Reason |
|---------|--------|
| Torrent sites other than kali.org | May contain malware |
| YouTube download links | Almost certainly fake/modified |
| Third-party download sites | Unverifiable integrity |
| "Custom" or "hacked" Kali builds | Security risk |
| GitHub repos claiming to host Kali ISOs | Not official |

> The **only legitimate torrent links** for Kali Linux are provided directly on **kali.org** itself.

---

## 📊 Recommended Downloads by Use Case

| Use Case | Recommended Download |
|---------|---------------------|
| Learning on Windows (VirtualBox) | VirtualBox Image (.ova) |
| Learning on Mac (VirtualBox) | VirtualBox Image (.ova) |
| Installing as main OS | Installer Image (amd64) |
| Portable USB boot | Live Image |
| Raspberry Pi | ARM Image (arm64 or armhf) |
| Mac with M1/M2/M3 | Apple Silicon ARM image or UTM |

---

*← [Back to README](../README.md) | [Download on Windows →](./download_on_windows.md) | [Download on Mac →](./download_on_mac.md)*
