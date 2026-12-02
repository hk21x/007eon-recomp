# 007: Everything or Nothing recomp - progress log

Newest first. Each entry: date, what changed, what was learned, what's next.

## Status
- Latest release: 1.3.2 (2026-11-15, published again after #36; before it 1.3.1, 2026-11-11, tag v1.3.1, published; v1.3.0 was tagged but never released: its launcher did not link); before it 1.2.0 (2026-11-09).
- Milestone: released 1.0.0 (2026-10-26, tag v1.0.0; the launcher built and published by .github/workflows/release.yml). Windows (Harry, D3D12, RX 7900 XT, 3440x1440): plays on foot and in the
  driving missions up to the last mission, with saves. The open issues of 2026-10-24 (the dark slab, the blue figures,
  the carousel's band, the loading screen's strip) are fixed (Harry, 2026-10-26).
- Done since: widescreen and ultrawide on foot and driving (culling widened: no side pop-in), the driving radar and
  Thermovision, mouse aim and menus, keyboard prompts, modern buttons, sharp 2D, FOV, 60 FPS driving, Quit Game,
  skip intro, the driving 6 channel mix (speech, car, music), the shader cache (no repeat stalls)
- Launcher end to end on Windows from an .iso: confirmed by Harry (2026-10-26). Renderers: Direct3D 12 and 11 (both
  supported in the docs). Untested: NTSC discs
- XDK: 5659, D3D8 QFE 4. default.xbe 84 of 250 functions by signature, 50 more by hand in config/eon.toml; driving.xbe
  in config/driving.toml (the shared QFE 4 layout in config/d3d8_qfe4.toml)
- Push buffers: both kinds, drawn (6bded69): recorded and run at once, and recorded ones replayed with fixups
- SDK: the fork's main at 296844d (2026-10-26: eon merged after EoN, PGR1 and PGR2 smoke and PGR1's frame check);
  task branch `eon`
- Smoke: scripts/smoke.sh: SMOKE OK (2026-10-26). Soak: 30 minutes, no traps, memory flat
- SDK pin: the fork's main 068400d (2026-11-21). Next release: #37 (the launcher starts the game by itself, for
  Steam Big Picture) and the menus' red pointer. #33, #35, #27, #28, the stale pointers' fixes and the update's
  retried move are in 1.3.2
## Log

### 2026-12-02 - #42: the driving missions' views a third too thin at 16:9 (branch issue-42-driving-fov)
- Reported (DanKorell, 1920x1080): in Peru's car and Egypt's bike levels Bond looks thin and the car's wheels taller
  than wide.
- Cause: src/driving/widescreen.cpp took driving.xbe's views as 4:3 and divided every view's x scale by the frame's
  aspect over 4:3. Logged headless (a temporary log in the 0x2111E0 hook): with the widescreen flag (0x35ED54 +0x4C)
  set, the game passes aspect 1.7778 and builds a 16:9 projection itself (Serena: x scale 1.140, y 2.027, 9:16 apart),
  so at 16:9 the hook narrowed it 1.333 times more. Train Chase the same (aspect 1.7778, 4 views at 1.6162).
- Fix: k is the frame's aspect over the game's (16:9 with the flag, else 4:3), as the culling hook already takes it.
  Headless Serena: at 16:9 no widening (k 1), at FRAME_ASPECT_X100=239 "widened 1.344 times for the 2.390:1 frame (the
  game's 1.778:1)", as default.xbe's views; no traps.
- Smoke OK, Europe and USA (072af03). main fast-forwarded.
- Next: Harry or the reporter on Windows at 16:9 and ultrawide (Peru's car, Egypt's bike, Train Chase on foot).

### 2026-11-21 - The menus' pointer: a red arrow of its own (branch menu-pointer)

Harry asked every game (passed on by the Agent Under Fire session) for a pointer of its own in the menus in place of
Windows' arrow, as Juiced and Agent Under Fire (ce92da7). src/common/menu_mouse.cpp: MenuCursor() draws the arrow in
code (CreateDIBSection, CreateIconIndirect, 4x4 samples per pixel), 32 px at 1080 lines (24 to 96), made again when
the window's height changes; the logo star's red, bright at the tip and deeper at the tail, the menus' near-black for
its edge, and a soft shadow, so it reads on the menus' silver and over the world. PointerProc answers WM_SETCURSOR
with it and swallows the runtime's half second hiding timer (kCursorTimer 0x5243) while the menus take the pointer
and F1's window is shut. It no longer needs mouse look on, only keyboard play (the menus' pointer itself).

Evidence: wincheck ok; built on GPU-VM (Arc A750) at 7110bfa, no warnings in the file. There the key player
(C:\eonctl\run.ps1) gained "move FX FY" (the pointer at a fraction of the window) and "desk NAME" (the desktop with
the cursor). On the main menu the log said "the menus' pointer picture made, 32 pixels", Windows reported our cursor
(not the system arrow) and still showing after 3 s standing still; the desktop shot shows the red arrow. Smoke:
European SMOKE OK (menu 1, race 11573), USA in .local/usatest on 7110bfa SMOKE OK (menu 2, race 11584), no traps.
Not looked at: the driving menus (EoNDriving shares the code), sizes other than 1080 lines.
Harry on Windows (RX 7900 XT, 3440x1440, Direct3D 11) after building main 365ebc8: "Red pointer works perfectly."
(His first try ran an old build: that checkout was on the branch slowmo-blend, from about 1 November.)

### 2026-11-21 - #38: a .recomp.json for recomp.fyi (branch recomp-json)

recomp.board (recomp.fyi), a list of recomps in progress, showed EoN's status as unknown and proposed a small file at
the repository's root that says what the project is. Harry agreed. `.recomp.json`: the game, Wikidata Q161202
(checked: James Bond 007: Everything or Nothing), Xbox, recomp, status released, Windows, XboxXBE-Recomp, Europe and
USA, the Discord. Valid against https://recomp.fyi/schema/v1.json (python jsonschema). Keep its status current: the
board reads it daily. The other sessions told, so each port can carry its own. Next: Harry closes #38.

### 2026-11-21 - #37: the launcher starts the game by itself when nothing needs updating (branch issue-37-autoplay)

