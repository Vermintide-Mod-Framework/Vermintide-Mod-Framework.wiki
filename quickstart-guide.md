# Quickstart Guide

This section contains a guide to get your fet wet with Vermintide modding.

<!--========================================================================-->
## 1. Get the Official Modding Tools
The modding SDK can be downloaded from Steam from Library > Tools.

+ **Vermintide 1** To be able to install the Vermintide 1 SDK you need a key. Ask in the Official Discord.
+ **Vermintude 2** Look under _Tools_. Double-click on the Vermintide 2 SDK to install.


<!--========================================================================-->
## 2. Download the Pre-Made Setup Folder

1. Create a folder to store your Vermintide modding resources.
2. Download the **[latest version](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Setup/archive/master.zip)** of the Vermintide Mod Setup project.
3. Unzip the contents into the folder from Step 1.
4. If you don't already have **[Git](https://git-scm.com/downloads)** installed on your computer, download and install with default settings. A link is provided in the mod setup folder.


<!--========================================================================-->
## 3. Download Vermintide Mod Builder

1. Use [the link](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Builder/releases) included in the setup folder of the last step to download VMB.
2. Extract the contents of this zipped folder to the `vermintide-mod-builder` directory of the setup folder. `vmb.exe` should exist at the root of this directory, alongside `VMB Help and Source Code`.
3. Double-click `vmb.exe`. It'll silently discover your mod tools and workshop folders, then create a configuration file named `.vmbrc`.
4. Note the `mods` folder inside the VMB directory. This is where your mods will be created, so you may wish to create a shortcut for easy access.



<!--========================================================================-->
## 4. Download Vermintide's Decompiled Source Code

1. With [Git](https://git-scm.com/downloads) installed on your computer, double-click the `Setup Vermintide Source Code` files in the mod setup folder of the previous steps. These files exist for both versions of the game in their respective folders.
2. The source code should download directly from GitHub (see below) and fill the folder. If you receive a message about `Git` not being a valid command, it isn't installed properly.
   + Vermintide 1 Source: https://github.com/Aussiemon/Vermintide-1-Source-Code
   + Vermintide 2 Source: https://github.com/Aussiemon/Vermintide-2-Source-Code
3. To update the source code as future versions release, use the `Update Vermintide Source Code` file in the same directory.



<!--========================================================================-->
## 5. Subscribe to the Vermintide Mod Framework

1. Subscribe to VMF at either the [Warhammer End Times: Vermintide](https://steamcommunity.com/sharedfiles/filedetails/?id=1289946781) or [Warhammer: Vermintide 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1369573612) Steam Workshop pages.
2. Make sure that VMF remains the first entry in your mod load order by adjusting its position in the Vermintide launcher.


<!--========================================================================-->
## 6. Build Your First Mod

1. In your mod setup folder, open the `vermintide-mod-builder` folder.
2. Double-click the `_Create Mod` file.
3. Enter the name of your new mod. Let's use your Steam name plus 'TestMod' (e.g. 'GabenTestMod') for now. If two bundle files are located at the exact same place with the exact same names, the last loaded file will replace the first. Keep this in mind, and make your mod name unique.
4. Enter the game number for which you're making this mod. For Vermintide 2, use `2`.
5. If prompted, enter `y` to agree to the **[Warhammer: Vermintide 2 EULA](https://store.steampowered.com/eula/552500_eula_0)**.
6. If everything was installed correctly, your web browser will open and navigate to the Steam Workshop. You may need to sign-in to your Steam account to continue. If you can't find the page again, navigate to your Steam profile and select 'Workshop Items' from the sidebar on the right, then the name of your mod.
7. Subscribe to your mod.
