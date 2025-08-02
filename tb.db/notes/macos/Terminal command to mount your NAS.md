Absolutely! Here's the **equivalent one-liner terminal command** to mount your NAS directly, without needing a script:

```bash
mkdir -p ~/NAS && mount_smbfs "smb://aibarraza:@alaxran1972!_NAS@tbnas/home" ~/NAS && open ~/NAS
```

---

### 🔍 What This Does:

1. `mkdir -p ~/NAS` – creates the mount point if it doesn't exist.
    
2. `mount_smbfs ...` – mounts the NAS share using your credentials.
    
3. `open ~/NAS` – opens the mounted volume in Finder.
    

---

### 🔐 Note on Special Characters

Because your password (`@alaxran1972!_NAS`) contains special characters, it's already **URL-safe enough** for this shell command. But for safety in more complex cases, you can encode it like this:

```bash
python3 -c "import urllib.parse; print(urllib.parse.quote('@alaxran1972!_NAS'))"
```

That will output:

```
%40alaxran1972%21_NAS
```

And the updated command becomes:

```bash
mkdir -p ~/NAS && mount_smbfs "smb://aibarraza:%40alaxran1972%21_NAS@tbnas/home" ~/NAS && open ~/NAS
```

---

Would you like to turn that into an alias or a `launchd` job to auto-mount at login?