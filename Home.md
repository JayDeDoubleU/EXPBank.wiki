## Welcome to the EXPBank wiki!

EXPBank is a versatile plugin for Bukkit based servers. It allows players to store, withdraw, and give XP. Most all aspects of the plugin are able to be customized.

### INSTALLATION:
_**Note:**_ EXPBank requires Java 8 for use.

- Place expbank.jar in your servers plugins directory/folder.
- Restart or start your server.
- Open the expbank directory/folder in your plugs directory/folder, to make sure the files generated correctly.
- There should by a config.yml, messages.yml, and storedxp.yml
- Installation is complete.

### CONFIGURATION:
_**Note:**_ If you are installing an update, make a copy of your config.yml and messages.yml, delete the current config.yml and messages.yml, and restart or start your server to generate the new files, then edit them as you wish.

The default config.yml can be viewed in the code section of this repo.

- You can use &0 type Minecraft color codes for all of your display names.
- When entering the display item that you choose, use the correct Minecraft names from the MinecraftItem file in the code section of this repo.
- In the durability field of the display item, use the data for the item you want. An example is the STAINED_GLASS_PANE in the deposit item id, has a durability of 13, which makes it a Green Stained Glass Pane. If your item doesn't have any data value, just set the durability to 0.

The default messages.yml can be viewed in the code section of this repo.

- You can use &0 type Minecraft color codes for all of your messages.
- DO NOT change any of the identifier keys, if you do, there will be errors and the plugin will not work.
- Certain messages can use the provided placeholders, which are explained in the messages file.

### COMMANDS, PERMISSIONS and USAGE:

EXPbank only has three commands

The commands are:
- **/xpbank**: This command opens the plugins GUI for the player running the command.
- **/xpbank reload**: This command will reload all of the EXPBank files. Good for when you have edited the config or message file while the server is running.
- **/xpremove**: This command will remove an [EXPBank] sign and allow the player to break the placed sign.

Permissions:
- **exp.sign.make**: _Access to make EXPBank signs._
- **exp.sign.use**: _Access to use EXPBank signs._
- **exp.sign.remove**: _Access to remove EXPBank signs._
- **exp.command.use**: _Access to use /xpbank command._
- **exp.depositxp**: _Access to deposit xp into an account._
- **exp.withdrawxp**: _Access to withdraw xp from an account._
- **exp.givexp**: _Access to give xp to another player._
- **exp.command.reload**: _Access to reload config files._

- **exp.use**: Includes all permissions except for: **exp.command.use** & **exp.command.reload**

Usage:

To make a EXPBank sign, just write [exp] or [expbank] on the top line of a sign.  

The sign will change to the colored [EXPBank] sign, and will be usable by right clicking it.  


To remove a EXPBank sign, just look at the sign you want to remove, and type /xpremove. This will removed the text from the top line of the sign, and allow the player to break it.