# Before build

1. Ensure that you have `git` installed
1. `beam-ui` and `beam` project use `CMake` to generate build environment. The minimal supported version of `CMake` is **3.13** 
1. Download and install `boost` library. The minimal supported version is 1.66
1. Download and install `OpenSSL` library
1. Download and install `Qt` library. Recommended version is 5.15.2

# Common part

1. Clone Beam UI sources before building and cd to the checked out folder
    ```
    sudo apt-get intstall git
    git clone https://github.com/BeamMW/beam-ui.git
    cd beam-ui
    ```

  
2. If you wish to build desktop UI for the specific version/release you should check out it first.
    ```
    git checkout <branch-name>
    ```

    `<branch-name>` could be any branch, tag or commit after release `double_doppler_4.2`. For example, if you switch to the `testnet` branch on `beam` repository you build testnet version of the wallet's UI. 

3. This project has Beam as a submodule, so, update it too.

    ```
    git submodule update --init --recursive
    ```

## Note about version
The version of `beam-ui` consists from two parts:
1. Version of beam library it was built with
1. Sequential number of the commit in `beam-ui` repository. For example, you checked out `beam-ui` repository `master` branch and this branch has `2794` commits, also you pulled `beam` submodule and it has version `5.0.8732`, in this case `beam-ui` has version `5.0.8732.2794`.

