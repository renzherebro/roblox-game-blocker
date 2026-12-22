# 🎮 Roblox Game Blocker

**Take control of your Roblox experience.**

Roblox Game Blocker is a lightweight Windows application that automatically detects and blocks specific Roblox games using their **Place IDs**.

Simply add the games you want to block, leave the application running in the background, and let it do the rest. Whenever you join a blocked game, the application detects it through Roblox's log files and automatically closes Roblox.

You can continue playing every other Roblox game normally.

---

## ✨ Features

- **🚫 Game Blocking** — Block specific Roblox experiences using their Place IDs.
- **♾️ Unlimited Blocklist** — Add as many games as you want. Your blocklist starts empty.
- **🔍 Searchable Dashboard** — Easily find and manage blocked games through a clean, dark-themed interface.
- **📥 System Tray Support** — Minimize the application to the system tray and keep monitoring in the background.
- **🔐 Password Protection** — Require a password before adding or removing games, stopping monitoring, or exiting the application.
- **🚀 Automatic Startup** — Optionally launch the blocker whenever Windows starts.
- **🖥️ Desktop Shortcut** — Create a desktop shortcut for quick access.
- **📦 Standalone EXE** — Build a portable executable that doesn't require Python to be installed.

---

## ⚙️ How It Works

Roblox Game Blocker monitors Roblox's local log files to identify which experience you're joining.

Here's what happens:

1. You launch Roblox normally.
2. The application monitors Roblox's log files in the background.
3. When you join an experience, it checks the detected Place ID against your blocklist.
4. If the Place ID matches a blocked game, Roblox is automatically closed.
5. If the game isn't blocked, nothing happens.

**No Roblox modifications, browser extensions, or third-party executors are required.**

---

## 📸 Screenshots

<img width="717" height="547" alt="image" src="https://github.com/user-attachments/assets/bb07fefa-234d-4cc9-bc11-f56855693b40" />


<img width="717" height="543" alt="image" src="https://github.com/user-attachments/assets/606091d5-14b5-4d93-9889-183e9c870284" />

---

## 📥 Installation

### Option 1 — Download the EXE

1. Visit the [Releases](../../releases) page.
2. Download the latest `RobloxGameBlocker.exe`.
3. Run the application.
4. Create your password when prompted.
5. Start adding games to your blocklist.

Python is not required when using the prebuilt executable.

### Option 2 — Build From Source

**Requirements:**

- Windows 10/11
- Python 3
- Internet connection (for installing build dependencies)

**Steps:**

1. Clone or download this repository.
2. Extract the project into a folder, for example `C:\RGB`.
3. Double-click `Build_EXE.bat`.
4. Wait for the build process to complete.
5. Find your executable inside:

`dist\RobloxGameBlocker.exe`

---

## 🎯 How to Use

### 1. Set Up Your Password

Open Roblox Game Blocker for the first time and create a password with at least 4 characters.

Your password protects important application actions.

### 2. Add a Game to Your Blocklist

1. Open the dashboard.
2. Click **+ Add Game**.
3. Enter your password.
4. Enter the game's name.
5. Enter its Place ID.

**Where can I find a Place ID?**

Look at the Roblox game URL:

`https://www.roblox.com/games/123456/Game-Name`

The number after `/games/` is the Place ID.

For example:

- Game Name: Game Name
- Place ID: `123456`

### 3. Let It Run in the Background

Close the dashboard to minimize the application to the system tray.

Monitoring will continue even when the dashboard isn't open.

To access the dashboard again, click the tray icon or right-click it and select **Open Dashboard**.

### 4. Remove a Blocked Game

Open the dashboard, find the game in your blocklist, click **Remove**, and enter your password.

---

## ⚙️ Settings

The settings menu gives you control over the application's behaviour.

| Setting            | Description                                               |
| ------------------ | --------------------------------------------------------- |
| Monitoring         | Start or stop background game detection.                  |
| Start with Windows | Automatically launch the application when Windows starts. |
| Desktop Shortcut   | Create a shortcut for easier access.                      |
| Change Password    | Update your application password.                         |
| Exit               | Completely close the application.                         |

**Important:** Move the executable to its permanent location before enabling Windows startup or creating a desktop shortcut.

---

## ⚠️ Limitations & Known Behaviour

- **Best-effort detection:** Roblox may begin loading an experience before the application detects it and closes Roblox.
- **Task Manager:** The application cannot prevent someone from manually terminating it through Windows Task Manager.
- **Windows Security Warning:** Since the executable is not digitally signed, Windows may display an unknown publisher warning.
- **Place IDs:** Blocking is based on Place IDs, so make sure you enter the correct ID.
- **Background Monitoring:** The application must remain running for game detection to work.

---

## 🔒 Privacy & Security

- No Roblox account login is required.
- No Roblox account credentials are collected.
- Game detection uses local Roblox log files.
- The application is designed to run locally on your Windows PC.

---

## 🛠️ Built With

- Python 3
- Windows
- Roblox local log monitoring
- PyInstaller (EXE packaging)

---

## 📄 Disclaimer

Roblox Game Blocker is an independent, unofficial community project and is not affiliated with, endorsed by, or sponsored by Roblox Corporation.

Roblox is a trademark of Roblox Corporation.

---

## ⭐ Support the Project

If you find Roblox Game Blocker useful, consider giving the repository a **Star ⭐** on GitHub!

Bug reports, suggestions, and contributions are welcome.

**Made for a better Roblox experience.**
