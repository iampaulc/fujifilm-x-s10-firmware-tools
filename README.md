# Fujifilm X-S10 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-S10** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0025.DAT` (v3.17, 51.08 MB)
- **SHA-256**: `141e8c3882dd456d3b954fd1dd3681b86e7d001f617dca2fb8d8dfd4f7eede53`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x12b89e0` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x620274.bin` | `0x620274` | 32-bit | `0x1eaf000` | `0x1ebe588` | 1 | `decompiled/stream_01_0x620274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0025.DAT
node open-camera-firmware.mjs unpack FWUP0025.DAT unpacked/
```
