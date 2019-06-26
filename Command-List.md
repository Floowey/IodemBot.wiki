* Status-Oriented Commands

  `i!element <Element>` 
    - Replace `<Element>` with modifier `Mercury`, `Venus`, `Jupiter`, `Mars`, or `None`.
    - Alters your elemental affinity, changing what classes you can use.
    - You can use `i!rndelement` to be randomly recommended an element.

  `i!class <Class>`
    - Replace `<Class>` with the name of the class.
    - You can only have a class that matches your current element. (i.e. You cannot use Squire as a Jupiter Adept)
    - Classes with multiple elements can be accessed by any element therein.

  `i!status`
    - Bring up the status for your account and view your stats.
    - You can additionally put a name at the end to view others' status. (i.e. `i!status Gray.Nikkinikkim`)

  `i!rank`
    - View your standing on the level leaderboard.

  `i!showdown <Type>`
    - Lets you see your Showdown ranking in solo or groups.
    - Replace `<Type>` with appropriate numerical modifier. (`Solo`, `Duo`, `Trio`, or `Quad`)

  `i!gladiator`
    - Give yourself the Gladiator (Streamer) role on your profile for this server.

***

* Item-Oriented Commands

  `i!inv`
    - View your current inventory, including Items, Chests and Gold.
    - Alternatively, `i!inv Names` shows inventory with names next to all items.

  `i!inv sort`
    - Have Iodem organize your inventory.

  `i!shop`
    - Open up the Shop window and view what's currently for sale.
    - Shop rotates its wares every 8 hours.

  `i!buy <Item>`
    - Purchase an item on sale in the current shop rotation.
    - Replace `<Item>` with the name of the item. (Not case sensitive)
    - If you do not have enough Gold or have reached maximum inventory capacity, Item will not be bought. 

  `i!sell <Item>`
    - Replace `<Item>` with the name of the item. (Not case sensitive)
    - You cannot sell items you have equipped.
    - You cannot sell items you do not own.

  `i!equip Warrior <Item>`
    - Equip an item to your Warrior set from your inventory.
    - Replace `<Item>` with the name of the item. (Not case sensitive)
    - Mage items cannot be equipped to Warrior set.

  `i!equip Mage <Item>`
    - Equip an item to your Mage set from your inventory.
    - Replace `<Item>` with the name of the item. (Not case sensitive)
    - Warrior items cannot be equipped to Mage set.

  `i!unequip <Item>`
    - Removes item from equipment across all sets.
    - Replace `<Item>` with the name of the item. (Not case sensitive)

  `i!chest`
    - Open the first available chest in your inventory.
    - Alternatively, add chest type to open the first of that type available. (i.e. `i!chest Wooden`)
    - Daily chests renew every 24 hours at 3PM PST. 
      - You can only hold one daily chest at any given time.
      - Daily chest reward scales with your level.

  `i!repair <Item>`
    - Repairs a broken item. (Broken items can be identified by a `( )` around their icon)
    - Replace `<Item>` with the name of the item. (Not case sensitive)
    - Items cost 1/2 buying price to repair.

  `i!RemoveCursed`
    - Unequips all cursed gear across all sets.
    - Costs 10k Gold to remove cursed gear.

  `i!UpgradeInventory`
    - Increases maximum inventory capacity by 10 slots per use.
    - Costs 50k, 100k, 200k Gold to increase capacity. (Maximum of 30 slots purchased)

***

* Information-Oriented Commands

  `i!help`
    - Have Iodem PM you the information you are reading here.
    - Alternatively, explains a specific command if named after `i!Help`. (i.e. `i!help ClassInfo)

  `i!ClassInfo <Class>` 
    - Bring up the information on a given class.
      - Includes Stat modifications, list of psynergies, class line, and a brief description.
      - The description may help in figuring out how to unlock classes.
    - Replace `<Item>` with the name of the item. (Not case sensitive)

  `i!psy <Psy>`
    - View the information for any specific psynergy.
    - Replace `<Psy>` with the name of the item. (Not case sensitive)
    - Alternatively, use `i!moveinfo <Psy>`.

  `i!ItemInfo <Item>`
    - View the information for any specific item.
    - Replace `<Item>` with the name of the item. (Not case sensitive)
    - Alternatively, use `i!item <Item>` or `i!i <Item>`.

  `i!wiki <Thing>`
    - Look up any specific thing in the wiki and get a link.
    - Replace `<Thing>` with any item, psynergy, class, etc.

  `i!subreddit <Post>`
    - Look up a specific post on the subreddit and get a link to it.
    - Replace `<Post>` with the name of any post.

  `i!xp`
    - View your current Lv, XP and XP to next level.

  `i!RoleInfo <Class>`
    - Get information on a specific role.
    - Replace `<Item>` with the name of the item. (Not case sensitive)


***

* Miscellaneous Commands

  `i!bug <Text>`
    - Submit a bug report. 
    - Replace `<Text>` with the information you wish to submit.

  `i!Colosso` 
    - Simulate a random Colosso battle and receive XP.
    - Command has 15 second cooldown.

  `i!quote <Character>`
    - Retrieve a random quote from a character.
    - Replace `<Character>` with the name of the character.

  `i!sprite <Character>`
    - Retrieve the sprite of a character.
    - Replace `<Character>` with the name of the character.

  `i!coin`
    - Iodem flips a coin

  `i!dice <number>`
    - Roll a `<Number>` sided die.
    - Replace `<Number>` with the number of sides you want the die to have.

  `i!rps <RPS>`
    - Play Rock, Paper, Scissors with Iodem.
    - Replace `<RPS>` with the move you wish to make (`Rock`, `Paper`, or `Scissors`)

  `i!fc`
    - View your set Friend Codes.

  `i!fc Set <System> <Code>`
    - Set a friend code.
    - Replace `<System>` with the system you wish to set a code for. (`3DS`, `Switch`, `PoGo`)
    - Replace `<Code>` with your friend code.

  `i!Uptime`
    - View Iodem's Uptime.

  `i!UserCount`
    - View current number of members in the server.

  `i!Choose <List>`
    - Get Iodem to choose one item from a list.
    - Replace `<List>` with the items in the list, separated by commas.
    - Alternatively, use `i!Pick <List>`

  `i!Ping`
    - Pong. 