CAMELOT UNCHAINED CUSTOM UI  -  VERSION 12  -  SHAREABLE EDITION
================================================================

For game Update 0.55. The version number goes up with every addition or change.
Works with both versions of the game on Windows:
   - Steam
   - the Unchained Launcher (the UCE launcher, for backers who play outside Steam)

The custom UI adds new windows to the game's normal interface. The game's own
files are never changed, and nothing is sent anywhere: the windows only use data
the game already gives its interface.


CONTENTS
--------
   1. The custom windows
   2. What is in the zip
   3. Install - Step 1 (both versions): run Install.bat
   4. Install - Step 2a: Steam
   5. Install - Step 2b: Unchained Launcher (UCE)
   6. Moving or hiding the windows
   7. Saving your combat log to a file
   8. Uninstall
   9. If something goes wrong
  10. Licence


1. THE CUSTOM WINDOWS
---------------------
Each window shows in the game's HUD editor under the name in quotes.

A. COMMAND BAR  -  "Custom Command Bar"  -  bottom centre
   One-click buttons for the group commands: Follow and Assist (your friendly
   target), Face and Stick (your enemy target). Each button shows the name of
   the target it will act on, dims when you have no target of that kind, and
   shows its default key as a reminder.

B. PARTY WINDOW  -  "Custom Party Window"  -  left side
   One row per member: class, level, realm rank, distance and direction, zone,
   health, shield, class resource and stamina, plus buffs and debuffs. Dead
   members turn red. Left-click to target a member; right-click for the normal
   party menu. In a warband it shows your own group.
   Keep icons SM / CH / YGG under the title are coloured by the realm holding
   each zone's keep: green TDD, blue Vikings, red Arthurians.

C. COMBAT LOG  -  "Custom Combat Log"  -  bottom right
   Every combat line as it happens: damage done and taken, healing, resources,
   buffs, debuffs, kills and deaths. Filters: All, Done, Taken, Healing,
   Effects. Auto scrolls to the newest line; scroll up to pause, then click
   "Jump to newest" to resume. Shows a summary of each fight (damage, DPS,
   healing, top abilities). Can be saved to spreadsheet files (section 7).

D. MOVING TO  -  "Custom Moving Call"  -  above the Command Bar
   Three buttons that post "Moving to CH", "Moving to Ygg" or "Moving to SM" to
   your warband and/or party chat.

E. TOWER LOCKS  -  "Custom Tower Locks"  -  top right
   A captured support tower (Armory, Barracks, Church, Stable) can't be
   attacked for 2 minutes. Each locked tower gets a row with its new owner, a
   countdown and a bar. Optional sound when a lock ends.

F. RVR INVITES  -  "Custom RvR Invites"  -  left, next to the Party Window
   Post "X for RvR" in Zone, Realm, Guild or Shout chat (type it yourself or
   use the buttons) and for 3 minutes it invites everyone who answers with x.
   Lists each player and whether the invite worked.

G. LOW HEALTH  -  "Custom Low Health"  -  left, next to the Party Window
   Lists group members at 30% health or lower, lowest first, and flashes red
   while anyone is listed. Click a name to target them (handy for healers).

Also changed (not a window):
   HOTBAR - hover tooltips on hotbar abilities and items are turned off, so they
   no longer pop up over the screen in combat.


2. WHAT IS IN THE ZIP
---------------------
   ui\                      the custom interface (do not open or edit)
   Install.bat              copies the UI into place (no admin rights needed)
   Uninstall.bat            removes it again
   Save-CU-Combat-Log.bat   saves the Combat Log to spreadsheet files
   Save-CU-Combat-Log.ps1   (used by the .bat above)
   README.txt               this file
   LICENSE-MPL-2.0.txt      the licence


3. INSTALL - STEP 1 (BOTH VERSIONS): RUN INSTALL.BAT
----------------------------------------------------
1. Close Camelot Unchained completely.
2. Right-click CU-Custom-UI-v12.zip and choose "Extract All...", then
   "Extract".
3. Open the extracted folder and double-click Install.bat.
   - If Windows shows "Windows protected your PC", click "More info", then
     "Run anyway".
4. Wait for "Done. The UI is installed.", then press any key to close it.

