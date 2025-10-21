## Installing `fastfetch` without `sudo`

I am on an Ubuntu 22.04 workstation at my lab where I do not have `sudo` permissions. Here is a guide on how to install `fastfetch` (the now best option since [`neofetch`](https://github.com/dylanaraps/neofetch) has been discontinued).

### Step 1: Clone the GitHub repository.

```
$ git clone https://github.com/fastfetch-cli/fastfetch.git
Cloning into 'fastfetch'...
remote: Enumerating objects: 52802, done.
remote: Counting objects: 100% (1496/1496), done.
remote: Compressing objects: 100% (654/654), done.
remote: Total 52802 (delta 1154), reused 858 (delta 842), pack-reused 51306 (from 4)
Receiving objects: 100% (52802/52802), 13.82 MiB | 19.44 MiB/s, done.
Resolving deltas: 100% (36921/36921), done.
```

### Step 2: Install Rust dependencies

See command here: https://rustup.rs/. Run this command and then enter `y`.

```
$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
info: downloading installer
warn: It looks like you have an existing installation of Rust at:
warn: /usr/bin
warn: It is recommended that rustup be the primary Rust installation.
warn: Otherwise you may have confusion unless you are careful with your PATH.
warn: If you are sure that you want both rustup and your already installed Rust
warn: then please reply `y' or `yes' or set RUSTUP_INIT_SKIP_PATH_CHECK to yes
warn: or pass `-y' to ignore all ignorable checks.
error: cannot install while Rust is installed

Continue? (y/N) y


Welcome to Rust!

This will download and install the official compiler for the Rust
programming language, and its package manager, Cargo.

Rustup metadata and toolchains will be installed into the Rustup
home directory, located at:

  /localhome/kabhishe/.rustup

This can be modified with the RUSTUP_HOME environment variable.

The Cargo home directory is located at:

  /localhome/kabhishe/.cargo

This can be modified with the CARGO_HOME environment variable.

The cargo, rustc, rustup and other commands will be added to
Cargo's bin directory, located at:

  /localhome/kabhishe/.cargo/bin

This path will then be added to your PATH environment variable by
modifying the profile files located at:

  /localhome/kabhishe/.profile
  /localhome/kabhishe/.bashrc

Run 'module avail' to get access to CUDA, Tensorflow and other software, then
'module load' your choice. Details:
https://sfu.teamdynamix.com/TDClient/255/ITServices/KB/ArticleDet?ID=3930

/.zshenv

You can uninstall at any time with rustup self uninstall and
these changes will be reverted.

Current installation options:


   default host triple: x86_64-unknown-linux-gnu
     default toolchain: stable (default)
               profile: default
  modify PATH variable: yes

1) Proceed with standard installation (default - just press enter)
2) Customize installation
3) Cancel installation
>

info: profile set to 'default'
info: default host triple is x86_64-unknown-linux-gnu
info: syncing channel updates for 'stable-x86_64-unknown-linux-gnu'
info: latest update on 2025-09-18, rust version 1.90.0 (1159e78c4 2025-09-14)
info: downloading component 'cargo'
info: downloading component 'clippy'
info: downloading component 'rust-docs'
info: downloading component 'rust-std'
info: downloading component 'rustc'
 78.7 MiB /  78.7 MiB (100 %)  33.4 MiB/s in  2s         
info: downloading component 'rustfmt'
info: installing component 'cargo'
info: installing component 'clippy'
info: installing component 'rust-docs'
info: installing component 'rust-std'
 27.8 MiB /  27.8 MiB (100 %)  25.7 MiB/s in  1s         
info: installing component 'rustc'
 78.7 MiB /  78.7 MiB (100 %)  27.6 MiB/s in  2s         
info: installing component 'rustfmt'
info: default toolchain set to 'stable-x86_64-unknown-linux-gnu'

  stable-x86_64-unknown-linux-gnu installed - rustc 1.90.0 (1159e78c4 2025-09-14)


Rust is installed now. Great!

To get started you may need to restart your current shell.
This would reload your PATH environment variable to include
Cargo's bin directory ($HOME/.cargo/bin).

To configure your current shell, you need to source
the corresponding env file under $HOME/.cargo.

This is usually done by running one of the following (note the leading DOT):
. "$HOME/.cargo/env"            # For sh/bash/zsh/ash/dash/pdksh
source "$HOME/.cargo/env.fish"  # For fish
source $"($nu.home-path)/.cargo/env.nu"  # For nushell
```

### Step 3: Build `fastfetch`

Navigate to the `fastfetch` directory (where the GitHub repository was cloned):

```
$ cd fastfetch
```

Then follow the instructions here: https://github.com/fastfetch-cli/fastfetch/wiki/Building.

```
$ mkdir -p build

$ cd build/

$ cmake ..
-- The C compiler identification is GNU 11.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Build for system processor: amd64
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE  
-- Found PkgConfig: /usr/bin/pkg-config (found version "0.29.2") 
-- Build type: RelWithDebInfo
-- Threads type: pthread
-- The CXX compiler identification is GNU 11.4.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Enabling LTO
-- Target dirs: ROOT="" USR="/usr" HOME="/home" ETC="/etc"
-- Found Python: /usr/bin/python3.10 (found version "3.10.12") found components: Interpreter 
-- Minifying 'help.json'
-- Generating 'fastfetch.1'
-- Enabling DirectX headers for WSL
-- Looking for wcwidth
-- Looking for wcwidth - found
-- Looking for pipe2
-- Looking for pipe2 - found
-- Library: found VULKAN
-- Library: found WAYLAND
-- Library: missing: XCB_RANDR
-- Library: found XRANDR
-- Library: found DRM
-- Library: found DRM_AMDGPU
-- Library: found GIO
-- Library: missing: DCONF
-- Library: found DBUS
-- Library: found SQLITE3
-- Library: missing: RPM
-- Library: missing: IMAGEMAGICK7
-- Library: missing: IMAGEMAGICK6
-- Library: found ZLIB
-- Library: missing: CHAFA
-- Library: found EGL
-- Library: found GLX
-- Library: found OPENCL
-- Library: found PULSE
-- Library: missing: DDCUTIL
-- Library: missing: ELF
-- Library: missing: DIRECTX_HEADERS
-- Looking for linux/videodev2.h
-- Looking for linux/videodev2.h - found
-- Looking for linux/wireless.h
-- Looking for linux/wireless.h - found
-- Looking for utmpx.h
-- Looking for utmpx.h - found
-- Looking for wordexp.h
-- Looking for wordexp.h - found
-- Looking for pthread_np.h
-- Looking for pthread_np.h - not found
-- Looking for pthread_timedjoin_np
-- Looking for pthread_timedjoin_np - found
-- Disabled package managers: WINGET
-- found glibc 2.35
-- Configuring done
-- Generating done
-- Build files have been written to: /localhome/kabhishe/Installations/fastfetch/build

$ cmake --build . --target fastfetch
[  1%] Building C object CMakeFiles/libfastfetch.dir/src/common/commandoption.c.o
[  1%] Building C object CMakeFiles/libfastfetch.dir/src/common/duration.c.o
[  2%] Building C object CMakeFiles/libfastfetch.dir/src/common/font.c.o
[  2%] Building C object CMakeFiles/libfastfetch.dir/src/common/format.c.o
[  3%] Building C object CMakeFiles/libfastfetch.dir/src/common/frequency.c.o
[  3%] Building C object CMakeFiles/libfastfetch.dir/src/common/init.c.o
[  3%] Building C object CMakeFiles/libfastfetch.dir/src/common/jsonconfig.c.o
[  4%] Building C object CMakeFiles/libfastfetch.dir/src/common/library.c.o
[  4%] Building C object CMakeFiles/libfastfetch.dir/src/common/modules.c.o
[  5%] Building C object CMakeFiles/libfastfetch.dir/src/common/netif/netif.c.o
[  5%] Building C object CMakeFiles/libfastfetch.dir/src/common/networking/networking_common.c.o
[  6%] Building C object CMakeFiles/libfastfetch.dir/src/common/option.c.o
[  6%] Building C object CMakeFiles/libfastfetch.dir/src/common/parsing.c.o
[  7%] Building C object CMakeFiles/libfastfetch.dir/src/common/percent.c.o
[  7%] Building C object CMakeFiles/libfastfetch.dir/src/common/printing.c.o
[  7%] Building C object CMakeFiles/libfastfetch.dir/src/common/properties.c.o
[  8%] Building C object CMakeFiles/libfastfetch.dir/src/common/settings.c.o
[  8%] Building C object CMakeFiles/libfastfetch.dir/src/common/size.c.o
[  9%] Building C object CMakeFiles/libfastfetch.dir/src/common/temps.c.o
[  9%] Building C object CMakeFiles/libfastfetch.dir/src/common/time.c.o
[ 10%] Building C object CMakeFiles/libfastfetch.dir/src/detection/bluetoothradio/bluetoothradio.c.o
[ 10%] Building C object CMakeFiles/libfastfetch.dir/src/detection/bootmgr/bootmgr.c.o
[ 11%] Building C object CMakeFiles/libfastfetch.dir/src/detection/chassis/chassis.c.o
[ 11%] Building C object CMakeFiles/libfastfetch.dir/src/detection/cpu/cpu.c.o
[ 11%] Building C object CMakeFiles/libfastfetch.dir/src/detection/cpuusage/cpuusage.c.o
[ 12%] Building C object CMakeFiles/libfastfetch.dir/src/detection/disk/disk.c.o
[ 12%] Building C object CMakeFiles/libfastfetch.dir/src/detection/diskio/diskio.c.o
[ 13%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/displayserver.c.o
[ 13%] Building C object CMakeFiles/libfastfetch.dir/src/detection/editor/editor.c.o
[ 14%] Building C object CMakeFiles/libfastfetch.dir/src/detection/font/font.c.o
[ 14%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu.c.o
[ 15%] Building C object CMakeFiles/libfastfetch.dir/src/detection/media/media.c.o
[ 15%] Building C object CMakeFiles/libfastfetch.dir/src/detection/netio/netio.c.o
[ 15%] Building C object CMakeFiles/libfastfetch.dir/src/detection/opencl/opencl.c.o
[ 16%] Building C object CMakeFiles/libfastfetch.dir/src/detection/opengl/opengl_shared.c.o
[ 16%] Building C object CMakeFiles/libfastfetch.dir/src/detection/os/os.c.o
[ 17%] Building C object CMakeFiles/libfastfetch.dir/src/detection/packages/packages.c.o
[ 17%] Building C object CMakeFiles/libfastfetch.dir/src/detection/physicalmemory/physicalmemory.c.o
[ 18%] Building C object CMakeFiles/libfastfetch.dir/src/detection/publicip/publicip.c.o
[ 18%] Building C object CMakeFiles/libfastfetch.dir/src/detection/terminaltheme/terminaltheme.c.o
[ 19%] Building C object CMakeFiles/libfastfetch.dir/src/detection/terminalfont/terminalfont.c.o
[ 19%] Building C object CMakeFiles/libfastfetch.dir/src/detection/terminalshell/terminalshell.c.o
[ 19%] Building C object CMakeFiles/libfastfetch.dir/src/detection/version/version.c.o
[ 20%] Building C object CMakeFiles/libfastfetch.dir/src/detection/vulkan/vulkan.c.o
[ 20%] Building C object CMakeFiles/libfastfetch.dir/src/detection/weather/weather.c.o
[ 21%] Building C object CMakeFiles/libfastfetch.dir/src/logo/builtin.c.o
[ 21%] Building C object CMakeFiles/libfastfetch.dir/src/logo/image/im6.c.o
[ 22%] Building C object CMakeFiles/libfastfetch.dir/src/logo/image/im7.c.o
[ 22%] Building C object CMakeFiles/libfastfetch.dir/src/logo/image/image.c.o
[ 23%] Building C object CMakeFiles/libfastfetch.dir/src/logo/logo.c.o
[ 23%] Building C object CMakeFiles/libfastfetch.dir/src/modules/battery/battery.c.o
[ 24%] Building C object CMakeFiles/libfastfetch.dir/src/modules/bios/bios.c.o
[ 24%] Building C object CMakeFiles/libfastfetch.dir/src/modules/bluetooth/bluetooth.c.o
[ 24%] Building C object CMakeFiles/libfastfetch.dir/src/modules/bluetoothradio/bluetoothradio.c.o
[ 25%] Building C object CMakeFiles/libfastfetch.dir/src/modules/board/board.c.o
[ 25%] Building C object CMakeFiles/libfastfetch.dir/src/modules/bootmgr/bootmgr.c.o
[ 26%] Building C object CMakeFiles/libfastfetch.dir/src/modules/brightness/brightness.c.o
[ 26%] Building C object CMakeFiles/libfastfetch.dir/src/modules/break/break.c.o
[ 27%] Building C object CMakeFiles/libfastfetch.dir/src/modules/btrfs/btrfs.c.o
[ 27%] Building C object CMakeFiles/libfastfetch.dir/src/modules/camera/camera.c.o
[ 28%] Building C object CMakeFiles/libfastfetch.dir/src/modules/chassis/chassis.c.o
[ 28%] Building C object CMakeFiles/libfastfetch.dir/src/modules/colors/colors.c.o
[ 28%] Building C object CMakeFiles/libfastfetch.dir/src/modules/cpu/cpu.c.o
[ 29%] Building C object CMakeFiles/libfastfetch.dir/src/modules/cpucache/cpucache.c.o
[ 29%] Building C object CMakeFiles/libfastfetch.dir/src/modules/cpuusage/cpuusage.c.o
[ 30%] Building C object CMakeFiles/libfastfetch.dir/src/modules/cursor/cursor.c.o
[ 30%] Building C object CMakeFiles/libfastfetch.dir/src/modules/custom/custom.c.o
[ 31%] Building C object CMakeFiles/libfastfetch.dir/src/modules/command/command.c.o
[ 31%] Building C object CMakeFiles/libfastfetch.dir/src/modules/datetime/datetime.c.o
[ 32%] Building C object CMakeFiles/libfastfetch.dir/src/modules/de/de.c.o
[ 32%] Building C object CMakeFiles/libfastfetch.dir/src/modules/disk/disk.c.o
[ 32%] Building C object CMakeFiles/libfastfetch.dir/src/modules/diskio/diskio.c.o
[ 33%] Building C object CMakeFiles/libfastfetch.dir/src/modules/dns/dns.c.o
[ 33%] Building C object CMakeFiles/libfastfetch.dir/src/modules/editor/editor.c.o
[ 34%] Building C object CMakeFiles/libfastfetch.dir/src/modules/font/font.c.o
[ 34%] Building C object CMakeFiles/libfastfetch.dir/src/modules/gpu/gpu.c.o
[ 35%] Building C object CMakeFiles/libfastfetch.dir/src/modules/host/host.c.o
[ 35%] Building C object CMakeFiles/libfastfetch.dir/src/modules/icons/icons.c.o
[ 36%] Building C object CMakeFiles/libfastfetch.dir/src/modules/initsystem/initsystem.c.o
[ 36%] Building C object CMakeFiles/libfastfetch.dir/src/modules/gamepad/gamepad.c.o
[ 36%] Building C object CMakeFiles/libfastfetch.dir/src/modules/kernel/kernel.c.o
[ 37%] Building C object CMakeFiles/libfastfetch.dir/src/modules/keyboard/keyboard.c.o
[ 37%] Building C object CMakeFiles/libfastfetch.dir/src/modules/lm/lm.c.o
[ 38%] Building C object CMakeFiles/libfastfetch.dir/src/modules/loadavg/loadavg.c.o
[ 38%] Building C object CMakeFiles/libfastfetch.dir/src/modules/locale/locale.c.o
[ 39%] Building C object CMakeFiles/libfastfetch.dir/src/modules/localip/localip.c.o
[ 39%] Building C object CMakeFiles/libfastfetch.dir/src/modules/memory/memory.c.o
[ 40%] Building C object CMakeFiles/libfastfetch.dir/src/modules/monitor/monitor.c.o
[ 40%] Building C object CMakeFiles/libfastfetch.dir/src/modules/netio/netio.c.o
[ 40%] Building C object CMakeFiles/libfastfetch.dir/src/modules/opencl/opencl.c.o
[ 41%] Building C object CMakeFiles/libfastfetch.dir/src/modules/opengl/opengl.c.o
[ 41%] Building C object CMakeFiles/libfastfetch.dir/src/modules/os/os.c.o
[ 42%] Building C object CMakeFiles/libfastfetch.dir/src/modules/packages/packages.c.o
[ 42%] Building C object CMakeFiles/libfastfetch.dir/src/modules/physicaldisk/physicaldisk.c.o
[ 43%] Building C object CMakeFiles/libfastfetch.dir/src/modules/physicalmemory/physicalmemory.c.o
[ 43%] Building C object CMakeFiles/libfastfetch.dir/src/modules/processes/processes.c.o
[ 44%] Building C object CMakeFiles/libfastfetch.dir/src/modules/player/player.c.o
[ 44%] Building C object CMakeFiles/libfastfetch.dir/src/modules/poweradapter/poweradapter.c.o
[ 44%] Building C object CMakeFiles/libfastfetch.dir/src/modules/publicip/publicip.c.o
[ 45%] Building C object CMakeFiles/libfastfetch.dir/src/modules/display/display.c.o
[ 45%] Building C object CMakeFiles/libfastfetch.dir/src/modules/separator/separator.c.o
[ 46%] Building C object CMakeFiles/libfastfetch.dir/src/modules/shell/shell.c.o
[ 46%] Building C object CMakeFiles/libfastfetch.dir/src/modules/sound/sound.c.o
[ 47%] Building C object CMakeFiles/libfastfetch.dir/src/modules/swap/swap.c.o
[ 47%] Building C object CMakeFiles/libfastfetch.dir/src/modules/media/media.c.o
[ 48%] Building C object CMakeFiles/libfastfetch.dir/src/modules/mouse/mouse.c.o
[ 48%] Building C object CMakeFiles/libfastfetch.dir/src/modules/terminal/terminal.c.o
[ 49%] Building C object CMakeFiles/libfastfetch.dir/src/modules/terminaltheme/terminaltheme.c.o
[ 49%] Building C object CMakeFiles/libfastfetch.dir/src/modules/terminalfont/terminalfont.c.o
[ 49%] Building C object CMakeFiles/libfastfetch.dir/src/modules/terminalsize/terminalsize.c.o
[ 50%] Building C object CMakeFiles/libfastfetch.dir/src/modules/theme/theme.c.o
[ 50%] Building C object CMakeFiles/libfastfetch.dir/src/modules/title/title.c.o
[ 51%] Building C object CMakeFiles/libfastfetch.dir/src/modules/tpm/tpm.c.o
[ 51%] Building C object CMakeFiles/libfastfetch.dir/src/modules/uptime/uptime.c.o
[ 52%] Building C object CMakeFiles/libfastfetch.dir/src/modules/users/users.c.o
[ 52%] Building C object CMakeFiles/libfastfetch.dir/src/modules/version/version.c.o
[ 53%] Building C object CMakeFiles/libfastfetch.dir/src/modules/vulkan/vulkan.c.o
[ 53%] Building C object CMakeFiles/libfastfetch.dir/src/modules/wallpaper/wallpaper.c.o
[ 53%] Building C object CMakeFiles/libfastfetch.dir/src/modules/weather/weather.c.o
[ 54%] Building C object CMakeFiles/libfastfetch.dir/src/modules/wifi/wifi.c.o
[ 54%] Building C object CMakeFiles/libfastfetch.dir/src/modules/wm/wm.c.o
[ 55%] Building C object CMakeFiles/libfastfetch.dir/src/modules/wmtheme/wmtheme.c.o
[ 55%] Building C object CMakeFiles/libfastfetch.dir/src/modules/zpool/zpool.c.o
[ 56%] Building C object CMakeFiles/libfastfetch.dir/src/options/display.c.o
[ 56%] Building C object CMakeFiles/libfastfetch.dir/src/options/logo.c.o
[ 57%] Building C object CMakeFiles/libfastfetch.dir/src/options/general.c.o
[ 57%] Building C object CMakeFiles/libfastfetch.dir/src/util/edidHelper.c.o
[ 57%] Building C object CMakeFiles/libfastfetch.dir/src/util/base64.c.o
[ 58%] Building C object CMakeFiles/libfastfetch.dir/src/util/FFlist.c.o
[ 58%] Building C object CMakeFiles/libfastfetch.dir/src/util/FFstrbuf.c.o
[ 59%] Building C object CMakeFiles/libfastfetch.dir/src/util/kmod.c.o
[ 59%] Building C object CMakeFiles/libfastfetch.dir/src/util/path.c.o
[ 60%] Building C object CMakeFiles/libfastfetch.dir/src/util/platform/FFPlatform.c.o
[ 60%] Building C object CMakeFiles/libfastfetch.dir/src/util/smbiosHelper.c.o
[ 61%] Building C object CMakeFiles/libfastfetch.dir/src/common/dbus.c.o
[ 61%] Building C object CMakeFiles/libfastfetch.dir/src/common/io/io_unix.c.o
[ 61%] Building C object CMakeFiles/libfastfetch.dir/src/common/netif/netif_linux.c.o
[ 62%] Building C object CMakeFiles/libfastfetch.dir/src/common/networking/networking_linux.c.o
[ 62%] Building C object CMakeFiles/libfastfetch.dir/src/common/processing_linux.c.o
[ 63%] Building C object CMakeFiles/libfastfetch.dir/src/detection/battery/battery_linux.c.o
[ 63%] Building C object CMakeFiles/libfastfetch.dir/src/detection/bios/bios_linux.c.o
[ 64%] Building C object CMakeFiles/libfastfetch.dir/src/detection/board/board_linux.c.o
[ 64%] Building C object CMakeFiles/libfastfetch.dir/src/detection/bootmgr/bootmgr_linux.c.o
[ 65%] Building C object CMakeFiles/libfastfetch.dir/src/detection/brightness/brightness_linux.c.o
[ 65%] Building C object CMakeFiles/libfastfetch.dir/src/detection/btrfs/btrfs_linux.c.o
[ 65%] Building C object CMakeFiles/libfastfetch.dir/src/detection/chassis/chassis_linux.c.o
[ 66%] Building C object CMakeFiles/libfastfetch.dir/src/detection/cpu/cpu_linux.c.o
[ 66%] Building C object CMakeFiles/libfastfetch.dir/src/detection/cpucache/cpucache_linux.c.o
[ 67%] Building C object CMakeFiles/libfastfetch.dir/src/detection/cpuusage/cpuusage_linux.c.o
[ 67%] Building C object CMakeFiles/libfastfetch.dir/src/detection/cursor/cursor_linux.c.o
[ 68%] Building C object CMakeFiles/libfastfetch.dir/src/detection/bluetooth/bluetooth_linux.c.o
[ 68%] Building C object CMakeFiles/libfastfetch.dir/src/detection/bluetoothradio/bluetoothradio_linux.c.o
[ 69%] Building C object CMakeFiles/libfastfetch.dir/src/detection/disk/disk_linux.c.o
[ 69%] Building C object CMakeFiles/libfastfetch.dir/src/detection/dns/dns_linux.c.o
[ 69%] Building C object CMakeFiles/libfastfetch.dir/src/detection/physicaldisk/physicaldisk_linux.c.o
[ 70%] Building C object CMakeFiles/libfastfetch.dir/src/detection/physicalmemory/physicalmemory_linux.c.o
[ 70%] Building C object CMakeFiles/libfastfetch.dir/src/detection/diskio/diskio_linux.c.o
[ 71%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/displayserver_linux.c.o
[ 71%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/common.c.o
[ 72%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/drm.c.o
[ 72%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/wayland.c.o
[ 73%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/global-output.c.o
[ 73%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/zwlr-output.c.o
[ 74%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/kde-output.c.o
[ 74%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/wlr-output-management-unstable-v1-protocol.c.o
[ 74%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/kde-output-device-v2-protocol.c.o
[ 75%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/kde-output-order-v1-protocol.c.o
[ 75%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wayland/xdg-output-unstable-v1-protocol.c.o
[ 76%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/wmde.c.o
[ 76%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/xcb.c.o
[ 77%] Building C object CMakeFiles/libfastfetch.dir/src/detection/displayserver/linux/xlib.c.o
[ 77%] Building C object CMakeFiles/libfastfetch.dir/src/detection/font/font_linux.c.o
[ 78%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu_linux.c.o
[ 78%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu_drm.c.o
[ 78%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu_pci.c.o
[ 79%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gtk_qt/gtk.c.o
[ 79%] Building C object CMakeFiles/libfastfetch.dir/src/detection/host/host_linux.c.o
[ 80%] Building C object CMakeFiles/libfastfetch.dir/src/detection/host/host_mac.c.o
[ 80%] Building C object CMakeFiles/libfastfetch.dir/src/detection/icons/icons_linux.c.o
[ 81%] Building C object CMakeFiles/libfastfetch.dir/src/detection/initsystem/initsystem_linux.c.o
[ 81%] Building C object CMakeFiles/libfastfetch.dir/src/detection/keyboard/keyboard_linux.c.o
[ 82%] Building C object CMakeFiles/libfastfetch.dir/src/detection/libc/libc_linux.c.o
[ 82%] Building C object CMakeFiles/libfastfetch.dir/src/detection/lm/lm_linux.c.o
[ 82%] Building C object CMakeFiles/libfastfetch.dir/src/detection/loadavg/loadavg_linux.c.o
[ 83%] Building C object CMakeFiles/libfastfetch.dir/src/detection/locale/locale_linux.c.o
[ 83%] Building C object CMakeFiles/libfastfetch.dir/src/detection/localip/localip_linux.c.o
[ 84%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gamepad/gamepad_linux.c.o
[ 84%] Building C object CMakeFiles/libfastfetch.dir/src/detection/media/media_linux.c.o
[ 85%] Building C object CMakeFiles/libfastfetch.dir/src/detection/memory/memory_linux.c.o
[ 85%] Building C object CMakeFiles/libfastfetch.dir/src/detection/mouse/mouse_linux.c.o
[ 86%] Building C object CMakeFiles/libfastfetch.dir/src/detection/netio/netio_linux.c.o
[ 86%] Building C object CMakeFiles/libfastfetch.dir/src/detection/opengl/opengl_linux.c.o
[ 86%] Building C object CMakeFiles/libfastfetch.dir/src/detection/os/os_linux.c.o
[ 87%] Building C object CMakeFiles/libfastfetch.dir/src/detection/packages/packages_linux.c.o
[ 87%] Building C object CMakeFiles/libfastfetch.dir/src/detection/packages/packages_nix.c.o
[ 88%] Building C object CMakeFiles/libfastfetch.dir/src/detection/poweradapter/poweradapter_linux.c.o
[ 88%] Building C object CMakeFiles/libfastfetch.dir/src/detection/processes/processes_linux.c.o
[ 89%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gtk_qt/qt.c.o
[ 89%] Building C object CMakeFiles/libfastfetch.dir/src/detection/sound/sound_linux.c.o
[ 90%] Building C object CMakeFiles/libfastfetch.dir/src/detection/swap/swap_linux.c.o
[ 90%] Building C object CMakeFiles/libfastfetch.dir/src/detection/terminalfont/terminalfont_linux.c.o
[ 90%] Building C object CMakeFiles/libfastfetch.dir/src/detection/terminalshell/terminalshell_linux.c.o
[ 91%] Building C object CMakeFiles/libfastfetch.dir/src/detection/terminalsize/terminalsize_linux.c.o
[ 91%] Building C object CMakeFiles/libfastfetch.dir/src/detection/theme/theme_linux.c.o
[ 92%] Building C object CMakeFiles/libfastfetch.dir/src/detection/tpm/tpm_linux.c.o
[ 92%] Building C object CMakeFiles/libfastfetch.dir/src/detection/uptime/uptime_linux.c.o
[ 93%] Building C object CMakeFiles/libfastfetch.dir/src/detection/users/users_linux.c.o
[ 93%] Building C object CMakeFiles/libfastfetch.dir/src/detection/wallpaper/wallpaper_linux.c.o
[ 94%] Building C object CMakeFiles/libfastfetch.dir/src/detection/wifi/wifi_linux.c.o
[ 94%] Building C object CMakeFiles/libfastfetch.dir/src/detection/wm/wm_linux.c.o
[ 94%] Building C object CMakeFiles/libfastfetch.dir/src/detection/de/de_linux.c.o
[ 95%] Building C object CMakeFiles/libfastfetch.dir/src/detection/wmtheme/wmtheme_linux.c.o
[ 95%] Building C object CMakeFiles/libfastfetch.dir/src/detection/camera/camera_linux.c.o
[ 96%] Building C object CMakeFiles/libfastfetch.dir/src/detection/zpool/zpool_linux.c.o
[ 96%] Building C object CMakeFiles/libfastfetch.dir/src/util/platform/FFPlatform_unix.c.o
[ 97%] Building C object CMakeFiles/libfastfetch.dir/src/util/binary_linux.c.o
[ 97%] Building CXX object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu_wsl.cpp.o
[ 98%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu_nvidia.c.o
[ 98%] Building C object CMakeFiles/libfastfetch.dir/src/detection/gpu/gpu_mthreads.c.o
[100%] Building C object CMakeFiles/libfastfetch.dir/src/3rdparty/yyjson/yyjson.c.o
[100%] Built target libfastfetch
[100%] Building C object CMakeFiles/fastfetch.dir/src/fastfetch.c.o
[100%] Linking C executable fastfetch
lto-wrapper: warning: using serial compilation of 26 LTRANS jobs
[100%] Built target fastfetch

$ ls
CMakeCache.txt       CPackSourceConfig.cmake  fastfetch_datatext.h
CMakeFiles           fastfetch                logo_builtin.h
cmake_install.cmake  fastfetch.1              Makefile
CPackConfig.cmake    fastfetch_config.h
```

### Step 4: Verify installation

```
$ ./fastfetch 
                             ....              kabhishe@cs-mial-65
              .',:clooo:  .:looooo:.           -------------------
           .;looooooooc  .oooooooooo'          OS: Ubuntu 22.04.5 LTS (Jammy Je4
        .;looooool:,''.  :ooooooooooc          Host: Precision 3680
       ;looool;.         'oooooooooo,          Kernel: Linux 6.8.0-52-generic
      ;clool'             .cooooooc.  ,,       Uptime: 3 days, 18 hours, 43 mins
         ...                ......  .:oo,      Packages: 4191 (dpkg), 8 (snap)
  .;clol:,.                        .loooo'     Shell: bash 5.1.16
 :ooooooooo,                        'ooool     Display (DELL P2412H): 1920x1080]
'ooooooooooo.                        loooo.    DE: GNOME 42.9
'ooooooooool                         coooo.    WM: Mutter (X11)
 ,loooooooc.                        .loooo.    WM Theme: Yaru-dark
   .,;;;'.                          ;ooooc     Theme: Yaru-dark [GTK2/3/4]
       ...                         ,ooool.     Icons: Yaru [GTK2/3/4]
    .cooooc.              ..',,'.  .cooo.      Font: Ubuntu (11pt) [GTK2/3/4]
      ;ooooo:.           ;oooooooc.  :l.       Cursor: Yaru (24px)
       .coooooc,..      coooooooooo.           Terminal: GNOME Terminal 3.44.0
         .:ooooooolc:. .ooooooooooo'           Terminal Font: Ubuntu Mono (13pt)
           .':loooooo;  ,oooooooooc            CPU: Intel(R) Core(TM) i9-14900Kz
               ..';::c'  .;loooo:'             GPU 1: NVIDIA Device 2684 (VGA c)
                                               GPU 2: Intel Device A780 @ 1.65 ]
                                               Memory: 11.54 GiB / 62.49 GiB (1)
                                               Swap: 0 B / 192.00 GiB (0%)
                                               Disk (/): 84.54 GiB / 126.90 GiB4
                                               Disk (/local-scratch): 414.10 Gi4
                                               Disk (/local-scratch2): 2.59 GiB4
                                               Local IP (enp0s31f6): 142.58.23.4
                                               Locale: en_US.UTF-8

                                                                       
                                                                       
```
