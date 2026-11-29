# Yocto Raspberry Pi Zero 2 W

This project creates a minimal Linux image for the Raspberry Pi Zero 2 W using Poky and the Yocto OpenEmbedded build system.

## About the Project

The Raspberry Pi Zero 2 W is based on a 64-bit ARM architecture. This workspace uses Yocto to build an operating system specifically for that hardware instead of using a prebuilt desktop distribution.

The build combines these main components:

- **Poky:** Reference distribution and build framework for Yocto.
- **BitBake:** Task and dependency execution engine.
- **meta-raspberrypi:** Board support layer for Raspberry Pi machines, kernel support, firmware, and hardware configuration.
- **build-rpi:** Local build directory containing machine configuration, enabled layers, output images, and build caches.

The intended result is a custom `core-image-minimal` image that can boot on a Raspberry Pi Zero 2 W and provide a small Linux environment.

## Workspace Structure

```text
yocto-rpi/
├── poky/
│   ├── bitbake/
│   ├── meta/
│   ├── meta-poky/
│   └── oe-init-build-env
├── meta-raspberrypi/
└── build-rpi/
    ├── conf/
    │   ├── local.conf
    │   └── bblayers.conf
    ├── tmp/
    └── sstate-cache/
```

## Build Environment

### 1. Install dependencies

Install the packages required for BitBake and software compilation on Ubuntu:

```bash
sudo apt update

sudo apt install -y \
    gawk wget git diffstat unzip texinfo \
    gcc build-essential chrpath socat cpio \
    python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping \
    python3-git python3-jinja2 \
    libegl1 libsdl1.2-dev pylint xterm \
    zstd liblz4-tool file locales
```

### 2. Create the workspace

```bash
mkdir -p ~/yocto-rpi
cd ~/yocto-rpi
```

### 3. Download Poky

```bash
git clone -b walnascar https://git.yoctoproject.org/poky.git
```

Poky provides the Yocto build tools, default metadata, and distribution reference configuration.

### 4. Download the Raspberry Pi board support layer

```bash
git clone -b walnascar https://git.yoctoproject.org/meta-raspberrypi.git
```

This layer includes machine definitions and Raspberry Pi-specific firmware, kernel, bootloader, and configuration metadata.

### 5. Initialize the build environment

```bash
cd ~/yocto-rpi/poky
source oe-init-build-env ../build-rpi
```

This script configures the BitBake environment and changes the current directory to `build-rpi`. It must be sourced in each new terminal used for building.

### 6. Configure the target machine

Set the following value in `build-rpi/conf/local.conf`:

```text
MACHINE = "raspberrypi0-2w-64"
```

Add the Raspberry Pi board support layer:

```bash
bitbake-layers add-layer ../meta-raspberrypi
```

Verify the enabled layers:

```bash
bitbake-layers show-layers
```

## Building the Image

From `build-rpi`, run:

```bash
bitbake core-image-minimal
```

A build generally performs the following work:

1. Parses recipes and configuration metadata.
2. Resolves package and task dependencies.
3. Downloads source code.
4. Cross-compiles software for the ARM target.
5. Builds the target root filesystem.
6. Packages the kernel and boot files.
7. Generates a bootable image in `tmp/deploy/images/raspberrypi0-2w-64/`.

The initial build can take several hours because it compiles the toolchain and many dependencies. Later builds are faster because Yocto stores reusable build results in its shared-state cache.

## Build Components

- **Recipes:** `.bb` files describe how software is fetched, configured, compiled, packaged, and installed.
- **Metadata:** Recipes, machine configuration, distributions, classes, and configuration files define the complete build.
- **Layers:** Independent metadata directories organize hardware support, software packages, and project-specific changes.
- **Machine configuration:** Defines the target CPU architecture and board-specific settings.
- **Cross-compilation:** The x86 build host produces ARM binaries for the Raspberry Pi target.
- **Shared-state cache:** Reuses task results to avoid recompiling unchanged software.
- **Sysroot:** Provides target headers and libraries used when configuring and compiling software for the embedded system.
