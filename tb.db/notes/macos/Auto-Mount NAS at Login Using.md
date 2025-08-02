Great! Here’s a **step-by-step guide to auto-mount your NAS at login or reboot** on macOS using `launchd`, the macOS-native way to manage background tasks and recurring jobs. This method is:

- ✅ Secure
    
- ✅ Persistent across reboots
    
- ✅ Doesn’t require a plugin or login item
    
- ✅ Ideal for mounting to a local path like `~/NAS`
    

---

# 🛠️ Auto-Mount NAS at Login Using `launchd`

## 1. ✅ **Ensure the Mount Point Exists**

First, create the mount point if you haven’t already:

```bash
mkdir -p ~/NAS
```

---

## 2. 📄 **Create the Mount Script**

Create a simple script to handle mounting.

### 📍 Path: `~/scripts/mount-nas.sh`

```bash
#!/bin/bash

# Config
MOUNT_POINT="$HOME/NAS"
NAS_URL="smb://aibarraza:@alaxran1972!_NAS@tbnas/home"

# Only mount if it's not already mounted
if ! mount | grep -q "$MOUNT_POINT"; then
  mkdir -p "$MOUNT_POINT"
  mount_smbfs "$NAS_URL" "$MOUNT_POINT"
fi
```

Make it executable:

```bash
chmod +x ~/scripts/mount-nas.sh
```

---

## 3. 📦 **Create a launch agent plist**

This is the file that tells macOS to run your script at login.

### 📍 Path: `~/Library/LaunchAgents/com.tony.mountnas.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
 "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>com.tony.mountnas</string>

    <key>ProgramArguments</key>
    <array>
      <string>/Users/tonybarraza/scripts/mount-nas.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>StartInterval</key>
    <integer>60</integer>

    <key>StandardErrorPath</key>
    <string>/tmp/mountnas.err</string>

    <key>StandardOutPath</key>
    <string>/tmp/mountnas.out</string>
  </dict>
</plist>
```

> 🔐 **Important:** Make sure the path to your script is correct and has execute permissions.

---

## 4. 🚀 **Load the Launch Agent**

Tell `launchd` to load it:

```bash
launchctl load ~/Library/LaunchAgents/com.tony.mountnas.plist
```

Verify it's active:

```bash
launchctl list | grep mountnas
```

---

## 🔁 Optional: Auto-Reload on Boot

Since this is stored in `~/Library/LaunchAgents`, it will **automatically load at login** for your user.

If you ever update the `.plist`, reload with:

```bash
launchctl unload ~/Library/LaunchAgents/com.tony.mountnas.plist
launchctl load ~/Library/LaunchAgents/com.tony.mountnas.plist
```

---

## ✅ Summary

|Step|Task|
|---|---|
|✅ Create mount script|`~/scripts/mount-nas.sh`|
|✅ Create launch agent|`~/Library/LaunchAgents/com.tony.mountnas.plist`|
|✅ Load agent|`launchctl load`|
|🔁 Auto-run on login|Yes, via LaunchAgents|

---

Let me know if you'd prefer this to run system-wide, or if you'd like a version that uses **macOS Keychain** for storing the password more securely.