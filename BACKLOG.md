# Tiny Titans Football: backlog

Updated 2026-12-15 for v0.20.0. BC decides the order. The Game Shelf card picture is a loose ball with a defender diving at it from 2026-12-15 (BC on 2026-12-11: "you can choose the shelf pictures this time").

## Done

### v0.20.0 (2026-12-15: loose balls that bounce)

- BC, 2026-12-15: "Yes, loose balls", `PLAN_ARCADE.md` Release E item 5. One piece (`briefs/v0.20.0/`). Release E is done.
- A fumble pops out and bounces 2 to 4 times in odd directions, then rolls. A kick that nobody fields bounces on the way it flew. A dark disc under the ball shows how high it is.
- Run over a low ball to scoop it up and keep running. A fast ball is harder to grab and can be bobbled away. Dive on it (X) to fall on it for sure: the play ends where you land.
- Anyone can get it, either team. If your man is down or far away when the ball comes loose, you switch to your man nearest the ball. Dive and Switch work on offense too while the ball is loose. A hint shows how.
- The computer sends three men a side at the ball and the rest wait 5 yards off. Its men react after 0.85 to 1.25 s, so a loose ball lasts about 1 s and you get a real chance at it.
- Kicks: a bounce into the end zone is a touchback. A punt the kicking team picks up is downed for the other team at that spot.
- How to play and the game page have a loose ball line.
- Bots with ten times the fumbles (seed 101, 12 games): a loose ball lasts about 1.05 s and rolls about 4.7 yards. Most are scooped. With `--loose=off` the games equal v0.19.0 line for line.

### v0.19.0 (2026-12-15: hot hands)

- BC, 2026-12-15: "Yes, hot hands", `PLAN_ARCADE.md` Release E item 1. One piece (`briefs/v0.19.0/`).
- A receiver who catches three passes in a row gets hot hands. He glows orange while his team has the ball and catches a little better (8 points on the catch roll) until a pass to him falls incomplete or is picked off.
- Both teams. A "Hot hands!" callout shows when a receiver turns hot: gold for yours, orange for the computer's.
- How to play and the game page have a Hot hands line.
- Bots (seed 101, 12 games, both teams): a receiver turns hot about 3 times a game in 7 on 7 and 2 in 11 on 11. Hot receivers caught 80 percent in 7 on 7. Points did not rise in 7 on 7. With `--hot=off` the games equal v0.18.0 line for line.

### v0.18.0 (2026-12-15: the bullet pass on a double tap)

- BC, 2026-12-15: a double tap of a receiver's button throws a faster, lower pass. A single tap keeps today's higher throw. One piece (`briefs/v0.18.0/`).
- A, B, X, Y and keys 1 to 4: tap to throw, double tap for the bullet, hold for a lob. The bullet flies about 20 percent faster than the tap and about half as high, and it is a little harder to catch.
- A tap now waits 0.2 s after the release before its pass leaves, so the game can tell a tap from a double tap. The bullet leaves on the second press. A hold still lobs at once.
- Touch, a tap on a receiver, Aim's drag and RB throw and Auto pass are unchanged. The computer QB is unchanged.
- How to play and the game page's Keyboard and Controller lines say tap, double tap and hold.
- Bots (seed 101, 12 games, side 0): 7 on 7 completion 77.3 percent plain, 72.9 bullet. 11 on 11 61.5 plain, 60.1 bullet. Plain runs equal v0.17.0 line for line.

### v0.17.0 (2026-12-11: aim passing, the hot read and the newer save message)

- BC's pick of 2026-12-09: "go in your suggested order". Drag to aim passing (Release E item 4, idea 16) plus the newer save message the v0.16.0 hacker found. Two pieces (`briefs/v0.17.0/`).
- Aim passing: Settings "Passing" is Buttons, Aim or Auto (replaces the Auto pass toggle, an old Auto pass On becomes Auto). Drag back on the field to aim, let go to throw. The right stick aims and RB throws on a controller. A dotted white arc and a gold ring show the landing spot. Receivers within 8 yards run to it.
- The hot read (BC added on 2026-12-09): every pass play marks one quick throw for when the QB is in trouble. His route is red on the play card. Before the snap, a red dotted route and ring show on the field and his tag reads HOT. In 7 on 7 the back is the hot read on most plays.
- A save from a newer build: a note at the title, play blocked in that slot, the slot list says Newer version, the file is never written.
- Bots (seed 101): plain runs equal v0.16.0 line for line. Aim completion 56.8 percent in 7 on 7 (Buttons 79.8), 57.0 in 11 on 11 (Buttons 60.0).
- The fresh review found a throw under the Menu, a stale touch aim after a pause, an unwanted hold lob in Aim and receivers who stopped blocking after an aimed catch. All fixed before release.

### v0.16.0 (2026-12-08: cleanup and kickoff lanes)

- BC's pick of 2026-12-08: "Cleanup", the items cut from v0.15.0 plus small open fixes, with the speedrunner and hacker run this time. Then BC added lanes on kickoffs and less bunching. Four pieces (`briefs/v0.16.0/`).
- Kickoff lanes: the cover team runs down in lanes spread across the field and closes in near the ball. The two outside men keep contain and the kicker stays back as the safety. The return team sets a spread wall. On every play the chasers past the nearest two take angles, not one line at the carrier.
- Tackles at the sideline: a tackled carrier's body stays inside the lines. Restart or Continue mid-throw or mid-kick no longer finishes the clip at the new spot.
- The controller strip: the game's own font, Cancel always wins in the audible list, and checks at the small screen and the larger text sizes. Enter on the team screen's Back goes back.
- Tests: `controller_check` fails loudly, `qol_check` no longer fails on a busy PC, `basics_check` checks the Skip save.
- Bots (seed 101, 12 games): pieces A to C equal v0.15.0 line for line. With the lanes, 1 s after a kickoff catch the largest group within 3 yards fell from 4.8 to 2.3 players in 11 on 11 and from 3.3 to 1.6 in 7 on 7.

### v0.15.0 (2026-12-06: the team screen, the controller strip and tackles where both dive)

- BC's picks of 2026-12-06 (decision page `2026-12-06-ttf-team-screen-and-pad`), built in three pieces plus a merge (`briefs/v0.15.0/`).
- The team screen: team cards with a style word, the setup rows beside them, one tip line and a Play button. A press selects, Play starts. A controller picks with A, A.
- The controller strip: Xbox button icons at the bottom with what each button does now, only with a controller and only in play.
- Tackles where both dive: the tackler and the carrier dive forward and land face down. The Dive press uses the same forward dive. Built in code: the model has no forward dive clip.
- No gameplay change: plain bot runs equal v0.14.0 line for line.

### v0.14.0 (2026-12-06: truck, guided first game, timing by difficulty, Release F of `PLAN_ARCADE.md`)

- BC's scope of 2026-12-05, built in three pieces plus a merge and review fixes (`briefs/v0.14.0/`).
- The truck: Juke with the stick toward a tackler close ahead runs through him. A break chance by team power, a higher fumble chance on a fail, ready again 3 s after. The button reads Truck when a press would truck. A sideways or neutral stick still jukes.
- A guided first game: a new slot is offered three short plays (throw, run, tackle) before its first game, or two when the player will not play defense. New save field `basics`. Skip goes straight to the game. The guide never counts.
- Timing by difficulty: Easy widens the Quick defense windows and the kick meters 1.5 times, Hard narrows them to 0.85. Normal is unchanged.
- Bots (seed 101, 12 games): plain scores equal v0.13.0. `--truck`: side 0 41.2 points a game in 7 on 7 (38.2 plain), 22.8 in 11 on 11 (22.5). Quick defense, the computer's points: 7 on 7 Easy 20.2, Normal 34.0, Hard 33.2. 11 on 11 Easy 6.5, Normal 11.5, Hard 17.8.

### v0.13.0 (2026-12-06: polish from the second review)

