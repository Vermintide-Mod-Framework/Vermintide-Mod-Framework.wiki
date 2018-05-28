<p align="center">
<b>
<a href="https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Building-Your-First-Mod">Previous Step</a> |
<a href="https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Quickstart-Guide">Return to Start</a>
</b>
</p>

The Steam Workshop is where all Vermintide mods are downloaded and uploaded. The workshop interfaces well with Steam games, allowing Fatshark to easily track mods and approve them for use in regular Vermintide matchmaking.

To function in Vermintide, all mods must be subscribed to on their respective game's workshop. There are currently two workshops, one for both the first and second Vermintide games:

* **[Warhammer End Times: Vermintide](https://steamcommunity.com/app/235540/workshop/)**
* **[Warhammer: Vermintide 2](https://steamcommunity.com/app/552500/workshop/)**

In the previous step, you uploaded your first mod to the workshop. After uploading, there are several basic things we can do to make a better workshop item.


## How to Use the Steam Workshop:

**IMPORTANT NOTE:**

**The workshop allows you to set 'required mods' that must be installed before your own workshop item.**

**If your new mod is built to use VMF, remember to set it as one of your mod's dependencies!**

### Using the Configuration File:

Every mod has its own configuration file that determines how it uploads to the Steam Workshop. The configuration file will always overwrite the title, description, and visibility you set at the workshop page, so keep this in mind when uploading your changes. VMB generates these configuration files automatically for us, but only with placeholder information.

In your mod's folder, you'll see a file named `itemV[1|2].cfg`. The number corresponds to the game number of your mod (e.g. `itemV2.cfg` for Vermintide 2). Let's open this file with a text editor.

1. Note the `title` field. This is the name of your mod as it will appear in the Steam Workshop. It doesn't have to be unique, but do us all a favor and at least capitalize the first letter of every word.

2. Note the `description` field. This is the description of your mod as it will appear in the Steam Workshop. Multi-line descriptions are supported for this field. The description will take very line within the double quotation marks, before the ending semicolon of the field, so you may copy-paste lengthy descriptions without modification.

3. Note the `preview` field. This is the 'icon' of your mod that appears in the Vermintide launcher and as the portrait of your mod in the workshop. By default, VMB will set this to a placeholder image in your mod folder, but it can be replaced by any 256 x 256 JPEG or PNG file. This image will be seen by every person who looks at your mod, so changing the portrait is strongly recommended.

4. Note the `visibility` field. This field will overwrite the visibility setting of your mod in the workshop. The potential choices are `public` and `private`.

5. Note the `published_id` field. This field is the ID of your mod on its workshop. If this field ever changes, your mod may be uploaded as a duplicate. If you ever need to reset your configuration file, set this field to the numbers at the end of your workshop item's URL, with an 'L' appended to the end.

6. Save your changes to the file.

7. In the `vermintide-mod-builder` folder, run the `_Upload Mod` file to rebuild your mod and push your configuration changes to the workshop.


### Accessing Your Items:

Your workshop items are accessible in the Steam application.

1. In Steam, hover your cursor over the tab with your name at the top-center of the window.

2. Select `PROFILE` from the drop-down list.

3. Select `Workshop Items` from the sidebar at the right side of the window.


### Adding Screenshots:

The workshop item uploader may only upload a preview image with a maximum resolution of 256 x 256, but the Steam application itself can support screenshot uploads of up to 5MB. These screenshots are displayed in a slideshow on your workshop item's page. For best results, use screenshots that are 16:9 in aspect ratio.