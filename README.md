# README.md

Cue is a context-aware note taking plugin for Ableton Live.

## Project Structure

- `source/` - Plugin source code (PluginProcessor, PluginEditor, NoteBridge, WebUIResources)
- `ui/` - Preact + TypeScript web UI (Vite). `ui/src/bridge.ts` is the only module that talks to JUCE
- `docs/adr/` - Architecture Decision Records
- `DEVLOG.md` - Status, verification and next steps
- `tests/` - Catch2 test files
- `benchmarks/` - Catch2 benchmark files
- `cmake/` - CMake modules (Tests.cmake, Benchmarks.cmake, Assets.cmake, etc.)
- `modules/` - Git submodules: clap-juce-extensions, melatonin_inspector
- `JUCE/` - JUCE framework (git submodule)
- `assets/` - Binary resources (auto-included via juce_add_binary_data)
- `packaging/` - Installer resources and scripts

## Build Commands

```bash
# Build the web UI first: CMake embeds ui/dist and fails to configure without it.
# Re-run after UI changes; the next cmake --build re-embeds the bundle.
(cd ui && npm ci && npm run build)

# UI-only development against a mock backend (no C++ needed)
(cd ui && npm run dev)

# Configure (run once, or after CMakeLists.txt changes)
cmake -B Builds -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build Builds --config Release

# Run tests (from project root)
ctest --test-dir Builds --verbose --output-on-failure

# Or run tests directly
./Builds/Tests

# Run a single test by name
./Builds/Tests "[test name]"

# Run benchmarks
./Builds/Benchmarks
```

For faster builds, add Ninja: `cmake -B Builds -G Ninja -DCMAKE_BUILD_TYPE=Release`

On macOS for universal binary: `-DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"`
