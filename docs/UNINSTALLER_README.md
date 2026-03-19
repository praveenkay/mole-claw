# Uninstaller - Application Removal Tool

A CLI tool to help remove applications installed via NPM, curl, or similar installers. Provides safe removal with dry-run mode and handles common installation locations.

## Features

- **NPM Package Management**: List and uninstall globally installed NPM packages
- **Curl-Installed Applications**: Detect and remove files installed via curl-based installers
- **Safe Removal**: Dry-run mode to preview what would be removed
- **Common Locations**: Checks standard installation directories like `/usr/local/bin`, `~/.npm`, `~/.config`, etc.
- **Interactive Mode**: Easy-to-use interactive interface for uninstallation

## Installation

1. Save the `uninstaller.py` script to your desired location
2. Make it executable: `chmod +x uninstaller.py`
3. Optionally, move it to a directory in your PATH (e.g., `/usr/local/bin/`)

## Usage

### List Global NPM Packages
```bash
./uninstaller.py list
```

### Uninstall NPM Package
```bash
./uninstaller.py npm package-name
```

### Remove Curl-Installed Application
```bash
./uninstaller.py curl package-name
# or
./uninstaller.py curl https://example.com/install.sh
```

### Dry Run Mode
```bash
./uninstaller.py --dry-run npm package-name
```

### Interactive Mode
```bash
./uninstaller.py interactive
```

## How It Works

### For NPM Packages:
1. Lists globally installed packages using `npm list -g --depth=0 --json`
2. Finds associated files in npm prefix directories (`bin`, `lib/node_modules`)
3. Uninstalls using `npm uninstall -g package-name`

### For Curl-Installed Applications:
1. Searches common installation locations for files/directories matching the package name
2. Checks locations like:
   - `~/.npm`
   - `~/.config`
   - `~/Library/Application Support`
   - `/usr/local/bin`
   - `~/.local/bin`
   - And more...
3. Removes matching files and directories

## Safety Features

- **Dry-run Mode**: Use `--dry-run` to see what would be removed without actually removing anything
- **Precise Matching**: Attempts to match files specifically related to the target package
- **Confirmation**: Shows what will be removed before proceeding (except in dry-run mode)

## Common Installation Locations Checked

- `~/.npm` - NPM global packages and cache
- `~/.config` - Application configuration files
- `~/Library/Application Support` - macOS application support
- `~/Library/Preferences` - macOS preferences
- `~/Library/Caches` - macOS caches
- `/usr/local/bin` - Common user-installed binaries
- `/opt/homebrew/bin` - Homebrew binaries (Apple Silicon)
- `~/.local/bin` - User-local binaries (Linux)
- `~/bin` - User bin directory

## Examples

```bash
# See what NPM packages are installed globally
./uninstaller.py list

# Remove a specific NPM package
./uninstaller.py npm lodash

# Remove an application installed via curl (by name)
./uninstaller.py curl some-tool

# Remove an application installed via curl (by installer URL)
./uninstaller.py curl https://get.example.com/install.sh

# Preview what would be removed without actually removing
./uninstaller.py --dry-run npm lodash

# Use interactive mode to choose what to remove
./uninstaller.py interactive
```

## Requirements

- Python 3.6+
- npm (for NPM-related functionality)
- Standard Unix/Linux/macOS shell utilities (find, etc.)

## License

MIT License - feel free to modify and distribute as needed.