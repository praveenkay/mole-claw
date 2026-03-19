#!/usr/bin/env python3
"""
Uninstaller - A CLI tool to help remove applications installed via NPM, curl, or similar installers.
Provides safe removal with dry-run mode and handles common installation locations.
"""

import os
import sys
import subprocess
import shutil
import json
import argparse
from pathlib import Path
from typing import List, Set, Optional
import re

class Uninstaller:
    def __init__(self, dry_run: bool = False):
        self.dry_run = dry_run
        self.home = Path.home()
        self.common_locations = [
            self.home / ".npm",
            self.home / ".config",
            self.home / "Library" / "Application Support",
            self.home / "Library" / "Preferences",
            self.home / "Library" / "Caches",
            Path("/usr/local/bin"),
            Path("/opt/homebrew/bin"),
            self.home / ".local" / "bin",
            self.home / "bin",
        ]
        
    def log(self, message: str, level: str = "INFO"):
        """Log a message with optional dry-run indication."""
        prefix = "[DRY-RUN] " if self.dry_run else ""
        print(f"{prefix}[{level}] {message}")
        
    def run_command(self, command: List[str]) -> Optional[str]:
        """Run a shell command and return output."""
        try:
            result = subprocess.run(command, capture_output=True, text=True, check=True)
            return result.stdout.strip()
        except subprocess.CalledProcessError as e:
            self.log(f"Command failed: {' '.join(command)} - {e.stderr}", "ERROR")
            return None
        except FileNotFoundError:
            self.log(f"Command not found: {command[0]}", "ERROR")
            return None
            
    def get_npm_global_packages(self) -> List[str]:
        """Get list of globally installed NPM packages."""
        output = self.run_command(["npm", "list", "-g", "--depth=0", "--json"])
        if output:
            try:
                data = json.loads(output)
                packages = []
                if "dependencies" in data:
                    for name, info in data["dependencies"].items():
                        packages.append(name)
                return packages
            except json.JSONDecodeError:
                self.log("Failed to parse npm list output", "ERROR")
        return []
        
    def find_npm_package_files(self, package_name: str) -> Set[Path]:
        """Find files associated with an NPM package."""
        files = set()
        
        # Check npm prefix
        prefix_output = self.run_command(["npm", "prefix", "-g"])
        if prefix_output:
            prefix = Path(prefix_output)
            # Check bin directory
            bin_dir = prefix / "bin"
            if bin_dir.exists():
                for item in bin_dir.iterdir():
                    if item.is_symlink() or item.is_file():
                        # Check if it's related to our package
                        try:
                            target = os.readlink(item) if item.is_symlink() else ""
                            if package_name in target or package_name in item.name:
                                files.add(item)
                        except OSError:
                            if package_name in item.name:
                                files.add(item)
                                
            # Check lib/node_modules
            lib_dir = prefix / "lib" / "node_modules"
            package_dir = lib_dir / package_name
            if package_dir.exists():
                files.add(package_dir)
                
        return files
        
    def find_curl_installed_files(self, package_name_or_url: str) -> Set[Path]:
        """Find files that might be installed via curl-based installers."""
        files = set()
        
        # Extract package name from URL or use directly
        package_name = package_name_or_url
        if package_name_or_url.startswith(("http://", "https://")):
            # Try to extract name from URL
            package_name = package_name_or_url.split("/")[-1]
            # Remove common extensions
            package_name = re.sub(r'\.(sh|bash|zip|tar\.gz|tgz)$', '', package_name)
        
        # Common locations where curl installers put files
        search_patterns = [
            f"*{package_name}*",
            f".*{package_name}*",
        ]
        
        for location in self.common_locations:
            if not location.exists():
                continue
                
            # Search for files/directories matching patterns
            for pattern in search_patterns:
                try:
                    # Use find command for better pattern matching
                    find_cmd = ["find", str(location), "-name", pattern, "-type", "f,d,l"]
                    output = self.run_command(find_cmd)
                    if output:
                        for line in output.split('\n'):
                            if line.strip():
                                files.add(Path(line.strip()))
                except Exception:
                    pass
                    
        # Also check for direct binaries in common bin locations
        bin_locations = [
            Path("/usr/local/bin"),
            Path("/opt/homebrew/bin"),
            self.home / ".local" / "bin",
            self.home / "bin",
        ]
        
        for bin_loc in bin_locations:
            if not bin_loc.exists():
                continue
                
            # Check for exact matches and common variations
            variations = [
                package_name,
                f"{package_name}.sh",
                f"{package_name}.bash",
            ]
            
            for var in variations:
                target_path = bin_loc / var
                if target_path.exists():
                    files.add(target_path)
                    
        return files
        
    def uninstall_npm_package(self, package_name: str) -> bool:
        """Uninstall an NPM package globally."""
        self.log(f"Uninstalling NPM package: {package_name}")
        
        # First, find associated files
        files = self.find_npm_package_files(package_name)
        
        # Show what will be removed
        if files:
            self.log(f"Found {len(files)} associated files/directories:")
            for f in sorted(files):
                self.log(f"  - {f}")
        else:
            self.log(f"No specific files found for {package_name} in npm locations")
            
        # Actually uninstall via npm
        if not self.dry_run:
            result = self.run_command(["npm", "uninstall", "-g", package_name])
            if result is not None:
                self.log(f"Successfully uninstalled {package_name} via npm")
                return True
            else:
                self.log(f"Failed to uninstall {package_name} via npm", "ERROR")
                return False
        else:
            self.log(f"Would run: npm uninstall -g {package_name}")
            return True
            
    def uninstall_curl_installed(self, package_name_or_url: str) -> bool:
        """Remove files associated with a curl-installed application."""
        self.log(f"Removing curl-installed application: {package_name_or_url}")
        
        # Find associated files
        files = self.find_curl_installed_files(package_name_or_url)
        
        if not files:
            self.log(f"No files found for {package_name_or_url} in common locations")
            return True
            
        self.log(f"Found {len(files)} associated files/directories:")
        for f in sorted(files):
            self.log(f"  - {f}")
            
        # Remove files
        if not self.dry_run:
            removed_count = 0
            for f in files:
                try:
                    if f.is_dir():
                        shutil.rmtree(f)
                        self.log(f"Removed directory: {f}")
                    else:
                        f.unlink()
                        self.log(f"Removed file: {f}")
                    removed_count += 1
                except Exception as e:
                    self.log(f"Failed to remove {f}: {e}", "ERROR")
                    
            self.log(f"Removed {removed_count}/{len(files)} items")
            return removed_count > 0
        else:
            self.log(f"Would remove {len(files)} items (dry-run mode)")
            return True
            
    def list_npm_packages(self):
        """List globally installed NPM packages."""
        packages = self.get_npm_global_packages()
        if packages:
            print("Globally installed NPM packages:")
            for pkg in sorted(packages):
                print(f"  - {pkg}")
        else:
            print("No globally installed NPM packages found or npm not available")
            
    def interactive_uninstall(self):
        """Interactive mode to choose what to uninstall."""
        print("=== Uninstaller Interactive Mode ===")
        
        # List NPM packages
        npm_packages = self.get_npm_global_packages()
        if npm_packages:
            print("\nGlobally installed NPM packages:")
            for i, pkg in enumerate(npm_packages, 1):
                print(f"  {i}. {pkg}")
                
            choice = input("\nSelect package to uninstall (number) or enter package name/URL: ").strip()
            
            if choice.isdigit() and 1 <= int(choice) <= len(npm_packages):
                package_name = npm_packages[int(choice) - 1]
                self.uninstall_npm_package(package_name)
            elif choice:
                # Try to determine if it's npm or curl installed
                if choice in npm_packages:
                    self.uninstall_npm_package(choice)
                else:
                    self.uninstall_curl_installed(choice)
        else:
            print("No NPM packages found. Enter package name or URL to remove:")
            package_input = input("> ").strip()
            if package_input:
                self.uninstall_curl_installed(package_input)

