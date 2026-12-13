# Build and install

## Linux

The driver is built with GNU autotools. The VSCP sources come from the
`vscp` git submodule.

```bash
sudo apt install build-essential git
git clone --recurse-submodules https://github.com/grodansparadis/vscpl1drv-logger.git
cd vscpl1drv-logger
./configure
make
sudo make install
```

`./configure --enable-debug` makes a debug build. The driver is installed in
`/var/lib/vscp/drivers/level1`. `build_debian_package.sh` makes a Debian
package; packages of earlier versions are in the
[release section](https://github.com/grodansparadis/vscpl1drv-logger/releases).

## Windows

Build the project in the `windows` folder with Visual Studio.
