# Shadowdraft: final polish (fonts, confetti, clean-up)

This zip has every game file plus:
- **Confetti** on the result screen when you win (Daily or Ghost Duel). Turned off for players who prefer reduced motion.
- **Clean-up:** the template's counter demo and example form are removed from the server and the menu.

## 1. Unzip (stop the playtest first with Ctrl + C)
```
Expand-Archive -Path "$HOME\Downloads\shadowdraft-polish.zip" -DestinationPath "C:\Users\varma\shadow-draft" -Force
```

## 2. Delete the template leftovers (unzipping cannot delete files)
Run from `C:\Users\varma\shadow-draft`:
```
Remove-Item src\client\hooks -Recurse -ErrorAction SilentlyContinue
Remove-Item src\shared\api.ts, src\server\routes\api.ts, src\server\routes\forms.ts, public\snoo.png -ErrorAction SilentlyContinue
```

## 3. Add the fonts
1. Go to fonts.google.com, search **Cinzel**, click **Get font**, then **Download all**. Do the same for **Nunito**.
2. Open each downloaded zip. Find **Cinzel-VariableFont_wght.ttf** and **Nunito-VariableFont_wght.ttf** (in the top folder of each zip, not in "static").
3. Make a folder `public\fonts` in the project and copy both files into it.

Both fonts are free to use and bundle (SIL Open Font License).

## 4. Check, upload, update the public community
```
npm test
npm run deploy
npx devvit install ShadowdraftGame
```
Expected: 40 tests passed, the deploy shows 0 errors (2 warnings are fine) and uploads a new version.
The two font warnings from before should be gone.
