# macOS Installer Setup Guide

## Prerequisites

**Already Installed on macOS:**

- `pkgbuild` and `productbuild` (part of Xcode Command Line Tools)
- `codesign` (for signing, part of Xcode)
- `notarytool` (for notarization, part of Xcode)

**Verify Installation:**

```bash
# Check if tools are available
which pkgbuild      # Should show: /usr/bin/pkgbuild
which productbuild  # Should show: /usr/bin/productbuild
which codesign      # Should show: /usr/bin/codesign

# If not installed, install Xcode Command Line Tools:
xcode-select --install
```

**What You'll Need Eventually:**

- Apple Developer ID certificate ($99/year) - for distribution outside Mac App Store
- App-specific password for notarization
- For now, we'll build unsigned packages for local testing

---

## Directory Structure

Create this structure in your project:

```
your-plugin/
├── installers/
│   └── macos/
│       ├── build_pkg.sh              # Main build script (we'll create this)
│       ├── Distribution.xml          # Installer UI definition
│       ├── scripts/                  # Pre/post install scripts
│       │   ├── preinstall
│       │   └── postinstall
│       ├── Resources/                # Installer assets
│       │   ├── welcome.html
│       │   ├── conclusion.html
│       │   ├── license.txt
│       │   └── background.png        # Optional
│       └── payload/                  # Temporary build directory
│           └── .gitkeep
└── build/
    └── YourPlugin.vst3/              # Your built plugin (output from iPlug2)
```

---

## Step 1: Create the Build Script

Create `installers/macos/build_pkg.sh`:

```bash
#!/bin/bash
set -e  # Exit on error

# Configuration
PLUGIN_NAME="YourPlugin"
VERSION="1.0.0"
IDENTIFIER="com.yourcompany.yourplugin"
PLUGIN_FORMAT="vst3"  # vst3, component (AU), or aaxplugin

# Paths
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
PROJECT_ROOT="$SCRIPT_DIR/../.."
BUILD_DIR="$PROJECT_ROOT/build"
PLUGIN_BUNDLE="$BUILD_DIR/${PLUGIN_NAME}.${PLUGIN_FORMAT}"
PAYLOAD_DIR="$SCRIPT_DIR/payload"
OUTPUT_DIR="$PROJECT_ROOT/installers/output"

# Installation destination (relative to user home)
INSTALL_LOCATION="Library/Audio/Plug-Ins/VST3"

# Colors for output
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
NC='\033[0m' # No Color

echo -e "${GREEN}Building ${PLUGIN_NAME} installer v${VERSION}${NC}"

# Step 1: Verify plugin exists
if [ ! -d "$PLUGIN_BUNDLE" ]; then
    echo -e "${RED}Error: Plugin bundle not found at $PLUGIN_BUNDLE${NC}"
    echo "Build your plugin first!"
    exit 1
fi

echo -e "${YELLOW}✓ Found plugin bundle${NC}"

# Step 2: Clean and prepare payload directory
echo -e "${YELLOW}Preparing payload...${NC}"
rm -rf "$PAYLOAD_DIR"
mkdir -p "$PAYLOAD_DIR/$INSTALL_LOCATION"

# Copy plugin to payload
cp -R "$PLUGIN_BUNDLE" "$PAYLOAD_DIR/$INSTALL_LOCATION/"

echo -e "${YELLOW}✓ Payload ready${NC}"

# Step 3: Create component package
echo -e "${YELLOW}Building component package...${NC}"
COMPONENT_PKG="$OUTPUT_DIR/${PLUGIN_NAME}-component.pkg"
mkdir -p "$OUTPUT_DIR"

pkgbuild \
    --root "$PAYLOAD_DIR" \
    --identifier "$IDENTIFIER" \
    --version "$VERSION" \
    --install-location ~/ \
    --scripts "$SCRIPT_DIR/scripts" \
    "$COMPONENT_PKG"

echo -e "${YELLOW}✓ Component package created${NC}"

# Step 4: Create product package (distribution package)
echo -e "${YELLOW}Building product package...${NC}"
PRODUCT_PKG="$OUTPUT_DIR/${PLUGIN_NAME}-${VERSION}.pkg"

productbuild \
    --distribution "$SCRIPT_DIR/Distribution.xml" \
    --package-path "$OUTPUT_DIR" \
    --resources "$SCRIPT_DIR/Resources" \
    "$PRODUCT_PKG"

echo -e "${YELLOW}✓ Product package created${NC}"

# Step 5: Clean up intermediate files
rm "$COMPONENT_PKG"
rm -rf "$PAYLOAD_DIR"

echo -e "${GREEN}✓ Installer built successfully!${NC}"
echo -e "${GREEN}Output: $PRODUCT_PKG${NC}"

# Step 6: Package info
PACKAGE_SIZE=$(du -h "$PRODUCT_PKG" | cut -f1)
echo ""
echo "Package Details:"
echo "  Name:    ${PLUGIN_NAME}"
echo "  Version: ${VERSION}"
echo "  Size:    ${PACKAGE_SIZE}"
echo "  Path:    ${PRODUCT_PKG}"
echo ""
echo "To test: sudo installer -pkg \"$PRODUCT_PKG\" -target CurrentUserHomeDirectory -verbose"
```

