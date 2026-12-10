# Rice-Rice-Baby
Caelestial Shell on Pop!_OS 
cd ~/Rice-Rice-Baby 2>/dev/null || { cd ~ && git clone https://github.com/Zeki46t/Rice-Rice-Baby.git && cd Rice-Rice-Baby; }
mkdir -p hypr caelestia-setup/bin
cp ~/.config/hypr/hyprland.lua hypr/
cp ~/.local/bin/caelestia-start caelestia-setup/bin/
cat > README.md <<'EOF'
# Caelestia shell on Pop!_OS 24.04 alongside COSMIC

This documents how Caelestia was installed and configured to run in a Hyprland session on Pop!_OS 24.04 (COSMIC 1.12.0). COSMIC stays the default desktop; Hyprland is an extra session chosen at the login screen.

Caelestia is not packaged for Ubuntu, so most of this is built by hand. Expect to rebuild parts of it after major updates.

## Versions used

- Pop!_OS 24.04 LTS, COSMIC 1.12.0
- Hyprland via JaKooLit's Ubuntu-Hyprland installer (24.04 branch)
- Qt 6.12.1 (installed to `~/Qt/6.12.1/gcc_64`, separate from the system Qt 6.4.2)
- Quickshell 0.3.2, built from source
- cava 0.10.7, built from source
- M3Shapes, built from source
- Caelestia shell, from `github.com/caelestia-dots/shell`

## 1. Install Hyprland alongside COSMIC

```
git clone --depth=1 -b 24.04 https://github.com/LinuxBeginnings/Ubuntu-Hyprland.git ~/Ubuntu-Hyprland
cd ~/Ubuntu-Hyprland
./install.sh
```

In the installer, select only Thunar and Bluetooth. Deselect `quickshell`, `sddm`, and `dots`. Continue without the KooL dotfiles. Log out and pick **Hyprland** at the COSMIC login screen.

## 2. Base dependencies

```
sudo apt install cmake ninja-build qt6-base-dev qt6-declarative-dev qt6-shadertools-dev \
  libdrm-dev spirv-tools pkg-config libcli11-dev qt6-multimedia-dev \
  libqalculate-dev libaubio-dev libsensors-dev libpipewire-0.3-dev meson \
  libfftw3-dev libiniparser-dev libncurses-dev libasound2-dev libpulse-dev \
  libstdc++-13-dev
```

## 3. Install Qt 6.12.1 into your home folder

Ubuntu's Qt (6.4.2) is too old for Caelestia. Install a current copy with `aqtinstall`:

```
sudo apt install python3-venv
python3 -m venv ~/qt-tools
~/qt-tools/bin/pip install aqtinstall
~/qt-tools/bin/aqt install-qt linux desktop 6.12.1 linux_gcc_64 -O ~/Qt -m qtmultimedia qtshadertools qtimageformats
```

## 4. Build cava 0.10.7 (library only)

Ubuntu's `cava` package only ships the visualizer program. Caelestia needs `libcavacore` and its header, so build the matching release from source:

```
cd ~
git clone https://github.com/karlstav/cava.git
cd cava
git worktree add ~/cava-0.10.7 0.10.7
cd ~/cava-0.10.7
cmake -B cmake-build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_POSITION_INDEPENDENT_CODE=ON
cmake --build cmake-build --target cavacore
sudo mkdir -p /usr/local/include/cava /usr/local/lib/pkgconfig
sudo cp cavacore.h /usr/local/include/cava/
sudo cp cmake-build/libcavacore.a /usr/local/lib/
```

Then create `/usr/local/lib/pkgconfig/libcava.pc`:

```
prefix=/usr/local
includedir=${prefix}/include
libdir=${prefix}/lib

Name: libcava
Description: cava core library, manually installed
Version: 0.10.7
Cflags: -I${includedir}
Libs: -L${libdir} -lcavacore -lfftw3 -lm
```

Check it with `pkg-config --modversion libcava`.

Note: cava 0.10.7 is needed because newer releases changed `cava_init`, which Caelestia doesn't match.

## 5. Build M3Shapes

```
git clone https://github.com/soramanew/m3shapes.git ~/m3shapes
cd ~/m3shapes
cmake -S . -B build -G Ninja -DCMAKE_CXX_COMPILER=g++ \
  -DCMAKE_PREFIX_PATH=$HOME/Qt/6.12.1/gcc_64 \
  -DCMAKE_INSTALL_PREFIX=$HOME/Qt/6.12.1/gcc_64
cmake --build build
cmake --install build
```

The module installs under `~/Qt/6.12.1/gcc_64/lib/qt6/qml/M3Shapes`.

## 6. Build Quickshell

```
git clone https://github.com/quickshell-mirror/quickshell.git ~/quickshell
cd ~/quickshell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DCMAKE_PREFIX_PATH=$HOME/Qt/6.12.1/gcc_64 \
  -DCRASH_HANDLER=OFF -DUSE_JEMALLOC=OFF \
  -DCMAKE_INSTALL_RPATH=$HOME/Qt/6.12.1/gcc_64/lib -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON
cmake --build build
sudo cmake --install build
```

Quickshell's crash handler needs `cpptrace`, and jemalloc is optional, so both are disabled here.

## 7. Install fonts (manual)

Ubuntu doesn't package these, so install them by hand into `~/.local/share/fonts/`:

- Rubik (fonts.google.com/specimen/Rubik)
- Material Symbols Rounded (fonts.google.com/icons)
- CaskaydiaCove Nerd Font (github.com/ryanoasis/nerd-fonts/releases)

Then run `fc-cache -f`.

## 8. Build Caelestia

```
git clone https://github.com/caelestia-dots/shell.git ~/.config/quickshell/caelestia
cd ~/.config/quickshell/caelestia
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/ \
  -DCMAKE_PREFIX_PATH=$HOME/Qt/6.12.1/gcc_64
cmake --build build
sudo cmake --install build
```

Install `libsensors-dev` if CMake reports a missing `sensors` library.

Optional settings go in `~/.config/caelestia/shell.json`. For example, to reduce the font size:

```
{
    "appearance": { "font": { "size": { "scale": 0.9 } } }
}
```

## 9. Launcher and autostart

The launcher lives in `caelestia-setup/bin/caelestia-start`. Copy it to `~/.local/bin/` and make it executable:

```
mkdir -p ~/.local/bin
cp caelestia-setup/bin/caelestia-start ~/.local/bin/
chmod +x ~/.local/bin/caelestia-start
```

It waits for Hyprland's Wayland socket, sets the Qt paths, starts `qs -c caelestia`, and retries if Qt fails early. Logs go to `~/caelestia-start.log`.

Add this line to `~/.config/hypr/hyprland.lua`, after the commented examples:

```
hl.exec_cmd("/home/YOUR_USER/.local/bin/caelestia-start")
```

Use your full home path, not `$HOME`. The Hyprland config is in `hypr/hyprland.lua` in this repo, for reference.

## 10. Monitor layout

For a second monitor above the first (here: Acer HDMI-A-2 on top, LG DP-1 below), replace the generic `hl.monitor` block in `hyprland.lua` with:

```
hl.monitor({
    output   = "HDMI-A-2",
    mode     = "1920x1080@60",
    position = "0x0",
    scale    = "1",
})

hl.monitor({
    output   = "DP-1",
    mode     = "2560x1440@120",
    position = "0x1080",
    scale    = "1",
})
```

Check your monitor names with `hyprctl monitors`. Apply with `hyprctl reload`.

## Known issues

- **Notifications:** COSMIC owns `org.freedesktop.Notifications`, so Caelestia's notification popups stay disabled while COSMIC is installed.
- **Autostart timing:** Hyprland's Wayland socket appears before it accepts clients, so the launcher waits and retries. Don't remove the retry loop.
- **Updates:** Re-check the Qt, cava, Quickshell, and M3Shapes builds after an apt upgrade or a Caelestia `git pull`. Caelestia's CMake expects specific versions.
- **Caelestia's CMake and its cava API** change over time; if the build breaks after a pull, check `cavaprovider.cpp` against the installed `cavacore.h`.

## Troubleshooting

- `caelestia-start` works from a terminal but not at login: check `~/caelestia-start.log`. A `Failed to create wl_display` line means the socket wasn't ready.
- `M3Shapes is not installed`: confirm `QML_IMPORT_PATH` includes `~/Qt/6.12.1/gcc_64/lib/qt6/qml`.
- Missing icons or wrong fonts: run `fc-list | grep -i -E "rubik|material symbols|caskaydia"`.
EOF
git add .
git commit -m "Document Caelestia install on Pop!_OS alongside COSMIC"
git push
