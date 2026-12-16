# MPC CHORD TRACK 2 for MPC XL and MPC Live III

**Pryonix | Version 2.0.0**

Select **MPC CHORD TRACK 2** in the MPC plugin list. The installation folder is `User/VST2 Plugins/Pryonix - VST - MPC CHORD TRACK 2`.

## Installation and upgrades

Before installing, move any existing `Pryonix - VST - CT PATTERN` or `Pryonix - VST - MPC CHORD TRACK 2.0` folders out of `VST2 Plugins`. Both builds share the plugin ID `PyPt` with this release. The original MPC CHORD TRACK can stay installed. It has its own folder and ID, `PyKy`.

For a new installation or an upgrade from CT PATTERN, copy both folders from the archive. Install the controller in `User/MPC Documents/Devices/PryonixCTDirect`. If you already have the previous 2.0.0 build listed as MPC CHORD TRACK 2.0, you only need to install the plugin folder. The controller is unchanged. See `README.txt` for step-by-step instructions.

## Display and HELP

On CHORDS, VOICINGS and PLAYING, the 20 px strip above the bar ruler shows Pryonix on the left and MPC CHORD TRACK 2.0 on the right in 18 px type. HELP omits this strip. Its right-hand example shows one bar of 4/4. With LINK A-B off, SWOP A-B exchanges the rhythms of the two halves of the bar. The labels A and B stay in place.

There are two ways to open the same illustrated guide.

- Tap **?** on any editor page. Tap the illustration to return to that page. This changes only the local display state of the current page. The MPC tabs remain available.
- Select the fourth tab, **HELP**. To return to the editor, select any of the other three tabs.

If you are entering a section name, close the keyboard first.

The test renderer checked opening and closing the guide during STOP and PLAY. The illustration matched the HELP tab, all editor parameters retained their values, and the original page returned pixel for pixel. These checks do not cover touch input on MPC hardware.

## Saving and restoring a draft

**Save the MPC project or a plugin preset** to keep your current draft, even if you have never written it to the track. During editing, the plugin keeps the draft in memory without creating a working file on disk. MPC writes the project or preset file. Saving leaves the notes in GRID unchanged.

Loading restores the edited chords, inversions, patterns, colors and confirmed section names. If the draft contains edits that have yet to reach the track, WRITE TO TRACK turns red again. Empty drafts are valid. For example, delete all chords and save the project without using WRITE TO TRACK. When you reopen the project, the editor will be empty and GRID will still contain the previous part.

Selections, encoder focus, PRELISTEN playback, unconfirmed keyboard text and pending SURE ?! prompts are excluded from the saved state. Switching to MAIN and back keeps the draft and selections in memory. PRELISTEN continues playing if you started it with the encoder.

The CT5 v2 format stores the draft and a separate reference copy of the last successful track write in the same plugin state. A confirmed READ FROM TRACK replaces the draft only after the read succeeds. WRITE TO TRACK sends the current part directly to GRID without requiring a read first. The plugin also reads CT5 v1. Earlier builds may be unable to read CT5 v2.

## PRELISTEN timing and transport

- **MPC stopped.** Press the encoder to start PRELISTEN immediately. If you then press PLAY, the phrase restarts from the left edge of the selection on the MPC downbeat. When playback starts at the beginning of a bar, the plugin uses the first audio block. When playback starts mid-bar, the plugin releases the previous notes and waits for the next bar line. Holding an on-screen button does not arm a synchronized restart.
- **MPC playing.** Press the encoder to start the selection on the next downbeat. Press it again on the same page to cancel a pending start or stop PRELISTEN.
- **Stopping playback.** Stopping the MPC transport cancels a pending start and silences PRELISTEN. **Press the hardware STOP button twice from any page** to stop PRELISTEN, regardless of where you started it. Look for **ANY PAGE 2x STOP** at the top of the PRELISTEN column in HELP.

Unless you start PRELISTEN with the encoder, MPC plays only GRID. When both are running, GRID remains audible. Previewing a selection neither reads nor clears the track.

The plugin uses the VST bar start position to locate the downbeat. If the host omits that value, the plugin calculates the downbeat from the position in quarter notes and the time signature. It then counts elapsed quarter notes across MPC loop boundaries. For example, when a 16-bar selection plays over an eight-bar MPC loop, bars 9 through 16 of the selection play during the second pass of the MPC loop.

The CT PREVIEW port thread sends the MIDI events. Start accuracy depends on how often MPC updates its position and on MIDI latency.

You can edit during PLAY and switch to MAIN to adjust the instrument. The editor keeps its position. While MPC plays, touching a chord or inversion edits the draft without triggering an extra attack. Stop the transport before reading from or writing to GRID.

## Confirming a transfer on any editor page

Tap READ FROM TRACK or WRITE TO TRACK once. An orange **SURE ?!** button appears in the same place. Tap it again to confirm. The command takes effect when you lift your finger. RETRY READ works the same way. Both the green and red WRITE TO TRACK buttons require confirmation.

