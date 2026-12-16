# MPC CHORD TRACK 2

**Pryonix • 2.0.0 • Standalone MPC XL and MPC Live III • MPC OS 3.11**

Write a chord progression on the touchscreen, choose how the notes sit under your fingers, and try different rhythms while your song plays. Keep the chords in the plugin until you want the notes in GRID.

[**Download MPC CHORD TRACK 2.0.0**](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/download/v2.0.0/MPC-CHORD-TRACK-2.0.0-XL-LiveIII.zip) • [Installation](#installation) • [User guide](README.txt) • [Release notes](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/tag/v2.0.0)

![CHORDS editor with an eight-bar progression](CHORDS.png)

## Try a verse over any part of your song

Leave the plugin track empty in GRID. Write a 16-bar verse in the editor and loop eight bars of your song on the MPC. Select the verse and press the encoder during PLAY. The phrase starts on the next downbeat. When the MPC loop returns to bar 1, the phrase continues into bar 9.

Move the MPC loop to another part of the song and try the same chords there. You can change the instrument, edit a voicing or turn the encoder to try another pattern while you listen.

**WRITE TO TRACK uses the bar numbers in the editor.** A chord at bar 32 goes to bar 32, wherever you auditioned it.

## Installation

1. Download the [installation ZIP](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/download/v2.0.0/MPC-CHORD-TRACK-2.0.0-XL-LiveIII.zip) and unzip it. Copy both folders to the internal **User** drive at the paths below.

   | Folder | Destination |
   | --- | --- |
   | `Pryonix - VST - MPC CHORD TRACK 2` | `User/VST2 Plugins/` |
   | `PryonixCTDirect` | `User/MPC Documents/Devices/` |

2. In **Preferences > Enhancements**, turn on **Enable Enhancements**, **External Plugin Support** and **Unverified Controller Scripts**. Power the MPC off and back on.
3. In **ARRANGE**, load **MPC CHORD TRACK 2** on a Plugin track. Choose **CT PREVIEW** as its MIDI input. Set **SEND TO** on that same track to the instrument you want to hear.

The plugin sends MIDI. Your instrument supplies the sound. Reserve `User/Pryonix CT` for the plugin. It permanently clears the contents of this working folder.

## Three pages, one progression

**CHORDS** • Tap **ADD CHORD**, then choose the chord, its bass note and its length. Tap two adjacent chords to start a group. Turn the encoder to extend or shorten the selection from the right.

**VOICINGS** • Choose an inversion for one chord or select a group and choose a lead note and octave. Tap the active choice again to restore the original voicings.

![VOICINGS editor showing the lead note and octave choices](VOICINGS.png)

**PLAYING** • Choose from 6,206 patterns across eight time signatures, including 4,539 in 4/4. Try each rhythm in five playing styles. Filter by the number of attacks in a bar, adjust dynamics, or split the bar into A and B. Switch off **LINK A-B** to give the two parts different rhythms. **SWOP A-B** exchanges them.

![PLAYING editor with a selected verse, pattern controls and the attack range](PLAYING.png)

## Listen and edit

- **MPC stopped** • Press the encoder to hear your selection immediately. Press PLAY to restart it in sync with the MPC.
- **MPC playing** • Press the encoder to start the selection on the next downbeat. Any notes already in GRID will also play.
- **Stop PRELISTEN** • Press the encoder again on the page where you started it, or press the hardware STOP button twice from any page.
- **Save a draft** • Save the MPC project or a plugin preset. Your edits are saved even if you have never written them to GRID.

## Move notes between the editor and GRID

| Command | What it replaces |
| --- | --- |
| **READ FROM TRACK** | The editor draft, using the current part in GRID. A successful read of an empty part clears the draft. |
| **WRITE TO TRACK** | The entire ARRANGE part on the plugin track, including notes outside the loop. Writing an empty draft clears the part. |

Stop the transport, tap the command and tap **SURE ?!** to confirm. Writing does not require a prior read. This version is designed for one sequence in ARRANGE.

## Quick reference

Tap **?** on any editor page to open this diagram. Tap the diagram to go back.

![Selection, PRELISTEN timing and A/B rhythms](HELP.png)

## Existing projects and source code

Version 2 installs alongside [version 1.1.0](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/tag/v1.1.0). Keep the original plugin installed for its projects and presets. Version 2 uses a separate plugin ID and does not import version 1 presets.

[Source code for 2.0.0](MPC-CHORD-TRACK-2.0.0-Source.zip) • [Technical notes](DIRECT.md) • [License](LICENSE)
