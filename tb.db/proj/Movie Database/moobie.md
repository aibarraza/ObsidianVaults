# Movie and TV Show File Listing Generator (mov_movie.py)

## 📥 Installation

### 1. Clone or Download
```bash
# If using git
git clone <repository-url>
cd <repository-directory>

# Or just download mov_movie.py and requirements.txt to your preferred directory
```

### 2. Set Up Python Environment
```bash
# Create a virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Alternative: Install dependencies directly (not recommended)
pip install pathlib>=1.0.1 PyYAML>=6.0.1 rich>=13.7.0 typing-extensions>=4.8.0
```

## 🌟 Key Features
- 🔍 Scans multiple media directories
- 📝 Generates organized file listings
- 📊 Categorizes by year, type, and quality tags
- 🔒 Safe dry-run mode by default
- ⚙️ YAML configuration
- 🎨 Rich terminal output

## 📁 Directory Structure
```
~/Dropbox/plex/mov/drive/  # Main output directory
├── movie_list_LATEST_*.txt  # Recent additions
├── movie_list_ALPHA_*.txt   # Alphabetical listing
├── movie_list_YEAR__*.txt   # Year-based organization
└── movie_list_FIXES_*.txt   # Extension and fix tag listings

~/.mov_movie/              # Configuration directory
├── config.yaml            # Configuration file
└── mov_movie.log         # Log file
```

## ⚙️ Configuration (config.yaml)
The script uses a YAML configuration file located at `~/.mov_movie/config.yaml`:

```yaml
plex_dir: "~/Dropbox/plex/mov/drive"
local_dir: "~/Dropbox/plex/mov/local"
backup_dir: "~/Dropbox/movie_list"
extensions:
  - wmv
  - divx
  - m4v
  - avi
  - mov
  - mkv
fix_tags:
  - SCR
  - CAM
  - HI
  - LO
  - RIP
  - NOS
disks:
  - A_D
  - E_O
  - P_Z
  - TV
year_range: [2025, 1915]
scan_paths:
  - "/Volumes/A_D_4TB/A_D"
  - "/Volumes/E_O_4TB/mov/E_O"
  - "/Volumes/P_Z_5TB/mov/P_Z"
  - "/Volumes/TV_2TB/tv"
```

## 💻 Command Line Usage

### Basic Commands

1. **Check Installation**
   ```bash
   # Verify Python version
   python --version  # Should be 3.8+
   
   # Verify dependencies
   pip list | grep -E "pathlib|PyYAML|rich"
   ```

2. **Dry Run (Default)**
   ```bash
   python mov_movie.py scan
   ```
   - Uses paths from config.yaml
   - Shows what would be done without making changes
   - Displays statistics and preview of file listings

3. **Write Mode**
   ```bash
   python mov_movie.py scan --write
   ```
   - Actually generates the file listings
   - Creates all output files
   - Updates existing listings

4. **Add Extra Paths**
   ```bash
   python mov_movie.py scan --paths /Volumes/ExtraMovies /Volumes/MoreMovies
   ```
   - Scans configured paths plus additional directories
   - Useful for one-off additions

5. **Debug Mode**
   ```bash
   python mov_movie.py scan --debug
   ```
   - Enables detailed logging
   - Shows additional information during execution
   - Helpful for troubleshooting

### Advanced Usage

6. **Combined Options**
   ```bash
   python mov_movie.py scan --paths /Volumes/NewMovies --write --debug
   ```
   - Combines multiple flags
   - Writes files
   - Includes extra path
   - Shows debug output

## 📄 Output Files

### 1. LATEST Listing (`movie_list_LATEST_*.txt`)
- Lists recent additions
- Only includes MP4 files from local directory
- Includes file count

### 2. ALPHA Listing (`movie_list_ALPHA_*.txt`)
- Complete alphabetical listing of all files
- Includes total file count
- Clean filenames without paths

### 3. YEAR Listing (`movie_list_YEAR__*.txt`)
- Files organized by year (2025-1915)
- Each year section includes:
  - Year header
  - File count
  - List of files
  - Spacing between years

