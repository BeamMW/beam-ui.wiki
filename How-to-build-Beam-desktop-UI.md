# How to Build Beam Desktop UI

## Prerequisites

1. Ensure that you have `git` installed.
1. `beam-ui` and `beam` use `CMake` to generate build files. Minimum supported version is **3.13**.
1. Install `boost` (**minimum 1.66**, recommended **1.75**).
1. Install `OpenSSL` (version 3.x).
1. Install `Qt` **6.8.3** (recommended, matches CI/CD).

### Required Qt6 modules

These modules are required by `ui/CMakeLists.txt` (`find_package(Qt6 COMPONENTS ...)`):

- Core, Gui, Widgets, Qml, Quick, QuickControls2, Svg
- WebEngineQuick, WebEngineWidgets, WebChannel
- Core5Compat (Qt5Compat)
- HttpServer (QtHttpServer)

### Additional Qt6 modules

Installed in CI for deployment tooling and plugin completeness:

- QtShaderTools (used by WebEngine at runtime)
- QtWebSockets
- QtPositioning (optional — causes warnings if missing, does not affect functionality)
- QtSerialPort (optional — causes warnings if missing, does not affect functionality)

## Common part

1. Clone Beam UI sources and change directory to the checked out folder:
    ```
    git clone https://github.com/BeamMW/beam-ui.git
    cd beam-ui
    ```

2. If you want to build a specific version/release, check it out first:
    ```
    git checkout <branch-name>
    ```

    `<branch-name>` can be any branch, tag or commit after release `double_doppler_4.2`. For example, switching to the `testnet` branch builds the testnet version of the wallet UI.

3. This project has Beam as a submodule, so update it too:

    ```
    git submodule update --init --recursive
    ```

    If you build with `-DBEAM_HW_WALLET=On`, apply Beam's protobuf patch before configuring:

    ```
    cd beam
    git apply 3rdparty/protobuf-patch.diff
    cd ..
    ```

### Note about version

The version of `beam-ui` consists of two parts:
1. Version of the beam library it was built with.
1. Sequential number of the commit in `beam-ui` repository. For example, if `beam-ui` `master` has `2794` commits and the `beam` submodule version is `5.0.8732`, then `beam-ui` version is `5.0.8732.2794`.

# Windows 11 / Windows Server 2022 (Recommended)

Instructions below are valid for Windows 11 and Windows Server 2022. This matches our CI/CD environment.

1. Install Visual Studio 2022 with CMake support.

1. Install Boost and set `BOOST_ROOT` in Environment Variables.

    Example (prebuilt):
    https://sourceforge.net/projects/boost/files/boost-binaries/1.75.0/boost_1_75_0-msvc-14.2-64.exe

1. Install OpenSSL 3.x via Chocolatey (recommended):
    ```powershell
    choco install openssl --version=3.6.1 -y
    ```
    Or download prebuilt binaries from https://slproweb.com/products/Win32OpenSSL.html and add `OPENSSL_ROOT_DIR` to the _Environment Variables_.

1. Download the Qt Online installer https://download.qt.io/official_releases/online_installers/qt-unified-windows-x64-online.exe and install Qt **6.8.3** with:
    - Required modules listed in the **Required Qt6 modules** section above.
    - Optional modules (`QtPositioning`, `QtSerialPort`) if you want to avoid `windeployqt` plugin warnings.

    Then set environment variables:
    ```powershell
    setx QT6_ROOT_DIR "C:\Qt\6.8.3\msvc2022_64"
    setx QML_IMPORT_PATH "C:\Qt\6.8.3\msvc2022_64\qml"
    ```

1. Ensure OpenSSL and Qt `bin` directories are in `PATH` for runtime and deploy tools.

1. Configure and build from Developer PowerShell (recommended):
    ```powershell
    cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_CONFIGURATION_TYPES=RelWithDebInfo -DBEAM_HW_WALLET=Off
    cmake --build build --config RelWithDebInfo --parallel 4
    ```

