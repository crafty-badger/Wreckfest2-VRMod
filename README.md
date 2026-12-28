<p align="center">
  <img src="assets/icon.png" alt="Wreckfest 2 VR Icon" width="140" />
</p>

<h1 align="center">Wreckfest 2 VR</h1>

<p align="center">
  Pure-Rust <strong>OpenXR + Direct3D 12</strong> VR mod and launcher for <strong>Wreckfest 2</strong> (Steam).<br />
  <a href="https://github.com/crafty-badger/Wreckfest2-VRMod/releases/latest"><strong>Download Latest Release</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://buymeacoffee.com/craftybadger"><strong>Buy Me a Coffee</strong></a>
</p>

<p align="center">
  <img src="assets/now.png" alt="Wreckfest 2 VR Launcher" width="760" />
</p>

---

## Features

- **True Stereo Single-Frame Dual-Eye Rendering**: Renders both eyes in one engine frame (`wf2_stereo.dll`) with shared shadows, locked auto-exposure, off-center asymmetric VR lens projection, and full 6DOF head-tracking inside the cockpit (live toggle to revert to AER).
- **Per-Eye DLSS & FSR/XeSS Multi-Eye Safety**: Isolated per-eye DLSS temporal history with automatic cockpit suppression of desktop DLSS Frame Generation; single-context FSR and XeSS automatically isolate per-eye history to prevent cross-eye ghosting. Includes a live zero-overhead upscaler status readout in the launcher.
- **True Depth Reprojection (ASW 2.0 / SSW)**: Captures Wreckfest 2's scene depth buffer per eye and submits `XR_KHR_composition_layer_depth` for smooth motion reprojection.
- **Cockpit-Locked VR HUD**: Captures Wreckfest 2's HUD (`wf2_hud.dll`) into an offscreen surface and renders it on a scaled, cockpit-locked quad (won't stick to your face when looking around).
- **Automatic 2D Menu Theater**: Cleanly switches to a comfortable virtual theater screen in menus and loading screens, then back to stereo in the cockpit.
- **Image Clarity Pipeline**: Built-in FXAA 3.11 + center-weighted FidelityFX RCAS sharpening (`wf2-viewer.exe`), plus optional 3D Waypoint Beacons.
- **Eye-Based VR Game Resolution Picker**: Choose an eye-shaped in-race VR resolution directly from the launcher (`Auto`, `1024×1088` up to `3840×3552`, including Pimax Dream Air, Dream Air SE, and Quest 3 Godlike), automatically reverting back to your default game resolution in menus and on Stop VR.
- **Live Hotkeys & Wheel Recenter**: Live `F6` HUD mode cycling (`All` / `HUD Only` / `Off`), configurable head-tracking toggle, live player nameplate scaling, and DirectInput wheel/gamepad recenter button binding.
- **Supported OpenXR Runtimes**: Virtual Desktop (**VDXR**), **Meta Quest Link / Air Link**, and **SteamVR / Steam Link**.

---

## Quick Start