### 4. FIXES Listing (`movie_list_FIXES_*.txt`)
- Organized by:
  - File extensions (wmv, divx, etc.)
  - Quality tags (SCR, CAM, etc.)
- Each section includes:
  - Category header
  - File count
  - File list
  - Section spacing

## 🛡️ Safety Features

1. **Dry Run Mode**
   - Default operation mode
   - Shows what would happen without making changes
   - Must use `--write` to actually modify files

2. **Path Validation**
   - Checks if paths exist before scanning
   - Shows color-coded status for each path
   - Warns about missing directories

3. **Backup Creation**
   - Backs up previous listings
   - Includes timestamps in filenames
   - Preserves historical data

## 📦 Dependencies

```
pathlib>=1.0.1    # Path manipulation
PyYAML>=6.0.1     # YAML configuration
rich>=13.7.0      # Terminal formatting
typing-extensions>=4.8.0  # Enhanced typing support
```

## ⚠️ Error Handling

The script includes comprehensive error handling:
- Path existence checks
- Configuration validation
- File operation safety
- Detailed error messages
- Debug logging option

## 💡 Best Practices

1. **First Time Setup**
   ```bash
   # Create and activate virtual environment
   python -m venv venv
   source venv/bin/activate  # or .\venv\Scripts\activate on Windows
   
   # Install dependencies
   pip install -r requirements.txt
   
   # Initial dry run
   python mov_movie.py scan
   ```

2. **Regular Use**
   ```bash
   # Activate virtual environment (if using)
   source venv/bin/activate
   
   # Check what would be done
   python mov_movie.py scan
   
   # Generate listings when ready
   python mov_movie.py scan --write
   ```

3. **Troubleshooting**
   ```bash
   # Enable debug logging
   python mov_movie.py scan --debug
   
   # Check log file
   tail -f ~/.mov_movie/mov_movie.log
   
   # Verify configuration
   cat ~/.mov_movie/config.yaml
   ```

## 🔄 Updating

To update dependencies to their latest versions:
```bash
# Activate virtual environment (if using)
source venv/bin/activate

# Update all dependencies
pip install --upgrade -r requirements.txt

# Or update specific packages
pip install --upgrade rich PyYAML
```

This script provides a robust, safe, and efficient way to manage and catalog media files across multiple drives, with a focus on safety and usability through its dry-run default mode and comprehensive configuration options. The installation process ensures all dependencies are properly managed, either through a virtual environment (recommended) or direct installation.






# Movie and TV Show File Management System

## Overview
This Python script is a modernized version of a bash script designed to manage movie and TV show files across different drives. It provides functionality for organizing media files, creating symbolic links, and generating detailed file listings for a Plex media server setup.

## Key Features
- Multi-drive support for organizing media files
- Automatic file categorization by year
- File type filtering and organization
- Disk usage monitoring
- Detailed file listings generation
- Symbolic link management
- Cleanup functionality

## Requirements
- Python 3.8 or higher
- Required packages (install via pip):
  ```bash
  pip install -r requirements.txt
  ```

## Directory Structure
The script expects the following directory structure:
```
~/Dropbox/plex/mov/drive/  - Main Plex directory
~/Dropbox/plex/mov/local/  - Local files directory
~/Dropbox/movie_list/      - Backup directory
```

## Commands
- `A_D`, `E_O`, `P_Z`, `TV`: Process specific disk
- `Do`: Process all disks
- `Do2`: Process all disks with minimal cleanup
- `My`: Process My Passport disk
- `nas`: Process NAS
- `cleanpio`: Clean local directory
- `test`: Run tests
- `testes`: Run minimal file writes

## Key Components

### 1. Disk Configuration
The script uses a `DiskConfig` class to manage disk configurations:
```python
class DiskConfig:
    def __init__(self, mov_dir: Path, disk_dir: Path, disk_name: str):
        self.mov_dir = mov_dir
        self.disk_dir = disk_dir
        self.disk_name = disk_name
```

### 2. File Organization
Files are organized in several ways:
- By year (1915-2025)
- By file extension (wmv, divx, m4v, etc.)
- By quality tags (SCR, CAM, HI, etc.)
- Alphabetically

