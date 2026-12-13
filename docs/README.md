# vscpl1drv-logger

A VSCP Level I driver, a *CANAL driver*, for diagnostic logging. Every frame
a host sends to the driver (`CanalSend`) is written as a line to a text file.
Several instances can be loaded, each with its own file and filter.

* Linux (`vscpl1drv-logger.so`) and Windows (`vscpl1_loggerdrv.dll`).
* The driver only writes; it never receives frames.

In the VSCP daemon, the daemon sends the Level I events to the driver, so the
file gets a log of the events.

## Log file

One line for each frame:

```
Wed Dec 10 12:00:00 2026 - 0000A1B2 00000001 0C0A0102 03 01 02 03
```

The local time when the line was written, then in hex the frame's time
stamp, flags, id and number of data bytes, followed by the data bytes.

## Files

| File | What it is |
| :--- | :--------- |
| `linux/vscpl1drv-logger.cpp` | The exported CANAL functions (Linux). |
| `windows/canallogger.cpp` | The exported CANAL functions (Windows). |
| `common/log.cpp` | Filtering and writing the log. |
| `CMakeLists.txt` | The build. |
| `cmake/dependencies.cmake` | The pinned vscp sources, fetched with FetchContent. |


Copyright (C) 2000-2026 Ake Hedman, Grodans Paradis AB. MIT license.
