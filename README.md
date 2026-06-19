<div align="center">
  
# 🛡️ ZX Vault
### Military-Grade, Zero-Knowledge Password & Document Manager

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/Python-3.10+-yellow.svg?style=for-the-badge&logo=python)](https://www.python.org/)
[![Flask Framework](https://img.shields.io/badge/Framework-Flask-green.svg?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com/)
[![Encryption](https://img.shields.io/badge/Encryption-AES--256--GCM-red.svg?style=for-the-badge&logo=lock)](https://en.wikipedia.org/wiki/Galois/Counter_Mode)

> **True Zero-Knowledge Architecture.** Even if the server is completely compromised, your data remains mathematically unreadable.

<img src="https://img.shields.io/badge/100%25-End--to--End_Encrypted-success?style=flat-square" alt="E2EE">
<img src="https://img.shields.io/badge/UI-Glassmorphism-purple?style=flat-square" alt="UI">
<img src="https://img.shields.io/badge/Protection-Anti--Screen_Capture-black?style=flat-square" alt="Anti-Capture">

---
</div>

## 📖 Table of Contents
- [About ZX Vault](#-about-zx-vault)
- [Uncompromising Security](#-uncompromising-security)
- [Core Features](#-core-features)
- [Installation & Deployment](#-installation--deployment)
- [System Architecture](#-system-architecture)
- [Critical Warning](#-critical-warning)

---

## ⚡ About ZX Vault

ZX Vault is a premium, motion-based secure repository designed for the absolute privacy of passwords, banking details, and highly sensitive documents. Built entirely in Python using the Flask framework, it features an intensely strict security model, proprietary UI anti-capture mechanisms, and an exhaustive 4-phase login sequence.

## 🔒 Uncompromising Security

| Security Layer | Description |
| --- | --- |
| **Zero-Knowledge (E2EE)** | Data is encrypted/decrypted strictly within the browser via the Web Crypto API. The server only ever stores meaningless ciphertext blobs and initialization vectors. |
| **PBKDF2 Key Derivation** | Cryptographic keys are derived locally using 100,000 iterations of SHA-256 before generating the AES-256-GCM master key. |
| **Anti-Screen Capture** | Proprietary `visibilitychange` listeners and clipboard event hooks aggressively blackout the viewport if screen sharing or window switching is detected. |
| **4-Phase Authentication** | 1. Timed Password Entry<br>2. 5x5 Pattern Lock<br>3. Word Puzzle Arrangement<br>4. Photo Coordinate Confirmation |

## ✨ Core Features

* **Dynamic Bank Vault:** Manage infinite bank accounts and securely decrypt PDF/Excel statements directly in the browser's memory—without writing decrypted files to your local hard drive.
* **Ephemeral Sharing Service:** Spin up temporary, self-destructing links (valid for 1 to 24 hours) via an independent internal sharing port to securely transmit credentials to trusted parties.
* **Premium User Interface:** A highly optimized aesthetic featuring dynamic glassmorphism, responsive dark mode, staggered entry animations, and a cursor-reactive interactive backdrop.

---

## 🚀 Installation & Deployment

ZX Vault natively supports Windows, Linux, and Docker orchestration out of the box.

### 🐳 Option 1: Docker Compose (Recommended)
Deploy the full multi-port stack instantaneously in an isolated container.
```bash
git clone https://github.com/yourusername/zx-vault.git
cd zx-vault
docker-compose up -d
```

### 🐧 Option 2: Native Linux / macOS
An automated setup script is provided to handle virtual environments and dependencies.
```bash
git clone https://github.com/yourusername/zx-vault.git
cd zx-vault
chmod +x start.sh
./start.sh
```

### 🪟 Option 3: Native Windows
A batch script automates execution on Windows systems.
```cmd
git clone https://github.com/yourusername/zx-vault.git
cd zx-vault
start.bat
```

---

## 🏗️ System Architecture

ZX Vault operates as an ecosystem of three distinct services running from a single integrated stack.

```mermaid
graph TD;
    User-->|Access Vault| A(Port 5000: Main App);
    User-->|Share Link| B(Port 8040: Sharing Portal);
    Admin-->|Factory Reset| C(Port 3650: Reset Backend);
    A-->|Encrypted Data| DB[(SQLite Database)];
    B-->|Read Ciphertext| DB;
    C-->|Wipe| DB;
```

* **`Port 5000` (Main Vault):** The primary encryption engine, dashboard UI, and central database interface.
* **`Port 8040` (Sharing Portal):** An ephemeral, read-only interface dedicated solely to rendering time-limited, self-destructing credential links.
* **`Port 3650` (Reset Service):** A highly restricted, independent backend port. Accessing this executes a complete factory wipe of the database.

---

## ⚠️ Critical Warning

> [!CAUTION]
> **There is absolutely no password recovery mechanism.** 
> Because ZX Vault operates on strict mathematical zero-knowledge encryption, the server possesses no keys. If you lose your master password, your 5x5 pattern, your puzzle sequence, or your photo click map, your vault ciphertext is permanently irrecoverable.

---
<div align="center">
  <p>Built with uncompromising security and stunning design.</p>
  <p>Licensed under the <b>MIT License</b>.</p>
</div>
