# MPC CHORD TRACK 2.5

[Download MPC-CHORD-TRACK-2.5-Gen2.zip](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/download/v2.5/MPC-CHORD-TRACK-2.5-Gen2.zip) | [Installation and controls](INSTALL.txt)

Turn your chords into a keyboard track.

![MPC CHORD TRACK 2.5 with the chord timeline and CHORDS controls](CHORDS.png)

This free plugin is for standalone MPC Gen 2 (ARM64) running MPC OS 3.11, including MPC Live III and MPC XL. Use your own instrument to hear the part, then edit individual notes in **GRID**.

## Before you load the plugin

Version 2.5 replaces MPC CHORD TRACK 1.1 and keeps its plugin ID (`PyKy`). Keep only one installed copy. Projects saved in version 1.1 open with each chord set to **HOLD**.

Keep `User/Pryonix CHORD TRACK/` in place when updating. It holds **MY COLLECTION**. The plugin uses its `Direct/` subfolder for track transfers. It removes the old `User/Pryonix CT/` folder only if empty.

## Install on the internal drive

Back up your project and collection. Unzip the package and copy `Pryonix - VST - MPC CHORD TRACK` from `VST2 Plugins` into `User/VST2 Plugins/`. Keep the folder name and contents intact. The track reader comes with the plugin.

Each time you load the plugin, it creates or replaces `PryonixCTDirect.lua` and `PryonixCTDirect.ini` in `User/MPC Documents/Devices/PryonixCTDirect/`. Back up any custom edits to those files first. The plugin handles both files automatically.

## First use after installation or an update

1. In **Preferences > Enhancements**, check that **Enable Enhancements**, **External Plugin Support** and **Unverified Controller Scripts** are on. Leave them on.
2. Start an empty project and load MPC CHORD TRACK on a Plugin track. If you also installed MPC DRUM TRACK, load it on a separate track in the same project.
3. Close that empty project **without saving**. Start a new project or open your working project.

Loading the track is enough. You can leave the editor closed and the MPC running. See [INSTALL.txt](INSTALL.txt) for updates, troubleshooting and the full control guide.

The first time you save a favourite in **MY COLLECTION**, the plugin creates `MyCollection-v2.dat` in `User/Pryonix CHORD TRACK/`.

## Play your first passage

1. In **ARRANGE**, load MPC CHORD TRACK on an empty Plugin track. Put a piano or another instrument on a second track.
2. On the Plugin track, choose **CT PREVIEW** as the MIDI input. Set **Monitor** to **MERGE** and point **SEND TO** at your instrument track.
3. Open **CHORDS**, tap **ADD CHORD** and choose a chord. Add a second chord next to it. Tap the ruler to clear the selection, then tap the two neighbouring chords in turn.
4. On **VOICING**, choose a top note under **VOICE LEADING** to keep neighbouring chords close together. Turn on **SHOW KEYS** to follow the notes.
5. Press the encoder to loop your selection. Open **PLAYING** to try different ways of playing the passage. Press the encoder again to stop.

Tap **?** for a quick reminder or open **HELP** for the illustrated guide.

## Keep a performance

**POOL** keeps the playing settings you use in this project. Save a favourite in **MY COLLECTION** to use it with different chords. Back up `User/Pryonix CHORD TRACK/MyCollection-v2.dat` separately.

## Transfer the part

Save a copy of the project before transferring. **WRITE TO TRACK** replaces the entire **ARRANGE** clip on the selected Plugin track, including events outside your loop. **READ FROM TRACK** replaces the draft. Saving the project keeps the draft without changing **GRID**.

## License

You can record, publish and sell the music you make with the plugin. For sharing the plugin itself, see the [Pryonix license](LICENSE.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt).
