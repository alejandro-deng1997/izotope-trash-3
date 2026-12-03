<h1 align="center">Izotope Trash 3 - Distortion and Saturation Plugin on Windows 10/11</h1>

<p align="center"><i>Izotope Trash 3 is an audio plugin that reshapes sound through multiband distortion, impulse response convolution, and built-in dynamics and tone controls. It is used by music producers, sound designers, and mixing engineers who want to add grit, warmth, or complete sonic destruction to a track.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-44cc11?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Izotope Trash 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://alejandro-deng1997.github.io/izotope-trash-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Izotope Trash 3

Izotope Trash 3 is a distortion and saturation audio effect plugin made by iZotope. Unlike a basic overdrive pedal or a single-stage saturator, it splits the signal into multiple frequency bands so each part of the spectrum can be distorted differently, and it pairs that with convolution-based cabinet and impulse shaping. The result is a tool that can go from subtle harmonic coloring to extreme sound design textures without leaving the plugin window.

The plugin was built for people working inside a digital audio workstation on Windows, where it loads as a VST3 or AAX effect on individual tracks or buses. It sits in the same project alongside your EQ, compressor, and reverb plugins, and it processes audio in real time, so you hear the result as you turn knobs. Presets cover guitars, drums, synths, vocals, and full mixes, which makes it practical to start from a known sound and adjust from there.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 support | Quad-core or higher |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement, internet needed for activation | Internet connection for updates and license management |
| Storage | 500 MB free for plugin and presets | 1 GB free on a fast drive |
| Host | VST3 or AAX compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Splits incoming audio into multiple frequency bands and applies separate distortion to each band.
* Loads impulse responses to shape the distorted signal with cabinet, room, or creative textures.
* Adjusts dynamics within the distortion stage so quiet passages and loud transients respond differently.
* Shapes overall tone with filters and equalizer controls placed before and after the distortion.
* Ships with a preset library organized by instrument and style for fast starting points.
* Syncs parameters to the host tempo so modulated effects stay in time with the project.
* Runs as a plugin inside a digital audio workstation rather than as a standalone program.

## Why It's Useful

Anyone who has tried to make a soft synth bass cut through a dense mix knows that plain volume and EQ only go so far. Trash 3 adds harmonics that give the sound a place to sit, and because the distortion is multiband, you can dirty up the midrange without turning the low end to mud. That single control solves a problem that would otherwise take several plugins chained together.

Sound designers use it to turn ordinary recordings into something unrecognizable. A field recording of rain, run through heavy band-split distortion and a strange impulse response, becomes a texture for a game or a film cue. Doing this with separate tools means routing audio between several effects and losing the ability to tweak the whole chain at once; Trash 3 keeps it in one window.

It also removes a common risk in mixing: stacking multiple saturators and hoping they do not compound into harshness. Because the bands and the dynamics stage are visible and adjustable together, you can hear exactly where the grit is coming from and pull it back. That makes it easier to commit to a sound and move on.

## Getting Started

1. Run the installer and let it place the VST3 and AAX files in the standard Windows plugin folders.
2. Open your DAW, rescan plugins if needed, and load Trash 3 on an audio track or bus.
3. Click the preset browser and pick a preset close to the sound you want, such as a drum bus or bass setting.
4. Adjust the band split points and the drive amount for each band until the distortion sits where you want it.
5. Bypass and unbypass the plugin with the host's bypass button to confirm the effect is improving the track.

## Common Tasks

**Add grit to a synth bass.** Load Trash 3 on the bass track, choose a bass preset, then lower the drive on the low band and raise it on the mids so the fundamental stays clean while the upper harmonics bite.

**Destroy a drum loop for a transition.** Insert Trash 3 on the loop, pick an aggressive preset, push the drive across all bands, and automate the wet amount up over four bars so the destruction builds into the next section.

**Tame harshness after heavy distortion.** Open the tone section, sweep the post-distortion filter down until the fizz disappears, then use the dynamics controls to keep the transients from spiking.

**Match a reference guitar tone.** Load a guitar preset, open the impulse response browser, and step through cabinet responses while A/B ing against the reference track until the character lines up.

## FAQ

### Does Trash 3 work as a standalone application?

No, it is a plugin only. You need a DAW or another VST3 or AAX host to load it, and it processes audio from that host in real time.

### Can I use Trash 3 on a bus instead of a single track?

Yes. Loading it on a bus or aux track lets you distort several instruments together, which is common for drum buses and parallel distortion setups.

### How many frequency bands can I split the signal into?

The multiband section lets you divide the spectrum into several bands, each with its own distortion character and drive level, so you can treat lows, mids, and highs independently.

### Does Trash 3 support tempo-synced modulation?

Yes. Time-based parameters can follow the host tempo, so wobbles and rhythmic distortion changes stay locked to the project grid.

## Notes

Izotope Trash 3 is a product of iZotope, Inc. Windows, VST3, and AAX are trademarks of their respective owners. This page is an informational overview and is not affiliated with or endorsed by iZotope.