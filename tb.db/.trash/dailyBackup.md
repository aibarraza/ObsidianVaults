# Setting Up the Daily Backup Cron Job on macOS

## Step 1: Save and Configure the Script

1. **Save the script** to a file (e.g., `~/scripts/daily_backup.sh`):
    
    ```bash
    mkdir -p ~/scripts
    # Copy the script content to ~/scripts/daily_backup.sh
    ```
    
2. **Edit the configuration** at the top of the script:
    
    - Change `SOURCE_DIR` to your folder you want to backup
    - Change `BACKUP_BASE_DIR` to where you want backups stored
    - Set `USE_EXCLUDE_LIST=true` to use custom excludes, or `false` for minimal excludes
    - Adjust `RETENTION_DAYS` if you want different retention (default is 30 days)
3. **Make the script executable**:
    
    ```bash
    chmod +x ~/scripts/daily_backup.sh
    ```
    
4. **Test the script manually**:
    
    ```bash
    ~/scripts/daily_backup.sh
    ```
    
    **The first run** will create an exclude list template at `~/.backup_exclude` with common excludes already added. You can customize it:
    
    ```bash
    # Edit the exclude list
    nano ~/.backup_exclude
    ```
    
    Example exclude list content:
    
    ```
    # Don't backup these items
    .git/
    node_modules/
    *.log
    temp/
    cache/
    Downloads/
    .Trash/
    __pycache__/
    build/
    dist/
    *.tmp
    ```
    

## Step 2: Set Up the Cron Job

1. **Open crontab editor**:
    
    ```bash
    crontab -e
    ```
    
2. **Add this line** to run the backup daily at 2:00 AM:
    
    ```
    0 2 * * * /Users/$(whoami)/scripts/daily_backup.sh >/dev/null 2>&1
    ```
    
    Or to run at a different time, use these examples:
    
    - `0 1 * * *` - 1:00 AM daily
    - `30 23 * * *` - 11:30 PM daily
    - `0 12 * * 0` - Noon every Sunday only
3. **Save and exit** the crontab editor
    

## Step 3: Grant Permissions (macOS Security)

macOS requires special permissions for cron jobs:

1. **Go to System Preferences → Security & Privacy → Privacy → Full Disk Access**
2. **Click the lock** to make changes
3. **Add** `/usr/sbin/cron` to the list
4. **Also add your Terminal app** (Terminal.app or iTerm2) if testing

## Alternative: Using launchd (Recommended for macOS)

Instead of cron, macOS prefers launchd. Create this file:

**~/Library/LaunchAgents/com.user.dailybackup.plist**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.dailybackup</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/YOUR_USERNAME/scripts/daily_backup.sh</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>2</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/tmp/dailybackup.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/dailybackup.error</string>
</dict>
</plist>
```

Then load it:

```bash
launchctl load ~/Library/LaunchAgents/com.user.dailybackup.plist
```

## Features of This Backup Script

- **Exclude list filtering**: Exclude unwanted files/folders while backing up everything else
- **Smart naming**: Uses your requested format (YY.MM.DD.HH.MM.SS)
- **Automatic cleanup**: Deletes backups older than 30 days
- **Logging**: Creates a backup.log file to track all operations
- **Error handling**: Checks for source directory and reports failures
- **Efficient copying**: Uses rsync to only copy changed files
- **macOS optimized**: Always excludes .DS_Store, .Spotlight-V100, .Trashes
- **Size reporting**: Logs the size of each backup
- **Flexible**: Can use custom excludes or just basic system file filtering

## Using the Exclude List Feature

1. **Set `USE_EXCLUDE_LIST=true`** in the script configuration (default)
2. **Run the script once** to create the template exclude list file
3. **Edit `~/.backup_exclude`** to specify what NOT to backup:
    
    ```bash
    nano ~/.backup_exclude
    ```
    
4. **Add patterns for items to exclude**, for example:
    
    ```
    # Version control.git/.svn/# Dependencies and build artifactsnode_modules/__pycache__/build/dist/target/# Temporary and cache files*.log*.tmptemp/cache/.cache/# Large downloads folderDownloads/# Trash.Trash/# OS specificThumbs.dbdesktop.ini# Application specific*.photoslibrary/
    ```
    

## Exclude List Tips

- **Folders**: End with `/` (e.g., `temp/`)
- **Files**: Exact name (e.g., `config.tmp`) or pattern (e.g., `*.log`)
- **Wildcards**: Use `*` for patterns (e.g., `*.tmp`, `backup_*`)
- **Relative paths**: All paths relative to SOURCE_DIR
- **Comments**: Use `#` at the start of lines
- **Always excluded**: .DS_Store, *.tmp, .Spotlight-V100, .Trashes (built-in)

## Why Exclude Lists Are Better

- **Automatic coverage**: New files are backed up by default
- **Easier maintenance**: Just list what you don't want
- **Safer**: Won't accidentally miss important new files
- **More intuitive**: Most people think "backup everything except..."

## Monitoring Your Backups

Check the log file to see backup status:

```bash
tail -20 ~/Backups/backup.log
```

List your current backups:

```bash
ls -la ~/Backups/
```