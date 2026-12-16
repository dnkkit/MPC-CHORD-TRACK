# MPC CHORD TRACK 2

**Pryonix • 2.0.0 • Standalone MPC XL and MPC Live III • MPC OS 3.11**

## One progression. Thousands of ways to play it.

**MPC CHORD TRACK 2 turns your chord progression into a playable instrument.** Start with C, Em and Am on a piano. Choose **BASS & REPLY** and hear the right hand answer the bass. Switch to a synth and let those same three chords drive a pulsing arpeggio.

The magic is in the encoder. With the MPC playing, press it to bring the part in on the next downbeat. Tap **TOP 500** and turn it to try a different rhythm while your drums, bass and vocals keep playing. You can change a chord, move the top voice or try another sound before you write a single note to GRID.

[Installation](#installation) • [User guide](README.txt) • [Technical notes](DIRECT.md)

**MPC CHORD TRACK 2.0.0 is awaiting release.** The source archive is for developers. The installer will appear in [Releases](https://github.com/dnkkit/MPC-CHORD-TRACK/releases) when available.

![CHORDS editor with an eight-bar progression](CHORDS.png)

## Try 16 bars of chords over an 8-bar loop

1. Leave the plugin track empty in GRID. Loop eight bars of your song on the MPC and press PLAY.
2. Write 16 bars of chords in the editor. On **PLAYING**, tap the first two sections and turn the encoder to extend the selection to the end. Press the encoder to start PRELISTEN.
3. Listen as the MPC loop comes back around. Your drums start again at bar 1, but the chords carry on into **bar 9**.
4. Tap **TOP 500** or **ALL** and turn the encoder. Try a sparse piano part under the vocal, then switch to **ARPEGGIO** and hear the same harmony as a sequence.

Move the MPC loop to the chorus and try the same phrase there. When you hear the part you want, stop the transport and use **WRITE TO TRACK**.

**WRITE TO TRACK uses the bar numbers in the editor.** A chord at bar 32 goes to bar 32, wherever you auditioned it.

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

Keep the original plugin installed if you use it in existing projects. Version 2 has a separate plugin ID and cannot load presets from version 1.

[Source code for 2.0.0](MPC-CHORD-TRACK-2.0.0-Source.zip) • [Technical notes](DIRECT.md) • [License](LICENSE)
