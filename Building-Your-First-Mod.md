<p align="center">
<b>
<a href="https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Get-Vermintide-Mod-Framework">Previous Step</a> |
<a href="https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Using-Steam-Workshop">Next Step</a>
</b>
</p>

If you've followed the previous steps, you're ready to build.

Vermintide searches for mods by checking what you're subscribed to on the Steam Workshop. This means you have to subscribe to the mod you're building before you can test it. Luckily, you can load any subscribed mod bundle, even if it wasn't downloaded from the workshop. If you build a mod with VMB, it'll automatically replace the downloaded file with your new file, so you can test your mods without uploading at every change.

In this step, we'll walk through creating, building, and uploading your very first mod.


## How to Build Your First Mod:

1. In your mod setup folder, open the `vermintide-mod-builder` folder.

2. Double-click the `_Create Mod` file.

3. Enter the name of your new mod. Let's use your Steam name plus 'TestMod' (e.g. 'GabenTestMod') for now. If two bundle files are located at the exact same place with the exact same names, the last loaded file will replace the first. Keep this in mind, and make your mod name unique.

4. Enter the game number for which you're making this mod. For Vermintide 2, use `2`.

5. If prompted, enter `y` to agree to the **[Warhammer: Vermintide 2 EULA](https://store.steampowered.com/eula/552500_eula_0)**.

6. If everything was installed correctly, your web browser will open and navigate to the Steam Workshop. You may need to sign-in to your Steam account to continue. If you can't find the page again, navigate to your Steam profile and select 'Workshop Items' from the sidebar on the right, then the name of your mod.

7. Subscribe to your mod.


### Adding Functionality:

If you've made it this far, you've uploaded your very first mod to the Steam Workshop. The mod is `private` right now, so you're the only person who'll be able to see it until that changes.

Back to your setup folder for now. Let's change some code.

8. In your `vermintide-mod-builder` directory, open the folder named `mods`. This is where your VMB mods are stored. Every folder in this directory is a single mod.

9. Inside this folder, open the folder with the name of the mod you created in Step 3.

Let's go over the basic structure of an official Vermintide mod.

The first item to note is the .mod file, located at the root directory of your mod. This mod is a renamed Lua file that Vermintide looks for to know what Lua files should be run immediately when your mod is loaded. You can open the .mod file with a text editor.

The linchpin of every mod is a .resource_package file. If you built your mod with VMB, this file is located at `resource_packages\<Mod Name>\`. The resource package is a list of every file you inside your mod bundle and therefore the game. You can easily edit the resource package with a text editor.

The last part of your mod we'll talk about is the main script. Every VMF mod has a main Lua file. In your mod, this is located at `scripts/mods/<Mod Name>/<Mod Name>.lua`. Let's open this file with a text editor to make our change.

10. Find the part of your Lua script that starts with `mod:hook(SomeObject, "some_function", function (func, ...)`. This line is an empty hook. If you wanted to change one of Vermintide's functions / methods, this is what you'd use. `SomeObject` refers to the Lua table where the function, `some_function`, is stored. The variable named `func` is a copy of the original function. The ellipsis, `...`, means "all the parameters". By calling `func` within our hook and passing it the ellipsis, we've told the hook we want to call the original function with all of its parameters.

11. Between the two double quotation marks of this line, change `some_function` to `on_exit`. Next, change `SomeObject` to `StateLoading`. Using Vermintide's source code, we can find this table and function in **[scripts/game_state/state_loading.lua](https://github.com/Aussiemon/Vermintide-2-Source-Code/blob/master/scripts/game_state/state_loading.lua)**. By adding these references to our hook, we've told VMF that we want our code to be called every time Vermintide uses this table's `on_exit` function.

12. Add the line `mod:echo("Hello world!")` directly underneath the previous line. An 'echo' is one of VMF's functions that prints a message to the game's chat window. In this case, taken in context, we've told VMF to print "Hello world!" every time Vermintide calls "StateLoading.on_exit", followed by the original function with all of its parameters.

13. Save the Lua file


### Uploading Changes:

We've made our code change, so it's time to build the mod.

14. Return to your `vermintide-mod-builder` directory.

15. Run the `_Build Mod` file.

16. Enter the name of your existing mod.

17. Enter the game number for which you're building your mod.

18. If all went correctly, VMB will build your mod and automatically replace the file downloaded from the workshop. If the build failed, note the error message. The mod tools won't build your mod if your files contain syntax errors, so that's usually the first place the check.

19. Start Vermintide with your new mod enabled. If your hook is working, you'll see "Hello World!" in your chat window at the end of every loading screen.

20. Time to upload! Run the `_Upload Mod` file to push your changes to the Steam Workshop.

In the **[next section](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Using-Steam-Workshop)**, we'll cover how to use common Steam Workshop features.