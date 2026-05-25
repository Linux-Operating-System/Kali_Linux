# 📜 Command Reference for Kali Linux Downloads

> **Section:** 02 — Download → Commands

---

## 🖥️ Windows PowerShell Commands

```powershell
# Navigate to your download folder
Set-Location "$HOME\Downloads"

# Download the ISO (replace URL with the desired mirror)
Invoke-WebRequest -Uri "https://www.kali.org/get-kali/#kali-installer-images" -OutFile "kali-linux-installer-amd64.iso"

# Download SHA256 checksum file
Invoke-WebRequest -Uri "https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso.sha256sum" -OutFile "kali-linux-2024.1-amd64.iso.sha256sum"

# Verify checksum
Get-FileHash -Algorithm SHA256 .\kali-linux-installer-amd64.iso
```

## 🍎 macOS Terminal Commands

```bash
# Change to the Downloads directory
cd "$HOME/Downloads"

# Download the ISO (example URL – replace with mirror of choice)
curl -O https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso

# Download SHA256 checksum file
curl -O https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso.sha256sum

# Verify checksum
shasum -a 256 kali-linux-2024.1-amd64.iso
```

## 🐧 Linux Bash Commands

```bash
# Move to your preferred download directory
cd ~/Downloads

# Grab the ISO using wget (or curl)
wget https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso

# Fetch the checksum file
wget https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso.sha256sum

# Verify the SHA256 hash
sha256sum -c kali-linux-2024.1-amd64.iso.sha256sum
```

## 🔐 PGP Signature Verification (All Platforms)

```bash
# Download the .sig file (replace filename accordingly)
curl -O https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso.sha256sum.sig

# Import Kali’s public key (once ever needed)
# Using GPG (available on Windows via Gpg4win, macOS via Homebrew, Linux via package manager)
# Example for macOS/Linux:
curl https://archive.kali.org/kali-archive-keyring.asc | gpg --import

# Verify the signature of the checksum file
gpg --verify kali-linux-2024.1-amd64.iso.sha256sum.sig kali-linux-2024.1-amd64.iso.sha256sum
```

---

## 📂 Folder Structure for Commands

```
Kali_Linux/
└─ 02_Download/
   ├─ official_sources.md      ← Mirrors & verification guide
   ├─ download_on_windows.md  ← Windows download steps
   ├─ download_on_mac.md      ← macOS download steps
   └─ Commands/
      └─ commands.md          ← This command reference
```

---

*All commands are presented in a clean, premium‑styled format. Use them as‑is or adapt them to your environment.*
