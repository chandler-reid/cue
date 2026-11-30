# Installer Design - Decision Document

## Project Context
Cross-platform DAW plugin (C++/iPlug2) with integrated update system. Solo developer, CI/CD focused, testing-oriented approach.

## Core Design Decisions

### 1. Unified Installer Architecture

**Decision**: Single installer for both initial installation and updates

**Approach**:
- Platform-native installer tools (`.pkg`, `.exe`, `.tar.gz`)
- Same installer works for fresh install and updates
- Update system downloads and runs installer silently (with `--silent` flag)
- Installer detects existing installation and handles appropriately

**Rationale**:
- Simpler to maintain (one codebase per platform)
- Reuses battle-tested platform tools
- No separate update infrastructure needed
- Common pattern in modern software

---

## 2. Platform-Specific Implementations

### macOS: `.pkg` Installer

**Tool**: `pkgbuild` + `productbuild` (built into Xcode Command Line Tools)

**Why `.pkg` over `.dmg`?**
- Industry standard for audio plugins
- Can run silently for updates
- Better integration with macOS installer system
- Required for notarization (Gatekeeper compliance)

**Structure**:
```
YourPlugin-1.0.0.pkg
├── Distribution.xml         # Installer UI, license, requirements
├── Resources/
│   ├── license.txt          # EULA
│   ├── welcome.html         # Welcome screen
│   └── conclusion.html      # Completion screen
└── Payload/
    └── YourPlugin.vst3/     # The actual plugin bundle
```

**Installation Path**: `~/Library/Audio/Plug-Ins/VST3/YourPlugin.vst3/`

**Key Features**:
- User-local install (no admin required)
- Code signed with Apple Developer ID
- Notarized for Gatekeeper
- Silent install support: `installer -pkg YourPlugin.pkg -target CurrentUserHomeDirectory -quiet`

---

### Windows: `.exe` Installer (NSIS)

**Tool**: NSIS (Nullsoft Scriptable Install System)

**Why NSIS over alternatives?**
- Free and open source
- Widely used in audio plugin industry
- Scriptable (CI/CD friendly)
- Good compression
- Silent install support built-in

**Alternative**: Inno Setup (also good, slightly different scripting)

**Structure**:
```
YourPlugin-Setup-1.0.0.exe
├── installer.nsi            # NSIS script
├── YourPlugin.vst3/         # Plugin bundle
├── vcredist_x64.exe         # VC++ Runtime (if needed)
├── license.txt              # EULA
└── uninstaller.exe          # Generated during install
```

**Installation Path**: `%LOCALAPPDATA%\Programs\YourPlugin\VST3\YourPlugin.vst3\`

**Key Features**:
- User-local install (no UAC prompt)
- Code signed with Authenticode certificate
- Modern UI with progress bars
- Silent install support: `YourPlugin-Setup.exe /S`
- Uninstaller automatically created
- Registry entries for Add/Remove Programs

---

### Linux: `.tar.gz` + Shell Script

**Tool**: Standard `tar` + bash script

**Why `.tar.gz` over `.deb`/`.rpm`?**
- Universal (works on all distros)
- No packaging system dependencies
- Simpler to maintain
- Audio plugins less common on Linux (can expand later)

**Structure**:
```
YourPlugin-1.0.0-linux.tar.gz
├── install.sh               # Installation script
├── uninstall.sh             # Removal script
├── LICENSE.txt              # EULA
└── YourPlugin.vst3/         # Plugin bundle
```

**Installation Path**: `~/.vst3/YourPlugin.vst3/`

**Key Features**:
- User-local install (no sudo)
- Silent install support: `./install.sh --silent`
- Checks for dependencies
- Simple and transparent

---

## 3. Rollback & Safety Mechanism

**Critical Requirement**: Updates must be safe and reversible

### Rollback Strategy: Backup + Atomic Swap

**On Update Installation**:
```
1. Detect existing installation at `~/Library/Audio/Plug-Ins/VST3/YourPlugin.vst3/`
2. Create backup: Rename to `YourPlugin.vst3.backup-1.0.0/`
3. Install new version
4. On success: Delete backup after 7 days (configurable)
5. On failure: Restore from backup immediately
```

**Backup Location**:
- macOS/Linux: `~/.config/yourplugin/backups/`
- Windows: `%LOCALAPPDATA%\YourPlugin\Backups\`

**Backup Retention**:
- Keep last 3 versions
- Auto-delete backups older than 30 days
- User can manually rollback via plugin UI

### Rollback Mechanism

**Automatic Rollback**:
- If installer crashes mid-install, restore backup on next launch
- Plugin detects corrupted installation and prompts rollback

**Manual Rollback**:
- Plugin UI: Settings → "Rollback to version X.X.X"
- Calls installer with `--rollback 1.0.0` flag
- Installer swaps current with backup

**Implementation**:
```bash
# Pseudo-code for installer rollback logic
if [ -f "$BACKUP_DIR/YourPlugin.vst3.backup-$VERSION" ]; then
    rm -rf "$INSTALL_DIR/YourPlugin.vst3"
    mv "$BACKUP_DIR/YourPlugin.vst3.backup-$VERSION" "$INSTALL_DIR/YourPlugin.vst3"
    echo "Rollback successful"
