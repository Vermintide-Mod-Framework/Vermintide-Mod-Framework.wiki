# Initial setup

This section contains a guide to get your feet wet with Vermintide modding.

<!--========================================================================-->
## 1. Get the official modding tools
Download the modding SDK for the game you wish to mod from Steam (Library > Tools) and make yourself familiar with its contents.
Both the documentation for Bitsquid, the game's engine, and instructions to Vermintide modding are bundled with the SDK.

> **The Vermintide 1 SDK requires a key.** Ask for one in the [Vermintide Modder's Discord](overview.md#resources).


<!--========================================================================-->
## 2. Download the pre-made setup folder

1. Create a new folder to store your Vermintide modding resources somewhere on your system, e.g. in your `Documents`.
2. Download the **[latest version](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Setup/archive/master.zip)** of the Vermintide Mod Setup project.
3. Unzip the contents into the folder from Step 1.
4. If you don't already have **[Git](https://git-scm.com/downloads)** installed on your computer, download and install with default settings. A link is provided in the mod setup folder.


<!--========================================================================-->
## 3. Download Vermintide Mod Builder

1. Use [the link](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Builder/releases) included in the setup folder of the last step to download VMB.
2. Extract the contents of this zipped folder to the `vermintide-mod-builder` directory of the setup folder. `vmb.exe` should exist at the root of this directory, alongside `VMB Help and Source Code`.
3. Note the `mods` folder inside the VMB directory. This is where your mods will be created, so you may wish to create a shortcut for easy access.


<!--========================================================================-->
## 4. Download Vermintide's decompiled source code

1. With [Git](https://git-scm.com/downloads) installed on your computer, double-click the `Setup Vermintide Source Code` files in the mod setup folder of the previous steps. These files exist for both versions of the game in their respective folders.
2. The source code should download directly from GitHub (see below) and fill the folder. If you receive a message about `Git` not being a valid command, it isn't installed properly.
   + Vermintide 1 Source: https://github.com/Aussiemon/Vermintide-1-Source-Code
   + Vermintide 2 Source: https://github.com/Aussiemon/Vermintide-2-Source-Code
3. To update the source code as future versions release, use the `Update Vermintide Source Code` file in the same directory.


<!--========================================================================-->
## 5. Subscribe to Vermintide Mod Framework

1. Subscribe to VMF from the appropriate Steam Workshop page:
   + **Vermintide 1** – Open in [Web](https://steamcommunity.com/sharedfiles/filedetails/?id=1289946781) or [Steam](steam://url/CommunityFilePage/1289946781). To enable Vermintide 1 Workshop please follow these [steps](https://vmf-docs.verminti.de/#/user-guide?id=how-to-enable-the-warhammer-end-times-vermintide-workshop).
   + **Vermintide 2** – Open in [Web](https://steamcommunity.com/sharedfiles/filedetails/?id=1369573612) or [Steam](steam://url/CommunityFilePage/1369573612).
2. Adjust the mod load order in the launcher so it is the first (topmost) mod.


<!--========================================================================-->
## 6. Build your first mod

1. In your mod setup folder, open the `vermintide-mod-builder` folder.
2. Make sure the Steam Application is open.
3. Double-click the `_Create Mod` file.
4. Enter the name of your new mod. Let's use your Steam name plus 'TestMod' (e.g. 'GabenTestMod') for now. If two bundle files are located at the exact same place with the exact same names, the last loaded file will replace the first. Keep this in mind, and make your mod name unique.
5. Enter the game number for which you're making this mod (either `1` or `2`).
6. If prompted, enter `y` to agree to the **[Warhammer: Vermintide 2 EULA](https://store.steampowered.com/eula/552500_eula_0)**.
7. If everything was installed correctly, your steam client will open to you're mod's page.
8. Subscribe to your mod.
9. When using the `_Create Mod` file, vmb will silently discover your mod tools and workshop folders, and create a configuration file named `.vmbrc`. Check to make sure there is a `.vmbrc` file in your mod setup folder.
10. Double-click the `_Build Mod` file to build your mod for the first time.

PS: If you can't find your mod page again or accidentally exited it, navigate to your Steam profile and select 'Workshop Items' from the sidebar on the right, then the name of your mod.


<!--========================================================================-->
## 7. Start coding

You will now find Lua files in the folder `scripts/mods/<mod_name>`. The file named `<mod_name>.lua` is the main entry point for your mod's logic.
Open it in a text editor of your choice and start hacking away.

Whenever you want to test your changes in-game, run `_Build Mod` as described above, then restart the game.

<!--========================================================================-->
## Optional: Developer's QoL

Some quality of life options exist to make developing mods easier.

1. Vermintide Mod Builder can automatically rebuild your mods whenever they are changed using the `vmb.exe watch [mod_name]` command. Refer to the [VMB documentation](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Builder/wiki) for more info.
2. Mods can be reloaded in-game by pressing `Ctrl + Shift + R` if Developer Mode is enabled. To enable it, edit your `user_settings.config` file:

   ```c
   mod_settings = {
     developer_mode = true  // Enables mod reloading via Ctrl+Shift+R.
     log_level      = 1     // Sets the ModManager's log level. Levels are: error=1, warning=2, info=3, spew=4
     disable_pcalls = false // Don't execute mod callbacks in a protected context. Has no effect if using VMF.
   }
   ```

3. Join the community at the [Vermintide Modder's Discord](overview.md#resources)!