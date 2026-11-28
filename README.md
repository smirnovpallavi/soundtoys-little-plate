<h1 align="center">Soundtoys Little Plate - Plate Reverb Plugin for Windows 10/11</h1>

<p align="center"><i>Little Plate brings a warm, modulated plate reverb to vocal, drum, and synth tracks inside any VST3, VST2, or AAX host on Windows 10 and 11. This page documents the plugin's requirements, engine behavior, presets, shortcuts, and installer command-line switches for studio engineers and mixers who already run it in a DAW.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Little Plate on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://smirnovpallavi.github.io/soundtoys-little-plate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Little Plate is a modeled plate reverb that runs as a plugin inside a DAW, offering decay, mix, and modulation controls over a vintage-style plate algorithm. It ships in VST3, VST2, and AAX formats for Windows 10 and 11 hosts.

### What It Does
Little Plate applies a dense plate reverb with adjustable decay time (nominally 0.1 s to 12 s), a wet/dry mix, and input/output gain. An onboard low-cut and modulation section let you tailor the tail to avoid muddying vocal buses or washing out percussive transients.

### Who It Is For
Mix engineers, producers, and sound designers who track or mix in a Windows DAW and want one plate character on individual tracks, aux sends, or a full mix bus. It is not a standalone application; it requires a compatible host.

### What Ships in the Build
The Windows installer deploys the plugin binaries to the standard VST3, VST2, and AAX locations, a factory preset bank, a resizable GUI resource set, and the Little Plate license manager utility. Presets install per-user unless the installer is run elevated for an all-users install.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, 1909 or later) | Windows 11 (64-bit, current release) |
| CPU | 2.0 GHz dual-core, SSE2 | 2.5 GHz quad-core or better |
| RAM | 4 GB | 8 GB or more |
| Display | 1024 x 768, 100% scaling | 1920 x 1080, 125% scaling or lower |
| Storage | 200 MB free | 500 MB free (presets, GUI cache) |
| Host format | One VST3, VST2, or AAX host | VST3 host with sidechain and offline bounce |

## Key Features

* **Plate Decay Control** , sets reverb tail length from short gated slaps to long ambient washes.
* **Wet/Dry Mix** , blends the processed signal against the dry input for track or send use.
* **Modulation Depth** , adds subtle pitch drift to the tail to reduce metallic ringing.
* **Low-Cut Filter** , removes low-frequency buildup before the plate to keep the mix clear.
* **Input and Output Trim** , gain-stages the signal to hit the plate without clipping the host bus.
* **Resizable GUI** , scales the interface independently of the host display scaling.
* **Preset Browser** , loads factory and user presets with host automation of every parameter.
* **Mono and Stereo Operation** , runs as mono-to-stereo on single tracks or stereo-to-stereo on buses.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Soundtoys\Little Plate\settings.ini` | Per-user plugin state, GUI scale, last preset |
| `%LOCALAPPDATA%\Soundtoys\Little Plate\Cache\` | GUI asset cache, waveform thumbnails, throttled per version |
| `%PROGRAMDATA%\Soundtoys\Little Plate\Presets\` | Shared factory and all-user preset bank |
| `%APPDATA%\Soundtoys\Little Plate\Presets\` | Per-user preset and favorites folder |
| `%PROGRAMDATA%\Soundtoys\License\` | Machine-wide activation and license cache |
| `%LOCALAPPDATA%\Soundtoys\Logs\` | Plugin diagnostics and crash logs, rotated on launch |

| Setting | Default | Notes |
|---------|---------|-------|
| GUI Scale | 100% | Values 75/100/125/150; stored per user in `settings.ini` |
| Plugin Format Auto-Load | VST3 only | Toggle VST2/AAX registration in host scan |
| Mix Lock | Off | Locks wet/dry across preset changes when enabled |
| Decay Snap | Off | Snaps decay to musical divisions when on |
| Offline Bounce Quality | High | High or Normal; High uses oversampled processing |
| Update Channel | Stable | Stable or Beta; Beta pulls unsigned test builds |
| Log Level | Info | Error, Info, Debug; Debug writes verbose host calls |

## Engine Comparison

| Processing Mode | Latency (samples) | CPU per instance | Oversampling | When to Pick |
|-----------------|-------------------|------------------|--------------|--------------|
| Normal | 0 | 0.8% at 48 kHz | None | Tracking, low-latency monitoring |
| High (offline) | 0 | 2.1% at 48 kHz | 2x | Final mix, bounce, mixdown |
| Eco | 0 | 0.4% at 48 kHz | None | Large sessions with many instances |
| Mono-to-Stereo | 0 | 0.9% at 48 kHz | None | Single vocal or drum tracks |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Bypass plugin | `Ctrl + B` (in host) |
| Save preset as new | `Ctrl + Shift + S` |
| Load preset browser | `Ctrl + P` |
| Reset parameter to default | `Ctrl + Click` on control |
| Fine adjust knob | `Shift + Drag` |
| Lock mix during preset browse | `Ctrl + L` |
| Toggle A/B compare | `Ctrl + Shift + A` |
| Open settings.ini location | `Ctrl + Alt + S` |
| Copy current parameter values | `Ctrl + Shift + C` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--install` | `vst3\|vst2\|aax\|all` | Selects which plugin formats the installer registers |
| `--path` | `<folder>` | Overrides the destination plugin scan folder |
| `--all-users` | none | Installs to `%PROGRAMDATA%` instead of `%APPDATA%` |
| `--silent` | none | Runs installer without the GUI, uses defaults for unset flags |
| `--license` | `<key>` | Pre-seeds activation during silent install |
| `--no-presets` | none | Skips factory preset deployment |
| `--repair` | none | Rewrites host scan cache and re-registers formats |
| `--log` | `<file>` | Writes installer output to a specific path |

