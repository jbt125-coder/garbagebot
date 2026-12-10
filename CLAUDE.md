# Garbage Bot

The whole game is one file: `index.html`. It is a spin-off of the Garbage Bot challenge in Lumberbots. Do not change the Lumberbots or Blockstar repos from here.

- Rendering is a small WebGL voxel renderer (instanced cubes, same look as Lumberbots). `S` holds the current board's scenery (rebuilt when a board starts), `D` holds everything that moves (rebuilt every frame). `put(x, y, z, sx, sy, sz, color, yaw, glow)`; glow 0–1 makes a box shine through the fog.
- Models: `drawBot` (garbage bot, `s` = scale), `drawBoss` (the Boss Bot from Lumberbots), `drawTrash` (10 kinds), `dumpster`, `voxText` (3x5 voxel letters for signs).
- Music is synthesized live in `SFX` (no files): `SFX.music('city' | 'island' | null)`. Songs are in `SONGS` (`funk`: Trash City Funk; `hula`: Aloha Island Hula with ukulele, steel guitar, ipu gourd drum, ʻulīʻulī rattles and a conch call). Each song is a 16-bar step sequencer: `play(c, out, step, t, d16)` is called for every 16th note, with `swing`. `startRace` starts the course's song, `goTitle` / `startOffice` stop it, mute stops and resumes it. `SFX.musicRender(name, secs)` renders a song offline to a WAV for previewing.
- Story lines use `runDialog([{ who, text, shot, mood, extra, choices }], done)`. `shot` sets `cutShot`, which each board's camera reads.
- Progress is saved in localStorage `garbagebot_progress` (`raceUnlocked` after winning Board 1).

## Boards

- Title: a trashy alley (`buildTitleScene`), trash keeps flying out of a window and the bot keeps cleaning it up.
- Board 1, The Boss's Office (`startOffice`): same rules as the Lumberbots challenge. 60 seconds, bag of 5, dumpster, STUN. Winning offers Board 2.
- Board 2, Trash City Grand Prix (prototype, `startRace`): the track is a closed spline (`TRACK_PTS` → `TK`, about 1 unit per sample). Racers keep `prog` (samples travelled, laps = prog / N) and `lat` (distance from the yellow line, + is to the right). Past `RC.SHOCK` (or `RC.PIT_SHOCK` by the pit) you are zapped back to the line (`zapBack`). Bag of 20, emptied in the pit lane (`inPitZone`, lat > 9). Points: finish place (`RC.PTS`) + pieces dumped.
- Dump stations: `STATIONS` (sample ranges on the right side, four dumpsters each; the last one is the `PIT`). `stationAt`, `nextStation`, `inPitZone` (any station). Every lap you must dump `RC.QUOTA` (30) pieces (`lapDump`), or the lap doesn't count: `pen` goes up and `effProg(r)` (prog minus pen laps) is what decides laps, places and the finish.
- Power-ups (`POWERUPS`): every `RC.PU_EVERY` pieces dumped gives one (hold 2, `items`). `useItem` drops hazards (`RA.haz`: oil, tacks, gum puddles) or fires homing shots (`RA.shots`: gum at the bot ahead, hairball at the leader); `hitRacer` sets `spin`, `flatT`, `slowT`, `clogT`; `effMul` turns them into speed. Bigger bag raises `bagMax`, magnet sets `magT`. Bots use theirs in `botDrive`.
- Courses: `COURSES` (`city`, `island`) hold each race's track points, station starts, look, far plane, minimap scale and hooks (`ground`, `build`, `tick`, `draw`, `shot`, `setup`, `minimap`, `intro`). `startRace(key)` calls `setCourse` (rebuilds `TK` with `buildTrack` and `STATIONS`/`PIT` with `makeStations`) and then `buildCourse` (ground, the shared `buildRoad`, the course's scenery, `buildMinimapBg`). `TK` and `STATIONS` are `let`: read them at call time, never cache them.
- Board 3, Aloha Island Grand Prix (prototype, `ISLAND_PTS`, unlocked by winning Board 2: `save.islandUnlocked`): the right side of the track always faces the sea. `ISL.coast` (180 angle bins, `coastAt`) keeps the coast 40+ units outside the track. The volcano Mount Kaboom sits at the center (`volR`, `volDisc`, `ISL.TOP`), with a giant pineapple and tiki statues between it and the track. `islandDraw` draws the rainbow (fixed in the world far to the north, at z = -600), surf foam, dolphins (`ISL.pods`, circling and jumping) and tropical birds. Its intro shots are `'volcano'` and `'dolphins'` (`islandShot`).
- Add the next board to the menu (`#menu-screen`), `RULES`, and the scene switch in the main loop.

Testing in a cloud session: drive it with Playwright (Chromium with `--use-gl=swiftshader`). `window.__gb` exposes the game state and `startOffice` / `startRace` / `raceUpdate` for quick checks.
Write commit messages to a file and use `git commit -F <file>`.