def main():
    parser = argparse.ArgumentParser(
        description="Uninstaller - Remove applications installed via NPM, curl, or similar installers",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
  uninstaller.py list                    # List globally installed NPM packages
  uninstaller.py npm package-name       # Uninstall NPM package
  uninstaller.py curl package-name      # Remove curl-installed application
  uninstaller.py curl https://example.com/install.sh  # Remove by installer URL
  uninstaller.py --dry-run npm package  # See what would be removed without actually removing
  uninstaller.py interactive            # Interactive mode
        """
    )
    
    parser.add_argument(
        "action",
        choices=["list", "npm", "curl", "interactive"],
        help="Action to perform"
    )
    
    parser.add_argument(
        "target",
        nargs="?",
        help="Package name (for npm) or package name/URL (for curl)"
    )
    
    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Show what would be removed without actually removing anything"
    )
    
    args = parser.parse_args()
    
    uninstaller = Uninstaller(dry_run=args.dry_run)
    
    if args.action == "list":
        uninstaller.list_npm_packages()
    elif args.action == "npm":
        if not args.target:
            print("Error: Package name required for npm action")
            sys.exit(1)
        uninstaller.uninstall_npm_package(args.target)
    elif args.action == "curl":
        if not args.target:
            print("Error: Package name or URL required for curl action")
            sys.exit(1)
        uninstaller.uninstall_curl_installed(args.target)
    elif args.action == "interactive":
        uninstaller.interactive_uninstall()

if __name__ == "__main__":
    main()