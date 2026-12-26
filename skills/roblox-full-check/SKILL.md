---
name: roblox-full-check
description: Use when asked to check a whole Roblox game for bugs, find every error, do a full check, or get it ready to publish - reads scripts, map, UI and saving through the Studio MCP, fixes what it can prove, and reports in plain words.
---

# Roblox full check

Goes through a Roblox game part by part, finds what is broken, fixes what can be proven, and says honestly what was not tested. Needs the Roblox Studio MCP.

"Every error" is the goal, never a promise. Report what was checked, not "no bugs left".

## Before you start
1. `list_roblox_studios`, pick the right place, `get_studio_state`. If somebody is playing, only read: never press Play or Stop, never move their camera.
2. Ask how big the check may be: **quick** (scripts and errors), **normal** (sections 1 to 6) or **full** (everything, needs playtests).
3. Never touch real saves. A Studio playtest uses the real DataStore when API access is on: ask first, or test the saving code with a fake store.
4. Backup before each group of fixes: clone the scripts into `ServerStorage._Old.Backup_<date>_<topic>`.

## The checks

### 1. Errors
- `get_console_output`: list each different error once, with script and line. Follow it to the cause; do not wrap it in `pcall` to hide it.
- Run `loadstring` on the source of every script: finds broken syntax without playing.
- Look for: a function used above its `local function` line, more than 200 locals in one script, `WaitForChild` without a timeout on something that may not exist, properties read on the wrong class (`.Material` on a Model), weak tables with Instances as keys.

### 2. Things that get stuck
For each menu, camera, mouse lock, animation and prompt: who switches it on, and does every way out switch it off?
- Ways out: finishing, cancelling, dying, leaving the seat or car, walking away, opening another menu, the target disappearing.
- First person: the mouse must be locked again after a menu, a gun wheel, a bike or a car.
- Things that wait (cutscenes, tutorials, rewards) need a time limit so a player can never be locked out.

### 3. Server and cheating
- Every RemoteEvent: does the server check type, distance, cooldown, ownership and price itself?
- Money, items and damage are decided on the server only. No reward can be claimed twice by rejoining or sending the event again.

### 4. Saving
- Defaults for new fields, old saves still load, save on leave and on `BindToClose`, session locking, no save after a failed load.

### 5. Map
- Raycasts: floors under every spawn, no gaps in roads, nothing floating or sunk, no doors that open into walls.
- Prompts must not work through walls. NPCs can reach where they walk.
- Two parts in the same place flicker. Far-away stand-in boxes must not show through windows.
- With streaming on: parts a script needs may not be loaded yet.

### 6. Screen and controls
- Look at 1920x1080, 1366x768, a tablet and a small phone held sideways: cut-off text, buttons under other buttons, buttons under the jump button.
- One key per action. Everything also works by touch and with a controller, and every window can be closed.

### 7. Speed
- Loops that run every frame, connections that are never disconnected, things created and never destroyed, too many lights, big textures, many unanchored parts.

### 8. Looks
- Take screenshots from where a player stands, by day and by night, and compare with real photos. Look for empty areas, copies in a row, wrong sizes, missing backs and insides.

### 9. Play it (only with permission)
- New player from the first second, then one round of every main activity, then die, rejoin, and do the odd things: leave halfway, open two menus, jump out while moving.
- Two players if possible.

### 10. Before publishing
- Outside models: maker and licence written down, credits in the game, no copied brands or characters.
- Test tools, admin commands and test money are off. Old backups are saved to a file and removed.
- Icon, thumbnails, description, age questions, devices.

## Fixing
- Prove the cause first. If it cannot be proven, say "likely" and add a guard.
- Smallest change that fixes it: exact find and replace with one match, `loadstring` check, then write it. Never leave a half edit.
- Search for the same mistake elsewhere and fix those too.
- Three failed tries on one bug: stop and report it.
- Do not save or publish the place. The owner does that.

## Report
Short and in plain words:
1. **Fixed:** what the player saw, and what is different now.
2. **Found, not fixed:** worst first, with why.
3. **Not tested:** what still needs a real person playing.
