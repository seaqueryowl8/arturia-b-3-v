<h1 align="center">Arturia B 3 V - Tonewheel Organ Instrument Plugin on Windows 10/11</h1>

<p align="center"><i>A software recreation of the classic electromechanical tonewheel organ, built for keyboard players and studio recordists who want that sound without hauling a vintage console. It runs as a plugin inside a recording host or as a standalone instrument, with drawbar control and rotary speaker simulation that respond to your keyboard in real time.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia B 3 V on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://seaqueryowl8.github.io/arturia-b-3-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Arturia B 3 V

Arturia B 3 V is a virtual instrument plugin from Arturia that recreates the sound and playing feel of a tonewheel organ. What sets it apart from generic organ patches in a sampler is that it models the mechanical tonewheel bank, the drawbar registration system, and the rotating speaker cabinet as interacting components rather than as a snapshot of recorded audio. It installs on Windows 10 and 11 as a VST, VST3, or AAX plugin and also ships as a standalone application.

The plugin was designed for two overlapping groups: keyboardists who want organ parts in a live or rehearsal setup without a heavy physical instrument, and studio users who need an organ track in a mix quickly and want to shape it later. It plugs into the same host as your other virtual instruments, loads as a normal insert, and accepts MIDI from your controller so drawbars, expression pedal, and rotary speed switch can be assigned to physical controls. Projects save with the plugin's state intact, so registrations and effect settings restore exactly when you reopen a session.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core 2 Duo or AMD equivalent | Intel Core i5 or AMD Ryzen 5, recent generation |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any DirectX 10 capable display adapter | Dedicated graphics adapter, 1920x1080 display |
| Storage | 1 GB free disk space | 2 GB free on an SSD |
| Host or controller | A VST3, VST, or AAX host, or standalone use with a MIDI keyboard | Host with MIDI learn support and a 61-key or larger controller |

## What It Does

* Generates organ tones by modeling a bank of spinning tonewheels rather than playing back samples.
* Mixes nine drawbars in real time so you can build registrations note by note during a performance.
* Simulates a rotating speaker cabinet, including the acceleration and deceleration when you switch between slow and fast speeds.
* Applies built-in chorus, vibrato, and reverb to the organ signal before it reaches the host's mixer.
* Maps incoming MIDI so drawbars, swell pedal, and rotary speed can be driven from a physical controller.
* Saves and recalls registrations and effect settings with your project so sessions reopen as you left them.
* Runs either inside a DAW as a plugin or on its own as a standalone instrument with audio and MIDI device settings.

## Why It's Useful

Vintage tonewheel organs are heavy, expensive, and increasingly hard to service. If you want that sound on a recording or at a gig, sourcing the real instrument is often out of reach. Running B 3 V on a laptop gives you the same drawbar-based workflow and the characteristic rotary wobble without moving furniture, and it never goes out of tune or needs oil.

For recording, the plugin removes the awkward part of tracking organ. There is no microphone placement around a spinning cabinet, no bleed from other instruments, and no waiting for the rotor to settle. You can play a part, decide afterward that you want a faster rotary speed or a different drawbar mix, and change it during mixdown because those are parameters, not a printed performance.

It also helps players who switch between organ and other keyboard sounds in one set. Because the drawbars and speed switch are MIDI-mappable, you can drive them from a controller you already own rather than carrying a second keyboard, and the standalone mode means you can rehearse without opening a full DAW session.

## Getting Started

1. Run the installer and choose the VST3 and standalone options, then let it register the plugin into your default plugin folders.
2. Open your DAW, rescan plugins if needed, and load Arturia B 3 V on an instrument track.
3. In the plugin, click the preset browser and load a factory registration close to the sound you want, for example a gospel or jazz setting.
4. Go to the MIDI settings tab and run MIDI learn on the first three drawbars and the rotary speed switch, moving each physical slider or button when prompted.
5. Play a chord and move a drawbar to confirm the tone changes, then toggle the rotary speed to hear the speaker spin up.
6. Save the patch in your host so the registration and MIDI assignments reload next time.

## Common Tasks

**Build a custom registration.** Pull every drawbar down to zero, then push up the ones you want one at a time while holding a chord. The sound updates live, so you can stop when it sits right in the mix.

**Change rotary speed mid-performance.** Click the slow/fast switch on the cabinet panel, or use the MIDI-assigned button on your controller. The rotor accelerates over roughly a second rather than jumping instantly.

**Record a part and edit it later.** Play your organ line into the DAW with any registration, then reopen the plugin during mixdown and adjust drawbars, chorus depth, or reverb amount. None of it is baked into the audio until you render.

**Run it without a DAW.** Launch the standalone application, open the audio settings, choose your interface and buffer size, and select your MIDI input. It works as a rehearsal instrument on its own.

## FAQ

### Can I use Arturia B 3 V without owning a DAW?

Yes. The standalone version opens directly, lets you pick audio and MIDI devices, and plays like a normal instrument. A DAW is only needed if you want to record or mix.

### Does the plugin respond to a physical expression pedal?

It can. The swell pedal input is a MIDI-mappable parameter, so you assign your controller's expression pedal to it through MIDI learn and the volume follows your foot.

### Why does the rotary speaker take time to change speed?

That lag is intentional. Real rotating cabinets have physical mass, and the model reproduces the spin-up and spin-down so slow-to-fast transitions sound like the hardware rather than an instant switch.

### Can I move a registration between projects?

Save it as a user preset in the plugin's preset browser. Presets are stored outside any single project, so you can load the same drawbar and effect setup in a different session or on another machine with the same install.

## Notes

Arturia B 3 V is a product of Arturia. Tonewheel organ, rotary speaker, and related marks belong to their respective owners. This page describes the Windows version of the plugin and its standalone application.