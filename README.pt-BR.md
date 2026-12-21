# 📦 AIO Runtime Installer

<div align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell 5.1+"/>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11"/>
  <img src="https://img.shields.io/badge/WinGet-DISM-10B981?style=for-the-badge" alt="WinGet & DISM"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License MIT"/>
</div>

<p align="center">
  <a href="README.md">🇺🇸 English</a> | <b>🇧🇷 Português</b>
</p>

---

> **Instalador automatizado de runtimes essenciais do Windows 10/11 via PowerShell, WinGet e DISM.** Escaneia o sistema antes de começar, ignora com precisão o que já está instalado e instala silenciosamente Visual C++ (2005–2026), .NET 6–10, DirectX, WebView2, Java, OpenAL, XNA, Vulkan e codecs de vídeo.

---

## 📸 Capturas de Tela

### Menu Interativo de Categorias & Varredura Inteligente
<p align="center">
  <img src="assets/cli-preview.png" alt="AIO Runtime Installer — Prévia do Menu Interativo" width="900"/>
</p>

---

## ✨ Funcionalidades

| Funcionalidade | Detalhes |
| :--- | :--- |
| **Varredura Precisa do Sistema** | Valida código de saída e ID exato no `winget list` além do estado de features DISM antes de listar pendências |
| **Menu Interativo por Teclado** | Navegação por setas, marcação com Espaço, selecionar tudo (`A`), limpar (`N`) e ordenação determinística |
| **Automação Silenciosa (`-Silent`)** | Perfeito para pós-formatação e provisionamento corporativo (`--silent` no WinGet e `/norestart` no DISM) |
| **Filtro de Categorias (`-SkipCategories`)** | Pula categorias específicas (ex.: `"Java Runtime","Vulkan Runtime"`) preservando aspas na elevação UAC |
| **12 Categorias de Runtimes** | Visual C++ (x86/x64 2005–2026), .NET Desktop e ASP.NET Core 6–10, .NET 3.5 (DISM), DirectX, WebView2, Java, OpenAL, XNA, Vulkan, HEVC/AV1 e Media Feature Pack |
| **Relatório Final & Log Detalhado** | Resumo colorido no terminal com alerta explícito em caso de falhas e log `.log` com timestamp |
| **Auto-Elevação (UAC)** | Solicita privilégios de Administrador automaticamente preservando todas as flags informadas |

---

## 🏗️ Arquitetura & Stack

- **PowerShell 5.1+ / 7+** — `Set-StrictMode -Version Latest` e interface de console 100% compatível com PowerShell nativo
- **WinGet (`winget`)** — Gerenciador oficial Microsoft + fonte `msstore` para codecs HEVC/AV1
- **DISM (`dism.exe`)** — Ativação nativa de `.NET Framework 3.5` e `Media Feature Pack`

```text
AIO-Runtime-Installer/
├── .gitignore
├── LICENSE
├── README.md
├── README.pt-BR.md
├── instalar-runtimes.ps1      # Scanner, menu interativo, instalador e relatório (v3.1.0)
└── assets/
    └── cli-preview.png        # Prévia visual da CLI
```

---

## 🚀 Instalação & Uso

```powershell
git clone https://github.com/gasiso/AIO-Runtime-Installer.git
cd AIO-Runtime-Installer
```

### Modo Interativo (Recomendado)

```powershell
powershell -ExecutionPolicy Bypass -File .\instalar-runtimes.ps1
```

### Automação Silenciosa & Flags Opcionais

```powershell
# Instala todos os runtimes ausentes sem interação
.\instalar-runtimes.ps1 -Silent

# Modo silencioso pulando categorias específicas
.\instalar-runtimes.ps1 -Silent -SkipCategories "Java Runtime","Vulkan Runtime"

# Caminho customizado para o arquivo de log
.\instalar-runtimes.ps1 -Silent -LogPath "C:\Logs\runtimes.log"
```

---

## 📄 Licença

Este projeto está sob a **Licença MIT** — consulte o arquivo [LICENSE](LICENSE) para detalhes.
