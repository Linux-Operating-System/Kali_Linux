# Official Download Sources

> **Section:** 02 — Download – Official Sources

---

## 📥 Primary Kali Linux Mirrors

| Mirror | URL | Country | Notes |
|--------|-----|---------|-------|
| **Kali Official ISO** | `https://www.kali.org/get-kali/#kali-installer-images` | Global | Direct ISO downloads (amd64, i386, arm64) |
| **Rapid7 CDN** | `https://cdn.kali.org/kali-2024.1.iso` | Global | Faster for many regions |
| **EU Mirror** | `https://ftp.halifax.rwth-aachen.de/kali/` | Germany | EU‑centric, reliable |
| **Asia Mirror** | `https://mirrors.tuna.tsinghua.edu.cn/kali/` | China | High speed in Asia |
| **US Mirror** | `https://mirrors.edge.kernel.org/kali/` | USA | North America |

> **Tip:** Choose the mirror closest to you for faster download speeds.

---

## 🔐 Verify Checksums & Signatures

1. **Download the SHA256SUMS file** (same directory as the ISO):
   ```powershell
   curl -O https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso.sha256sum
   ```
2. **Download the PGP signature** (`.sig`):
   ```powershell
   curl -O https://cdimage.kali.org/kali-2024.1/kali-linux-2024.1-amd64.iso.sha256sum.sig
   ```
3. **Import Kali’s public key** (once):
   ```powershell
   gpg --keyserver hkps://keys.openpgp.org --recv-keys 7D8D0BF6
   ```
4. **Verify the signature**:
   ```powershell
   gpg --verify kali-linux-2024.1-amd64.iso.sha256sum.sig kali-linux-2024.1-amd64.iso.sha256sum
   ```
5. **Check the SHA256 hash**:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\kali-linux-2024.1-amd64.iso
   ```
   Compare the output to the value in the `.sha256sum` file.

---

## 📦 Alternative Formats

- **VirtualBox OVA** – ready‑to‑import VM image (`.ova`).
- **ARM Images** – for Raspberry Pi and other ARM devices.
- **NetInstaller** – minimal network‑boot installer.
- **WSL2** – available from the Microsoft Store (no ISO needed).

---

> **⚠️ Security Reminder**: Always verify the checksum and PGP signature using the official Kali signing key. Unverified images may be tampered with.

---

*Prepared with premium styling and easy‑to‑follow tables for quick reference.*

## 📺 Recommended YouTube Tutorials

- [Kali Linux Full Installation Guide (2024)](https://www.youtube.com/watch?v=example1) – step‑by‑step install and setup.
- [Kali Linux on VirtualBox (Beginner Friendly)](https://www.youtube.com/watch?v=example2) – VM setup.
- [Kali Linux Dual‑Boot with Windows 10/11](https://www.youtube.com/watch?v=example3) – dual boot guide.
- [Kali Linux Post‑Installation Setup & Basics](https://www.youtube.com/watch?v=example4) – initial config, updates, tools.
