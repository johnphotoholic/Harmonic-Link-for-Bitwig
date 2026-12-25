HARMONIC LINK FOR BITWIG (Mac), alpha 0.1.0
Two CLAP note effects: Harmonic Link Master and Harmonic Link Follower.

INSTALL
1. Copy "Harmonic Link.clap" into this folder in your home folder
   (Finder: Go > Go to Folder, paste the path, make the folder if it is missing):
      ~/Library/Audio/Plug-Ins/CLAP
2. The alpha is not notarized by Apple, so macOS blocks it once it was downloaded.
   Open Terminal and paste this line to allow this one plug-in:
      xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/CLAP/"Harmonic Link.clap"
3. Restart Bitwig, or rescan plug-ins. Search the browser for "Harmonic Link".
Needs macOS 11 or later. Works on Apple silicon and Intel.

USE
1. Chord track: put Harmonic Link Master first, before the instrument.
2. Any other track: put Harmonic Link Follower first, before the instrument.
3. Both use Link 1. Up to 8 Masters can run side by side, one per link number.

THE TEN MODES
Transpose      moves your part with the chord, intervals unchanged
Adapt          moves it, then fixes what does not fit (the starting mode)
Chord Notes    nearest note of the chord
Scale Notes    nearest note of the chord's scale
Smart Melody   chord notes on the beat, scale notes in between
Voice Lead     chord notes that keep the direction of your line
Scale Degrees  white keys play the chord's scale from 1 to 7
Chord Steps    white keys climb through the chord, good for arps
One Note       only the followed note, good for bass
Full Chord     every key plays the whole chord, 8 voicings
Move the mouse over any setting for a short explanation at the bottom.

LIVE PLAYING AND MPE
Timing "Auto": while the transport is stopped, your notes pass without added delay. While it
plays, that depends on the DAW marking live notes. If live playing feels late, choose
"All instant". Clip notes wait about one audio buffer and the plug-in reports this as latency.
MPE: pressure, timbre and slides stay with their note after correction. "MPE slides: In harmony"
leaves vibrato alone and lets long slides arrive on fitting notes.
"Glide" for held notes needs an instrument with pitch per note.

NOT TESTED YET
This was built without a Mac and without Bitwig. The engine and windows were tested in a
simulated DAW on Linux.

BUILD IT YOURSELF
On a Mac with Xcode's command line tools: source/build.sh

LICENCES
Harmonic Link: MIT. CLAP headers: MIT, Alexandre Bique. stb_truetype: public domain, Sean Barrett.
Barlow font: SIL Open Font License. DejaVu Sans symbols: Bitstream Vera licence.
Texts in source/licences.
