# Running old versions of Vermintide

!> **Running old versions of the games is not officially supported.** Following the instructions on this page may have unintended side effects, eg. you could corrupt your game files or progression. You are on your own, so proceed at your own risk.


### 1. Open the Steam console

The Steam console is a developer feature that shows some debug output and allows you to run some commands.
To open it, click on this link <a href="steam://open/console">steam://open/console</a>. You may need to grant Steam to handle the `steam://` protocol if it's the first time you open a link like this one.

You can see the full list of commands in [Valve's Developer Wiki](https://developer.valvesoftware.com/wiki/Command_Line_Options#SteamCMD).

### 2. Download the version you want to run.

First, you must find the manifest ID of the version you want to run. You can do so through SteamDB:

+ Vermintide 1 (AppId: `235540`)
  + Content Depot https://steamdb.info/depot/235541/
  + Binaries Depot https://steamdb.info/depot/235543/
+ Vermintide 2 (AppId: `552500`)
  + Content Depot https://steamdb.info/depot/552501/
  + Binaries Depot https://steamdb.info/depot/552503/

Once you found a pair of matching content and binary manifest IDs, download them using the following command:

```
download_depot	<appid> <depotid> <target manifestid> [<delta manifestid>] [<depot flags filter>]
```

!> Steam will download this on the **main** library (ie, wherever `Steam.exe` is located). Make sure you have enough disk space.

Example (for VT1):

```
download_depot 235540 235541 1507042813772173580
download_depot 235540 235543 4937155391193086350
```

This will download them to:

```
C:\Program Files (x86)\Steam\steamapps\content\app_235540/depot_235541
C:\Program Files (x86)\Steam\steamapps\content\app_235540/depot_235543
```


### 3. Backup your current files and replace them with the downloaded ones.

Navigate to wherever you have the latest version of the game installed. Rename `binaries/` and `bundles/` to `binaries_OLD/` and `bundles_OLD/`.
Then, copy here the binaries and bundles directories you downloaded here.


### 4. Launch the game

Congratulations, you should now be able to run and play an old version of the game!
