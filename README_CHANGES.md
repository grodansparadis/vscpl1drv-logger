# Changes in vscpl1drv-logger

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: install with apt from the VSCP apt repository, https://apt.vscp.org
- Replaced the external README logo with a locally included, attributed VSCP logo.

## 26.12.0 - 2026-12-13

- The filter and mask work: the filter test used | for &, decimal
  constants for hex, and the Linux CanalOpen lost hex filter values
- Calendar version (year.month.patch); CanalGetDllVersion reports it
  (major << 24 | minor << 16 | patch << 8) on Linux and Windows
- Built with CMake instead of autotools. The vscp submodule is gone: CMake
  downloads the same vscp commit (d75d4f5c6) with FetchContent, checked
  against its SHA256. `cpack -G DEB` replaces `build_debian_package.sh`.
- The CMake build also makes the Windows DLL (`vscpl1_loggerdrv.dll`); the old
  Visual Studio project files are removed. Windows CI builds 32- and 64-bit.
- Includes `canal-macro.h`, the name the header has had in vscp since 2024
- The vscp submodule (vscp) points to the latest vscp master (d75d4f5c6)
- Updated debug files so usable with new VSCP daemon (55eb98f)
- fix: docs Added autoreconf to build instructions (f0ba297)

## v1.1.1 - 2020-05-13

- Bumped version (665fbff)
- Fixed typo (da92d63)
- Missed unlock in devicethread (cd80f04)
- Soft links install set to realtive (ba3231a)
- Fixed spelling (a252ee9)
- Install paths is now standard (09cfa31)
- configure added (70a4e7f)
- Fixed install of static lib (dc22aea)
- Fixed unterminated var (62a840b)
- Edit (e04da9f)
- Fixed docs and build file for relkease (c790a8a)
