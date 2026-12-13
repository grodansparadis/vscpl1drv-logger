# Build and install

## Quick start

In a checkout of the repository, build it with:

```bash
cmake -S . -B build && cmake --build build
```

On Linux the driver is then `build/vscpl1drv-logger.so`. With Visual Studio
on Windows, build with `cmake --build build --config Release`; the DLL is
then `build\Release\vscpl1_loggerdrv.dll`. The sections below give the
details.

## Linux

The driver is built with CMake. The VSCP sources it needs are downloaded when
the build is configured: a pinned vscp commit, checked against its SHA256
(see `cmake/dependencies.cmake`).

```bash
sudo apt install build-essential cmake git
git clone https://github.com/grodansparadis/vscpl1drv-logger.git
cd vscpl1drv-logger
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
sudo cmake --install build
```

`-DCMAKE_BUILD_TYPE=Debug` makes a debug build. The driver is installed in
`/var/lib/vscp/drivers/level1`. `cpack -G DEB` in the `build` folder makes a
Debian package; packages of earlier versions are in the
[release section](https://github.com/grodansparadis/vscpl1drv-logger/releases).

To build against your own vscp sources instead of the download, add
`-DFETCHCONTENT_SOURCE_DIR_TP_VSCP=/path/to/vscp` to the first `cmake` command.

## Windows

The same CMake build makes `vscpl1_loggerdrv.dll` with Visual Studio 2019 or
later (or MinGW). In a Developer Command Prompt:

```bat
git clone https://github.com/grodansparadis/vscpl1drv-logger.git
cd vscpl1drv-logger
cmake -S . -B build -A x64
cmake --build build --config Release
cmake --install build --config Release
```

Use `-A Win32` for a 32-bit DLL, which a 32-bit host needs. The DLL is
linked with the static runtime, so no Visual C++ redistributable is needed.
It is installed in `C:\Program Files\VSCP\drivers\level1` (change it with
`--prefix`), and `cpack -G ZIP -C Release` in the `build` folder makes a zip.