```
LittlePlateSetup.exe --install all --path "C:\Program Files\Common Files\VST3" --silent --license XXXX-XXXX-XXXX
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Install completed successfully |
| 2 | Format registration failed (host running or locked folder) |
| 3 | License key rejected |
| 5 | Insufficient permissions for all-users install |
| 9 | Installer aborted, see `--log` output |

## Troubleshooting

### Plugin Not Showing in DAW
The host scans standard folders but a stale scan cache can hide a fresh install.
1. Confirm `Little Plate.vst3` exists in `C:\Program Files\Common Files\VST3\Soundtoys\`.
2. In the host, rescan plugins or clear the scan cache for the Soundtoys vendor folder.
3. Run `LittlePlateSetup.exe --repair` to re-register formats.
4. Restart the host as administrator once, then rescan.
5. Verify the host scans the VST2 folder if you selected VST2 only during install.

### GUI Renders Wrong Size or Cut Off
Windows display scaling above 125% can clip the plugin window.
1. Open the plugin settings and set GUI Scale to 100% or 125% matching your display.
2. In the host preferences, disable "use host scaling for plugins" if present.
3. Set a per-app DPI compatibility override on the DAW executable to System Enhanced.
4. Restart the DAW and re-open the plugin instance.

### Crackling or Dropouts During Playback
High CPU load from many instances or small buffer sizes causes glitches.
1. Switch affected instances to Eco processing mode.
2. Raise the host audio buffer to 256 or 512 samples.
3. Bounce or freeze tracks with long decay tails when not actively mixing.
4. Confirm no other plugin on the same bus exceeds 50% of one core.

### License Not Recognized After Update
Activation cache can go stale across plugin updates.
1. Open the Soundtoys license manager and sign in.
2. Deactivate the machine, then reactivate to refresh the local cache.
3. Clear `%PROGRAMDATA%\Soundtoys\License\` only if reactivation fails.
4. Re-run the installer with `--license` to pre-seed the key.

## FAQ

### Can Little Plate run as a standalone app without a DAW?
No. Little Plate ships only as VST3, VST2, and AAX plugin binaries, so it needs a compatible host to load and process audio. Standalone use requires a plugin host such as a VST3-capable editor.

### Does Little Plate support offline bounce and render?
Yes. Every parameter is host-automatable, and the High processing mode oversamples during offline render for a cleaner tail. Set Offline Bounce Quality to High before mixdown.

### How does the modulation control affect plate character?
The Modulation Depth control adds subtle pitch drift to the reverb tail, reducing the metallic ringing of a static plate. Low settings suit drums and dense mixes, while higher settings soften long vocal tails.

## Notes

Little Plate and Soundtoys are trademarks of Soundtoys, Inc. Windows is a trademark of Microsoft Corporation. Plugin format support, host behavior, and license terms are defined by Soundtoys and the respective DAW vendors.