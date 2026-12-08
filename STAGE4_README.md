# Shadowdraft: Stage 4 (streaks, leaderboard, crowd stats, daily post)

Includes everything from stage 2 and Ghost Duel, plus:

- **Streak:** Daily played on consecutive days. Shown on the title screen and on the result screen.
- **Leaderboard:** today's Daily only, ranked by most round wins, with ties going to the earlier finish. Open it from the title screen ("Leaderboard") or after a Daily.
- **Crowd stats on the Daily result:** "x% played Joker" for each of your rounds, and the cards most left out today. These appear once 2 or more players have finished today.
- **Share:** copies your result (for example 🟩🟥⬜…) so you can paste it in the comments.
- **Daily post:** a new post, "Shadowdraft · Daily Duel · 7 Dec 2026", is created automatically every day at 00:00 UTC (5:30 am IST). Moderators can also make one from the subreddit menu with "Shadowdraft: create today's Daily post".
- **Feed preview:** now says "Daily done. Ghost Duel is open." with a Play button.

## Steps

1. Stop the playtest (**Ctrl + C**).
2. Unzip straight into the project. Check the file name says **stage4**:
   ```
   Expand-Archive -Path "$HOME\Downloads\shadowdraft-stage4.zip" -DestinationPath "C:\Users\varma\shadow-draft" -Force
   ```
3. Check it arrived (this should list `stats.ts` and `stats.test.ts`):
   ```
   dir src\server\game
   ```
4. In `package.json`, make sure the test line is `"test": "vitest run --dir src"`, then run:
   ```
   npm test
   npm run test:types
   ```
   Expected: **8 test files, 40 tests passed**, and no type errors.
5. Run `npm run dev` and refresh Reddit.

## What to check

- Play the Daily (use "reset my Daily (testing)" if you already played today). The result shows your streak and rank, and **Leaderboard** and **Share** buttons.
- **Share**, then paste into a comment: the coloured squares appear.
- Title screen → **Leaderboard** shows you.
- Subreddit menu → **Shadowdraft: create today's Daily post** makes a new post with today's date.

The automatic daily post runs on Reddit's schedule, so you'll only see it tomorrow at 5:30 am IST.
