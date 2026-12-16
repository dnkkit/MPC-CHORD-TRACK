MPC CHORD TRACK 2   /   Pryonix   /   Version 2.0.0
MPC XL and MPC Live III   /   MPC 3.11   /   ARRANGE

Choose MPC CHORD TRACK 2 in the MPC plugin list. The label above the
ruler on all three editor pages reads MPC CHORD TRACK 2.0.

THE EDITOR AND THE GRID

Save your MPC project or a plugin preset to keep your current draft.
Both save the draft even if you have never used WRITE TO TRACK.
Saving leaves the notes in the GRID untouched.

READ FROM TRACK    Replace the draft with the part in the GRID.
WRITE TO TRACK     Replace the entire ARRANGE part on the plugin track
                   with the contents of the editor.

You can write without reading first. If you have edited notes in the
GRID and want to bring those changes into the editor, use READ FROM
TRACK first. You can switch to another instrument and back without
losing your draft, your selection or a preview started with the encoder.

UPGRADING

- You can keep the original MPC CHORD TRACK. It has its own folder,
  Pryonix - VST - MPC CHORD TRACK, and its own plugin ID, PyKy.
- If you have an earlier build named MPC CHORD TRACK 2.0, move the
  folder Pryonix - VST - MPC CHORD TRACK 2.0 out of VST2 Plugins.
  You can keep the PryonixCTDirect controller from that 2.0.0 build.
- If you have CT PATTERN 0.5.x or 2.0.0, move the folder
  Pryonix - VST - CT PATTERN out of VST2 Plugins.

MPC CHORD TRACK 2, the earlier 2.0 build and CT PATTERN share the
plugin ID PyPt. Keep only one copy with this ID in VST2 Plugins.
Keep the old folders elsewhere in case you need them for older projects.
This release reads CT5 v1 data and saves it in CT5 v2 format. Earlier
versions may be unable to read CT5 v2.

INSTALLATION

1. Unzip the package. For a first installation or an upgrade from
   CT PATTERN, copy both folders in full to the internal User drive,
   including the PryonixCTDirect controller. For an upgrade from
   MPC CHORD TRACK 2.0, copy just the plugin folder. Check both paths.

   User/VST2 Plugins/Pryonix - VST - MPC CHORD TRACK 2
   User/MPC Documents/Devices/PryonixCTDirect

   Create VST2 Plugins and MPC Documents/Devices if needed. The VST
   folder must contain both mpc-chord-track-arm64.so and ct-reader-arm64.
   PryonixCTDirect must contain PryonixCTDirect.ini and PryonixCTDirect.lua.
   When upgrading from CT PATTERN, replace the entire controller folder.
   You can leave the other files on your computer.

2. Go to Preferences > Enhancements. Turn on Enable Enhancements,
   External Plugin Support and Unverified Controller Scripts.
   Power the MPC all the way off, then turn it back on.

3. In ARRANGE, add MPC CHORD TRACK 2 to any empty Plugin track in a
   test project. Set all three options on that same Plugin track.

   MIDI Input    CT PREVIEW
   Monitor       In
   SEND TO       The instrument track you want to hear

   Open the plugin and create two adjoining chords in consecutive bars.

4. Select both chords and press the encoder. While they are playing,
   press PLAY at the start of a bar. The phrase should restart in sync
   with the MPC. Press STOP. In the test project, tap WRITE TO TRACK,
   then SURE ?! and check the note positions in the GRID. This replaces
   the entire ARRANGE part on the plugin track. Notes go to the bars
   shown in the editor, wherever you started the preview.

HELP

On CHORDS, VOICINGS or PLAYING, tap the question mark in the middle of
the bottom row. Tap anywhere on the diagram to return. Your selection
stays in place and PRELISTEN keeps playing. You can also open the same
diagram via the fourth tab, HELP. In that case, tap the tab you want
at the bottom of the screen to return.

SELECT shows how to select adjoining blocks, adjust the group with the
encoder and clear it by tapping inside the group. The middle panel
shows how to start PRELISTEN and how to stop it from any page.

The PLAYING panel shows how A and B share a bar. The colors follow
the patterns as they change places. The letters stay in place.

PLAYING A DRAFT ALONG WITH THE MPC

You can try your draft against any part of a song before writing it to
the track. Leave the plugin track's GRID empty for this. The MPC plays
any notes already in the GRID at the same time as PRELISTEN.

1. On PLAYING, tap two adjoining sections. Turn the encoder clockwise
   to extend the selection. On CHORDS and VOICINGS, you can select
   chords the same way and hear them as sustained notes.

2. To start together, press the encoder with the MPC stopped. The
   phrase plays immediately. Press PLAY at the start of a bar. The
   selected phrase restarts with the GRID. If the MPC starts partway
   through a bar, the phrase waits for beat 1 of the next bar.