Install.bat copies the UI to your own AppData folder:
   C:\Users\YOU\AppData\Local\CU-Custom-UI\ui
and puts this line on your clipboard, ready to paste (YOU is your Windows name):
   uiOverrideDirectory="C:\Users\YOU\AppData\Local\CU-Custom-UI\ui" overrideUI=1
The same line is saved in
   C:\Users\YOU\AppData\Local\CU-Custom-UI\launch-option.txt
in case the clipboard gets overwritten. Keep the quotes exactly as they are.

Now do Step 2a if you play through Steam, or Step 2b if you play through the
Unchained Launcher. The Install.bat window only mentions Steam; Launcher
players follow 2b below.


4. INSTALL - STEP 2a: STEAM
---------------------------
1. In Steam, open your Library, right-click Camelot Unchained and choose
   Properties.
2. On the General page, click in the Launch Options box.
3. Press Ctrl+V to paste the line from Step 1. If the box already has other
   options (for example --ignoreSystemMemoryCheck=1), add a space after them
   and paste at the end.
4. Close the Properties window and press Play.
Steam remembers Launch Options, so you only do this once.


5. INSTALL - STEP 2b: UNCHAINED LAUNCHER (UCE)
----------------------------------------------
1. Open the Unchained Launcher and sign in.
2. Choose Camelot Unchained and the server you play on, as usual.
3. Hold down the Alt key and click Play. A command line box opens instead of
   the game starting straight away.
4. Click at the end of any text already in the box, type a space, then press
   Ctrl+V to paste the line from Step 1 (or copy it from launch-option.txt).
5. Confirm the box to start the game.
If the custom windows are missing on a later start, the launcher did not keep
the line: hold Alt when you click Play again and paste it in the same way.


ONCE THE GAME STARTS
--------------------
The custom windows appear where listed in section 1:
   - Command Bar: bottom centre
   - Party Window: left side
   - Combat Log: bottom right
   - Moving To: bottom centre, above the Command Bar
   - Tower Locks: top right
   - RvR Invites: left side, next to the Party Window
   - Low Health: left side, next to the Party Window
The game reads the interface only when it starts, so after installing or
updating, quit the game fully and start it again.


6. MOVING OR HIDING THE WINDOWS
-------------------------------
Open the game's HUD editor (Esc menu, then the edit UI / HUD option) and drag
any window named "Custom ..." where you want it.


7. SAVING YOUR COMBAT LOG TO A FILE
-----------------------------------
1. Play with the Combat Log's Record switch on (red dot, on by default).
2. Double-click "Save CU Combat Log" on your Desktop (Install.bat put it there),
   during play or after you quit.
3. A folder opens: Documents\CU Combat Logs, with two files per play session:
     Combat <date> <time>.csv  - every combat line
     Fights <date> <time>.csv  - one row per fight with totals
   Open them in Excel or Google Sheets.
If it can't find your game folder (for example a Launcher install outside
Steam), it asks you to paste the folder path: that is the folder holding the
game's Log_*.txt files.


8. UNINSTALL
------------
1. Close Camelot Unchained.
2. Double-click Uninstall.bat in the extracted folder. It removes the UI and the
   "Save CU Combat Log" Desktop shortcut. Saved files in Documents\CU Combat Logs
   are kept.
3. Steam: right-click Camelot Unchained, choose Properties, and delete the
   uiOverrideDirectory=... overrideUI=1 text from Launch Options.
   Unchained Launcher: just click Play normally (without Alt). If you saved the
   line in the launcher's box, hold Alt, click Play and delete it.
The game is back to its normal interface.


9. IF SOMETHING GOES WRONG
--------------------------
- Nothing changed in game: check the line from Step 1 was pasted (Steam Launch
  Options, or the Launcher's Alt+Play box), the quotes are still there, and
  you restarted the game completely.
- The game updated and the interface looks broken: remove the line (see
  Uninstall step 3) to go back to the normal interface right away, then ask
  for an updated version.
- Health and buffs show "no data" for some party members: the game only sends
  that for members near you. Name, class and zone still show.


10. LICENCE
-----------
Built from the studio's open-source Camelot Unchained UI, which is licensed
under the Mozilla Public License 2.0. The custom windows are under the same
licence. See LICENSE-MPL-2.0.txt.
