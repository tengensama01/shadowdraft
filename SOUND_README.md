# Shadowdraft: sound update

Adds sound effects, made in code (no audio files):
tap a card, leave out a card, lock in, card flip, clash plus win/lose/draw, a tick in the last 5 seconds,
and a short tune at the end (victory, defeat or draw).

A round **sound button** sits at the bottom right of every game screen. Tap it to turn sound off or on.
The setting is remembered on that device.

This zip has every file from stages 2-4 plus the change, so unzipping all of it is safe.

## Steps
1. Stop the playtest (Ctrl + C).
2. Unzip into the project (check the file name says **sound**):
   ```
   Expand-Archive -Path "$HOME\Downloads\shadowdraft-sound.zip" -DestinationPath "C:\Users\varma\shadow-draft" -Force
   ```
3. Check `src\client\sound.ts` exists: `dir src\client`
4. `npm test` (40 passed), then `npm run deploy` to upload a new version.
5. Update the public community to the new version:
   ```
   npx devvit install ShadowdraftGame
   ```
6. Open the game post, tap Play and turn your phone's sound up. Phones in silent mode
   (the side switch on iPhone) may block game sound.
