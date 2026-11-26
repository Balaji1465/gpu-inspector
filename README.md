# GPU Inspector

**Check a used graphics card before you buy it, or prove its condition when you sell it.**

GPU Inspector runs a complete health check on NVIDIA, AMD and Intel graphics cards and writes an easy-to-read report
that anyone can understand, plus a sealed certificate that shows if someone edited it.

## Download

Get the latest version from **[Releases](../../releases/latest)**: download `GPU-Inspector-x.y.z-lite.zip`,
unzip it anywhere and run `GPU-Inspector.exe` (Windows 10 / 11, 64-bit).

Updates install from inside the app (**Settings → Updates**). Every update is signed; the app refuses anything
that was not signed by the publisher.

## What it checks

- **Identity:** is it the real card? Chip, memory size, bus width and board maker are cross-checked.
- **VRAM:** two memory tests over almost all free video memory (moving inversions + pattern test).
- **Stability:** a full-power stress test and repeated calculations that must give identical results.
- **Temperatures:** GPU, VRAM and hotspot (RTX 50 hotspot when GPU-Z is installed), with throttling checks.
- **Performance:** memory bandwidth, FP32 / FP16 compute, graphics and render benchmarks, optional AI test,
  and the **FurMark 2** score buyers and sellers know.
- **Hands-on checks:** fans, every display port, visual artifacts and a guided physical inspection.

The report explains every result in plain words, says what was *not* checked, and tells you what to do next.

## Notes

- The first test needs internet once: FurMark 2 is downloaded from Geeks3D (it may not be repackaged), and on
  AMD / Intel cards LibreHardwareMonitor (MPL-2.0) is downloaded for the sensors.
- GPU-Z is optional and never included: install it yourself from TechPowerUp to see the RTX 50 hotspot.
- Results describe the tested card at the time of the test; a passing test does not guarantee long-term reliability.