# Windows
1. Install Visual Studio >= 2017 with CMake support.
1. Download and install Boost prebuilt binaries https://sourceforge.net/projects/boost/files/boost-binaries/1.68.0/boost_1_68_0-msvc-14.1-64.exe, also add `BOOST_ROOT` to the _Environment Variables_.
1. Download and install OpenSSL prebuilt binaries https://slproweb.com/products/Win32OpenSSL.html (`Win64 OpenSSL v1.1.0h` for example) and add `OPENSSL_ROOT_DIR` to the _Environment Variables_.
1. Download and install QT 5.11 http://master.qt.io/new_archive/qt/5.11/5.11.0/qt-opensource-windows-x86-5.11.0.exe and add `QT5_ROOT_DIR` to the _Environment Variables_ (usually it looks like `.../5.11.0/msvc2017_64`), also add `QML_IMPORT_PATH` (it should look like `%QT5_ROOT_DIR%\qml`). BTW disabling system antivirus on Windows makes QT installing process much faster.
1. Add `.../qt511/5.11.1/msvc2017_64/bin` and `.../boost_1_68_0/lib64-msvc-14.1` to the _System Path_.
1. Open project folder in Visual Studio, select your target (`Release-x64` for example, if you downloaded 64bit Boost and OpenSSL) and select `CMake -> Build All`.
1. Go to `CMake -> Cache -> Open Cache Folder -> beam` (you'll find binaries in `ui/...`).

# Linux 

1. After finishing your build you'll find t`BeamWallet` (GUI wallet) in the `beam-ui/ui` folder.
1. Server instructions result only in a valid build and enable you running all the CLI tools. They are not intended to ensure that you would be able to run the UI. Desktop build instructions include additional steps to ensure that the UI can be launched.

## Ubuntu 18.04 Desktop

Instructions below are valid for a clean default Ubuntu 18.04.03 Desktop LTS install. If your're building on an aged system please check that steps 1, 2 & 4 do not overwrite/conflict with more recent versions of cmake, boost & qt that might have been installed before. You can omit cmake/boost/qt installation if you already have more recent versions.

1. Install dependencies
    ```
    sudo add-apt-repository ppa:beineri/opt-qt-5.15.2-bionic
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo add-apt-repository ppa:mhier/libboost-latest
    sudo apt-get update && sudo apt-get upgrade
    sudo apt-get install g++-9 libssl-dev curl wget git make 
    sudo apt-get install libgl1-mesa-dev zlib1g-dev libboost1.67-dev
    sudo apt-get install qt515base qt515declarative qt515svg qt515tools qt515webengine
    ```

1. Install cmake
    ```
    wget https://cmake.org/files/v3.13/cmake-3.13.0-Linux-x86_64.sh
    sudo sh ./cmake-3.13.0-Linux-x86_64.sh --skip-license --prefix=/usr
    ```

1. Go to the Beam UI project folder and start the release build
    ```
    export PATH=/opt/qt515/bin:$PATH && export CC=gcc-9 && export CXX=g++-9
    cmake -DCMAKE_BUILD_TYPE=Release -DBEAM_USE_STATIC_QT=FALSE -DBEAM_HW_WALLET=Off && make -j4
    ```

1. To be able to run the UI (BeamWallet) install additional dependencies
    ```
    sudo apt-get install qt511quick* qt511graphicaleffects
    ```

## Ubuntu 18.04 Server

Instructions below are valid for a clean default Ubuntu 18.04.03 Server LTS with all the updates applied during install. If your're building on an aged system please check that steps 1 & 2 do not overwrite/conflict with more recent versions of cmake and boost that might have been installed before. You can omit cmake/boost installation if you already have more recent versions.

1. Install dependencies
    ```
    sudo add-apt-repository ppa:beineri/opt-qt-5.11.0-bionic
    sudo add-apt-repository ppa:mhier/libboost-latest
    sudo apt-get update && sudo apt-get upgrade
    sudo apt-get install g++-8 libssl-dev curl wget git make 
    sudo apt-get install libgl1-mesa-dev zlib1g-dev libboost1.67-dev
    sudo apt-get install qt511base qt511declarative qt511svg qt511tools 
    ```

1. Install cmake
    ```
    wget https://cmake.org/files/v3.13/cmake-3.13.0-Linux-x86_64.sh
    sudo sh ./cmake-3.13.0-Linux-x86_64.sh --skip-license --prefix=/usr
    ```

1. Go to the Beam project folder and start the release build
    ```
    export PATH=/opt/qt511/bin:$PATH && export CC=gcc-8 && export CXX=g++-8
    cmake -DCMAKE_BUILD_TYPE=Release && make -j4
    ```

## Ubuntu 19.10 Server

Instructions below are valid for a default Ubuntu 19.10 Server install with updates applied during install.

1. Install dependencies
    ```
    sudo apt-get update && sudo apt-get upgrade
    sudo apt-get install g++ git make cmake libboost-all-dev zlib1g-dev
    sudo apt-get install libssl-dev qtbase5-dev qtdeclarative5-dev 
    sudo apt-get install libqt5svg5-dev qttools5-dev qt5-default
    ```

1. Go to the Beam project folder and start the release build
    ```
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ```


## Ubuntu 19.10 Desktop

Instructions below are valid for a minimal Ubuntu 19.10 Desktop install with 'update during install' option enabled.

1. Install dependencies
    ```
    sudo apt-get install g++ git make cmake libboost-all-dev zlib1g-dev
    sudo apt-get install libssl-dev qtbase5-dev qtdeclarative5-dev 
    sudo apt-get install libqt5svg5-dev qttools5-dev qt5-default
    ```

1. Go to the Beam project folder and start the release build
    ```
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ``` 
1. To be able not only to build but also to run the UI (BeamWallet) you need to install additional dependencies   
    ```
    sudo apt-get install qml-module-qt*
    ```

## CentOS 8

Instructions below are valid for a clean CentOS 8.0-1905 minimal install. If your're building on an aged install please check that step 2 does not overwrite more recent version of cmake that might have been installed before.

1. Install dependencies
    ```
    sudo dnf update
    sudo dnf config-manager --set-enabled PowerTools
    sudo dnf install git make cmake gcc-c++ libstdc++-static boost-devel 
    sudo dnf install openssl-devel tar wget qt5-qtbase-devel qt5-linguist
    sudo dnf install qt5-qtsvg-devel qt5-qtdeclarative-devel 
    ```

1. Install cmake
    ```
    wget https://cmake.org/files/v3.13/cmake-3.13.0-Linux-x86_64.sh
    sudo sh ./cmake-3.13.0-Linux-x86_64.sh --skip-license --prefix=/usr
    ```

1. Go to the beam sources folder and start the release build
    ```
    export PATH=${PATH}:/usr/lib64/qt5/bin
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ```

## Fedora 31 Workstation

Instructions below are valid for a default Fedora 31-1.9 Workstation install.

1. Install dependencies
    ```
    sudo dnf update && shutdown -r now
    sudo dnf install git make cmake gcc-c++ libstdc++-static boost-devel 
    sudo dnf install zlib-devel openssl-devel tar qt5-qtbase-devel qt5-linguist
    sudo dnf install qt5-qtsvg-devel qt5-qtdeclarative-devel 
    ```

1. Go to the Beam project folder and start the release build
    ```
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ```

1. To be able to run the UI (BeamWallet) install additional dependencies
    ```
    sudo dnf install qt5-qtquickcontrols qt5-qtquickcontrols2
    ```

## Fedora 31 Server

Instructions below are valid for a default Fedora 31-1.9 Headless Server install.

1. Install dependencies
    ```
    sudo dnf update && shutdown -r now
    sudo dnf install git make cmake gcc-c++ libstdc++-static boost-devel 
    sudo dnf install zlib-devel openssl-devel tar qt5-qtbase-devel qt5-linguist
    sudo dnf install qt5-qtsvg-devel qt5-qtdeclarative-devel 
    ```

1. Go to the Beam project folder and start the release build
    ```
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ```

# Mac
1. Install Brew Package Manager.
1. Install necessary packages using:
    ```
    brew install openssl cmake
    ```
1. Remove any existing brew installations of `qt` and `boost`:
    ```
    brew uninstall --ignore-dependencies qt boost
    ```
1. Download and install a compatible version of boost:
    ```
    curl -O https://raw.githubusercontent.com/Homebrew/homebrew-core/5da5895add2f6b9320d654dd844d4827f6876c8b/Formula/boost.rb
    brew install ./boost.rb
    ```
1. Download and install QT5.11 from the official website http://master.qt.io/new_archive/qt/5.11/5.11.0/qt-opensource-mac-x64-5.11.0.dmg
1. Set your Environment Variables by using the following:
    ```
    - export OPENSSL_ROOT_DIR="/usr/local/opt/openssl@1.1"
    - export PATH=/Users/<username>/Qt5.11.0/5.11.0/clang_64/bin:$PATH
    - export QT5_ROOT_DIR=/Users/<username>/Qt5.11.0/5.11.0/
    - export QML_IMPORT_PATH="/Users/<username>/Qt5.11.0/5.11.0/qml"
    ```
1. Go to Beam project folder and call
    ```
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ```
1. Use `cpack` to get .dmg file
1. You'll find binaries in `beam-ui/ui`subfolder.