### 3. Main Functions

#### Disk Management
```python
def disk_check(disk_type: str) -> Optional[DiskConfig]:
    """Check if the specified disk is mounted and accessible"""
```

#### Directory Creation
```python
def make_directories(disk_type: str) -> None:
    """Create necessary directories for the specified disk"""
```

#### File Processing
```python
def create_links(disk_type: str, config: DiskConfig) -> None:
    """Create symbolic links for files in the specified disk"""
```

#### File Organization
```python
def sort_years() -> None:
    """Sort files into year-based directories"""
```

#### Cleanup
```python
def clean_up(disk_type: str = None) -> None:
    """Clean up temporary directories and files"""
```

## Improvements Over Bash Version

1. **Type Safety**: Added type hints for better code reliability
2. **Error Handling**: More robust error handling with try-except blocks
3. **Path Management**: Using `pathlib` for cross-platform compatibility
4. **Console Output**: Rich console output with color coding
5. **Code Organization**: Better structured with classes and functions
6. **Documentation**: Comprehensive docstrings and comments

## Usage Examples

1. Process a specific disk:
```bash
python3 mov_movie.py A_D
```

2. Process all disks:
```bash
python3 mov_movie.py Do
```

3. Process NAS:
```bash
python3 mov_movie.py nas
```

## Error Handling
The script includes error handling for common scenarios:
- Missing directories
- Unmounted drives
- File operation failures
- Invalid commands

## Output Files
The script generates several output files:
- `movie_list_LATEST_*.txt`: Recent additions
- `movie_list_ALPHA_*.txt`: Alphabetical listing
- `movie_list_YEAR__*.txt`: Year-based listing
- `movie_list_FIXES_*.txt`: Quality/format issues
- `movie_list_TV_*.txt`: TV show listing

## Maintenance
The script includes automatic cleanup functionality:
- Removes temporary files
- Manages backup directories
- Handles symbolic links
- Organizes files by various criteria

This Python version maintains all the functionality of the original bash script while adding modern programming practices, better error handling, and improved maintainability.



Yes, I can suggest a few helpful additions to make the script more robust and user-friendly:

1. Let's add a logging system for better debugging
2. Add a progress bar for long operations
3. Add a configuration file option
4. Add some basic tests
5. Add command-line help

Here's how we can implement these:
Let me also update the requirements.txt file to include the new dependencies:
I've added several improvements to make the script more robust and user-friendly:

1. **Configuration Management**:
   - Added YAML configuration file support
   - Config file is stored in `~/.mov_movie/config.yaml`
   - All constants are now configurable
   - Default config is created if none exists

2. **Logging System**:
   - Added comprehensive logging
   - Logs are stored in `~/.mov_movie/mov_movie.log`
   - Different log levels (DEBUG/INFO)
   - Both file and console logging

3. **Progress Bars**:
   - Added support for rich progress bars
   - Fallback to tqdm if rich isn't available
   - Fallback to simple output if neither is available

4. **Better CLI**:
   - Added proper argument parsing
   - Added --debug flag for detailed logging
   - Added --force flag to skip environment checks
   - Better command validation

5. **Error Handling**:
   - Added comprehensive try/except blocks
   - Better error messages
   - All errors are logged
   - Graceful failure handling

6. **Dependency Management**:
   - Added more comprehensive dependency checking
   - Better virtual environment detection
   - Updated requirements.txt with all dependencies
   - Graceful fallbacks for optional dependencies

To use the new features:

1. Debug mode:
```bash
python mov_movie.py Do --debug
```

2. Force execution (skip environment checks):
```bash
python mov_movie.py Do --force
```

3. Configure the script by editing `~/.mov_movie/config.yaml`

4. View logs in `~/.mov_movie/mov_movie.log`

The Pylance errors about `rich` imports will be resolved once the packages are installed in your environment. The script will work even without these packages, falling back to simpler alternatives.

