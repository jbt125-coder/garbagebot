# Garbage Bot

The whole game is one file: `index.html`. It is a spin-off of the Garbage Bot challenge in Lumberbots. Do not change the Lumberbots or Blockstar repos from here.

- Rendering is a small WebGL voxel renderer (instanced cubes, same look as Lumberbots). `S` holds the current board's scenery (rebuilt when a board starts), `D` holds everything that moves (rebuilt every frame). `put(x, y, z, sx, sy, sz, color, yaw, glow)`; glow 0–1 makes a box shine through the fog.
- Models: `drawBot` (garbage bot, `s` = scale), `drawBoss` (the Boss Bot from Lumberbots), `drawTrash` (10 kinds), `dumpster`, `voxText` (3x5 voxel letters for signs).
- Story lines use `runDialog([{ who, text, shot, mood, extra, choices }], done)`. `shot` sets `cutShot`, which each board's camera reads.
- Progress is saved in localStorage `garbagebot_progress` (`raceUnlocked` after winning Board 1).

## Boards

- Title: a trashy alley (`buildTitleScene`), trash keeps flying out of a window and the bot keeps cleaning it up.
- Board 1, The Boss's Office (`startOffice`): same rules as the Lumberbots challenge. 60 seconds, bag of 5, dumpster, STUN. Winning offers Board 2.
- Board 2, Trash City Grand Prix (prototype, `startRace`): the track is a closed spline (`TRACK_PTS` → `TK`, about 1 unit per sample). Racers keep `prog` (samples travelled, laps = prog / N) and `lat` (distance from the yellow line, + is to the right). Past `RC.SHOCK` (or `RC.PIT_SHOCK` by the pit) you are zapped back to the line (`zapBack`). Bag of 20, emptied in the pit lane (`inPitZone`, lat > 9). Points: finish place (`RC.PTS`) + pieces dumped.
- Add the next board to the menu (`#menu-screen`), `RULES`, and the scene switch in the main loop.

Testing in a cloud session: drive it with Playwright (Chromium with `--use-gl=swiftshader`). `window.__gb` exposes the game state and `startOffice` / `startRace` / `raceUpdate` for quick checks.
Write commit messages to a file and use `git commit -F <file>`.
