# Steam workshop
The Steam workshop is the central hub in which mods are published and subscribed to.


<!--========================================================================-->
## Uploading mods
Mods are uploaded to Steam through the `ugc_tool.exe` bundled with the mod tools SDK. It receives a path to a config file with the metadata of the mod being uploaded.

Modders using  [VMB](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Builder) to handle the publishing don't need to use the tool directly. Note, however, that not all of the functionality of the tool is available through VMB.


<!--========================================================================-->
## Config file format
The workshop config file contains all the data needed to upload a mod to the workshop. VMB creates this file as `itemV1.cfg` or `itemV2.cfg` (depending on the game). It has the following fields:

+ `title`: Title of the workshop item.
+ `description`: Description of the workshop item. Acceps [Steam flavoured BBCode](https://steamcommunity.com/comment/Announcement/formattinghelp).
+ `preview`: Path to the thumbnail image, relative to the config file location. Must be under 1MB and a JPG, PNG or GIF.
+ `content`: Path to the content directory, relative to the config file.
+ `language`: Language of the title & description that will be updated with this upload. See the [Steamworks documentation](https://partner.steamgames.com/doc/store/localization#supported_languages) for a list of valid locale codes.
+ `visibility`: Can be `public`, `friends` or `private`; always being visible to workshop administrators and moderators.
+ `published_id`: The workshop ID of the mod. If set to `0L`, it will be automatically populated.
+ `apply_for_sanctioned_status`: Flags the mod to apply for sanctioned status (_VT2 only_).
+ `tags`: A list of valid [categories](#categories).

Here are some tips:

+ **Good titles are descriptive but not too long.** Titles over ~25 characters (depending on the exact text width) are truncated when the mod appears in frontpage carousel.
+ **The first line of the description will appear in collections.** Adding a short one-line description can be helpful for people to know what your mod is about.
+ **Private mods will be accessible to collaborators.** This can be used to make private betas of mods.
+ **Setting the `published_id` to `0L` will make Steam assign it a new id.** This can be useful when forking mods, or to make another branch of a mod (eg, for unsanctioned betas).


<!--========================================================================-->
## Categories
When uploading a mod, you . Appropiately tagging your mod can make your mod easier to find for users.
VT2 mods can have the following tags:

+ **UI**: Mods that enhance or extend the user interface.
+ **QoL**: Mods that do quality-of-life improvements while preserving the spirit of the game.
+ **Game Modes**: Mods that implement brand new gamemodes.
+ **Cosmetic**: Mods that do visual or cosmetic alterations.
+ **Art**: Mods that modify or enable creating art.
+ **Balance/Tweaks**: Mods which update gameplay or balance.
+ **Tools**: Mods which are intended to be used as tools.
+ **Misc**: Mods that don't fit in any other category.

NOTE: Tags not in this list will be silenty ignored.


<!--========================================================================-->
## Graphical assets
The preview image acts as the main logo of the mod. It will be used as a thumbnail across the workshop.

**Preview / thumbnail** (1:1 aspect ratio)

+ 268x268 — Workshop page for a mod.
+ 437x437 and 192x192 — Workshop frontpage carousel.
+ 77x77 — Lists of most popular, subscribed and recent mods.
+ 200x200 — Search results / search by author.

**Showcase media** (16:9 aspect ratio)

+ 636x358 — Item showcase gallery.


<!--========================================================================-->
## File structure
Workshop files are located in the following location:

+ **VT1** `C:\Program Files (x86)\Steam\steamapps\workshop\content\235540`
+ **VT2** `C:\Program Files (x86)\Steam\steamapps\workshop\content\552500`

!> **VT1 mods MUST ONLY have a bundle file in them.** Any other file will cause an engine crash with an obtuse error message.
