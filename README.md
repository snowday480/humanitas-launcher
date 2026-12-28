<div align="center">
  <img src="assets/logo.png" alt="HUMANITAS Launcher" width="96" height="96" />

  <h1>HUMANITAS Launcher</h1>

  <p><strong>Official cross-platform launcher for HUMANITAS by cobuilding — Minecraft NeoForge 1.21.1</strong></p>

  <p>
    <a href="https://github.com/snowday480/humanitas-launcher/releases/tag/v1.0.9">
      <img src="https://img.shields.io/badge/version-v1.0.9-f24a41?style=for-the-badge" alt="Version v1.0.9" />
    </a>
    <img src="https://img.shields.io/badge/Platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-1f2937?style=for-the-badge" alt="Windows macOS Linux" />
    <img src="https://img.shields.io/badge/Minecraft-NeoForge%201.21.1-f97316?style=for-the-badge" alt="Minecraft NeoForge 1.21.1" />
    <img src="https://img.shields.io/badge/Languages-EN%20%C2%B7%20RU%20%C2%B7%20UK%20%C2%B7%20SK-22c55e?style=for-the-badge" alt="Languages EN RU UK SK" />
    <a href="https://discord.cbworlds.online/">
      <img src="https://img.shields.io/badge/Discord-HUMANITAS-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord HUMANITAS" />
    </a>
  </p>
</div>

---

## ⬇️ Download v1.0.9

