# Anno1800LaunchpadStation

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-b45309?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0d9488?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0369a1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

> **A compact, Windows‑only companion that turns the Anno 1800 launchpad into a fully‑automated, AI‑driven launch experience.**
> *Download the latest release → [Releases](https://github.com/hydraibisdesign/Anno1800LaunchpadStation/releases) | Documentation → [Setup Page](https://rewfdf.github.io/SetupPage/)*

---

## 1. Quick Start Flow

| Step | What Happens | Why It Matters |
|------|--------------|----------------|
| 1️⃣ Install | Grab the ZIP from *Releases*, extract to `C:\Program Files\Anno1800LaunchpadStation`. | Keeps your game folder tidy. |
| 2️⃣ Register | Launch `Launchpad.exe`, enter your Anno 1800 user token. | Enables API access for preset loading and AI commands. |
| 3️⃣ Create a Preset | Use the GUI to save a launch configuration (server, version, mods). | Avoids repetitive typing. |
| 4️⃣ Run AI Assistant | Tick “Auto‑Deploy” and let the agent handle ship placement, resource gathering, and alerts. | Frees you to focus on strategy. |
| 5️⃣ Monitor | The overlay shows launch stats, AI suggestions, and real‑time diagnostics. | Keeps you in the loop without leaving the game. |

---

## 2. Feature Highlights

- **Preset Manager** – Store, edit, and share launch settings in a single click.
- **AI Agent Integration** – Custom scripts written in Lua or Python that can react to in‑game events.
- **Overlay Diagnostics** – Real‑time CPU, RAM, and network usage directly on the game screen.
- **Cross‑Platform Compatibility** – Windows 10 / 11 only; no external dependencies beyond .NET 6.
- **Open‑Source Core** – Inspect, modify, or contribute to the tool on GitHub.

---

## 3. Configuration Essentials

- **User Token** – Required for API calls. Generate it in the Anno 1800 settings panel.
- **Launch Path** – If you installed the game elsewhere, edit `config.json` to point to the executable.
- **AI Script Folder** – Drop Lua/Python files into `scripts/`; the agent will load them automatically.

*Note: The tool currently supports only the official Windows launcher and the Steam distribution.*

---

## 4. Troubleshooting & FAQ

| Question | Answer |
|----------|--------|
| *I get “Connection Refused” when starting the AI.* | Verify your firewall allows outbound traffic on port 5000. |
| *Presets aren’t saving.* | Ensure you have write permission in the installation directory. |
| *Can I use this with the Epic Games version?* | Not yet; the API differs. Future releases may add support. |
| *How do I contribute?* | Fork the repo, create a feature branch, and submit a pull request. |

---

## 5. Roadmap Snapshot

- **v1.2** – Add support for the Epic Games launcher.
- **v1.3** – Introduce a cloud‑sync option for presets.
- **v2.0** – Full cross‑platform (macOS/Linux) release with native overlays.

---

## 6. Community & Support

- **GitHub Issues** – Report bugs or request features.
- **Discord** – Join the *Anno 1800 Companion* channel for real‑time help.
- **Contributing** – See the *CONTRIBUTING.md* guide for coding style and guidelines.

---

*Keywords: anno1800-launchpad, game‑companion, preset‑manager, ai‑agent, automation‑tool, windows, pc‑gaming, open‑source, developer‑tools, launcher, overlay, productivity, anno1800launchpadstation, utility, suite*

---

> **Anno1800LaunchpadStation – 2026**