1. Build outputs are in `build\ui\RelWithDebInfo\`.

## Windows 10 (Legacy Support)

The same instructions apply. Ensure you have the latest Windows updates for best Qt6 compatibility.

# Linux

After a successful build you will find `BeamWallet` (GUI wallet) in `build/ui/` (out-of-source build).

Server instructions produce a valid build and let you run CLI tools only. Desktop build instructions include additional steps so the UI can be launched.

## Ubuntu 22.04 LTS (Recommended)

Instructions below are valid for Ubuntu 22.04 LTS (Jammy Jellyfish). This is the minimum supported version and matches our CI/CD environment.

1. Install base dependencies:
    ```
    sudo apt update
    sudo apt install build-essential cmake git libssl-dev curl -y
    sudo apt install libcups2-dev mesa-common-dev '^libxcb.*' libglu1-mesa-dev libglfw3-dev libgles2-mesa-dev -y
    sudo apt install libfontconfig1-dev libudev-dev libfreetype6-dev libx11-dev libx11-xcb-dev libxext-dev libxfixes-dev -y
    sudo apt install libxi-dev libxrender-dev libxkbcommon-dev libxkbcommon-x11-dev libpci-dev libicu-dev -y
    sudo apt install libwebp-dev libzstd-dev libbsd-dev uuid-dev liblzma-dev libtiff-dev -y
    sudo apt install libasound2-dev libasound2t64 -y  # Required for Qt WebEngine on Ubuntu 24.04+
    ```

1. Install Qt 6.8.3 using the Qt Online Installer (recommended for the complete module set), then set:
    ```
    export QT6_ROOT_DIR=$HOME/Qt/6.8.3/gcc_64
    export QML_IMPORT_PATH=$QT6_ROOT_DIR/qml
    ```

    Alternatively, use distro Qt packages, but ensure they include all required modules from the **Required Qt6 modules** section:
    ```
    sudo apt install qt6-base-dev qt6-declarative-dev qt6-tools-dev -y
    sudo apt install qt6-webengine-dev qt6-svg-dev qt6-websockets-dev -y
    export QT6_ROOT_DIR=/usr/lib/x86_64-linux-gnu/qt6
    ```

1. Configure and build:
    ```
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBEAM_HW_WALLET=Off
    cmake --build build --parallel 4
    ```
    
    **Note**: If building with GCC 13 (Ubuntu 24.04+), you may need to disable a false positive warning:
    ```
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBEAM_HW_WALLET=Off -DCMAKE_CXX_FLAGS="-Wno-maybe-uninitialized"
    ```

1. To run the UI (BeamWallet), install additional runtime QML dependencies only if using distro Qt packages:
    ```
    sudo apt install qml6-module-qtquick-controls qml6-module-qtquick-layouts
    sudo apt install qml6-module-qtwebengine qml6-module-qtwebchannel
    ```
    *Not required when using Qt Online Installer (recommended)*

## Fedora 39+ (Recommended)

Instructions below are valid for Fedora 39 and later versions.

1. Install dependencies:
    ```
    sudo dnf update
    sudo dnf groupinstall "Development Tools" -y
    sudo dnf install git cmake gcc-c++ boost-devel openssl-devel -y
    sudo dnf install zlib-devel libX11-devel libX11-xcb-devel -y
    sudo dnf install libXext-devel libXfixes-devel libXi-devel -y
    sudo dnf install libXrender-devel libxkbcommon-devel -y
    sudo dnf install libxkbcommon-x11-devel libpci-devel libicu-devel -y
    sudo dnf install mesa-libGL-devel libglvnd-devel fontconfig-devel -y
    sudo dnf install freetype-devel libwebp-devel libzstd-devel -y
    sudo dnf install libbsd-devel liblzma-devel libtiff-devel -y
    ```

1. Install Qt 6.8.3 using the Qt Online Installer (recommended) and set:
    ```
    export QT6_ROOT_DIR=$HOME/Qt/6.8.3/gcc_64
    export QML_IMPORT_PATH=$QT6_ROOT_DIR/qml
    ```

    Alternatively, use distro Qt packages (module availability depends on repo state):
    ```
    sudo dnf install qt6-qtbase-devel qt6-qtdeclarative-devel qt6-qttools-devel -y
    sudo dnf install qt6-qtwebengine-devel qt6-qtsvg-devel -y
    export QT6_ROOT_DIR=/usr/lib64/qt6
    ```

1. Configure and build:
    ```
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBEAM_HW_WALLET=Off
    cmake --build build --parallel 4
    ```

1. To run the UI (BeamWallet), install additional dependencies if needed:
    ```
    sudo dnf install qt6-qtquickcontrols2 qt6-qtdeclarative
    ```

# macOS 15+ (Sequoia and later)

Instructions below are valid for macOS 15 (Sequoia) and later versions. This matches our CI/CD environment.

1. Install Xcode Command Line Tools:
    ```
    xcode-select --install
    ```

1. Install Homebrew Package Manager:
    ```
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

1. Install necessary packages using Homebrew:
    ```
    brew install openssl@3 cmake git boost
    ```

1. Install Qt6 using Homebrew or the Qt Online installer:

    **Option A: Homebrew**
    ```
    brew install qt@6
    export QT6_ROOT_DIR=$(brew --prefix qt@6)
    ```

    **Option B: Qt Online installer (recommended if Homebrew Qt lacks needed modules)**
    ```
    wget https://download.qt.io/official_releases/online_installers/qt-unified-mac-x64-online.dmg
    # Mount DMG and run installer, install Qt 6.8.3 with required modules
    export QT6_ROOT_DIR=$HOME/Qt/6.8.3/macos
    ```

