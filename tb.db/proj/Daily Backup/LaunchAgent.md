# Setting up Daily Backups at 2:00 AM on macOS

There are two methods to schedule the backup script:

## 1. Using Cron (Traditional Method)

```bash
# Open crontab editor
crontab -e

# Add this line:
0 2 * * * source ~/.venv/dailyBackup_python/bin/activate && cd ~/bin && python3 dailyBackup.py --live --quiet
```

## 2. Using LaunchD (Recommended macOS Method)

### Step 1: Create the Launch Agent
Create this file: `~/Library/LaunchAgents/com.user.dailybackup.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.dailybackup</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>-c</string>
        <string>source ~/.venv/dailyBackup_python/bin/activate && cd ~/bin && python3 dailyBackup.py --live --quiet</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>2</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>~/Library/Logs/dailybackup.log</string>
    <key>StandardErrorPath</key>
    <string>~/Library/Logs/dailybackup.error.log</string>
</dict>
</plist>
```

### Step 2: Load the Launch Agent
```bash
launchctl load ~/Library/LaunchAgents/com.user.dailybackup.plist
```

## Why LaunchD is Preferred
- More reliable on macOS
- Will run missed jobs if computer was asleep
- Better logging capabilities
- Easier to manage and debug
- Native macOS solution
- Can be monitored through System Settings

## Logging Locations
- Standard output: `~/Library/Logs/dailybackup.log`
- Error output: `~/Library/Logs/dailybackup.error.log`