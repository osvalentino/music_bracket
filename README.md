# Music Bracket

A bracket for our weekly song battles. Everyone submits songs for a theme, the bracket keeps your own songs apart as long as possible, and the group votes on each matchup.

**Site:** https://osvalentino.github.io/music_bracket/

## How it works

- **Live site:** enter the group code once per device, pick your name, and everyone sees the same bracket update live.
- **Sample version:** add `#demo` to the address and reload. It uses made-up players and saves only in your browser.
- **Data:** Firebase (Firestore). The `firebaseConfig` values in `index.html` only identify the project. Access is controlled by the rules in `firestore.rules` and the group code, which is never stored in this repo.
- **Backups:** Brackets page, then "Download backup". "Restore from a backup" adds back anything missing.

To change the group code: in Firebase Authentication, delete the `friends@example.com` user and add it again with a new password.

## Files

- `index.html`: the whole app (no build step)
- `firestore.rules`: a copy of the database rules (publish changes in the Firebase console)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Making changes

Edit `index.html` and push to `main`. GitHub Pages updates the site from there.
