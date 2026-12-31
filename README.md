# GambitsRevamped

**Tell each mate what to do and when, one line at a time.**

> ## Upgrade: GambitsRevamped is now part of TantaSuite
> **[Download TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases)** to get the current GambitsRevamped. It is made for XI Forever Offline **v0.5.10** and also installs on v0.5.0 and v0.5.7. Please stay on v0.5.10 for now.

> **Version 0.1.5d and everything before it is the older, separate edition.** Those downloads stand on the [Releases page](https://github.com/SirTanta/gambits-revamped-releases/releases) of this repository. They were made for older versions of XI Forever, up to v0.4.30. **They do not fit v0.5.0 or later.** The current version is 0.2.20. It comes inside TantaSuite: [download TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases).

A free, unofficial add-on of TantaSuite. Version 0.2.20, a preview.

For XI Forever Offline **v0.5.10**. It also installs on v0.5.0 and v0.5.7. Please stay on v0.5.10 for now: on a later version Setup changes nothing and says so.

> **This is a preview.** Things can go wrong. The setup keeps a copy of every file it changes. It can refuse a way back after an update of XI Forever, or when a saved copy is damaged; **Remove everything** takes TantaSuite out then: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove). I used an earlier test build, 0.2.8, in my own game. What was tested, and where, is in the [release notes](https://github.com/SirTanta/gambits-revamped-releases/releases).

**What was tested.** On a test server with v0.5.10 (with the build just before this one, whose server files are the same): the standard check with five mates and a fight, camp together with GambitsRevamped, and a mate put into a wall who comes out within seconds. Automatic tests: more than 5,600 for the mates and data and 1,145 for Gear pass. Six fail: five compare the tab with the older separate window, which looks different on purpose, and one does not allow any change to two files that I changed on purpose. I know of no fault in the add-on behind them. Nothing of this version was tested on v0.5.0 or v0.5.7. I have played TantaSuite 0.2.0 and fought with it in my game; the pictures here show its menus.

**Download:** TantaSuite, all in one, on its [Releases page](https://github.com/SirTanta/tantasuite-releases/releases). There is no file in this repository for the current version.

![From Ready to the first cure](pictures/gambits-first-time.gif)

*A drawing with made-up mates, not a picture from the game.*

## What it is

GambitsRevamped lets you write what each mate of your squad does, in short lines. A gambit is one line: who it is about, when it applies, and what to do. "Ally under 50% HP: Cure." Your mate reads the list from the top and does the first line that fits. Gear for your mates and for your own character is in the same tab.

## In the game

![A Thief mate's list, with all five mates shown as Active.](docs/img/gambits-thief.webp)

*A Thief mate's list, with all five mates shown as Active.*

![A Bard's list with its lines in folding groups, and the last thing the mate did shown at the top.](docs/img/gambits-bard.webp)

*A Bard's list with its lines in folding groups, and the last thing the mate did shown at the top.*

![Picking what a line does, here from the wait and stop choices.](docs/img/gambits-pick-action.webp)

*Picking what a line does, here from the wait and stop choices.*

![Gear for my own character: saved sets, what I wear when, and what the gear gives.](docs/img/gear-sets.webp)

*Gear for my own character: saved sets, what I wear when, and what the gear gives.*

![A mate's pieces, place by place.](docs/img/gear-pieces.webp)

*A mate's pieces, place by place.*

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. Its page: [TantaSuite](https://github.com/SirTanta/tantasuite-releases). Help for all of it: [the wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | In the wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

## Where it comes from

GambitsRevamped started from **Gambits**, XI Forever Offline's own add-on (version 0.2.2). The window, the job tabs, and Export and Import began there, and its authors keep their rights to them. The squad mates themselves are the work of the XI Forever Offline team. The rules for what a mate can do are partly code from their server, and the game data behind the lists was read from its files. Gear for mates follows XI Forever's own gear sets: the moments and their words, the rules for pieces that do not go together, and which stats count. That server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. Four colour themes come from **FFXIPort** by wildthing.

I rebuilt and extended it. My part: many more conditions and actions, places to stand, skillchains between mates, gear sets and rules for your own character, and its place in TantaSuite. Thank you to all of them. The XI Forever Offline team did not make GambitsRevamped and does not support it: please bring problems with it to me, not to them. The full list is in [LICENSE-AND-CREDITS](https://github.com/SirTanta/gambits-revamped-releases/blob/main/LICENSE-AND-CREDITS.md).

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: mates who cure when I say so, sing the songs I picked and stand where I want them.

## What it does

- Ready lists for every job, in three sizes. Change them, copy them, or write your own.
- Lines for spells, songs, abilities, weapon skills, items and places in a fight.
- A switch on every line. **OFF means never.**
- Ask your squad for a spell with one press.
- Import your own Rule Sets from XI Forever.
- Gear sets for your mates (stats only) and for your own character.
- Lists for your own character too, OFF until you switch them on. I never move, target or engage your character for you.

Every window has its own page in [the wiki](https://github.com/SirTanta/gambits-revamped-releases/wiki).

## What you need

- XI Forever Offline v0.5.10 (also installs on v0.5.0 and v0.5.7), both the game and the server, on Windows. The setup does not install on a later version.
- TantaSuite 0.2.0. This add-on is a tab in its window and does not run without it.
- New squad mates. Classic mates and Trusts stay with XI Forever.

## Install

0. Download TantaSuite from its [Releases page](https://github.com/SirTanta/tantasuite-releases/releases).
1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **GambitsRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_GambitsRevamped** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

While GambitsRevamped is installed, the setup takes XI Forever's own Gambits out of the launcher's start list. Rollback and Remove put it back.

More: [Install and Rollback](https://github.com/SirTanta/gambits-revamped-releases/wiki/Install).

### If you have the older, separate GambitsRevamped

It has its own window and its own installer. Use one of the two, not both. If the older one still starts with the server, open **Older add-ons** in the setup and press **Switch it off...**. It shows first what it does. Your lists are copied, and the old ones stay where they are.

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **All changes:** press **Back to how it was before TantaSuite** in the setup. It asks once.
- **When the setup refuses a way back** (after an update of XI Forever, or when a saved copy is damaged): **More actions**, **Remove** takes TantaSuite out. More: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

## Known limits

- **Sneak Attack and Trick Attack:** a mate who uses them may step to the side and stand in the wrong place. I am working on it.
- New mates only. Classic mates and Trusts are left alone.
- Resting, food, pets and turning to face something stay with XI Forever.
- Lines that pull are not tested.
- Gear for mates changes stats only, not the look.
- Some texts still call every mate "she".

The whole list: [Known limits](https://github.com/SirTanta/gambits-revamped-releases/wiki/Known-limits).

## Known faults

- **The monster can go straight back to a Black Mage.** The nuke that comes with GambitsRevamped waits until a tank has held the monster for 3 seconds. Against a monster far above your levels that can be too short. Switch the nuke OFF for such a fight.
- **A second Warrior may do nothing.** In one player's game an Active Warrior never used a gambit, Provoke included, while the other Warrior did. I could not repeat it and do not know the cause yet. A Provoke gambit made by hand worked for the other one.
- When the server refuses a change of list, the button tries for up to 45 seconds, and then says that the server did not answer.
- The Paladin and Ninja lists look for extra monsters on the party. For New mates they probably find none.
- A mage does not know where a zone line is. Do not camp right beside one.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues

Say that it is about GambitsRevamped, which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Known issues](https://github.com/SirTanta/tantasuite-releases/wiki/Known-issues).

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Source code

The source code of this release is on the wiki page [Source code](https://github.com/SirTanta/tantasuite-releases/wiki/Source-code). It is under the GPL-3.0, like the release itself.

## Videos of the older edition

These show the older, separate edition from 22 November to 10 December. The current window looks different.

- [Gambits and GearSwap, test build 0.1.1](https://youtu.be/EaI9bDOiY44) (4 min)
- [5 minute demo](https://youtu.be/qGjzHNB0p54), [an early demo](https://youtu.be/eBnt3yoRARs), [the first menu](https://youtu.be/nQ9Jzn5r7N0)

## Support the project

GambitsRevamped is free and unofficial, and made by one person. If it makes your game better and you want to say thanks, you can [send a tip](https://www.paypal.com/biz/profile/JTanta). It is never required, and every download works without it.

## Credit and licence

I am SirTanta and I make this on my own. It is not made or supported by the XI Forever Offline team or by Square Enix. Please do not send problems with it to them.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. See [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).
