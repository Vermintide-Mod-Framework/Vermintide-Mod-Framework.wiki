# Overview

This page contains an overview of the contents of this documentation and main modding resources.


<!--========================================================================-->
## VMF modules
The framework is made up of the following modules:

+ [Chat](chat.md) — Send chat messages to other players.
+ [Commands](commands.md) — Register chat commands.
+ [Debugging](debugging.md) — Utilities to aid with debugging.
+ [Events](events.md) — Event callbacks.
+ [Globals](globals.md) — Globals defined by VMF.
+ [Hooks](hooks.md) — Replace or modify virtually any function.
+ [Localization](localization.md) — String localization utilities.
+ [Logging](logging.md) — Basic logger.
+ [Mod data](mod-data.md) — Core mod information.
+ [Mutators](mutators.md) — Options for mods that alter gameplay (eg, custom gamemodes).
+ [Networking](networking.md) — Send and receive RPCs.
+ [Safe calls](safe-calls.md) — Execute functions and files in a protected context.
+ [Settings](settings.md) — Store settings between sessions.
+ [Widgets](widgets.md) — Centralized mod configuration user interface.


<!--========================================================================-->
## Resources

### Official

+ Vermintide Modders Discord: https://discord.gg/XwST7fN
+ Fatshark's Modding Guide: http://www.vermintide.com/mods_guide/
+ Mod Support Dev Blog: http://www.vermintide.com/news/mod-support-dev-blog/
+ Example Mods: https://github.com/Vermintide-Mod-Framework/VMF-Mods-Examples
+ Steam Group _[archived]_: https://steamcommunity.com/groups/vtmod


<!--========================================================================-->
### Vermintide source code

+ [Vermintide 1 Source](https://github.com/Aussiemon/Vermintide-1-Source-Code)
+ [Vermintide 2 Source](https://github.com/Aussiemon/Vermintide-2-Source-Code)


<!--========================================================================-->
### Open-source mods
Some notable modders have graciously uploaded the source code of their mods:

+ Aussiemon:
    [Vermintide 1](https://github.com/Aussiemon/Vermintide-JHF-Mods)
  & [Vermintide 2](https://github.com/Aussiemon/Vermintide-2-JHF-Mods)
+ Grasmann
    [Vermintide 1 & 2](https://github.com/Vermintide-Mod-Framework/Grasmann-Mods)
+ IamLupo et al.
    [Vermintide 1](http://gitlab.ludoruisch.nl/root/IamLupo-Vermitide-mods)
    (**IMPORTANT:** see note below)
+ Prop Joe:
    [Vermintide 1](https://github.com/Shazbot/Vermintide-1-Mods)
  & [Vermintide 2](https://github.com/Shazbot/Vermintide-Mods)
+ UnShame
    [Vermintide 1 & 2](https://github.com/Vermintide-Mod-Framework/UnShame-Mods)
+ Visulth [Vermintide 2](https://github.com/Visulth/VT2_Mods)
+ Pixaal [Vermintide 2](https://github.com/pixaal-vt/Vermintide-Mods)
+ SirAiedail [Vermintide 2](https://gitlab.com/users/lschwiderski/projects) (separate repos per mod)
+ Squatting Bear [Vermintide 2](https://github.com/Squatting-Bear/vermintide-mods)
+ ManuelBlanc [Vermintide 1 & 2](https://github.com/ManuelBlanc/vermintide-mods)
+ RwAoNrDdOsM [Vermintide 2](https://github.com/RwAoNrDdOsM?tab=repositories) (separate repos per mod)
+ level3rat [Vermintide 2](https://github.com/level3rat/Vermintide-2-Mods)
+ raindish [Vermintide 2](https://github.com/danreeves/vermintide-2-mods)
+ SkacikPL [Vermintide 2](https://github.com/SkacikPL/Vermintide-2-mods)
+ Osmium: [Vermintide 2](https://github.com/0sm1um/Dense-Onslaught)
> IamLupo's repository contains a precursor version of VMF. Although it shares the same name, it is _very_ different from the current VMF.


<!--========================================================================-->
### Bitsquid
Bitsquid is the engine that powers Vermintide 1 and 2. It's fork of Autodesk Stingray engine.

+ Bitsquid documentation can be found in the root of Vermintide SDK folder for both games as compiled HTML help file `vermintide.chm`
+ [Stingray Lua API](https://help.autodesk.com/view/Stingray/ENU/?guid=__lua_ref_ns_stingray_html) (Can differ a little from Bitsquid Lua API)
+ [Bitsquid Development Blog](http://bitsquid.blogspot.com/)
+ [Stingray Engine Code Walkthrough](https://www.youtube.com/playlist?list=PLUxuJBZBzEdxzVpoBQY9agA8JUgNkeYSV)


<!--========================================================================-->
### Debundling tools
The purpose of these tools is to operate on `.bundle` files that are used by the engine.

+ [Vermintide Bundle Tool](https://github.com/Atvaark/VermintideBundleTool)
+ [Bundle Reader Beta Release](https://github.com/griffin02/BundleReaderBetaRelease)
+ [vermin-debundler](https://github.com/ManuelBlanc/vermin-debundler)
+ [VT2 Bundle Unpacker](https://gitlab.com/lschwiderski/vt2_bundle_unpacker)
