# MPC CHORD TRACK 2

**Pryonix • 2.0.0 • Standalone MPC XL and MPC Live III • MPC OS 3.11**

## Your chords. A new groove with every turn.

**Turn your chord progression into a playable instrument.** Start with a few chords on a piano. Choose **BASS & REPLY** and hear the right hand answer the bass. Switch to a synth and let those same chords drive a pulsing arpeggio.

The magic is in the encoder. With your song playing, press it to bring the selected phrase in on the next downbeat. Tap **ALL** and turn the encoder to try a different rhythm. Change a chord, move the top voice or try another sound while your drums, bass and vocals keep playing.

[Installation](#installation) • [User guide](README.txt) • [Technical notes](DIRECT.md)

**MPC CHORD TRACK 2.0.0 is awaiting release.** The source archive is for developers. The installer will appear in [Releases](https://github.com/dnkkit/MPC-CHORD-TRACK/releases) when available.

![CHORDS editor showing a progression](CHORDS.png)

## Your chord progression has its own loop

**When the MPC loop starts over, your chords keep going.** A short drum loop can carry an entire verse. A short piano phrase can repeat over a longer vocal take. Both stay in time.

Leave the plugin track empty in GRID. Loop any part of your song on the MPC and press **PLAY**. On **PLAYING**, select the phrase you want to hear and press the encoder. PRELISTEN starts at the beginning of your selection on the next downbeat.

Try the same phrase under the verse and the chorus. Change the rhythm or the voicing as you listen. When the part feels right, stop the transport and tap **WRITE TO TRACK**. The notes go to the positions you chose in the editor, wherever you auditioned them.

## Installation

1. Unzip `MPC-CHORD-TRACK-2.0.0-XL-LiveIII.zip`. Copy both folders to the internal **User** drive at the paths below.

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

**PLAYING** • Turn the encoder to audition rhythms in the current time signature. Switch playing styles to hear how the same rhythm changes with a different piano or synth part. Filter by the number of attacks in a bar, adjust dynamics, or split the bar into A and B. Switch off **LINK A-B** to give the two parts different rhythms. **SWOP A-B** exchanges them.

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

Keep the original plugin installed if you use it in existing projects. Version 2 has a separate plugin ID and cannot load presets from version 1.

[Source code for 2.0.0](MPC-CHORD-TRACK-2.0.0-Source.zip) • [Technical notes](DIRECT.md) • [License](LICENSE)
