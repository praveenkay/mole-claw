# Mole Claw 🐹

> Deep clean and optimize your development environment. A lightweight alternative to tools like CleanMyMac, AppCleaner, etc. focused on removing development cruft, NPM packages, and curl-installed utilities.

![Mole Claw Demo](https://via.placeholder.com/800x400/0066CC/FFFFFF?text=Mole+Claw+Demo)

## Features

- **NPM Package Management**: List and uninstall globally installed NPM packages
- **Curl-Installed Application Removal**: Detect and remove files installed via curl-based installers  
- **Development Environment Cleanup**: Clean node_modules, cache folders, build artifacts
- **Safety First**: Dry-run mode shows what would be removed without actually removing anything
- **Interactive Mode**: Easy-to-use interface for selecting what to clean
- **Cross-platform**: Works on macOS and Linux

## Installation

### Via GitHub CLI
```bash
gh repo clone Koprav/mole-claw
cd mole-claw
chmod +x bin/mole-claw
sudo ln -s $(pwd)/bin/mole-claw /usr/local/bin/mole-claw
```

### Manual Installation
```bash
# Clone the repository
git clone https://github.com/Koprav/mole-claw.git
cd mole-claw

# Make executable and add to PATH
chmod +x bin/mole-claw
echo 'export PATH="$(pwd)/bin:$PATH"' >> ~/.zshrc  # or ~/.bashrc
source ~/.zshrc
```

## Usage

### Basic Commands
```bash
# Show help
mole-claw --help

# List globally installed NPM packages
mole-claw npm list

# Uninstall an NPM package
mole-claw npm uninstall lodash

# Remove a curl-installed application
mole-claw curl remove some-tool

# Preview what would be removed (dry-run)
mole-claw --dry-run npm uninstall package-name

# Interactive mode
mole-claw interactive
```

### Development Cleanup
```bash
# Clean node_modules folders in projects
mole-claw cleanup node_modules

# Clean cache directories
mole-claw cleanup cache

# Clean build artifacts
mole-claw cleanup build
```

## Comparison with Other Tools

| Feature | Mole Claw | CleanMyMac | AppCleaner | DaisyDisk |
|---------|-----------|------------|------------|-----------|
| NPM Package Management | ✅ | ❌ | ❌ | ❌ |
| Curl-Installed App Removal | ✅ | ❌ | ❌ | ❌ |
| Development Cleanup | ✅ | Limited | ❌ | ❌ |
| Dry-run Mode | ✅ | ✅ | ✅ | ✅ |
| Interactive Mode | ✅ | ✅ | ✅ | ❌ |
| Free & Open Source | ✅ | ❌ | ✅ (Basic) | ❌ |
| Lightweight | ✅ | ❌ | ✅ | ❌ |

## Configuration

Mole Claw creates a configuration directory at `~/.config/mole-claw/` where you can customize:

- `locations.json`: Custom directories to scan
- `exclusions.json`: Files/directories to never touch
- `whitelist.json`: Protected items

## Safety Features

- **Path Validation**: Ensures we don't touch system-critical directories
- **Conservative Defaults**: Only touches known development/productivity locations
- **Explicit Confirmation**: Higher-risk actions require confirmation
- **Dry-run First**: Always preview changes before applying
- **Logging**: All operations logged to `~/.config/mole-claw/operations.log`

## Development

### Building from Source
```bash
# No build step needed - it's a Python script
python3 -m pip install -r requirements.txt  # if any dependencies added
```

### Running Tests
```bash
python3 -m pytest tests/
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Inspired by [tw93/Mole](https://github.com/tw93/Mole)
- Built with ❤️ using Python
- Thanks to all open source maintainers who make cleanup tools possible

---

*Mole Claw: Because your development environment deserves a fresh start too.*