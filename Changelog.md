# Changelog 3.1 (coming)
* Path IVs

# Changelog 3.0
These changes aren't complete. I will update if I missed something big.
## Interaction and UI Overhaul 
* Discord's built in Slash commands have been introduced, allowing for much faster and quicker accessing and managing your game
* Menus now work with buttons, equipping and changing of class works with Select Menus
* Battles now work with Buttons and Select Menus. This speeds up battles a lot and makes them much snappier
* The Status menu now shows different battle stats

## Other changes
* The backbone of dungeons has been revamped for a lot more options. This will become a lot more noticeable in the Path IV dungeons, but a sneak peak can be found in e.g. Venus Lighthouse. A lot of dungeons might see slight changes and adaptations to exploit these new possibilities.
* The Christmas Event dungeon has been added, alongside a set of 4 incredibly cute, event exclusive Djinn!
* Several classes have all their status move lines added, e.g. Impact *and* High Impact
* Some class moveset changes, like Apprentice line replaced Impact line with Dull Line
* Items should break correctly again when used in battle
* Djinn now use their shiny sprite and nickname in battle
* Autosell option for specific item qualities. You can find it in the Options menu. The selected item types will automatically be sold if you find them in dungeons and chests.
* Inventory and battle displays has been made more compact on mobile, now always forcing small emotes
* Lists with lots of emotes, e.g. Inventory have been optimized. Maybe max inv sizes will be revisited

## BTS changes
* Upgraded to C#9 and .NET 5
* Switched to Discord .NET Labs library
* Some parts have moved to utilizing Dependency Injection
* Tons of refactors, hopefully that didn't introduce too many bugs

## Known issues
* If multiple people try to summon something, they have to do it in order to not interfere with each other
* Not all info commands are in atm.
* The loadout menu doesn't allow custom names atm. Eventually when text boxes are added they might, rn you have to use the "i!loadout save" command

# Changelog 2.0
(No way this is complete, but I hope I got the essentials :D)
## Additions
* A whole new game mode was added: **Dungeons**. Experience a complete reimagination of the journey through Weyard; Travel through towns, fight mobs and bosses and find treasure and djinn!
* At last, **Djinn and Summons**! Collect all the djinn your heart desires, use them in battle and call upon powerful summons!
* Start a new game using `i!newgame`! This will reset your account, but all your stats will be kept. You will keep your leaderboard place!
* Multiple endless battles, as well as a "legacy" mode that runs without djinn. The current leaderboard has thus been stashed away and will run separately to a new one. You can start them using `i!endless` and `i!endless legacy`.
* **Loadouts!** It's been long requested, but you can now fully save loadouts (element, class, gear, djinn) and access them later quickly
* Item nicknames! `i!item nickname Old Name, New Name`. It costs x2 the items price
* Item polishing! `i!item polish Itemname`. Pay x10 the items price to unlock the special animated sprites (it's a money sink, yes...)
* added a i!seer command (it's an 8-ball)


## Changes
### Battles
* Difficulties from Random battles are now level locked
* Endless is now level locked to level 50 and story locked. (Either condition unlocks it)
* Rewards from random battles and endless battles have been slightly reduced, in order to put the focus on the dungeon game mode
* Djinn can be found in Random and Endless battles
### PvP
* PvP Channels no longer show bias towards channels or position. Speed ties are now completely random.
* PvP auto turn timer increased from 25 to 60 seconds, join timer increased from 2 to 4 minutes
### Commands
* The `i!help` command has been ordered very prettified. Check it out, you might find a lot of new, interesting stuff!
* `i!colosso` is now `i!train`
* `i!sell` now allows selling of multiple items at once
* `i!repair` command is now `i!item repair`
* Lot's of new command shortcuts (See i!help or the FAQ)
### Misc
* The whole of Iodems backend was ported from .NET Framework to .NET Core. He's also running in a completely different environment, and should be much more stable.
* All Stats have been increased overall
* A lot of class unlock and upgrades have been adjusted. No more i!rps grind!
* Item prices have been slightly tweaked to iron out the inconsistencies from the game
* Chest drops are now based upon item rarity
* Items from chests can now be "quick-sold" by replying with "Sell" immediately after
* The daily chest improves its reward over a 5 day cycle, so make sure to claim yours every day!
* Shop has been nerfed
* Twitch functionality (checking GS streams) has been removed.
* Fixed a lot of bugs
* Added a lot of bugs
