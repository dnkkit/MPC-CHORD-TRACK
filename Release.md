Turn your chords into a keyboard track.

[Download MPC-CHORD-TRACK-2.5-Gen2.zip](https://github.com/dnkkit/MPC-CHORD-TRACK/releases/download/v2.5/MPC-CHORD-TRACK-2.5-Gen2.zip) · [Installation and controls](https://github.com/dnkkit/MPC-CHORD-TRACK/blob/main/INSTALL.txt)

For standalone MPC Gen 2 (ARM64) running MPC OS 3.11, including MPC Live III and MPC XL.

## Before you load the plugin

Version 2.5 replaces MPC CHORD TRACK 1.1 and keeps its plugin ID (`PyKy`). Keep only one installed copy. Back up your work before updating. Projects saved in version 1.1 open with each chord set to **HOLD**.

Keep `User/Pryonix CHORD TRACK/` in place when updating. It holds **MY COLLECTION**. The plugin uses its `Direct/` subfolder for track transfers. It removes the old `User/Pryonix CT/` folder only if empty.

## Installation

Unzip `MPC-CHORD-TRACK-2.5-Gen2.zip`. Copy the complete `Pryonix - VST - MPC CHORD TRACK` folder into `User/VST2 Plugins/` on the internal drive. The track reader and controller come with the plugin.

Loading the plugin automatically creates or replaces `PryonixCTDirect.ini` and `PryonixCTDirect.lua` in `User/MPC Documents/Devices/PryonixCTDirect/` every time. Back up any edits to these files before loading.

After installing or updating, check that **Enable Enhancements**, **External Plugin Support** and **Unverified Controller Scripts** are enabled in **Preferences > Enhancements**. Load MPC CHORD TRACK on a Plugin track in an empty project. If you also installed MPC DRUM TRACK, load it on a second track. Close the empty project **without saving**, then open your working project. You can leave the editor closed and the MPC running.

## First session

In **ARRANGE**, set the Plugin track's MIDI input to **CT PREVIEW**, set **Monitor** to **MERGE** and use **SEND TO** to choose your instrument. Select a passage and press the encoder to listen. Open **HELP** for the illustrated guide.

Save a project copy before transferring. **WRITE TO TRACK** replaces the entire **ARRANGE** clip on the selected Plugin track. **READ FROM TRACK** replaces the draft. See `INSTALL.txt` in the ZIP for the full guide.
