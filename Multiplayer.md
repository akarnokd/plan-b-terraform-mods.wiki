# Multiplayer mod documentation

## Installation

1. *[One time only]* Download the 64-bit **BepInEx 5.4.21+** from [BepInEx releases](https://github.com/BepInEx/BepInEx/releases)
    - Make sure you **don't download** the latest, which is the 6.x.y line.
    - Make sure you download the correct version for your operating system.
2. *[One time only]* Unpack the BepInEx zip into the game's folder
    - Example: `c:\Program Files (x86)\Steam\steamapps\common\Plan B Terraform\`
3. *[One time only]* Run the game. Quit the game
    - You should now see the `BepInEx\plugins` directory in the game's directory
4. Unpack the mod zip into the `BepInEx\plugins` directory.
    - I highly recommend keeping the directory structure of the zip intact, so, for example, it will look like `BepInEx\plugins\akarnokd - (Feat) Add City Names`
    - It makes updating or removing mods much easier.
5. If the mods don't appear to work, check the `BepInEx\OutputLog.log` for errors.
    - Also check the game's own log in `%USERPROFILE%\AppData\LocalLow\Gaddy Games\Plan B Terraform\Player.log`
6. Many mods have configuration files you can edit under `BepInEx\config`.
    - *[Once per mod]* For the config file to show up, run the game and quit in the main menu.
    - The config file will be under the `BepInEx\config` (for example, `BepInEx\config\akarnokd.planbterraformmods.feataddcitynames.cfg`). You can edit with any text editor.
    - If something stops working, delete the `cfg` file and the mod will create a default one the next time the game is run.

### Doesn't work

Please find the log files and get them to me in some fashion (via Discord or via GitHub issues):

- `%USERPROFILE%\AppData\LocalLow\Gaddy Games\Plan B Terraform\Player.log`
- `%USERPROFILE%\AppData\LocalLow\Gaddy Games\Plan B Terraform\Player_Host.log`
- `%USERPROFILE%\AppData\LocalLow\Gaddy Games\Plan B Terraform\Player_Client_<username>.log`

## Setup

### Host

By default, there is no need to configure much on the host if the defaults are fine.

#### Changing the user info who can access the game.

**On the host machine**, find the `BepInEx\config\akarnokd.planbterraformmods.featmultiplayer.cfg` file, and in it, the
`[Host]` section.

Within the host section, there should be two properties describing the user access info:

```
## The comma separated list of user:password pairs the host will let in a multiplayer game. Spaces ignored.
# Setting type: String
# Default value: buddy:buddysPassword,dude:dudesPassword
Users = buddy:buddysPassword,dude:dudesPassword
```

This is a list of user names and passwords the host will accept in the `name:password` format. You can specify as many distinct users as you wish.

### Client.

The clients have to specify where the host lives. 

**On the client machine**, find the `BepInEx\config\akarnokd.planbterraformmods.featmultiplayer.cfg` file, and in it, the
`[Client]` section.

Put the host's IP address (either their local address or their UPnP public address) into the `ConnectAddress` property:

```
## The IP address of the host to connect to.
# Setting type: String
# Default value: 
ConnectAddress = 192.168.0.101
```

Next, find the `Users` section and make sure you have the **same username and password as the host has described in their file**.

```
## The comma separated list of user:password pairs to connect to a game as a client. Spaces ignored.
# Setting type: String
# Default value: buddy:buddysPassword,dude:dudesPassword
Users = buddy:buddysPassword,dude:dudesPassword
```

:information_source: You don't have to list all the same users, only yours. The default is there to help testing with multiple accounts from the same computer.

## Features

### Works

- Level progression.
- Building.
- Changing recipes.
- City growth.
- Drones.
- Transport ways.
- Trucks.
- Container transfer.

### Might work (not tested)

- Trains
- Forests
- Water
- Atmosphere changes.

### Known issues

- Janky animations on the client.
- Supply Depot and Waste Depots appear empty at some times.
  - Should correct itself after a bit.

## Mod compatibility

Currently, there are only my C# mods to worry about.

### Compatible

:ok: These mods work without issues.

- **(Cheat) Build Extractors Anywhere**.
- **(Feat) Add City Names**.
- **(Feat) Hotbar**.
- **(Feat) More Cities**. 
- **(Feat) Navigate to Points of Interest**.
- **(UI) City Population Label**.
- **(UI) Live GUI Scaler**.
- **(UI) Hungarian Translation**. (Magyar fordítás).

### Not working

:information_source: These mods don't work properly on the client at the moment and will be fixed later. You can keep them for now but they have no effect on the host.

- **(Cheat) Edit Ore Cells**. 
- **(Cheat) Endless Resources**.
- **(Cheat) Progress Speed**.
- **(Feat) Depot Priority**.
- **(Feat) Disable Building**.
- **(Feat) Production Limiter**.
- **(Feat) Go To Exhausted Extractors**.

### Incompatible

:stop_sign: These mods not only don't work but interfere badly with the mod and should be disabled/removed.

No such mod is currently known.