3. If the MPC is already playing, press the encoder in the bar before
   you want to come in. The phrase starts from its beginning on the next
   downbeat. Press the encoder again before then to cancel. Once the
   phrase is playing, press the encoder again on the page where you
   started it to stop PRELISTEN alone.

4. Stopping the MPC transport stops PRELISTEN and cancels any pending
   start. Double-press the hardware STOP button to stop PRELISTEN from
   any page. With PRELISTEN off, PLAY plays only the GRID.

Your chord progression has its own loop. When the MPC loop starts over,
your chords keep going. If the selection is shorter than the MPC loop,
the phrase repeats while the song continues. The editor stays on screen.
Adjust chords, inversions and patterns by ear as you listen.
Stop the MPC before using READ FROM TRACK or WRITE TO TRACK.

READ AND WRITE ON ALL THREE EDITOR PAGES

Bottom left     READ FROM TRACK    GRID to editor
Bottom right    WRITE TO TRACK     Editor to GRID

With the MPC stopped, tap either button. It turns orange and displays
SURE ?! Tap it again to confirm. The first tap leaves your selections,
draft and preview intact. The transfer starts only after confirmation.

Tap the opposite button to move the confirmation prompt to it.
Use another editor control or start PLAY to dismiss the prompt.

LISTENING OUTSIDE THE PLUGIN WINDOW

With the MPC stopped, select a chord, a section or a group and press the
encoder. Go to MAIN or open the mixer. You can adjust the reverb or add
an effect while PRELISTEN plays. The plugin keeps your selection, draft
and position in the loop. Double-press the hardware STOP button to stop
PRELISTEN from any page. On the page where you started it, you can
simply press the encoder again.

If you started PRELISTEN with the encoder, you can also restart the
phrase in sync by pressing PLAY from MAIN. Unloading the plugin or
disabling its processing on the MPC stops the preview.

TRANSFERRING A PART

READ FROM TRACK replaces your draft with the current part in the GRID.
Use it after editing notes in the GRID, inserting or deleting bars, or
when you want to discard changes in the editor. A successful read of an
empty part clears the draft. If a read fails, your draft stays intact.
To try again, tap RETRY READ, then SURE ?!

WRITE TO TRACK replaces the entire ARRANGE part on the plugin track.
Writing an empty editor clears that part. The controller identifies the
current plugin track without reading or comparing the notes in the GRID.

Red means the editor has pending changes. After a successful write,
WRITE TO TRACK turns green and the selections clear. The button can
still be green after you edit the GRID by hand. Writing again replaces
those manual edits.

SAVING YOUR DRAFT

Loading a project or preset restores your edited chords, inversions,
patterns, colors and any section names confirmed with OK. If WRITE TO
TRACK was red when you saved, it stays red. If you delete all chords
and save the project, the editor opens empty even if the GRID still
contains notes.

Alongside the draft, the plugin keeps a separate copy of the last part
successfully written to the track. READ FROM TRACK uses that copy for
comparison. You can save the project and write to the track independently.

Loading clears selections and encoder focus and turns PRELISTEN off.
Unconfirmed section names and the SURE ?! prompt are never saved.

SCOPE AND LIMITS

This build is designed for projects with one sequence. The controller
does not select a sequence. It uses the available ARRANGE event count
to identify the part in the XTP file. If multiple sequences have the
same event count, the match is ambiguous. Loading a pattern replaces
all events in the selected ARRANGE clip. Matrix clips are untouched.

USING THE EDITOR

With the MPC stopped, PRELISTEN plays on its own at the project tempo.
Press the encoder to start and press it again on the same page to stop.
This works for a single chord too. The MPC interface reports encoder
presses but does not reliably report releases. To hear a sound only
while touching the screen, hold a chord type button, an inversion button
or the center of the PATTERN field.

SELECTING BLOCKS

Each editor page has its own selection. Tap a block to select it and
tap it again to clear it. Tap a block touching either end to extend the
selection. If only one block is selected, tapping past another block or
across a gap moves the selection. With a group selected, the same tap
leaves the group intact. This also applies to sections on PLAYING.

Tap either end of a selected group to remove that block. Tap a selected
block inside the group to clear the whole selection. During a group
preview, the selection stays fixed on the page where you started it.

On CHORDS, VOICINGS or PLAYING, tap two adjoining blocks. Turn the
encoder clockwise to add one block on the right per click. Turn it
counterclockwise to remove one block on the right per click. The left
edge stays fixed. A gap stops the selection from growing. Once a single
block remains, the next turn uses the single-block controls. Sections
that share a name appear as one block.

