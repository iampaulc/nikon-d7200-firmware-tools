# Nikon D7200 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (13025 functions)** for the **Nikon D7200** (`D7200_0104.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D7200_0104.bin` (18.76 MB)
- **SHA-256**: `68cc80ff6308ab1b8cd05d3d13efee5637a0abb384996e60d5e17ffe894e8cec`
- **Modules**: `a1230_010300.bin`, `_wma_ver01.00.00`, `b1230_104.bin`
- **Ghidra 12.2 Decompilation**: **13025 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (1 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D7200_0104.bin
node open-camera-firmware.mjs unpack D7200_0104.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D7200_0104_mod.bin --brand nikon
```
