# How-To-Sync-Anything

The solution to my laptop <--> desktop synchronization issues. 

Now that i am writing the text inside of the readme i am noticing how the repo should be called "How-To-Sync-Anything" 😮‍💨 

The main purpose of this repo is:
1. Having a folder
2. Wanting to share it with another device
3. Using the tools and methods listed in this repo to share it with that device in a safe, stable, efficient way

# OS-Sync-Workflow

Cross-platform synchronization setup for **Linux** and **Windows** using open-source tools.

The tools i am mainly gonna talk about are **Syncthing** and **rclone** as they are easy, effective and free.

## Core Tools

| Tool | Purpose | Windows Install | Linux Install (Generic) |
| :--- | :--- | :--- | :--- |
| **Syncthing** | P2P Continuous Sync | `winget install SyncTrayzor.SyncTrayzor` | `sudo apt install syncthing` / `sudo pacman -S syncthing` |
| **rclone** | Cloud Storage Sync | `winget install Rclone.Rclone` | `sudo apt install rclone` / `sudo pacman -S rclone` |

## Quick Start

### 1. Linux Setup (All Distros)
Most modern Linux distributions (Arch, Ubuntu, Fedora, Debian) use `systemd`. To ensure your sync starts automatically when you log in, enable the user service:

```bash
# Enable and start the service for the current user
systemctl --user enable --now syncthing.service
```

### 2. Windows 
It is highly recommended to use SyncTrayzor. It provides a tray icon and handles the Syncthing binary in the background automatically.
After installing via winget or the installer, simply launch SyncTrayzor.
It will automatically open the Web UI inside the application window.

### 3. Accessing the Web Dashboard 🌐

If you are using SyncTrayzor on Windows, the UI is built right into the app window. But if you are on Linux or running the bare Syncthing background service, you control everything through your web browser. 

Once the service is running, open your favorite browser and go to:
👉 **[http://localhost:8384](http://localhost:8384)** (or `127.0.0.1:8384`)

*Note: On your very first visit, it might ask if you want to set up a username and password. If you are only accessing this on your own private home network, you can skip it. If you're on a laptop on public Wi-Fi, it's a good idea to set one up!*

### 4. Introducing the Devices (Pairing)

Right now, your laptop and desktop are both running Syncthing, but they are painfully unaware of each other's existence. Let's fix that.

1. Open the Web UI on **Device A** (e.g., your laptop).
2. Click **Add Remote Device** in the bottom right corner.
3. You'll need the **Device ID** from **Device B**. You can find this on Device B by clicking `Actions` -> `Show ID` in the top right. 
4. Paste that massive string of characters into Device A, give it a cute recognizable name (like "Big-Chungus-Desktop"), and hit save.
5. Within a minute or two, Device B will get a pop-up saying "Hey, [Device A] wants to connect." Accept it! 🤝

### 5. Adding the Folder (The whole point of this repo)

By default, Syncthing creates a "Default Folder" (usually `~/Sync`). You can use this, or you can add your own custom folders. 

1. Click **Add Folder**.
2. Give it a **Folder Label** (this is just the name you see in the UI).
3. Set the **Folder Path** to the actual directory you want to share (e.g., `C:\Users\Me\Documents\Important_Stuff` or `/home/me/projects`).
4. Go to the **Sharing** tab and check the box next to the device you just paired. 
5. Hit save. The other device will get a prompt asking where to save this new shared folder. Point it to the right spot, and watch the magic happen. ✨

---

## What about rclone? ☁️

If Syncthing is for keeping my laptop and desktop in sync (P2P), `rclone` is for when I need to throw that data up into the cloud (Google Drive, OneDrive, Nextcloud, AWS S3, you name it). It's essentially rsync for cloud storage.

### Setting it up

`rclone` doesn't have a background daemon or a fancy GUI by default; it's heavily CLI-based, which makes it perfect for scripting.

To get started, you just run:

```bash
rclone config
```

This will launch an interactive setup wizard. Just type `n` for a new remote, give it a name (like `gdrive`), and follow the prompts to authenticate with your cloud provider. 

### The Sync Command

Once configured, pushing your local folder to the cloud is a one-liner. 

**⚠️ WARNING:** `rclone sync` makes the destination exactly match the source. It *will* delete files on the destination if they aren't on the source. If you just want to copy things over without deleting anything, use `rclone copy` instead!

```bash
# rclone sync /path/to/local/folder remoteName:path/on/cloud
rclone sync ~/my-synced-folder gdrive:Backups/my-synced-folder --progress
```

*Pro-tip: Throw that command into a daily cronjob or a Windows Task Scheduler task and forget about it.*

---

## 🛑 Things I messed up so you don't have to

* **`.stignore` is your friend:** If you are syncing code repositories (like this one!), you probably do *not* want to sync your `node_modules`, `.venv`, or `.git` folders. Syncthing will choke on 100,000 tiny files. Go to the folder settings, click the "Ignore Patterns" tab, and add those heavy folders.
* **Sync Conflicts:** If you edit a file on your laptop while offline, and also edit it on your desktop, Syncthing won't know which one is the "right" one when they reconnect. It will save *both* files, appending `sync-conflict` to one of them. Keep an eye out for these. 
* **Battery Life:** Syncthing is pretty lightweight, but continuous file watching can keep your laptop awake. In the Syncthing settings on mobile/laptops, you can tell it to only sync on Wi-Fi or when plugged in.

# In the next commits:
1. Backups
2. How to automate rclone and syncthing on applications (very useful pull and push on cloud)
3. other stuff