1. Set your environment variables:
    ```
    export OPENSSL_ROOT_DIR=$(brew --prefix openssl@3)
    export PATH=$QT6_ROOT_DIR/bin:$PATH
    export QML_IMPORT_PATH=$QT6_ROOT_DIR/qml
    ```

1. Configure and build:
    ```
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBEAM_HW_WALLET=Off
    cmake --build build --parallel 4
    ```

1. Use `cpack` to get a `.dmg` file:
    ```
    cd build
    cpack
    ```

1. You'll find binaries in `build/ui/`.

# Common Issues and Solutions

## Windows build warnings

- **QtPositioning Plugin Warning**: If you see warnings about `qtposition_nmea` plugin missing `Qt6SerialPort.dll`, either:
  - Install the QtSerialPort module via Qt Maintenance Tool, or
  - Ignore the warning — it does not affect functionality.

## Linux package availability

- Distro repositories may provide an incomplete Qt module set for this project.
- If `find_package(Qt6 ...)` fails for `HttpServer`, `Core5Compat`, or `WebChannel`, install Qt via the Qt Online Installer and set `QT6_ROOT_DIR`.

## macOS paths

- Typical `QT6_ROOT_DIR` values:
  - Homebrew: `$(brew --prefix qt@6)`
  - Qt Online Installer: `$HOME/Qt/6.8.3/macos`

## Build configuration notes

- Use out-of-source builds (`-S . -B build`).
- CMake can detect Qt automatically, but setting `QT6_ROOT_DIR` is recommended for reproducibility.

## Environment variables summary

```bash
# Windows (PowerShell)
$env:QT6_ROOT_DIR = "C:\Qt\6.8.3\msvc2022_64"
$env:QML_IMPORT_PATH = "$env:QT6_ROOT_DIR\qml"

# Linux
export QT6_ROOT_DIR=$HOME/Qt/6.8.3/gcc_64
export QML_IMPORT_PATH=$QT6_ROOT_DIR/qml

# macOS
export QT6_ROOT_DIR=$(brew --prefix qt@6)          # Homebrew
# export QT6_ROOT_DIR=$HOME/Qt/6.8.3/macos         # Qt Online Installer
export QML_IMPORT_PATH=$QT6_ROOT_DIR/qml
```

# Supported Platforms Summary

## Minimum supported versions (matching CI/CD)

- **Windows**: Windows 10 (latest updates) / Windows 11 / Windows Server 2022
- **Linux**: Ubuntu 22.04+ LTS (recommended)
- **Fedora**: Fedora 39+ (recommended)
- **macOS**: macOS 15+ (Sequoia)

## Qt6 requirements

- **Version**: Qt 6.8.3 (recommended, matches CI/CD)
- **Required modules**: Core, Gui, Widgets, Qml, Quick, QuickControls2, Svg, WebEngineQuick, WebEngineWidgets, WebChannel, Core5Compat, HttpServer
- **Additional modules**: QtShaderTools, QtWebSockets (installed in CI)
- **Optional modules**: QtPositioning, QtSerialPort (cause warnings if missing)

## Quick start commands

These are minimal commands for experienced developers. They match the CI/CD environment but omit some production flags for simplicity.

### Ubuntu 22.04

```bash
sudo apt install build-essential cmake git libssl-dev curl
# Install Qt 6.8.3 with required modules via Qt Online Installer
export QT6_ROOT_DIR=$HOME/Qt/6.8.3/gcc_64
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBEAM_HW_WALLET=Off
cmake --build build --parallel 4
```

### Windows 11

```powershell
choco install openssl --version=3.6.1 -y
# Install Qt 6.8.3 with required modules
$env:QT6_ROOT_DIR = "C:\Qt\6.8.3\msvc2022_64"
$env:OPENSSL_ROOT_DIR = "C:\Program Files\OpenSSL-Win64"  # or your OpenSSL path
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBEAM_HW_WALLET=Off -DOPENSSL_ROOT_DIR="$env:OPENSSL_ROOT_DIR"
cmake --build build --config Release --parallel 4
```

### macOS 15

```bash
brew install qt@6 openssl@3 cmake git boost
export QT6_ROOT_DIR=$(brew --prefix qt@6)
export OPENSSL_ROOT_DIR=$(brew --prefix openssl@3)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBEAM_HW_WALLET=Off
cmake --build build --parallel 4
```

## Build output

After a successful build, you will find:

- **GUI Wallet**: `build/ui/BeamWallet` (Linux), `build/ui/RelWithDebInfo/Beam Wallet.exe` (Windows, multi-config generator), or `build/ui/Beam Wallet.app` (macOS)
- **Configuration**: `build/ui/beam-wallet.cfg` (copied during packaging/deploy steps)
- **DApps**: `build/ui/apps/` directory and `build/ui/dapps_store_app.wasm`