Make it executable:

```bash
chmod +x installers/macos/build_pkg.sh
```

---

## Step 2: Create Distribution.xml

Create `installers/macos/Distribution.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<installer-gui-script minSpecVersion="1">
    <title>YourPlugin</title>
    <organization>com.yourcompany</organization>
    <welcome file="welcome.html"/>
    <license file="license.txt"/>
    <conclusion file="conclusion.html"/>

    <!-- Background image (optional) -->
    <!-- <background file="background.png" alignment="topleft" scaling="proportional"/> -->

    <!-- Installation options -->
    <options customize="never" require-scripts="false" hostArchitectures="arm64,x86_64"/>

    <!-- Minimum system requirements -->
    <installation-check script="installCheck();"/>

    <script>
    <![CDATA[
        function installCheck() {
            var systemVersion = system.version;
            var minVersion = '10.13.0'; // High Sierra minimum

            if (systemVersion.ProductVersion < minVersion) {
                my.result.title = 'Unable to Install';
                my.result.message = 'YourPlugin requires macOS 10.13 or later.';
                my.result.type = 'Fatal';
                return false;
            }

            // Check disk space (100MB minimum)
            var freeSpace = system.files.freeSpace('/');
            var requiredSpace = 100 * 1024 * 1024; // 100MB in bytes

            if (freeSpace < requiredSpace) {
                my.result.title = 'Insufficient Disk Space';
                my.result.message = 'YourPlugin requires at least 100MB of free disk space.';
                my.result.type = 'Fatal';
                return false;
            }

            return true;
        }
    ]]>
    </script>

    <!-- Package references -->
    <pkg-ref id="com.yourcompany.yourplugin"/>

    <choices-outline>
        <line choice="default">
            <line choice="com.yourcompany.yourplugin"/>
        </line>
    </choices-outline>

    <choice id="default"/>
    <choice id="com.yourcompany.yourplugin" visible="false">
        <pkg-ref id="com.yourcompany.yourplugin"/>
    </choice>

    <pkg-ref id="com.yourcompany.yourplugin" version="1.0.0" onConclusion="none">
        YourPlugin-component.pkg
    </pkg-ref>
</installer-gui-script>
```

---

## Step 3: Create Pre/Post Install Scripts

### Create `installers/macos/scripts/preinstall`

```bash
#!/bin/bash

# Pre-installation script
# Runs BEFORE files are installed

INSTALL_LOCATION="$HOME/Library/Audio/Plug-Ins/VST3"
PLUGIN_NAME="YourPlugin.vst3"
BACKUP_DIR="$HOME/.config/yourplugin/backups"

echo "Pre-install: Checking for existing installation..."

# Check if plugin already exists (this is an update)
if [ -d "$INSTALL_LOCATION/$PLUGIN_NAME" ]; then
    echo "Existing installation found. Creating backup..."

    # Get current version from Info.plist
    CURRENT_VERSION=$(defaults read "$INSTALL_LOCATION/$PLUGIN_NAME/Contents/Info.plist" CFBundleShortVersionString 2>/dev/null || echo "unknown")

    # Create backup directory
    mkdir -p "$BACKUP_DIR"

    # Backup with timestamp
    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    BACKUP_PATH="$BACKUP_DIR/${PLUGIN_NAME}.backup-${CURRENT_VERSION}-${TIMESTAMP}"

    cp -R "$INSTALL_LOCATION/$PLUGIN_NAME" "$BACKUP_PATH"
    echo "Backup created at: $BACKUP_PATH"

    # Clean up old backups (keep only last 3)
    ls -t "$BACKUP_DIR" | tail -n +4 | xargs -I {} rm -rf "$BACKUP_DIR/{}"
else
    echo "Fresh installation. No backup needed."
fi

exit 0
```

### Create `installers/macos/scripts/postinstall`