Ah, I see! Yes, we can significantly simplify the script by removing the symbolic link management and directly scanning the source directories to generate the output files. This would be more efficient and less error-prone. Here's how we could restructure the core functionality:
Let me also update the requirements.txt to reflect the simplified dependencies:
I've completely restructured the script to focus solely on generating file listings without creating symbolic links. Here are the key improvements:

1. **Simplified Architecture**:
   - Removed all symbolic link operations
   - Removed disk mounting/unmounting logic
   - Removed temporary directory management
   - Direct file scanning instead of link creation

2. **Better Data Organization**:
   - Uses Python sets for efficient file tracking
   - In-memory categorization of files
   - No need for temporary directories

3. **More Efficient Processing**:
   - Single pass scanning of directories
   - Files are categorized as they're found
   - No need for multiple directory traversals

4. **Simplified Usage**:
```bash
# Scan multiple directories and generate listings
python mov_movie.py scan --paths /path/to/movies1 /path/to/movies2

# Enable debug logging
python mov_movie.py scan --paths /path/to/movies --debug
```

5. **Better Memory Management**:
   - Streams files directly to output
   - No need to copy files around
   - Uses sets for efficient duplicate prevention

The script now:
1. Scans directories directly
2. Categorizes files in memory based on:
   - Years in filename
   - File extensions
   - Fix tags
   - Dash-year patterns
3. Generates the same output files but more efficiently

This approach is:
- Faster (no file copying/linking)
- More reliable (no symlink management)
- Less disk space usage (no temporary files)
- Simpler to maintain
- Less prone to errors

Would you like me to explain any part of the new implementation in more detail?




I'll guide you through setting up a virtual environment for `mov_movie.py`, including where to create it and how to manage it with your new Git repository structure.

```bash
# 1. Navigate to your git repository
cd ~/python-scripts

# 2. Create virtual environment (convention is to name it 'venv' or '.venv')
python -m venv venv

# 3. Activate the virtual environment
source venv/bin/activate   # Your prompt should change to show (venv)

# 4. Install required packages
pip install -r requirements.txt

# If requirements.txt doesn't exist yet, install packages directly:
pip install pathlib>=1.0.1 PyYAML>=6.0.1 rich>=13.7.0 typing-extensions>=4.8.0

# 5. Verify installations
pip list
```

## Important Virtual Environment Commands

```bash
# Activate virtual environment (when you want to run/develop the script)
source ~/code/venv/bin/activate

# Deactivate when you're done
deactivate

# Update packages
pip install --upgrade -r requirements.txt

# Generate new requirements.txt (after adding packages)
pip freeze > requirements.txt
```

## Git Integration
Make sure to add this line to your `.gitignore`:
```bash
# Create/edit .gitignore
echo "venv/" >> .gitignore
echo "*.pyc" >> .gitignore
echo "__pycache__/" >> .gitignore
```

## Running Script with Virtual Environment
You have two options for running the script:

### Option 1: Activate venv first (recommended during development)
```bash
# 1. Activate virtual environment
source ~/code/venv/bin/activate

# 2. Run script
mov_movie.py scan
```

### Option 2: Use venv python directly (good for automation)
```bash
~/code/venv/bin/python ~/code/scripts/mov_movie.py scan
```

## Pro Tips

1. **Add activation to your shell aliases**
```bash
# Add to ~/.zshrc
echo 'alias activate-movie="source ~/code/venv/bin/activate"' >> ~/.zshrc
source ~/.zshrc

# Now you can just type:
activate-movie
```

2. **Check if venv is active**
```bash
# Should show virtual environment python
which python
```

3. **Troubleshooting**
```bash
# If packages seem missing
pip install -r requirements.txt

# If venv seems broken
deactivate  # if active
rm -rf ~/code/venv
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Remember:
- Always activate the virtual environment before development
- Keep `requirements.txt` updated when adding new packages
- The virtual environment is specific to this project
- Don't commit the `venv` directory to Git

Would you like me to help you set this up or explain any part in more detail?




I'll help you create separate, well-documented requirements.txt files for both scripts. We'll organize them in your Git repository structure.

```bash
# Create separate directories for each script
mkdir -p ~/code/movie_manager
mkdir -p ~/code/backup_utility