fi
```

---

## 4. Installer Features Checklist

### Must-Have Features:
- ✅ Copy plugin files to correct location
- ✅ Display license agreement (EULA)
- ✅ Silent install mode for updates
- ✅ Backup existing installation before update
- ✅ Rollback capability
- ✅ Version detection
- ✅ Disk space check (warn if < 100MB free)
- ✅ Uninstaller creation (Windows/macOS)

### Nice-to-Have Features (Phase 2):
- ⏳ Check for running DAWs (warn user to close)
- ⏳ Visual C++ Redistributable check/install (Windows)
- ⏳ Multiple plugin format support (VST3 + AU + AAX)
- ⏳ Custom install location picker
- ⏳ DAW detection and recommendations
- ⏳ Automatic DAW rescan trigger

### Out of Scope (For Now):
- ❌ User registration/activation (no licensing yet)
- ❌ Plugin preset installation
- ❌ System-wide installation (user-local only)
- ❌ Multi-user installation

---

## 5. Integration with Update System

Your existing update system (from Priorities 1-3) already handles:
- Checking for updates via signed manifest
- Downloading update packages
- Verifying signatures
- Telemetry reporting

**Integration Points**:

### When Update Available:
1. Update checker downloads installer (`.pkg`, `.exe`, or `.tar.gz`)
2. Verifies signature (Ed25519 via libsodium)
3. Stores installer at `~/.config/yourplugin/updates/YourPlugin-1.1.0.pkg`
4. Prompts user: "Update available - install now or later?"

### User Clicks "Install Update":
1. Plugin closes UI windows
2. Launches installer with silent flag:
   - macOS: `installer -pkg YourPlugin.pkg -target CurrentUserHomeDirectory -quiet`
   - Windows: `YourPlugin-Setup.exe /S`
   - Linux: `./install.sh --silent`
3. Installer runs, backs up old version, installs new
4. Installer exits
5. Plugin detects new version, reloads itself (or prompts DAW restart)

### If User Clicks "Install Later":
1. Mark update as "pending" in plugin state
2. Show persistent notification badge
3. On next plugin load, prompt again

**Key Detail**: The installer is DUMB about updates - it just installs. The plugin's update system is SMART - it orchestrates everything.

---

## 6. CI/CD Pipeline Design

### Build Pipeline (GitHub Actions recommended)

**Goal**: Build installers for all platforms on every release

**Workflow**:
```yaml
name: Build Installers
on:
  push:
    tags:
      - 'v*.*.*'

jobs:
  build-macos:
    runs-on: macos-latest
    steps:
      - Build plugin (VST3)
      - Create .pkg installer
      - Sign with Apple Developer ID
      - Notarize with Apple
      - Upload artifact

  build-windows:
    runs-on: windows-latest
    steps:
      - Build plugin (VST3)
      - Create NSIS installer
      - Sign with Authenticode
      - Upload artifact

  build-linux:
    runs-on: ubuntu-latest
    steps:
      - Build plugin (VST3)
      - Create .tar.gz
      - Upload artifact
