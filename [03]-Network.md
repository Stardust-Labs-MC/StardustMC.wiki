# The StardustMC Network

Unlike Season 1, Season 2 actually comes along with an entire network! When you join the server, you will actually be joining a [lobby](#lobby). You can connect to other server either by using your **Server Selector** (pictured below) or doing `/server [server]`.

![Server Selector](network_selector.png)

## Proxy

StardustMC's proxy is run using Velocity. If you don't know what this means, don't worry about it! It is simply what makes all of the servers connect to each other. Below are all the plugins used for it.

<details>
<summary>Velocity Plugin List</summary>

### [Floodgate](https://geysermc.org/)

Floodgate allows Bedrock players to join using [Geyser](#geyser), even if they do not have a Java account connected.

### [ForcePack](https://www.spigotmc.org/resources/forcepack.45439/)

ForcePack allows the server to force the client to download a required resourcepack.

### [Geyser](https://geysermc.org/)

Geyser is what allows Bedrock players to connect to the server and play with Java players.

### [LiteBans](https://www.spigotmc.org/resources/litebans.3715/)

LiteBans is the plugin used for handling moderation: bans, kicks, mutes, warns, etc. It even has a neat web interface!

### [MapModCompanion](https://www.spigotmc.org/resources/mapmodcompanion.105128/)

This plugin connects with client-side minimap mods (such as JourneyMap or Xaero's) to let them know what world they are in. This helps because some mods can get confused with worlds on a server network, like what we have.

### [MiniMOTD](https://www.spigotmc.org/resources/minimotd-server-list-motd-plugin-with-rgb-gradients.81254/)

Not only does MiniMOTD allow us to display a nice looking MOTD on the server list, but it also rotates between different MOTDs!

### [Spark](https://www.spigotmc.org/resources/spark.57242/)

Spark generates useful performance reports, which are helpful for debugging.

### [UnSignedVelocity](https://modrinth.com/plugin/unsignedvelocity)

Allows for certain moderation plugins ([LiteBans](#litebans) in our case) to work even after the 1.19.1 chat signing changes.

### [ViaBackwards](https://www.spigotmc.org/resources/viabackwards.27448/)

Allows for older clients (1.19.3-) to join the 1.19.4 servers we are running.

### [ViaVersion](https://www.spigotmc.org/resources/viaversion.19254/)

Allows for newer clients (1.20+) to join the 1.19.4 servers we are running.

### [VPacketEvents](https://modrinth.com/plugin/vpacketevents)

Manages and registers packets through Velocity's native events.

</details>

## Lobby

Welcome to the lobby! Here you can use some jump pads to get into the main castle, or even double jump. Enjoy your stay!

<details>
<summary>Lobby Plugin List</summary>

### [Citizens](https://www.spigotmc.org/resources/citizens.13811/)

Citizens is used for the custom NPCs hanging around.

### [ConsoleSpamFix](https://www.spigotmc.org/resources/console-spam-fix.18410/)

The name is self expanitory - it helps makes console a little bit more readable.

### [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/)

DiscordSRV is what connects the Discord `#live-chat` to the in-game Minecraft chat. We have a [wiki page](https://github.com/Stardust-Labs-MC/StardustMC/wiki/%5B08%5D-Discord-and-Chat) explaining how it works and what you can do with it! As a note, this works both in the [Lobby](#lobby) and [StardustMC](#stardustmc) (but not [Zenysis](#zenysis)).

### [F3NPerm](https://modrinth.com/plugin/f3nperm)

F3NPerm allows non-opped moderators to use the `F3+N` and `F3+F4` keybinds.

### [Fancy Holograms](https://www.spigotmc.org/resources/fancy-holograms.108694/)

A simple 1.19.4+ plugin that uses Display Entities for lightweight holograms.

### [FreedomChat](https://modrinth.com/plugin/freedomchat)

FreedomChat makes player chats unreportable.

### [HeadDB](https://www.spigotmc.org/resources/headdb.84967/)

HeadDB provides an easy way to get tons of custom player heads for building.

### [Custom Jumppads](https://www.spigotmc.org/resources/custom-jumppads-1-8-1-19.44876/)

A self-explanitory name, this plugin allows for very customizable jump pads.

### [LiteBans](https://www.spigotmc.org/resources/litebans.3715/)

LiteBans is the plugin used for handling moderation: bans, kicks, mutes, warns, etc. It even has a neat web interface!

### [LPC](https://www.spigotmc.org/resources/lpc-chat-formatter-1-7-10-1-19.68965/)

LuckPerms - Chat Formatter is an add-on for [LuckPerms](#luckperms) that allows for more chat formatting.

### [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/)

LuckPerms is a very popular plugin (and mod) used for managing permissions for *all* plugins across both StardustMC and the rest of the network.

### [MapModCompanion](https://www.spigotmc.org/resources/mapmodcompanion.105128/)

This plugin connects with client-side minimap mods (such as JourneyMap or Xaero's) to let them know what world they are in. This helps because some mods can get confused with worlds on a server network, like what we have.

### [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

PAPI is an essential plugin, which allows for using variables from 1 plugin to another.

### [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)

ProtocolLib is another essential plugin that helps out with the Minecraft protocol and provides packet wrappers.

### [ServerSelectorX](https://www.spigotmc.org/resources/serverselectorx-free.32853/)

ServerSelectorX is what allows for our nicely made server selector (clock), which has great configuration for the free version.

### [SimpleSit](https://www.spigotmc.org/resources/simple-sit-spigot-bukkit-1-8-8-through-1-19.14706/)

A simple `/sit` command to have fun in the lobby with.

### [TAB](https://modrinth.com/plugin/tab-was-taken)

TAB allows for absolutely *beautiful* dynamic tab lists!
![Tab List](plugin_tab.png)

### [Trey's Double Jump](https://www.spigotmc.org/resources/treys-double-jump-api.19630/)

Trey's Double Jump is a quite simple plugin that allows for classic double jumping.

### [WorldEdit](https://enginehub.org/worldedit)

WorldEdit is the go-to plugin for large-scale building, terraforming, and more.

### [WorldGuard](https://enginehub.org/worldguard)

WorldGuard is the go-to plugin for protecting large and small areas alike, and setting detailed permissions.

</details>

## StardustMC

Nothing much needs to be written here. Practically every wiki page (except this one) is for StardustMC!

## Zenysis

Zenysis is a pure Vanilla 1.20.x survival server.

### How to Play

Join the server, take a look around the beautiful spawn, then start walking. That's it! No homes, rtp, tpa, keep inventory, claims, or anything. If you wish, Zenysis has its own Discord server, which you can join by clicking [here](https://discord.gg/S9RTSsTBTY). Zenysis is slightly separate from StardustMC, so assistance and communtiy for that server should be handled in that Discord server rather than Stardust Labs'. No need to join it if you wish not to, though!

### History

**Why does Zenysis exist?** Back in March of 2021, Zenysis was formed when the staff team from an old server (of which shall not be named) all left. **catter1** was the owner of this server, and it was focused on staying up-to-date with the latest snapshot. This meant that aside from the very few Fabric performance mods that updated for every snapshot, the [server's datapack](https://github.com/Zenysis-MC/Zenydat) was all there was to manage stuff such as homes, tpa, ranks, and much more.

As time went on, catter1 got busy (with Stardust Labs!), and started losing time to keep Zenysis up and running. Eventually, Zenysis was stuck on one of the 1.18.x versions, and only randomly was updated to a 1.19.x version. The datapack had plenty of bugs, and was vastly outdated, since catter1 learned a lot about datapacks since its first creation. Zenysis was sitting there, and an opportunity struck as StardustMC Season 2 was being first planned. A network could be created to connect Zenysis to it, and have it be a pure Vanilla release server with no datapacks or anything. That is exactly what has happened.

## Events

StardustMC or Stardust Labs may host various events on a separate server from time to time. Stay tuned!

## More?

Will there ever be another server slot? Time will tell...