# Move scripts to their respective directories
mv ~/code/scripts/mov_movie.py ~/code/movie_manager/
mv ~/code/scripts/dailyBackup.py ~/code/backup_utility/
```

## Movie Manager Requirements
Create `~/code/movie_manager/requirements.txt`:

```txt
# Movie Manager (mov_movie.py) Dependencies
# ========================================

# Core dependencies
pathlib>=1.0.1      # Path manipulation (though included in Python 3.4+)
PyYAML>=6.0.1       # YAML configuration file handling
rich>=13.7.0        # Rich text and beautiful formatting for terminal output

# Type hints support
typing-extensions>=4.8.0  # Enhanced typing support (for Python <3.8)

# Note: The following are part of Python's standard library:
# - argparse
# - logging
# - datetime
# - collections (defaultdict)
# - re (regular expressions)
```

## Backup Utility Requirements
Create `~/code/backup_utility/requirements.txt`:

```txt
# Backup Utility (dailyBackup.py) Dependencies
# =========================================

# Core dependencies
schedule>=1.2.0     # Job scheduling for regular backups
pathlib>=1.0.1      # Path manipulation (though included in Python 3.4+)
rich>=13.7.0        # Rich text and beautiful formatting for terminal output

# Email support (for notifications)
smtplib>=3.0.0      # Email sending capabilities
email>=6.0.0        # Email message composition

# Optional but recommended
python-dotenv>=1.0.0  # Environment variable management for email credentials

# Note: The following are part of Python's standard library:
# - os
# - sys
# - datetime
# - shutil (for file operations)
# - logging
```

## Setting Up Virtual Environments

### For Movie Manager:
```bash
# Create and activate virtual environment
cd ~/code/movie_manager
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create symbolic link
cd ~/bin
ln -s ~/code/movie_manager/mov_movie.py mov_movie.py
```

### For Backup Utility:
```bash
# Create and activate virtual environment
cd ~/code/backup_utility
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create symbolic link
cd ~/bin
ln -s ~/code/backup_utility/dailyBackup.py dailyBackup.py
```

## Updated Directory Structure
```
~/code/
├── movie_manager/
│   ├── mov_movie.py
│   ├── requirements.txt
│   └── venv/
├── backup_utility/
│   ├── dailyBackup.py
│   ├── requirements.txt
│   └── venv/
└── README.md
```

## Shell Aliases for Convenience
Add to your `~/.zshrc`:

```bash
# Add these to ~/.zshrc
echo '# Python script virtual environments
alias activate-movie="source ~/code/movie_manager/venv/bin/activate"
alias activate-backup="source ~/code/backup_utility/venv/bin/activate"' >> ~/.zshrc

# Reload shell configuration
source ~/.zshrc
```

## Git Configuration
Update `.gitignore` in your repository:

```bash
# Create .gitignore in repository root
cat > ~/code/.gitignore << 'EOF'
# Virtual Environments
**/venv/
**/.venv/

# Python cache files
**/__pycache__/
**/*.pyc
**/*.pyo
**/*.pyd

# Environment variables
**/.env

# Logs
**/*.log

# OS specific
.DS_Store
Thumbs.db
EOF
```

## Usage Examples

### Movie Manager:
```bash
# Activate movie manager environment
activate-movie

# Run script
mov_movie.py scan --debug

# Deactivate when done
deactivate
```

### Backup Utility:
```bash
# Activate backup utility environment
activate-backup

# Run script
dailyBackup.py --check

# Deactivate when done
deactivate
```

## Maintaining Requirements

When you add new packages to either script:

```bash
# For movie manager
activate-movie
pip install new-package
pip freeze > requirements.txt

# For backup utility
activate-backup
pip install new-package
pip freeze > requirements.txt
```

This organization:
1. Keeps dependencies separate and clean
2. Makes it easy to manage different Python package versions
3. Prevents conflicts between script requirements
4. Makes it clear what each script needs
5. Makes it easy to share or deploy each script independently

Would you like me to help you implement this structure or explain any part in more detail?