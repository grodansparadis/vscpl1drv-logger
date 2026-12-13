# Build and install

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

The CMake build is for Linux only. The Visual Studio project in the `windows`
folder is old and refers to files of the former single vscp repository, so it
does not build as it is.
