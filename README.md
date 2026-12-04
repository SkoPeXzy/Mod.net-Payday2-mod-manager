# Payday 2 Mod Manager

A feature-packed desktop application for installing, customizing, and managing PAYDAY 2 mods with a fast, modern workflow. Inspired by CloodDev's PD2MM, this mod manager takes core mod-handling concepts to the next level with full ModWorkshop integration, UI themes, and built-in game tools.

---

## Features

### What Makes This Manager Stand Out
* **Full ModWorkshop Browser Integration:** Browse, search, and download mods directly inside the app without ever needing to open a web browser.
* **Theme Changer:** Customize the look and feel of the mod manager with built-in themes to match your style.
* **Heist & Character Showcase:** Browse a full visual showcase of all PAYDAY 2 heists and playable characters directly within the interface.
* **Save Game Editor:** Modify and tweak your PAYDAY 2 save files *(Note: Currently untested / experimental—always back up your save files before using!)*.
* **And much more!**

### Core Mod Management
* **One-Click Mod Installs:** Download and install mods straight from ModWorkshop URLs or the integrated browser.
* **Full Mod Format Support:** Works seamlessly with BLT/BeardLib mods and `mod_overrides`.
* **Non-Destructive Toggling:** Enable or disable mods anytime without deleting their files from your disk.
* **Quick Organization:** Update, uninstall, or jump straight to a mod's folder in File Explorer with a single click.
* **Direct Game Launch:** Launch PAYDAY 2 right from the mod manager.

---

## Building from Source (Windows `.exe`)

Follow these steps to compile and package the application into a Windows executable (`.exe`) from the source code.

### Prerequisites
* **[Node.js](https://nodejs.org)** (`>= 23` recommended, which includes `npm`)
* **[Git](https://git-scm.com)** *(optional, if cloning the repository via terminal)*
* **[7-Zip](https://7-zip.org)** or **WinRAR** *(recommended on Windows for smooth mod archive extraction)*

### Step-by-Step Build Instructions

1. **Get the Source Code**
   Clone this repository using Git, or download the source code ZIP and extract it to a folder on your computer:
   ```bash
   git clone https://github.com
   cd YOUR-REPO-NAME
   ```

2. **Install Dependencies**
   Open a terminal (Command Prompt, PowerShell, or Windows Terminal) inside the root project folder and run:
   ```bash
   npm install
   ```

3. **Build the Windows Executable**
   Run the compile script to build the project and generate the Windows `.exe` installer:
   ```bash
   npm run compile
   ```
   *(Tip: If you just want to run the app in development mode without building an `.exe`, run `npm run start` instead.)*

4. **Locate the Output File**
   Once the build finishes, open the newly generated **`dist/`** folder in the root directory to find your compiled `.exe` file.

---

## Troubleshooting

* **Permission Errors during Build:** On Windows, `electron-builder` may require symbolic link permissions. If `npm run compile` fails with a symlink error, **run your terminal as Administrator** or enable **Developer Mode** in Windows Settings (`Settings > System > For developers`).
* **No Mods Appear After Selecting Folder:** Make sure you select your root `PAYDAY 2` installation folder (where `payday2_win32_release.exe` is located), not the `mods` subfolder.

---

## Inspiration & Credits

* **Inspiration:** Inspired by **[CloodDev (cloodowy)](https://github.com)** and **[PD2MM](https://github.com)**, which sparked the idea for this project and provided inspiration for some of the core mod management features.
* **Template:** Built using [cawa-93/vite-electron-builder](https://github.com).

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.
