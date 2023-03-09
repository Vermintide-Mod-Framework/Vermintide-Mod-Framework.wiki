# End-user guide

Welcome to the Vermintide mods end-user guide! This page covers some topics related to the installation and usage of mods.

----
#### How do I install mods?
To install mods, head over to the corresponding game's workshop page, navigate to a mod's page, search for a mod and press the green _Subscribe_ button. Steam will automatically download and install the mod for you.

+ Vermintide 1 — https://steamcommunity.com/app/235540/workshop/
+ Vermintide 2 — https://steamcommunity.com/app/552500/workshop/

Once it's installed, open the game launcher. Make sure the mod is enabled and that it's below any other mod it depends on. Launch the game and enjoy!

----
#### Why can't I use this mod in the official realm? What is the _Sanctioned Status_?
> This section only applies to Vermintide 2.

All mods can be used in the Modded Realm. To use a mod in the Official Realm, it must be approved by Fatshark by going through a sanctioning process. If you see a mod that you'd like to see sanctioned, click that upvote button.

----
#### Steam isn't updating a mod. How do I force a mod to update?
A mod can be force-updated by unsubscribing and re-subscribing to it from its workshop page.

----
#### My launcher crashes when trying to enable/disable a mod!
The launcher can crash when trying to enable or disable a mod that has been removed or hidden from the workshop. A possible workaround is to unsubscribe from it. You can check the mods you are subscribed to from the following pages:

+ Vermintide 1 — https://steamcommunity.com/my/myworkshopfiles/?appid=235540&browsefilter=mysubscriptions
+ Vermintide 2 — https://steamcommunity.com/my/myworkshopfiles/?appid=552500&browsefilter=mysubscriptions

----
#### I think a mod is crashing me! How do I find out which one is to blame?
1. Open the log of the crash with a text editor (Notepad will do). [See below for how.](#where-can-I-find-the-game-logs)
2. Search for `scripts/mods/`. You should get one or more matches like this near the end of the file:
   ```
   scripts/mods/FailLevelCommand/FailLevelCommand.lua:16: [...]
   ```
3. Take note of the third component (`FailLevelCommand`) as it is the internal name of a mod related to the crash.
4. Search for `Init VMF mod 'FailLevelCommand'`. You should get a match on something similar to this:
   ```
   [Lua] Init VMF mod 'FailLevelCommand' [workshop_name: 'Fail/Win/Restart Level Command', workshop_id: 1392894077]
   ```
5. Take note of the workshop_name that corresponds to the internal name.
6. Try disabling those mods and see if the issue persists.

If there are no matches, then either the problem is more deeply rooted or another thing confused the game. In that case, report your issue in the [Vermintide Modders Discord](https://discord.gg/GAQMw4W).

----
#### How do I report mod errors?
The error you see after a crash usually isn't enough to determine the cause. Thankfully, the game writes a detailed log of what went wrong.

1. Open the location of the logs in the File Explorer. [See below for how.](#where-can-I-find-the-game-logs)
2. Order the files by _Date modified_. You should find one that closely matches with the time of the crash.
3. Upload it somewhere (e.g. [pastebin.com](https://pastebin.com), [send.firefox.com](https://send.firefox.com/), Dropbox, Google Drive, etc).
4. Send the log to the mod author or the [Vermintide Modders Discord](https://discord.gg/GAQMw4W).

----
#### Where can I find the game logs?
Game logs are stored inside the Windows AppData folder: `%AppData%\Fatshark\Vermintide 2\console_logs`. For example, if your Windows username is `john` they would be located at:

```
C:\Users\john\AppData\Roaming\Fatshark\Vermintide 2\console_logs
```

Note that the AppData folder is _hidden_ by default, so it might not be visible in the File Explorer.

You can quickly access this location by opening a Windows File Explorer, selecting the address bar (shortcut: <kbd>Alt</kbd> + <kbd>D</kbd>) and pasting: `%AppData%\Fatshark\Vermintide 2\console_logs`.

----
#### How to enable the Warhammer: End Times - Vermintide Workshop
> This section only applies to Vermintide 1.

The Vermintide 1 workshop is still in an open-beta phase. It's unlikely to change, but it requires some steps to enable it.

1. Join the public **VT-mod alpha** Steam group: https://steamcommunity.com/groups/vtmod
2. The VT1 workshop should now be visible to you. Subscribe to some mods: https://steamcommunity.com/app/235540/workshop/
3. Open the launcher configuration file located at `%AppData%\Fatshark\Warhammer End Times Vermintide\launcher.config`. To do so, open the Run Program dialog (<kbd>Windows</kbd> + <kbd>R</kbd>) and paste that location. You can also paste it into the address bar of any Windows File Explorer window.
4. Inside that file, change the following line (or add it if it isn't there):
   ```
   ModsEnabled = true
   ```
5. _[OPTIONAL]_ If you have either QoL or (old) VMF installed, the workshop version of VMF will refuse to launch. To disable QoL, head over to where the `vermintide.exe` executable is located (default install location: `C:\Program Files (x86)\Steam\steamapps\common\Warhammer End Times Vermintide\binaries`) and locate a file named `dinput8.dll`. Change its name to whatever else, eg. `dinput8.dll.disabled`.
5. Open the game (with the launcher). The mods tab should be enabled. Open it and make sure they are enabled and the load order is correct.

----
#### Help! My question isn't answered here! What do?
Join the [Vermintide Modders Discord](https://discord.gg/GAQMw4W) and post your question in the `#using-mods` channel.