On PLAYING, selecting a group turns off the TOP 500 and ALL highlights.
Tap either button to browse patterns, or tap MIN or MAX to adjust a
filter limit. To adjust the selection length with the encoder again,
tap to add or remove a block at the edge. During a group preview on
PLAYING, use the encoder to try patterns within the fixed loop.

AUDITIONING CHORDS

On CHORDS or VOICINGS, select one chord and press the encoder. Turn it
to move through the chords as you listen. Press again to stop. You can
also tap a nonadjacent chord to jump to it. Clearing the selection or
adding a neighbor stops the single-chord preview. Press the encoder to
start a group preview. Both pages play sustained notes even when the
chords have patterns assigned.

CHORDS

During a single-chord preview, change the chord, its type or its bass
note to hear the result immediately. Use WRITE TO TRACK to send the
changes to the GRID. ADD CHORD creates a block from the marker to the
end of the bar or the next chord, whichever comes first. Select one
chord to edit it. Use EDIT START and EDIT END to adjust its length.

VOICINGS

Select several chords. In each of the three VOICE LEADING groups,
one tap chooses the top note of the first chord and its octave.
For example, C offers E4 E5 E6, G4 G5 G6 and C5 C6 C7. The bass moves
between octaves with the right hand. With a cell active, turn the
encoder to choose an octave within that group of three. Tap the active
cell again to restore the original inversions and octaves. Replacing a
chord on CHORDS recalculates the selected voicing. Changing which chords
are selected cancels voice leading.

PLAYING

Each chord has one section. A gray block marked ---- plays sustained
notes with a single attack for the full length of the block. Turn the
encoder with TOP 500 or ALL active to assign a pattern. One click
counterclockwise from ---- assigns pattern 0. This retriggers long
notes at bar lines. Switching to A/B turns on LINK A-B. Both parts
occupy beats within the same bar.

PRYONIX RHYTHM ENGINE

To try a call and response, select a section on PLAYING and tap A.
LINK A-B starts on. Tap ALL and turn the encoder to choose a pattern
for both parts of the bar. Turn LINK A-B off, tap B and choose a
different pattern. Try a sparse rhythm in A and short, quick notes
in B. Tap SWOP A-B to hear the quick notes first. The patterns trade
places. Each part keeps its playing style.

To hear the rhythm with different voicings, start PRELISTEN on PLAYING.
Switch to VOICINGS and select a group of chords. Choose a lead note
and octave under VOICE LEADING. The running pattern follows the new
voicings. Tap the active choice again to restore the previous voicings.
Return to PLAYING and press the encoder to stop the preview.

DYNAMICS AND PATTERN FILTERS

Three dynamics fields sit below BAR and A/B. Select one or more
sections and tap a number to cycle through its values. VELOCITY sets
the overall level, SPREAD sets the variation and ACCENT sets the
strength of the accents.

ATTACKS IN BAR filters patterns by the number of attacks. In A/B mode,
it applies to the selected part of the bar. With no section selected,
only the MIN and MAX labels appear. Select a section, tap MIN or MAX
and turn the encoder. You can also swipe up in the field to increase
the value or down to decrease it. The active field turns orange.
Set both limits to the same value to search for an exact count.

Changing the filter updates the list of matching patterns. The assigned
pattern keeps playing. Tap TOP 500 or ALL to browse patterns again.

Select one or more adjoining sections on the lower lane. Tap NAME/MERGE
next to WRITE TO TRACK. Use the SECTION NAME keyboard to enter up to
10 characters. BACK deletes one character, CANCEL discards the entry
and OK accepts the name. A shared name combines sections on screen.
To split a named group, erase the entire name and tap OK. Section
boundaries and assigned patterns stay intact.

While a loop plays, the selection stays fixed on the page where you
started it. Change patterns, switch pages and adjust chords and
inversions by ear. Only one preview loop can run at a time. Deleting a
chord leaves silence in the loop. A new chord in its place gets a gray
section. Confirming READ FROM TRACK or WRITE TO TRACK stops PRELISTEN.
The editor view stays in place during PLAY. STOP preserves your
selections and draft.

MATCHING PITCHES

READ FROM TRACK compares pitches. Writing the part again replaces
manual timing edits within a chord. If the pitches have changed, a
question mark indicates a chord that plays the pitches found in the
GRID for the full block or with its assigned pattern. The plugin does
not try to guess a new chord name. Extra bass notes that belong to
the chord are allowed. Choosing a new chord over the question mark
replaces that set of pitches. If the notes do not identify a unique
location for an insertion or deletion, the comparison uses the actual
note positions.

TEMPORARY FILES

Editing and PRELISTEN run in memory. The plugin receives a temporary
Snapshot.xtp when reading and creates a temporary Current.mpcpattern
when writing. It permanently deletes the contents of its working
folder, User/Pryonix CT, without moving them to the trash.
