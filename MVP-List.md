Masher is a song mash-up generator that uses a pre-assembled set of audio files, each an isolated vocal or instrumental stem from a popular song, allowing the user to toggle through them and mix and match at their own pleasure to create unique mash-ups.

# Core functionality
1. Create 8 isolated track stems each for vocals and instrumentals columns
2. Play/pause button
  - Plays and pauses audio tags all at once
  - Toggles play and pause symbol
3. Track toggle functionality
  - Unmutes track when clicked, muting all other tracks in column
  - Shows track selection in column, unselecting previously selected track
4. All audio tags continuously loop
5. Faders for each column that raises and lowers volume for all of column's audio tags
6. Color of background changes depending on the color combinations pressed
  - Write some sort of algorithm that adds the color hexes together in some unique way

# Additional design ideas
7. Colors lightly strobe in time with music's BPM
8. Animated head nods up and down in time with music (three.js?)