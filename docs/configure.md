# Configuration and flags

A host opens a CANAL driver with a **configuration string** and **flags**
(`CanalOpen(const char *pDevice, unsigned long flags)`).

## Configuration string

```
path[;filter;mask]
```

| Part | Description |
| :--- | :---------- |
| `path` | The log file, an absolute or relative path. |
| `filter` | 32-bit filter, decimal or hex with `0x`. Default 0. |
| `mask` | 32-bit mask, decimal or hex with `0x`. Default 0: everything is logged. |

Examples: `/tmp/vscp.log` on Linux, `c:\logs\vscp.log;0x0;0x0` on Windows.

## Flags

| Bit | Value | Description |
| :-: | :---: | :---------- |
| 0 | 1 | Start a new file (an existing file is overwritten). Without it, lines are added to the end of the file, which is created if needed. |

## Filter and mask

A frame is logged when `((id XOR filter) AND mask) == 0`, where `id` is the
CAN id with bit 31 set for an extended frame and bit 30 set for a remote
(RTR) frame. A mask bit set to 1 means that bit must match the filter; a
mask of 0 logs everything. The filter and mask can also be set with
`CanalSetFilter` and `CanalSetMask`.

Example: `/tmp/vscp.log;0x80000123;0xC00007FF` logs only extended data frames
with id 0x123.

## Status

`CanalGetStatus` always returns 0 in `channel_status`. `CanalReceive` never
returns a frame.

## Use it in the VSCP daemon

```json
"drivers": {
  "level1": [
    {
      "enable": true,
      "name": "logger",
      "config": "/var/log/vscp/level1.log",
      "flags": 0,
      "translation": 0,
      "path": "/var/lib/vscp/drivers/level1/vscpl1drv-logger.so",
      "guid": "FF:FF:FF:FF:FF:FF:FF:F5:00:00:00:00:00:00:00:00"
    }
  ]
}
```
