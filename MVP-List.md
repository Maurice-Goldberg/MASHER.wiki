Masher is a song mash-up generator that uses a pre-assembled set of audio files, each an isolated vocal or instrumental stem from a popular song, allowing the user to toggle through them and mix and match at their own pleasure to create unique mash-ups.

# Core functionality
- Audio interface functions properly
  - Nothing playing initially
  - Play/pause button
    - Plays and pauses audio tags all at once
    - Toggles play and pause symbol
  - Track toggle functionality
    - Unmutes track when clicked, muting all other tracks in column
    - Shows track selection in column, unselecting previously selected track
  - All audio interfaces all continuously loop
  - Faders for each column that raises and lowers volume for all audio tags in each column
- Color of background changes depending on the color combinations pressed
  - Write some sort of algorithm that adds the color hexes together in some unique way

# Additional design ideas
- Colors lightly strobe in time with music's BPM
- Animated head nods up and down in time with music (three.js?)