```bash
#!/bin/bash

# Post-installation script
# Runs AFTER files are installed

INSTALL_LOCATION="$HOME/Library/Audio/Plug-Ins/VST3"
PLUGIN_NAME="YourPlugin.vst3"

echo "Post-install: Verifying installation..."

# Verify plugin was installed
if [ -d "$INSTALL_LOCATION/$PLUGIN_NAME" ]; then
    echo "✓ Plugin installed successfully"

    # Get installed version
    INSTALLED_VERSION=$(defaults read "$INSTALL_LOCATION/$PLUGIN_NAME/Contents/Info.plist" CFBundleShortVersionString 2>/dev/null || echo "unknown")
    echo "✓ Version: $INSTALLED_VERSION"

    # Set correct permissions
    chmod -R 755 "$INSTALL_LOCATION/$PLUGIN_NAME"
    echo "✓ Permissions set"

    # Touch the plugin directory to trigger DAW rescans
    touch "$INSTALL_LOCATION"

    # Optional: Log installation for telemetry
    # (You can add your telemetry code here)

    echo "Installation complete!"
else
    echo "✗ Error: Plugin not found at expected location"
    exit 1
fi

exit 0
```

Make scripts executable:

```bash
chmod +x installers/macos/scripts/preinstall
chmod +x installers/macos/scripts/postinstall
```

---

## Step 4: Create Resource Files

### Create `installers/macos/Resources/welcome.html`

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
            font-size: 13px;
            padding: 20px;
        }
        h1 {
            font-size: 20px;
            font-weight: 600;
            margin-bottom: 10px;
        }
        p {
            line-height: 1.5;
            margin: 10px 0;
        }
    </style>
</head>
<body>
    <h1>Welcome to YourPlugin</h1>
    <p>This installer will install YourPlugin v1.0.0 on your computer.</p>
    <p>YourPlugin is a note-taking plugin for digital audio workstations (DAWs).</p>
    <p><strong>Installation Location:</strong><br>
    ~/Library/Audio/Plug-Ins/VST3/YourPlugin.vst3/</p>
    <p>Click Continue to proceed with the installation.</p>
</body>
</html>
```

### Create `installers/macos/Resources/conclusion.html`

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
            font-size: 13px;
            padding: 20px;
        }
        h1 {
            font-size: 20px;
            font-weight: 600;
            margin-bottom: 10px;
            color: #28a745;
        }
        p {
            line-height: 1.5;
            margin: 10px 0;
        }
        .next-steps {
            background: #f6f8fa;
            border: 1px solid #e1e4e8;
            border-radius: 6px;
            padding: 15px;
            margin-top: 15px;
        }
        .next-steps h2 {
            font-size: 14px;
            margin-top: 0;
        }
        ol {
            margin: 10px 0;
            padding-left: 20px;
        }
        li {
            margin: 5px 0;
        }
    </style>
</head>
<body>
    <h1>Installation Complete!</h1>
    <p>YourPlugin has been successfully installed.</p>

    <div class="next-steps">
        <h2>Next Steps:</h2>
        <ol>
            <li>Open your DAW (Logic Pro, Ableton Live, Reaper, etc.)</li>
            <li>Scan for new plugins (usually in Preferences → Plug-ins)</li>
            <li>YourPlugin should appear in your VST3 plugin list</li>
            <li>Load it on a track and start taking notes!</li>
        </ol>
    </div>

    <p style="margin-top: 20px;">
        <strong>Need Help?</strong><br>
        Visit: <a href="https://yourplugin.com/docs">yourplugin.com/docs</a><br>
        Email: support@yourplugin.com
    </p>
</body>
</html>
```

### Create `installers/macos/Resources/license.txt`

```text
END USER LICENSE AGREEMENT

Copyright (c) 2025 YourCompany. All rights reserved.

This End User License Agreement ("Agreement") is a legal agreement between you
and YourCompany for the software product YourPlugin ("Software").

BY INSTALLING THIS SOFTWARE, YOU AGREE TO BE BOUND BY THE TERMS OF THIS AGREEMENT.

1. LICENSE GRANT
   YourCompany grants you a non-exclusive, non-transferable license to use the
   Software on your personal computers.

2. RESTRICTIONS
   You may not reverse engineer, decompile, or disassemble the Software.
   You may not rent, lease, or lend the Software.

3. TERMINATION
   This license is effective until terminated. Your rights under this license
   will terminate automatically without notice if you fail to comply with any term.

4. NO WARRANTY
   THE SOFTWARE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND.

5. LIMITATION OF LIABILITY
   IN NO EVENT SHALL YOURCOMPANY BE LIABLE FOR ANY DAMAGES ARISING FROM THE USE
   OF THIS SOFTWARE.

For the complete license terms, visit: https://yourplugin.com/license
```

---

## Step 5: Build Your First Package

Now you're ready to build:

```bash
# 1. Make sure your plugin is built
cd your-plugin/
# (build your iPlug2 plugin - you probably have a build script for this)

# 2. Run the installer build script
./installers/macos/build_pkg.sh

# Output will be at:
# installers/output/YourPlugin-1.0.0.pkg
```

