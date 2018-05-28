<p align="center">
<b>
<a href="https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Get-Vermintide-Mod-Builder">Previous Step</a> |
<a href="https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Get-Vermintide-Mod-Framework">Next Step</a>
</b>
</p>

Every Lua mod is a temporary change to the actual live files used by the Vermintide games. This means that we have near-infinite capacity to make changes, but also a lot of room for breaking things. On the plus side, almost everything you can break is fixed by simply restarting the game.

Vermintide modders have historically used decompiled Lua code to write mods. The files are mostly accurate, but we've occasionally had problems with some of the more complex parts of the game. With official mod support, Fatshark is providing us access to their actual, uncompiled code. This means that we've never had a better time to see and understand how the game works (and therefore how to change it).


## How to Get Vermintide's Source Code:

1. With **[Git](https://git-scm.com/downloads)** installed on your computer, double-click the `Setup Vermintide Source Code` files in the mod setup folder of the previous steps. These files exist for both versions of the game in their respective folders.

2. The source code should download directly from **[GitHub](https://github.com/Aussiemon?utf8=%E2%9C%93&tab=repositories&q=Source-Code&type=&language=)** and fill the folder. If you receive a message about `Git` not being a valid command, it isn't installed properly.

3. To update the source code as future versions release, use the `Update Vermintide Source Code` file in the same directory.