1. Download `Wreckfest2VR-v*-win64.zip` from the [Latest Release](https://github.com/crafty-badger/Wreckfest2-VRMod/releases/latest).
2. Extract **all 4 binaries into the same folder** (for example `C:\Games\Wreckfest2VR\`):
   - `Wreckfest2VR-Launcher.exe`
   - `wf2-viewer.exe`
   - `wf2_stereo.dll`
   - `wf2_hud.dll`
3. Start your VR headset runtime (Virtual Desktop VDXR, Quest Link, or SteamVR).
4. Launch **Wreckfest 2** on Steam.
5. Run **`Wreckfest2VR-Launcher.exe`** (with **Auto-start VR** enabled, it attaches automatically once the game window is ready).

### Recommended In-Game Graphics Settings

For the sharpest cockpit image and best frame pacing:
- **Effects Quality**: `Off` (reduces heavy dust/smoke particle overdraw in VR)
- **Motion Blur**: `Off`
- **Vignetting**: `Off`
- **DLSS**: Recommended (works in VR for higher FPS)
- **Frame Generation**: `Off` (not supported in VR)
- **Shadows**: `Medium` (or higher depending on GPU headroom)

---

## Security, Checksums & Antivirus / VirusTotal FAQ

### What each file does

| File | Role |
| :--- | :--- |
| `Wreckfest2VR-Launcher.exe` | Desktop launcher UI (`eframe`/`egui`), settings manager (`%LOCALAPPDATA%\Wreckfest2VR\settings.ini`), Steam `Wreckfest2.exe` SHA-256 build verifier, and session supervisor. |
| `wf2-viewer.exe` | Standalone OpenXR 1.0 + D3D12 VR compositor. Does **not** inject into or modify `Wreckfest2.exe`. |
| `wf2_stereo.dll` | Injected into `Wreckfest2.exe` to hook D3D12 stereo scene rendering (`MainSceneRender`, `IDXGISwapChain::Present`) and share eye color/depth buffers via local IPC. |
| `wf2_hud.dll` | Injected into `Wreckfest2.exe` to capture the HUD onto a transparent offscreen render target and project 3D player labels onto the cockpit HUD quad. |

### Why 1–2 VirusTotal heuristic/ML engines may flag these files

Every release is **compiled cleanly from scratch on GitHub Actions** (`windows-latest` runner), ships with `SHA256SUMS.txt`, and includes direct **VirusTotal scan links** in the release notes.

Because the binaries are currently **unsigned** (no paid Authenticode code-signing certificate yet) and perform legitimate VR game-modding operations, 1–2 aggressive AI/heuristic engines sometimes trigger false positives while major engines (Microsoft Defender, Bitdefender, Kaspersky, ESET, etc.) report clean:

- **`Wreckfest2VR-Launcher.exe`** *(e.g. Malwarebytes `Malware.Heuristic.*`, Trapmine `Suspicious.low.ml.score`)*: Calls standard Win32 process APIs (`OpenProcess`, `VirtualAllocEx`, `WriteProcessMemory`, `CreateRemoteThread` / `LoadLibrary`) to load `wf2_stereo.dll` and `wf2_hud.dll` into `Wreckfest2.exe` after verifying its SHA-256 hash, and starts `wf2-viewer.exe` with `CREATE_NO_WINDOW`. These are the same Windows APIs used by tools like ReShade, Special K, and UEVR.
- **`wf2_stereo.dll` & `wf2_hud.dll`** *(e.g. Cynet `Malicious (score: 100)`)*: Cynet's ML scanner routinely flags newly built unsigned DLLs that call `VirtualProtect` to patch in-process D3D12 render hooks and open shared-memory / D3D12 NT handles. Neither DLL makes any network requests, registry modifications, or system changes.
- **`wf2-viewer.exe`** *(e.g. SecureAge `Malicious`)*: SecureAge APEX frequently flags low-prevalence unsigned Rust binaries that use shared-memory IPC and dynamically load `openxr_loader.dll`.

### Verifying your download

Check that your downloaded `.zip` and binaries match the release's `SHA256SUMS.txt` using PowerShell:

```powershell
Get-FileHash .\Wreckfest2VR-*.zip -Algorithm SHA256
Get-FileHash .\Wreckfest2VR-Launcher.exe, .\wf2-viewer.exe, .\wf2_stereo.dll, .\wf2_hud.dll -Algorithm SHA256
```

---

## Troubleshooting & Bug Reports

- If a **Steam update** changes `Wreckfest2.exe`, the launcher will display an **Unsupported build** banner and refuse to inject outdated offsets until updated.
- Session logs and crash diagnostics are written automatically to:
  `%LOCALAPPDATA%\Wreckfest2VR\reports\session-*\`
- Please open an issue on the [Issues tab](https://github.com/crafty-badger/Wreckfest2-VRMod/issues) and attach `controller.txt`, `native-result.txt`, `hud-result.txt`, `viewer.txt`, and `viewer-error.txt` from your latest session folder.

---

## Support

Wreckfest 2 VR is free to use. If you're enjoying racing in VR and want to support ongoing development and Steam-update maintenance, you can leave an optional tip here:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/craftybadger)
