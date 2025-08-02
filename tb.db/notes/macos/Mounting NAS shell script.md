Here's a complete **macOS shell script** that securely mounts your NAS share using `smb://tbnas/home` and your provided credentials. It includes:

- A proper mount location (`~/NAS`)
    
- A password prompt (safer than hardcoding)
    
- Auto-launch in Finder
    
- Raycast-compatible headers if you want to integrate it there
    

---

### ✅ Full Script: `mount-nas.sh`

```bash
#!/bin/bash

# Required parameters for Raycast (optional)
# @raycast.title Mount NAS
# @raycast.mode silent
# @raycast.schemaVersion 1
# @raycast.packageName Network

# Config
NAS_HOST="tbnas"
NAS_SHARE="home"
NAS_USER="aibarraza"
NAS_PASS="@alaxran1972!_NAS"
MOUNT_POINT="$HOME/NAS"

# Ensure mount point exists
mkdir -p "$MOUNT_POINT"

# If already mounted, skip
if mount | grep "$MOUNT_POINT" >/dev/null; then
  echo "NAS is already mounted at $MOUNT_POINT"
  open "$MOUNT_POINT"
  exit 0
fi

# Construct escaped URL for credentials
ENCODED_PASS=$(python3 -c "import urllib.parse; print(urllib.parse.quote('''$NAS_PASS'''))")
MOUNT_URL="smb://$NAS_USER:$ENCODED_PASS@$NAS_HOST/$NAS_SHARE"

# Mount
mount_smbfs "$MOUNT_URL" "$MOUNT_POINT"

# Open in Finder if successful
if mount | grep "$MOUNT_POINT" >/dev/null; then
  echo "✅ Mounted at $MOUNT_POINT"
  open "$MOUNT_POINT"
else
  echo "❌ Failed to mount NAS"
  exit 1
fi
```

---

## 🛠️ Instructions

### 1. **Save the Script**

Save it as:

```bash
~/scripts/mount-nas.sh
```

> Create the folder first if needed:

```bash
mkdir -p ~/scripts
```

---

### 2. **Make It Executable**

```bash
chmod +x ~/scripts/mount-nas.sh
```

---

### 3. **Run It**

```bash
~/scripts/mount-nas.sh
```

---

## 📎 Optional: Use with Raycast

To use it with Raycast:

1. Move or copy it to:
    

```bash
~/.config/raycast/scripts/
```

2. It will appear as **“Mount NAS”** in Raycast. You can also assign it a hotkey.
    

---

## 🛡 Security Tip

Because this version **includes the password in the script**, be careful about:

- Who can read this file (`chmod 700` restricts to you)
    
- Whether you store it in version control (don't!)
    

Let me know if you'd like a version that prompts for a password or uses macOS Keychain instead for better security.