| Platform | File | Size |
|---|---|---|
| **Windows (10/11 x64)** | [`Humanitas-Launcher-1.0.9-setup.exe`](https://github.com/snowday480/humanitas-launcher/releases/download/v1.0.9/Humanitas-Launcher-1.0.9-setup.exe) | 4.22 MB |
| **macOS (Apple Silicon & Intel)** | [`Humanitas-Launcher-1.0.9-universal.dmg`](https://github.com/snowday480/humanitas-launcher/releases/download/v1.0.9/Humanitas-Launcher-1.0.9-universal.dmg) | 11.23 MB |
| **Linux (Universal AppImage)** | [`Humanitas-Launcher-1.0.9-x86_64.AppImage`](https://github.com/snowday480/humanitas-launcher/releases/download/v1.0.9/Humanitas-Launcher-1.0.9-x86_64.AppImage) | 80.74 MB |
| **Linux (Ubuntu / Debian / Mint)** | [`Humanitas-Launcher-1.0.9-amd64.deb`](https://github.com/snowday480/humanitas-launcher/releases/download/v1.0.9/Humanitas-Launcher-1.0.9-amd64.deb) | 6.10 MB |

> All releases and checksums: [Releases (latest)](https://github.com/snowday480/humanitas-launcher/releases/latest)

---

## 📸 Screenshots

<div align="center">
  <img src="assets/home.png" alt="HUMANITAS Launcher Home" width="100%" />
</div>

<br />

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/skins.png" alt="3D Skin Selector & Server Sync" width="100%" />
      <sub><strong>3D Skin Selector &amp; Server Sync</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/friends.png" alt="Friends List & Local Chat" width="100%" />
      <sub><strong>Friends List &amp; Local Chat with Photos, Replies &amp; Read Status</strong></sub>
    </td>
  </tr>
</table>

---

## ✨ Features

- **1-Click Setup** — automatic Java 21, NeoForge 1.21.1, and modpack installation & updates.
- **Discord Login** — pass-role verification and synced server nickname with no separate passwords.
- **3D Skin Selector** — interactive Classic (4px) / Slim (3px) preview, custom PNG upload & server sync.
- **Friends & Chat** — online presence, direct messages, image sharing, replies, typing indicator, read checkmarks, desktop notifications, and sound controls.
- **Optional Mods Toggle** — optional mods (e.g. Distant Horizons / Voxy / Roxy) managed safely from the launcher.
- **Screenshots Gallery** — browse, search, organize, and send screenshots straight to friends.
- **Discord Rich Presence** — displays your active game status and nickname in Discord.
- **4 Languages** — English, Русский, Українська, Slovenčina.
- **Lightweight Native Core** — built on Rust + Tauri v2 for fast startup and built-in updates.

---

## 🚀 Installation

### Windows (10 / 11 x64)
1. Download and run [`Humanitas-Launcher-1.0.9-setup.exe`](https://github.com/snowday480/humanitas-launcher/releases/download/v1.0.9/Humanitas-Launcher-1.0.9-setup.exe).
   - **SmartScreen:** if Windows shows *"Windows protected your PC"*, click **More info** → **Run anyway**.
   - **Windows 11 Smart App Control:** if an unsigned `.exe` is blocked without a *"Run anyway"* option, open **Windows Security → App & browser control → Smart App Control settings** and switch it to **Off**.
2. Sign in with Discord (requires the pass role on [Discord HUMANITAS](https://discord.cbworlds.online/)).
3. Click **Play** — Java 21, NeoForge 1.21.1, and the modpack install automatically.

### macOS (Apple Silicon M1–M4 & Intel)
1. Download and open [`Humanitas-Launcher-1.0.9-universal.dmg`](https://github.com/snowday480/humanitas-launcher/releases/download/v1.0.9/Humanitas-Launcher-1.0.9-universal.dmg).
2. Drag **Humanitas Launcher** into **Applications**.
3. Because the app does not yet have a paid Apple Developer signature, clear Gatekeeper quarantine once in **Terminal**:
   ```bash
   xattr -cr "/Applications/Humanitas Launcher.app"
   ```
4. Launch **Humanitas Launcher** from **Applications** and sign in with Discord.
   > **Note for macOS:** do not enable optional **Voxy / Roxy** mods on macOS due to OpenGL limitations.

### Linux (x64)
- **AppImage (universal):**
  ```bash
  chmod +x Humanitas-Launcher-1.0.9-x86_64.AppImage
  ./Humanitas-Launcher-1.0.9-x86_64.AppImage
  ```
- **Debian / Ubuntu / Linux Mint (`.deb`):**
  ```bash
  sudo apt install ./Humanitas-Launcher-1.0.9-amd64.deb
  ```

<details>
<summary>🇷🇺 Инструкция по установке (Русский)</summary>

- **Windows:** скачайте и запустите `Humanitas-Launcher-1.0.9-setup.exe`. Если сработает SmartScreen — нажмите **Подробнее → Выполнить в любом случае**. Если на Windows 11 блокирует *«Интеллектуальное управление приложениями»* (Smart App Control) — отключите его в **Безопасность Windows → Управление приложениями и браузером**.
- **macOS (M1–M4 и Intel):** откройте `Humanitas-Launcher-1.0.9-universal.dmg`, перетащите **Humanitas Launcher** в **Программы (Applications)** и выполните в Терминале:
  ```bash
  xattr -cr "/Applications/Humanitas Launcher.app"
  ```
  *(В дополнительных модах на macOS не включайте Voxy/Roxy из-за ограничений OpenGL.)*
- **Linux:** для AppImage выполните `chmod +x Humanitas-Launcher-1.0.9-x86_64.AppImage && ./Humanitas-Launcher-1.0.9-x86_64.AppImage`, для Ubuntu/Debian/Mint — `sudo apt install ./Humanitas-Launcher-1.0.9-amd64.deb`.

</details>

---

## 💻 System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 (64-bit) / macOS 11+ (Universal) / Linux x64 | Windows 10/11 (64-bit) / macOS 13+ / Linux x64 |
| **RAM** | 8 GB | 16 GB or higher |
| **Java** | Installed automatically (Java 21) | Installed automatically (Java 21) |

---

## 🔐 Checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `Humanitas-Launcher-1.0.9-setup.exe` | `857e5e538567767dee7401ba33b1eebd47fc1a93d70a0f8e9b4eda89ed390c19` |
| `Humanitas-Launcher-1.0.9-universal.dmg` | `2a712529cf740fa987c7ac1a1f6e4661ec95f965aca7b3d5c08c02b789fb9b7b` |
| `Humanitas-Launcher-1.0.9-x86_64.AppImage` | `f61247b85ff35c87e4023739faf59df7a4fabbf536d88d263c65fe97074ccce7` |
| `Humanitas-Launcher-1.0.9-amd64.deb` | `22febf16fe5ce134127df29c37e2036405f01693e324e6fcc6ea63b774510917` |

---

## 🌐 Server & Community

- **Server Address:** `cbworlds.online`
- **Discord:** [https://discord.cbworlds.online/](https://discord.cbworlds.online/)
