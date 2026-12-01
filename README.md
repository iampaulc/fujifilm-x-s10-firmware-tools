# fujifilm-x-s10-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-S10** (`FWUP0025.DAT`, v3.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-S10** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0025.DAT` (v3.17, 51.08 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `141e8c3882dd456d3b954fd1dd3681b86e7d001f617dca2fb8d8dfd4f7eede53` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x12b89e0` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x620274.bin` | `0x620274` | 32-bit | `0x1eaf000` | `0x1ebe588` | 1 | `decompiled/stream_01_0x620274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0025.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0025.DAT
node open-camera-firmware.mjs unpack FWUP0025.DAT unpacked/
```
