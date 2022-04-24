# Welcome to the Miner Expansion wiki!
Please read the wiki before submitting a issue or ticket via discord.
Discord: https://discord.gg/2983WPGmSz
![](https://i.ibb.co/sbtcY2T/Original-Logo.png)
## **Features**
![minerexpansionfeatures](https://user-images.githubusercontent.com/34526505/155603837-c5989988-ff91-4382-8dd3-0098eda109d7.png)
## **Crafting recipes**
![minerexpansionrecipes](https://user-images.githubusercontent.com/34526505/155606914-7cfde4c0-8361-4bdc-93cc-3b73b8370a55.png)
## **Player commands:**
1. /megamillion
    description: Slots rewards.
2. /rtp
    description: random teleport the player.
3. /nv on
    description: nightvision toggles on for the player.
4. /nv off
    description: nightvision toggles on for the player.
5. /vaultbal
    description: Player's current balance.
6. /supplydrop
    description: able to use the cmd.
7. /supplydrop dropname
    description: able to use a supply drop.
## **Admin Commands:**
1. /mereload
    description: reloads the config.
2.  /admin:
    description: List all admin cmds such has freezing and unfreezing a player, deposit, and withdraw.
3.  /admin unfreeze:
    description: unfreezing a player.
4. /admin freeze:
    description: freezing a player.
5. /admin deposit <amount>
    description: adds money to the players balance.
6. /admin with<amount>
    description: removes money to the players balance.
7. /admin bangui
    description: A simple ban gui system.
8. /staffhome
    description: The sets a temporary home for staff.
## **Permissions:**
1.   rtp.others
    description: perms to teleport with rtp command.
2.   miner.nightvision
    description: nightvision for players
3.   miner.staff
    description: Access to reload config, withdraw, and deposit, freeze, and unfreeze.
4.   miner.silk
    description: Access to silk touch spawners.
5.  supplydrop.use
6. supplydrop.use.DROPNAME
7.  chunkvisualizer.view:
    description: Gives/Grant access to chunk visualization.

## **Custom items commands:**
1. /givethrowingaxe
   description: gives throwingaxe to the player.
2. /givennoreversecard:
    description: Reverse all damage to the player.
3. /givegrapplinghook:
    description: grapplinghook to transport.
4. /giveelytra:
    description: gives custom elytra to the player.
## **Features descriptions:**
### Ore Alerts:
= Ore counter.
- Checks 10 customizable blocks.
### Spawners:
= Can silk touch a spawner.
- Change the drop rate.
### _Usage of Elytra:_
**To launch:**
Hold hold shift to charge up a jump boost. Keep holding shift, look at the ground and jump. Eventually, you will be launched into the sky.

**Current features:**
* Sounds effects while start launch.
* Crash protection
* Cooldown of 4 seconds.
* Faster flying mechanics.
* Custom enchantments.

### _Grapping hook:_
**Current features:**
* No commands necessary.​
* Pull yourself to locations.​
* Pull entities to you.​
* Ready to go!
### _RTP:_
**Current features:**
* enable features via config
* setting a world border in the config.
* Cooldown timer setup via config
### _RTP-Pods:_
* Customizable blocks.
* Customizable message.
* Safety checks while teleporting.
### _Throwingaxe:_
* Comes back to your after right clicking.
* Deals fair amount damage
### _BanGui: (temporary disabled)_
* Quick way to ban a player
* Able to see their health, bal, exp
### Chuck-Visualizer:
* Able to see chucks on Bedrock/Java platforms.
* Easy to understand.
### StaffHomes:
* Customizable Messages
* History of staff members homes.
* /staffhome help menu will show in chat.
* Toggle enable feature.
### Custom Enchantments:
- VeinMiner: Mines the same type block in a small radius.
- Telepathy: puts the blocks broken into your inventory.
### _Envoys:_
Creating a new supplydrop:
- Execute the command: /editsupplydrop dropname
- Add the items which you want for the drop
- Close the GUI, it will automatically save
Updating a supplydrop:
- Execute the command: /editsupplydrop dropname
- The previous loadout will appear in the GUI
- Change the items around
- Close the GUI, it will automatically save

Deleting a supplydrop:
- Execute the command: /deletesupplydrop dropname

Requesting a supplydrop:
- Execute the command: /supplydrop dropname
- Wait a few seconds. :)

Creating an envoy:
- Execute the command: /envoy create envoyname

Specifying boundaries for an envoy:
- Execute the command while standing at the first corner of an envoy zone: /envoy pos1 envoyname
- Execute the command while standing at the second corner of an envoy zone: /envoy pos2 envoyname

Adding a drop to an envoy:
- Execute the command: /envoy adddrop envoyname dropname chance(whole number, sorry)

Removing a drop from an envoy:
- Execute the command: /envoy removedrop envoyname dropname

Setting the length of an envoy:
- Execute the command: /envoy setlength envoyname length(minutes, whole number as well)

Setting the drop count of an envoy:
- Execute the command: /envoy setdropcount envoyname dropcount

Deleting an envoy:
- Execute the command: /envoy delete envoyname

Starting an envoy:
- Execute the command: /envoy start envoyname
- all other commands: miner.staff (will change soon if requested)

Config:
- drop height can be set to height relative to player or at build limit
- can place torches around drop when it lands
- can toggle cool glider made of banners that falls with it (can not promise it perfectly syncs with drop)
- all messages are configurable
### Warps:
- setwarp name
- deletwarp name
= warp name
- You can set warps.
- A built-in warpgui
- 21 warp-gui slots.
### MegaMillion:
- Toggle feature.
- Can be executive by /megamillion
- Customizable rewards and amount in the config.yml
- Customizable "fee" material & amount.
### _Admin settings:_
* Check config for more information.