# Mod.net
An open source mod manager for Payday 2

How to install:

#from installer

1- Download the latest build of the installer from the repository
2- Double click the installer

# From the Source Code

# Building from Source (Windows `.exe`)

Follow these steps to compile and package this application into a Windows executable (`.exe`) from the source code.

## Prerequisites

Before building the project, ensure you have the following installed on your machine:

* **[Node.js](https://nodejs.org)** (LTS version recommended, which includes `npm`)
* **[Git](https://git-scm.com)** *(optional, if cloning the repository via terminal)*

---

## Step-by-Step Build Instructions

### 1. Get the Source Code
Clone the repository using Git, or download the source code ZIP and extract it to a folder on your computer:

```bash
git clone https://github.com
cd YOUR-REPO-NAME
```

### 2. Install Dependencies
Open a terminal (Command Prompt, PowerShell, or Windows Terminal) inside the root project folder and install the required packages:

```bash
npm install
```

### 3. Build the Windows Executable
Run the Electron Builder script to compile the source code and package the `.exe`:

```bash
npx electron-builder --win
```
*(Note: Depending on the scripts configured in `package.json`, you can alternatively run `npm run build` or `npm run dist`.)*

### 4. Locate the Output File
Once the build finishes, navigate to the newly generated **`dist/`** (or **`release/`**) folder in the root directory. You will find your compiled Windows `.exe` installer and/or unpacked executable inside.

---

## Troubleshooting

* **Permission Errors during Build:** On Windows, `electron-builder` may require symbolic link permissions to extract certain tools. If the build fails with a symlink error, either **run your terminal as Administrator** or enable **Developer Mode** in Windows Settings (`Settings > System > For developers`).
* **Missing Build Scripts:** If `npm run build` only compiles frontend assets without generating an `.exe`, use `npx electron-builder --win` directly.