- BC asked for an overall look at gameplay and UI with several agents (2026-12-05). Five reviewers reported: feel, UI, the first ten minutes, pace numbers and the genre. This release builds what needed no decision from BC, in five pieces (`briefs/v0.13.0/`).
- Hits and sound: a hit stop and a camera kick on every tackle and sack, sounds for the juke, burst, throw, catch, whiff, first down and sack, a gold Big play banner at 30 yards, callouts and a score pop. The juke goes away from the nearest tackler with the stick centred. Settings shows Screen shake and Reduce motion.
- Read the field (idea 14): open receivers in green, amber or red, first-game hints, the play name as a banner, Coach's pick, a tip for every play and a possession chip.
- Menus and screens (idea 15): a second press on Restart and Title, clearer call panels, a box score on the end screen, Start a season after an Exhibition, Difficulty, Rules and Defense on the team screen, Back at the top of the Season screen and a Next record line on the title.
- A smarter computer: fourth down choices, option reads, more jukes, the sack bonus only for passers, a `--diff=` switch for bot runs.
- Seeded games repeat, so `tests/model_check.gd` gives the same answer on every run. The ball slides between hands.
- Bots (seed 101, 12 games, both teams' points): 7 on 7 Classic 79.9 (79.2 in v0.12.0), Arcade 84.3 (79.2). 11 on 11 Classic 42.8 (32.2), Arcade 34.5 (33.3). The 11 on 11 rise comes from the computer going for it on fourth down (punts 3.5 to 1.9 a game) and live option plays.

### v0.12.0 (2026-12-05: Quick defense, Release D of `PLAN_ARCADE.md`)

- A Defense setting: Play it (default), Quick or Skip. BC's scope of 2026-12-05. A preference: a change applies at the next defense call.
- Quick: pick Blitz, Cover or Gamble, then time one press on a meter. Blitz sacks, Cover swats, Gamble picks or swats but a miss gives the receiver a step.
- Skip: the other team's drive is simulated and shown as one line, saved at once. A drive cannot run past the clock.
- Fixed for Quick game too: Title and Continue after their drive no longer undoes it, and a late drive can no longer score in the last seconds.
- Bots: Quick gives the computer 86 percent of its Play it points in 7 on 7 and 75 percent in 11 on 11. Skip roughly halves the plays a game. Quick saves only about 10 percent of live defense time. The meter windows are tight (0.08 to 0.12 s): BC to judge by hand.

### v0.11.0 (2026-12-05: Arcade rules, Release C of `PLAN_ARCADE.md`)

- A Rules setting, Classic (default) or Arcade. Arcade: 20 yard first downs and no kickoffs, the receiver starts at its own 25. A game keeps its rules. BC's scope of 2026-12-05.
- Fixed: the Players setting never reached a new game (it read a slot field that no longer exists), so every person's game was 7 on 7. Now `cfg_mode()`.
- The bug report gives the game's rules and players.
- Bots: Arcade 11 on 11 punts 6.6 a game and gets half the first downs of Classic. Watch it in play.

### v0.10.1 (2026-12-05: the ball in the hands and a new icon)

- BC: "change how the player holds the ball. It looks like its floating right now". The held ball rides the carrier's right hand bone. Runners tuck it against the chest while the left arm pumps. The QB and the punter hold it in both hands. A tackled carrier keeps it in his hand.
- Inside run handoffs go hand to hand at a mesh point. Wide runs and tosses use a short toss. Throws, punts and fumbles start from the hands. The ball is smaller (0.30 by 0.50) and rests on the turf and on its tip for kicks.
- New app icon (BC, 2026-12-05): Painted C, a flying football over a teal badge, made with Gemini. Options and source in `art_src/icon/`.

### v0.10.0 (2026-12-05: less waiting, Release B of `PLAN_ARCADE.md`)

- The wait after a play is 1.2 s, not 2.3. A press skips it after the first 0.4 s. Touchdowns keep 2.0 s so the cheer plays out. Kicks 1.0 s, the Quick game drive banner 1.3 s.
- On defense the snap comes 0.5 s after the presnap starts, not 1.7.
- Burst lasts 3 s, not 2, and is ready again 4 s after it ends. A burst meter beside the label drains while it runs and fills while it charges, gold when ready. The sprint stamina bar is cream now, so gold only means burst ready.
- A tackle takes 8 s off the clock, not 15. Bots: 7 on 7 45 plays and 80.6 points a game (was 34.8 and 60.3), big plays 34 percent (same). 11 on 11 48.5 plays, 34.5 points, 15 percent. A game takes about 10 minutes in real time (was about 9).

### v0.9.0 (2026-12-04: new players, style B cartoon)

- New player model in BC's pick, style B cartoon: made with Gemini concept art and Meshy (model, rig, library motions), colour baked in Blender. 3,069 triangles and 22 bones each (E3.1).
- Team colours paint the jersey, pants, helmet and trim. Socks and stripes take a darker jersey colour, as in the approved picture.
- Toon shading with a soft rim light and a dark outline. Numbers on the chest and back.
- 11 clips: idle, walk, run, throw, catch, dive, block, knocked down, get up, kick and cheer, timed to the game.
- Calmer run (BC): the arms pump about 1.7 times a second at a sprint, down from 3.
- Linemen wider, receivers and corners slimmer. The old players come back if the model fails to load.
- New `tests/model_check.gd`.

### v0.8.1 (2026-12-04: camera views and landscape only)

- Camera views (BC's pick): Behind (as before) and Side, a broadcast view from the sideline that follows the ball. Settings, Camera. In game: C, the right stick press or the Camera button at the top. The stick follows the view.
- Field goals and extra points aim from Behind in both views.
- Landscape only (BC, 2026-12-04): Android locks to landscape. A tall browser window shows "Turn your device sideways to play" and pauses. The upright layout and camera are gone. Override row 12 (G6.1, G6.18).
- New `tests/camera_check.gd`. `tests/orient_test.py` now checks the turn card.

### v0.8.0 (2026-12-04: snappy movement, Release A of the arcade plan)

- Fast cuts for the player you control: a 90 degree cut 0.18 s, a reverse 0.27 s. The computer keeps the old rate.
- A 0.15 s buffer for juke, dive and burst. Toggle sprint wired. Touch stick dead zone. Defense C reads Dive. A no longer sprints on defense.
- Run cycle up to burst speed. Softer whiffs (0.5 s). Blocks keep 45 percent speed and never catch a receiver you control. Tighter camera. Jukes 0.26 s and 75 percent. Bad-throw picks 10 percent. Catch reach 2.5 yd. Lob hold 0.30 s.
- New `tests/feel_check.gd` and `tests/buffer_check.gd`. The five release plan is in `PLAN_ARCADE.md`.

### v0.7.0 (2026-11-22: Quick game and the kit update)

- Quick game mode (idea 19, from the Retro Bowl review, BC's pick for the one-hour scope). Offense only. Your drives start at your own 25. The other team's drives are simulated and shown as one line. Two halves, no kickoffs, no punts played, a tie stands. About 5 minutes at the default quarter length (measured in v0.13.0: four 2 minute quarters, 9 to 10 real minutes).
- Sim this week on the Season screen, with a second press. It counts in the standings only.
- Shared kit 1.15.0 to 1.27.0. Full screen by default in the browser (G5.11). No 60 frame cap: up to 120 frames a second (G6.20). 1080p and wider screens edge to edge (G6.21).
- Camera, turning and leaning ease the same at 30, 60 and 120 frames a second. New `tests/fps_check.gd`.
- Two models from this release (G0.17): Fable 5.2 plans and checks, Opus 5.5 helpers build.
- Banked for later on the branch `ttf-dynasty-rules`: the Dynasty rules (4,282 checks). Not in this build.

- v0.6.4 (2026-11-19): Godot 4.7.2 (G6.19), no change to play. BC's Needs work on running, passing and tackling waits for his details.

- v0.6.3 (2026-11-18): start screen title (G5.21 Title, asked for by BC). The name sits in the dead center, above the buttons, in Graduate (SIL Open Font License 1.1), on the start screen, the game page and the Game Shelf card. Kit 1.15.0.

- v0.6.2 (2026-11-18): match music (G5.21, asked for by BC). A match now plays "Funk Game Loop" under the crowd, different from the title track. The title track is "Stage 3" (the v0.6.1 note named the wrong song).
- v0.6.1 (2026-11-18): start screen music (G5.21, asked for by BC). The title track is its own "Rock on Chicago", now started at once off the web (`_unlock_audio()` from `_ready()`). On Android and desktop it starts with the start screen, in a browser on the first press. No two games share a title track.

### v0.6.0 (2026-11-17: Back at the top, landscape and portrait)

- Back at the top left of every full-screen panel (asked for by BC, G5.30): Settings, slot list, play mode, team, How to play, Records, Change controls. The header never scrolls.
- Plays fully in portrait and landscape (asked for by BC, G6.18). Menus keep their size upright. Teams in one column, play cards three across, Menu row under the scoreboard, banners wrap. Portrait camera keeps the side-to-side view.
- Turning the device mid-game keeps the game.
- How to play text 18 instead of 15 (G5.26), scrolls when long.
- `tests/orient_test.py`: five sizes, every panel, a turn mid-play. `tests/pad_test.py` walks the stacked start screen.
- Pilot for kit 1.13.0.

### v0.5.2 (2026-11-17: Release 7, the standards review pieces, kit 1.12.0)

- Records page with 10 achievements and 6 stats, Change controls with Sprint Hold or Toggle, Picture and Battery saver, backup codes, old-save checks, an error log and crowd sound at one loudness level.

### v0.5.1 (2026-11-17: new music)

- New title music (asked for by BC, picked from three options): "Stage 3" by Juhani Junkala, CC0. Replaces "Rock on Chicago". Loudness matched to the old track.

### v0.5.0 (2026-11-17: new players, run cycle and celebrations)

- New player look (asked for by BC). Built in code to match BC's approved Gemini views (front, side and back in `art_src/reference/`): a big rounded helmet, a face mask cage, a face with eyes, huge rounded shoulder pads, bare arms, big mitten gloves, pants, sock bands and cleats. Low-poly faceted shapes like the reference.
- Team colour zones from the approved art: jersey, pads and sock bands in the team jersey colour. Pants and socks in the team pants colour. The helmet in the team helmet colour. Charcoal face mask, gloves and cleats for every team. Numbers on the chest and back.
- Better run cycle (asked for by BC): two-part legs with a knee fold, arms that pump with bent elbows, a forward lean that grows with the burst and a bob each stride. Blockers lean in with their arms out. The field goal holder kneels on one knee.
- Touchdown celebrations (asked for by BC): jump, flex, spin and a high-knee dance. Each player has one, so the team mixes them up.
- Still one shared mesh per body part: 16 draw calls for every player on the field.
- Shared kit 1.11.0 (unchanged).

### v0.3.3 (standards release: the rules agreed on 2026-11-15)

- Hints follow the device used last: keys, Xbox buttons or touch buttons. The title card shows that device's controls only (G5.14).
- The game pauses when the controller in use disconnects (G5.15).
- The Menu reads Resume, Settings, How to play, Restart, Title (G5.16).
- Copy bug report in Tester tools (G5.10).
- Privacy page. No internet permission in the APK (G6.13).
- A GitHub Release with the APK for every version. The game page keeps the newest two APKs (G2.10, G1.12).
- Shared kit 1.8.0. This game is the pilot for it.

### v0.3.2 (standards release: Settings and save slots)

- One Settings menu, the same in every game from now on (asked for by BC, G5.11). Music and Sound in five levels. Full screen in the browser. Frame rate number. Rumble. Then Auto pass, Players, Quarter length and Controls. Then Text size and Reset settings. Every change saves by itself. No Save button.
- Five save slots (asked for by BC, G5.12). A Slot button on the title card opens the list. Each slot has its own record, season and saved game. Delete on every used slot, with a second press. Your save from v0.3.1 is now slot 1.
- Settings are kept apart from the slots, so deleting a slot never changes them.
- Shared kit 1.7.0. This game is the pilot for it.

### v0.3.1 (standards release, no new football)

- Debug menu (asked for by BC, G5.9). Settings shows Tester tools in test builds. A code opens it. Tools: Home score +7, Away score +7, Quarter, Clock to 10 seconds, Final play, New season at week 1, Jump to week 4, Jump to week 6, Jump to the Title Game, Difficulty, Pretend camera notch, Reset the save, Load the test save, a frame rate and memory readout and game speed x1, x2 and x4. A red DEBUG tag shows while it is unlocked. Works with touch, a keyboard or only an Xbox controller.
- Own app icon set (asked for by BC, G6.10). One 1024 master. Android launcher icon and adaptive icon set for the first time.
- Source moved to the private repo (BC, G1.7). The public repo now holds only the game page, builds, release notes and this backlog.
- Game page line reads `Version 0.3.1. Release notes · Backlog` (G1.8).
- Test gate: test what changed (G7.9). The 12 bot games and the bot season no longer run on every release.
- Shared kit 1.6.0. This game is the pilot for it.
- Fixed: `project.godot` said version 0.2.0.

### v0.3.0

- Season mode (asked for by BC). 6 weeks against the other 3 teams, twice each. The other game each week is simulated from team ratings. Standings with W, L, T, points for and points against. The top 2 meet in the Title Game, which goes to more overtime until someone scores. Saved on the device. End season takes two presses.
- Burst button (asked for by BC). 2 seconds at 1.3 times top speed, ready again 5 seconds after it ends. F, LT or the Burst button with a gold charge ring. Hold-to-sprint stays on Shift, RT and the Sprint button. A runner on a burst is a little harder to tackle.
- Continue a game. Saved at every play call, kickoff and try. The title card shows the score of the game in progress.
- Pause when the game loses focus. The Menu opens and the clock stops.
- Skip the wait after a play with A, Space or a tap.
- Run it again: the play call opens on your last play, marked Last. Defense too.
- Settings panel on the title card and in the Menu: Music, Sound effects, Vibration, Auto pass, Players and Quarter length (1, 2 or 3 minutes).
- Vibration on tackles, stronger on sacks and fumbles. Phone buzz and controller rumble. Android asks for the vibration permission.
- Clearer team screen: Practice mode and Auto pass show On or Off in words. A Back button.
- B goes back on every screen. The D-pad stays inside each panel and on the play cards. The play card gets the focus back when the Menu closes.
- How to play in two columns so it fits on the screen.
- New tests: `tests/qol_check.gd` (30 steps) and the `--season` bot run. The browser and pretend-controller tests cover Settings, the season screen and the burst.

### v0.2.0

- 7 on 7 is the default game (asked for by BC). Offense: 3 linemen, a QB, a running back and 2 receivers. Defense: 3 linemen, 2 linebackers and 2 defensive backs. Full 100-yard field. Kickoffs and punts are 7 a side too.
- 11 on 11 stays a choice. Players on the team screen. Saved on the device.
- Full Xbox controller support (G5.8). Every screen works with only a controller. A chooses, B goes back, View or Menu opens the Menu. The game page has a section on pairing an Xbox controller.
- Kickoffs and punts you play, with a kicker, a timing meter and returns. Touchbacks, muffed punts and safeties with a free kick.
- Interceptions and fumbles are live. Run them back for a score.
- Two-point tries after a touchdown. Sudden death overtime when tied after four quarters. Halftime kickoff.
- Playbook: 33 offensive plays on four tabs (Short, Deep, Run, Option) and 20 defenses on four tabs (Man, Zone, Blitz, Run).
- Option plays (asked for by BC): Speed Option Right, Speed Option Left, Pistol Option, Zone Read and Zone Read Left. Pitch to the back with E, B or the Pitch button.
- More running plays (asked for by BC): Counter and Stretch Right join the Run tab.
- Auto pass setting (asked for by BC): the QB throws for you and you take the catcher. On the team screen and in the Menu. Saved on the device.
- Hot routes and audibles before the snap. Tap a receiver's button for a bullet, hold it for a lob.
- Difficulty: Easy, Normal and Hard.
- Jersey numbers, a holder and kicker on field goals, bigger linemen.
- Kick camera shows the kicker, punter and holder. The near goal posts hide when they block the view.
- Players draw as 10 batches. The browser test shows at most 34 draw calls.
- Sound effects as short mono files. Crowd loop and title music.
- Safe area support for phones with a notch. Saves go through the shared save store and survive closing the app.
- Signed with the real key. Shared kit 1.5.0.
- All 15 engineering open items from v0.1.0 fixed (see `STANDARDS_OVERRIDES.md`).

### v0.1.0

- 11 on 11 exhibition game against the computer. Four 2-minute quarters.
- 8 offensive plays and 4 defenses with play diagrams.
- Pass to four receivers, sprint, juke, dive, tackle and switch defender.
- Downs, first downs, touchdowns, safeties, interceptions, fumbles and turnovers on downs.
- Field goals and extra points with a timing meter.
- 4 fictional teams. Practice mode. Keyboard, controller and touch controls.
- Win, loss and tie record saved on the device.
- v0.3.4 (2026-11-16), sound fix (BC 2026-11-16: no music in the browser). The Music and Sfx buses come from `default_bus_layout.tres` instead of `AudioServer.add_bus()` at runtime, which left every sound silent in the browser build. New `tests/audio_test.py` measures the page's real sound output. Version code 7.
- v0.3.5 (2026-11-16), sound effects in the browser. Found while fixing Tiny Tailwind's silent laser (BC said "yes" to the fix). Every sound effect had been silent in the browser: the Sfx bus in `default_bus_layout.tres` named no send, and with `default_playback_type.web=1` (sample playback) the browser plays such a bus nowhere. Music has a send, so it played. The Sfx bus now sends to Master. `tests/audio_test.py` now also checks that every bus names a send. A recording of the page with the music cut: one faint blip on v0.3.4, clear whistle and clicks on v0.3.5. Android was not affected. Version code 8.

## Now

- Next: BC picks. `PLAN_ARCADE.md` is done (Releases A to F). Open: dynamic difficulty (brief written, `briefs/v0.7.0/03_dynamic_difficulty.md`), penalties (idea 1), the 7 on 7 playbook (idea 13), Dynasty mode (rules banked on `ttf-dynasty-rules`) and the decisions waiting on BC below.
- From v0.20.0, small and open:
  - Not felt by a person yet: whether a 1 s scramble feels right, whether the computer's 0.85 to 1.25 s reaction is too kind, and whether the hint and the Switch to the nearest man help on a phone and a controller.
  - The team that fumbled gets the ball back less often than in v0.19.0: over seeds 101 to 103, 7 on 7 23.8 against 34.7 percent and 11 on 11 31.9 against 35.4 percent. Real football is about half. Defenders pursue the carrier, so they are nearest when it pops out.
  - Loose balls never go out of bounds: at the edge of the field they stop. A fumble at the sideline can jump about a yard inward when it pops.
  - A kickoff the kicking team recovers is still a live ball it can run with. Real rules let it keep the ball but not advance.
  - From the v0.20.0 review: after a Switch while loose, the man the person leaves is ready to grab at once (he drew no reaction time). The computer's dive roll comes once a frame, so its timing moves a little with the frame rate (the ball's path does not). `loose_nums.near` is unused while loose balls are on.
  - The ball now draws in the transparent pass in every state, so the disc never covers it. Not seen in a real browser or on a phone yet.
  - Seed 101 never rolled a punt into the end zone or had the kicking team down one. Those rules are proven by `loose_check` only.
- From v0.19.0, small and open:
  - Not felt by a person yet: whether 8 points on the catch roll feels like a reward, and whether three catches in a row comes too often or too rarely.
  - The glow is thin on a far receiver in the Side view. A wider line broke the jersey number, so a thicker far glow needs another method (a ground ring or a second pass).
  - The hot read tag says HOT (red) and hot hands glow orange. Two different things share the word. BC to say if one should be renamed.
  - From the v0.19.0 review: a "Juked him!" callout within 1.2 s of the catch replaces "Hot hands!".
  - From the v0.19.0 review: `hands_check` ends runs and sacks with `end_play` instead of playing them. `_glow_tick` sets two shader values every frame even when nobody glows (no allocation, tiny cost).
- From v0.18.0, small and open:
  - Not felt by a person yet: the 0.2 s wait on a single tap. If a tap feels late, `BULLET_GAP` can drop to about 0.15 s. Below that a double tap gets hard to hit.
  - At a very low frame rate (2 to 4 fps, a headless browser) only one frame falls inside the wait, so a double tap can miss. At 60 fps there are 12 frames.
  - Touch has no bullet. A double tap on a touch throw button throws the plain pass. BC to say if touch should get one.
  - How to play at Larger text on a 667 x 375 phone: the panel is about 1180 wide in a 1024 wide canvas (two 560 px columns). The same in v0.17.0. Found by the v0.18.0 builder, not fixed.
  - From the v0.18.0 review: `bullet_check` has no case for crossing the line, the turn card, the debug menu or a hit stop during the tap's wait. The code handles all four.
  - From the v0.18.0 review: `web_test.py` waits 350 ms after the tap on 2. At 2 to 4 fps that can be one frame, so the pass may leave from a moving QB. Waiting for the ball to leave the hands would be exact.
  - From the v0.18.0 review: a double tap made wholly inside a hit stop counts as one tap. Rare, since the QB seldom holds the ball in a hit stop.
- From v0.17.0, small and open:
  - Next in `PLAN_ARCADE.md` Release E: hot hands, then loose balls that bounce (BC's order of 2026-12-09). Both shipped (v0.19.0, v0.20.0).
  - Not seen by a person yet: aim passing on a real phone (the ring must not flicker, the left stick while the right hand aims), and the arc from the Side view.
  - The newer save note shows a blank line between its two sentences.
  - The kit toast fills a parent of size 0 and can open off screen in every game. TTF sets the anchors from the game side for the newer save note. Achievement toasts may not show. A kit fix needs BC's yes (G0.13).
  - Aim is harder than Buttons in 7 on 7 (56.8 against 79.8 percent for the bots). Not tuned: BC to judge by hand.
  - From the v0.17.0 review: in Buttons, a touch held on a receiver across the Menu loses its release, so the 0.7 s lob can fire after the Menu closes. Not new.
  - From the v0.17.0 review: Load code in the slot list refreshes the list in the kit and wipes the Newer version mark until the list opens again.
  - The hot read tag keeps the yellow tag colour. Only the text says HOT (the colour lives in `player.gd`).
  - Desktop Godot checks share one settings file. Two checks at once, or a killed check, can leave a setting changed (Defense on Skip broke two checks in the 0.17.0 gate). Run the checks one at a time or give each its own user dir.
  - Change controls does not list Aim throw (RB and the pass buttons are not remappable).
  - The kit's `sync_common.sh --check` fails on every Windows checkout with `core.autocrlf` true: the lock hashes LF files. All 85 files match with line endings ignored. A kit fix needs BC's yes.
- From v0.16.0, small and open:
  - The end zone back line is not tested for a tackled carrier's body (only the sidelines are).
  - From the v0.16.0 review: the pursuit angles show no measured change on scrimmage plays at 1 s. `lanes_check` has no 2 s before numbers and runs Classic only. It does not check contain or the kicker as safety.
  - From the v0.16.0 review: the strip and pad now ask for the Label theme font, but the game sets no theme font, so it is the same default font as before. A real game font would need a theme.
  - The lanes raise Arcade scoring a little. Over seeds 101, 202 and 303 (36 games each): 11 on 11 Arcade 34.8 to 37.7 points a game (+8 percent), 7 on 7 Arcade 81.4 to 89.5 (+10 percent), 7 on 7 Arcade return yards 20.2 to 24.3 (+20 percent). Seed 101 Classic: 7 on 7 79.9 to 85.1, 11 on 11 42.8 to 42.3. Not tuned further.
  - Not seen by a person yet: the kickoff lanes on a real return you play, and the pursuit angles from the Side view.
  - Notes from the v0.16.0 hacker: achievements can be added by editing the save (`ach` and `stats` are capped, not checked; personal records only). The debug code pad has no lockout or try limit (a kit matter, BC's yes first).
- From v0.14.0, small and open:
  - Done in v0.16.0: Skip on the basics offer was lost after a reload in the browser (found by the speedrunner, 5 of 5). Godot dropped the sync of the second write in the same frame. Fixed with a trailing sync 0.5 s and 2 s after any save. Left: a reload within about 0.5 s of a save can still lose it.
  - Quick defense on Hard in 7 on 7: the computer scored 33.2 a game against 34.0 on Normal (seed 101, 12 games). The hit rate falls as it should (39 to 37 percent is noise). A wider run would tell.
  - Found by the v0.14.0 hacker: `?test=0` and `?test=false` turn the test hooks on, because the kit's `TestBridge.has_flag` only asks whether the key is there. Not new in v0.14.0. A kit change, so BC's yes first (G0.13).
  - Not seen by a person yet: the truck in Side view, the Truck label on a real controller and on a phone, the guide on a phone.
- From v0.13.0, small and open:
  - The computer's option QB almost never pitches (0.1 a game in 7 on 7). In 11 on 11 three option and read plays average 3.4 to 3.9 yards against 6.3 for all runs. Tune `OPT_KEY_OUT` and `OPT_PITCH_OUT`.
  - Arcade 11 on 11 still punts 4.9 times a game against 1.9 in Classic. Brief 04 aimed for no more than Classic.
  - Quick defense in 11 on 11 now holds the computer to 57 percent of its Play it points (75 percent in v0.12.0), because Play it scoring rose.
  - At Text size Large and Larger the Menu row reaches over the score box while the game is paused. A smaller row font or a second row would fix it.
  - A carrier tackled on the tick he reaches the goal line is down at the goal line, not a touchdown. The same order as before v0.13.0.
  - At 667 x 375 with Text size Larger the play call panel covers the possession line and the tip line sits at the bottom edge. Coach's pick can sit on a tab that is not open first. A touch throw button can cover a receiver's tag.
  - Not heard or seen by a person yet: the sound pitches in a browser, the juke hop in Side view, the score pop, touch hints on a real phone.
- Arcade plan (BC, 2026-12-04): a full review by four agents (movement, pace and rules, bot data, outside research) led to `PLAN_ARCADE.md`: Release A snappy movement, B less waiting, C Arcade rules, D Quick defense, E big moments. BC said "Yes, start A". v0.8.0 is Release A.
- Camera views (BC, 2026-12-04): "I want multiple camera angles, side and from behind the offence". BC picked two views, Behind your team (today) and Side view, switched in Settings and with an in-game key. Ships as v0.8.1 after v0.8.0.
- Release B shipped in v0.10.0, Release C in v0.11.0, Release D in v0.12.0. v0.13.0 shipped the juice from Release E (item 2). The rest of Release E shipped later: drag to aim passing in v0.17.0, hot hands in v0.19.0 and loose balls in v0.20.0.
- New player look (BC, 2026-12-04): "we need better images and animation. I dont like how the players look currently". BC picked style B, cartoon, from three pictures, and approved its style block. Front, side and back look views are made (`art_src/players/`). Next: Shipped in v0.9.0. Later: a forward dive tackle clip and a push clip for blocks. Plan in `CHARACTER_SPEC.md`.
- Shelf card picture (BC, 2026-12-05): option A, a pass in the air with the new players.
- Landscape only (BC, 2026-12-04): "this game can be horizontal only, remove vertical gameplay". In v0.8.1.
- Bot baseline after v0.8.0 (seed 101, 12 games): 7 on 7 60.3 points, 34 percent of snaps 20+ yards. 11 on 11 24.7 points, 17 percent.

- Staged for the next release (BC, 2026-11-19, 10:32 PM): full screen by default in the browser (G5.11, standards 19b). Pull kit 1.17.0 with `sync_common.sh`: the game goes full screen on the first tap, click or key press, and remembers when the player turns it off. Test: `tests/common` browser run, first click sets full screen. Also take G6.20 (120 frames a second) at the same release.
- Playtest sweep results (BC, 2026-11-19, 8:59 PM):
  - Good: code-built players and celebrations, Stage 3 music level, upright camera.
  - Needs work (details asked): overall feel of running, passing and tackling.
  - All judgment calls from v0.4.0 to v0.6.0 confirmed.
- v0.7.0 scope set (BC, 2026-11-22, 7:01 PM): all 12 ideas from the Retro Bowl review, ideas 16 to 27. See Next below.
- Go (BC, 2026-11-22, 7:08 PM): "go" on the v0.7.0 release plan (`PLAN_v0.7.0.md`), with its 13 judgment calls as written. The build is under way, piece 1 first (kit 1.27.0).
- Scope cut (BC, 2026-11-22, 7:57 PM): v0.7.0 is the kit update plus Quick game mode and Sim this week. See Next below.

## Next: after v0.7.0 (v0.7.0 shipped 2026-11-22 with the scope BC cut at 7:57 PM: "cut down the scope to only 1 hour")

BC first put all 12 Retro Bowl review ideas in v0.7.0, then cut the release to about one hour of work and picked Quick game mode to go with the kit update.

In v0.7.0:

1. Quick game mode and Sim this week (idea 19).
2. The newest kit (1.27.0), full screen by default in the browser (G5.11), 120 frames a second (G6.20) and 1080p and wider screens edge to edge (G6.21).
3. Two models (G0.17), the desktop app as the chat's home (G0.18) and the fresh review (G7.14).

After v0.7.0, BC picks the order:

- Dynamic difficulty (idea 18). Brief written: `briefs/v0.7.0/03_dynamic_difficulty.md`.
- Aim passing (idea 16). Brief written. BC's pick: dotted arc and landing ring.
- Swipe moves and the truck move (idea 17). Brief written.
- Dynasty mode (ideas 20 to 27). The rules are built and tested (`TTCareer`, 4,274 checks) and banked on the branch `ttf-dynasty-rules` in game-studio. Still to build: the screens, the star ratings on the field and the Coach's call cards in the talk box. BC's picks stand: Dynasty, Titan Tokens, Coach's call, a gold star over the helmet and the four new teams.
- Still due from the standards at a later release: daily goals (G4.19), player level (G4.20) and trophies for season results (G4.18).
- Penalties (idea 1) and the 7 on 7 playbook (idea 13).

Open:

- BC's details on the feel of running, passing and tackling (2026-11-19).
- Quick game follow-ups from v0.7.0: the scoreboard still says Q1 to Q4 in a Quick game (halves would read better). A season finished only with Sim this week still earns the season achievements. `tests/pad_test.py` and `tests/orient_test.py` cover the new screens and have not been run. The Quick game end screen has not been seen in a browser.
- No fresh review (G7.14) ran for v0.7.0, to save tokens (BC, 2026-11-22, 8:39 PM).
- Override row 11 in `STANDARDS_OVERRIDES.md` (G4.20) stays Proposed until BC approves it. It matters only once Dynasty ships.

## Asked for by BC, not built yet

1. Player models from Patch.gg. Patch.gg has no American football player model. v0.5.0 built the players in code from BC's Gemini views instead (BC's pick, 2026-11-17).
2. A Meshy 3D model of the Gemini player, rigged, as a later option. Heavier on phones than the code-built players.
3. Suno music, second in line (BC, 2026-11-16, G8.7 now in force). Menu and halftime music, or a custom title track. v0.5.1 replaced "Rock on Chicago" with "Stage 3" from Patch.gg (BC's pick). Replaces idea 11 (more music from Patch.gg).

## Ideas to choose from (BC picks by number)

1. Penalties: offside, holding and pass interference.
2. Gameplay sliders (speed, tackle strength, pass accuracy).
3. Team and uniform editor.
4. Weather and night games.
5. Instant replay.
6. Two players on one device.
7. Fatigue and substitutions.
8. Play designer.
9. Sideline players and referees.
10. Spectate mode: the computer plays both sides. The `--demo` test switch already does this.
11. More music from Patch.gg for menus and halftime.
12. Onside kicks.
13. 7 on 7 playbook: plays drawn for 7 a side. Today 7 on 7 uses the 11 on 11 plays with the extra players taken out.
14. Done in v0.13.0. Open receiver colours. Each receiver's button label turns green when open and red when covered. A help for new players.
15. Done in v0.13.0. Box score at the end of the game: passing and rushing yards, completions and the longest play.

From the Retro Bowl review (2026-11-22). Idea 19 is in v0.7.0. The rest wait for BC's pick. Sizes are estimates.

16. Drag-to-aim passing (M). A third passing style beside the receiver buttons and Auto pass. Pull back, see the arc, release to throw to a spot ahead of the receiver. The right stick aims on a controller.
17. Swipe moves and a truck move (S to M). On touch, swipe up or down to juke and forward to dive. A new truck move lowers the shoulder through a tackler, on every device.
18. Dynamic difficulty (S). A fourth choice beside Easy, Normal and Hard. Wins make the computer tougher. Losses ease it.
19. Quick game mode (M). Offense only. The defense is simulated and shown as a one-line result. A full game in about 5 minutes. The season screen gets Sim this week.
20. Limited audibles (S). The quarterback's rating sets how many audibles a half allows. Dynasty mode only. Needs idea 21.
21. Star players with ratings and XP (L). A few named, fictional stars per team who level up with play.
22. Credits, fans and morale (M). One currency earned from wins: Titan Tokens. A bigger fan base pays more per win. Low morale means more fumbles.
23. Coach's call cards (S to M). One-tap choices between games, such as who to praise after a win. Shown in the talk box (G5.20).
24. Facilities and coordinators (M). Two buildings to upgrade: a stadium for fans and a training centre for XP. Two coordinators with star ratings and traits. No rehab centre: this game has no injuries (calm level, G4.1).
25. Off-season draft (L). Three rounds. Scouting shows a rookie's potential.
26. Dynasty history (M). Many seasons in one dynasty. Player awards each season, a hall of fame the player picks and a champions list. Personal records only (G4.4).
27. Bigger league (M). More teams, a longer season and a playoff bracket. Today: 4 teams, 6 weeks and a 2-team Title Game.

## Unfinished standards items (2026-11-15)

From the Open items in `STANDARDS_OVERRIDES.md`, plus what has not been tried on a real device. Each line comes off when it is done. BC picks when.

- G5.14: two short hints still name more than one device: the audible list and the choice after a touchdown.
- G5.18: time from opening the page to the first picture, measured on a phone.
- Real device check: a phone, the Retroid, an Xbox controller and sound. Nothing has been tried on a real device yet (G7.10 is not in use, BC tries each build).

## Later

- Google Play release.
- Online play.

## Not planned

- Real league, team or player names.
- Anything copied from Maximum Football or another game.

## Decisions from BC

- 2026-12-06 (decision page `2026-12-06-ttf-team-screen-and-pad`), for the release after v0.14.0:
  - Pick your team screen: "One screen, cards and setup". Team cards on the left with a style word (Strong, Fast, Strongest, Sure hands), Difficulty, Players, Rules and Defense as rows on the right, Practice and Auto pass as toggles, one tip line for the row in focus and a big Play button. A team press selects, Play starts.
  - Controller button hints in play: "One strip at the bottom". Shown only while a controller is in use, Xbox button icons (A green, B red, X blue, Y yellow, RT and LT), the words follow the moment (Snap, Juke or Truck, Dive, Audible, Sprint, Burst).
  - Tackle animation (BC: "it doesnt look like getting tackled, its too cartoon", "it should be a diving animation, not a cartoon falling animation"): replace the knock-down clip on a tackle with a dive. BC: "Both dive": the tackler dives into the carrier and the carrier goes down forward. The model has no forward dive clip, so v0.15.0 builds the forward dive in code (a held frame, pitched forward to lie face down), also for the Dive press. BC saw the tackle picture strips on 2026-12-06: "Looks good".
- 2026-12-05: Release C, Arcade rules. A Rules setting, Classic or Arcade, Classic stays the default. Arcade: 20 yard first downs and no kickoffs (the receiving team starts at its own 25). Not taken: two-point try from the 5, Go for 3, catch-up boost. Ships as v0.11.0.
- 2026-11-22, 8:39 PM: "finish the next change and add the rest to backlog when i have enough tokens to finish". v0.7.0 ships with Quick game. Everything else waits in Next. Yes to cloning game-signing for this APK.
- 2026-11-22, 7:57 PM: "cut down the scope to only 1 hour". Picked Quick game mode to ship with the kit update. The other ideas move to later releases.
- 2026-11-22, 7:19 PM: decision page picks (https://bclark10121-cloud.github.io/bc-decisions/2026-11-22-tiny-titans-v070/). New teams: Dune City Scorpions, Glacier Point Foxes, Pine Ridge Badgers and Lantern Bay Lobsters. Aim arc: dotted arc and landing ring. Star marker: a gold star over the helmet. Names: Titan Tokens, Dynasty (the long mode, not Career), Coach's call and Quick game.
- 2026-11-22, 7:08 PM: "go" on the v0.7.0 release plan. The 13 judgment calls in its section 11 stand as written.
- 2026-11-22: Asked for a review of Retro Bowl's features to make this game better. "add all your suggestions to the next release": ideas 16 to 27 are the v0.7.0 scope.
- 2026-11-22: "One big v0.7.0", not three waves.
- 2026-11-22: Drop the rehab centre. No injuries, no change to the calm level.
- 2026-11-22: Upgrades raise real ratings in Career mode only. Exhibition and Season stay even. Logged as Proposed override row 11 (G4.20) for BC to approve.
- 2026-11-22: Plan first. BC says go before any build.
- 2026-11-22: The between-games layer (ideas 21 to 27) adds to the 2026-11-14 focus on on-field play. Pillar 1 (call it, then run it) is unchanged: Career is a mode around the same games.
- 2026-11-16: "yes" to fixing the silent sound effects found in Tiny Tailwind wherever the same route was missing. Shipped here as v0.3.5.
- 2026-11-14: Focus on on-field play. Godot for Android and browser. Angled camera with low-poly 3D.
- 2026-11-14: 11 on 11. Arcade feel. Use Patch.gg.
- 2026-11-14: Name is Tiny Titans Football. BC kept the name after seeing the overlap notes (DC Comics "Tiny Titans", Tennessee Titans).
- 2026-11-14: Keep the test signing key for now. Ended in v0.2.0: it uses the real key.
- 2026-11-14: Game standards and engineering standards are two separate files. Rule ids carry G and E prefixes. One `STANDARDS_OVERRIDES.md` per game. The master copy lives in the private repo `game-standards`.
- 2026-11-14: Fix the engineering open items in `STANDARDS_OVERRIDES.md` as part of v0.2.
- 2026-11-14: v0.2 scope picked: kicking game and returns, feel and polish, bigger playbook, season mode.
- 2026-11-14: Apply only the standards that fit a sports game. Claude uses its judgment and BC tests the result.
- 2026-11-14: Add more running plays with option runs and an auto pass setting.
- 2026-11-14: One source. The standards live only in the private repo `game-standards`. The shared kit is pulled into this repo with `sync_common.sh`. The signing key lives in the private repo `game-signing`.
- 2026-11-15: 7 on 7 is the default game in v0.2.0 and 11 on 11 stays a choice. Option plays ship in v0.2.0. The 2 second burst button comes in v0.3.0.
- 2026-11-15: 7 on 7 offense: 3 linemen, 1 QB, 1 RB and 2 WR. Defense: 3 linemen, 2 linebackers and 2 defensive backs. Full field.
- 2026-11-15: Controller passing stays on A, B, X and Y, the button shown on each receiver. Shoulder buttons stay for sprint, switch and hot routes.
- 2026-11-15: Tag line is "Arcade 7 on 7 and 11 on 11 football".
- 2026-11-15: Every release updates The Game Shelf card with every relevant change, in the same push.
- 2026-11-15: Xbox controller support per G5.8, with Xbox button names and a pretend-controller browser test.
- 2026-11-15: Claude picks the quality of life items for v0.3.0 (BC: "use your best judgement").
- 2026-11-15: v0.3.0 holds the burst button, season mode and the quality of life items together (BC: "move forward with the next release").
- 2026-11-15: LT is the burst and RT stays hold-to-sprint. BC asked for RT, then kept LT.

## Judgment calls made in v0.20.0

1. A dive that reaches the ball always gets it and ends the play where he lands. A scoop is a roll (0.85 for a slow ball down to 0.35 for a fast one, times the team's hands) and keeps the play live. A miss bobbles the ball away.
2. The computer's men wait a reaction time of 0.85 to 1.25 s before they may grab. The person's man waits only 0.25 s. Without it the computer took the ball in 0.6 s and a person never got a chance.
3. The computer sends three men a side at the ball. The rest stop 5 yards off, ready to block.
4. At the fumble, control moves to the person's man nearest the ball when his man is down, stunned, in a block or more than 6 yards away. With no man controlled (Quick defense, Auto pass) the computer plays it.
5. While loose, A is Switch (as on defense), so A does not sprint. RT and Shift still sprint.
6. The dive aims at the ball unless the stick points more than 45 degrees away.
7. Loose balls stay inside the field. No out of bounds rule for them.
8. Kicks nobody has held: into the end zone is a touchback, and a punt the kicking team gets is downed for the other team. A kickoff the kicking team recovers stays live.
9. The ball draws in the transparent pass in every state, so its disc never covers it.
10. No new sound: a quiet thud on each bounce from the hit sound, a click on a bobble.

## Judgment calls made in v0.19.0

1. A streak belongs to one receiver: only passes thrown to him count. Passes to other receivers do not break it.
2. Hot ends only when a pass to him falls incomplete or is picked off. Runs, sacks, punts and a change of possession keep it, so he can stay hot all game.
3. An aimed pass counts for the receiver nearest the landing spot, even when he is out of reach.
4. Both teams get hot hands. The computer QB still picks targets as before, so it does not hunt for its hot receiver.
5. The bonus is 8 points on the catch roll. The pick chance is unchanged. On an open short pass a hot receiver on a sure-handed team never drops it.
6. The glow is an orange outline that pulses slowly, steady with Reduce motion. It shows only while his team has the ball, on scrimmage plays, including an interception return. Not on kicks.
7. Streaks are not saved. Continue starts them at zero.
8. No sound for turning hot, only the callout.

## Judgment calls made in v0.18.0

1. A single tap waits `BULLET_GAP` 0.20 s after the release before the plain pass leaves. Without a wait the game cannot tell a tap from the first half of a double tap.
2. A double tap throws on the second press, not its release, so the bullet feels instant.
3. The bullet: flight 0.75 of the base time (the tap is 0.92), arc 0.4 plus 0.03 a yard (the tap is 0.8 plus 0.07), catch roll 0.05 lower, pick chance the same as the tap. The throw click is a little higher.
4. Another receiver's button pressed in the wait throws the first receiver's plain pass at once. The second press does nothing more.
5. Keys 1 to 4 get the double tap too. They share the controller's pass actions.
6. Touch throw buttons, a tap on a receiver and Auto pass stay as they were. Aim keeps the double tap on A, B, X and Y.
7. The controller strip keeps "Throw". The first-game hints are unchanged.

## Judgment calls made in v0.14.0

1. The truck needs the stick within 50 degrees of downfield as well as within 35 degrees of the tackler. So a sideways stick always jukes, as BC's scope says.
2. The break chance is 0.55 on even teams, times the teams' power ratio, a little higher against a defensive back and lower against a lineman, between 0.15 and 0.80.
3. One move at a time: a Juke press during a juke or a truck does nothing. A dive ends a truck.
4. While the button reads Truck, the first-game hint is the truck hint. It retires only after it was seen.
5. The guide plays against the team of the game to come. It has a tackle step only when the player will play defense (Play it).
6. In the tackle step the player's teammates hold 2 yards off for 5 s and the carrier runs at 80 percent, so the player makes the tackle.
7. A step missed three times ends as "Good enough" and the guide moves on. No one gets stuck.
8. Title or a reload in the guide brings the offer back next time. Restart after the last step starts the real game.
9. The bug report names a guide game "Practice".
10. The computer's kicks keep their timing on every level. Only the player's windows change.
11. The `--truck` bot raises 7 on 7 points by about 8 percent. Real players will truck less well than a bot. Not tuned.

## Judgment calls made in v0.16.0

1. A cover man leaves his lane within 18 yards of the ball or carrier, not the brief's 12. At 12, 11 on 11 kick returns grew about 25 percent longer.
2. The two outside cover men stay 2 yards outside the carrier until he passes them, so they turn him in rather than tackle.
3. The kicker is the safety: 20 yards back, half way to the carrier's x, until the carrier comes near.
4. On punts every cover man gets a lane. The gunners end up as the outside contain men.
5. A tackled carrier's body moves in at most half a yard. At 0.2 yards from a sideline the two bodies end 0.49 apart, not 0.6: the tackler's 1 yard cap holds.
6. In the audible list Cancel wins when it shares a button with a pick. The strip drops that button from Pick.
7. Enter on the team screen's Back goes back. Start still plays.

## Judgment calls made in v0.15.0

1. A team press selects and Play starts. A double click on a card also starts. On the team screen Start plays (it went back before). B, Esc and View go back.
2. In a season the button reads "Play", since the season screen after it has its own Play week button.
3. The team screen opens on the team picked last this session, else the season's team.
4. The Players tips: "7 on 7: fewer players, more room to run" and "11 on 11: full teams on a crowded field".
5. The strip shows Audible and Hot route in a first game, because they work, though the first-game hints leave them out.
6. The strip has no Off setting. It only shows with a controller and only in play.
7. The pass buttons and RB Hot route always show A, B, X, Y and RB: they are not in Change controls.
8. The forward dive is built in code from a held frame of the dive clip, tipped onto the front. A new tackle clip would need a download on BC's account.
9. On a tackle the tackler's model shifts up to 1 yard so the two bodies lie side by side. His player and the ball spot do not move.
10. Players still slide up to a yard after contact, as before. Stopping it would change bot games.

## Decisions waiting on BC (from the second review, 2026-12-05)

1. 7 on 7 scores about 80 points a game. 11 on 11 scores about 40 after v0.13.0.
2. Game length: a 7 on 7 game uses about 11.8 s of clock a play and runs 12 to 14 real minutes against the pillar's 10. `TACKLE_CLOCK` 12 or a 95 s quarter would bring it near 10.
3. A Quick game takes 9 to 10 real minutes, not the 5 the page says. Shorter quarters for Quick games, or change the words.
4. Quick game: the bot wins by 27 on average. Catch-up help for the other team or not.
5. Defaults for a new slot: Arcade or Classic, Easy or Normal, Text size Larger on phones.
6. More moves: receiver control while the ball flies, kick aiming, shedding a block, a defense tell before the snap.
7. Where the Quick defense meter sits (it covers the middle of the field).

## Judgment calls made in v0.13.0 (BC to confirm or change)

1. The hit stop is 0.03 to 0.09 s by closing speed, and the camera kick at most 0.35 yards. Reduce motion turns both off.
2. A Big play is a gain of 30 yards or more that is not a touchdown.
3. The player's juke keeps more forward speed (7, was 5). The computer's keeps 5, so its scoring does not move.
4. Open means 3 yards or more from the nearest defender, tight 1.5 to 3, covered under 1.5. Hard shows only open.
5. First-game hints go by the slot's record (0-0-0) and retire after 3 uses each.
6. Coach's pick: short yardage Inside Dive, medium Quick Slants, long Go Deep on 3rd and 4th, a kick on 4th and more than 3. It marks a card and never calls it.
7. The computer goes for it on 4th and 3 or less past midfield, on 4th and 10 or less past its own 40 in Arcade, and when it trails by more than 8 in the fourth quarter with 12 or less to go.
8. The computer's runner jukes 35 percent of the time (was 22) with one more try. Measured: points up 6 percent in 7 on 7 and 5 percent in 11 on 11.
9. Option plays ship at 3.4 to 12 yards a play. Three of them sit a little under 4 yards in 11 on 11. No more tuning in this release.
10. 11 on 11 Classic scores about 40 points a game now, up from 32. Not tuned back: scoring is BC's call.
11. Restart and Title arm for 4 seconds and read "Press again to restart" and "Press again to leave" on two lines.
12. The Yards line now adds whole yards a play, so it equals passing plus rushing in the box score.
13. Ten play tips were reworded to say when to call the play.

## Judgment calls made in v0.3.5 (BC to confirm or change)

1. A patch number (v0.3.5) for the sound route fix only. Nothing else rides along.
2. Shipped with the Tiny Tailwind fix (BC's "yes" there), since it is the same bug. BC named Lo-Fi League and The Scenic Route, but those two turned out fine: they use the default stream playback, where a bus with no send still reaches the speakers. This game uses sample playback, like Tiny Tailwind.
3. Sample playback (`default_playback_type.web=1`) stays. Changing the playback mode is a bigger change for BC to decide.
4. The Game Shelf picture stays as it is: nothing on screen changed.

## Judgment calls made in v0.3.4 (BC to confirm or change)

1. A patch number (v0.3.4) for a sound fix only. No other change rides along.
2. The engineering rule Home by Dusk proposed (E6.8: buses come from `default_bus_layout.tres`, never `AudioServer.add_bus()` at runtime, and every release measures real page sound) stays Proposed. Not in force until BC approves it.
3. The sound test lives in this game's `tests/` for now, not in the shared kit. Moving it to the kit is a kit change for BC to approve.
4. The sound test checks one moment: the first click and Enter on the title card. It does not walk every area.

## Judgment calls made in v0.3.0 (BC to confirm or change)

1. Everything planned shipped in one release: the burst, season mode and the 7 quality of life items.
2. A season is 6 weeks: each rival twice. The top 2 by win share, then point difference, then points scored, play the Title Game. If you miss it, the Title Game is simulated.
3. Games you do not play are simulated from the team ratings in `data/teams.json`, with higher scores in 7 on 7. They never end tied.
4. A tied Title Game goes to more overtime periods until someone scores. Regular season ties count as ties.
5. The burst is 1.3 times top speed for 2 seconds, then 5 seconds to charge. It also lowers the tackle chance a little. The computer never bursts.
6. The burst belongs to whoever you control. It keeps charging between plays.
7. Keyboard burst is F. Controller burst is LT. Touch has a fourth Burst button above Juke.
8. Continue saves at play calls, kickoffs and tries, not mid-play. A game left mid-play picks up at the play call before it.
9. Practice games are never saved for Continue. Starting any new game replaces the saved one. A finished game clears it.
10. Players and Quarter length change from the next game, not the game in progress.
11. The old Sound switch is now Sound effects, with the crowd. Music has its own switch, on for everyone after the update.
12. Vibration is on by default. Tackles that involve the player you control buzz. Sacks and fumbles buzz harder.
13. Skip the wait needs half a second first, so a mashed button does not skip the result banner.
14. Pause on focus loss opens the Menu in any in-game screen, play call included.
15. Run it again also opens the defense on your last defense.
16. The title field now shows the 7 on 7 or 11 on 11 choice.
17. The season screenshot on the game page shows a season after 2 weeks. Every score in it came from the game's own season simulation.

## Judgment calls made in v0.2.0 (BC to confirm or change)

1. Season mode moved to v0.3.0. v0.2.0 was already large, so it ships now for testing.
2. Option plays have their own Option tab. The Run tab gained Counter and Stretch Right.
3. The zone read is automatic. The QB reads the end, then you control whoever has the ball.
4. On the pitch option, the juke button pitches until the QB passes the line. The QB cannot juke before then.
5. Auto pass: you control nobody from the snap until the catch. If the QB scrambles, you take the QB. Hot routes and audibles still work before the snap.
6. Tap a receiver for a bullet, hold for a lob. The old idea list had it the other way round.
7. When your team kicks, the camera sits higher and farther back so the kicker and the whole line show.
8. The Menu labels got shorter (Help, Restart, Title) so all options fit in one row.
9. Standards rows decided under BC's instruction are marked Delegated in `STANDARDS_OVERRIDES.md`. Row 9 (E3.4): no per-prop cull distances, because the whole stadium is always in view.
10. Test switches added: `--demo` (the computer plays both sides with full drawing), `--start=punt` or `--start=fg` (opens on fourth down) and `--mode=7` or `--mode=11`. Not shown in the game.
11. 7 on 7 uses the same playbook. Routes for the tight end and the third receiver drop off. Pass plays go to the 2 receivers and the running back, so there are 3 targets. If a play has no route for the back, he runs a swing route.
12. In 7 on 7, a defender assigned man coverage on a receiver who is not on the field plays a short zone instead.
13. 7 on 7 scores run higher than 11 on 11 (17 to 47 a side in the bot games, against 0 to 21). The bot range in `CLAUDE.md` now reads 0 to 50 a side.
14. An old save with no Players choice starts in 7 on 7, the new default.
15. On a controller, B goes back: it closes How to play first, then the Menu. B still jukes and passes during a play.
16. The APK was rebuilt after a last fix (no shadow under players sitting out). It keeps version code 2, because no v0.2.0 APK went out before it.

## Judgment calls made in v0.1.0

1. Players are built in code, not taken from Patch.gg.
2. Auto punt on fourth down. Replaced in v0.2.0 by a Kick tab and computer punts.
3. Interceptions and fumbles ended the play at the spot. Replaced in v0.2.0 by returns.
4. A tackle in bounds runs 15 seconds off the clock.
5. Ties stood with no overtime. Replaced in v0.2.0 by sudden death overtime.
6. The player always attacks up the screen. Teams do not switch ends.
7. The APK is signed with a test key. Replaced in v0.2.0 by the real key.

## v0.4.0 (2026-11-17, Release 6)

- Shipped: the shared start screen (G5.21, kit 1.10.0) with this game's own painted scene (`scripts/title_art.gd`). Continue only when there is something to continue, Play opens the slot list, Settings, Quit off the web. Long key lists, tips and credits left the start screen.

### Judgment calls in v0.4.0 (confirmed by BC 2026-11-19)

1. The controls line on the start screen is cut to the main keys and buttons. How to play keeps the full list.
2. The Game Shelf card shows gameplay (BC, 2026-11-17: picked from three options).
3. Play, then a slot, leads to a new How do you want to play screen. Continue goes straight there for the slot in use. B goes back to the title card.

## v0.5.0 (2026-11-17, new players)

### Judgment calls in v0.5.0 (confirmed by BC 2026-11-19)

1. Version 0.5.0, a feature release on kit 1.11.0. Release 7 (kit 1.12.0) is still to come for this game.
2. Gloves, face mask and cleats stay charcoal for every team, as in the approved views. Team colour shows on the helmet, jersey, pads, sock bands and pants.
3. No helmet stripe or logo. The approved views have a plain helmet. The old helmet stripe is gone.
4. Shoulder pads are a little narrower than in the art (about 1.6 times the body width) so linemen 2 yards apart do not merge.
5. Celebration style is set by the player's number in the line-up, not picked at random, so tests repeat.
6. The Game Shelf card picture is unchanged. BC picks from three new gameplay options first (rule from 2026-11-17).
7. The game page's three pictures are new gameplay shots with the new players.
8. `tests/web_test.py` stops at the start screen from v0.4.0 (it still looks for the old title card buttons). It fails the same way on the v0.4.0 build. New `tests/play_shots.py` took the gameplay pictures in the browser instead. Fixing `web_test.py` is an open item.

## v0.5.1 (2026-11-17, new music)

### Judgment calls in v0.5.1 (confirmed by BC 2026-11-19)

1. The new track is set to the old track's loudness (about -17 LUFS). It came in much louder.
2. The track plays whole as a 60-second loop. It is a loop by design, so it was not trimmed.
3. It is CC0, so no credit is required. The credit stays in the game and on the page anyway.

## v0.6.0 (2026-11-17, Back at the top and both orientations)

### Judgment calls in v0.6.0 (confirmed by BC 2026-11-19)

1. The season screen keeps its Play week, End season and Title buttons in one row at the bottom. Title is an action there, not a Back. It fits upright.
2. The game over panel keeps Play again and Title. It is a result card, not a menu.
3. Upright, the camera keeps a 62 degree side-to-side view and sits 35 percent higher. Players look smaller than in landscape. BC to judge on a phone.
4. The APK turns with the phone but follows Android's rotation lock (fullUser).
5. Version 0.6.0 on top of v0.5.2 from BC's other chat (Release 7).
6. `tests/pad_test.py` failed on v0.5.2 too (it walked the old title card). Fixed in this release the same way v0.5.2 fixed `web_test.py`.
