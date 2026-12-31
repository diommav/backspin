# Backspin

A music timeline party game for your phone. Hear a clip, then drop the record where its year fits in your crate.

- **Songs:** half Greek (1930 to now), half international (1954 to now)
- **Difficulty:** limits play to the top N songs, ranked by Deezer popularity inside each half, with a few manual fixes
- **Language:** English or Greek, with the EN/ΕΛ switch on the first screen
- **Audio:** Spotify's own embedded player. Logged out, it plays 30-second previews
- **Your own songs:** open "Add your own songs" and paste a Spotify link and a year per line. They stay on that phone

## Files

- `index.html`: the whole game, no build step
- `songs.js`: one entry per song, `[spotifyId, year, title, artist, "g" or "i"]`, most popular first

Years are when a song first came out, not the remaster or compilation date. To fix one, edit its entry in `songs.js`.

Backspin is an independent fan project. It is not affiliated with Spotify or any other music game.