The first tap stores the requested command and the current draft revision in memory. PRELISTEN continues playing. Tapping the opposite button moves the confirmation prompt to that button. Editing the draft, starting PLAY or loading a project cancels the prompt. Presets and projects do not store pending confirmations.

## READ FROM TRACK

1. Confirm the command in the lower left corner to request the current part from GRID. The plugin keeps the draft in memory until the read succeeds. An interrupted or failed read preserves the existing part and all edits. To try again, tap RETRY READ and confirm with SURE ?!
2. PryonixCTDirect runs as a user controller script in MPC 3.11. With the transport stopped, the controller gets the current track name and number. If the system Progress dialog is still open, the controller waits for it to close. One call to `SaveTrack` exports the track to a temporary file at `User/Pryonix CT/Map-.../Snapshot.xtp`. The controller returns the track number, a checksum of the track name and, when available, the event count for the selected ARRANGE clip. The plugin waits up to 60 seconds for the file.
3. The plugin verifies the instrument ID `PyPt` and reads `arrangementClipMap`. MPC can store up to 128 slots there, even for one part. The plugin excludes `sharedClipMap` from slot selection. See the selection rules below.
4. The plugin accounts for inserted and deleted bars, then compares the pitches within each chord block. The order of simultaneous notes is immaterial. A successful read replaces the entire draft, even when the incoming part is empty. The reference copy of the previous write stays in place until the next successful write.
5. The plugin removes the temporary files. **Reserve the entire `Pryonix CT` working folder for the plugin.** Cleanup deletes its contents permanently without moving them to the Trash.

### Selecting an ARRANGE slot

| Event count from the controller | Selection rule |
| --- | --- |
| Unavailable | Accept a single populated slot or a completely empty track. |
| Positive | Exactly one populated slot must match the count. If several slots match, the read stops without selecting one. |
| Zero | Accept only an empty slot or an empty map. |

When selecting among empty slots, the plugin uses the first empty slot for its local document. CT5 uses the slot key internally. It never sends that key to MPC as a sequence change command. Mapping multiple sequences is not guaranteed.

## WRITE TO TRACK

1. Confirm the command in the lower right corner. The plugin stops PRELISTEN and collects the prepared notes for the entire part, including material outside the loop. **The write replaces all events in the selected ARRANGE clip.** Writing an empty draft clears the clip.
2. The plugin creates the temporary file `User/Pryonix CT/Current.mpcpattern`. Positions use 960 ticks per quarter note. An empty event array follows the same transfer path.
3. For each write, the controller identifies the current plugin track and checks the destination and transport state. WRITE TO TRACK skips `SaveTrack` and makes no comparison with GRID. The controller calls `Load` once and returns the response. The plugin also waits for confirmation that MPC has read the file.
4. Once the transfer is confirmed, the plugin updates the layout and reference events for the active sequence and clears all selections. It removes the transfer file when the operation ends. A green WRITE TO TRACK button after a write means the transfer was acknowledged. The plugin does not reread GRID to verify the import note by note.

## Test coverage and limitations

### Draft and track transfers

The Mac test host covers restoring a part from plugin state, writing without a prior read, returning to a draft, explicit reads, failed and interrupted reads, section name entry and cancellation of a group rename. These tests simulate MPC read and write calls. Separate checks cover 36 exported XTP files, the controller script and button placement on the three editor pages.

### PRELISTEN

The VST test covers six encoder start cases, one block and one group on each of the three editor pages. Each case checks switching to MAIN, the timing of subsequent MIDI notes, returning to the editor and stopping playback with the encoder. Additional cases cover leaving the editor while holding a button, starting PLAY outside the editor, enabling processing twice without an intervening disable and suspending processing.

The test host checks a synchronized start from STOP, waiting for the downbeat while the transport runs, changing a chord from another page, crossing a loop boundary and canceling a pending start. A separate test tracks MIDI for a 16-bar phrase over an eight-bar MPC loop and checks bar boundaries in 4/4, 3/4 and 6/8. Images match between STOP and PLAY in ten editor states and on HELP.

### Pattern controls

The Mac tests cover 1,370 MIN and MAX combinations, including equal bounds and zero attacks in short subdivisions of a bar. The VST test checks field selection, value changes, encoder turns and returning to pattern browsing. Adjusting the filter preserved the notes and triggered no transfer to or from GRID. Interface checks cover nine BAR, A and B states.

### SDK diagnostics and hardware

The standard `host_sim` parameter comparison reports differences in the transient Ticks and Lane display values after a reload. The saved plugin state excludes these temporary editor values. Saving the restored state again produces a byte-identical data block. The audio check warns about silence because the plugin drives an external instrument over MIDI. The validator also flags the 21 px bar numbers and a narrow touch target. READ FROM TRACK and WRITE TO TRACK retain their positions.

The primary workflow uses one sequence in ARRANGE. Host tests do not measure physical encoder response, touchscreen accuracy or MIDI timing on the hardware.
