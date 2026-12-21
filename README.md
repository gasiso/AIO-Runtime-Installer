# 📦 AIO Runtime Installer

<div align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell 5.1+"/>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11"/>
  <img src="https://img.shields.io/badge/WinGet-DISM-10B981?style=for-the-badge" alt="WinGet & DISM"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License MIT"/>
</div>

<p align="center">
  <b>🇺🇸 English</b> | <a href="README.pt-BR.md">🇧🇷 Português</a>
</p>

---

> **Automated PowerShell runtime installer for Windows 10/11 powered by WinGet and DISM.** Scans your system first, skips already-installed dependencies accurately, and silently installs Visual C++ (2005–2026), .NET 6–10, DirectX, WebView2, Java, OpenAL, XNA, Vulkan, and media codecs.

---

## 📸 Screenshots

### Interactive Category Selector & Smart System Scan
<p align="center">
  <img src="assets/cli-preview.png" alt="AIO Runtime Installer — Interactive Menu Preview" width="900"/>
</p>

---

## ✨ Features

| Feature | Details |
| :--- | :--- |
| **Verified System Scan** | Validates exact `winget list` exit codes and package IDs plus DISM feature states before presenting missing components |
| **Keyboard-Driven Interactive Menu** | Arrow-key navigation, Spacebar toggle, Select All (`A`), Clear All (`N`), and deterministic catalog ordering |
| **Full Silent Automation (`-Silent`)** | Ideal for fresh Windows builds, post-format scripts, and enterprise provisioning with `--silent` and `/norestart` |
| **Category Filtering (`-SkipCategories`)** | Safely skip specific categories (e.g. `"Java Runtime","Vulkan Runtime"`) with proper UAC argument quoting |
| **12 Curated Runtime Categories** | Visual C++ (x86/x64 2005–2026), .NET Desktop & ASP.NET Core 6–10, .NET 3.5 (DISM), DirectX, WebView2, Java, OpenAL, XNA, Vulkan, HEVC/AV1, and Media Feature Pack |
| **Structured Final Report & Logging** | Color-coded console summary with failure warnings and timestamped `.log` export |
| **Auto-Elevation (UAC)** | Automatically relaunches elevated while preserving all passed CLI flags |

---

## 🏗️ Architecture & Stack

- **PowerShell 5.1+ / 7+** — `Set-StrictMode -Version Latest`, pure ASCII/UTF-8 safe console UI
- **WinGet (`winget`)** — Official Microsoft package manager + Microsoft Store source for HEVC/AV1 codecs
- **DISM (`dism.exe`)** — Native Windows feature activation for `.NET Framework 3.5` and `Media Feature Pack`

```text
AIO-Runtime-Installer/
├── .gitignore
├── LICENSE
├── README.md
├── README.pt-BR.md
├── instalar-runtimes.ps1      # Main scanner, interactive TUI, installer & reporter (v3.1.0)
└── assets/
    └── cli-preview.png        # Terminal UI preview
```

---

## 🚀 Installation & Usage

```powershell
git clone https://github.com/gasiso/AIO-Runtime-Installer.git
cd AIO-Runtime-Installer
```

### Interactive Mode (Recommended)

```powershell
powershell -ExecutionPolicy Bypass -File .\instalar-runtimes.ps1
```

### Silent Automation & Optional Flags

```powershell
# Install every missing runtime silently
.\instalar-runtimes.ps1 -Silent

# Silent install skipping specific categories
.\instalar-runtimes.ps1 -Silent -SkipCategories "Java Runtime","Vulkan Runtime"

# Custom log file destination
.\instalar-runtimes.ps1 -Silent -LogPath "C:\Logs\runtimes.log"
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
