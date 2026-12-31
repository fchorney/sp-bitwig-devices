# SP Bitwig Devices

Native devices for Bitwig Studio, loaded with [Patchbay](https://github.com/shaboogen-dev/Patchbay)'s
**Framework: Nitro Devices**.

> **These devices need Patchbay**: an open-source (MIT) third-party mod loader for Bitwig, not made
> by Bitwig. Bitwig's own installation is never modified. Without Patchbay a device file does nothing.

## Devices

| Device | Type | What it does | Panel |
| --- | --- | --- | --- |
| [Sym EQ-5](Bitwig-6.1.7/Sym%20EQ-5.bwdevice) | Audio FX | EQ-5, then an FX chain, then the mirrored EQ-5 that undoes the EQ, so the effects work on the EQ'd signal and the EQ itself is cancelled. LUFS Learn on the output gain. | [Preview](previews/sym-eq-5.png) |
| [Sub Releaser](Bitwig-6.1.7/Sub%20Releaser.bwdevice) | Note FX | For mono bass and sub lines: when a note starts less than the synth's release time after the previous one ended, the previous note is ended that much earlier, so its release finishes before the next note. Overlapping (legato) notes are left alone. A note scope shows the notes and where they were cut. | [Preview](previews/sub-releaser.png) |
| [Overlap Killer](Bitwig-6.1.7/Overlap%20Killer.bwdevice) | Utility | For drums and other hits that must not overlap: fades this sound out so it is silent exactly when another sound starts, and keeps it silent until this sound plays again. The other sound is found by its notes (MIDI) or its audio; a flam tolerance lets near-simultaneous hits through. Shows the fade curve and a scope of the cuts. | [Preview](previews/overlap-killer.png) |
| [Duckman](Bitwig-6.1.7/Duckman.bwdevice) | Utility | For bass and sub under a kick or snare: ducks this track around each hit, starting before it (Pre-release) so the gain is lowest exactly when the hit is heard, then holds and comes back (Hold, Decay), with curve shapes and velocity-driven depth. Hits come from notes (MIDI) or audio. A sample-fast ring mod driven by the hit's waveform can carve out the low end under each cycle. The expand button shows a snapshot of the last hit: the duck curve, the hit and this track after the device. | [Preview](previews/duckman.png) |
| [Delta Chain](Bitwig-6.1.7/Delta%20Chain.bwdevice) | Audio FX | An FX chain that outputs only what its effects changed (their output minus the input), so you hear exactly what they add or remove. Wet Gain sets the level of that difference, Learn matches it to the input's level, and Mix blends it back with the original. Latency of the effects inside is compensated. | [Preview](previews/delta-chain.png) |
| [Sidepiece](Bitwig-6.1.7/Sidepiece.bwdevice) | Audio FX | Multiband stereo width, 1 to 5 bands (Linkwitz-Riley or linear phase). Per band: gain, mid-to-side (reflections, decorrelate or diffuse, up to 40 ms), side width (x2 optional), depth, a phase limiter that holds back out-of-phase side (Hard, Soft, Auto), solo and bypass. Also TruePhase, output loudness matching, oversampling, Mid/Side/Delta listening, and a spectrum display with draggable split points. All width processing changes only the side signal, so the mono sum stays the same. | [Preview](previews/sidepiece.png) |
| [Sawmill](Bitwig-6.1.7/Sawmill.bwdevice) | Instrument | Polyphonic stacked-saw synth with two oscillator models, matched against emulators: Super (the Roland JP-8000 Super Saw) and Hyper (the Access Virus TI HyperSaw, with sub and sync). Each mode has that synth's filter (LP/BP/HP, 12/24 dB), with amp and filter envelopes and four displays. [Needs extra mods and a voice setting](#sawmill). | [Preview](previews/sawmill.png) |

## Install

### Patchbay Launcher

Add this repository as a **Devices** source (`fchorney/sp-bitwig-devices`), refresh **Devices** and pick the
devices. The launcher chooses the build for your Bitwig version.

### Manually

1. Install a [Patchbay](https://github.com/shaboogen-dev/Patchbay/releases) release that supports your Bitwig
   version and follow `INSTALL.md` in its zip.
2. Download the folder for your Bitwig version:
   - `Bitwig-6.1.3-6.1.4/` for Bitwig 6.1.3 and 6.1.4
   - `Bitwig-6.1.7/` for Bitwig 6.1.7
3. Close Bitwig. In Patchbay, enable **Framework: Nitro Devices**, open **Tools → Device Folders** and add that
   folder (only one of the two: both builds share the same device ID). Click **Load**.
4. Find the device by name in Bitwig's device browser.

### Help texts

`*.help.properties` next to a device holds its help-view texts. They are shown by the
[Devices: Framework Device Help](https://github.com/fchorney/sp-bitwig-mods/tree/main/framework-device-help) mod
(manual installs: keep the file next to the device). Without the mod the device works normally and the help view
shows no texts.

### Expanded view

Sidepiece stops analysing its audio while nothing shows the display. It only knows that its expanded view is open
through the
[Devices: Expanded View Parameter](https://github.com/fchorney/sp-bitwig-mods/tree/main/device-expanded-view-param)
mod. Without the mod, turn **Display** on to see the spectrum in the expanded view.

### Projects that use a device you don't have

Bitwig crashes when it opens a project that uses one of these devices while the device isn't loaded (for example,
its folder was removed from Device Folders). The
[Devices: Missing Device Placeholder](https://github.com/fchorney/sp-bitwig-mods/releases/tag/bugfix-missing-device-placeholder-0.1.0-dev.1)
mod opens such a project with a pass-through **Missing Device** in the device's place instead. Saving the project
then replaces the device's settings, so add the device back and reopen without saving to keep them.

## Sawmill

**Required mods**, enabled in Patchbay:

- **Framework: Nitro Devices** (`custom-device-registrar`)
- [**Devices: Framework Device Help**](https://github.com/fchorney/sp-bitwig-mods/tree/main/framework-device-help)
- [**Devices: Shader Displays From Knobs**](https://github.com/fchorney/sp-bitwig-mods/releases/tag/shader-knobs-0.1.0-dev.4):
  draws the displays before the first note

**Voices:** a newly inserted Sawmill has 1 voice. Raise **Voices** in Bitwig's inspector (16 is what it was tested
with), and save that as the device's default preset to keep it.

Roland, JP-8000, Access and Virus are trademarks of their owners; Sawmill is not affiliated with or endorsed by them.

## Compatibility

| Device | 6.1.3 / 6.1.4 | 6.1.7 |
| --- | --- | --- |
| Sym EQ-5 | macOS 6.1.4: tested | macOS 6.1.7: tested |
| Sub Releaser | macOS 6.1.4: tested | macOS 6.1.7: tested |
| Overlap Killer | macOS 6.1.4: tested | macOS 6.1.7: tested |
| Duckman | macOS 6.1.4: tested | macOS 6.1.7: tested |
| Delta Chain | macOS 6.1.4: tested | macOS 6.1.7: tested |
| Sidepiece | macOS 6.1.4: tested | macOS 6.1.7: tested |
| Sawmill | macOS 6.1.4: tested | macOS 6.1.7: tested |
