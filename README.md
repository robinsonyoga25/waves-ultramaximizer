<h1 align="center">Waves Ultramaximizer - Loudness Maximizer Plugin on Windows 10/11</h1>

<p align="center"><i>Waves Ultramaximizer is a mastering plugin that raises the overall loudness of a mix while keeping peaks under control. It is used by mixing and mastering engineers, producers, and anyone preparing audio for streaming, CD, or broadcast delivery.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves Ultramaximizer on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://robinsonyoga25.github.io/waves-ultramaximizer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Waves Ultramaximizer

Waves Ultramaximizer is a loudness maximizer plugin from Waves Audio, the company behind a long line of studio processing tools. Where a plain limiter only stops peaks from clipping, this plugin combines limiting with true peak detection, dithering, and noise shaping, so the finished file is both louder and correctly shaped for its delivery format. It runs as a VST, VST3, or AAX plugin inside a digital audio workstation rather than as a standalone program.

The plugin was built for the final stage of a session, after mixing is done and the track needs to sit at a competitive level without sounding squashed. On Windows it loads into hosts such as Reaper, Ableton Live, Cubase, Studio One, or Pro Tools, usually as the last insert on the master bus. It works alongside EQ, compression, and metering plugins already in the chain, and it keeps its own A/B comparison so you can check the loud version against the original at matched levels.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 | Quad-core or better |
| RAM | 4 GB | 8 GB or more |
| GPU | Any display adapter | Dedicated GPU for large sessions |
| Storage | 500 MB free for install | SSD with room for audio projects |
| Host | VST3, VST2, or AAX capable DAW | 64-bit DAW with AAX support |

## What It Does

* Raises the average loudness of a finished mix by limiting peaks as they arrive.
* Detects inter-sample peaks so the true peak ceiling holds after conversion to lossy formats.
* Applies dithering and noise shaping when reducing bit depth for CD or distribution.
* Adjusts release timing automatically to follow the character of the incoming audio.
* Compares processed and unprocessed versions at matched loudness with a single A/B switch.
* Reports gain reduction and output ceiling so you can watch how hard the limiter is working.
* Saves and recalls settings as presets inside the host project.

## Why It's Useful

When a mix sounds right but sits several decibels quieter than commercial releases, lowering the fader is not the answer. Ultramaximizer lets you push the level up while holding a ceiling you choose, so the track survives normalisation on streaming platforms without clipping. The true peak stage matters most here, because a file that looks clean in the DAW can distort after it is encoded to a lossy format.

Bit depth reduction is another place where a finished track can lose quality quietly. If you export to 16-bit for CD or a distributor, the dithering and noise shaping in this plugin handle that step inside the same chain, rather than in a separate export dialog you might forget to set. That keeps the last stage of mastering in one place and makes the result repeatable across a whole album.

The A/B comparison is the part people notice first. Loudness tricks the ear, and a louder version almost always sounds better for the first few seconds. Switching between processed and unprocessed at equal loudness shows whether the limiter is actually helping or just adding level, which is the difference between a master that holds up on repeated listening and one that tires the ear.

## Getting Started

1. Install the plugin through the Waves Central application and log in with your Waves account.
2. Open your DAW, add Ultramaximizer as the last insert on the master bus, and confirm it appears in the plugin list.
3. Set the output ceiling to -1.0 dB for streaming or -0.3 dB for CD, depending on your delivery target.
4. Play the loudest section of the track and lower the threshold until gain reduction sits around 2 to 4 dB on peaks.
5. Switch to the 16-bit export setting and enable dither with noise shaping if you are producing a CD master.
6. Use the A/B control at matched loudness to compare against the unprocessed signal before you commit.

## Common Tasks

**Set a safe ceiling for streaming.** Open the output section, type -1.0 dB into the ceiling field, and let the limiter work against that value. This leaves headroom for the encoder that streaming services apply after upload.

**Prepare a 16-bit CD master.** Enable dither, choose a noise shaping curve, and set the target bit depth to 16 before exporting. The plugin handles the reduction inside the master chain so the export dialog stays at 16-bit as well.

**Compare loud and clean versions.** Press the A/B button to switch between processed and bypassed audio at matched gain. Listen for changes in transient punch and low-end weight rather than overall level.

**Tame a track that clips only on peaks.** Lower the threshold slightly and increase the release time until gain reduction moves smoothly instead of pumping. Watch the reduction meter during the loudest chorus.

## FAQ

### Does the plugin work in a 32-bit DAW?

No. Current Waves installers ship 64-bit VST3, VST2, and AAX builds for Windows, so you need a 64-bit host to load it.

### Can I use it on individual tracks rather than the master?

Yes, it loads on any insert, but its design targets the final master stage. Using it on a vocal or drum bus will usually over-limit that source.

### What does the adaptive release actually change?

It adjusts how quickly the limiter recovers after each peak based on the incoming material, so dense passages are handled differently from sparse ones without you setting a fixed value.

### Will the A/B switch change my output level?

No. The comparison is level-matched, so the difference you hear is the processing itself rather than a jump in volume.

## Notes

Waves Ultramaximizer is a commercial product of Waves Audio. Windows, VST, AAX, and Pro Tools are trademarks of their respective owners. Feature sets and installer behavior may differ between plugin versions.