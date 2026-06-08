# 🦆 DuckyGen - USB Rubber Ducky Payload Generator

**Professional HID Payload Generator for Red Team Operations**

Built by **Vinnias Mbuthia (TechGlobal)** — Kenya Government Cybersecurity Division

Portfolio: [https://vinnius-portfolio-4bcd.vercel.app/](https://vinnius-portfolio-4bcd.vercel.app/)

---

## 🎯 Features

| Payload Type | Target OS |
|-------------|-----------|
| Reverse Shell (PowerShell) | Windows 10/11 |
| Keylogger (PowerShell) | Windows 10/11 |
| WiFi Password Stealer | Windows 10/11 |
| Reverse Shell (Bash) | Linux (Ubuntu/Debian/Parrot/Kali) |
| Reverse Shell (Python) | macOS |
| Download & Execute | Cross-Platform |
| Custom Payload Builder | All |

**Export Formats:**
- Rubber Ducky Script (.txt)
- Arduino/Malduino (.ino)

---

## 🚀 Quick Start

### Requirements
- .NET 8.0 SDK

### Install .NET
```bash
wget https://dot.net/v1/dotnet-install.sh -O /tmp/dotnet-install.sh
chmod +x /tmp/dotnet-install.sh
/tmp/dotnet-install.sh --channel 8.0
echo 'export PATH=$HOME/.dotnet:$PATH' >> ~/.bashrc
source ~/.bashrc

Build & Run
cd DuckyGen
dotnet run

📂 Generated Payloads
All payloads are saved to the generated_payloads/ folder:

generated_payloads/
├── windows_reverse_shell.txt
├── windows_keylogger.txt
├── wifi_stealer.txt
├── linux_reverse_shell.txt
├── macos_reverse_shell.txt
├── download_execute.txt
├── custom_payload.txt
└── malduino.ino

⚠️ Disclaimer
FOR AUTHORIZED PENETRATION TESTING ONLY.

This tool is designed for:

Government red team operations

Authorized security assessments

Educational purposes

👤 Author
Vinnias Mbuthia
Developer | Programmer | Cybersecurity Expert
Portfolio: https://vinnius-portfolio-4bcd.vercel.app/

📄 License
Government of Kenya — Cybersecurity Division
Built with ❤️ in Kenya 🇰🇪
