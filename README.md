# Gambits Revamped: releases

**FFXII-style Gambits for your Squad mates in XI Forever Offline.** You give each mate a list of rules in a window in the game. She reads the list from the top down and does the first rule that can act.

> **Unofficial add-on.** Gambits Revamped is made by one player for fun. It is not made, checked or supported by the XI Forever team, and it is not part of their launcher. Please do not take problems with it to them. Bring them here.
>
> **Test builds.** Every release so far is a test build. Each release page says plainly what was played in the game and what was only checked by tests.

**[Download the latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest)** | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases) | [Wiki](https://github.com/SirTanta/gambits-revamped-releases/wiki)

### Watch it

[![Gambits and GearSwap, Test Build 0.1.1, 4 min](https://img.youtube.com/vi/EaI9bDOiY44/hqdefault.jpg)](https://youtu.be/EaI9bDOiY44)

**Gambits and GearSwap, Test Build 0.1.1** (4 min, 2026-12-10). Click the picture to play it on YouTube. More videos are in [Videos](#videos).

| [![5 minute demo](https://img.youtube.com/vi/qGjzHNB0p54/mqdefault.jpg)](https://youtu.be/qGjzHNB0p54) | [![Demo](https://img.youtube.com/vi/eBnt3yoRARs/mqdefault.jpg)](https://youtu.be/eBnt3yoRARs) | [![Menu demo](https://img.youtube.com/vi/nQ9Jzn5r7N0/mqdefault.jpg)](https://youtu.be/nQ9Jzn5r7N0) |
|---|---|---|
| 5 minute demo, 12-09 | Demo, 12-07 | Menu demo, 11-22 |

These videos were recorded on earlier test versions, before 0.1.5b.

This repository holds downloads and manuals only. There is no source code here.

## Contents

- [What it does](#what-it-does)
- [See it](#see-it)
- [Everything in it, area by area](#everything-in-it-area-by-area)
- [Which XI Forever versions it works with](#which-xi-forever-versions-it-works-with)
- [Which download do I need?](#which-download-do-i-need)
- [Install in two minutes](#install-in-two-minutes)
- [After XI Forever updates](#after-xi-forever-updates)
- [What the install changes](#what-the-install-changes)
- [Undo it completely](#undo-it-completely)
- [How a rule works](#how-a-rule-works)
- [What Activate and Deactivate really do](#what-activate-and-deactivate-really-do)
- [Check your download](#check-your-download)
- [Known issues](#known-issues)
- [Troubleshooting](#troubleshooting)
- [Report a problem](#report-a-problem)
- [Videos](#videos)
- [Release history](#release-history)
- [Wiki and manuals](#wiki-and-manuals)
- [Licence](#licence)

## What it does

- **A rule list per job.** Each rule is a line: a **Target**, a **Condition** and an **Action**. For example: the party member with the lowest HP, under 50 percent, Cure.
- **Edited in the game.** Type `/gambit`, pick a Squad mate in the sidebar, add rules, save, and switch them on.
- **Your own character too.** Your character has its own tab with the same kind of lists. It is off by default, and a gambit never moves, targets or engages your character.
- **Heals, buffs, songs, positioning and weapon skills** are all things a rule can do.
- **Gear Gambits.** Gear sets driven by gambit lines. Experimental, and off by default. With it off, no gear code loads or runs.
- **Mate gear swaps change stats, not looks.**
- **Debug report.** A button that collects what a problem report needs.
- **Option switches** for Bard song radius, Raise grace, Mate gear swap and Gear wrappers.
- **Reversible.** The installer backs up every file it touches, and a restore puts XI Forever back byte for byte.
- **A small footprint.** Three small edits in XI Forever's server files, plus one Ashita load line. Everything else lives in its own folders.

A mate does nothing from Gambits Revamped until you press **Activate** for her. A mate you have not activated plays as plain XI Forever.

## See it

Real screenshots of the `/gambit` window in the game. The squad bar is on top, with one tab per mate and your own character first. Some were taken on earlier test builds, so small details can differ from the current release.

| Options | Gambit rows | Gear sets |
|---|---|---|
| ![Options menu: squad, look, lists, experimental](docs/img/gambits-options-menu.webp) | ![Gambit rows editor for the PLD: every gambit your character runs, with ON and OFF](docs/img/gambits-rows-editor.webp) | ![Gear sets: Offense, Defense, Idle and Casting sets and what is worn now](docs/img/gambits-gear-sets.webp) |

| Call the squad from the window | The squad out and active (PLD) | The squad out and active (THF) |
|---|---|---|
| ![Nobody out: Call squad, Stop all and Ask in the squad bar](docs/img/gambits-call-squad.webp) | ![Five mates out and Active, Deactivate all, Squad actions ON, the PLD list](docs/img/gambits-squad-active-pld.webp) | ![Squad actions OFF, a mate's THF Full list with Movement 9 of 9](docs/img/gambits-squad-active-thf.webp) |

| Gear Gambits (experimental) | Ask the squad and the Gambits button |
|---|---|
| ![Gear Gambits: the built-in GearSwap-style editor, live sets and what is worn now](docs/img/gambits-gear-gambits.webp) | ![The Ask the squad window and the floating Gambits button in game](docs/img/gambits-ask-and-button.webp) |

A closer look, from a 0.1.5 test build:

| Ask the squad | Options, with the four Revamped overrides | Gear window |
|---|---|---|
| ![Ask the squad: buffs, recovery, travel, squad orders and teleport](docs/img/ask-the-squad.webp) | ![Options: theme, the four Revamped override switches, lists, debug report and About](docs/img/options-panel.webp) | ![The small Gear window, and the same window with Switches, Modes and Sets open](docs/img/gear-mini-window-tall.webp) |

| Your own character's gambit rows (PLD) | Gear Gambits editor | Choosing a piece of gear |
|---|---|---|
| ![The player gambit rows editor for a Paladin](docs/img/player-gambit-rows.webp) | ![Gear Gambits editor with the stat table and swap changes](docs/img/gear-gambits-editor.webp) | ![Choosing a piece for a slot, with item details and Confirm](docs/img/gear-gambits-piece-chooser.webp) |

| A mate's Gear Gambits, live | The whole window: first-run question, squad bar, THF list and gear |
|---|---|
| ![A mate's Gear Gambits Live tab: what she wears and what your gear gives](docs/img/mate-gear-live.webp) | ![The first-run question, the squad bar and a mate's Gear Gambits](docs/img/squad-overview-thf-gear.webp) |

From an earlier test build:

| The window, a tour | Your own character's panel | Next to XI Forever's Squads window | In a fight |
|---|---|---|---|
| ![Gambits Revamped window tour, an early build](docs/img/window-tour-early-build.jpg) | ![The player panel and the action picker, an early build](docs/img/player-panel-early-build.jpg) | ![Gambits Revamped beside the Squads window, an early build](docs/img/gambits-next-to-squads-early-build.jpg) | ![The squad in a fight, an early build](docs/img/in-a-fight-early-build.jpg) |

- You can call the squad straight from the Gambits Revamped window (Call squad), and Dismiss all sends them away again.
- **Turning Squad actions OFF is recommended.** Your mates still follow, but only Gambits decides what they do. The bar shows "Squad actions: OFF" and the footer explains it.
- **Gear Gambits** is the built-in GearSwap-style editor. It is in progress, needs more testing, and is off by default (Options, Experimental).

The videos are further down, in [Videos](#videos).

## Everything in it, area by area

Marks: **played** means it was seen working in the game on a real test session. **built** means it is in the release and covered by tests, but nobody has played it yet. We do not claim more than that.

### The gambit editor

- **One bar per rule:** ON/OFF, Target, one Condition, Action. Click the condition or the action to get a slide-in pick list. *(built)*
- **Save with Ctrl+S**, an unsaved-changes dot, undo and redo. *(built)*
- **Three tiers per job: Starter, Standard, Full.** A tier button loads the engine's own list for the mate's job. *(played for the five core jobs, built for the rest)*
- **Presets and Reset to preset.** A list returns to the pattern its tier ships with. Nothing is sent until you Activate or Save. *(built)*
- **Reorder** with the up and down arrows, or **Move mode** (press M; Up and Down carry the row, Enter drops it, Esc cancels). *(built)*
- **Move first:** a rule can send the mate to a spot before it acts. The picks are: stay, follow, behind the foe, beside the foe, beside the tank, behind the tank, backline, within reach of the group, within reach of the target. You set a timeout (1 to 30 seconds) and a tolerance (0 to 5 yalms). *(built)*
- **Rows that are not proven yet show as locked** and never run, so a half-finished rule can't surprise you. *(built)*
- **Window extras:** eight themes, font and size, Reduce motion, Quiet chat (hides machine lines), a notes vault, per-theme row numbers. *(built)*

### Taking over a mate

- **One owner per mate.** A mate is either run by Gambits Revamped or by XI Forever's own Squads. Never both. *(played)*
- **Activate and Deactivate** per mate, and an **Activate Gambits Revamped** button for the whole squad. Deactivate hands everything back. *(played on 0.1.5b)*
- **Stop all** gives every mate back to Squads at once and switches your own automation off. *(built)*
- **A mate remembers she was Active** through a login, a recall or a zone change. *(played)*
- **Squad Action on or off** works with Squads' own switches. If you turn a Squads action on for a mate, she can stay with Gambits or be handed over, your choice. *(played)*
- **Nothing happens to a mate you have not Activated.**

### Your own character

- **A list per job**, all 21 jobs, in Starter, Standard and Full. *(built)*
- **Automate my character** is a per-job switch, **off by default**, and your login, zone or job change never turns it on. *(built)*
- **Hard limits:** it never moves, faces, retargets or engages for you. It sends only spells, job abilities, weapon skills and ranged attacks on your current target, on you, or on a party member. Rows that walk, stand, pull or speak are skipped for your character. Any manual input of yours pauses it for 2 seconds. It never writes in chat. *(built)*
- **Weapon skill timing:** it waits after your own actions, never fires twice on the same TP, and stays out of the way of a party skillchain. *(built)*

### 21 jobs, each with its own rules

Every list opens with the sensible basics: food, a hold in town, hate holds and a KO hold. Fighters get a rule that keeps weapon skills off crowds.

| Job | What its rules do |
|---|---|
| WAR | Berserk, Warcry, Aggressor, Retaliation, Mighty Strikes; stands behind the foe; weapon skill ladder; can take the tank role (Provoke, Defender) |
| MNK | Boost, Dodge, Focus, Counterstance, Chakra when hurt, Mantra, Chi Blast, Footwork, Hundred Fists; stands behind the foe |
| WHM | Cure sized to the missing HP, Curaga, status cures (Erase and the -na spells), Regen, Protectra and Shellra, Haste for every melee mate, a Raise ladder, Benediction, Divine Seal, backline stand *(played)* |
| BLM | Nukes that open with Tier I and step up one tier per nuke, magic burst on a skillchain window, Aspir, Convert, Manafont, Sleep, Bind, Stun, rescue cure and raise, backline stand *(played)* |
| RDM | Cure, Haste, Refresh, Phalanx, Protect, Shell, Slow, Paralyze, Blind, Convert, Chainspell, Composure, Stoneskin, Blink, nukes, -na spells, Raise steps |
| THF | Sneak Attack and Trick Attack, Sneak Attack and Trick Attack paired with a SAM, lines up behind the foe, close skillchain rows, Hide, Perfect Dodge, flee, Utsusemi, Steal *(played)* |
| PLD | Flash, Provoke, Sentinel, Defender, Rampart, Shield Bash, Holy, Invincible, cures, Phalanx, rules to win hate back, front stand |
| DRK | Last Resort, Souleater, Weapon Bash, Stun, Drain, Aspir, Arcane Circle, Dark Seal, Dread Spikes, Blood Weapon; stands behind the foe |
| BST | Call Beast, Pet Fight, Reward, Ready, Familiar; weapon skills; never Charm |
| BRD | Minuet, March, Ballad (only for casters under an MP limit), Madrigal, Magic Finale on a foe buff, Mazurka when you travel, Soul Voice, Nightingale, Troubadour; picks one song spot per fight *(played)* |
| RNG | Shoot, Barrage, Sharpshot, Scavenge, Camouflage, Shadowbind, Unlimited Shot, ranged flank, backline stand |
| SAM | Third Eye, Meditate, Hasso, Seigan, Warding Circle, Sekkanoki, Meikyo; stands behind the foe; weapon skill ladder *(played)* |
| NIN | Tank rules (Provoke, shadows, Defender, Yonin, Innin), debuff ninjutsu, Sange, weapon skills |
| DRG | Call Wyvern, Spirit Link, Deep Breathing, Spirit Surge, Jump, High Jump, Super Jump, Ancient Circle, Angon |
| SMN | Summons by level, Assault, blood pact wards and rages, Elemental Siphon, Avatar's Favor, Astral Flow; backline |
| BLU | A line casts the strongest affordable spell of a set, so no spell slot setup is needed; heals, buffs, Stun, Slow, burst and chain affinity |
| COR | One line per roll (skipped while Busted), Double-Up, Fold, Quick Draw shots |
| DNC | Steps, Flourishes and Waltzes with Finishing Move and TP guards |
| SCH | Light and Dark Arts, cure, regen, helix, nukes with Accession, Perpetuance, Immanence, Alacrity, Sublimation, Raise steps |
| GEO | Indi and Geo bubbles, a bubble spot that covers every fighter, cure only through a WHM sub |
| RUN | Flash, Vallation, runes, Swipe, Valiance, Swordplay, Pflug, Lunge, Vivacious Pulse, Regen, Aquaveil, Battuta, Rayke, Foil; level 75 cap |

Notes: the lists follow the level 75 era. Spells a mate has not learned are skipped quietly. Only the five marked jobs (WHM, BLM, THF, BRD, SAM) had a real play session. The other 16 jobs are built and tested, not yet played.

### Positioning and movement

- **Foe to tank axis** that stays stable and does not flip when a mate holds hate. *(played)*
- **Melee behind the foe,** with the SAM and THF on different rear sides, kept inside weapon reach. *(played)*
- **Healers side by side behind the foe,** out of the foe's front cone and within reach of the tank and every damage dealer. *(played)*
- **One Bard song spot per fight,** just behind the rearmost member inside the song radius, picked after the party settles and only re-picked when someone leaves the radius. *(played)*
- **A wall fallback:** when the spot behind is blocked, the other side is used. *(played)*
- **Stall recovery and a hold for casters who are out of place,** so a mate does not stand in a bad spot casting nothing. *(played for stall recovery, built for the hold)*
- **Stock XI Forever movement** stays in charge between fights, in camp and on a pull.

### Skillchains and combat

- **Skillchains read the foe's own skillchain state:** open, formed, window left. Openers and closers are named in the rules, with one closer per chain. *(built)*
- **Partners wait for each other:** an opener waits for a partner who can close and is within reach; a THF holds back while a SAM is near 700 TP with no chain open. *(built)*
- **Sneak Attack on the closer,** only before a closing weapon skill. *(played)*
- **Magic burst** on the open window. *(played)*
- **Hate rules:** weapon skills wait until the tank holds hate, steadily, with a margin; damage dealers hold when hate rises. *(played for the holds)*
- **Tier I opener** on every BLM fight. *(played)*
- **Tank rows:** Flash, then Provoke, then engage the same foe; reclaim rows when hate drops. *(built)*
- **MP limits** for Ballad, and rest and food limits out of combat. *(played for Ballad)*
- **Magic Finale** on a foe buff. *(played)*
- **Mazurka** out of combat when you move. *(played)*
- **KO and Raise:** mates stay after you are KO'd and raise from a spot no foe sees, with a 10 second grace. *(played)*

### Ask the Squad

Opened with the **Ask** button or `/gambit ask`. One mate answers with one line, and you type nothing.

- **Buffs:** Sneak, Invisible, both, Deodorize, Haste, Protect, Shell, Refresh, for you or for everyone. *(played for Sneak, Invisible, Protect)*
- **Recovery:** Raise, Cure. *(played)*
- **Travel:** Warp, Escape, Mazurka, and the teleports Holla, Dem, Mea, Altep, Yhoat and Vahzl. *(played)*
- **Squad orders:** Attack my target and Stop, drawn only when the server supports them. *(built)*
- **Clear reasons.** If she can't, the reply says why ("It cannot be cast in this area", "Refused by the game here"). *(played)*

### Gear Gambits (experimental, off by default)

- **Gear sets driven by gambit lines** for your own character: Wear rows, GearSwap import and export, Mote and LuAshitacast import and export, and a sandboxed GearSwap Lua. Switch it on under Options, Experimental. With it off, no gear code loads. *(built)*
- **Mate gear swaps change stats, not looks,** and only with pieces she actually has. The Mate gear swap switch is in Options. *(built)*

### Safeguards and diagnostics

- **A fail-safe handshake.** If the hooks are missing or the wrong version, no mate is taken.
- **Everything is reversible:** backup first, check every file after, automatic roll back on any failure, byte-exact restore.
- **Crash guards:** every call into the game is protected, so a bad line can't take the server down.
- **A debug report button, a Status tab, a Copy button for error logs, and Report a Problem.bat.**
- **Detailed logs:** every row that fires, every walk and every arrival is logged with the row it came from, so "why did she do that?" has an answer.

### Ready, but not in this release

- **Alliance Gambits:** shows "coming soon" and nothing runs.
- **Skillchain automation across the party (Tactician),** the update guard, and the in-game "update available" notice are planned.

## Which XI Forever versions it works with

Open `VERSION.txt` in your XI Forever folder to see your version.

| XI Forever version | Gambits Revamped | Played in game? |
|---|---|---|
| v0.4.30 | 0.1.5c (test build) | **Not yet.** Checked by tests on the real v0.4.30 files only. 0.1.5b refuses v0.4.30, so use 0.1.5c. |
| v0.4.29 | 0.1.5b and 0.1.5c | Yes, on 0.1.5b |
| v0.4.28 | 0.1.5b and 0.1.5c | Yes, on 0.1.5b |
| v0.4.15 to v0.4.24 | accepted by the installer | No |
| v0.4.25 to v0.4.27, and v0.4.31 or later | **refused** | The installer changes nothing |

When XI Forever ships a new version, the installer refuses it until a Gambits Revamped release names that version. **If you are on a supported version, look here before you press Update in their launcher.**

## Which download do I need?

Each release page offers up to three files. Pick by your situation:

1. **The full installer** (`Gambits-Revamped-<version>-for-XI-Forever-<version>.zip`). Works from nothing. If you are not sure, take this one.
2. **The patch "update from 0.1.5b"**. For players who already have Gambits Revamped installed and working. It changes only the add-on's own files and does **not** put the XI Forever hooks back.
3. **The patch "update from live v0.4.30"**. For players who had Gambits Revamped, then updated XI Forever to v0.4.30, so XI Forever replaced the hooked files. It puts the hooks back, with a backup and a revert. (Offered on 0.1.5c.)

## Install in two minutes

1. Close the launcher, the game and the server.
2. Download the full installer from the [Releases page](../../releases) and check it against the published SHA-256 (see [Check your download](#check-your-download)).
3. Unzip the whole zip into a normal folder.
4. Double-click **Install Gambits Revamped.bat**. It finds your game folder and asks you to confirm. It checks your XI Forever version, lists what it will do, and asks "Install now? (y/n)".
5. It backs up every file first, installs, then checks every file again. If anything fails, it puts everything back by itself. It ends with `DONE`.
6. Start the launcher, then the server, then the game. Type `/gambit`.

No Python is needed. The install is safe to run twice. A second run only fixes what is missing.

## After XI Forever updates

An XI Forever update replaces the three files we edit, so the hooks are gone and Gambits Revamped stops acting. To fix it:

1. Check the supported-versions table above. If your new XI Forever version is on it, go on. If not, **wait** for a release that names it. The installer refuses an unsupported version and changes nothing.
2. Run **Install Gambits Revamped.bat** again from the newest full installer (or the patch "update from live" for your version). It puts the hooks back.

**The first start after updating to v0.4.30 is slow.** That is XI Forever's own update: its launcher downloads the December game data (several GB, in parts) and checks tens of thousands of files before Play works. When we tried it, the launcher log showed this was the cause. Wait for the download to finish before starting the server. To see how far it is, open `logs\launcher.log` in the game folder.

## What the install changes

Files it adds (none of XI Forever's own files are overwritten by these):

- The add-on window: `Ashita\addons\GambitsRevamped\`
- Our engine (Lua files) in `server\modules\custom\lua\`
- Two helper tools: `tools\gambits_reapply.py` and `tools\reapply\`

The three XI Forever files it edits, on v0.4.28, v0.4.29 and v0.4.30:

1. `server\modules\custom\lua\squad.lua`: a few small tagged hooks.
2. `server\modules\custom\lua\squad_idle.lua`: a few lines changed.
3. `server\modules\init.txt`: one line added.

The hooks are merged into your file. If a hook cannot be merged cleanly, the installer stops and changes nothing. XI Forever's own Gambits line stays on.

On your PC it also adds one line to `Ashita\scripts\xiforever.txt` (`/addon load GambitsRevamped`) and writes `config\revamped.json`.

It never touches your game client files, your database, your characters or any `.cpp` file.

## Undo it completely

Close the launcher, the game and the server, then run **Restore XI Forever.bat** and pick the backup you want. Every file it changed goes back exactly as it was. Backups are under `<game folder>\backups\`.


The `/gambit` window:

- **A sidebar** of your Squad mates, and your own character.
- **The rule list** for the selected job: add, reorder, save and switch lines on or off.
- **Activate and Deactivate** per mate. Deactivate restores the mate to plain XI Forever.
- **Status** tab: what a mate is doing and why.
- **Gear Gambits** tab (experimental, off by default).
- **Options:** the four switches above, plus the About page with a link to this Releases page.
- **Debug report** and **Report a Problem.bat** for problem reports.

A full page for every screen and every action is being built in the [wiki](../../wiki).

## How a rule works

A rule has three parts:

- **Target:** who or what it looks at (the party member with the lowest HP, the enemy, yourself).
- **Condition:** when it applies (HP under 50 percent, a buff is missing, the mate is far from the target).
- **Action:** what the mate does (cast Cure, use a weapon skill, move into position).

The mate reads the list from the top down and does the first rule that can act. The same lists drive heals, buffs, songs, positioning and weapon skills.

## What Activate and Deactivate really do

- **Activate** hands a mate to Gambits Revamped. Her rule list starts to run. Gambits Revamped never starts anything for your own character.
- **Deactivate** hands her back. Everything that Activate changed is put back.
- A mate you have not activated is not touched by Gambits Revamped at all.

## Check your download

Each release gives a SHA-256 value for each file. Check that yours matches before you install.

In PowerShell, in the folder with the zip:

```
Get-FileHash .\<file name>.zip -Algorithm SHA256
```

The two values must match (upper or lower case does not matter). If they differ, download again and do not install. The installer also checks every file inside the package against its own list, and stops if one is damaged.

## Known issues

The release page and the manual list the current known issues for that version. The honest summary for every release so far: it is a test build, not every job has been played, and alliances with Gambits-run mates are untested.

## Troubleshooting

- **The installer says my version is not supported.** Nothing was changed. Wait for a release that names your version.
- **I pressed Update in the launcher and Gambits Revamped stopped.** Run the installer again (see [After XI Forever updates](#after-xi-forever-updates)).
- **Play is slow or disabled after an XI Forever update.** That is the launcher downloading and checking game data. Open `logs\launcher.log` and wait.
- **I want it gone.** Run **Restore XI Forever.bat**.

## Report a problem

- Run **Report a Problem.bat**, or open an issue here: [New issue](../../issues/new/choose), using the bug report form.
- Or post in the Gambits Revamped channel on Discord.

Please include the version and build, your XI Forever version, what happened, the steps to repeat it, any chat or log lines, and screenshots. If the game froze, leave it frozen and say so before you close it.

## Videos

Videos of Gambits Revamped running in XI Forever Offline, newest first. All of them were recorded on earlier test versions, before 0.1.5b, so what you see may differ from the current release.

| Date | Video | What it shows |
|---|---|---|
| 2026-12-10 | [Gambits and GearSwap, Test Build 0.1.1](https://youtu.be/EaI9bDOiY44) (4 min) | The 0.1.1 test build: picking a target, a condition and an action, and Gear Gambits (GearSwap) changing gear when you stand, fight, cast or use a weapon skill. Has chapters. |
| 2026-12-09 | [5 minute Gambits Revamped demo](https://youtu.be/qGjzHNB0p54) (5 min) | A 5 minute fight with Squad mates running Gambits Revamped rules. |
| 2026-12-07 | [Gambits Revamped demo](https://youtu.be/eBnt3yoRARs) (1 min 41 s) | An early demo. |
| 2026-11-22 | [Menu demo](https://youtu.be/nQ9Jzn5r7N0) (2 min 26 s) | The first look at the `/gambit` menu, from before most of the features existed. |


## Release history

See the [Releases page](../../releases) for every version, with notes, files and hashes.

| Version | For XI Forever | Status |
|---|---|---|
| 0.1.5c | v0.4.28, v0.4.29 and v0.4.30 | Test build. Adds XI Forever v0.4.30 support. Not yet played in game on v0.4.30. Alliances with Gambits mates are untested. Three downloads: full installer, patch from 0.1.5b, patch from live v0.4.30. |
| 0.1.5b | v0.4.28 and v0.4.29 | First public release. Played in game on v0.4.29. |

## Wiki and manuals

- The [wiki](../../wiki) has a page for each screen and action (in progress).
- Each release attaches the player manual and tester checklist.
- [QUICKSTART.md](QUICKSTART.md) is the short version.

## Support the project

Gambits Revamped is free and unofficial, and it's a month of work by one person. If it makes your game better and you want to say thanks, you can send a tip. It's never required, and every download works without it.

It also helps with my hot chocolate habit, which my wife keeps tempering. Tips help the cause.

[Send a tip](https://www.paypal.com/biz/profile/JTanta)

## Licence

GPL-3.0. See the LICENSE file shipped in each zip.
