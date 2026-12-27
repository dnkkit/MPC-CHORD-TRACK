# MPC CHORD TRACK 2

**Pryonix | 2.1.0 | Standalone MPC Gen2 | MPC OS 3.11**

> [!WARNING]
> **Version 2.1.0 has been successfully tested on MPC Live III and MPC XL running MPC OS 3.11. MPC One G2 and MPC Key 37 G2 have not yet been tested on hardware.** Feedback from owners of these models is welcome.

## Your chords. A new groove with every turn.

**MPC CHORD TRACK 2 turns your chord progression into a playable instrument.** Play C, Em and Am on a piano. Choose **BASS & REPLY** and hear the right hand answer the bass. Switch to a synth and choose **ARPEGGIO** to turn those same chords into a pulsing sequence.

The magic is in the encoder. While your song plays, select a phrase on **PLAYING** and press the encoder. Your part comes in on the next downbeat. Tap **ALL** and turn the encoder to try different rhythms against the drums, bass and vocals.

[Installation](#installation) | [Release notes](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/tag/chord-track-2-v2.1.0) | [User guide (editor controls)](README.txt) | [Technical notes](DIRECT.md)

**[Download MPC CHORD TRACK 2.1.0 for Gen2](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/download/chord-track-2-v2.1.0/MPC-CHORD-TRACK-2.1.0-Gen2.zip)**

Version 2.1.0 adds support for the internal storage path used by MPC One G2 and MPC Key 37 G2. READ FROM TRACK and WRITE TO TRACK now use the drive where the plugin is installed. The plugin name and installation folders are unchanged. The illustrations below show the version 2 editor layout.

![CHORDS editor showing a progression](CHORDS.png)

## Pryonix Rhythm Engine

**Build a groove inside the bar.** On **PLAYING**, select the sections under your chords. Tap **A**. With **LINK A-B** on, the same pattern plays in both parts of the bar. Tap **ALL** and turn the encoder to find a sparse rhythm.

![The same long-short-long figure repeats with LINK A-B on. With the link off, B plays short notes. SWOP A-B moves those short notes to A.](RHYTHM.svg)

**Make B answer A.** Turn **LINK A-B** off. Tap **B** and choose a pattern with short, quick notes. Tap **SWOP A-B** to put those notes at the start of the bar and leave more space for the vocal at the end. Only the patterns trade places. Each part keeps its playing style.

**Keep the rhythm and change the voicing.** Press the encoder on **PLAYING** to start PRELISTEN. While the groove repeats, switch to **VOICINGS** and select the chords. Choose a top note and octave under **VOICE LEADING**. Listen to how the upper notes move from C to Em to Am. Tap the same choice again to hear your original voicings.

## Your chord progression has its own loop

**When the MPC loop starts over, your chords keep going.** A short drum loop can carry an entire verse. A short piano phrase can repeat over a longer vocal take. Both stay in time.

Leave the plugin track empty in GRID. Loop any part of your song on the MPC and press **PLAY**. On **PLAYING**, select a phrase and press the encoder. PRELISTEN starts from the beginning of your selection on the next downbeat.

Try the same phrase under the verse and the chorus. When it feels right, stop the transport and tap **WRITE TO TRACK**. The notes go to the positions you chose in the editor, wherever you auditioned them.

## Installation

**For version 2.1.0, use the manual installation package above.** The Open MPC catalog may still offer an earlier version. Back up your projects and both installed folders, and start with a disposable project.

1. Unzip `MPC-CHORD-TRACK-2.1.0-Gen2.zip`. Follow the included README.txt and copy both folders to the internal **User** drive at the paths below.

   | Folder | Destination |
   | --- | --- |
   | `Pryonix - VST - MPC CHORD TRACK 2` | `User/VST2 Plugins/` |
   | `PryonixCTDirect` | `User/MPC Documents/Devices/` |

2. In **Preferences > Enhancements**, turn on **Enable Enhancements**, **External Plugin Support** and **Unverified Controller Scripts**. Power the MPC off and back on.
3. In **ARRANGE**, load **MPC CHORD TRACK 2** on a Plugin track. On that same track, choose **CT PREVIEW** as the MIDI input and set **Monitor** to **In**. Under **SEND TO**, select the instrument track you want to hear.

The plugin sends MIDI. Your instrument supplies the sound. Reserve `User/Pryonix CT` for the plugin. It permanently clears the contents of this working folder.

## Three pages, one progression

**CHORDS** • Tap **ADD CHORD**, then choose the chord, its bass note and its length. Tap two adjacent chords to start a group. Turn the encoder to extend or shorten the selection from the right.

**VOICINGS** • Choose an inversion for one chord or select a group and choose a lead note and octave. Tap the active choice again to restore the original voicings.

![VOICINGS editor showing the lead note and octave choices](VOICINGS.png)

**PLAYING** • Select sections in the lower lane. Use **BAR** for a whole-bar pattern or [combine A and B](#pryonix-rhythm-engine). Filter by the number of attacks, choose a playing style and adjust the dynamics.

![PLAYING editor with the bridge selected, pattern controls and attack range](PLAYING.png)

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

The first-generation plugin has been discontinued. Version 2 has a separate plugin ID and cannot load presets from version 1. Existing projects that use version 1 require that version to remain installed locally.

[Source code for 2.1.0](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/download/chord-track-2-v2.1.0/MPC-CHORD-TRACK-2.1.0-Source.zip) | [Technical notes](DIRECT.md) | [License](LICENSE)

Use the source ZIP attached to the release, or the identical Source.zip in the installation package. GitHub's automatic source archives do not contain the updated 2.1.0 source code.

When reporting your experience, please include your MPC model, MPC OS version, and the results of READ FROM TRACK and WRITE TO TRACK.