A player streaming to a TV through Steam Big Picture asked for the launcher to skip itself when all is up to date.
SDK launcher-autoplay 4fd9115 (fork branch, from launcher-replace-retry): a box under Play, "Start the game when the
launcher opens, if nothing needs updating", saved as play_at_start in launcher.json, and a launch option --play that
does the same for one shortcut (a Steam shortcut's launch options). Once the start's update check is done the game
starts if it is chosen and built and no game or launcher update is offered; otherwise the launcher stays and says why
in launcher.log. Shift held as it opens, or "Stay in the launcher" while it checks, keeps it open. It hides and waits
for the game, its processes in a job so a game that starts itself again is still waited for, then closes, so Steam
counts the game as running until it ends.

Evidence: launcher_cli and screen_preview build on Linux (the box and the waiting line drawn, p5b_play_at_start).
The launcher built on the Windows VM (no new warnings) and run there in the console session (a scheduled task) with a
stand-in EoN.exe that starts itself once: box on, the game started at once and the launcher closed when the second
process ended (5 s, not the first's 2 s); off with --play, the same; off with no option, it stayed; on with the game
not built, it stayed ("the game is not built"). Not tried: Shift (no keyboard on the VM), a real Steam shortcut.
Next: Harry tries it from Steam Big Picture; then the all-games gate and fork main, with launcher-replace-retry.

Then, on Harry's "You work on these": launcher-autoplay merged onto the fork's main (068400d, a clean merge; against
the old main it changes launcher/ alone, so the gate was the launchers: launcher_cli and screen_preview build and draw
for PGR2, PGR1, EoN, Agent Under Fire, NightFire, 50 Cent, Juiced and True Crime; the merged launcher built on the
Windows VM and the play-at-start run passed again) and pushed as the fork's main. EoN's sdk moved to 068400d, which
also brings main's runtime since 40a735b (stick tuning, aspect_live, hud_layout, ProgramExtent ...). Smoke:
European SMOKE OK (menu 2, race 11595), USA in .local/usatest on cd60137 SMOKE OK (menu 1, race 11413), no traps.
README: a FAQ entry on going straight into the game. Main fast-forwarded. Not tried: Shift, a real Steam shortcut.

### 2026-11-18 - README in twine-pc's style, with new shots from GPU-VM (branch readme-style)

Harry asked (through the Juiced session) for every port's README to follow CipherNovaa/twine-pc's layout, as Juiced's
now does: banner, badges, links, hero shot, table of contents, Xbox vs. PC wipe, features table, PC Settings, graphics
close-ups, controls, requirements, getting started, FAQ, known issues, roadmap, community, building, credits with an AI
disclosure. The facts are the old README's, checked against the code (the PC Settings pages from pc_settings.cpp).

Shots: GPU-VM (Intel Arc A750), main at 2bb0a66 built there from the European disc, Harry's save, a 1920x800 window
(21:9; the VM's screen is 1920x1080). Scripts in `.local/gpuvm` (`shot.sh`: title > Load Game > Ground Zero > Agent,
the briefing skipped, F12; `readme/batch.sh`, `panels.sh`, `wipe.sh`); keys played by `C:\eonctl\run.ps1` from the
scheduled task EoNRun. The soldiers and the camera differ a little from run to run, so the close-ups are registered
on the pagoda roof (offsets 0 except MSAA 8x, 2,-11), and the wipe is one run: all off, then render scale 200%, MSAA
4x and anisotropic 16x set in the pause menu's PC Settings and shot as the game resumed. MSAA 8x drew no black areas
here. Screenshots are named by the second, so F12 gives at most one a second (this SDK has no burst).

Not done: a driving mission shot. The key player follows the switch to EoNDriving.exe, but three tries gave no F12
screenshot from it (focus after the switch, most likely); the section shows the main menu at 21:9 instead. Seen on the
way: the wall cover prompt sometimes shows a "0" key picture instead of "F" (2 of about 14 runs), not looked into.

### 2026-11-15 - Release 1.3.2 published and checked
- The VM: tag v1.3.2 (d9dedc3, sdk 4a28d2c), LLVM 22.1.3. On a published-1.3.1 install (Harry's clicks) the draft's
  launcher (a81ea07a...) with the new PAL package beside it updated on the first press ("built": "v1.3.2"); a fresh
  install in a new folder too. Neither met the lock, so the retry itself is not yet seen working. 1b: the 1.3.1
  launcher's own stopped build went through on a second press (the workaround).
- Harry published v1.3.2 (2026-11-15 09:17). Checked here: public, not a draft; its five files' sizes and sha256s
  match the VM's builds (PAL 147277c6..., 76,154,882; USA 5589d54f..., 76,154,589; the launcher a81ea07a...).
- Next: replies on the issues; the SDK session to take launcher-replace-retry (4a28d2c) into fork main.

### 2026-11-15 - 1.3.2 again: everything since, and the launcher's update fix
- Harry pulled the first v1.3.2 (#36: the update from 1.3.1 stopped at "Could not put compiler in place (is the game
  still running?): Access is denied"). The launcher's update was the same code in 1.3.1 and 1.3.2 (sdk 40a735b): it
  moved the new version's folders into place once, and a folder just built (or the one it replaces) can be held for a
  moment on Windows (inferred: an antivirus scan, the indexer; not reproduced). Fork branch launcher-replace-retry
  aa4a078 (on 40a735b): the move tried again for up to 30 s, each try logged. EoN pins aa4a078 (fork main has moved on
  by 8 kernel and recompiler commits, untested here; the branch is for the SDK session to merge).
- Harry on Windows (test-next, 2026-11-15): the restart crash, Mission Select, Bond Sense's speed fixed; the lock-on
  dot fixed after its on-target disc (drawn far larger than the game's) became a white rim. Earlier: #33 and #35.
- Main takes test-next (issue-27-dot, stale-pointers, issue-28-speed merged on 8749514). Notes: docs/releases/v1.3.2.md.
- Reproduced on the VM (sdk 4a28d2c's note): a fresh install with the published 1.3.1 launcher (European disc,
  Defender's real-time protection on, no exclusions) stopped at its first build the same way: the compile ended and
  the move of play\.next\compiler failed in the same second; renamed by hand minutes later it moved. So fresh installs
  of 1.3.1 hit it too. The retry is now up to 2 minutes (aa4a078, then 4a28d2c); EoN pins 4a28d2c.
- Not done before the first 1.3.2, done now: an update from 1.3.1 with the new launcher and packages, on the VM.
- Smoke on 7a9d5d6 (f850d3f differs only in the launcher and docs): European OK (menu 2, race 11525, no traps), USA OK
  in .local/usatest (menu 1, race 11526, no traps). Harry's go to delete the old remote tag and tag again.
- Next: the VM's packages and the update test; Harry publishes.

### 2026-11-15 - #28: Bond Sense's red rings and the HUD's pulses too fast at 60 (branch issue-28-speed)
- The issue: in Bond Vision (the game's Bond Sense: the inventory open, d-pad left or down) the red waves round a
  point of interest seem too fast at 60; "a number of things", the menus' turning silk-clad model too.
- Cause: on foot the game makes its device with present interval 2 (0x5FEC0, 0x35B7C0 = 2): 29.97 frames a second on
  the console, 60 here. Most of the game follows the frame's real time (0x1DAC0 into 0x320990), but two parts of the
  HUD's widget library step by a constant each draw: 0x25FBD0, Bond Sense's rings (+0xCC size += +0xD4, 0.05 a draw;
  a ring each 14 draws), and 0xCA3A0, every widget animation's progress (+0x80 += +0x74 a call: fades, pulses,
  loops, moves; also the lock reticle 0x260050). Found by the rings' draws (32x32 textured triangles, 1.5 pixels wider
  each frame however long the frame took), traced in gdb from the draw down (0x127E90 <- 0xCB660 <- 0xCCC30 <-
  0x25FBD0); freezing the HUD's FEng time left them growing.
- Fix: src/game/ui_speed.cpp (USA 0x25F400, 0xC9F20, frame time 0x31FE88): each call gets its step times the frame's
  seconds * 29.97 (the library's own rate: the reticle turns by seconds * 29.97 [0x2C3D00]), put back after (negated
  if a pulse turned round). State 1 widgets (+0x74 a level) untouched. Gameplay functions are not touched.
- Measured headless, the rappel (harrysave5, Mission Select's third mission, d-pad left), the rings started a second:
  4.0 to 4.5 before (60 draws a second), 2.0 to 2.5 with the fix (console 2.14). A pulsing HUD widget at the level's
  start (vtable 0x2C49A0, state 3, speed 0.05): 3.02 progress a second before, 1.51 after (console 1.50); FPS=30: 1.45.
- Not changed, measured right: the menus' background (febgloop_ntscw.xmv, the woman in white silk turning; 768 frames
  over 25.6 s) decodes 30 frames a second (XMV paces by the vertical blank count); FEng menus get real seconds; the
  Unlocks' turning models (Gadgets' medal) stop when the frame's time is scaled down, so they follow it. Other frame
  steps found (FINDINGS): 0x12A3B0, a scripted widget sequence on the frame counter 0x320960 (not seen on screen).
- Smoke (European, this worktree): SMOKE OK: menu 2 draws a frame, race 11347 draws a frame over the last 300
  frames, no traps. USA on 0edac02 in .local/usatest (the USA.iso, EON_USA=1; its sdk checkout one launcher-only
  commit behind the pointer, as before): SMOKE OK: menu 1 draws a frame, race 11381 draws a frame over the last 300
  frames, no traps. wincheck ok for src/game/ui_speed.cpp.
- Not verified: Windows; which "silk-clad model" the reporter meant (if it is the menu movie it is unchanged; it plays
  at its own 30 frames a second); the FPS=30 rings run did not reach the level in time (the pulse did).

### 2026-11-15 - Kept guest pointers audited: a restart crash fixed; Mission Select one mission a tap on two ports (branch stale-pointers)
- Audit of every guest address src/ keeps past a call (statics, atomics, maps), for #33's kind of crash:
  only compared (safe): weapon_keys.cpp inv_was/held_was/before (after 9a23e45), zoom.cpp g_zoom, free_aim.cpp
  last_cam/last_bond and g_bond where compared (0x167810, 0x149400, 0x1510F0, 0x14B010, 0x1BC740, 0x1B2C40, 0x1519E0,
  0x181250, Bond's update), quit_item.cpp copies[].from, movie_subtitles.cpp's map key. Guest memory of our own
  (AllocSystem, never the game's to free): quit_item.cpp copies[].edited, g_label, g_help; pc_settings.cpp buffers,
  g_packages, the two path strings. Guarded and live: pointer.cpp menu_manager (committed checks; the engine's mouse
  path 0x132000 runs only in the manager's update 0x1323D0 after 0x131610 on the same manager, whose +2 byte only that
  hook sets; the manager is made again each map and restart, logged); buttons.cpp atlases (committed, a hash of the
  bytes, four at most; the SDK drops a replacement whose memory changes). Unbounded: movie_subtitles.cpp's clocks, one
  entry per movie object address ever seen (tens of bytes each; not fixed); quit_item.cpp a new copy (about 13 KB)
  whenever a menu package turns up at a new address (once per front end headless).
- Bug 1 (fixed): the ammo text's hook (0x17F280, USA 0x17EAF0) crashed on a restart. A restart (Bond left to die, or
  Restart Mission) frees Bond in the frame of his last update, before the HUD draws, his memory committed and reused at
  once, so LiveBond (a second's recency, committed pages) gave the freed Bond and his +0x274 was read as an inventory.
  Headless, the train (harrysave5, Mission Select's fifth mission, free aim, Bond left to die) on 8749514's code:
  segfault at the first restart, gdb: free_aim.cpp's `inv && gun == R32(inv + 0x10)`, fault at guest 0x42C80010 (inv
  0x42C80000, a float); the USA build the same run segfaulted too (160 s). Logged with the fix: his vtable at the
  refusals 0x3F6FDF3B, 0x42C80000, 0, 0 (four restarts); Restart Mission from the pause menu gave inv 0x3F800000. Fix
  (src/game/free_aim.cpp): LiveBond also wants his class's vtable as his update last saw it, and the hook checks the
  inventory's pointer is committed. With the fix: four restarts alive (European), two (USA); the train won into the Jaws
  map alive; Quit from the pause menu to Mission Select, then A Long Way Down, weapon keys working, alive. The #27
  agent's crash (the train, Bond shot while idle, [Bond+0x274] 0x408C6397) is this one.
- Bug 2 (hardening, not seen to crash): src/driving/sixty.cpp kept the driving scheduler from its first run and read
  its speed each frame; the game deletes it at shutdown (0x160CA0, 0x1610B2) and clears [0x35FDD4] (USA 0x35FDB4). It
  is read from there each time now. Serena (a car, mission failed) and Train Chase (on foot) ran to the end headless.
- #32 residue (fixed): Mission Select (frontend_mission_screen.fng, every port) turns its missions with no button in
  focus, so src/game/menu_input.cpp never counted it as a menu (a menu: port 1 taken with a button in focus, as play's
  boot_ingame_pov.fng takes every port with none) and the guard for a copy on a later port was off: logged "out of the
  menus" as Mission Select opened. It is named as a menu now (its name at the package's +0xC). Headless, single 3-blank
  Rights: one port GZ, MI6 Training, A Long Way Down, Train Chase, An Old Friend; two ports (PAD_DUP=1) before the fix
  A Long Way Down, An Old Friend, MI6 Interlude, Vertigo (two a tap), with it the same as one port. With two ports one
  Right then A started MI6 Training, the pause menu changed tabs and resumed. In Mission Select the mouse now plays A
  and B as in other menus. Two real controllers: unchanged by reading (the guard still needs the later port to hold
  exactly what port 1 holds), not run.
- Smoke on 281bf73: European SMOKE OK (menu 2 draws a frame, race 11549, no traps); on cfc6202 USA SMOKE OK in
  .local/usatest (menu 1, race 11640, no traps; its sdk checkout one launcher-only commit behind the pointer, as
  before). wincheck ok for the three files.
- Not verified: Windows; two real pads in Mission Select; movie map growth over a long session.

### 2026-11-15 - #27: a smaller, round lock-on dot (branch issue-27-dot)
- The issue: at high resolutions the red dot the right stick moves while locked on (head shots) is large, covers the
  target, and is square.
- Where: the lock's crosshair item (UI_HUD_CROSSHAIRITEM_*, chosen by 0x11AB20, updated by 0x11B020) draws in
  0x25F290 (its vtable method): when +0x428 is set it draws the dot at +0x42C (+4 x, +8 y, 0 to 1 across the 2D frame)
  through 0xCCC30, as element +0xD8 (a red texture, 4 units of the 480 high frame: an 18 pixel square at 4K) or, on
  target (+0xC4, not +0xCD), +0x164 (the same texture 50 units: a faint disc with the dot in its middle). Measured with
  a probe in a lock on the train (harrysave5, the fifth mission): fields logged, and the dot's red pixels in the
  captures at x*640, y*480 (302,198 for 0.47,0.41; 329,213 for 0.52,0.44).
- Change (src/game/lock_dot.cpp, option "Small round lock-on dot", on by default, EON_SMALL_DOT=0/1 headless): the
  item draws with +0x428 cleared for the call (no other code reads it), and the dot is drawn with ImGui at the same
  place (x into the 2D's hud_aspect width in the middle, as the renderers squeeze it on ultrawide): a red circle of
  radius 2 at 720 lines with a dark outline 1 wide (scaled by the window height: 6 pixels across, 9 with the outline,
  at 1080p; 12 and 18 at 2160p), plus a faint red disc of the game's size on target. Windows only (ImGui).
- Headless (European): locked on in the train, the lock's arrows are drawn and the game's square is gone (captures),
  the position logged ("eon: lock dot drawn round at 0.392 0.369 ..."). The ImGui circle itself is not drawn headless.
- Seen on the way, not fixed (in since 1.2.0, 356e3b3): idle on the train, when Bond is shot dead the HUD ammo hook
  (0x17F280, src/game/free_aim.cpp line 814) can read [Bond + 0x274] + 0x10 of a Bond whose memory now holds other
  data (inv 0x408C6397, a float): signal 11 at 0x1408C63A7, 2 of 5 runs (gdb backtrace: 0x17F280 <- 0x158510 <-
  0x15A170). LiveBond checks only that Bond's pages are committed.
- Smoke on 7c1d5a4: European OK (menu 2 draws a frame, race 11648, no traps), USA OK in .local/usatest (menu 1, race
  11367, no traps; its sdk checkout one launcher-only commit behind the pointer, as before). wincheck ok for
  lock_dot.cpp and game_info.cpp. The USA address 0x25EAC0 by xbe_port; the USA lock itself not played headless.
- Next: Harry on Windows: the dot's size, shape and place (16:9 and ultrawide), with the option on and off.

### 2026-11-14 - #35: the pause menu takes no input, pad or keyboard (branch issue-35-pause)
- The issue (no version, region or log): since the latest update, pausing stops every input, keyboard too; alt-F4.
- Not reproduced with one controller: European build, the training level (first boot) and the train (harrysave5,
  through the title and Mission Select), the pad and the keyboard both change tabs, move and resume (.local/pause
  a_all.png, d_all.png, g_all.png).
- Reproduced with one pad on two ports (#32's case), a harness pad script given to ports 1 and 2 (a test copy of
  sdk/harness/pad_script.cpp, PAD_DUP=1; not committed): through the title to the train, Start pauses, then no tab
  change, no Start, no keys: stuck paused (c_all.png). With #32's guard taken out, as in 1.2.0, the same run pauses,
  changes tabs and resumes with the pad and the keyboard (i_all.png).
- Cause: the pause menu takes only player 1's input (its package's mask 1; the front end's take every player), and
  player 1 is whichever port 0x5DCD0 finds active (0x5D860 makes a port active when its input changes; FINDINGS). The
  copy on port 2 changes in the same poll as port 1, after it, so it became player 1 (logged: player 1's port 1, that
  is controller 2, from Mission Select on). #32's guard (899c79c, in 1.3.0 and 1.3.1) lets go of a later port holding
  just what port 1 holds while a menu takes input: in the pause menu that was player 1's port, so the menu read
  nothing, and the keyboard, on controller 1, is not player 1's.
- Fix (src/game/player_port.cpp, src/common/menu_mouse.cpp): a later port holding just what controller 1 holds is
  not made the active controller (0x5D860 skipped for it, USA 0x5D590), so controller 1 (pad and keyboard) stays player
  1 and the guard still lets the copy go in the front end. The game's choice of player 1 is logged ("eon: player 1 is
  controller N"), for reports. With the fix, the two-port run pauses, changes tabs and resumes with the pad and the
  keyboard (f_all.png); one controller as before (g_all.png). driving.xbe has its own pad layer without the active
  port; its pause menu with the two-port pad (launch_serena.bin) works with the guard as it is (h_all.png).
- Side finding, not fixed: with the pad on two ports Mission Select still moves two missions a tap (four Rights
  reached another mission than with one port).
- USA build with the fix, the same two-port run: pauses, changes tabs and resumes with the pad and the keyboard
  (u_all.png); the USA build without the fix was not run.
- Smoke on 6a5a730: European OK (menu 2 draws a frame, race 11549, no traps), USA OK in .local/usatest (menu 1, race
  11307, no traps; its sdk checkout one launcher-only commit behind the pointer, as before). wincheck ok for both files.
- Not verified: that the reporter has a pad on two ports (no log; ask for eon.log from EoN\play\logs: the menus' line
  "controller 2 holds exactly what controller 1 does" says so); the Windows exe.

### 2026-11-14 - #33: crash going on to the Jaws fight in An Old Friend (branch issue-33-jaws)
- The issue (two reporters, v1.3.1): C0000005 "read 100A083F9, guest 00A083F9" on guest thread 14 at the door before
  Jaws. Their stack words are the USA build's (14 of the 15 follow a call in the USA default.xbe and the other,
  0x80674, is its _except_handler3; none follows a call in the European one): Bond's update 0x1566C0 (European
  0x156E50) called from 0x159920 <- 0x148DE0 <- 0x15B8F0 <- the world update, with esp where 0x159920 has it after
  that call returned, so the fault is in the hook on it (src/game/free_aim.cpp), not in guest code. ecx/esi are
  Bond, edx his inventory (Bond + 0x1600).
- Cause: eon::WeaponKeys (src/game/weapon_keys.cpp, in since 1.2.0, be99d05) kept the held item's address across
  updates and, when the held item changed, read the old item's +0x328 to see whether it was a weapon. A mission's
  next map, and a restart after Bond dies, make a new Bond, inventory and items, and the old item's memory is given
  back: the read faults when its page is no longer committed (the test of bit 0x100 reads the byte at +0x329, hence
  the odd address). It runs with any input and with free aim off. An Old Friend is two maps, egypt1_train and
  egypt1_jaws (found in the archive's map.txt); the first Bond update of the second is the reporters' crash.
- Reproduced headless, both builds, from harrysave5 (Mission Select, the fifth mission; .local/jaws):
  - European, nothing pressed: Bond is shot dead on the train, the restart's Bond holds another item, and the game
    dies in WeaponKeys line 105 (signal 11 at 0x100A042E9 = the old item 0xA03FC0 + 0x329, guest esp D005FE30 as in
    the report), 117 s and 132 s into two runs.
  - The door itself was not played to. The map was ended as won by a probe on the map's status (0x9A7A0 made to
    answer 1 once, which the world update 0x897F0 takes to 0x1D6D0, as when the script wins the map): the game goes
    on to egypt1_jaws (the loader 0x20480 logged) and dies the same way at the new Bond's first update. The USA build
    under gdb there: the fault at 0x100A051F9 in WeaponKeys, and the guest stack at D005FE30 has the report's 15
    words at the report's offsets (0x80674 at +0x10 ... 0x63EF7 at +0xD4).
- Fix: the item held before is only compared now (X picks it from the live list); whether it is a weapon is noted
  while it is held (none of the code's and/or instructions on +0x328 touches bit 0x100), and another inventory
  starts again. The other guest pointers src/game keeps between updates were looked through: g_bond is read only
  through LiveBond (since 2026-11-08), the menus' manager behind a commit check, the rest are only compared.
  src/driving was not looked through.
- With the fix: European and USA, the train ended as won goes through Jaws's cutscene into the fight ("Jaws" and his
  bar on the HUD) and is still drawing when stopped (210 s and 206 s; captures .local/jaws/e_all.png, u_all.png;
  before the fix d_before.log); in the European idle run Bond dies and the mission restarts, twice in the captures,
  and it draws on (f_all.png). The number keys in the training level as on 2026-11-08: 2, 3, X (back to 2), 2
  (held: nothing), X (to 3).
- Smoke on 9a23e45: European OK (menu 2 draws a frame, race 11542, no traps), USA OK in .local/usatest (menu 1, race
  11540, no traps; its sdk checkout one launcher-only commit behind the pointer, as before). wincheck ok for
  weapon_keys.cpp.
- Not verified: the door played to (the win was forced a few seconds into the train, so what Bond holds there and the
  script's own end are not the reporters'); the Windows exe; whether the same read is what crashed anyone elsewhere
  (any restart or next map could hit it: it depends on the old item's page having been given back).
- The tag v1.3.2 (69a6cb1) does not have this. Next: Harry's check on Windows (An Old Friend through the door into
  the Jaws fight, and dying and restarting there), then main and a release; the reply for #33.

### 2026-11-14 - Main holds the scope fix and free aim on the rope; notes for 1.3.2
- Harry on Windows: "Sniper fixed" (scope-shot 7dd3ccd) and, for the rope (rappel-free-aim 4051ad7), "Much better",
  enemies hit with free aim on the later ropes. Main fast-forwarded to each in turn (both smokes OK on each).
- Notes for the next release: docs/releases/v1.3.2.md. Not tagged: the tag waits for Harry's go.
- The Windows VM was rebuilt (C:\Testing, discs in C:\ISOs; the USA disc is back there by Harry). It has VS's clang
  19.1.5 only; 1.2.0 and 1.3.1's packages were built with LLVM 22.1.3, so the packages need that installed first.
- Next: Harry's go for the tag; the VM builds the PAL and USA packages; Harry attaches them and publishes.

### 2026-11-14 - Free aim on the rope (A Long Way Down; branch rappel-free-aim)
- Harry (7dd3ccd): on the rope at the start of A Long Way Down there is no free aim, only the lock (MMB).
- Reproduced headless (harrysave5, Mission Select, the third mission; .local/rappel): Bond on the rope has action
  kind 0x15 and the camera mode class 0x2DCFA4 (camera object 0x2E1764, update 0x1B12D0, steps 0x1AFC70), not the
  follow camera's 0x2E2694, so free aim's `on` was false: no crosshair, no shoulder view, and the mouse went to the
  right stick, which only eases the view's two offsets (15 degrees up and down, 45 across, back to 0 after 6 s). The
  shot overrides still ran (Plays true: logged), so shots went along the middle of a view with Bond in the way of it
  and nothing to show it; the game's own aim there is his facing, straight down the wall (pitch 90, logged).
- Fix, src/game/camera.cpp: the rappel camera's update takes the mouse as the follow camera does: it sets the two
  offsets directly (up to 60 degrees across and 30 up and down, held: no spring back), and leaves the camera's two
  rolls out meanwhile (20 degrees at rest, 70 with the turn: with them the picture turned about its middle as the
  mouse moved). Locked on, or with a controller, the camera is the game's own.
- Fix, src/game/free_aim.cpp: on the rope (the rappel camera, the HUD up, no lock) the crosshair, the hip crosshair,
  the right button's zoom and its sensitivity play as on foot; the view moves 28 units over his shoulder and up by
  the aim height in the view's own rows (the rappel's view looks nearly straight down, so the raise is a turn about
  the view's right, not a pitch); the shot's aim and start are that view's middle line; his shoulders turn to it
  while a button is held (0x14A740 with the view against his rows). He is not turned and takes no stance.
- Measured headless (the mouse's stand-in, EON_FREE_AIM=1): MOUSER/MOUSEL take the offset across to +1.333 and
  -1.333 (60 degrees), MOUSEU/MOUSED the other to +2 and -2 (30), and they stay through 7 s of rest; the bullet at
  0x222BF0 starts on and flies along the shown view's middle (start 30.7 1281.2 2822.5 and forward -0.000 0.314
  -0.949, both equal to free aim's, where the game's own aim was pitch 90; the aim not refused by the gun); the
  info the view is drawn from equals the camera's that the shot reads; W still walks him down the wall at every
  offset tried; after he lands the follow camera's free aim is as before (aim pitch 4.00 for the camera's 10.00
  less the 6 of aim height, the lock's shots the game's and hitting). Captures in .local/rappel (d, i, j, k).
- Not verified: a lock on the rope and a free aim hit on an enemy there. The mission's first rope has no enemies (the
  lock finds none until he lands; a scripted fight on the platform below got Bond killed), so the later ropes were
  not reached. By the code, a lock takes both hooks out (the camera's and free aim's Plays). The crosshair is drawn
  only on Windows.
- Smoke on d0d3e42: European OK (menu 2 draws a frame, race 11671, no traps), USA OK in .local/usatest (menu 1,
  race 11467, no traps; its sdk checkout is one launcher-only commit behind the pointer). The USA build on the rope
  with the same save: the same view and turns (captures u); its addresses checked in the USA xbe (the class's
  vtable, the camera's update at its +0x18, the four numbers 20, 15, 45, 70 read only inside the step).
- Next: Harry on Windows: the feel and the limits on the rope (60 and 30 degrees), the view without the camera's
  tilt while the mouse plays, the crosshair's place beside Bond, the lock (MMB) on the later ropes.

### 2026-11-14 - Scoped shots missed the crosshair with free aim (branch scope-shot)
- Harry (v1.3.1, screenshot): a Dragunov shot through the scope lands up and right of the crosshair; every time, only
  with free aim, the miss changing with the scope's zoom.
- A research agent reproduced it headless (An Old Friend, a sniper given by a scratch build) and logged the cause:
  free aim's shot overrides (0x153CD0 the aim, 0x153BE0 the start) still ran in the scope (Plays stays true), with the
  shoulder's shift (28) and the aim's raise (6 degrees, Aim height) frozen, as Bond's update stops while scoped: the
  game's scope aim pitch 13.171, free aim's 7.171; the start 28 units to his right. In 1.2.0 too (the diff since
  touches only FreeAimCamera): not a regression.
- Fix: both overrides leave a scoped shot to the game (ScopeView), and FreeAimInfo no longer raises and shifts the
  scope's picture for the first second (eon::scoped). The agent's scratch build with the first part: the shot through
  the game's own path, the dust at the crosshair.
- Next: smoke, Harry's check on Windows, then a release (1.3.2).

### 2026-11-11 - 1.3.1 published
- Harry attached the packages and published. Checked from here: the release is public (not a draft), its five files
  are there, and both packages' sizes and sha256s match their .json and the VM's builds from 0e45e99 (PAL 24be1330…,
  USA 677fd4ca…).
- Next: replies for the issues (#5, #16, #24, #26, #32 fixed; #3, #6, #20 shipped before; #25 and #18 need logs).

### 2026-11-11 - Release 1.3.1: the tag moved to the final code (Harry's explicit go)
- Harry wanted #5, #16 and the Subtitles option in 1.3.1, whose tag (25d746c) was pushed with a draft never published.
  He deleted the draft and said to do it in v1.3.1: the tag v1.3.1 is replaced on this commit (the one exception to
  never rewriting what is pushed, by his word; no release or package had gone out from the old one).
- In it since the old tag: movie subtitles at the movie's speed (#5), the game's Subtitles option kept across starts,
  the view no longer swinging at a mission's start and resting sticks no longer read as pushed (#16). #25 not
  reproduced (the reporter's log asked for). All checked by Harry on Windows.
- Smoke on this code: European OK (race 11531 draws a frame), USA OK (11381), no traps.
- Next: the draft from the tag; the VM rebuilds both packages; Harry attaches and publishes; the issue replies.

### 2026-11-11 - #16 again: the view swinging by itself at An Old Friend's start (branch issues-132)
- Harry: #16 is not fixed; in An Old Friend Bond spins with nothing touched. A research agent reproduced a swing at
  the mission's start headless (harrysave5, keyboard mode held through the load; controller mode has none): the view
  eased 39 degrees round Bond in half a second. Cause: eon::FreeAimCamera (src/game/free_aim.cpp) adds Bond's move
  since its last call to the camera's boom; its last position was 0,0 or the mission before's, so the first update
  added his whole position. Now a new camera, a new Bond or 250 ms without an update starts again from where he is.
  The agent's scratch build with it: the boom and yaw as the controller's (0.00).
- The resting stick's fix (a147f71) stays: a real fault (kept sticks 0 until the first key), not this one.
- Not reproduced: Bond walking by himself after a respawn (he stood still headless).

### 2026-11-11 - The game's Subtitles option kept across starts (branch issues-132)
- Harry, testing #5: Subtitles turned on in the game's Options is off again after a restart. A research agent traced
  it: the option is bit 9 of the profile's options, on disc only inside a save game; the front end starts from the
  defaults (off); Load Game puts the save's value over the menu's; choosing a language (at boot too) sets the
  language's default (a watchpoint: 0x115280 through the setter 0x19C50).
- src/game/subtitles_keep.cpp: the choice kept in the port's settings (subtitles, also in F1). The setter's call from
  the Options menu (return address 0x11EC20, USA 0x11E520; both menus, measured) is the player's choice; from anywhere
  else the kept choice is put back; also before 0x23F10 and after Load Game, and the manager's flag follows it.
- Headless: EON_SUBTITLES=2, the choice and the manager's flag on at both of boot's 0x23F10 (before the fix: off again
  at the second). The menu's toggles and a restart: the agent's end-to-end check running.

### 2026-11-11 - Issues #5, #16, #25 for 1.3.1 (branch issues-132)
- Harry: build #16, #5 and #25 into 1.3.1 (its draft not published; the tag will have to move, his OK needed then).
- #5 (movie subtitles twice as fast): a research agent proved it. The movie's clock 0x245EF0 (USA 0x245720) counts the
  movie loop's turns at 29.97 a second (a turn two blanks, the console's present interval 2); here the loop turns
  each blank. Replaced by real time counted while the loop turns (src/game/movie_subtitles.cpp); its only caller is
  the subtitle callback. Not measured after the fix: Harry's check. #28's effects do not use this clock (not traced;
  likely per-frame steps at 60 where the console presented 30).
- #16 (view spins at the first spawn, Bond walks by himself after a respawn): the game's polling (0x5D8F0) converts
  the sticks only once the pad's state differs from the zeroed copy kept from opening it; the keyboard's pad rests at
  exact zeros, so the kept sticks stayed 0 (pushed up and left) until the first key. A resting left stick now reads 1
  (menu_mouse.cpp). Measured headless: the kept sticks 0080 0080 0080 0080 with it, 0000 x4 without.
- #25 (stays German): not reproduced. The Fr/De disc headless: the game's choice French, German German, French French,
  English ignored (not on the disc). The reporter's log is needed (its line names the disc's languages); reply drafted.

### 2026-11-11 - Release 1.3.1 (tag v1.3.1) in place of 1.3.0
- v1.3.0's release build failed: on fork main 8d9815a every launcher failed to link (disc.cpp's retried reads log
  through logx, not linked into the launcher). Fixed on the fork (40a735b, launcher/CMakeLists.txt; the SDK session
  fast-forwarded main), EoN pinned it, and GitHub's launcher build passed on main. No release was made from v1.3.0;
  the tag stays (no history rewritten) and the release is 1.3.1.
- Also in: the three reported issues (#26 the lock's dot, #24 intro movies skippable, #32 a pad on two ports),
  checked by Harry on Windows ("All looks OK"). A Windows-only build error on the way (a lambda named near, which
  windows.h defines away).
- Smoke on the release's code: European OK (race 11361 draws a frame), USA OK (11624), no traps.
- Next: the tag's draft release; the VM rebuilds both packages from v1.3.1; Harry attaches them and publishes; replies
  for the issues.

### 2026-11-11 - Three reported issues before 1.3.0 (branch issues-130)
- Harry: review the open GitHub issues for quick wins before releasing; chose #26, #24, #32.
- #26 (free aim off: Invert mouse fits the dot or the camera, not both): the lock's dot shares the right stick path
  with the scope, signed for the scope; the dot's sign flipped (src/game/mouse.cpp). Headless could not get a lock in
  the training level, so not measured: Harry's check on Windows.
- #24 (skip an unseen mission intro): a research agent traced the play movie command 0x1D020 (USA 0x1CDE0), which
  makes a mission movie unskippable until the profile has the mission played, unless flags bit 31; set for the call
  (src/game/movie_skip.cpp). In gdb the new game's intro ended at the next A. The boot logos are unchanged.
- #32 (menus too fast with a pad): not proven. The agent ruled out the repeat rate (timed: 267 ms then every 100 ms),
  flicker and the dead zone; what reproduces two rows a tap is one pad on two ports (each port has its own repeat).
  In a menu a later port holding just what port 1 holds is now let go (menu_mouse.cpp), logged. The reporter's log is
  needed (the runtime's "controller N plugged in" is an info line, not in release logs). Side finding, not fixed: until
  the first pad input the menus see up+left held (0x5D8F0 converts sticks only when the state differs from zero).

### 2026-11-11 - Release 1.3.0 (tag v1.3.0)
- Fork main took main-next 8d9815a (the multi-core renderer, PGR2 1.6.3, the SDK session's host-read retry, the
  in-between frame fixes; Harry's go in the SDK session). EoN main fast-forwarded to high-fps df30020, pinned to it.
- In it: driving above 60 (High frame rate (experimental), off; up to 120 a second at a 144 cap), the mouse moving the
  camera in the driving missions (a car's free look; on foot as the right stick, three times its rate), W and S with a
  pad in Train Chase. Notes: docs/releases/v1.3.0.md.
- Checks: the SDK session's gate (PGR2, PGR1, Agent Under Fire, NightFire, EoN SMOKE OK; True Crime conflicts, its
  session's); here on df30020 the European and USA smoke OK; Harry on Windows (the RC 3a65376: on foot, Train Chase
  with the option on and off; the free look and the on-foot mouse on 728b913).
- Next: the tag's draft release; the VM builds the PAL and USA packages; Harry attaches them and publishes.

### 2026-11-11 - Driving: the mouse swings a car's chase camera (free look) (branch car-freelook)
- Harry: the mouse should move the camera in the driving missions as the right stick does on a pad. In a car the right
  stick only looks back (down; left, right and up do nothing, measured headless), so Harry chose a free look.
- A research agent traced the chase camera: every vehicle's is camera.ini's HeliCam type, updated by 0xD1590 (USA
  0xD1500), its arm (offset in the car's frame) at arm +0x20 found through 0x32A7E0/0x32A7DC (USA 0x32A7C0/0x32A7BC);
  the game eases the eye toward it. src/driving/car_camera.cpp turns the arm by the mouse's yaw and pitch for the update
  and puts it back; it eases back behind the car a second after the mouse rests, and lets go while looking back
  (which negates the arm's z). The mouse reaches it only in a car (menu_mouse.cpp); tanks, rail tank, helicopter as before.
- Headless (Serena's car mission, EON_CAR_LOOK_TEST's carlook file): 60 and -90 degrees swing the camera round the car,
  pitch 25 raises it, released it is back behind the car within 4 s, look back is head on (not mirrored).
- Harry: works, but up and down were inverted (Invert mouse off behaved as on): the mouse's y counts up positive
  (input::TakeMouse, Invert mouse applied there), taken as down. Fixed. And on foot in these missions (Train Chase) the
  mouse should turn the camera too: there the right stick turns it (left, right, up, down; measured headless), so the
  mouse plays the right stick on foot, as in the helicopter.

### 2026-11-11 - Driving above 60 onto main: the SDK on main-next (branch high-fps)
- high-fps: EoN main 05600b5 with interp-mt2 merged (the High frame rate (experimental) option, off; driving only).
- SDK: the SDK session's combined candidate main-next 8d9815a = render-mt2 (the multi-core renderer) + PGR2 1.6.3 +
  its host-read retry + eon-interp-surface-size a149497 (merged cleanly). Its gate: PGR2, PGR1, Agent Under Fire,
  NightFire and EoN (high-fps 3318344) SMOKE OK; True Crime conflicts (its session's).
- Here on 8d9815a: Train Chase headless (XBE_INTERP_TEST=2) 0 flickering pixels at the start and the barrier; FPS=144
  1,112 to 1,199 frames for about 600 steps, no late step of ours; the USA smoke (.local/usatest detached at 3318344)
  SMOKE OK, race 11632 draws a frame, no traps.
- Harry's go for fork main to take main-next (2026-11-11). Next: EoN's main fast-forwards once fork main has it; a VM
  build for Harry's last check; the release notes (the option off by default).

### 2026-11-11 - Above 60 on foot: tried and backed off (branch interp-mt2)
- 80a9dce turned the high_fps option's in-between frames on for on foot (frame based: a fixed step a frame, as driving).
  Headless MI6 training walking: 1 flickering pixel (the camera barely moved).
- Harry: lots of flicker, 60 a second. His log: on foot the title takes 8 to 15 ms a step and a replay 5 to 12 ms
  (driving 3 to 7 and 1.3 to 1.5), so the frames rarely fit ("a replay takes too long" again and again).
- Reverted: driving only again. Next for on foot: make a replay much cheaper (it binds and draws the whole step again),
  then diagnose its flicker the way driving's was.

### 2026-11-10 - Driving above 60: from 60 back to 90-118 frames a second at a 144 cap (branch interp-mt2, sdk a149497)
- The flicker fix (sizes as set for every draw) cost the second frame: Harry's A/B (XBE_INTERP_KEY_HEADER,
  XBE_SURFACE_AS_NOW) put it on the sizes. Replays only now take a target's size as drawn (Surface::as_drawn); the
  title's draws read the header as before.
- Still 60: XBE_PERF lock lines showed the cause. Each frame the driving draws a 128x128 swizzled target at 81522000
  and draws vertices from that memory (the water); SyncDeferred read it back at once, about 7 ms behind the queued
  in-between frames. Before the flicker fix the read-back found the 640x480 target the replays had left at that
  address and skipped (stale vertices: fast by accident). GameInfo::vertex_read_back_late (EoN on) hands over the
  newest finished copy instead (render thread SyncVertices; RecordLate/DeliverLate now carry swizzled targets).
- The limiter: kept to the frames a step gets only when cutting, and only steps our frames made late count; a step's
  last frame begins early enough to finish before the title's next step (it missed by a fraction of a ms).
- Harry's run (73475c2): 905 to 1,184 frames for 600 steps (90 to 118 a second), the title 3 to 7 ms a step, the
  floor and water pools clean. Headless at FPS=144: 1,200 for 600.
- Next: Harry's view on smoothness; then the SDK branch eon-interp-surface-size through the all-games gate onto fork
  main, and EoN's main.

### 2026-11-10 - Driving above 60: the GPU floor flicker fixed, confirmed by Harry (branch interp-mt2, sdk d9a2a71)
- Harry chose "keep the environment maps out of the blending". Cause of the glitch the size fix showed: KeyOf keyed
  draws by the surface header, and the game draws its two environment maps (811C0000, 813C0000, alternate steps)
  through one header, so each map's draws were blended with the other map's of the step before. KeyOf now mixes in
  the target's memory: they go unmatched, drawn at the step's place with what samples them. Targets are described
  from SurfaceOf's copy (the size set), not the header at draw time.
- Headless, Train Chase, 24 frames: start, barrier and paced mode all 0 flickering pixels.
- Harry (RX 7900 XT, D3D12, VM build 8e45b5b): "Flickering is fixed."
- Next: the frame rate (the late-step limiter falling to 1 frame a step), then bringing interp-mt2 onto fork main.

### 2026-11-09 - Driving above 60: GPU-only floor flicker, written up after three attempts (branch interp-mt2)
- Harry's split (VM bats): the floor flickers with the in-between frames on, on D3D12 and D3D11, with or without the
  render thread; not with high_fps off. So it is the replays, on any GPU renderer. Headless (reference renderer) still
  0 flicker, also with a new paced test mode (XBE_INTERP_TEST_PACED: never ending a step on its own picture; uncommitted).
- A WARP repro on the VM failed: EoNDriving.exe started straight from launch.bin crashes 13-18 s in (guest null read in
  sub_0019C360 from sub_00032700's lookup FUN_0019ef40 returning 0), with or without Harry's save. Not chased.
- Harry captured on his PC (capture-mt2.bat on the share: XBE_CAPTURE_DIR, XBE_CAPTURE_FRAMES=6, F3). Each captured
  frame took 1.6 s, so all 18 are real steps, none in-between. They show: the step draws a 512x512 environment map
  alternately into 811C0000 and 813C0000; 81040000 combines both; 810A0000 (256x256) is drawn sampling 811C0000; the
  scene samples 810A0000. On the GPU 811C0000 has targets at 256x128, 512x512 and 640x480.
- Found (headless, logged): every replay of the environment map pass draws into a 640x480 target. The step drew it at
  512x512, but by the step's end the game has changed the surface header to 640x480, and the renderers read the size
  from the header when they draw. On the GPU that is another target than the step's.
- Tried: restoring the surface headers in guest memory crashed the title within 3 s. Describing a target from the
  copy SurfaceOf made when it was set (sdk branch eon-interp-surface-size, 1 commit on d9c7ac4) runs, but headless it
  makes a reflective object top right flicker (up to 4,000 pixels a frame, 0 before). Not given to Harry.
- Think: on the console a replayed environment map would land in the 512x512 picture, which the replays then redraw
  at blended places; the old 640x480 detour had hidden that. Whether that is also the GPU floor flicker is not shown:
  the GPU already drew replays into the separate 640x480 target before the change.
- Next (needs Harry's view): either keep the environment map passes (and what samples them) out of the replays at
  the step's place, measured headless with the snapshot fix; or capture a real in-between frame on the GPU (a capture
  that does not slow the step, e.g. copying the replay's targets without the readback stall).

### 2026-11-09 - Driving above 60: the barrier's flicker diagnosed and fixed (branch interp-mt2)
- Harry: carry on, but diagnose first. Built two diagnostics (sdk 1f04244): the reference renderer's probes now name
  each writing draw's program, count and textures; a file interp_table in the run folder logs the next 8 replays'
  draws and how each was blended. With .local/flick.py (pixels that change one way and straight back) the barrier's
  worst pixels (507,239 and the floor's 436,401) were probed against the table.
- Found: a surface drawn twice (program B0002EB1, 111 vertices, its base pass sampling the floor's reflection
  00395A70, and B0002EF1 over the same mesh modulating a light from 00395B30, blend DESTCOLOR); 0446387 put the base
  pass at the step's place and left the second blended, so in every in-between frame the light landed beside the
  surface (the pixel 0.18 one frame, 0.36 the next).
- Fix: draws of one matrix (one mesh's passes) go together: if any is at the step's place, all are. Barrier: flickering
  pixels 322 to 1139 a frame before, 0 after; the first stretch: no reversals. Cost: those meshes (the wet floor and
  what is drawn over it) move once a step (+n, 0 alternating in the in-between frames) while the rest is blended.
  wincheck, smoke OK. Harry's run decides, and whether the floor's step is seen.

### 2026-11-09 - Driving above 60: still flickering at the barrier; parked again (branch interp-mt2)
- Harry on 9f43501: "Flickering is still happening ... walk forward to the barrier". Reproduced headless: walking from
  Train Chase's start (.local/drv_barrier.sh, WALK=4: Bond reaches the railing after about 3 to 6 s; walking on dies,
  .local/drv_path.sh), 24 snaps there, and a count of pixels that change one way and straight back from one frame to the
  next (/tmp flick.py, kept in PROGRESS terms: changed by more than 24 of 255 each way, back to within 12): with in-between
  frames 14 to 271 a frame (worst every 12 frames), on the floor's light pools right of Bond and the far railing's
  lights; without them 0 to 2. So ours, and 0446387 did not reach it (its 0 reversals were measured on the light
  pattern of the first stretch only).
- Not it: the fixed function matrices' blend left out (DIAG_NOFIXED, taken out): 16 to 244, no better.
- Tally on the floor flicker: 11-04's three, 767d909 (small targets held), 9f43501 (samplers of unblended targets at the
  step's place), this. Parked: high_fps stays off on branch interp-mt2 (sdk eon-interp-mt2 0446387), not for main.
  What would be next: tell which draw each flickering pixel comes from (a draw id buffer in the reference renderer, or
  a per-draw on/off bisect) at the barrier, then why that draw lands elsewhere in the in-between frames. And the frame
  rate: 69 to 106 a second on Harry's PC at a cap of 144 (a whole driving scene redrawn each in-between frame).

### 2026-11-09 - Driving above 60: the floor's flicker found and fixed headless (branch interp-mt2)
- Harry on 767d909 (the held small targets): not fixed; "run the mission train chase headless and move forward,
  you'll see it". Headless (.local/drv_walk.sh: Train Chase from the launch file, LS walking, 24 to 48 snaps; the
  patterned light on the floor measured by the centre of its bright pixels, .local scripts): with in-between frames the
  pattern jumps back and forth every other step (+15 -13, +13 -19); without them it moves smoothly. The harness is
  deterministic: repeated runs give the same numbers.
- What it is: the reflection pass (target 00398190, a full size target drawn with a 512x512 viewport, so the hold of
  05f66b7 never took it) is drawn from a mirrored view each step (its matrices' first row negated from one step to the
  next): no draw of it can be blended. The screen's floor draws sampling it (texture 00395A70, stage 1) were blended
  around it. Drawn at the step's place instead, the reversals go: 4 in 28 frames before, 0 after.
- sdk 0446387 (eon-interp-mt2): GameInfo::interp_sampled_targets_at_step (EoN on) replaces interp_hold_small_targets: in
  an in-between frame a draw sampling the memory of a target that this step's unblended draws drew is drawn at the
  step's place. Not tried: a row flipped left unblended (no effect). wincheck, smoke OK. To see on Windows: the flicker,
  and whether the floor at the step's place shows a step judder at driving speed.

### 2026-11-09 - Driving above 60: the small targets held between steps (branch interp-mt2)
- Harry chose option 1. sdk eon-interp-mt2 05f66b7: GameInfo::interp_hold_small_targets (EoN on): an in-between frame
  leaves what goes to a target smaller than the frame (draws, clears, copies) as its step drew it, so the 512x512 pass
  the floor samples is one picture, its step's. A target's size comes from its guest header (the state's is 0 but for
  the front buffer). Headless (Train Chase, two frames a step): draws a frame 719 to 640 (about 166 a step left out of
  each in-between frame), four consecutive frames alike with the floor's glass shards in each, no traps; wincheck,
  smoke OK. Harry's D3D12 run decides the flicker (attempt 5 overall, with his agreement).

### 2026-11-09 - Driving above 60: the floor's flicker, written up (branch interp-mt2)
- Harry on e97355c (high_fps on, cap 144, vsync off, Train Chase): "Slight flicker on the floor again". His log: 600
  steps and 693 to 1065 frames each 10 s (69 to 106 a second, 1.1 to 1.8 frames a step), all steps blended.
- Headless (.local/drive.sh, Train Chase, XBE_INTERP_TEST=2, XBE_INTERP_LOG=2 and a temporary log of each unmatched
  draw, taken out): about 166 draws a step without a match, at most 172 (the 2 of 11-04 counted the screen's only).
  In steady play nearly all are drawn into the 512x512 off-screen target 00398190, each with a draw in the step before
  alike in every key (program, count, stage 0 to 3 textures, target, viewport): they are matched, then left at the
  step's place as a leap (their matrix moves too far for one draw: a view of its own each step, a reflection or
  shadow style pass). What the floor samples from that target is then a step's, among blended scenery: the likely
  flicker.
- The flicker has now outlived four attempts (three on 11-04, this one): stopped, as the rule says, for Harry. The
  frame rate is the other limit: in-between frames redraw the whole driving scene (about 11500 draws), so on his PC it
  reached 69 to 106, not 144.
- Options: hold the off-screen target's in-between frames at the step's picture (draw it only on steps, so the floor
  samples one consistent texture) and see if the flicker goes; or capture an in-between frame on D3D12 to see the
  flickering draw itself; or park again.

### 2026-11-09 - Driving above 60 again, on the multi-core renderer (branch interp-mt2)
- Harry: re-explore above 60 now render-mt2 is there. Driving first (fixed steps; on foot is frame based). The interp
  branch's state (2026-11-04): attempt 2's per-size colour targets made it playable (613-896 frames each 10 s at a cap
  of 144), attempt 3 blended the fixed function matrices (the headlight pool), and the last fix (draws matched by stage
  0's texture: 26 unmatched a step to 2) was never tried on Windows; the floor's glass shards flickered.
- sdk eon-interp-mt2 (fork): render-mt2 bd6fc8c (it has the per-size targets, merged as eon-target-key) with the two
  interp fixes cherry-picked (5c77c5d matrices, 145160e stage 0's key). EoN: the high_fps option again (off; F1 "High
  frame rate (driving, experimental)"; EON_HIGH_FPS), step_interpolation for driving at 60 with it on, slow motion's
  fade left out then.
- Headless, Train Chase from .local/launch_trainchase.bin (.local/drive.sh; driving missions ARE reachable headless
  this way), XBE_INTERP_TEST=2: 10440 frames in 5278 blanks over 90 s, no traps. wincheck 21 ok; smoke OK. The
  reference renderer draws neither the record thread nor the flicker: Harry's D3D12 run decides.
### 2026-11-09 - W and S with a pad: on main
- Harry on walk-pad (pad plugged in): "Fixed". Smoke OK, Europe and USA. main fast-forwarded to walk-pad; a 1.2.1 if
  Harry wants it released.

### 2026-11-09 - Train Chase on foot: W and S with a pad plugged in (branch walk-pad; also on interp-mt2)
- Harry: W and S stopped walking Bond on foot in the high frame rate build. The VM found an Xbox pad connected in those
  runs and not in the normal folder's (the log's "is an Xbox pad" line); the code is the same. The walk needed the
  keyboard mode and the left stick at exactly 0: a pad's resting stick is a little off, and a pad may take the mode.
  Now the gas and brake keys are read whatever the mode, and a stick within a quarter counts as at rest. A 1.2.0 bug for
  anyone with a pad plugged in. Headless the walk path was checked (DIAG_WALK, taken out); smoke OK; wincheck clean.
- Harry's 95f2955 timings (3440x1440, cap 144): the title 3.86 to 5.19 ms a step, matching 0.23 to 0.35, a replay 0.94
  to 1.25, 2.1 frames planned; but only 434 and 521 steps in 10 s (not 600) and 126 frames over 25 ms: the game's own
  steps fall behind, so few in-between frames are shown (about 67 a second). Not the replay's cost: the presents or the
  renderer, to be seen with XBE_PERF (perf-mt2.bat).

### 2026-11-09 - GitHub issues answered for 1.2.0
- Harry posted replies: #6 (mouse sensitivity: covered, the lock dot's Invert Vertical still open) and #3 (free aim:
  in 1.2.0); #16 (sluggish mouse and Train Chase's walk fixed; the first spawn's spin and walking on his own after a
  respawn not reproduced: log asked); #19 and #17 (60 on foot by design: frame based); #18 (the mouse in the train
  mission: retry and a log asked; the car's and on-foot driving mouse is still the runtime's right stick option).
  Not addressed: #15 cheats, #7 a 360 wireless receiver, #5 fast subtitles in some cutscenes.

### 2026-11-09 - Release 1.2.0 published
- Harry re-ran the launcher job (attempt 2: success) and published v1.2.0 (tag d0a1573) with the VM's packages (clang
  22.1.3): EoN-PAL-package.zip 76,050,620 bytes, sha256 f7aaa16a...c0c119; EoN-USA-package.zip 76,050,617, 280c4813...
  8958f2; EoNLauncher.exe 2,502,656, 6834fd91...0435. Downloaded back and hashed: all match; the .json files match;
  releases/latest is v1.2.0. GitHub's release downloads timed out (504) on and off during the check (their incident,
  "increased timeouts"), then answered.

### 2026-11-09 - The v1.2.0 launcher build failed: GitHub's download timed out
- The workflow run for the moved v1.2.0 tag (42567409852) failed in "Build the launcher" (exit 1; f7dea8d's had passed
  five hours before, with the same SDK and launcher). The launcher's configure fetches nlohmann/json v3.12.0's json.hpp
  from the release's download, which answered 504 Gateway Time-out on every try here (the same file from the API and
  from raw.githubusercontent.com: 200, the pinned hash). It answers 200 again now: the job only needs re-running
  (Harry: the run's page, Re-run failed jobs). The SDK fix, fork branch launcher-json-mirror (9cc0b05): the tag's
  single_include as a second URL, the same hash (configure checked with the first URL still failing). Not on the
  fork's main, not in this release.

### 2026-11-09 - Rail tank aim confirmed; on main; release 1.2.0 to be tagged again
- Harry on 0c95f0c: "Mouse movement works great". main fast-forwarded to rail-aim; smoke OK, Europe and USA. The notes
  name the direct aim. v1.2.0 moves here (Harry's choice: the unpublished draft is deleted and the tag made again).
  The packages: built on the VM with LLVM 22.1.3 (Harry's choice; 1.1.0 shipped clang 22.1.3, the VM had only VS's
  19.1.5, about 10 MB smaller and the cause of the trial packages' smaller size).

### 2026-11-08 - The tanks' gun camera turned by the mouse directly (branch rail-aim)
- Harry: the rail tank's mouse aim in this release (v1.2.0 held, the tag to move). Traced (research agent): the tanks'
  aim camera (type 0x800, AutoDrive; tank_sa, tanksa_rail*, tank_plat) turns its yaw +0x24C and pitch +0x248 (turns:
  1.0 is 360 degrees) by a stick rate, eased and ramped, in 0xCEE70 (USA 0xCEDE0), which then keeps the arm's limits.
  Now with the keyboard and mouse the mouse's degrees (0.04 a count, as on foot) are added there and the rate, easing,
  ramp and aiming cursor cleared (src/driving/aim_camera.cpp); menu_mouse.cpp sends the tanks' mouse there instead of
  the right stick. The helicopter's camera is another (0xD1590): its mouse stays the stick. wincheck clean; the
  function exists in both regions' driving code; smoke OK; not reachable headless: the signs to be seen by Harry.

### 2026-11-08 - Release 1.2.0 drafted
- Harry asked for the next release. Notes in docs/releases/v1.2.0.md (free aim, mouse look, keys, the menu pointer,
  driving missions' mouse and keys, the mission start crash). Tag v1.2.0 on main: the workflow builds the launcher
  and makes the draft release; the windows-vm builds the PAL and USA packages from a clean checkout for Harry to
  attach.

### 2026-11-08 - PC controls on main
- Harry on f0d11eb: the helicopter's E and Q, and the rail tank's buttons, "Both fixed". main fast-forwarded to
  pc-controls (with the mission start crash fix); smoke OK, Europe and USA, on f0d11eb. Next: release 1.2.0 (asked).

### 2026-11-08 - The helicopter climbs on E, descends on Q (branch pc-controls)
- Harry on 7c28443: A Show of Force's buttons work; its aim feels like a stick (asked how much a mouse style aim is).
  Sand Storm (driveheli.def): the left stick's y climbs and descends (STEERVERTICAL; the down arrow climbs). In the
  helicopter E now climbs and Q descends; E no longer plays the gadget there (right button only, as Harry chose).
  wincheck clean, smoke OK; not reachable headless.

### 2026-11-08 - The rail tank's buttons (branch pc-controls)
- Harry on 4c97c09: the mouse moves the gun in A Show of Force; left and right click do nothing, W fires. Its config
  is driverailtank.def: fire RT, aim (zoom) LT, the next weapon Black, no gas or brake; the driving keys put W and S
  on RT and LT and the mouse's buttons on A and X. In the rail tank RT and LT are now the left and right buttons only.
  The tank and the helicopter fire with A (the left button) already; the wheel is Black, the next weapon, in all.
  wincheck clean; smoke OK; not reachable headless.

### 2026-11-08 - The mouse aims the tanks' and the helicopter's guns in the driving missions (branch pc-controls)
- Harry: in A Show of Force the mouse does not move the gun at all. It is SouthDriving2, a driving mission (SD2):
  the mounted gun change is default.xbe's, and the driving exe never had the mouse. There the vehicle's control config
  (data\control\*.def) turns the camera, and the gun with it, with the right stick (CAMROTATEX2/Y2) in the tank, rail
  tank and helicopter; the car's right stick down looks back. The config in use is the controls manager's (0x320E24,
  USA 0x320E04: +4 its index, +0xC 0x24 byte entries, the name first; 0x29F80 picks by name): with a name holding
  tank or heli the mouse is added to the right stick (scaled by Aim sensitivity; the game's invert options apply).
  wincheck clean; not reachable headless; smoke OK. main waits for it (not merged yet).

### 2026-11-08 - PC controls confirmed; the multi-core renderer measured
- Harry on 21d6c30: W and S walk Bond on foot in Train Chase; earlier the crash fix, the scope, the footers, the menus
  and the wheel in a driving mission. Not yet tried: a mounted gun with the mouse and the wheel (then: not at all in A
  Show of Force, below). main not yet fast-forwarded.
- The SDK's render-mt2 (5114ead), throwaway branch perf-render-mt2 (bd90cb9), against 21d6c30 on Harry's PC (XBE_PERF,
  the same save and level, about 75 s on foot): both 60 fps (the game's cap); host 7.14 to 6.56 ms a frame, draw 2.48
  to 1.84; mt2's record thread 0.83 ms, its render thread waiting for it 0.34; 1% low 50.5, 0.1% 47.7, slowest frame
  20.9 ms (its own summary; the baseline SDK has none). One 222 ms frame, a first run shader compile. No flicker
  (Harry). On foot EoN is light (about 560 draws a frame), so little to gain at 60.

### 2026-11-08 - Train Chase: W and S walk Bond on foot (branch pc-controls)
- Harry: the wheel in a driving mission and the menus confirmed. In Train Chase on foot WASD did not walk Bond, only
  drove. Traced (research agent): driving.xbe's character (vtable 0x2C8948, [0x360A24], made only in a mission with an
  on-foot part) reads the left stick's x and y (STEER, STEERVERTICAL) as his walk in 0x1878E0 (fastcall, each frame);
  gas and brake never reach him, and there is no on-foot control config (he keeps the car's). His state +0x2C is 0x1B
  to 0x27 in a vehicle. The helicopter and rail tank use the stick's y (pitch, camera), so W and S cannot be the stick
  always: 0x1878E0 (USA 0x187840) now marks him on foot (src/driving/on_foot.cpp), and then the gas and brake keys
  also push the stick up and down (menu_mouse.cpp; the arrows win). wincheck clean on both files; not reachable
  headless (the driving exe); smoke OK.
- Also: a relaunch between the two exes empties eon.log, so that run's driving half was lost (the VM now snapshots it);
  the SDK's log rotation (render-mt2) would keep both halves.

### 2026-11-08 - Crash fix confirmed (branch pc-controls)
- Harry on 1ab770d: "Fixed". Still to hear on this branch: the wheel in a driving mission, a mounted gun with the
  mouse and wheel, Backspace and the menu footers, and the mouse's up and down with the invert settings.

### 2026-11-08 - Crash on starting a mission: the last mission's Bond read (branch pc-controls)
- Harry: 937dc7a crashed starting a mission. The VM's log and dump: an access violation reading guest 00A479F4 in the
  HUD ammo text override (0x17F280, src/game/free_aim.cpp, from the reload text work, on main since 33f7a68): it read
  [g_bond + 0x274] + 0x10, and g_bond was the last mission's Bond, its memory gone. Not the invert change.
- g_bond outlives a mission; the three places that read through it (the ammo text, FreeAimCamera, FreeAimInfo) now
  take it only while his update ran in the last second and his memory is committed (LiveBond); the menus' pointer
  checks its kept manager the same way. Headless: pause, Restart Mission, Yes: the mission's intro, then the level
  with the ammo text drawn, no fault. Smoke OK.

### 2026-11-08 - Mouse: up looks up on the normal camera too; the game's invert options everywhere (branch pc-controls)
- Harry: the invert differs in and out of aim (right button, sniper or handgun): one Invert mouse never fits both.
  Headless: on the follow camera the mouse's up raised the camera and looked down (its height angle +0xD0 grows as it
  rises), where the cover camera, a scope and aiming (the stick) look up. The follow camera's tilt now goes the other
  way: mouse up looks up (headless: up the sky, down the floor). And the game's own Invert Horizontal and Invert
  Vertical (0x1F970/0x1F9E0, cdecl on the player: -1 or 1 in st0, as the cameras multiply the stick by them) now
  apply to the mouse turning the follow and cover cameras directly, as they do through the stick. Smoke OK.

### 2026-11-08 - PC controls: the scope moves at once (branch pc-controls)
- Harry on 46f4c45: "It's working now": letting go closes the scope. A delay before the scope moved: the mouse stayed
  the follow camera's for 250 ms after it last took it, so the scope's first quarter second went there. Not once a
  scope is up (src/game/mouse.cpp). The state log removed. Smoke OK.

### 2026-11-08 - PC controls: the scope closes on letting go, from the pad's poll (branch pc-controls)
- Harry's run of 516c263 (the middle button closes the scope): no state line at all from scoping in to the let go's
  (58.08 to 65.47; 2 s of lines expected after each press): Bond's update 0x156E50 does not run while the scope is
  up, so the right button's let go was seen only once something else closed it, and its tap opened it again. The
  wheel zoomed meanwhile (factor 1.10 to 1.38). Now a scope the right button opened (eon::scope_by_right) is closed
  by a tap of the lock from the pad's poll (src/common/menu_mouse.cpp) when the button lets go, as the middle button
  closes it. The state log stays for one more run. Smoke OK.

### 2026-11-08 - PC controls: the scope's let go, three attempts; a state log for Harry (branch pc-controls)
- Harry on 25aacfa: up and down in the scope now wrong (the flip in 78719be never applied, the scope was never seen
  up; it was right without it), and letting go of the right button still leaves the sniper view up.
- The flip is gone: the scope's mouse as everywhere else.
- Three attempts at closing the scope on letting go, all a second tap of the lock: (1) waited on free aim's Plays
  (78719be: no tap); (2) the zoom's +0x10 as the scope's state (no tap); (3) +0x10 or +0x40 bit 1, or as the right
  button opened it (25aacfa): his log has both taps, 0.6 s apart, the zoom's +0x10 0 and +0x40 0 then 0x10000 (the
  changed bit) while the sniper view was up. 0x153810 takes the scope as up only from those two (0x153948), so the
  second tap reads as opening, not closing. What I think: the view he sees is held by other state than the zoom's
  (+0xD74 0x10000002 set as it opens, the action's kind, a camera mode), or the zoom is not the one 0x14B640 answers
  while it is up. Stopped guessing: a log of Bond's and the zoom's state every 6th update for 2 s after each of the
  first 8 presses and let gos ("eon: scope state:"), for one run of Harry's. Smoke OK.

### 2026-11-08 - PC controls: the scope's state (branch pc-controls)
- Harry on 78719be: the wheel does not zoom the rifle; letting go still leaves the scope up. Both lean on the scope
  being up, read as the zoom's +0x10 byte; 0x153810 (0x153948) also takes its +0x40 bit 1. Now either, or a scope the
  right button opened itself: letting go taps the lock again whatever the zoom shows, the wheel and the scope's up
  and down follow the same state. The taps and the zoom's two fields are logged ("eon: scope:", first 20). Smoke OK.

### 2026-11-08 - PC controls: the scope closes on letting go, its up and down (branch pc-controls)
- Harry on c6b2fda: the right button scopes in; letting go did not close it; the scope's up and down inverted against
  normal aiming. The scope toggles on the lock's tap either way (0x153810: 0x147B30(0x4000) let go, the selected item
  the held one), but the let go's tap waited on free aim's Plays, which fails once the scope is up: now on the
  keyboard and mouse alone. In a scope the mouse's up and down are fed to the stick the other way round
  (src/game/mouse.cpp, eon::scoped from the zoom's +0x10). Smoke OK; no sniper headless.

### 2026-11-08 - PC controls: the right button opens a sniper's scope (branch pc-controls)
- Harry on ed30225: aiming the Dragunov did not go down the scope (free aim's over the shoulder aim took the right
  button). The scope opens on the lock's tap (LT let go, 0x153810), now the middle button. With a weapon that has a
  zoom (0x14B640, not a mounted gun's; 0 for the training's SIG 552, MP5K and P99, logged), the right button taps LT
  (70 ms) on its press to open the scope and on its let go to close it, and free aim's aim leaves it alone. Builds,
  smoke OK; no sniper headless.
- Harry: "The button labels need updating to match the new buttons": the menu footers (asked). The prompt atlas is
  one for play and the menus, drawn from the bindings' first keys: A Space and B Left Ctrl (jump and dive roll). In
  the menus (a menu took the input in the last 250 ms) with the keyboard A is now drawn as the left mouse button and
  B as the right (src/common/buttons.cpp), the atlas drawn again as the menus come and go. Headless: the pause Game
  tab's Select shows the left button; Restart Mission and Quit highlight under the pointer.

### 2026-11-08 - PC controls against Agent Under Fire's (branch pc-controls)
- Harry asked to compare EoN's PC controls with AUF's corrected ones, then to do all five differences: Backspace for
  back, the wheel in the driving missions, the wheel zooming a scope, mounted guns aimed directly by the mouse, a menu
  pointer.
- Done: B (dive roll, back in the menus) has Backspace as its second key; the wheel in the driving exe pulses Black,
  its next weapon, free aim or not (it pulsed the d-pad's down there, not a weapon). Builds; the driving missions are
  not reachable headless.
- The wheel zooms a scope (scoped in) or a mounted gun instead of changing weapon: each notch 1.25 times in or out,
  added to the zoom button's analog in the game's own zoom step (0x17FB30: its limits, sounds and view follow;
  src/game/zoom.cpp). A mounted gun turns with the mouse directly (0x1CCA70 hooked: the counts in degrees over its
  zoom, through its own turns 0x1C8770/0x1C8690, which keep its limits; src/game/camera.cpp). Neither reachable
  headless; smoke OK.
- The menus' pointer (src/game/pointer.cpp, in bbb95b4): the engine's own mouse path turned on (manager +2) and its
  two stubs filled, the mouse (0x121E20: the cursor in the menus' 640x480, through the 16:9 squeeze) and the hit test
  (0xD24C0: a button takes its row, from the screen's left to its right edge, up to 15 above and below; a row shared
  split at the midpoints; text and big buttons their own rectangle; one button the whole screen). The engine then
  focuses the item under the arrow with its own sound and a click accepts it; menu_mouse.cpp shows the Windows
  arrow in the menus and no longer turns the left button into A while the engine takes the pointer. A click on the
  focused row's arrow plays the d-pad's left or right. The pause Options' PC Settings row's button moved 3 below
  Controller's instead of 14 (it sat midway between two rows). Headless (pause menu, a pointer file): Controller,
  Invert Horizontal (from the far left), PC Settings highlighted under the pointer; the click opened PC Settings;
  Field of view highlighted, its right arrow 100 to 105, the left twice to 95. Smoke OK, Europe and USA. Only
  default.xbe's menus: the driving exe's are its own engine copy (wheel and buttons as before).

### 2026-11-08 - Number keys on main
- Harry on be99d05: "Works as expected." Smoke OK, Europe and USA, on be99d05 (since then only PROGRESS); main
  fast-forwarded to weapon-keys.

### 2026-11-08 - Free aim: number keys pick weapons, X the last (branch weapon-keys)
- Harry asked for the number keys too. With free aim, in play: 1 to 6 pick his weapons in the cycle's order, X the one
  held before (src/game/weapon_keys.cpp): the cycle's own switch (0x1AA2B0, 0x14D6F0, 0x25E40, +0x146C), done at
  once. The d-pad 1 to 4 are also bound to is let go when only a number key holds it (menu_mouse.cpp); the arrows
  keep the gadgets; in the menus and without free aim the numbers are the d-pad as before.
- Headless (the training's three guns, EON_WEAPON_TEST): 1 kept the SIG 552, 2 the MP5K, 3 the P99, X the MP5K,
  2 nothing (held), X the P99.
- Correction: the USA smokes reported for 1f351d1 and 5d48584 (main) ran d9fedee's files. .local/usatest is a git
  worktree of this repository; with free-aim-extras checked out there, commits made here moved its branch but not its
  files, and its checkout then failed. It now checks out detached. The USA smoke on be99d05 (all of main's free aim,
  the cover lean, 0x149400 in [functions], and the number keys), recompiled from usa_eon.toml: SMOKE OK. Europe OK.

### 2026-11-08 - Free aim and its extras on main
- Harry on 75604fb: the cover aim height and the sensitivity in cover "Both fixed". All four extras confirmed (hip
  fire, hit markers, free aim from cover, the sensitivity while aiming), with strafe-b's free aim before them.
  Smoke OK, Europe and USA, on the final commit; main fast-forwarded to free-aim-extras.

### 2026-11-08 - Free aim from cover: the view raised, the aiming sensitivity there (branch free-aim-extras)
- Harry on 1f351d1: "Cover works perfectly, but the aim is way too low"; the sensitivity while aiming did nothing in
  cover. The cover camera looks 8 degrees down from the wall's line, and the aim height went only with the on-foot
  shoulder: leaned out, the view (and with it the shots, his arms and shoulders) is now raised by 8 degrees and the
  aim height, eased in over the lean. The sensitivity while aiming now also holds with the right button in cover.
- Headless: leaned out, the view rises; turned and fired, the hits round the middle of the view.

### 2026-11-08 - Free aim from wall cover: the right button leans out, the mouse aims (branch free-aim-extras)
- Harry on d9fedee: the right button in cover gave the lock's auto aim. Traced (research agent, then measured): the
  lean out is fire's, at a cover edge (D70 bit 0x400): 0x148B70 builds state 0x3C8; the lock only leans him out at a
  target. Now, in cover with free aim, the right button's press calls 0x148B70 (no lock), held keeps +0x106C up so he
  stays out, let go he goes back. The mouse turns the cover camera directly (0x1AECD0: offsets +0xE0/+0xDC set, the
  stick's speeds held at 0; src/game/camera.cpp, also outside free aim), the shots go to the middle of the view (as on
  foot), his shoulders turn to the view (0x14A740 with the yaw offset), the crosshair and hit markers show.
- The lean's own shot as he comes out (the bit +0x1550 & 0x10, taken by 0x149400) is left out without the left
  button, read live (a frame-old flag kept the first real shot back), and the gun marked as after a shot (+0x328
  0x80000), which the lean waits for before firing again. Refusing the gun's shot at 0x181250 instead ended the lean.
  0x149400 (USA 0x148C70) added to [functions]: the analysis had folded it into its caller.
- Headless (the training's cover, step 4): right alone leaned out, 22 rounds kept; turned left and fired, 15; turned
  right and fired, 8; the bullets' hits round the middle of the view. The right-button lock in cover is gone.

### 2026-11-08 - Free aim extras: Harry's test of d9fedee (branch free-aim-extras)
- Harry: hip fire works; hit markers work; right click in cover "goes back into auto aim": the lock leans Bond out
  but aims for him. Wanted: lean out with the view turned by the mouse and the shots to the crosshair. Cover aiming
  being traced (the cover camera 0x2DCF7C, the cover action kind 0x18, what leans him out and aims him).

### 2026-11-07 - Free aim extras: hit feedback, aiming from wall cover (branch free-aim-extras)
- Hit marker: 0x167810 (every character's damage from a hit; traced by a research agent, FINDINGS) is hooked: Bond's
  hits on others light four short diagonals round the crosshair, 220 ms, red for 450 ms on a kill (health from above 0
  to 0 or less), further out on the head (the bone hash "m_head"). Headless (the training's first target, from cover):
  75, 42.5, 10, -22.5, the third a kill. Shown while the crosshair can be (free aim on foot).
- Wall cover (the training's first step, headless): kind 0x18, camera 0x2DCF7C; there fire without a lock does nothing,
  the lock leans Bond out. With free aim the right button there now holds the lock (menu_mouse.cpp: LT, analog 6):
  right held leaned him out and locked on, right with fire killed the target (30 to 22 rounds), the training went to
  step 4, letting go put him back in cover. The mouse moves the lock's aim as with the middle button.
- Next: Harry's play test of all four (queued: he is away).

### 2026-11-07 - Free aim extras: sensitivity while aiming, the hip fire crosshair (branch free-aim-extras)
- Harry chose 1, 2, 4 and 5 of the list: hip fire, aiming from wall cover, a sensitivity while aiming, hit feedback.
- Sensitivity while aiming (Mouse 2 page, free_aim_sensitivity, 10 to 200%, 100 the same as before): the camera's
  mouse turn while the right button aims is scaled by it (src/game/mouse.cpp, eon::FreeAimAiming()).
- Hip fire: shots already went to the middle of the view with no lock (0x153CD0/0x153BE0 hold whenever free aim
  plays), and the left button turns Bond to the view; now a fainter crosshair shows for a second after the left fires
  without the right, fading over the last third.
- Next: hit feedback (the bullet's hit path, being traced), then cover.

### 2026-11-07 - Free aim: reload text confirmed, its log removed (branch strafe-b)
- Harry on d93e6a9: "Yep fixed." The reload text log came out again.

### 2026-11-07 - Free aim: the reload's flash was the game's quiet refill in R's window (branch strafe-b)
- Harry's a1ffc2e log: R at 67.255 (count 6), the held P99's clip 10 at 67.289 for one frame, 6 again at 67.305, the
  real refill at 68.005; his 240 fps video shows that frame as "10 - 3" with the full bullet row. In R's 200 ms window
  the game refills the emptied clip silently before the trigger pull meets it, and the Bond update empties it again
  next frame; the HUD text ran in between. The override now covers the whole window whatever the clip holds, and
  puts the clip back as it was. Headless still shows R's count. The log stays until Harry confirms.

### 2026-11-07 - Free aim: logging the reload's ammo text (branch strafe-b)
- Harry on 9b92bd2: still "a very short visual flick" while reloading. His earlier video, every frame at 240 fps,
  had only the one flash fixed in 9b92bd2. Added a log: for R's first 6 reloads, each change of the count the HUD
  text gets (0x17F280's result +0xCC) for 4 s, with the gun's clip, +0x3F0 and R's count. Headless shows it logging.
- Next: Harry's log (and a 240 fps recording) of a reload on the P99 with rounds in reserve.

### 2026-11-07 - Free aim: the reload's one-frame flash of the full clip (branch strafe-b)
- Harry: "a little flicker of the reload text". His video at 10 fps: the P99 at "7 - 3", R, one frame of "10 - 0",
  then "7 - 3" until the reload ends. The ammo text 0x17F280 shows the clip (+0x3E8) or, while the gun's state is 1
  (vtable +0x154 = 0x1C05C0: [+0x2F0] state == 1, loading), the rounds going in (+0x3F0); the override gave only the
  clip the old count. Now +0x3F0 gets it too for the call, and both are put back afterwards.
- Headless: 0x17F280 runs for every gun each frame (unheld guns: clip 0, +0x3F0 their size); the held gun's log shows
  R's reload keeping the count. The tutorial's guns there had nothing in reserve, so the loading path itself is
  checked from the code and Harry's video, not reproduced.
- Next: Harry rechecks R on the P99 with rounds in reserve.

### 2026-11-07 - Free aim: R once a reload, and the HUD keeps the count (branch strafe-b)

Harry on ff323a9: "Works" (Bond's reload plays), but R spammed restarts it so it never finishes, and the HUD shows 0
during it (his video: 8 - 9 became 0 - 17 for about 0.7 s). R now does nothing while its reload is under way (the
gun's reload time +0x3D4 and 0.5 s). Putting the clip back once the reload had begun cancelled it (headless: 6 stayed
6), so the HUD's ammo text (0x17F280, the gun's "%3d - %3d", found by its string at 0x2DF774) is given the clip from
before R while R's reload waits on an empty clip. Headless (P99, 6 and 34): during it 6 - 34, after it 10 - 30; R five
times in 1.3 s, done at 10 - 30 all the same. Smoke OK.

### 2026-11-07 - Free aim: R pulls the trigger on an empty clip (branch strafe-b)

Harry on 55dd1d9: still no animation; it plays when the clip is empty and you fire again. Emptied alone the clip came
back at once with no animation (another refill, 0x180730's 0x1804B0). Now R empties a ready gun's short clip and pulls
the trigger on it: the fire input let go 40 ms then held to 200 ms (src/common/menu_mouse.cpp, for a press the game
sees), the clip kept empty before Bond's updates meanwhile, and that pull let past free aim's aim-only block. Headless
(P99, 6 and 34): 0.6 s after R 0 and 40 (no instant refill), 3 s after 10 and 30: the refill waits, as an animation's
event does. The animation itself is for Harry. Smoke OK.

### 2026-11-07 - Free aim: R reloads with Bond's animation (branch strafe-b)

Harry on acd6f24: R reloads, but with no animation; it should play as when the clip runs out. The scripted reload
(0x180590 with 1) fills the clip itself. Now R empties a ready gun's short clip and the game does the rest, as when it
runs out: Bond's reload and its event's refill. What he carries counts the clip too, so nothing is lost: headless
P99, 6 and 34, R, 10 and 30 within 0.3 s. The animation itself is for Harry's eyes. Smoke OK.

### 2026-11-07 - Free aim: R reloads; lock on on the middle button (branches reload-key, strafe-b)

Harry: carry on with the reload key; lock on to the middle mouse button. The game's reload: 0x1804B0 fills the clip to
its size from what Bond carries; 0x180590 (thiscall on the gun, a flag) starts one: with 0 only from the gun's state 4
(Bond's reload animation's event, 0x168110), with 1 at once, its reload played and the gun busy for its reload time
(the game's scripted reload, 0x178400). Traced first (the clip writers hooked while firing the P99 empty: the pick-ups'
equip and the reload's end 0x17F130, and the refill none of them). Now with free aim R, pressed, gives Bond's held gun
that reload when it is ready (its machine +0x2F0 in state 4, 0x995A0) and its clip short; on Windows R is read directly
(GetAsyncKeyState, while the mouse plays); headless a file named reload in the run folder (EON_RELOAD_TEST). Lock on
moves to the middle button, the camera behind Bond (the right stick's click) to T. Headless: P99 4 shots 6 and 34,
the reload 10 and 30, no crash. README's keys. Smoke OK.

### 2026-11-07 - A reload key: the clip found, the reload's start not yet

EoN has no reload action; guns reload when the clip runs out. Found headless (the P99's object dumped while firing
with RT: the clip counting 10 to 0 and back to 10): the clip +0x3E8, its size +0x3E4, waiting rounds +0x3F0, the
reload's end 0x17F130 (FINDINGS.md, Aiming). Not found: what starts the reload (a watch on the clip under gdb missed,
the gun at another address in that run). Kept on branch reload-trace's notes only; strafe-b unchanged.

### 2026-11-07 - Free aim's keys: C crouches, the wheel changes gun (branch strafe-b)

Harry on 2214dff: "Much better". Asked for free aim keys: R to reload, C to crouch, the wheel to change guns. The
game's actions (global\xbbtnmap.csv): CROUCHTOGGLE is White, CYCLEWEAPONSFORWARD the d-pad's down, and there is no
reload (it reloads when the clip runs out). On foot White is now C (crouch) and Black F (wall cover, was C; White was
F); in play with free aim each wheel notch presses the d-pad's down, either way, the game having no previous weapon
(src/common/menu_mouse.cpp). The saved settings keep only keys changed from these defaults. Headless: a notch each way
went SIG 552, P99, MP5K. README's keys. R to reload: needs the gun's own reload found (next). Smoke OK.

### 2026-11-07 - Free aim: the view raised so the crosshair sits higher (branch strafe-b)

Harry on 2d0c95f: the height while strafing fixed. Asked: the crosshair sits low (a head shot means aiming up); bring
it up. The view is drawn from the camera's place and what it looks at, not from the follow camera's +0x90 (an offset
there changed nothing, checked headless); so the camera info's pitch (0x8D960 out +0x10) is raised by aim_raise
degrees (new setting, default 6, F1 and PC Settings' Mouse 2: Aim height), with the shoulder's blend, so only while
free aim plays. Shots and the rest read the camera's own angles (+0xD0), so the shot's aim (0x153CD0), its line
(0x153BE0), his arms' pitch (0x14A740) and the stance's aim point take the same raised pitch (ViewPitch), and the
crosshair in the middle stays where shots go. Headless at 10 (EON_AIM_RAISE): the view looks higher, Bond lower in
the frame. Smoke OK. Next: Harry.

### 2026-11-07 - Mouse look: the view's height held while Bond moves (branch strafe-b)

Harry on 912d821: "Fantastic. The gun no longer disappears." Now: strafing while aiming, the aim drops lower on the
screen, almost forcing leg shots. The camera's update eases its height (+0xD0) back to rest while Bond moves and the
stick's height is still (0x1D2DC0: the stick's y zero and his left stick moving), which with the mouse is always.
Headless (the view raised to 24.8, then strafing with the keyboard flag kept: KEYS last in the harness's press, as a
stick token alone counts as a controller): 24.8 to 0.6 within a second. Now while the mouse plays (camera_follow off)
the camera holds the height the mouse sets (clamped to the game's 70): each update starts from it plus a correction,
which grows by what the update took off (at most 15). Headless: held at 24.8 through the strafes (a 1.2 degree dip
for one update as each starts; the correction about 1.3, back to 0 at once when he stops). Smoke OK. Next: Harry.

### 2026-11-07 - Strafing: the gun turns with him (branch strafe-b)

Harry on 85b4a78: WASD after a turn right; "a flick of the mouse whilst aiming shows the weapon delayed in catching up
to Bond's hands" (his video, 240 frames a second: the gun a little off his hands for a few frames of a flick). Free aim
turns Bond to the view after his update by rotating his matrix; the game had set the gun from his hand in that update,
before the turn, and the game's own turn is gradual, so on a flick the turn is large and the gun was left behind. The
held gun's rows (+0x70) and place (+0xB0) now turn about him by the same angle. Headless: no crash, no error. Smoke OK.
Next: Harry.

### 2026-11-07 - Strafing: WASD after a turn, and the gun a frame late (branch strafe-b)

Harry on a64cecb: "So much better! The gun no longer floats", but the gun is slower than the mouse, and after aiming
and turning, W, A, S and D all move him forward. Forward: the second facing call (0x16D4E0, the action's +0xD0) is the
direction the steps are measured from (0x1641B0), so setting it to his facing made every step forward; it is dropped,
0x16D490 (the body's, +0xC0) kept. Headless after mouse turns: left and right +90 and -90 from his facing again, his
facing still the camera's. Slow: traced each frame (the follow camera's heading, the camera's +0xD4, Bond's yaw, the
gun's direction): his yaw a frame behind the view and the gun 4 to 5 degrees off it, as at rest; the camera takes the
mouse's turn after Bond's update, so he faced the view a frame late, which a quick flick (10 to 30 degrees a frame)
shows. His facing now adds the turn still waiting for the camera (eon::mouse_turn). Smoke OK. Next: Harry.

### 2026-11-07 - Strafing: the floating gun found and fixed (branches gun-trace, strafe-b)

Harry: investigate the gun. A diagnostic (gun-trace 101bfa6: the held gun, [[Bond +0x274] +0x10], its +0xB0 in Bond's
frame twice a second, with his stance, facing and the camera's heading) on his PC with the P99: the gun held its place
in Bond's frame, but in the locked stance his facing stopped following the view (yaw 92 while the camera was at 137);
it floated wherever they differed and came back when he looked straight ahead. In that stance with no lock 0x171500
sets no facing, so each update the game turned him back to the facing he had as the stance began, after which free
aim turned him to the view: body, arms and gun parted. Now before his update, while he aims in it, the game's own
facing is set to the camera's heading (his action's 0x16D490 and 0x16D4E0, the latter without its third argument,
which would also set the strafe's +0x17C), as 0x171500 does toward a lock. Also free aim's aim (0x153CD0) now goes only
to a gun's shot (0x180CB0, returning to 0x180D24), as its muzzle already does. Headless (aim, mouse turns, strafes):
his yaw within a degree of the camera's through each turn (before: held), the gun 10 to 14 forward, 12 aside and 61
to 63 up throughout. The diagnostic removed. Smoke OK. Next: Harry.

### 2026-11-07 - Strafing: the floating gun, stopped after three attempts (branch strafe-b)

Harry on 0fabb1b (log 07:35, screenshots): the gun still floats beside Bond, off to one side and not on the view's
line, his hands up by his face. Three attempts at the gun have not fixed it: the locked stance held while aiming
(006a9b3: his arms on the aim, better, the gun still apart), the lock's point +0x1190 kept along the view (6a9d607:
the gun turned to the aim but floated on its line), and the muzzle on the view's line only for the shot (0fabb1b:
not the cause). His first strafe video, before any stance change, already had the gun leaving his hand, so it comes
with the strafe itself, the lock's, which most likely places the gun from a lock target we do not have. Stopped as
the rules ask. The strafe's movement itself works (Harry: much better; W, S, A and D restart cleanly). Next, if
Harry wants it: find what places the gun, by watching the gun's own matrix in a real lock's strafe and in ours
(headless, numbers against the hand, no picture needed), instead of guessing.

### 2026-11-07 - Strafing: the gun drawn in his hands again (branch strafe-b)

Harry on 6a9d607: the gun now points along the aim but floats in front of Bond on the view's line, his hands by his
head. Free aim gives his muzzle (vtable +0x1A4, 0x153BE0) as a point on the view's line for the shot; the locked stance
also draws the gun there. It is now given so only to a gun's shot (0x180CB0, its call returning to 0x180DE7); every
other asker (some twenty) has the game's own. Headless: no crash; the frames could not show it. Smoke OK. Next: Harry.

### 2026-11-07 - Strafing: the gun follows the aim in the locked stance (branch strafe-b)

Harry on 9e3642b: still some oddities; his screenshot: Bond turned with the view, the gun left floating where he aimed
before. In the locked stance (0x12) his arms and gun take the lock's point +0x1190, which with no lock was never
updated. Now while free aim aims with no lock it is kept 2000 units along the view (the camera's +0xC0 position and
+0xD0/+0xD4 angles, as the shots' line). His log's 26 strafe restarts: one at each change of push, none in a burst.
Headless the frames could not show the gun (the camera mid-turn); no crash. Smoke OK. Next: Harry.

### 2026-11-06 - Strafing: a fresh strafe on any change of push (branch strafe-b)

Harry on 70f1e7e: sideways after W or S right now; forward then back (W then S) still catches. The restart now covers
any change of the push's group against his facing (forward under 45 degrees, sideways to 135, back), at most one
in 0.2 s, with a log line each (the first 50). Headless (W, S, A in turn, three times, right button held): one restart
at each change (forward to back, back to sideways, sideways to forward), no crash. Smoke OK. Next: Harry.

### 2026-11-06 - Strafing: a fresh strafe as the push turns sideways (branch strafe-b)

Harry on 006a9b3: much better, but now and then strafing left moves him forward: after moving forward or back, not
from standing. The strafe picks its step by the push against his facing (0x1B2C40: under 22.5 degrees forward, over
157.5 back, else a diagonal whose side depends on the step before, 110 or 70 degrees: 0x1B2B60), and a key push is
exactly 90, at that boundary; it carried on from the forward or back step. Now as the push turns from forward or back
(within 45 degrees of either) to sideways, the strafe's check says no for that update, so the next one starts a new
strafe, as from standing. Headless: no crash, no error (the movement measures there are spoiled by the walls of the
spot). Smoke OK. Next: Harry.

### 2026-11-06 - Strafing: the gun stays in his hand (branch strafe-b)

Harry on 1f49772: "Nearly got it! Smashing", but the gun clips out of Bond's hand as he moves (his video: the gun arm
drops and swings in some frames). The steps are the same animations as a lock's (0x1B2950: by direction, the weapon's
grip, vtable +0x154, and kinds 0x13/0x14); what the lock has and this had not is the locked stance, action kind 0x12,
which keeps his arms on the aim. Now while he aims it is set as 0x159458 does (action vtable +0x34, 0x1711E0, (0x12,
1), with +0xD70 bit 0x20 around it) and back to 0 when the button lets go; his stance chooser 0x1519E0 dropped it each
update for want of a lock (0x1519A0: +0x1275), so while he aims in that stance with no lock it is left out. Headless
(KEYS+CLICKR with a direction): kind 0x12 held through the strafe, his steps as before; one change to kind 3 came
from elsewhere (0x23D4E0, likely a hit). Two frames show the rifle across him while stepping. Smoke OK. Next: Harry.

### 2026-11-06 - Strafing while aiming works headless: traced against a real lock (branch strafe-b)

Harry: keep working on strafing, by finding the difference. A trace of the strafe's check and its animation switches
(0x1B2C40, 0x1B1D30) in free play, a real lock's strafe against attempt 2's: the real one switches to a step animation
after its first check; ours never did. The step is picked from the way he goes (action +0x17C) against his facing;
in the real one +0x17C follows +0x10B8 (the stick on the camera's heading), in ours it stayed where it started,
because 0x171500, which sets it, returns first while he aims. Now the check sets +0x17C from +0x10B8 while free aim
aims, with attempt 2's strafe and its answers. Headless (EON_FREE_AIM=1, KEYS+CLICKR with a direction): right 467
units along the camera's right with his facing at 90 to 83, left 400 units at about 120 a second facing 116, no
crash. Smoke OK. Next: Harry on Windows.

### 2026-11-06 - Strafing while aiming stopped after three approaches (strafe-a kept as a branch)

Harry on strafe-a (6139033): "None of the movement buttons move" (log: no errors, the strafe code has no log lines).
Answering the scope's view (action +0xA4) put him under the scope's rules, where he stands to aim. Three genuinely
different approaches have failed: the strafe state built while aiming (he stood), with its target and aiming checks
answered (steps logged, no movement on screen), and the scope's strafe (no movement at all on Windows). Stopped, as the
working rules ask. free-aim-2 (8226bb9: the crosshair while aiming, no strafe code) is the build to play; strafe-a is
kept only for its record. What I think is happening: the lock-on strafe moves Bond about his target's position, so
it needs a real point to circle; the scope's strafe holds him for aiming. The one way left is a stand-in target (a
point far along the view) that the strafe and his facing read as a lock: larger, and it touches the lock-on code that
enemies' targeting shares. Needs Harry's decision. Findings in FINDINGS.md (Aiming).

### 2026-11-06 - Free aim: strafing while aiming stopped after two approaches; the code back out (branch free-aim-2)

Harry on 3fa074d: "No side steps at all", though its log has the strafe chosen and its check stepping for 2 s on A and
1.8 s on D (the a3ebb1f crash before was my log line reading ecx after the call). Two approaches, neither moves him:
the strafe state built while aiming (he stood), then its target and aiming checks answered too (it steps, he does not
move). The lock-on strafe most likely moves him about his target, here himself. Taken out again: free_aim.cpp is
2770a93's (the crosshair while aiming stays). The findings are in FINDINGS.md (Aiming). What is left would be a stand
in target the strafe can circle (a point far along the view): an object the game reads as a character, so a larger
and riskier change; or leave A, D and S as the game's run with Bond facing the view. For Harry to choose. Smoke OK.

### 2026-11-06 - Free aim: strafing while aiming (branch free-aim-2)

Following the entry below: the strafe state's own check 0x1B2C40 keeps it each update only with a lock target (vtable
+0x170) and aiming (vtable +0x14C, 0x14B010), and there picks one of its eight steps from the stick; without them it
stood. Now while the right button aims: 0x1BC740 builds the strafe as its branch at 0x1BC841 does (not on ladders and
the like: actions 0x15 to 0x18, +0xE28 5), and during 0x1B2C40 alone +0x170 answers Bond himself (only tested for
non-zero there) and +0x14C yes. Headless in free play (free aim forced, KEYS+LSR): state 0x3BA, he moves (some 300
units a second) and keeps facing the view; two frames show him facing in with the gun up, beside a pillar. Not seen
headless: the sidestep's animation and direction against the view, S stepping back. Smoke OK.

### 2026-11-06 - Free aim: the crosshair while aiming; strafing while aiming, first look (branch free-aim-2)

Harry on ea0ef22: "much better". Wanted: the crosshair only with the right button (done), and A, D and S to strafe
while aiming, as with a lock. Found, headless in the training level's free play (.local/strafe.sh: the tutorial's
steps through the run folder's cmd file; Bond's object dumped every 15 updates, EON_DBG_DUMP, not kept): his movement
state +0x14AC is 0x3B9 running (he turns to where he goes) and 0x3BA strafing (he faces the target, yaw -108 to -117,
moving sideways and back). 0x1BC740 chooses it as he starts to move: in the firing stance (action kinds 1, 0x12, 0x13)
it strafes only with a lock target (vtable +0x170, 0x1510F0: +0x127C when +0x1274), else it runs unless his action
allows (vtable +0xA4); its strafe is 0x99970 (0x64 bytes), 0x1BE9A0 (thiscall, Bond), 0x99F10 (on +0x1C, 0x104).
Building that strafe while aiming (tried, not kept): the state is 0x3BA but with no target he does not move and his
facing jitters 8 degrees; the strafe moves relative to the target. Next: give the strafe something to face (a point
ahead along the view), or move him sideways in the run state facing the view. Smoke OK.

### 2026-11-06 - Free aim back, on the direct camera (branch free-aim-2)

Harry: move on to free aim. The parked work (d318c3f: shots to the crosshair, Bond facing the camera while a mouse
button is held, the shoulder view, the right button's zoom, torso pitch, quick clicks) restored from 2868200's revert:
free_aim.cpp, the free_aim setting (on), R to lock on, the crosshair drawn each frame, the fire input held for the
stance. Its two hooks that main now has elsewhere are folded in rather than doubled: the chase camera's boom moved with
Bond (now called from src/game/camera.cpp, and also whenever the mouse plays with camera_follow off, so a sidestep
does not turn the view: issue 6's point 1 in full) and the camera info's zoom and shoulder (called from src/game/fov.cpp
after the field of view). Headless with EON_FREE_AIM=1 in the last mission (mouse, strafing, right button, a shot): no
trap, no crash. Smoke OK. Left from the parked work: leg animation while strafing, the shoulder camera's wall test,
quick clicks unconfirmed. Next: Harry on Windows.

### 2026-11-06 - Mouse look on main

Harry on 063dc2b (the VM's build): "Mouse movement is much better", aim sensitivity works. main fast-forwarded to
mouse-look (European and USA smoke OK). Issue 6's points 1 to 4 covered; the lock's dot under the controller's Y
inversion (point 5) and the scope's own invert are left. Next: free aim on top of the direct camera (branch free-aim:
its camera info and mouse hooks to be merged with src/game/fov.cpp and src/game/camera.cpp, not taken whole).

### 2026-11-06 - Mouse look: left and right the game's way round (branch mouse-look)

Harry on 7b79d9b: quick and slow turns now agree ("works better"), but left and right are reversed. Headless, the stick
held right lowers the heading (then runs on for some 4 s); the mouse's turn raised it, the orbit and the heading alike
(1d0a210 too, its trailing view hid it). The mouse's turn is now negated: mouse right lowers the heading by the counts'
angle at once (24.8 degrees for a 0.5 s burst), as the stick does without its run-on. Smoke OK.

### 2026-11-06 - Mouse look: the view turns with the orbit (branch mouse-look)

Harry on Windows (the VM's build of 1d0a210): "functionally great", but a slow turn and a quick one over the same
distance end differently. The update eases the view's heading (+0x94) after the orbit; the stick's own turn rotates
both together (0x1D2E9F), the mouse's turned only the orbit, so a quick move trailed. Now the heading turns by the same
angle. Headless, a burst of 24.0 degrees: the heading +23.4 as the mouse stops, +23.3 0.6 s later (before: some 7
degrees more after it stopped). The stick ignored while walking: only at state changes (logged), so the mouse does
not fall back to the stick there. Smoke OK.

### 2026-11-06 - Mouse look on foot: the camera turned directly (branch mouse-look; issue 6)

Issue 6: the mouse far too fast (1 cm spins the view), one sensitivity for the camera, the lock's dot and the scope,
moving turns the camera, the invert option confusing. Measured headless (Harry's last mission save): the camera in
play (0x2E26BC) orbits Bond in 0x1D1C70; the stick sets a turn speed (+0xCC, height +0xC8) that eases toward it, so a
stick or a mouse fed into it turns on after it stops (the yaw past 180 degrees in a second, then slowing over seconds).
Now src/game/camera.cpp turns the orbit (+0x80 about Bond's +0x70) and the height (+0xD0) by the mouse's counts before
the update, 0.04 degrees a count at 100% (an 800 dpi mouse: 32 degrees an inch), and holds back the swing behind Bond
(+0xB8/+0xC0/+0xC4) while the mouse plays unless camera_follow. When the update ignores the stick (its own checks:
states 0x3CF, 0x3D0, 0x3BD for 2 s, aiming, Bond +0xD04/+0x10F3: locked on and the like) or another camera mode runs
(the scope), the mouse goes to the stick as before, scaled by the new aim_sensitivity. Headless: mouse right 2 s at
1200 counts a second turned 95 degrees (96 expected) and stopped (a few degrees' settle as the camera eases to its
place); left 46 (48); mouse up looks up; strafing and walking on the keyboard kept the yaw. PC Settings has a Mouse 2
page (Aim sensitivity, Camera follows movement), F1 both. Smoke OK. Not covered headless: lock-on and the scope with the
mouse, the feel on a real mouse. The mission's start fly-around and other modes (0x2E1788) spin the follow camera
headless with no mouse; seen before this change too.

### 2026-11-06 - Field of view: scaled in the camera info (branch fov-fix)

Players: fov_percent changes nothing. Confirmed headless: the training yard at 100% and 150% the same picture, frame for
frame. The hook scaled 0x61080's angle argument, which in the level only some culling reads (0xF6170's tests, 55
degrees, every frame); the drawn view starts from the camera info, as free aim's zoom found on 10-30 (that hook went
with free aim to its branch). Now fov.cpp scales the camera info's field of view (0x8D960, out +0x30, a factor, 1 in
the yard) and 0x61080 keeps only ultrawide's widen factor. Headless at 150%: the yard clearly wider (more sky, floor and
buildings at the same moment). Smoke OK. Note: branch free-aim hooks 0x8D960 too; unparking it means one hook for both.

### 2026-11-05 - 1.1.0 published

Harry published v1.1.0: EoNLauncher.exe, EoN-PAL-package.zip (75,957,628 bytes, sha256 857dfa33...c009) and
EoN-USA-package.zip (75,957,588, ab310073...abdf) with their .json. Downloaded here: each zip's sha256 and size match
its .json, and each holds its own release's configs (eon/game/driving vs usa_*), so the two are not one package twice.
Harry: updating a 1.0.3 install to 1.1.0 works. Next: EoN main to the fork's main once the all-games candidate
(target-key fix and the package quote) is merged.

### 2026-11-05 - Release 1.1.0: the prebuilt packages

Harry on his PC (Ryzen 7 5800X3D, RX 7900 XT), from clean checkouts of prebuilt: both packages built, installs
through the launcher "all working". The European disc (media check patched): the package beside the launcher, unpacked
in 1.2 s, 130 files compiled 16 at a time in 37.2 s, 38.4 s in all; the game skipped the intro logos, played on foot
and in a driving mission (driving.xbe relaunched at 60 frames a second), and closed with exit 0. main fast-forwarded to
prebuilt (sdk eon-package-quote f9112ac, the fork's all-games candidate holds the same fix), tag v1.1.0: a draft, for
Harry to attach EoN-PAL-package.zip, EoN-USA-package.zip and their .json, then publish.

### 2026-11-05 - The first EoN package (USA, from the VM)

The VM on fe0ae8f: release-package.bat wrote EoN-USA-package.zip, 66,130,063 bytes (sha256 d7b197c2...a648), 46
entries: EoN.exe, EoNDriving.exe, the VC runtime and d3dcompiler_47, compiler\ (clang, lld-link, xbe_recomp, the two
import libraries, configs, headers, XDK layouts); no EoN.dll, no xbe, nothing generated. .gitignore takes *.zip.json
(the package's .json showed as untracked). Next: Harry's packages from a European and a USA checkout, and an install
through the launcher.

### 2026-11-05 - The VM's DLL build of prebuilt; the package script's quote

The VM (USA disc, 91ec44b): build.bat built EoN.exe, EoNDriving.exe, EoN.dll (10.0 MB), EoNDriving.dll (12.4 MB) and
compiler\ (141 MB), eon_release.txt USA, no DLL import or export errors; a 2 minute WARP run, exit 0, no crash dump.
release-package.bat stopped at once: the SDK script's runtime check printed %VSDIR% unquoted inside a block, and the
VM's Build Tools under Program Files (x86) closed it with their ")". sdk eon-package-quote f9112ac (c67a3b3 plus the
quote) is taken here; the fork's main has the same line. The WARP run still showed the EA logo at 2 minutes with
skip_intro on, at about 15 frames a second: to look at on a GPU.

### 2026-11-05 - The prebuilt model (branch prebuilt)

Harry: ship an update with the latest fixes and the prebuilt launcher. As Agent Under Fire did: on Windows each
program's code is a DLL built on the player's PC (`XBE_GAME_DLL`, set before the SDK is included, so the disc
detection moved above it), `library` in the four hand configs (EoN.dll, EoNDriving.dll), `XBE_GAME_CONFIGS` the
release's five configs, game.json `packages` by default.xbe's SHA-1 (the four European ones share
EoN-PAL-package.zip, the two USA ones EoN-USA-package.zip), release-package.bat naming the package from
eon_release.txt (written at configure), a tag making a draft release. No X86_EXTERN_FUNC then X86_FUNC of one function
in any source (AUF's DLL error). README's launcher steps and v1.1.0's notes for the package flow. Smoke OK here (the
harness links the code in); no Windows DLL build yet: next the VM's build, then Harry's packages from each disc.

### 2026-11-05 - README: the wipe moves

Harry: the wipe's slider did not move. It was a still image with a line; PGR2's is an animated WebP. Now 72 frames
at 1200x502 (about 600 KB): the divider eases from all off to all on and back, with a pause at each end.

### 2026-11-05 - README: graphics settings compared

Harry's 3440x1440 screenshots from the start of Train Chase (.local/win/screenshots, not committed) made into three
WebP images in docs/img: a half-and-half wipe of all off against all on, close-ups of the roof struts and the railing
(off, MSAA 4x, SMAA or FXAA, render scale 200%, enlarged three times) and of a concrete wall (sharpening off, 50%,
100%, all on, enlarged twice), about 120 KB together. README has a "Graphics settings compared" section under
Features in PGR2's style, and Sharpening in the Graphics list. No code changed.

### 2026-11-04 - The reconciled SDK on Windows; main takes it

The VM (no GPU) built interp, USA chosen, and the launcher, with warnings only; EoN.exe ran 2 minutes under WARP with no crash. Harry from the VM's share on his RX 7900 XT: with high_fps off, Train Chase steady at about 60 (one 222 ms frame at 81 s), 15 targets made in 95 s, no errors. With it on (branch interp): drastic distortion and about 32 a second, with the small driving targets (512x512 to 64x64) made again about
400 times a second, the same memory at two sizes (colour targets are keyed by memory, depth targets also by size). So that comes with the in-between frames, not this SDK. main takes sdk-reconcile (sdk eon-reconcile c67a3b3); interp stays a branch.

### 2026-11-03 - The SDK reconciled with the fork's main

The F1 overhaul session merged the fork's main (97b1654) into EoN's line: sdk eon-reconcile c67a3b3 (keeps the Wine shader fix, blended frames on Direct3D 12 only, Option::choices). antialiasing is now msaa, fxaa and smaa: PC Settings' Graphics page has MSAA and Edge smoothing (Off, FXAA, SMAA), and each page now holds 4 (Pause in background and Smooth slow motion on Driving and HUD, Keyboard play on Mouse). New SDK options (sharpening, the scaling filter, world textures and others) are in F1 only.

### 2026-11-03 - README: Linux and d3dcompiler_47

The Bazzite player installed d3dcompiler_47 with protontricks: it stopped on a loading screen until a rebuild (they had tried other protontricks changes too), then plays (a photo of the tutorial). README Troubleshooting has the steps, as unsupported and reported working. The shader fix (93f9f92) is unreleased; it is not yet tested drawing under vkd3d itself.

### 2026-11-02 - Under Wine's shader compiler (a Bazzite player)

A ROG Ally X on Bazzite, Wine 9.0, USA disc, v1.0.3: reported as crashing; the logs show no crash but every game vertex shader failing, 47:51 E5000, 0 pipelines, on both renderers. Line 47 is ilu_rsq's 1.#INF, which vkd3d has no syntax for. Built vkd3d 1.10 from winehq, the player's error reproduced exactly. sdk: the largest float in its place (rsq of 0 and log of 0).
With vkd3d 1.10: the tutorial's 27 shaders, Train Chase's 38, the 11 built-in entry points compile; DXC passes the 6 checked. .local/vkcheck.sh runs a dumped folder through it. Not known: that vkd3d's output draws right on the player's device, and that 1.10 is what their Wine has; a Windows run of the changed shaders. The fork's main has the same literal.

### 2026-10-31 - Release 1.0.3

Harry on Windows: the button stutter, slow motion on both renderers (the fade on Direct3D 12, the steps on Direct3D 11) all fixed; "Push the patch." Notes in docs/releases/v1.0.3.md; tag v1.0.3. Open: why Direct3D 11's kept picture is black; reports of a crash at the menu and on selecting Battle in the Big Easy (no dumps yet);
the SDK merge from the fork's main and the settings comparison for the README, next.

### 2026-10-31 - Button pictures drawn on a thread: the hitch when they first show

Harry: a stutter every time the buttons load as he approaches a vehicle. Measured headless: ButtonPictures stood the game's thread for 158 ms (Redraw 157, the sharp picture above all), his logs' 134 to 145 ms frames. Now a thread of its own draws from a copy, and the bind after it finishes writes the result: the worst bind 0.67 ms.
The last pictures show for about 160 ms until then. Seen headless on the menus' DXT3 atlas; the driving P8 atlas and a Windows run not yet. Next: Harry's vehicle approach.

### 2026-10-31 - Slow motion blended: Direct3D 12 only

Harry: with the one pass mix the flicker is fixed on Direct3D 12 and still there on Direct3D 11. The logic and the shader are the same in both, so the fault is in the Direct3D 11 path; reading it did not find it, and it has no GPU here. Blending is taken out of Direct3D 11 (d3d11.cpp as before), which shows the steps. His Direct3D 11 log and video with the mix (before this): frames blended logged, brightness 83, 46, 83, 46 at weights 0.5 and 1: still the new picture over black. To take up: read back both kept
textures there and log their brightness, to see if the last one really is black.

### 2026-10-31 - Slow motion blended: black flicker, attempt 2

Harry on Windows: black flicker. His recording: brightness repeats 48, 83, 112, 132 in step with the weights (0.25 to 1), no trace of the last picture, so the new one faded in over black. Each shader has its own key, so it was not the wrong shader; the cause in the two passes is not found. Now one pass reads both
pictures and mixes them (psmix), no blending over the target. If it still goes dark, the kept picture itself is black. The log names the blend's first use. Attempt 1 of 3 failed; after 3, drop it.

### 2026-10-31 - Slow motion blended (driving)

A player's report and Harry's recording of The High Road: choppy slow motion. Measured: the picture changes 60 times a second in play and 20 in slow motion, the frames presented on time. The game runs fewer ticks and nothing moves between them. The
Xbox video Harry gave steps too (25 a second falling to 17, identical frames), but the drop is far smaller. Setting slow_motion_blend (on; PC Settings, Graphics 2): the renderers keep the last two pictures and fade each new one in (sdk: Surface::blend, d3d::SetFrameBlend, psfade, HoldFrame). The weight is set in
the drawing task 0x72410: the swap is inside the scheduler, so after it would be a frame late. Traced headless with slow motion forced at 0.4: presents get 0.33 (new), 0.67, 1.00 with each tick. FXAA is off while blending. Not seen: the picture itself, on a GPU; the driving exe only. Not on main until Harry has judged it.

### 2026-10-31 - Driving stutter: the library lock stood for 100 ms at a time

Harry's Train Chase log (Windows, D3D11, 60 fps driving): frames of 54 to 181 ms, 0 shaders compiled, and the once-only line "waited 100 ms for the library". Measured headless over 95 s: 10 waits of
exactly 100 ms, all the periodic update 0x23F4E0, each with another thread holding the lock exactly as long (in 0x23E420 or 0x23F4E0): each stood waiting on the other until the timeout. That lock came
with the crash fix of 2026-10-28. The update now returns when the library is busy, as its own check did on the console. 150 s of Train Chase: no timeout, no crash. Not shown: that this is all of Harry's stutter; the first 10 s (132 of 463
frames over 25 ms, loading included) is not explained. His XBE_PERF and XBE_FILES_LOG did not reach that run (no such lines). Next: his Train Chase rerun.

### 2026-10-31 - PC Settings: one line a row

Harry: still hard to navigate, wants the text smaller, like the Options screen's links. The main menu's screen: each row one line, "name: value", at 80% (the description's scale),
30 apart, the arrows on that line and wider. The pause screen is unchanged.

### 2026-10-31 - Media patched copies of every disc (issue 12)

A player's USA image was refused: default.xbe e0e44575, which is the USA disc with the media check patch (0x539A3, JGE to JMP; flipping that byte gives exactly that hash).
Accepted now, with its driving.xbe (0x2561A8, 64220c17), and the Fr/De disc the same way (5fa988c4, f9aecc24): launcher, CMake's USA choice, the runtime's list, README.
The driving and Fr/De hashes are computed, from the same one byte; no such copy seen.

### 2026-10-31 - PC Settings: less cluttered; Windows tests pass

Harry on Windows: main menu, saving, display, pause menu, Italian, Italian in a driving mission and the F1 dropdown all work (not the French/German disc). His
complaint: the screen is very cluttered. The main menu's screen: no "Page" label, the settings at Audio Settings' spacing (46, was 40).

### 2026-10-31 - README: free space

Harry's decision, through the PGR2 session: about 3 GB free, not counting the game files (15 GB before), in both places, as PGR2's README has it. Not measured
on EoN, which has two xbes and over twice PGR2's generated code (218 MB against 95 MB on Linux); check against a real first build.

### 2026-10-31 - PC Settings in the pause menu

Harry: yes; the row names' translation waits. The pause Options tab has a PC Settings row on Controller's line (below the volumes it hit the help line). It
opens an edited copy of pm_options.fng, as Audio Settings does not load in a mission: first row the page, seven settings a page, Controller's row
Back, the volume sounds the ordinary click (the main menu's screen too). Row names shortened to clear the arrows. Seen headless: Europe, the row, the screen, pages, a value, Back, reopening, Start back to the mission; US, the row, the
screen and Start back. Not done: driving.xbe's pause menu (its package and code are its own). Windows not run.

### 2026-10-31 - Launcher: MinGit's busybox edition

From the PGR2 session: a PGR2 player's builds stopped at `git submodule` (MinGit's script under MSYS2's sh, forks dying 0xC0000142); the
busybox edition fixed it on that PC (Harry's report). Same version here; the download's size and SHA-256 checked. Not reported on EoN,
not run on Windows here. Launchers read this file from main at each build, so each player's reinstalls Git once.

### 2026-10-31 - PC Settings in the game's menus

Harry: "PC settings too". src/game/pc_settings.cpp: Options' unused third row opens a new screen, an edited copy of Audio Settings
served by the package loader (five rows, the first turns the page; Game, Driving and HUD, Display, Graphics, Graphics 2, Mouse). Left,
right and accept step a value, saved at once as the F1 window's are. Package helpers moved to src/game/fng.h. Seen headless: Europe and
US, Options with the row, the screen, values changing in the log; Back to Options. Not seen: the Fr/De disc's menu (that run ignored
the save and played the tutorial; if its package differed it is left as it is and logged), Windows (Resolution's list, the display
changes, the settings file). Row names are English; the Options label and title are translated. Idea: the pause menu has an Options tab.

### 2026-10-31 - Language setting

Settings window (F1): Language, a dropdown, at the next start (EON_LANGUAGE headless). default.xbe's set-language function
and its screen's check are hooked; sdk: Option::choices. A US smoke set to German passed but ran without STRGER.VIV or
movies\ger: a later reading of the list names languages the disc has no files for. So the first reading decides, and is
logged. The first driving hook is gone: driving's list always names all 8, and it takes the language from the launch data.
Measured at the tutorial, frame 10800, no traps: Fr/De set to German "Kampfgrundlagen 3",
Europe set to Italian "Combattimento di base, fase 3", default "Basic combat, step 3". Set to German on Europe and on US:
the game's own choice, chatter\eng, smoke OK. Not proved: the language reaching a driving mission (Harry's Windows check).
Next: the same setting in the game's own menus.

### 2026-10-31 - Free aim parked; main is v1.0.2's code again

Harry: park free aim and improve the latest release. main's src and README are back to v1.0.2's by a new commit (nothing
rewritten); the notes stay. All the work is on branch free-aim (d318c3f): shots to the crosshair, the stance, torso pitch,
sidestepping. To take it up: merge that branch. Left then: leg animation while strafing, the shoulder camera's wall test,
quick clicks unconfirmed. Open reports on v1.0.2: choppy slow motion (The High Road; the 60 fps patch a suspect, not
proved), crashes at the menu and on selecting a level (logs and version asked for).

### 2026-10-30 - Free aim: sidestepping, quick clicks, a closer camera

Harry on 3ad4c48: gun placed right (clips a little), not every left click registers, A and D move the gun. Measured with a
position and yaw trace: his legs moved, with RT as with the right button, but the view swung (yaw 90 to 148), and he, facing
it, turned on the spot. The chase camera (class 0x2E2694, update 0x1D1C70) is a boom on a spring: its position +0x80, its
heading the line from there to him. Hiding his velocity from it did nothing. While a mouse button is held its position now
moves by what he moved: the same strafe, yaw 90 to 99 and 80 units sideways. Clicks: a quick click's press came with the
button up and was blocked: shots are real for 200 ms after a left press, the release 40 ms, the fire input held across the
button with no gap. The shoulder 38 to 28, the zoom 80% to 90% (the shift has no wall test of its own). Smoke OK on both
releases. Not known until played: leg animation while strafing.

### 2026-10-30 - Free aim: firing while aiming, punches, the torso's pitch

Harry on 34d1490: stance right, gun off position, no pitch, Q and E moved the gun, the left button did not fire while the
right was held. Measured: 0x14A740's check +0xD70 & 6 is never set here (0C000008), so my torso code never ran: dropped.
It then ran but did nothing: +0x114 (0x149D50) applies only with +0xCDC bit 0 (it was 4), now set. Fire: firing needs a
press edge (0x147B30) and the shot's end flag: my block left +0x328 bit 0x80000 unset, so the gun waited and never fired
again; the release, 3 polls, was also shorter than a frame, now 70 ms. Headless, left on right: 32 shots, the SIG emptied
and the game moved to the MP5K; the right alone: 230 calls blocked, no ammo. Looking down his torso leans with it. X and Y
held let go of the trigger (not seen headless). Smoke OK on both releases.

### 2026-10-30 - Free aim: the right button is the firing stance, and his torso takes the pitch

Harry: not the lock's pose, no pitch, nothing while moving; the vanishing objects better. Answering 0x14B010 was no use:
the stance is an action state ([+0x11B0] +0x1AC, kinds 1, 0x12, 0x13, 0x16: 0x161E00), which firing enters with no lock.
Dropped. The right button alone now holds the fire input (GameInfo::pad, eon::aim_trigger) and Bond's gun swallows the
shot (vtable 0x181250). His upper body: 0x14A740 (the wrapper; 0x14A2C0 is not a function of its own) with +0xD70 & 6
goes to the game's, which needs a target, so here the camera's pitch through its table 0x2DD118, then vtable +0x110 and
+0x114. Headless (CLICKR through input::MouseButtons): rifle up and forward standing and walking, ammo unchanged (17),
no traps. Not seen headless: pitch, an empty gun with the right button, a single shot weapon's stance.

### 2026-10-30 - Free aim: the right button gives the lock's stance

Harry: the pose wanted is the one the lock's key gives, and firing with no lock already raises his upper body. 0x14B010
is Bond's "is he aiming" (vtable +0x14C): 0x161E00 or a lock with a target. It answers yes while the right button is
held (free aim playing, no lock). Headless (EON_FREE_AIM=2) the rifle comes up in front of him, no traps; the lock
button held with no target did not do this. The README's keys updated. Smoke OK. Next: Harry plays it, moving too.

### 2026-10-30 - Free aim: background objects vanished while aiming

Harry's shots: objects in the background gone while aiming. The right button's zoom was applied at 0x61080 only, and
0xF6170 builds its frustum (0xE59A0) from the unzoomed angle and the zoomed scales together. The zoom moved to the
camera info (0x8D960 +0x30), the one value they all start from. Headless, aiming, the yard's far enemies, crates and
lamps are drawn (6383 draws a frame; not the same view as without, as Bond moved). Lock button held with no target
(.local/scene_lt.txt): his pose is unchanged, rifle low. Smoke OK. Next: Harry on the same spot; the aiming pose.

### 2026-10-30 - Free aim on foot: shots to the crosshair, Bond facing the camera, over the shoulder

Corrects the 10-27 entry: with no lock the bullet's forward is the camera's, exactly (0.899 0.402 -0.173 both). The
"neither" then came from the tutorial's LT+RT shots, which are locked; the headless shots after the tutorial
(.local/fire4.txt: the steps from vblank 10200, free play by 13000) show it. Enemies were all the earlier shots.
src/game/free_aim.cpp, keyboard and mouse only (input::UsingKeyboard; a controller plays as before), setting free_aim
(default on), EON_FREE_AIM=0/1/2 headless:
- Bond's yaw is his angles' +0x64 (his matrix +0x70 is rebuilt from them each update: writing the matrix alone did not
  stick, measured); written after his update 0x156E50 while a mouse button is held. No shot of the last 300 rejected.
- The camera info 0x8D960 moved 38 units right, blended in, so Bond clears the middle of the view (seen in captures).
  Shots start on the moved line. The right button zooms to 80% (src/game/fov.cpp).
- A crosshair through GameInfo::ui (eon::frame_ui, set from Bond's update, no static registration).
- Only with the follow camera (class 0x2E2694; lock 0x2DCF54, the tutorial's cutscene 0x2E2624), the HUD drawn in the
  last 500 ms, no scope, lock or mounted gun. Lock-on's default key moves from the right button to R.
USA addresses by xbe_port.py. Smoke OK on Europe, and on the USA disc with EON_FREE_AIM=2 (9992 draws a frame, no
traps). Not known until played: how it feels, moving while aiming (no strafe animation: he faces the camera and runs),
cover, the shoulder camera beside walls, hand to hand with a button held. Saved key bindings keep the right button on
lock-on.

### 2026-10-29 - Release 1.0.2

Harry: a US driving mission plays on Windows (driving.xbe's ported config and hooks). Tag v1.0.2 on main with
docs/releases/v1.0.2.md; the release workflow builds the first launcher that knows its version (v1.0.2) and offers
later releases.

### 2026-10-29 - Each game releases the launcher updates itself; v1.0.2 drafted

Harry: each game's session takes launcher-update (fork branch, 0b5ff49) into fork main with the gate and releases on
its own, with its own changelog. Sent to the PGR2, PGR1 and NightFire sessions (NightFire told a private repository
gets no prompt); Forza has no session running. EoN: docs/releases/v1.0.2.md drafted (all three discs, the driving
crash fixes, the Defender warning, the launcher's updates; one manual launcher download first). The tag waits for a
US driving mission on Windows.

### 2026-10-29 - Launcher updates, for every game's launcher

Asked for: launchers that prompt for their own update and for the game's. Harry chose releases as what the game
follows (not main) and a launcher that replaces itself. sdk 603b572 (sdk/launcher, shared): a launcher knows its
version (a release's tag when Actions builds one, from GITHUB_REF_TYPE/GITHUB_REF_NAME, so no game's workflow changes;
else dev); a release launcher asks GitHub's API for the latest release at start and offers a newer one (Update the
launcher / What's new / Later): <short>Launcher.exe downloaded, checked by the SHA-256 GitHub lists, swapped in
through <exe>.old, restarted. It builds the game from its own tag and records the version built in launcher.json; a
game built by another version is offered a rebuild. Checked: launcher_cli latest against this repository (v1.0.1, its
launcher's SHA-256 listed; v1.0.0 offered, v1.0.1 and dev not), the tag clone and fetch commands against the
repository (v1.0.0 then v1.0.1), every launcher file through the mingw syntax check. Smoke OK. Next: the Windows
build on Actions; the same commit onto fork main for PGR2, PGR1, NightFire and Forza.

### 2026-10-29 - The USA release runs on Windows

Harry, with the launcher built from main 368d674 (the v1.0.1 one carries the old release list, so it refused the
USA default.xbe): the USA disc built and plays on foot. Not yet tried there: a driving mission (driving.xbe's ported
config and hooks, the library lock and stream walk among them). Next: a driving mission on the USA build, then v1.0.2.

### 2026-10-29 - The USA release: another compile, ported address by address

The USA xbes are the same game built again (XDK 5659 alike; code and data moved). sdk 98d94c0 adds
sdk/tools/symbols/xbe_port.py: both xbes disassembled (objdump), each instruction normalised (numbers that point into
the image masked, branches by kind), a code address matched by the 12 to 96 instructions from it (and before it when
several places match), a data address by the operands of matched instructions that name it (votes). config/eon.toml
and driving.toml ported whole (--toml): every value moved by one constant, -0x840 on foot, -0x40 driving (the
libraries' shift), none missed. config/usa_game.toml and usa_driving_game.toml are xbe_symbols output for the USA
xbes (--name driving for the second: without it both wrote generated/game). CMakeLists.txt picks the usa_ configs
when assets/default.xbe is the USA one and defines EON_USA; src/common/release.h gives each hook address as a pair
(EON_FN / EON_ORIG / EON_VA, European first), every pair from xbe_port.py and checked by hand: object ids, hashes and
offsets that fall in the image range left alone (quit_item.cpp's FEng ids), the profile 0x31EC50 -> 0x31E148 (the
data around it moves by 0xB08 from 0x31EB10, several votes; the profile itself is reached only through +0x6C).
USA: an NTSC console (pal_console off), its own same_code. In .local/usatest (the USA xbes as assets, the USA image as
the disc, HOST_FLAGS=-DEON_USA=1) both xbes recompile and smoke passes: movies, the training level, 11503 draws a
frame, no traps, the same two warnings as Europe. Not covered headless: the main menu, driving.xbe, Windows.

### 2026-10-29 - The three retail discs: both European ones run, the USA one is another build

Harry's .local/win: redump images of the Europe (En,Es,It,Nl,Sv), Europe (Fr,De) and USA releases. Their xbes
(streamed out of the zips, .local/regions) against assets/: the En disc differs in one byte of each xbe, 0x63C73 and
0x2661E8 JGE where ours has JMP, the media check patch after XapiVerifyMediaInDrive (the runtime answers it 0, so the
same path); the Fr/De disc the same byte plus its header (certificate version 4, signature). The USA xbes differ
throughout (the same XDK 5659 libraries, about 0x840 lower): another compile. A worktree of main with the En disc's
xbes recompiled both (the generated code differs at the patch only) and smoke passed; with the Fr/De image as the
disc (GAME=<iso>) smoke passed too, the game choosing French (the console says English, the disc has none: its
chatter from streams\chatter\fre). same_code holds the six European SHA-1s, the launcher accepts the three
default.xbe ones, README lists them. Next: the console language as a setting; the USA build.

### 2026-10-29 - The same player's second crash: a stream's packet walk outside its lock

Next eon.log (D3D12 this time, v1.0.1): driving.xbe 2 s after its launch, C0000005 reading guest 0x8410921E (past
the 64 MB), thread 14, in 0x24AC20 (from 0x15CE65, a stream reader's loop). 'STRM' (0x4D525453) streams: 0x24AC20
takes a reader's next packet, updating the counts inside the stream's critical section (0x252840 / 0x252850 wrap
RtlEnterCriticalSection / RtlLeaveCriticalSection, ordinals 277 and 294, sound in the runtime) but walking the packet
chain to the reader's next packet after leaving it, while the writer fills packets and other readers free theirs:
a half written size sent the walk off the end. src/driving/stream_walk.cpp runs the whole call inside the section
(recursive, so the original's enter and leave nest). default.xbe has the same code at 0x7C960 (0x7F560 / 0x7F570):
src/game/stream_walk.cpp. Smoke OK (the on-foot hook exercised by the movies and the level). Windows check through a
driving mission with the earlier fixes.

### 2026-10-29 - A driving mission's crash: a library's flag lock raced on PC threads

A player (Ryzen Z1 Extreme, Radeon, D3D11) reported repeated crashes. eon.log: driving.xbe, 134 s into the
driving mission after Death's Door, exception C0000005 reading guest 0x38 on guest thread 14. Return addresses
0x1BF9FF (a call of 0x23E420). 0x23E420 reads [[0x3722B0] + 0x38] with 0x3722B0 null. 0x3722B0 is the current slot
(one of 4, 0x928 bytes from 0x36FE10) of a library at 0x23D460 to 0x240E20, whose 13 entry points shut each other
out with a plain flag at 0x3722C0 (busy -0x12 when set; set, then cleared with 0x3722B0 on the way out): safe on the
console's one CPU, not with the title's threads running at once. src/driving/library_lock.cpp: the entry points
run one thread at a time (a recursive timed mutex; after 100 ms a thread goes in as before, logged once, so a wait
of the library's own cannot deadlock). driving.xbe does not boot alone in the harness (it crashes the same with or
without the change: it needs default.xbe's launch), so the check is on Windows through a driving mission.

### 2026-10-28 - Defender quarantined EoN.exe: no suspended relaunch

Harry's PC, 20:12: Microsoft Defender quarantined EoN\play\EoN.exe as Behavior:Win32/DefenseEvasion.A!ml (a
behaviour model, not a signature). The one thing the runtime does that reads as defence evasion: kernel::Relaunch
(XLaunchNewImage, e.g. on foot to the driving missions) started the next exe with CREATE_SUSPENDED, made the
handover event named after the child's process id, then ResumeThread: the shape of process hollowing. sdk 61c1bc9:
the event is named after the parent and made first, the child gets --handover=<parent pid> and starts normally
(app::StartHandover reads it). Smoke OK (the relaunch is Windows only: to check on the test PC by a mission that
switches exe). The launcher still starts its build tools suspended, to put them in a job before they run; not
flagged.

### 2026-10-28 - Release 1.0.1: the NVIDIA MI6 Training freeze

docs/releases/v1.0.1.md: the fix for the hand-to-hand room freeze on NVIDIA cards (vertex element offsets past
D3D's limit, sdk e703353) and the descriptor slots reused while still read (sdk 72d8bf2), said plainly to concern
NVIDIA cards; the log's new detail. Tag v1.0.1 on main; the release workflow builds and publishes EoNLauncher.exe.

### 2026-10-28 - MI6 Training's NVIDIA hang fixed: confirmed on the L4

ece7840 on the NVIDIA L4 (driver 596.86): D3D12 twice and D3D11 once, each played past the third enemy, which
looks normal; no lost device, no dump. Before the fix every one of about 25 runs today hung there. The diagnostics
added on the way (XBE_SYNC_GPU, XBE_NV_MARKERS with the Aftermath DLL, XBE_SKIP_*, XBE_DRAW_RANGE, XBE_SPLIT_DRAWS,
XBE_VS_EDIT, XBE_KEEP_RELEASED, XBE_SHADER_FLAGS, XBE_DUMP_SHADERS) stay, off unless set; the log keeps the memory
line every 5 s and a line for each pipeline, texture, target and vertex shader made.
Next: Harry's call on releasing v1.0.1; the fix into fork main with the other games' smoke.

### 2026-10-28 - MI6 Training's NVIDIA hang: vertex element offsets past the input assembler's limit

Run 18's draw lines: the third enemy's two draws (735 and 483 indices, 607 and 575 vertices, stride 28) had input
elements at offsets 60172, 60184, 60188, 60196: the title points each attribute 2149 vertices into the buffer, and
the raw path kept those offsets in the input layout, with the buffer starting 60 KB early (77168 bytes = 60172 +
607 x 28). Every working mesh has offsets under its stride. D3D's AlignedByteOffset limit is 2047; NVIDIA GPUs hang
taking the layout in (D3D11 and D3D12 alike, ahead of the draw), others read it. XBE_VS_EDIT=noskin froze too: the
shaders were never it. sdk e703353: AssembleRaw moves each stream's whole vertices' worth of offset to the buffer's start
(the same bytes read; offsets now 0, 12, 16, 24). Smoke OK. Next: the L4 through the third fight, plain.

### 2026-10-28 - MI6 Training's hang: either third-enemy shader alone, edits no help

XBE_VS_EDIT=noprecise,noinf,rcpclamp froze at 37.0 s; leaving out only 384A froze at 36.4 s, only C20D at 52.7 s:
each hang one present after the shaders are first made, so either alone is enough and precise, the infinite
literals and the unguarded reciprocals are not it. Shared: skinning by a0 from an int4 input, four lights, the
NP3 packed normal. sdk 10b3543: the first two draws of every vertex shader are logged with their geometry (topology,
counts, index range, vertices assembled, buffers) and input layout (register: DXGI format / buffer + offset);
XBE_VS_EDIT=noskin forces a0 to 0. Smoke OK. Next: a plain run for those lines, and noskin.

### 2026-10-28 - MI6 Training's hang: the third enemy's vertex shaders

Run 16, XBE_SKIP_VS=384A569ABF6339C8,C20D64B9C2B21341 (with XBE_DUMP_SHADERS=1): no hang, past the third fight, and
the third enemy invisible, nothing else missing. Both are vertex shaders made for program handle 0x27D209 (new
microcode in the same slot) at the third fight: skinning through c[a0+96..98] with a0 from an int4 ATTR3, four point
lights each with ilu_rsq, ilu_lit (exp2 of log2) and an unguarded ilu_rcp of the attenuation; C20D adds a
reflection texgen. No loops; the HLSL is valid. The GPU hangs ahead of their draws (the front end stops on earlier
grid strips, once on draw 0 of a fresh list): the hang comes as the GPU takes in their state, a driver problem with
what these shaders compile to, on D3D11 too (same DXBC). sdk 4a2e47a: XBE_VS_EDIT=noprecise,noinf,rcpclamp rewrites
the generated vertex shaders (no precise, no infinite literals, reciprocals clamped). Smoke OK.
Next: the L4 with all three, then one at a time; each of the two shaders left out alone.

### 2026-10-28 - MI6 Training's hang: two new vertex shaders the present before

Run 15 (plain, logging what is made) froze at 61.3 s, present 3135. Nothing new for 584 presents, then at present
3134 four pipelines (36 to 39, triangle lists, ordinary state) with two vertex shaders seen nowhere else in the run,
384A569ABF6339C8 and C20D64B9C2B21341: the second or third fight brings in new vertex programs, and the GPU hangs on
the next thing it runs. Earlier runs' pipeline counts rose by 2 to 4 at the loss too. sdk 9b01a74: XBE_SKIP_VS=hash,...
leaves out draws with those vertex shaders; XBE_DUMP_SHADERS=1 writes every shader's HLSL to logs\shaders; each
vertex shader made is logged with its program handle. Smoke OK. Next: the L4 with XBE_SKIP_VS on both, and the dump.

### 2026-10-28 - MI6 Training's hang: the first draw of a fresh list hangs

XBE_SPLIT_DRAWS=3000 (each list sent and waited for every 3000 draws) froze at 40.3 s in the second or third fight:
the list before had finished, and the GPU hung on draw 0 of the next, a grid strip, straight after
BeginCommandList. List size is out; whatever the GPU runs once the moment comes hangs. Checked: the viewport is the
whole target with depth 0..1 always and the scissor is clamped; the gamma ramp's copy is well formed. sdk ad5eaf7: the
log names every pipeline, texture and target as it is made and each gamma ramp upload, with the present, to see
what the fight brings in just before the hang. Smoke OK. Next: one plain run through the fights.

### 2026-10-28 - MI6 Training's hang: the third fight, not a timer; runs 11 to 13 void

Harry: the hang comes only once fighting the room's third enemy, never at the first. Runs 11, 12 and 13 (no input
after the 32 s cut) stood at the first enemy and never reached it: their survivals say nothing, and the two entries
above built on them (draws needed, only a whole frame hangs) are withdrawn. Run 10b (facing away) did fight through,
so the view does not matter. Every run played through froze, 10 to 20 s into the room. sdk 25a7d1c: XBE_SKIP_AFTER=f8
starts the skips (XBE_SKIP_STRIDES, XBE_DRAW_RANGE) at the first press of F8, so they can begin once the second enemy
is down. XBE_SPLIT_DRAWS stays a fair test played through. Smoke OK.

### 2026-10-28 - MI6 Training's hang: only a whole frame's draws hang

XBE_DRAW_RANGE (from 32 s, after the room loaded): 0-3300 ran 168 s, 3300- 252 s, 0-4950 153 s, 1650- 197 s, none
hung; every run with all of the frame's ~6600 draws hung by 57 s. The range check sits just before the draw call:
binding, uploads, descriptors and flushes are the same in both, only the draws the GPU runs differ. So no draw is
needed in particular, only enough of them in a list. (Run 6, XBE_SKIP_PS from the start, hung with 3393 draws a
list: those draws were never bound either, so it is not a plain count of draws.) sdk b7e18cc: XBE_SPLIT_DRAWS=N sends
the list and waits for it every N draws, the frame's work the same in smaller lists. Smoke OK.
Next: the L4 with 3000, then 1000.

### 2026-10-28 - MI6 Training's hang needs the draws

Run 11: XBE_SKIP_STRIDES=all XBE_SKIP_AFTER=32 (the room loaded at about 26 s) ran 138 s without a hang, presenting
about 60 frames a second to the end, memory steady. The clears, copies, presents and the room's timed logic alone
do not hang the GPU (Bond standing still). sdk e5073cd: XBE_DRAW_RANGE=a-b keeps only each list's draws a to b-1
(about one list a frame), from XBE_SKIP_AFTER on, to halve the frame's draws until the ones needed are found.
Smoke OK.

### 2026-10-28 - MI6 Training's hang: where it stands after 21 runs on the L4

Facts (NVIDIA L4, every run Hung, Aftermath fingerprint 0x3cbf0f26bce8a45c, DXGI_ERROR_DEVICE_HUNG):
- 35.7 to 72.7 s from launch, 10 to 20 s after the room loads, whatever the view: facing away from the dummy froze
  at 42.8 s. A timed or scripted event in the room fits better than anything drawn.
- D3D11 freezes as well. Dumps: no page fault, no active shaders, no address.
- Where the GPU stops follows the work, not the fault: the first grid pass (3 and 4 index strips, vertex program
  0x27D209, fixed function, a DXT3 128x128 texture) almost always; the next frame's depth clear when the grid was
  left out. With a wait after each list and Aftermath markers, the GPU's front end and DRED agree on one such strip.
- Ruled out, each by a frozen run: the render thread (XBE_RENDER_THREAD=0), CPU/GPU overlap (XBE_SYNC_GPU=1), strides
  28/32/64 left out, visibility tests (never used), the depth compare pass (XBE_SKIP_PS=0027B5B4), anisotropy
  (off), the shader compile (skip, ieee), freed resources (none are ever released; XBE_KEEP_RELEASED=1), a build-up
  (video memory flat at 141 MB, 130 textures, 5 targets). In the code: shader loops, a0 indexing, cbuffer sizes,
  sampler ranges, YUY2 (CPU converted), the shared colour/depth surface binding.
sdk f9eb5c2: XBE_SKIP_STRIDES=all with XBE_SKIP_AFTER leaves out every draw from then on: if the GPU still hangs with
only clears, copies and presents, the draws are out entirely. Smoke OK.

### 2026-10-28 - MI6 Training's hang: not the shader compile; a freed resource?

XBE_SHADER_FLAGS=skip froze twice (40.1, 37.1 s), ieee at 35.7 s, same fingerprint, stopped at grid strips (either
address mode). The dumps show no active shaders: the GPU is held before or outside the shaders, on the simplest draws
and once on a depth clear, on D3D11 as on D3D12, 15 to 25 s into the room. Left unexplored: memory the GPU uses after
it was let go. sdk 67513a6: the 5 s memory line counts every resource released so far; XBE_KEEP_RELEASED=1 keeps them all
(none freed). Smoke OK. Next: the L4 with it, and a run standing in the room facing away from the enemy.

### 2026-10-28 - MI6 Training's hang: the shaders' compilation next

Run 8 froze at 46.1 s; marker and DRED agree on draw 2692, a grid strip with the same textures as its neighbours
(run 7's texture change at the stop was chance). The sampler is ordinary: no anisotropy (off in every run, with
antialiasing off and render 100%), LOD bias -1, linear. The texture lines were empty: a binding memoised for the frame
skipped them (fixed). Checked in the shaders: the one loop (spreadtap) runs only for upscaled targets, absent at
100%; the vertex programs' a0 reads are clamped to c[0..191]. Every stop so far is a draw with vertex program
0x27D209 (the title's own, loaded through the push buffer), on D3D11 as well as D3D12: both take FXC's DXBC, so a
driver compile problem with one shader would hang both. sdk 6c386bb: XBE_SHADER_FLAGS=skip / o3 / ieee compiles every
shader otherwise (kept apart in the shader cache). Smoke OK. Next: the L4 with skip, then ieee.

### 2026-10-28 - MI6 Training's hang: memory flat; the stop at a texture's first draw

Run 7 (XBE_SKIP_PS=0027B5B4, sync, markers) froze at 57.0 s. Aftermath's marker and DRED agree for once: draw
3040.1819 began and never finished, the first draw with texture B005D200 (07780E29: DXT3 128x128, 8 levels; the
grid's) after ten with B005C320. Memory flat every 5 s: video 141 MB of 21827, 131 textures, 5 targets, 37
pipelines, nothing waiting release, all settled 11 s before the hang. sdk f397b0e: each draw note in the report adds
stage 0's texture (size, levels, DXGI format, the present it was made at, its uploads) and its sampler (filter,
anisotropy, address modes, LOD bias and range). Smoke OK. Next: run 7 again for those.

### 2026-10-28 - MI6 Training's hang: not the depth compare pass either

Run 6 (XBE_SKIP_PS=0027B5B4, half of each frame's draws gone) froze at 51.5 s, same fingerprint, the stop again on
the first grid pass. Nothing left out so far (strides, visibility tests, that pass) or serialised (no render thread,
a wait after every list) stops it or moves it much in time (37 to 73 s): the stop follows the GPU, the timing
follows something else. A build-up is the next suspect. sdk db011e4: every 5 seconds the log has video and shared
memory and the textures, targets, pipelines and releases held. Smoke OK. Next: the L4 with XBE_SKIP_PS=0027B5B4
XBE_SYNC_GPU=1 XBE_NV_MARKERS=1, and the memory lines up to the hang.

### 2026-10-28 - MI6 Training's hang: a depth texture compared in a grid pass

5b again (47.1 s): Aftermath's marker at list 2569 draw 6004 of 6767, about 89% in as before, all draws around it
alike: 3 index strips, stride 32, vs 0027D209 ps 0027B5B4, target 83A04A00, texture 0 B00CE1A0 format 00012E29
(LIN_D24S8, 256x256 with a 5120 byte pitch: part of a 640 wide depth buffer) read through a comparison sampler (the
shadow path), no copies or barriers near. The first grid pass (ps 0, DRED's stop) is the same geometry untextured.
The sampler's comparison is in range (Cmp maps any value). sdk 518de6d: XBE_SKIP_PS=0027B5B4 leaves that pass out,
XBE_NO_SHADOW=1 reads depth textures as plain floats. Smoke OK. Next: the L4 with each.

### 2026-10-28 - MI6 Training's hang: Aftermath names a draw far past DRED's stop

Run 5 (XBE_NO_QUERIES=1) froze at 52.9 s: the title never turned a visibility test on in the whole run, so the
queries are out. Run 5b (XBE_SYNC_GPU=1 XBE_NV_MARKERS=1) froze at 41.0 s. Aftermath's marker: list 2218 draw 5985
executing, 5986 not started (the dump agrees), while DRED's first unfinished draw was 2913 of 6556, a grid strip. DRED
counts finished draws; the marker is how far the GPU's front end got, so the hang is at or waits on draw 5985, about
91% into the frame. sdk 79e787d: the report logs the draws 10 either side of the marker's draw, the copies before it and
DRED's operations around it. Smoke OK. Next: run 5b again.

### 2026-10-28 - MI6 Training's hang: the visibility tests next

Run 4 again with copied markers (the test PC's local patch, the same as sdk 0a0c7f2's): froze at 56.5 s, but
Aftermath's markers named list 3071 draw 495, a list recorded after the loss on the same command list, while DRED's
unfinished list was 3070 at draw 2932. One context handle on a reused command list follows the newest recording. sdk
bfbdc0a: with XBE_SYNC_GPU the loss is checked right after each wait, before more is recorded (and GetData logs the
marker then). New suspect: the freeze comes when Bond turns to face the enemy, which is when the title may start
visibility tests (occlusion queries: BeginQuery, EndQuery and a ResolveQueryData per counted draw).
XBE_NO_QUERIES=1 leaves them out (every test reports 0 pixels), and the report counts the tested draws in the
stopped list and the nearest to the stop. Smoke OK. Next: the L4 with XBE_NO_QUERIES=1, and with
XBE_SYNC_GPU=1 XBE_NV_MARKERS=1.

### 2026-10-28 - Aftermath markers that reach the dump

Run 4 (XBE_SYNC_GPU=1 XBE_NV_MARKERS=1) froze at 72.7 s, Hung, same fingerprint, stopped at a grid strip
(3957.2965), but its dump held no markers: a marker set with size 0 keeps only its pointer, which the dump leaves
out unless the app resolves it. sdk 08a034a: the marker's 8 bytes are given, so Aftermath copies them, and a lost
device logs the last marker reached ("Aftermath's last marker: list L draw D", from GFSDK_Aftermath_GetData), so the log
alone names the draw. Smoke OK. Next: run 4 again.

### 2026-10-28 - MI6 Training's hang is not a race; a marker per draw

On the L4: XBE_RENDER_THREAD=0 froze at 70.5 s, XBE_SYNC_GPU=1 at 44.3 s, both Hung with fingerprint
0x3cbf0f26bce8a45c. With the sync the CPU waits on each list, and the GPU hung inside a single list (2521 of 6553
draws done, on a grid strip) with nothing else running: the work in one list hangs, whatever the CPU does. sdk 3c730e2:
XBE_NV_MARKERS=1 (test PC with the Aftermath DLL) sets an event marker per draw holding list << 20 | draw; the
decoder (.local/aftermath/tool) prints the last marker each GPU context reached. Smoke OK.
Next: the L4 with XBE_SYNC_GPU=1 XBE_NV_MARKERS=1, then that draw's state.

### 2026-10-28 - MI6 Training's hang: no draw kind stops it; a race?

On the L4 with XBE_SKIP_STRIDES: 28 froze (a grid strip), 32 froze with the stop at the next frame's first
operation, its depth clear (0 draws done), 64 froze; 28,32,64,80 could not be played to the room. All Hung with
fingerprint 0x3cbf0f26bce8a45c, 37 to 54 s after the start. A depth clear cannot take two seconds: the stop is where
the GPU is when the timeout fires, not the work at fault, and no kind of draw is needed for it. Left: a race between
the CPU and the GPU (memory changed while a list reads it) or something timed. sdk f971c77: XBE_SYNC_GPU=1 waits for
every list once sent; with XBE_RENDER_THREAD=0 (drawing on the title's thread) nothing overlaps. Smoke OK.
Next: the L4 with both.

### 2026-10-28 - MI6 Training's hang: not the negative base vertex; bisecting by vertex layout

XBE_REBASE_INDICES=1 on the L4: froze the same, stopped at a grid strip drawn with base 0; Hung, fingerprint
0x3cbf0f26bce8a45c in two runs (deterministic). sdk 4866ee3: XBE_SKIP_STRIDES=list leaves out draws by their
vertex stride, to bisect on the test PC: 28 (the dummy's and hologram meshes, packed normals), 32 (grid strips),
64 (character meshes). Smoke OK.

### 2026-10-28 - MI6 Training's hang: no copies this time; negative base vertices

The L4 run of 1bdcba9 (Harry's EoN save, the game's own Aftermath dump): hung at 53.6 s, device state Hung (not
PageFault), a new fingerprint, no address, shaders or markers; the stop (draw 1770 of 5998, 4 4 4 [4]) had no copies
before it: the copies were not the cause. What every report shares, on D3D11 and D3D12: the stop among indexed draws
with a negative base vertex (DrawNative passes the title's 16 bit indices with base -first: grid strips at about
-5950, character meshes at -8 to -30, one at -635). sdk 9c147bb: XBE_REBASE_INDICES=1 copies those indices to
32 bit with the lowest taken off and draws with base 0 (the headless renderer does not take that path). Smoke OK.
Next: the L4 run with it.

### 2026-10-28 - MI6 Training's page fault: always after two copies

With Aftermath initialised (result 1) the dump still has no address (Nsight: "could not determine a cause";
graphics pipeline busy, every unit idle: the front end). Both runs on the L4 stopped at the same point: DRED
operations 8 8 15 [4], two CopyTextureRegion and a barrier before a strip of 4 indices from base -1000 (42308 bytes,
stride 28) with a DXT3 128x128 texture: the faulting operation is likely one of the copies. sdk 30ff9a9: every
CopyTextureRegion noted with its resources' names, footprint or subresource and box; the report lists those just
before the stop. Smoke OK. Next: Harry's run with it.

### 2026-10-28 - MI6 Training's page fault on Harry's rented NVIDIA L4

Reproduced on a rented NVIDIA L4 (Ada, driver 596.86, Windows Server 2025) with the Aftermath Monitor: the same
dump fingerprint as the player's (10562858334710211147), Error_DMA_PageFault, no address (the Monitor's resource
tracking needs the application to initialise Aftermath). The log's report: the unfinished list stopped at draw 3909
of 4892, after two CopyTextureRegion and a barrier (DRED operations 8 8 15), a strip of 4 indices from base -1000,
stride 28, sampling texture B00A89A0 (DXT3 128x128, 8 levels). Audited: texture levels uploaded with
GetCopyableFootprints sizes, a remade texture's old resource kept in the frame's garbage, the tables cache cleared
with each ring generation. sdk dca8374: Aftermath initialised (markers, resource tracking, shader debug info,
error reporting, call stacks) when NVIDIA's GFSDK_Aftermath_Lib.x64.dll is beside the exe (test PC only; declared
here, no SDK file in the repo). Smoke OK. Next: the dump with it: the faulting address and the resource's name.

### 2026-10-28 - MI6 Training's lost device: a GPU page fault (Aftermath)

The player's NVIDIA Aftermath crash dump (RTX 3080, driver 621.01) decoded here with the Aftermath SDK's decoder
(Harry's download, kept in .local/aftermath: its licence lets the library ship only built into an application, so
neither it nor the tool is committed): Device state Error_DMA_PageFault, engine reset. Not a shader running long:
the GPU read memory it had no page for, which Windows reports as DEVICE_HUNG and AMD's GPUs may read through. The
dump has no address (page fault details need resource tracking: the Aftermath Monitor's option, or the application's).
Audited without finding the fault: allocators reset after their frame's fence, idle textures released after 600
frames into a frame's garbage, late read-back buffers replaced into the frame's garbage, the upload ring flushed past
56 of 64 MB (no constants at its end). sdk 9e5900b: every GPU resource named (upload rings and own uploads,
targets with their guest data, textures with data, size and format, MSAA twins, read-backs, shrunk and feedback
copies), so DRED and Aftermath name the resource at a fault. Smoke OK. Next: a dump with the Monitor's resource
tracking on: the faulting address and the resource.

### 2026-10-27 - MI6 Training's lost device on NVIDIA: stopped, written up (unsolved)

The player's run with XBE_SKIP_TARGET=03170A00 (no draws into the dummy's second target): hung the same (draw 2468
of 6446). Past three attempts at this freeze, so stopped here, per the working rules.

What is known. Two players (RTX 3080 driver 32.0.16.2101, RTX 4060 Ti), never Harry's RX 7900 XT: in MI6 Training's
hand to hand room, as the camera turns to the dummy, Windows resets the GPU for taking over two seconds
(DXGI_ERROR_DEVICE_HUNG, 887A0006); sound and input go on, the last picture stays. Same on D3D11 and D3D12, at 100%
and 50% render scale, with MSAA off, 4x, 8x, with the mission's 2x2 multisample mode applied or not, and with the
dummy's second target's draws left out. The debug layer with GPU based validation reports no error before the hang
(two warnings only). DRED's stop moves with timing: without validation in the room's grid strips (draw 1700 to 2800
of 5700 to 8100), with validation on one character mesh on both PCs (579 indices, 64 byte vertices from
(3.78623, -3.43547, -0.060722)). Every draw around the stops is in range (indices within their vertices).

Ruled out: a presented buffer no draw reached (no log line), CPU writes over the frame buffers (no reloads), the
descriptor ring wrapping within a frame (fixed anyway: sdk 72d8bf2; never reached in these frames), invalid API use
(debug layer), the amount of work (50% scale), the 2x2 mode (XBE_NO_SAMPLE_SCALE), the dummy's target
(XBE_SKIP_TARGET), a runaway shader loop (spreadtap's count is small and its constants zeroed per draw; vertex
programs are straight line, a0 indexing clamped).

What I think is happening: a shader both renderers compile from shaders.cpp (the same HLSL through FXC for D3D11
and D3D12) that NVIDIA's driver runs effectively forever for some input in this scene (a driver fault on a
construct of ours), as no fault of ours shows in the API or the draws. The way to see it: NVIDIA's Aftermath GPU
crash dump (Nsight Graphics' crash dump monitor on the player's PC) names the shader and the instruction the GPU
hung on; or an NVIDIA GPU on hand to bisect with XBE_DRAW_SKIP. Diagnostics left in (eon-1.0): DRED and the lost
device's report, the debug layer to the log (XBE_D3D12_DEBUG), the driver version, XBE_NO_SAMPLE_SCALE and
XBE_SKIP_TARGET.

### 2026-10-27 - MI6 Training's lost device: not the 2x2 mode (main)

The player's run with XBE_NO_SAMPLE_SCALE=1 (the frame buffer "drawn 1x1"): hung the same (draw 2360 of 6314).
So the mission's multisample mode is not the trigger. In every report the draws after the stop include character
meshes drawn into a second target, data 03170A00 (in the earlier capture also a depth target at that data): the
dummy's effect, as the camera turns to it. sdk 6d14cea: XBE_SKIP_TARGET=03170A00 leaves those draws out.
Smoke OK. Next: the player's run with it; if it still hangs, NVIDIA's Aftermath crash dump.

### 2026-10-27 - MI6 Training's lost device: both validated runs stop on one mesh

The second player's run with XBE_D3D12_DEBUG=2 (RTX 4060 Ti, MSAA 4x, aniso 16): no error before the hang either,
and it stopped on the same draw as the first player's validated run (draw 3198 here, 3222 there): an indexed list
of 579 indices, 579 vertices of 64 bytes from (3.78623, -3.43547, -0.060722), program 0x27D209, a character mesh,
followed by the stride 28 meshes. Without validation the GPU runs further ahead, so those stops wandered through the
grid strips. Checked: the generated vertex programs are straight-line (VertexProgramHlsl), a0 indexing clamped to
c[0..191]: no runaway loop in our shaders. Next: the XBE_NO_SAMPLE_SCALE run, then NVIDIA's Aftermath crash dump
(the shader and instruction the GPU hung on).

### 2026-10-27 - MI6 Training's lost device: any scale, both renderers (main)

The player: froze at 50% render scale (D3D12, hung at draw 2820 of 8114, the grid strips again; driver
32.0.16.2101) and on D3D11 at 100% (d3d11: the GPU device was lost: 887A0006). So not the amount of work and not
one renderer's code: the shaders both renderers compile from shaders.cpp, or something in what this mission draws,
on NVIDIA. The generated HLSL's only loop (spreadtap) reads constants zeroed per draw (DrawConstants c{}): no
runaway count. The one thing every freeze log shows this mission set: MultiSampleMode 2 on the frame buffers, drawn
2x2 (State::aa_x, aa_y: sample placement, the HUD's half width, point sprite sizes). sdk f392d7e:
XBE_NO_SAMPLE_SCALE=1 leaves the modes unapplied. Smoke OK. Next: the player's run with it.

### 2026-10-27 - MI6 Training's lost device: valid API use, a GPU timeout (main)

The player's run with XBE_D3D12_DEBUG=2 (debug layer with GPU based validation): no error or corruption message
before the hang, only warnings (clear values unlike the resources' and a depth only pipeline's colour output).
The removal: DXGI_ERROR_DEVICE_HUNG, Windows' timeout (TDR): the GPU took over two seconds. With validation the
stop moved to the characters' meshes (draw 3222 of 6220): where the GPU had got to, not a bad draw. Checked:
spreadtap's loop (n x n taps, n from a constant) is 4 to 6 per axis here, finite. Left: a burst of GPU work as the
camera turns, or an NVIDIA driver fault on one of the generated shaders. sdk d9761d8: the driver version in
the log. Smoke OK. Next: the player tries a 50% render scale (less work) and Direct3D 11, with this build.

### 2026-10-27 - MI6 Training's lost device: not the descriptors; the debug layer into the log (main)

The player's log with 72d8bf2: hung again (887A0006, draw 2063 of 6040, the same run of grid strips, 3 valid
indices), and no "nearly used up" line: the frame never neared its views, so the wrap fix (kept: it was a real
fault) is not this freeze. The draws around and after the stop are the room's ordinary ones (indices in range).
Left: a resource state or synchronisation fault the draws do not show. sdk b88d733: XBE_D3D12_DEBUG=1 the debug
layer, =2 with GPU based validation; its corruption, error and warning messages logged at report level each present
and in the lost device's report. It needs Windows' Graphics Tools. Smoke OK. Next: a run with XBE_D3D12_DEBUG=2 on an
NVIDIA PC to the freeze.

### 2026-10-27 - MI6 Training's lost device: the descriptor ring wrapped within a frame (main, fix to confirm)

A second player's log (RTX 4060 Ti, MSAA 8x) stops in the same run of grid quads (draw 2339 of 6555). Both stop
in frames of 5700 to 7800 draws, more as the camera turns to the enemy. AllocSrvSlots gives a frame 32768 views (4 a
draw when its table is not reused) and on running out started the ring again at 0 within the frame, over views the
frame's earlier draws, recorded and not yet run, still read; its log line was info level. The sampler heap (2048)
started again the same way across frames. sdk 72d8bf2: before a draw records anything, when fewer than 16 views
are left in the frame or 16 sampler slots, the GPU finishes everything recorded (Flush) and the views (and samplers)
start again; the fallback wrap is logged at report level. D3D11's rings discard properly, so its freeze (one player,
no log line then) is not explained by this. Smoke OK. Next: the players' logs: no lost device, and "nearly used up"
lines show the fix is reached.

### 2026-10-27 - MI6 Training's lost device: the stop is an ordinary draw (main)

The next log found the hung list (7798 draws, stopped at 2474): an indexed strip of 4 from base -5812, 4 vertices
of 32 bytes, program 0x27D209, the room's grid quads (as every frame draws thousands of). In the list behind it the
first draw, a grid quad too. So the stop is where the GPU was, not plainly the culprit: the GPU works on many draws
at once. sdk 2f20950: the report also lists the draws after the stop that stand out (another target, 300+
vertices, another primitive, a wide index range) and the 1500 after it by target; indexed draws note their index
range (base added). Smoke OK.

### 2026-10-27 - MI6 Training's lost device: matching DRED's lists (main)

The next log: hung (887A0006) at draw 2751 of a 6542 draw list, "no list of 6542 draws kept": DRED counts every
draw, the renderer's blits and the settings window's too, the notes only the title's. sdk 1116e66: blits noted
with the draws, a kept list matched when it has as many draws or up to 400 fewer (the settings window's, after the
frame's), and the kept lists' sizes logged when none matches. Smoke OK.

### 2026-10-27 - MI6 Training's lost device: the hung list was two back (main)

The next log: hung again (887A0006) at draw 1778 of a 5765 draw list; behind it a one operation list and one of 5758
draws, so the list that hung was not among the two kept. sdk 56974e9: the last six lists' draws kept. Smoke OK.

### 2026-10-27 - MI6 Training's lost device: where the GPU stopped (main)

The player's log with DRED: reason 887A0006 (DXGI_ERROR_DEVICE_HUNG), seen at present; the unfinished list had
1742 of 5709 operations done, 1739 draws done: the GPU hung at the frame's draw 1739 (of 5705). The report's last
40 draws were the frame's end, not that draw. In their two captures the frame's draws near 1739 are a long run of
small additive fans (prim 6, 3 vertices, blend 1 1, textures 82CA0180 128x128 DXT and 82939000, the direct-input
program 0x27D209): a glow or particle effect. sdk b67b216: every draw of the last two command lists kept; the
report finds the unfinished list by its draw count and logs the draws around the stop, each with its buffers, first
vertex and the textures' format and size words. Smoke OK. Next: that log.

### 2026-10-27 - MI6 Training's standing picture: the GPU device is lost (main)

The player's log from 7bfb194: "pipeline creation failed 887A0005" 18 s after the mission began: 887A0005 is
DXGI_ERROR_DEVICE_REMOVED. The second player's (RTX 4060 Ti) shows the same at 255 s. So the picture stands
because the GPU device was lost (on NVIDIA; Harry's AMD has not shown it) and nothing is drawn after; sound and
input go on. The D3D11 freeze is likely the same, unlogged. The earlier diagnostics were LOG_FIRST, which is info
level and not in a release log (only report level and errors are): the read-back and target lines never showed.
sdk 6b6cb80: D3D12 turns DRED on (auto breadcrumbs, page faults) and reports a lost device once at report level
from wherever it is first seen (a command list's close, a GPU wait, a pipeline, a present): the reason, each unfinished
command list's operations done and draws done with the operations around the stop, a page fault's address and the
allocations there, and the last 40 draws (list.number, topology, count, target, textures, shader handles); D3D11
logs a lost device at present. Smoke OK. Next: the log of a freeze with this build: the draw the GPU stopped at.

### 2026-10-27 - MI6 Training's standing picture: more diagnostics (main)

Two players' logs from 3263421 builds (RTX 3080 and RTX 4060 Ti): no "presenting ... no target drew it", so the
front presented is a drawn target and the missing final.bmp has another cause. The player: the picture stops after
the counter attack step, as the camera turns to the enemy. Suspect: the plain set's two frame buffers share their
memory one row apart, a read-back (Sync) of one writes guest memory and updates only its own signature, so the
other can look written by the CPU and be reloaded from guest memory; the reload before a draw is logged (never in
their logs), the one at present was not. sdk 7bfb194: logs that one, read-backs, and the colour targets made.
Smoke OK. Next: a log from a freeze with this build.

### 2026-10-27 - a player's report: MI6 Training's picture stands still (main, diagnostics)

A player (RTX 3080, 2560x1440 144 Hz): in MI6 Training the picture stops after the third hand to hand strike;
sound and controls go on. Also with antialiasing off from the start and with D3D11. Their logs: frames presented
at 60 a second to the end; F3's thread stacks: the main thread in the world's drawing (0x110230 from 0xF5800).
Their two D3D12 captures 4 s apart (124129, 124133): full frames (5025 and 6378 draws) into the plain set's
buffers in turn (0x35B9C4 data 03A04000, 0x35B97C data 03A04A00: 640x480, the second one row into the first, as
src/game/supersample.cpp chooses), and the camera moved between them: the game runs and draws. Neither capture
has final.bmp, which is written only when a target matches the presented front buffer: the front presented was
not a surface the frames drew into, so its picture came from guest memory. Their three memory dumps agree on the
buffer mode (0x35BBF4 = 0x35BF58 = 0, the plain set) and 0x35BF5C = 1 is the frame being recorded (0x604E0).
Headless with Harry's save in the hand to hand room: the dummy knocks Bond down before a strike counts, so the
third strike is not reached. sdk 3263421: D3D12 logs a front buffer no target drew into, with the targets at its
data (on the SDK branch eon-1.0: the release's SDK and this; eon has the pacing work besides).
Next: the player (or Harry) rebuilds main through the launcher and sends the log from a freeze.
### 2026-10-27 - free aim: the shot path (branch free-aim, work in progress)

The shot path mapped (FINDINGS, Aiming): an ammo counter found from memory dumps (16, 15, 14 after single shots),
a gdb watchpoint (the game started under gdb: ptrace_scope 1 stops attaching) gave 0x181250 -> 0x180530, and the
shot 0x180CB0 asks its owner for an aim. Bond's own class answers with 0x153CD0, whose scope branch aims along the
camera. src/game/free_aim.cpp (off unless EON_FREE_AIM=1): with no lock, Bond has an aim (0x1493A0), it is the
camera's angles and their matrix (0xF0A90), and the shot starts on the line through the view's middle, level with
Bond (0x153BE0). The hooks run on each of Bond's shots and the aim is not rejected, but the bullet's forward
(0x222BF0) is still neither the camera's nor the gun's (probes kept in .local/free_aim_probes.cpp). Also with the
angles reversed (pitch negated, yaw + 180): not the camera's. Headless the training level's enemies fire too,
so tracers cannot tell which shot is whose; the bullet's arguments can.
Next: what 0x180CB0 does with the aim's matrix (which row, its sign) between the owner's +0x1A8 and 0x222BF0,
then Bond facing the camera while aiming, the crosshair, the right mouse button as aim and lock-on on another key.

### 2026-10-27 - free aim: what EoN has (branch free-aim)

Harry: lock-on with a mouse plays oddly; wants free aim like the From Russia with Love port's (TGP482/007FRWL-XBERecomp,
src/game/free_aim.cpp: any gun through the rocket launcher's over the shoulder throw state, shots to where the view's
centre meets the world). Its code is FRWL's own addresses and classes (PlayerThrowItemSM and the rest are not in EoN),
so only the approach carries over. EoN has no free aim on foot (FINDINGS, Aiming): MANUALAIMTOGGLE is unbound in the
button map and only opens the scope's zoom for zoomable weapons; bound in a test copy of actdat1.viv it reaches the
game (probe on 0xEE630) and nothing opens with the SIG 552. The manual aim crosshair is the mounted guns'.
Harry chose over the shoulder (right mouse held: Bond faces the camera's way, a crosshair in the middle, shots to it;
lock-on to another key). sdk b41d997: pad scripts click the sticks (LSC, RSC). Headless: the training level's
first steps take only their own input (wall cover, LT, LT+RT, wall cover again), then a cutscene, then play.
Next: where a shot gets its direction without a lock (the gun's fire path), then the player's facing while aiming.

### 2026-10-26 - release 1.0.0

Harry: the launcher's game boots from the .iso and his save works once it is at play\hdd (it had been copied a level
off). Notes renamed docs/releases/v1.0.0.md for the tag (the workflow reads docs/releases/<tag>.md), with where an
own build's saves go; the README and notes say Direct3D 11 is supported too. The release workflow had never run:
GAME_TITLE's colon (007: ...) made it invalid YAML; quoted. v1.0.0 (first put on c672d47, which published nothing)
re-tagged on c632d9a with Harry's agreement; the workflow published the release with EoNLauncher.exe. The game's SDK
is the fork's eon branch (1c5282c), public. The SDK's game template leaves GAME_TITLE unquoted too (to quote).
Next: merge eon into the fork's main after EoN, PGR2 and PGR1 smoke and PGR1's frame check; the soak's memory growth
(+25 MB an hour); achievement names after Mardi Gras Mayhem.

### 2026-10-26 - the launcher's game crashed at boot (from an .iso)

Harry's first launcher build crashed at 0.22 s: a null read at guest 4 in FUN_000145d0 (via 0x1F1BE), the object
bond3.flb should have made (FUN_00014550 from FUN_0001ebf0) still null. Reproduced headless with an .iso made from
assets (extract-xiso -c; GAME=.local/iso/eon.iso): the game opened D:\ and then looked only for loose files
(d:\ASSETS\BOND3.FLB, missing) instead of opening d:\ACTION\*.VIV as it does from a folder. Cause (sdk): a handle
opened on the mounted disc image did not mark itself cdrom, so the volume query on D:\ answered as a hard disk's,
and EoN takes a hard disk volume for a development layout of loose files. Fix: disc image handles are cdrom. Headless
from the .iso: the four VIVs opened, frames to the end of a 30 s run, no exception. Smoke (folder): SMOKE OK.
Next: Harry rebuilds through the launcher (the SDK changed, so Build again) and plays from the .iso.

### 2026-10-26 - release checks

- Repo: no game files tracked or in history (EoN and the SDK); .local-tools.log (a Linux build log committed by
  mistake) untracked and ignored.
- SDK: fork main merged into eon (the PGR2 session's launcher music work) and published as fork main (b59a851) after
  EoN, PGR2 and PGR1 smoke and PGR1's frame check (a live race).
- Launcher blockers found and fixed: it took only default.xbe from the player's copy and installed only EoN.exe, so
  driving.xbe was never recompiled nor EoNDriving.exe installed. sdk: game.json "xbes" and "exes" (by default xbe
  and exe); launcher/game.json lists both. launcher_cli on Linux: both xbes written byte for byte, both exes
  installed, the build's tools left out. launcher.bat named the launcher GameLauncher.exe (GAME_SHORT); EoN now.
  release.bat's zip left out EoNDriving.exe.
- docs/releases/v1.0.md written. Soak 30 minutes: no traps, 32 scenes, frames to the end; RSS 106 -> 116 MB (+25 MB
  an hour; the last soak was flat): small, to find later (today's hooks run per bind and per replayed draw).
Next: Harry's launcher run on Windows from the .iso (the one path not testable here), then the release.

### 2026-10-26 - sniper scope: the right bar

Harry: the left of the scope now reaches the edge, the right not. Capture 173024: the right bar is x 464..641, a
pixel past the frame, and the rule allowed half a pixel; now 2 (the radar's tiles are textured and reach well past).
Smoke OK.

### 2026-10-26 - title screen pillarboxed on ultrawide

Harry (capture 173130): "Press START" on ultrawide showed the menu movie stretched at the sides. Harry chose black
bars. The art is four 256x256 DXT tiles (first kilobyte hashed: three distinct), the movie a YUY2 quad (two frames in
turn, not 2D the squeeze takes), and the title clears nothing, so the sides kept whatever was drawn there. On this
screen the tiles come by replayed push buffers and the movie by SwitchTexture, neither of which reached
GameInfo::texture_bound: sdk now reports both (and replayed draws take the hooks' squeeze flags), and
State::blank_format turns draws of a texture format into a black clear. src/common/title_screen.cpp: while the art
has been drawn in the last 200 ms, the movie's draws are a black clear. Headless at 2.39:1: the title pillarboxed in
black; the language screen and the main menu (movie full width) as before. Smoke OK.

### 2026-10-26 - sniper scope on ultrawide

Harry: scoped in on ultrawide, the 3D view showed at both sides past the scope's black mask. His F3 capture (173024):
the mask is untextured black quads (draws 11243..11252, e.g. x 0..176 over the full height), squeezed whole since
DrawSpan (a draw not spanning the frame's width is squeezed whole, for the driving radar's tiles past the left edge).
sdk: an untextured fill ending on one edge and not past it keeps that edge (kSpanFrame), the reference renderer
likewise; the radar's tiles are textured. Headless at 2.39:1, the training level's HUD and the pause menu as before;
smoke OK. Also from Harry: the title screen ("Press START") shows the menu movie stretched at the sides (capture
173130: the movie 81D1A000 full screen, the title art's four 256x256 tiles squeezed to 16:9): a choice for Harry.

### 2026-10-26 - achievements

Harry's saves: the profile is GAME.DAT's image, at 0x652154 (load buffer, the whole file) and live at 0x31EC50 (from
+0x6C) in default.xbe, at 0x36CCC8 in driving.xbe's launch data (0x36CAD8). Mission k's record 0x24 bytes at profile
+ 0x84 + 0x24 k: found by gdb read watchpoints on Mission Select (the accessors 0x16A00..0x16E60, the results code
0x96050) and a probe on 0x16A10 tying each mission shown to its record; byte 0 bit 0 completed, bits 1-3 the medal
(1 bronze .. 4 platinum: Vertigo, The Ruined Tower and Death of an Agent bronze against their gold targets on
screen, the rest gold), bits 4-5 the difficulty; +6 the Bond moments' mask. Mission names 0-13 from Mission Select,
the rest by the game's text order (actdat1.viv). src/common/achievement_set.cpp: 39 achievements, 318 points, each on
the change that earns it and guarded by +0x78 being non-zero last frame (the frame a save loads awards nothing); each
exe checks its own copy. Headless with pokes: loading the save unlocked nothing; the poked records unlocked exactly the
expected five (default.xbe) and two (driving.xbe). ACHIEVEMENTS.md has the set and the map. Next: Harry's play, and
the sniper scope on ultrawide (an F3 capture asked for).

### 2026-10-26 - driving edge pop-in: a wider margin, from Harry's footage

Harry: still popping with the 15% margin. His recording (13:20, 16:9 in a 3440 window), scanned for one-frame jumps
in the outer columns (ffmpeg to grey 320x180, pure Python): at 69.2 s a street light's yellow pool on the grass at
the left fades out over four frames as its lamp leaves the screen, the lit ground still in view; a light whose
source is off the screen lights what is on it, so the culling has to reach well past the edges. Margin now 2.2
times the tangent (headless Serena at 16:9, draws by frame 2700: 695656 none, 706497 at 1.15, 731021 at 1.6,
750752 at 2.2; the frame right). Smoke OK. Harry, Windows (same day): fixed.

### 2026-10-26 - driving pop-in at the screen's edges: a culling margin

Harry: buildings and lights pop at the screen's edges as the car turns, at any speed, at 16:9 and (less) at 4:3;
not with driving_60fps off either. The culling frustum at 0x32A8C0 (logged headless at 16:9: sides (+-0.7505, 0,
0.6609), 82.7 degrees across (+0xBC), top and bottom (0, +-0.5749, 0.8182), near 0.17, far 250) has its sides on
the frame's edges: on a TV the overscan hid them. src/driving/widescreen.cpp now widens the side planes at every
aspect by 15% in tangent on top of the frame's widening (it was ultrawide only). Headless Serena at 16:9: 706497
draws by frame 2700 against 695656, the frame as before; smoke OK. Next: Harry's drive.

### 2026-10-26 - ND1b finishes: disc reads at the console's speed

Harry, Windows: with XBE_DISC_RATE=6 ND1b plays to its end (no stall). Now the default for EoN
(GameInfo::disc_rate = 6, sdk; XBE_DISC_RATE still overrides, 0 for instant reads). Smoke OK (4 minutes, as
before). The pop-in in driving remains (with driving_60fps off too). Next: the pop-in.

### 2026-10-26 - the ND1b stall: disc timing as the next test

Why the first fix crashed: the stream's packet splitter (0x24A420, on a read's completion) tags packets with their
reader but leaves them out of its count when their file slot is being cancelled (state 4); the cancel (0x24B1D0)
deals with them. Live uncounted packets are part of that path, and releasing them from outside left the stream
handing the loader the wrong data. The async layer copes with reads already done when their callback is registered
(0x24C910 calls it at once), so fast completion as such is handled; but the stall comes at the same place in every
run, and here disc reads complete at once where the console's drive takes milliseconds, keeping the 500 KB ring
full whenever the loader cancels and seeks. sdk: XBE_DISC_RATE=6 paces disc reads at 6 MB a second (off by
default). Headless ND1b with it: loads and drives as before; smoke OK. Next: Harry's ND1b with XBE_DISC_RATE=6.

### 2026-10-26 - the ND1b stall: the release fix reverted

Harry's run with src/driving/stream_fix.cpp: at the same point it released 3 packets of reader 1, and the main
thread faulted at once in the asset pump (0x442BA, a read at 34AEEF54) and a second thread too: the packets were
still referenced, not abandoned. Reverted (the stall is back rather than a crash). Also from Harry: the pop-in
happens with driving_60fps off as well. Next: what keeps packets live behind a reader (0x321F0, 0x32120).

### 2026-10-26 - the ND1b stall: abandoned stream packets (fix, untested on Windows)

Harry's guest memory dumps at the stall (F3 with XBE_CAPTURE_DIR), read with sdk/scripts/guestmem.py: the main
thread polls compartment 0x8205AE20 (vtable 0x2BA4D8, its loaded check 0x3EE40) whose 370 assets (vtable 0x2BA150,
0x44290) stop at the 181st: its resource entry (0x82DCC8C0, id 2588) has no buffer, its request 0x5DE (0x7000
bytes) pending at the asset manager's SushiLoader (0x82053290, the stream of data\track\stream\nd1_map.str,
blocks 0x37F5..0x3802, at 0x37FF). The loader step (0x46500, 48 times a tick from the scheduler 0x46C80) takes
packets with 0x24AC20 and gets none: its reader (0x82BCF864) has 0 bytes to read. The stream (STRM 0x82BCF480) is
paused for room (+0x48 = 2): its 500 KB ring is full, and at its read pointer sit two packets of that reader never
released (blocks 36d0 and 36df, an earlier request's first and last), behind the reader's next packet; the ring
cannot move past them. A reader never goes back, so src/driving/stream_fix.cpp (hook on 0x24AC20): when a reader
gets nothing while its stream is paused for room, its packets between the read pointer and its next one are
released with the game's own release (0x24B140, which resumes the reads). Checked against both dumps offline (finds
exactly those two and stops at the reader's next); headless ND1b 150 s releases nothing, smoke OK. How they were
abandoned is not known (the port's disc reads complete at once, so the ring is always full: likely a path the
console's slower reads rarely took). Next: Harry's ND1b to its end.

### 2026-10-26 - the ND1b stall, round two

Harry's rerun with XBE_FILES_LOG=1: stalled again, about 92 s into ND1b, right after the game probed for
actors\anims\nd1c.dat (an end sequence's animations, in misc.viv); no read stuck at a file's end, so that
suspect is out. Headless with a probe: the game's tick (0x3766BC, bumped by thread 0x252950 on each XDK
timeSetEvent callback 0x2529D0, re-armed at 0x265570) ran at 60 a second for 10 minutes of ND1b, and the waiting
threads in the F3 stacks are where they always are between ticks: no evidence there. driving.xbe's main loop
(0x160980) only ends when 0x3165F0 = 2, set by two state classes' destructors (0x78BB0, 0x78CD0, vtables 0x2BB81C
and 0x2BB820); the stalled main thread was in another state's teardown (0x77640, vtable 0x2BBB78) drawing frames.
The mission's end cannot be reached headless. sdk: F3 with XBE_CAPTURE_DIR writes the guest's memory
(scripts/guestmem.py reads it), so the stalled state can be read here. Next: Harry's dump at the stall.

### 2026-10-26 - a driving mission stalls on its loading screen (diagnosis)

Harry (Windows log, F3): New Orleans, ND1a then ND1b (launched from driving.xbe by driving.xbe); about 150 s into
ND1b the screen went black with the loading bar, sound kept going, frames kept coming (30 a second) and no relaunch
followed. driving.xbe's main (0x162280) launches the next image (0x207420: XLaunchNewImage of 0x2D3B78[0 default,
1 driving]) only after the game loop (0x160980, 0x160CA0, 0x15FD10) returns, so the stall is inside the game loop,
most likely a streamed load: the F3 stacks show the main thread drawing and every other thread idle in its wait
(0x264167 from 0x251FBF: the async file system's workers 0x2496F0, 0x23 of them). Headless: ND1b starts from
.local/launch_nd1b.bin (launch_serena.bin with ND1b at 0x428) and streams from driving\streams.viv and nd1bbr.mad;
the end of the mission cannot be reached by a pad script. Suspect: disc reads past a file's end complete with 0
bytes and success (17f1ac0, for Forza), where the console gives STATUS_END_OF_FILE; a loader retrying would wait
forever. sdk: such reads 100 times in a row are logged, and XBE_FILES_LOG=1's short reads reach release logs.
Next: Harry's rerun of ND1b with XBE_FILES_LOG=1 (and F3 at the stall).

### 2026-10-26 - hide_hud

Setting hide_hud (EON_HIDE_HUD=1 headless). Driving: the game's own "hud" option (driving.xbe's profile option
"hud", read by 0x15D070 into the byte 0x2FA279) gates the frame's HUD pass 0xDFCB0 (the radar and meters 0x1F2440
under it) and the objective and hint messages 0x1EC000 and 0x1EC1E0; src/driving/hud.cpp clears it while those run.
Headless Serena drive, frame 1800: the radar and the health bar gone, the scene the same. On foot default.xbe has no
such option: gdb on the harness (a temporary trap on pass-through program draws past 30M draws) gave the 2D's stacks,
all through 0x23210 -> 0xC15B0 -> 0xC6C20 -> 0xC15D0, a UI manager's draw: three layers (on bytes +0x100..+0x102,
element lists at +0x18). In the training level the HUD manager (vtable 0x2C3F80) has 11 elements in layer 0 (the
ammo box) and the tutorial text in another; the pause screen is another manager's, and the game switches the HUD's
layers off itself while paused. src/game/hud.cpp switches that manager's three layers off while it draws. Headless:
the level without HUD or tutorial text; the pause screen, main menu and Single Player screens unchanged. Not checked:
the cutscenes' subtitles (if they are the HUD manager's they go too). Smoke OK, wincheck OK.

### 2026-10-26 - keyboard layout for the driving missions

The driving exe had the on-foot keys (fire on the left mouse button was the gas, RT). The game's own driving map
(driving\misc.viv, the car's table): RT gas, LT brake/reverse, B handbrake, A weapon, X gadget, Y action, BLACK and
d-pad left/right next weapon, WHITE full screen map, right stick down look back and click centre, d-pad up camera,
BACK Bond sense. src/common/game_info.cpp DrivingKeys: W/S gas and brake, A/D or arrows steer, Space handbrake, the
mouse buttons (or Enter, E) weapon and gadget, F action, R next weapon, M map, C look back, V centre, 1 to 4 the
d-pad, Tab Bond sense. eon::kDriving (src/game, src/driving hooks.cpp) picks the layout. Both exes share
settings.toml: the driving exe keeps its changes as [driving_keys] (GameInfo load/save: the runtime's [keys] moved
there), and each writes the other's table back as read. Windows only (the harness has no settings file). Headless
drive identical (501636 draws at frame 2100), smoke OK, wincheck OK. Next: Harry's test; achievements; hide HUD.

### 2026-10-26 - README for the release

README rewritten in PGR2's layout with Harry's banner (docs/img/eon-pc-port.webp): supported release (both xbe
SHA-1s), the launcher and building from source, the keyboard and mouse table (from ShooterKeys), features up to date
(widescreen driving without side pop-in, the driving mix, the shader cache), status and troubleshooting.

### 2026-10-26 - SDK published to the fork's main

The eon branch (the shader cache, the 6 channel mix, the ultrawide DrawSpan and Thermovision viewport, texture
replacement and Sharpen2D, input and quit) merged with fork main (memory best fit; PGR's squeeze_beyond, which
conflicted with DrawSpan: both now flag "squeezed whole" by hud.x negative, the shift moving the pivot hud.y) as
296844d, and fork main fast-forwarded to it. Gate: EoN smoke OK, PGR2 smoke OK, PGR1 smoke OK, PGR1's repro.sh
a live race (timer running, draws climbing). Test trees put back (PGR2 6e84311, smoke-pgr1 2fbeb57, pgr1-recomp
pc-features with its harness rebuilt).

### 2026-10-26 - frame stalls: a shader cache on disk

Harry's Windows logs: past loading, driving has 1 to 5 frames in each 10 s over 25 ms, the longest 50 to 330 ms (the
menus too). Headless, AUDIT=1 over the Serena drive writes each shader when a draw first needs it: 36 at the drive's
start, then new ones 1.6, 4.4, 5, 9, 16 and 17 s in. The D3D12 and D3D11 backends compile each with D3DCompile the
first time (DXC on Linux takes 30 to 60 ms for these vertex shaders; often a vertex and pixel shader together) and
kept nothing between runs, so every session stalled at the same places. Now the compiled blobs are kept in
shadercache.bin beside the exe (tested on Linux with the D3D parts stubbed: written, read back, a cut short tail
trimmed, a foreign file started again); a run finds them and compiles only what it has never seen. The frames lines
now end with how many shaders were compiled in those 10 s, so a stall left with 0 has another cause. Smoke OK.
Harry, Windows (same day): "Much better".

### 2026-10-26 - driving audio: speech and the 6 channel mix

Harry: in the driving missions speech never plays (the music ducks for it) and the car and other sounds pop in and
out. Headless with XBE_DSOUND_LOG=2: no streams at all in driving; one looping 16 bit PCM buffer B00657B0 of 6
channels (made at 0x25782B, no mix bins) the game mixes its music and speech into itself, beside a pool of 181 ADPCM
voices it points at each sound with SetBufferData. The SDK's mixer took a voice's first two channels only (Levels
gave gains for channels 0 and 1, the render read those two), so the centre (speech), LFE and back pair (the car and
ambience as they pan behind) were dropped. Now up to 6 channels, each its voice's run of slots; with no bins a
multichannel voice plays front left, front right, centre, LFE, back left, back right (LFE left out as before), the
centre and back pair 3 dB down into left and right. Headless, the same drive: identical for the first 20 s (stereo),
from the drive on the added channels as loud as the mix (steady, about 700 Hz: the car); clipped samples 214 before,
279 after over 70 s. Also: XBE_DSOUND_LOG's summaries were info level, compiled out of release builds, so Harry's
Windows log showed none; now release level. Smoke OK. Harry, Windows (same day): fixed, and the music with it (it lost the same channels: it is in that buffer).

### 2026-10-26 - driving pop-in fixed: the visibility pass's frustum

Found by following the draws back: the world's draw list (0x14E9D0, entries queued by 0x2C680 with callback
0x2C2B0) is filled by the visibility pass 0x14C460, which walks the scene's quadtree (0x3E830 -> 0x34360) testing
each node's sphere with 0x147300 against the frustum at 0x32A8C0. Logged there: side planes (x, z) (+-0.7505,
0.6609), top and bottom (+-0.5749, 0.8182), near 0.17, far 225..300, the same at 16:9 and 2.39:1. The game makes it
for its 16:9 (widescreen flag 0x35ED54 +0x4C), so what lay past the 16:9 edges was never drawn until it came inside.
src/driving/widescreen.cpp widens the two side planes at the pass's start by the frame's aspect over the game's, in
tangent, once for each frustum the game writes (no compounding). Headless, Serena St. Germaine with throttle held:
722233 draws by frame 2700 at 2.39:1 against 695656 at 16:9 (before: the same at every aspect). The frame as before;
smoke OK.

### 2026-10-26 - driving pop-in: the terrain chunks, stopped

Continued from 2026-10-25 (Harry: carry on). More measured, all temporary and taken out:
- the global projection copy 0x36DA70 (y at +0x14) is read only by 0x2113D0 (its writer) and the per draw transform
  upload (0x2636BC via 0x220D10 / 0x219BC0): not the culling
- widening inside the build (the x multiplier +0x140 during 0x2111E0) instead of after: no change; per frame the
  draws at 4:3 and 6:1 are the same (264.2 and 264.3): the driving scene's culling ignores the view's width outright
- the screen aspect getter 0xBEBC0 (16:9 with the widescreen flag): its callers 0x2E320 and 0xDD4C0 put HUD markers
  on screen (world to screen), not culling; answering the frame's aspect changed no draw
- the scene renderer 0xF1A50's camera argument +0x10 widened: no change
- Harry's two captures (221850 without the far mountain, 221852 with it): the difference is terrain chunks drawn with
  vertex program B0102ED1 and rock texture 82EB0480 (397 and 225 vertices) and their B0102EB1 / B0102581 passes
- the camera's own field of view (camera +0x10, set by 0x14F0A0 from its controller each frame, smoothed by
  0xBF2E0) widened at 0xC9450: draws move a lot, but the value compounds over the frame's calls (the guard against it
  fails with the smoothing) and the view breaks; 0xE14D0 also fades objects by size over that field of view, so a
  wider one drops distant objects
Reading: the terrain chooses its chunks from the camera's field of view (horizontal, the game's 16:9), not from
the projection. A fix would widen that field of view for the terrain's choice only (its reader not yet found:
the chunks' draws come from the scene below 0xEDAE0) or widen the camera's and narrow the projection back, with
0xE14D0's size fade kept on the old value. Stopped here (past 3 approaches); options for Harry.

### 2026-10-25 - driving pop-in: what culls (stopped after 3 approaches)

Driving at 2.39:1 pops objects in at the 16:9 edge. Headless with .local/launch_serena.bin (throttle,
.local/drive_gas2.txt), the cumulative draws at frame 2100 (501636) were compared with one change at a time in the
0x2111E0 hook (temporary, all taken out):
- the field of view argument x1.5: 502549 (culling follows it)
- the y scale (+0x54) after the build /1.5: 502352 (culling follows it)
- the x scale (+0x40, already /k for the widening), the left/right factors +0x178/+0x17C (kept widened or not), the
  top/bottom factors +0x180/+0x184, the stored field of view +0x130, a wider aspect argument with +0x54 put back:
  no change; nor the camera object's field of view (0x81BEBE40, 0x14F0A0's view render)
So the driving culling takes the projection's vertical scale and a width of its own (the 16:9 the game lays out:
0xC9450 sets the aspect 0x2BED4C and a wider field of view when 0x35ED54 +0x4C is set), not the x scale the
widening divides. Readers of +0x54 under a gdb watch: 0x2111E0, 0x2113D0 (copies the projection to the device through
0x2191E0, to 0x36DA70, and view x projection to +0xC0), 0x211A40 (copies it out: from 0x145B30 in 0x14F0A0, 0xBEC70),
0x210CE0 (an orthographic one, not this). Not culling: 0x148F80 (tiled screenshots), 0xE14D0 (fades small far objects
by their size over the field of view), 0xEC080 (not called in these missions). Next: find which copy's y element the
cull reads (watch 0x36DA84 and the 0x211A40 copies' +0x14), then give that test the widened width. Asked Harry.

### 2026-10-25 - ultrawide pop-in: on foot fixed, driving not found

Harry: objects at the sides pop in, right at the 16:9 edge, on foot and driving. On foot: src/game/ultrawide.cpp
widened the factor 0x5AA550 only while the views are drawn (0xF6660) and after 0xF4B60; every frustum the game culls
with is built through 0x61080 with that factor as an argument (0xF5C70's planes, 0xF6170's visibility tests), so
outside those the frustums stayed 16:9. Now src/game/fov.cpp's hook on 0x61080 widens the factor it is given unless it
is the one ultrawide.cpp wrote (eon::WidenedFactor). Headless, the last mission (.local/harrysave3) at 2.39:1:
24.61M draws by frame 8700 against 23.20M without (6% more drawn, the sides). Smoke OK.
Driving: not found. With Harry's new save (.local/harrysave4: Mission Select, Right to the last mission, Serena St.
Germaine, A, A; launch data kept as .local/launch_serena.bin) a vehicle mission runs headless (drive.sh with
.local/drive_gas2.txt, throttle held). Its draw counts at frame 2700 are the same at 4:3, 16:9 and 2.39:1 (695537), so
its culling does not follow the view the hook widens (0x2111E0's planes). Tried: the field of view getter 0x211180
(only 0xEC080, not called in these missions) and keeping the widened +0x178/+0x17C (no change); both taken out. The
camera setup 0xC9450 makes the view's field of view and aspect (widescreen: 0x35ED54 +0x4C) for 0x2111E0. Next: find
what the driving scene culls with (a trace of the object loop), attempt 3.

### 2026-10-25 - Thermovision: the shrink pass's viewport

Harry: the radar is fixed; Thermovision better but doubled (capture 204137: the shrunk view sits at x 82..320 of its
320 wide corner, the accumulation shows it twice with a dark strip). His log: the shrunk texture's pitch is 5120 (the
game keeps the 1280 wide layout of its supersampled buffers, 8316CA00 the right half of 8316C000's row), so the
earlier top left fix only applied once the pitch condition went. With Harry's save (.local/harrysave3, the last
mission; Up then A on the d-pad switches Thermovision on) the effect runs headless (.local/m4.sh, .local/m4thermo.txt)
and CAP lists it: shrink into rt 83170A00 with viewport 320x240 (quad 0..320 x 0..240, reading the frame 0..640),
accumulate into 83170000 (full screen, stage 1 at 0.5..320.5 x 0.5..240.5 of the 320x240 texture), colour the frame
from 83170000. The per draw squeeze took the shrink quad for a draw not spanning the frame and squeezed it whole: now
a pass filling a viewport narrower than the frame is not squeezed (kSpanViewport). Smoke OK. The reference renderer
shows the thermal view in the top half only (it does not keep the 5120 pitch apart from the target's); the D3D
renderers' targets are not in guest memory, so that is the reference renderer's own.

### 2026-10-25 - radar and Thermovision, third look

Harry: the radar better but still flicking into an oval now and then; Thermovision unchanged (capture 200028: the
half size copy still in the accumulation buffer's top left). Radar: a rotating tile corner landing within the 2 pixel
edge allowance still stayed for that frame. Now decided per draw (SpansFrameWidth: the draw's screen x from its
vertices, pretransformed, pass-through or through its 2D matrix): only a draw reaching both edges (a full screen quad)
keeps its edge vertices, any other is squeezed whole; the shaders get it as the sign of hud.y (KeptAtEdge), the
reference renderer squeezes after the draw's vertices are known. Visible change at 2.39:1: the Mission Select header
bar starts at the 16:9 edge rather than the screen's. Thermovision: the top left reading needed the texture's pitch to
be the target's; this one's evidently is not, so a smaller linear texture over a colour target now always reads the
top left (its pitch logged once, "read as the top left of target"). Its draw's vertices were not in the capture (raw
buffers are not converted); D3D12 captures now print the guest's vertex buffers too. Headless at 2.39:1 menus fine,
26 shaders compile, smoke OK. Thermovision cannot be reached headless (Ground Zero has none; the saves stop at Train
Chase): attempt 2 of 3 on that effect.

### 2026-10-25 - Thermovision and the radar, second look

Harry: Thermovision now shows thermal colours but the top left quarter holds a sharp half size copy of the view; the
radar still stretched. Capture 193903: the effect shrinks the frame into 640x480 target 83170A00 (viewport 320x240)
and reads it back as a 320x240 linear texture (0228, with the target's 2560 byte pitch: on the console its top left).
The renderers normalised that texture's texel coordinates by 320x240, so the whole 640x480 target was spread over
the screen and the small copy landed 1:1 in the top left. Now a smaller linear texture over a colour target with the
target's pitch reads its top left, as a smaller depth texture over a depth buffer already did (the shadows). The two
buffers also overlap in memory (83170A00 is one row into 83170000): EoN draws this effect for its 1280 wide
supersampled frame buffers, where +0xA00 is the right half; the renderers keep them apart, so it does not matter.
Radar (capture 193756): its matrix is plain 2D after all (c0..c3 ortho, not rotated; the rotation is in its
vertices), so the earlier change was not it. The squeeze leaves vertices on or past the frame's left and right edges
where they are (a full screen quad's corners); the radar's map is big rotating tiles reaching far off screen left,
so some corners stayed and others moved, stretching it, and its mask cut it. Now only vertices within 2 pixels past
an edge stay (AtFrameEdge, shaders and reference renderer). Headless at 2.39:1: menus and backgrounds as before;
shaders compile (DXC); smoke OK. The radar and Thermovision themselves only on Windows.

### 2026-10-25 - Thermovision and the driving radar on Windows

Harry (Windows, 3440x1440): Thermovision "bugged out" (the screen looked frozen, tinted blue) and the driving radar
was stretched wide with its right side cut. Capture 180345: the effect renders the thermal view into the frame
(83A00000), shrinks it into 8316CA00 (4925, 4926), blends it into the accumulation buffer 8316C000 (4927: blend
CONSTANTALPHA / INVCONSTANTALPHA, 0x8003 0x8004) and colours that through a 256x1 ramp (4928). D3D12 and D3D11 mapped
0x8003 to the blend factor, which scales colour by the blend colour's RGB (0 here), so nothing blended in and the
buffer kept the scene from before: a still picture. The reference renderer had it right (alpha), so headless never
showed it. sdk: BlendFactor() puts the blend colour's alpha in all four channels for constant alpha blends. The log
ends with a normal close, so the "crash" was likely that still picture. Radar: its map is drawn through the HUD's
matrix program with a rotation (it turns with the car); OrthoConstants wanted x from x alone, so it was not squeezed
to 16:9 while its frame was. Now any 2D matrix (no depth, w 1, y flipped) counts. Smoke OK. Not seen headless (the
radar needs a drive this launch data does not reach; Thermovision a level the saves here do not have): Harry's test.

### 2026-10-25 - 30 minute soak with today's changes

scripts/soak.sh 30 (the level, Quit, New Game, Ground Zero, over and over) with the sharp 2D textures, the Quit Game
item, the menu mouse and the keyboard pictures: no traps, frames to the end (104940), 32 level loads, resident
memory flat (106 MB at 5 minutes, 105 MB at 30; data 607 -> 608 MB).

### 2026-10-25 - mouse in the driving missions' menus

driving.xbe has the same menu engine: its package input function is 0x13C2D0 (default.xbe's 0x131610; the package's
mask +0x20 and focus +0x84 the same, set-focus 0x1353F0). src/driving/menu_input.cpp marks a menu there too.
Headless (Train Chase, START): "a menu takes the input" with the pause screen up. The pause screens' tabs change with
the d-pad's left and right, which the wheel does not play (the arrow keys do).

### 2026-10-25 - SDK eon branch merged into the fork's main

Fork main had two new commits (PGR2's W-buffer clipping fix; a Quit game button at the settings window's top right).
Merged into eon (697c30b): the settings window keeps main's top-right button (asks first), now through app::Quit; the
footer button from earlier today goes. Smoke with 697c30b: EoN OK, PGR2 OK (its worktree, put back to 6e84311 after),
PGR1 OK (/home/harry/smoke-pgr1, put back to 2fbeb57). Fork main fast-forwarded to 697c30b; EoN's pointer moved.

### 2026-10-25 - sharp text and HUD, mouse in the menus

Sharp 2D (sdk 94a9acf): GameInfo::sharpen_2d and Settings::sharp_2d. A texture a 2D draw samples (pretransformed or
a screen program; swizzled, up to 512, not P8) is copied and enlarged on a background thread: alpha that is mostly
fully in or out (text, outlines) as a mask (Catmull-Rom, then thresholded at half with an edge one output pixel
wide), else interpolated; colour Catmull-Rom weighted by alpha; DXT decoded on the CPU. Text (A8) and pictures up to
128 four times, larger ones twice (a 256 picture at four times would be 4 MB of memory and 5 of video memory). Then
it is the texture's replacement (dropped when its bytes change; a texture dropped twice is left alone).
XBE_SHARPEN_DUMP=folder writes each as a TGA; the reference renderer runs it too. Headless: the menus' fonts (A8
256x128, 256x256), flags, logo, the HUD's weapon atlas and menu pictures made in about 0.2 s each.

Mouse in the menus: sdk input::TakeWheel and MouseButtons (raw input's wheel). The menus' engine gives each package
the input through 0x131610 (the package, the port); one taking port 1 with a button in focus (+0x84) marks a menu
in use (src/game/menu_input.cpp). GameInfo::pad (src/common/menu_mouse.cpp): in a menu the mouse buttons stop playing
their bindings, left is A, right B, each wheel notch a d-pad press. Headless: three notches down and a click choose
Quit Game; "out of the menus" from the level's load through play. Smoke OK.

### 2026-10-25 - Quit Game: main menu and settings window

sdk: app::Quit (closing the window, headless a shutdown) and a Quit game button in the settings window's footer
(asked twice). Main menu: the menus are EA FEng packages, resident and parsed by 0x138900; frontend_spmp.fng has a
fourth item this release never shows, Online (button 0x3BD5E, labels 0x3BD60/0x3BD5F, help 0x40978), whose focus
response hands the focus back to Options without Xbox Live. src/game/quit_item.cpp parses a copy with that item made
Quit Game: new string hashes for its labels and help (answered by a hook on the string lookup 0x142F60, in the game's
language told from its Single Player), its button's responses as the other items' with a message of its own (response
type 2 goes through 0x1305A0, hooked: app::Quit). Headless: the menu shows Quit Game under Options, it highlights,
and A on it closes the game ("Quit Game chosen in the main menu").

### 2026-10-25 - keyboard and mouse prompts, field of view

Keyboard prompts: sdk (input): UsingKeyboard, what controller 1 was last played with (a bound key or mouse button,
the mouse moved 16 counts while looking, or no controller plugged in: the keyboard; a controller's button or a stick
pushed half way: the controller), and ControlKeys (a control's bound keys, the settings' or the defaults); the
harness's KEYS token. src/common/buttons.cpp keeps each atlas it finds (its disc bytes, decoded) and draws it again at
its next bind whenever the look changes (controller or keyboard, a key bound anew, modern_buttons), the last two
drawings cached: on the keyboard every button's picture is its key on a cap (SPACE, CTRL, ESC, TAB, letters; arrows
as heads) or a mouse with the button lit, the d-pads as arrow-key clusters with the directions lit, the left stick as
WASD, the right stick as a mouse. The game names the sticks ANALOGPAD and ANALOGPADRIGHT (icons 8 and 9 from
0x117310); which atlas picture each is was not seen in a run (the tutorial step showing it was not reached), so the
left one is taken as the left stick. The game's LT rectangle ends at row 21 in the menus (93..115, 2..21) and at 25
in the tutorial, so the trigger plates now sit above row 22. Headless MI6 Training with KEYS: "E or Q: Punch left or
right" drawn with key caps (log: "drawn as the keys and mouse").

fov_percent (50 to 150, src/game/fov.cpp): 0x61080 makes every view's projection from the vertical field of view in
radians (1 over tan of half of it); its callers make the culling planes from its results, so the angle is scaled
there. Headless at 130%: 78 degrees for the game's 60, the training room wider. Smoke OK; driving runs (its P8 atlas
drawn). Next: Harry's Windows test of the sharp icons, the keyboard prompts and the FOV; the sticks' pictures when a
prompt shows one.

### 2026-10-25 - sharp button pictures

The prompts' atlas is 128x128, so on a 1440p screen each icon was a blurry 20 texels enlarged three times. sdk eb577a0:
gpu::SetReplacement, a title's own picture for a texture's memory: D3D12 and D3D11 upload it (with a box filtered mip
chain, sampled across it) and draw it instead of the guest bytes while those stay as they were when it was set (checked
once a frame; memory given to something else drops it). src/common/buttons.cpp now draws every icon as shapes and a
stroke font (src/common/strokes.cpp, A-Z 0-9 and a few signs, for the keyboard pictures next): the face buttons,
triggers, bumpers, Menu and View as before, and now the seven d-pads (the arms the red marks meant drawn white), the
sticks and the menus' arrows too. Drawn twice: at 128 into guest memory as before (DXT3 or P8), and at 512 for the
renderers. Offline test of both atlases (the disc's DXT3 and driving's P8 dump) at 512: clean edges, no old art left
around the boxes (cleared before enlarging). Headless MI6 Training: the 1x atlas patched in the menu and again in the
level (82085080, 82BD1D00), "Y or X: Punch" drawn with the new icons. Next: Harry's look on Windows (the log names the
512 picture once: "drawn from the title's 512x512 picture"); keyboard and mouse pictures.

### 2026-10-25 - mouse aiming straight into the game's look input

The mouse played the right stick, through the game's stick processing. The game reads controller 1's sticks in
0x1BC90 (via 0x5D210, the pad block 0x35B4A8, 0x90 a port): scaled to -1..1, squared when the response curve option
0x2FD334 is on, pushed out on the diagonals, clamped; 0x1C330 maps them to actions (0x32E20 is the menus' direction
bits). sdk aaef875: input::TakeMouse (the movement since the last call as a rate in deflections, sensitivity and
invert applied) and GameInfo::mouse_direct (the runtime leaves the stick alone). src/game/mouse.cpp adds the rate to
the right stick after 0x1BC90: no dead zone offset, no curve, no clamp, so the turn follows the mouse in proportion and
a fast move turns past the stick's full rate. Headless (harness MOUSER, half a deflection): the camera turns as with
the stick, half as far. Smoke OK. A camera-angle hunt by memory dumps (MI6 Training, the stick held) found bone
rotations, not the camera; the input route is what is used.

### 2026-10-25 - the driving HUD on ultrawide

Harry's 2.39:1 screenshot: the 3D widened, the "Missiles" text in proportion, the radar and the weapon picture
stretched and out at the screen's edges. driving.xbe lays its HUD out for 16:9 itself on a widescreen display
(0xDA0A0 and others: the frame object's +0x4C narrows sizes by 0.75), so its hud_aspect is 16:9 after all (the 4:3
of the last entry undone). Its text draws through the pass-through program (squeezed); the radar, pictures and boxes
through a program that multiplies v0 by c0..c3 (dp4 x4, then the XDK's screen tail) with an orthographic matrix
there (c0 = 1/320 0 0 -1, c1 = 0 -1/240 0 1, c3 = 0 0 0 1), which the squeeze did not know. sdk 597cc47:
MatrixProgram (four dp4 of v0 with consecutive constants at a program's start) gets the squeeze code, switched on per
draw only when those constants are an orthographic 2D matrix (OrthoConstants), so 3D draws with the same program
shape stay. Headless at 2.39:1: the objective box 225..414 squeezed to 250..389 with its text; small render targets
(64x64 to 256x128) unsqueezed. Smoke OK.

### 2026-10-25 - the driving missions' button pictures

Harry's captures (112758..112915): the driving prompts ("Y Get In Vehicle") draw from the same button atlas, but
driving.xbe's copy is P8 (128x128 swizzled indices on stage 3, its palette bound with SetPalette), so the DXT3 patch
did not touch it. sdk fd520de: texture_bound gets the stage's palette and runs again from SetPalette.
src/common/buttons.cpp: a P8 128x128 texture decoded through its palette is the atlas when each 16x16 cell's mean
colour (premultiplied) is within 12 of the disc's (the DXT3 and P8 copies agree within 4; the look, not the bytes,
since the copy only binds in the car, which the headless run does not reach); the same icons are drawn and each
changed texel takes the palette's nearest colour (cleared ones a clear entry). The START and BACK boxes grew past
their art: the P8 copy has a faint halo (alpha 12) there. Tested standalone: Harry's captured atlas quantised back
to P8 with its own 253 colours, patched once and left alone the second time, clean. Smoke OK.

### 2026-10-25 - driving: widescreen and ultrawide; 60 by default

driving.xbe's views are 4:3 whatever widescreen flag its launch data carries (the launch data differs by one bit,
byte 1216 0x80, between a 4:3 and a widescreen run of default.xbe; the driving frame is the same with either), so on
a wider screen they stretched. A view's projection is built in 0x2111E0 (field of view, aspect, near, far): a square
projection, x times +0x140, y times +0x144 and the aspect, then the culling planes (left and right from the half
angle's tangent times +0x178 and +0x17C). Giving it a wider aspect only narrowed the height (tried: the view zoomed
in, still stretched). src/driving/widescreen.cpp: x divided by k (the frame's aspect over 4:3) after, +0x178 and
+0x17C k times larger while it runs, so the sides show more and are not culled. Headless at 16:9 and 2.39:1: Bond in
proportion, more of the level at the sides. The driving 2D is laid out for 4:3: game_info.cpp (built into each
image's executable) gives driving.xbe hud_aspect 4:3, so its HUD and text keep that shape in the centre ("NEW
OBJECTIVE" checked at 2.39:1). driving_60fps is on by default (Harry: works). The driving button pictures: the HUD
atlas (0x82917880 in Harry's captures, P8 on stage 3) only loads in the car, which a blind headless walk does not
reach (Train Chase starts on foot); waiting for a capture with a driving prompt on screen.

### 2026-10-25 - driving at 60: the drawing task

Harry's log: the setting reached driving.xbe (interval 0 asked for) and every frame still took 33 ms. The drawing task
0x72410 draws (0x14EBF0) only when the blank callback's second count 0x35FBB8 (bumped every other blank, 0x15CD3F)
differs from the one it drew at (0x326F30): 30 a second whatever the ticks. src/driving/sixty.cpp now makes a blank
gone by look like a new count to it. Headless the driving mission now draws about 57 a second paced (55 unpaced):
the 33 ms a frame of the entry below was this limit, not the machine. Ticks keep to the blanks (3104 at 3253 after
loading). Smoke OK.

### 2026-10-25 - driving at 60 frames a second (setting, experimental)

driving.xbe is time based: it simulates in ticks of 1/60 s (0x3165F8 = 60, 0x3165FC = 1/60, the tick count 0x316600
advanced in 0x11CE0 by each tick 0x7A6B0, found with a gdb watchpoint), run by the scheduler 0x15F4D0 for the vertical
blanks counted at 0x35FBB4 (the blank callback 0x15CD30; the runtime's blank thread is real time). It presents every
second blank (0x214CB0(2) from the device setup 0x14D290), and the scheduler waits for two blanks and runs exactly two
ticks (0x15F5B3, last + 2) unless its object's +0x1C or +0x1E is set; then it runs a tick for each blank gone by and
draws once after (the swap is under the task queue 0x15DA60 the scheduler runs last: gdb at SwapFrame). An earlier
reading (forced interval 1 runs at double speed) compared frame numbers, not wall time: at the same wall time both
runs draw the same scene. src/driving/sixty.cpp (setting driving_60fps, off by default; EON_DRIVING60 headless):
0x214CB0 asked for 2 passes 1, and +0x1E is set while 0x15F4D0 runs. Headless it still drew 30 a second (the drawing task's
own limit, found next); the ticks keep to the blanks (3026 ticks at 3180 blanks after loading). Smoke OK.

### 2026-10-25 - every button picture modern

src/common/buttons.cpp redraws the whole prompt atlas (recognised by all of its bytes, FNV-1a 09076852FE367BA4): it
is decoded, each icon drawn again inside its own artwork's bounds (measured as the atlas's opaque components: the
rectangles the game draws with hold them, e.g. Y u 66.5..89.5 v 2.5..24.5 around its oval 69..86, 3..24), and the
blocks drawn on encoded again (the two texels furthest apart as end colours, each texel the nearest of four). A B X
Y: bold coloured letters on a dark disc; LT RT: labelled triggers where the arrow boxes were; LB RB: bumpers; START:
the Menu button's three lines; BACK: the View button's two squares (the words cleared: the icons hold the dot and
the word). D-pads and sticks as they were. EON_MODERN_BUTTONS=0 or 1 headless. driving.xbe's HUD does not bind this
atlas (its prompts are P8 textures): left as they are. Smoke OK.

### 2026-10-25 - LB and RB button pictures

The button prompts (\i<ACTION> in the strings) draw from one 128x128 DXT3 atlas: B X A Y, the trigger arrows,
the d-pads, START, BACK, the sticks, and WHITE and BLACK as small white and black ovals (16x16 cells at 32,64 and
48,64, the ovals in their columns 0 to 11, rows 0 to 13). src/common/buttons.cpp (setting modern_buttons, on by
default): when the atlas is bound (sdk 5d7f3eb GameInfo::texture_bound, from SetTexture, the texture marked dirty
after), recognised by the two cells' original bytes (FNV-1a D26D60581BC4099B), the cells are rewritten as LB and
RB bumpers inside the ovals' texels: white 3x7 letters on a dark rounded body with a grey edge, colours a DXT block
holds exactly. Headless: the atlas patched in the menus' and the level's copies (decoded from a memory dump);
SDL maps RB to BLACK and LB to WHITE, as the pictures say. Smoke OK.

### 2026-10-25 - driving.xbe: the first driving mission, headless; the palettes

Harry reached Train Chase on Windows: default.xbe hands over to driving.xbe (HalReturnToFirmware 2, launch data)
and it plays at 30 frames a second (present interval 2). His captures (080419..080450): the light glows patterned
discs, a black and white panel at the top left (the radar), the weapon icon noise. Headless now too: his save
(.local/harrysave2), Load Game, Train Chase (.local/drive_go.txt) writes hdd/launch.bin (kept as
.local/launch_trainchase.bin, the driving boot deletes it), then .local/drive.sh builds and runs driving.xbe on the
same disk. The glows are one draw sampling a P8 texture (format 0xB) on stage 3 alone, and most of the driving HUD
samples P8 on stage 3: driving.xbe's SetPalette (0x29F060, pushes 0x1B20 + stage * 0x40 itself, a QFE 4 body the
scan missed) was not replaced, so no palette reached the renderers. config/driving.toml names it; the reference
renderer now decodes P8 with the stage's palette (sdk 34cbe6b). Headless: the glows are small lights. default.xbe
sets no palettes. Next: Harry's test of the driving HUD.

### 2026-10-25 - the second muzzle flash, found

Harry's save (hdd.zip: E:\UDATA\45410042) loads headless: Load Game, MI6 Training (.local/m2punch.txt). His
D3D12 captures (072255..072404, an older build: XBE_CAPTURE_DRAWS=aa was not in it) show two flashes per shot: one
at the gun and a copy at half its place (179,64 against 364,129). The particle draws are immediate (pushed) quads,
batched until Walk reads them; SetRenderState_MultiSampleMode is an HLE setter that did not read pending pushed
commands first, so the last batch inside the 4X window was drawn after the mode went back, unstretched. Headless the
same: of the punch sprites (texture 0x82C99480) 6369 stretched and 6370 not. sdk 2867d1d: both multisample
setters walk pending commands first (WalkBeforeState, as SetRenderTarget does); now all three sprites are stretched.
Smoke OK. The other complex state setters do not walk first either; left as they are for PGR's sake.

### 2026-10-24 - mouse and keyboard

sdk 4e05344: mouse look for a title that offers it (GameInfo::mouse_look): raw mouse movement (WM_INPUT)
read each poll as a rate (2400 counts a second full deflection at 100%), past a 20% start so a game's stick dead zone
does not swallow slow moves, eased over a frame, added to controller 1's right stick; the cursor hidden and clipped
to the window while the game is in front and the settings window shut. Settings mouse_look, mouse_sensitivity (10 to
1000%), mouse_invert_y, in the Controls tab; mouse buttons bind as keys (mouse_left, mouse_right, mouse_middle,
mouse4, mouse5), also by clicking in the binding box; GameInfo::default_keys for a title's own layout. EoN: WASD,
mouse aims, left button fires (RT), right button locks on (LT), Space A, Ctrl B, Q and E punch (X, Y), C cover
(BLACK), F WHITE, arrows or 1 to 4 the d-pad, Esc Start, Tab Back. PGR1 and PGR2 unchanged (opt-in). Built and
wincheck'd only: the feel (sensitivity, the start past the dead zone) needs Harry. README features filled in.
Next: the button pictures (BLACK and WHITE as LB and RB).

### 2026-10-24 - Skip intro movies

The boot logos (THX, MGM, the EA logo) are named in the game's data, not its code; a missing movie is passed over
(as the EA logo was when the game asked for an NTSC file). sdk af60d2d: GameInfo::hide_file, a file reported
missing to NtCreateFile (open), NtOpenFile and NtQueryFullAttributesFile when the title says so. EoN's setting
skip_intro ("Skip intro movies", off by default; EON_SKIP_INTRO=1 headless) hides thxlogo*, mgm_* and eag* under
movies: headless, the opening gun barrel starts at 17.7 s instead of 35.5 s. Smoke OK, wincheck OK. Next: mouse
aiming, then the button pictures (BLACK and WHITE as LB and RB).

### 2026-10-24 - the cutscenes: a PAL console

The runtime reported an NTSC console, so the game asked for its movies as _ntsc and _ntscw (XBE_FILES_LOG:
eag_ntsc and in1_ntscw missing): Harry's disc (game region 4) has the EA logo and every cutscene (in1, in2a, intro,
ls1, ...) only as _pal and _palw, so they were all skipped. The suffix comes from 0x24539C: _pal when 0x35BF78 is 1
or 2, set at 0x5FF90 when XGetVideoStandard (setting 0x103, bits 8 to 15) is 3, PAL-I; with the PAL60 video flag
(0x40, setting 8's 0x00400000) the game picks 60 Hz (0x35B7BC = 60). sdk 63b9ffe: GameInfo::pal_console, for a
release whose certificate regions are rest of the world without North America, reports PAL-I with PAL60 on; EoN
opts in, PGR1 and PGR2 do not. Headless: eag_pal and in1_palw open, the opening gun barrel plays; THX and MGM stay
_ntsc (the game asks for them so, both exist). Smoke OK, wincheck OK.

### 2026-10-24 - the second mission's gun flashes and punch effects

Harry: the flashes are right in the first mission, at the top left again in the second (VR training), punch effects
too. His log: MultiSampleMode 4X applied on the back buffer's surface 0x35B9C4; his captures (231217..231240) draw
whole frames into 0x03A04000 and 0x03A04A00 in turn, the second buffer through the front buffer's surface object, so
those frames' particles missed the 2x2 and landed at half their place. On the console the frame buffers take turns
at being the back buffer: sdk 22a2d73 applies the mode on any of them. Mission 1 headless unchanged, smoke OK,
wincheck OK. Next: Harry's test in the second mission.

### 2026-10-24 - ultrawide; fork main in sync

SDK: the fork's main (PGR2's send level, a vertex range check, short read logging, a recompiler report) merged into
`eon` (53d91b1) and the fork's main fast-forwarded to it: EoN, PGR1 and PGR2 smoke OK; EoN's firing test unchanged.
Widescreen: EoN has its own 16:9 mode, on with the console's widescreen flag (0x5AA59C), which the runtime reports
for a display 3:2 or wider: a wider view, anamorphic in 640x480, shown at 16:9 (4:3 and 16:9 outputs compared
headless). Ultrawide (aspect = "screen"): src/game/ultrawide.cpp widens the view factor 0x5AA550 (4/3 at 16:9; the
projection 0x61080 divides x by it) by the frame's width over 16:9 while 0xF6660 draws the views (0xF67A0 sets the
factor and draws in one call, so a change after it came too late) and after 0xF4B60. The HUD and menus are drawn by
a pass-through vertex program (oPos = v0 plus constants), not pretransformed vertices, so the renderers' 16:9
squeeze missed them: sdk 00f769f GameInfo::squeeze_screen_programs and gpu::ScreenProgram give such programs the
same squeeze, EoN opts in. Headless at 2.39:1 (FRAME_ASPECT_X100=239): more of the level to the sides, Bond in
proportion, HUD and menu text 16:9 and centred; full screen backgrounds (the menus' picture) still reach both edges,
stretched, as PGR2's full screen passes do. 16:9 smoke OK, wincheck OK. Next: Harry's test with aspect = "screen";
mouse aiming.

### 2026-10-24 - the ghost in the sky: supersampling only

Harry (D3D12): the gun flash is right; a faint copy of the buildings showed in the night sky. His capture
(193348) ran with EON_SUPERSAMPLE=1 left set in the shell. The ghost is the depth haze (draw 9318: pretransformed
quad, pixel shader 0x27B5B4, stage 0 the depth buffer 0x83C5C000 read as LIN_B8G8R8A8 bytes, stage 1 a bump-env
lookup into the 128x256 ramp 0x82021000, its alpha the haze): with supersampling it reads the depth at twice x (the
ghost floodlight at x 232 is the one at 462, same height), the game addressing its 1280 wide buffer while the
runtime keeps it 640. With EON_SUPERSAMPLE=0 (the default) Harry sees no ghost. Nothing to fix while the plain
buffers are the default; supersampling would need the runtime to keep the 1280 wide buffers. sdk 1b5c7b9: the
headless draw log gives a draw's multisample scale (aa).

### 2026-10-24 - the gun flash at the top left: MultiSampleMode 4X

Harry (D3D12): with the frame buffers made without supersampling (b0e80c3, which fixed the carousel's flicker) the
gun's flash, its tracer and the bullet sparks land at the top left; EON_SUPERSAMPLE=1 puts them back (with other
shadow oddities). Headless shows the same: a fire burning at (590,200) with supersampling sits at (290,105) without.
Cause: around its particles (0xFA3C0 .. 0xFA4F0, called from 0xAB9B0 and 0x259B50) the game, without supersampling
(0x35BBF4 clear), sets D3DRS_MULTISAMPLEMODE to 2 (4X) and vertex constant 8 to half the back buffer's width and
height; with supersampling it only switches MultiSampleAntiAlias. 4X on a buffer made without multisampling makes
the console draw the buffer as a 320x240 one, each pixel 2 by 2 of it: the particles are drawn at a quarter of the
pixels and stretched. The runtime kept the state but drew in the buffer's own pixels. sdk 5228627: State::aa_x,
aa_y, the mode (MultiSampleMode on the back buffer, MultiSampleRenderTargetMode on another target) over the samples
the target was made with (D3DPRESENT_PARAMETERS MultiSampleType), never below 1; the D3D12 and D3D11 backends and
the reference renderer draw in pixels that size (the screen constants, scissor and viewport). Headless now: the
fire in its place, the flash, tracer and shell casings at the gun (ten frames snapped while firing). Smoke OK,
wincheck OK. Next: Harry's test on Windows; then PGR1 and PGR2 smoke for the fork's main.

### 2026-10-24 - Windows: shadows right, full speed; the carousel's flicker

Harry (D3D12): the shadow under Bond is now as faint as on the console (fe7afee). The level runs at full speed:
1 to 13 frames in 10 s over 25 ms (all of them before the strip batching and the leak fix). The weapon carousel
now copies the frame (4bf191d: a colour target on the depth buffer's memory keeps the colour target when colour is
written) and shows its desaturated ghost of the copy (draw 11803: c0 0.30 0.59 0.11, alpha 0.5), but flickers
white: draw 11534 (pixel shader 0x27B5B4) samples a 640x480 LIN_B8G8R8A8 (0x40) texture whose data is physical 0,
and Bond goes white in the capture (153029). The header is filled from something the host leaves empty; sdk now
logs such a texture once with its header address. Next: the header, from Harry's next log (the carousel's button
is not Y, WHITE or the d-pad in the tutorial headless).

### 2026-10-24 - the shadow diamond on Windows: what the capture shows

Harry's D3D12 capture (.local/win/144836, F3 with XBE_CAPTURE_DRAWS): a light, diagonally hatched diamond under
Bond, the projected shadow's ground patch. The shadow pass binds a 640x480 colour surface (0x12) and a 640x480
D24S8 surface (0x2E), both pitch 2560, on the same memory 0x03043000 (SetRenderTargetFast, headers 0x849A00 and
0x8499D0), with a 128x128 or 256x256 viewport; the ground patches then sample 0x03043000 through 256x256 (pitch
1024, header 0x63A9AC) and 128x128 (pitch 512, 0x63A9C0) D24S8 texture headers. No SetTile covers that memory
(tiles 0 and 1 are the frame buffers 0x03A04000 and 0x03C5C000, pitch 0x1400).
D3D12 keeps the pass in a 640x480 depth target (the silhouettes are in its top left in the capture's z images);
a 256x256 depth texture finds no target of its size and reads guest memory, which the GPU never wrote. The
reference renderer reads guest memory too, but there, at the first sample in the level, the memory holds noise
in both layouts (no silhouette): it is not clearly right either. Open: how the console lays the pass out for those
texture headers; what EoN's character shadows look like on a console (or xemu) decides the fix (sample the
target's top left, or rebuild the texture's layout from the target on the GPU).

### 2026-10-24 - a soak test; the memory leak

scripts/soak_pad.sh (SOAK_PAD): the level, Quit, New Game, Ground Zero, over and over; run from a separate
worktree (/home/harry/eon-soak, its own .local). 20 minutes on 3d9aaef: no traps, frames to the end (70620),
repeated quit and reload cycles - but the process grew from 510 MB to 3858 MB (about 12.5 GB an hour).

Cause: SelectProgram made a new VertexShader on every SelectVertexShader, hundreds a frame here, and the renderers
and EndPrimitive keep each shader they meet (by pointer). Measured over 3 minutes in the level: +56 MB every 10 s.
sdk 63211f1: one object per declaration, program and stream layout, handed out again. Then 101 to 103 MB over the
same 3 minutes; the movies and the level unchanged; EoN, PGR2 and PGR1 smoke OK; the fork's main 63211f1.
The 20 minute soak again on 63211f1: no traps, frames to the end (70860), 94 MB at 5 minutes, 104 MB at 20
(+39 MB an hour, against 12.5 GB an hour before). On
Windows this also stops the backends making pipelines for new shader objects every frame.

### 2026-10-24 - a smoke test; driving.xbe left for a driving mission

scripts/game.env: SMOKE_PAD=scripts/pad/explore.txt, SMOKE_MENU="900 1500" (the THX and MGM movies, one draw a
frame). scripts/smoke.sh 150: SMOKE OK (movies 1 draw a frame, level 11532, no traps).

driving.xbe through the game's own launch, three attempts, stopped here: (1) run alone it falls back to the
developer track qlab (not on the disc); (2) a new save's Mission Select has only Ground Zero (MI6 Training
locked), the unlocks are in the profile, not found; (3) the flow's state table 0x2FD358 (handler 0x1EB00 ->
0x21DE0 -> 0x21D30(1) "D:\DRIVING.XBE", launch data the state object 0x31EA60, mission from 0x35B6EC, which
0x5DD3D fills from a sorted table of 12 byte records) is too deep to drive by pokes with confidence. Next: Harry
reaching a driving mission on Windows, or the profile's unlocks found.

### 2026-10-24 - the scan's false PlayEx; SDK to the fork's main again

sdk cc6857c: xbe_symbols drops a byte match the image's .XTLID lists under another export id (never this one):
5659's PlayEx signature had taken StopEx's thunk in both xbes. PGR2, PGR1 and Forza scan unchanged; EoN's scans
lose the false PlayEx, the hand overrides are gone, the generated symbols of both xbes are unchanged.
PGR2 smoke (race 2010 draws a frame) and PGR1 smoke (2812) OK on cc6857c; a PGR2 run to the race with logging
showed it never reaches the strip batching or the program rebuild. The fork's main fast-forwarded 6bded69..cc6857c.
The loading screen's strip: game code (0xFC740 via BeginPush, 0x26F6E0) pushes text vertices into 0x83043000
early on; the same memory is later the shadow maps and the loading picture. Left open (cosmetic, loading only).

### 2026-10-24 - Windows: the shadow pass, half the draws, the movies

Harry's first Windows build (D3D12): it boots and plays; a black square with hatched edges under Bond, more
glitches with the weapon carousel up, and every frame over 25 ms in the level.

- The square: the character shadows are a depth-only pass (cw=0) into a 128x128 or 256x256 D24S8 surface given as
  both colour target and depth buffer (0x03043000), sampled as a depth texture (PROJECT2D, compared with 0 as
  xemu does) by the ground patches redrawn under each character (pixel shader 0x27B5B4, stage 1 bump env).
  sdk 63e43e1: both GPU backends bind the depth target alone when the colour target is its memory (they made a
  colour twin and could drop the depth target). Harry: the square under Bond is gone.
- Draws: about 26000 a frame in the level, 14500 of them pushed index strips (the characters). sdk 8833e6b: Walk
  keeps the strips' triangles and draws them as one list before any other command and at the end of every walk.
  57 million draws over 4100 frames before, 24 million after, the frames the same. (A first version flushed only
  at the end of a walk, after the next object's constants: spiky characters; the flush now comes before any
  other command.) About 11500 remain: 8000 of them the ground patches under the shadows, one API draw each.
- Movies: each frame is a YUY2 640x480 texture drawn as an immediate quad (0x17FC, colour 0x194C, position
  0x1518) through program slot 0; the game calls SelectVertexShader(0, 0) and only then pushes the program into
  slot 0 (1E9C, 0B00..), reusing the slot for other programs in the frame. The runtime copied the program at the
  select: the quad went through the slot's previous program, off screen. sdk 8068dbc: the slot is kept and the
  selected shader rebuilt from program memory when pushed instructions change it. THX and MGM now play; the level
  and menus unchanged.
- The loading screen's strip: a 640x480 A8R8G8B8 texture at 0x83043000 (the shadow maps' memory) drawn dimmed;
  nothing writes there before it in the harness. Open.

### 2026-10-24 - SDK published; driving.xbe named and booted on its own; the menus

SDK: PGR2 smoke (this repo's sdk at 6bded69 in a PGR2 worktree: SMOKE OK, race 2221 draws a frame) and PGR1 smoke
(/home/harry/smoke-pgr1: SMOKE OK, race 2723) passed, neither touches the push buffer paths; the fork's main
fast-forwarded 2fbeb57..6bded69 and pushed with the task branch `eon`.

driving.xbe: the same QFE 4 library, so the CDevice layout moved to config/d3d8_qfe4.toml, included by both hand
configs (default.xbe's generated symbols unchanged). Its D3D functions matched against default.xbe's names (43;
SetGammaRamp begins its D3D section; not linked there: SetVertexShaderInput(Direct), Begin/EndPushBuffer,
SetRenderTargetFast, SetVertexShaderConstant1Fast), its D3D data by the instructions using default.xbe's (every use
agrees), DSOUND by .XTLID (PlayEx again the scan's false match), SetBackBufferScale 0x2A2870 by reading it. Built
with sdk/harness/build.sh -g generated/driving and run alone: CreateDevice (640x480, two back buffers, auto depth),
audio, then the tuning table's fallback track qlab (0x286F80), whose files are not on the disc, and a crash.
The game launches it from its flow (state handler 0x1EB00 -> 0x21DE0 -> 0x21D30(1): "D:\DRIVING.XBE" from
0x2B9ACC, the state object 0x31EA60 as launch data). So it needs a driving mission reached in default.xbe.

Menus: Quit from the pause menu (Game tab, Quit, Yes) leads to the main menu (Single Player, Multiplayer,
Options, over a looping movie), New Game, Mission Select (Ground Zero; MI6 Training locked). scripts/pad/menus.txt.

### 2026-10-24 - the characters draw: RunPushBuffer replays; the tutorial plays

The 64 buffers run with fixups were not recorded with BeginPushBuffer at all: Common 00020001, built with the
models and loaded. Decoded (one-off log): 132 no-ops (0x100, where the fixups write), a constant load (0x1EA4,
0xB80), then hundreds of index strips: begin 6, array elements 0x1800 (16 bit pairs) and 0x1808 (one 32 bit),
end. The vertex data, program and textures come from the API calls before the run; the fixup batch (BeginFixup
0x26F2B0, D3DPushBuffer_SetVertexShaderConstant 0x26F1F0: records of byte count, offset + 8, commands) loads the
bone matrices into the no-op block.

sdk 6bded69: RunPushBuffer copies the fixup batch into the buffer and Walks its commands; Walk draws array elements
and draw arrays with the bound vertex data. Buffers recorded here keep their draws (state and place) and replay them
between their commands; one recorded and run in the same frame twice (EoN's two frame buffers, 0x686F10 and
0x686F40) is drawn as it records from then on.

Bond, the soldiers, the helicopter and crates now draw. BLACK takes wall cover (it was the step the tutorial waited
on, not a stuck stick); scripts/pad/explore.txt plays steps 1 to 3 (cover, lock on with LT: red target markers,
fire with RT: ammo 30 to 21). The loading screen (frame 1800) still has a garbage strip along its top.

### 2026-10-24 - the training level draws: commands pushed while recording are read

The black frames after the movies had about 11000 draws each, every one with vertex shader handle 0x27D209 (the
library's static direct-input shader, 0x27D208: SetVertexShaderInputDirect 0x26E530 copies the inputs into it). The
engine selects its programs with SelectVertexShader(0x27D209 or 0, slot 0 or 8) and loads them with pushed commands
(0x1E9C), never LoadVertexShader. Logged: no program load ever reached the runtime, every selected program was zeros.
The loads are in the frame's own recording (the first RunPushBuffer's data begins 00041E9C 00000000): Walk only read
the scratch buffer. sdk: Begin/EndPushBuffer (0x26F040, 0x26F0B0, named here) wrapped, Walk follows the push into
the buffer being recorded and back. Program loads and selects now carry 24 of 32 dwords.

With none.txt the first boot goes from the movies to the training level ("Basic combat, step 1: Press [] for wall
cover"), drawn: the level, lights, fire, smoke, HUD and text; 4 minutes (13440 frames) without a trap or new
warning. scripts/pad/explore.txt: START opens the pause menu (drawn: Objectives, Game, Options). The left stick
moves nothing visible and Bond is not drawn: the skinned meshes (0xE9D30) patch bone matrices into a fixup
(0x26F2B0 begins it, 0x26F1F0 sets constants) and run a push buffer recorded at load time with it, which the
runtime does not replay (64 RunPushBuffer logged, 2 to 26 KB). The loading screen (frame 1800) has a garbage strip
along the top.

Next: replaying recorded push buffers with their fixups.

### 2026-10-23 - first boot: QFE 4 names and layout, the game's own frame buffers, the DVD's sectors; black after the movies

Each step, then what stopped the next run:
- D3D globals unknown at CreateDevice: RenderState 0x27A9F0, DirtyFlags 0x27A7E8, DeferredTextureState 0x27A7F0,
  PresentInterval 0x27ABEC (same instructions as PGR2's SetPixelShader, SelectVertexShader, Swap), Streams 0x27D148
  (QFE 4 moved it to the end of D3D's data; the vertex setup 0x27575F reads it like PGR2's 0x1C7A9F), and
  FvfShader 0x27D320 (the device init 0x270F7B), in config/eon.toml [data].
- CDevice layout: every instruction sdk/xdk/5659/layout.toml cites in PGR2 matched in EoN by its instruction window
  (numbers masked). Fields below +0x780 did not move, +0x780..+0x7A0 moved 4, from about +0x900 on 0x10. 28 keys
  in config/eon.toml [layout], each citing EoN's instruction; BaseVertex unverified (no SetIndices linked).
- 43 D3D functions the 5659 signatures miss, matched to PGR2's named QFE 1 bodies the same way; ambiguous ones by
  link order. Without them InitDefaultState and the fences ran the console code on device state the host lacks.
  SetTile 0x26C3F0 and RunPushBuffer 0x26ED10 by reading them (PGR2 links neither).
- The game makes its own frame buffers: BufferSurfaces 0x35B754 (1280x480, 2x horizontal supersampling, MultiSample
  0x1121) and 0x35BC70 (640x480), DepthStencilSurface 0x35BCA4 (D24S8), and asks for no auto depth; the runtime made
  its own, so GetDepthStencilSurface2 returned 0 and the game read through it. sdk 13fe175: those objects become the
  device's buffers, 640x480 (the supersampled size is not kept).
- DSOUND (QFE 1 like PGR2's, but EoN links another set): 6 exports named by .XTLID id (SetEG, StopEx,
  GetCurrentPosition, FlushEx, CreateSoundBuffer, XAudioCalculatePitch). The 5659 PlayEx signature took StopEx's
  thunk (same bytes, other callee); EoN exports no PlayEx, so PlayEx = 0 here. The signature needs fixing.
- Then a null object in the game's loading: XGetDiskSectorSize("D:\\") (0x623DA, from 0x5BD00) must be 2048 for the
  game to mount ACTION\ACTDAT1.VIV, ACTDAT2.VIV, STR.VIV (setting 0x484F46C1, mode 2); the runtime said 512 for
  every volume and the game looked for loose files. sdk 255d367: the disc reports a DVD's geometry.

Now: 120 s headless without a trap. The THX and MGM movies are opened (16 s, 21 s; eag_ntsc.xmv and in1_ntscw.xmv
are not on this disc and are skipped), STRENG.VIV loads, and from 32 s the game runs push buffers recorded earlier,
with fixups, every frame (64 logged). REF frames 600 to 4200 are black (the movies are an overlay the runtime does
not show; after them the front end draws nothing visible). The renderer counts about 8000 draws a frame.

Next: what the black front end draws: the replayed push buffers first (what they hold, whether the front end is in
them), and the draw count.

### 2026-10-23 - skeleton: the SDK template, two xbes, the first scans

The SDK's games template with EoN names; the SDK (hk21x/XboxXBERecomp main, 2fbeb57) as the sdk submodule. The disc
(title 45410042) has two executables, default.xbe (on-foot levels, `action/`) and driving.xbe (driving levels,
`driving/`), so two targets: EoN and EoNDriving (`GameInfo::images` lists both for the relaunch on
XLaunchNewImage). config/eon.toml and config/driving.toml are the hand configs over the two scans.

Scan with sdk/xdk/5659: default.xbe 84 of 250 functions, 7 of 13 data; driving.xbe 74 of 250, 5 of 13. The library
headers say why: every library is 5659 QFE 1 as in PGR2 except D3D8, which is QFE 4, and nearly all D3DDevice
functions miss (13 found only by their constants). No XNet/XOnline library is linked (the WSA/XNet misses are not in
the image); movies are XMV (Bink misses likewise). The DirectSound misses (CreateSoundBuffer among them) need a look.