```

**Signing Requirements**:
- macOS: Apple Developer ID certificate ($99/year)
- Windows: Code signing certificate (~$100-400/year)
- Linux: Not required

**Artifacts Output**:
- `YourPlugin-1.0.0-macos.pkg`
- `YourPlugin-1.0.0-windows.exe`
- `YourPlugin-1.0.0-linux.tar.gz`

These are uploaded to your GCP bucket and referenced in the signed manifest.

---

## 7. Testing Strategy

### Unit Testing: Installer Scripts (80% coverage)

**What to Test**:
- Version detection logic
- Backup creation/restoration
- Path resolution (handle edge cases)
- Disk space checks
- Silent mode flags

**How to Test**:
```bash
# Example: Test macOS installer script
./test_installer.sh
├── test_fresh_install()
├── test_update_install()
├── test_rollback()
├── test_insufficient_disk_space()
└── test_silent_mode()
```

**Mock Strategy**:
- Mock file system operations (no actual installs)
- Mock installer tools (`pkgbuild`, `installer`)
- Test on developer machine

### Integration Testing: Docker/Containers (CI/CD)

**What to Test**:
- Full installer execution
- Verify files copied to correct locations
- Test uninstaller
- Test update flow (install v1.0 → upgrade to v1.1)

**How to Test**:
```dockerfile
# Example: Linux integration test
FROM ubuntu:latest
COPY YourPlugin-1.0.0-linux.tar.gz /tmp/
RUN tar -xzf /tmp/YourPlugin-1.0.0-linux.tar.gz
RUN cd /tmp && ./install.sh --silent
RUN test -f ~/.vst3/YourPlugin.vst3/Contents/x86_64-linux/YourPlugin.so
RUN ./uninstall.sh --silent
RUN test ! -f ~/.vst3/YourPlugin.vst3
```

**GitHub Actions Matrix**:
- macOS: 12, 13, 14 (latest 3 versions)
- Windows: 10, 11
- Linux: Ubuntu 22.04, 24.04

### Manual Testing: Virtual Machines (Pre-Release)

**When to Use VMs**:
- Testing real DAWs (Ableton, Logic, Reaper)
- Visual/UI verification
- Signing/notarization verification
- Pre-release smoke tests

**Setup**:
- GCP Compute Engine instances
- Snapshot base images with DAWs installed
- Run through test checklist manually

**Test Checklist**:
- [ ] Download installer from website
- [ ] Run installer (GUI mode)
- [ ] Accept license
- [ ] Verify installation path
- [ ] Open DAW, scan for plugins
- [ ] Load plugin, verify version
- [ ] Run update check
- [ ] Install update
- [ ] Verify new version loaded
- [ ] Test rollback
- [ ] Uninstall
- [ ] Verify complete removal

---

## 8. Implementation Priority

### Phase 1: Minimal Viable Installer (Week 1-2)
- macOS `.pkg` with basic structure
- Windows `.exe` with NSIS
- Linux `.tar.gz` with shell script
- Fresh install only (no update logic yet)
- Manual testing on local machines

### Phase 2: Update Support (Week 3)
- Add silent install modes
- Implement backup/rollback
- Version detection
- Integration with existing update checker

### Phase 3: CI/CD Automation (Week 4)
- GitHub Actions workflows
- Code signing setup
- Docker-based integration tests
- Automated artifact uploads to GCP

### Phase 4: Polish (Week 5+)
- Improved UI/UX
- Running DAW detection
- Better error messages
- Comprehensive test coverage

---

## 9. Key Files & Scripts

### Repository Structure:
```
your-plugin/
├── src/                     # Plugin C++ source
├── installers/
│   ├── macos/
│   │   ├── build_pkg.sh     # Script to create .pkg
│   │   ├── Distribution.xml # Installer UI definition
│   │   └── Resources/       # EULA, images
│   ├── windows/
│   │   ├── installer.nsi    # NSIS script
│   │   └── vcredist/        # VC++ runtime
│   └── linux/
│       ├── install.sh       # Installation script
│       └── uninstall.sh     # Removal script
├── tests/
│   ├── test_installer_macos.sh
│   ├── test_installer_windows.ps1
│   └── test_installer_linux.sh
└── .github/
    └── workflows/
        └── build-installers.yml
```

---

## 10. Next Steps

To implement this design:

1. **Set up signing infrastructure**:
   - Obtain Apple Developer ID certificate
   - Obtain Windows code signing certificate
   - Store securely in CI/CD secrets

2. **Create basic installer scripts**:
   - Start with macOS (likely your development platform)
   - Test manually on local machine
   - Iterate until reliable

3. **Add to CI/CD**:
   - Create GitHub Actions workflow
   - Test on every commit to `main`
   - Tag releases to trigger builds

4. **Integrate with update system**:
   - Modify update checker to download installers
   - Add silent install execution
   - Test full update flow

5. **Comprehensive testing**:
   - Write installer unit tests
   - Set up Docker integration tests
   - Create VM testing checklist

---

## 11. Open Questions & Future Considerations

**Questions to Address Later**:
- AU/AAX support: Different installation paths and requirements
- Windows: System-wide install option? (requires UAC/admin)
- macOS: Support both Intel and Apple Silicon universally?
- Licensing/activation: How does this integrate with installers?
- Preset management: Where are user presets stored? Backed up on update?

**Future Enhancements**:
- Delta updates (only download changed files)
- Installer analytics (track install success rate)
- Custom installer themes/branding
- Multi-language support
- Professional installer (hire an installer developer service)

---

## Summary

This installer design prioritizes:
- **Simplicity**: Platform-native tools, no custom infrastructure
- **Safety**: Backup/rollback for all updates
- **Automation**: Full CI/CD integration
- **Testing**: Mock-based unit tests + Docker integration tests
- **Reliability**: Battle-tested installer frameworks

The unified installer approach (one installer for fresh install + updates) is simpler to maintain than separate installers, and works well with your existing update system architecture.