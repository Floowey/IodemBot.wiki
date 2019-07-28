# Let's make Dungeons!
Thanks for wanting to help with creating the dungeons. In before, sorry for the ugly wiki page.

To not annoy everyone with the same stuff, I'll try to keep all the necessary information here.

We are trying to get a sort of "story mode" into Iodem. You fight through dungeons and unlock the next ones, while also having a chance to find chests, items, gold, experience and dungeons as well as secret dungeons. Depending on the dungeon, that dungeons stays unlocked and accessible, or is just a "try it once and you will have to find the map again". For example, in order to get a one try chance to fight Mercury Lighthouse, you will need to find the key in Imil.

[Here's a link to a drive document where you can enter your name](https://docs.google.com/spreadsheets/d/1F8-YSwfKmVOeR_PYTK1wlbbg0zNhcAMSJUSgEL5PZ4s/edit?usp=sharing)

This is unlock order of the dungeons:
![blah](https://cdn.discordapp.com/attachments/447135557722832911/595671211204149268/unknown.png)

# Commented Code Example
The dungeons are stored in a serialization format called json. It's just a fancy text file and I suggest you edit it in an editor like Notepad++.

The layout for once dungeon looks like this:
I will comment the fields with `<Comments>`, but json does _not_ allow commenting!
In general, please watch out for opening and closing brackets. Square Brackets are used in Lists, Curly Brackets are used in Objects, ie, groups of fields. Every field is followed by a comma. 
```"Vale": {
        "Name": "Vale", <the Name should be the same!>
        "Image": "https://cdn.discordapp.com/attachments/497696510688100352/595583507393150997/unknown.png", <this image will show before the battle has started. I just took some screenshots from maps, whatever fits>
        "FlavourText": "The calm town of Vale", <This text will show before the battle has started>
        "IsDefault": true, <Just leave this line away. It's only necessary in Vale and Vault, and in the future for Daila>
        "RewardTables": [ < <-- list of Reward Tables>
                    [ < <-- opens a Reward Table>
                        {
                            "Item": "Excalibur",
                            "Weight": 2
                        },
                        {
                            "Weight": 998 <--- No Reward, so this loot table has a 0.2% chance for Excalibur
                        }
                    ],
                    [ < <-- second Reward Table, if you want multiple possible rewards. 
                        {
                            "Chest": "Normal" <-- Default Weight is 1
                        },
                        {
                            "gold":70, <-- Gold and xp can be combined to one Reward
                            "xp":20,
                            "weight":30
                        }
                    ]
                ], 
        "Matchups": [
            {
                "EnemyNames": [ "Vermin 1", "Mad Vermin", "Vermin 1" ], <The enemy names of the matchup. All 505 enemies are in the database, but if you want something special, please let me know. Some enemies have multiple versions (especially enemies in the beginning, but also Djinni), so refer to the enemies file for the proper name>
                "image": "https://goldensunwiki.net/wiki/Special:FilePath/Mad_Vermin.png", <This is optional. If you leave this image link away, it will show the image of the first enemy in the matchup>
                "Reward": { <I put in all possible rewards, just leave out what's not necessary. Don't make it OP!>
                    "xp": 20,
                    "gold": 7,
                    "ItemProbability": 20,
                    "Item": "Short Sword",
                    "ChestProbability": 10,
                    "Chest": "Wooden",
                    "DungeonProbability": 10, <The chance as x/100>
                    "DungeonUnlock": "Vale Cave",
                    "SecretDungeonProbability": 2, <The chance as x/1000>
                    "SecretDungeon": "Sol Sanctum"
                },
                "FlavourText": "Valeans are training hard to protect their Village and Secrets. As a young adept, you are walking in their Footsteps." <This Text will show before that matchup starts!>
            }, <more matchups can be added here>
            {
                "EnemyNames": [ "Bat 1", "Bat 1", "Bat 1" ],
                "Reward": {
                    "ChestProbability": 50,
                    "Chest": "Wooden"
                },
                "FlavourText": "Bats Bats Bats"
            } 
        ]
    },
```

If anything of that is not clear, please let me know.
# Options

If you want something other than just straight matchups, here are the options we have for some variety.
The options we currently have are:
* Endurance battles. Have an undefeatable enemy beat the crap out of you, before they go down from Death Curse after a set amount of turns. For example, a falling boulder might hit you just once
* Puzzle Battles: There are multiple "enemies" (statues, rocks, walls, doors, ...). You can only physically hit one of them (all are immune to psynergy). To find out which one of them is the right one, you would either need to answer a riddle given in the flavour text (e.g. Altmiller Cave with the colored Rocks), need to remember something from the games, or just be lucky guessing (e.g. both the climbing puzzles or the labyrinth both at Gaia Rock). If we want to do something like that, we can make it so that the matchups would get shuffled. It can be expanded to be solved in two turns. Possible "penalties" could be: Instant Death, Poison, Venom, Cursed, HP set to 1 or just some damage. If you want to do something like that in your dungeon, just let me know and we will create the custom enemies!
* "Rush" or "Horde" Battles. Nothing _too_ out of the ordinary, but just 9 of a certain critter. I would want to have a "Critter Chaos" dungeon, where you literally fight 9 enemies after each other, that you would get a key for in one of these battles.

# What we cannot do
Unfortunately, since technically everything is bound to battles, there are stuff we cannot do:
* Multiple events combined for one dungeon: Since I only check for having the "ticket" for a dungeon, I cannot make it so you have to beat _both_ Tret and Mercury Lighthouse to unlock the Temple or Mogall Forest
* Split paths: Again, since it's only a battle, I can only check for two things. A) Is the battle over and B) Who won. This means, that we cannot have "room explorations", "Yes/No" Questions that decide the next enemy, it's either "You won, here's your reward and the next enemy" or "You lost, please try again". I cannot check *which* enemy you hit and decide something from there.

# Some notes/hints
* Check the wiki for which enemies are in the dungeon. You might as well make "mini bosses" with the "next stage" enemy of that line
* Use enemies from TLA, that fit the dungeon
* Rewards can include items found in the dungeon as well as rare item drops from enemies
* Don't be too lenient, make some dirty matchups. 6 spiders, all about to poison you? Go for it. It should be a challenge.
* Battle _all_ the Djinn. Even those that would just go with you in the games.
* Add custom enemies where applicable. Sean, Ouranos and Kaja should be battles on Karagol Sea. Just tell me which ones you want to be added