---

## Step 6: Test the Installer

### Test Installation

```bash
# Install to current user (no sudo needed)
installer -pkg installers/output/YourPlugin-1.0.0.pkg \
    -target CurrentUserHomeDirectory \
    -verbose

# Check if plugin was installed
ls -la ~/Library/Audio/Plug-Ins/VST3/YourPlugin.vst3/
```

### Test in a DAW

1. Open your preferred DAW (Logic Pro, Reaper, Ableton, etc.)
2. Scan for plugins (usually in Preferences → Plug-ins)
3. Create a new track
4. Load YourPlugin from the VST3 list
5. Verify it works!

### Test Update Flow

```bash
# 1. Change version in build_pkg.sh to 1.0.1
# 2. Rebuild installer
./installers/macos/build_pkg.sh

# 3. Install update
installer -pkg installers/output/YourPlugin-1.0.1.pkg \
    -target CurrentUserHomeDirectory \
    -verbose

# 4. Check that backup was created
ls -la ~/.config/yourplugin/backups/
```

### Test Uninstallation

```bash
# Manual uninstall (we'll add an uninstaller later)
rm -rf ~/Library/Audio/Plug-Ins/VST3/YourPlugin.vst3
rm -rf ~/.config/yourplugin/
```

---

## Step 7: Automated Testing with Tart (Local VMs)

Since you're okay with local VMs if they're automated, here's how to set up **Tart** (Apple Silicon native, much faster than traditional VMs):

### Install Tart

```bash
brew install cirruslabs/cli/tart
```

### Create Test Script `installers/macos/test_installer_vm.sh`

```bash
#!/bin/bash
set -e

VM_NAME="macos-ventura"
SNAPSHOT_NAME="clean-state"
PKG_PATH="$PWD/installers/output/YourPlugin-1.0.0.pkg"

echo "Starting VM test..."

# Clone VM from clean snapshot
tart clone "$VM_NAME" test-vm || true
tart run test-vm &
VM_PID=$!

# Wait for VM to boot
sleep 30

# Copy installer to VM
tart copy "$PKG_PATH" test-vm:/tmp/installer.pkg

# Run installer in VM
tart exec test-vm -- installer -pkg /tmp/installer.pkg -target CurrentUserHomeDirectory -verbose

# Verify installation
tart exec test-vm -- test -d ~/Library/Audio/Plug-Ins/VST3/YourPlugin.vst3

# Test update
# (copy new version and install again)

# Clean up
tart stop test-vm
tart delete test-vm

echo "✓ VM tests passed!"
```

This gives you **fully automated VM testing** without any GUI interaction.

---

## Step 8: Code Signing (When Ready)

When you're ready to distribute, you'll need to sign the package:

### Get Apple Developer ID Certificate

1. Enroll in Apple Developer Program ($99/year)
2. Create a **Developer ID Installer** certificate in Xcode
3. Download and install to Keychain

### Sign the Package

Modify `build_pkg.sh` to include signing:

```bash
# After building the package
PRODUCT_PKG="$OUTPUT_DIR/${PLUGIN_NAME}-${VERSION}.pkg"

productbuild \
    --distribution "$SCRIPT_DIR/Distribution.xml" \
    --package-path "$OUTPUT_DIR" \
    --resources "$SCRIPT_DIR/Resources" \
    --sign "Developer ID Installer: Your Name (TEAM_ID)" \
    "$PRODUCT_PKG"
```

### Notarize the Package

```bash
# Submit for notarization
xcrun notarytool submit "$PRODUCT_PKG" \
    --apple-id "your-apple-id@email.com" \
    --password "app-specific-password" \
    --team-id "YOUR_TEAM_ID" \
    --wait

# Staple the notarization ticket
xcrun stapler staple "$PRODUCT_PKG"
```

---

## Troubleshooting

### "pkgbuild: command not found"

```bash
xcode-select --install
```

### "Permission denied" during install

```bash
# Don't use sudo for user-local install
installer -pkg ... -target CurrentUserHomeDirectory
```

### Plugin doesn't appear in DAW

- Restart the DAW completely
- Force rescan plugins in DAW preferences
- Check plugin format matches (VST3)
- Verify plugin architecture (arm64 vs x86_64)

### Scripts not executing

```bash
# Make sure scripts are executable
chmod +x installers/macos/scripts/*
```

---

## Next Steps

Once this is working:

1. **Add to CI/CD** (GitHub Actions)
2. **Get Apple Developer ID** certificate
3. **Set up notarization** in CI/CD
4. **Build Windows installer** (NSIS)
5. **Build Linux installer** (tar.gz)
6. **Integrate with update system**

Would you like me to create the GitHub Actions workflow next, or the Windows NSIS installer?
