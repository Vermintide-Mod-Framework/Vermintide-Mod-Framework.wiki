# Packages

> This feature was implemented recently and is only available in the beta release.

VMF provides facilities for mods to load and unload additional resource packages dynamically.
This is usefull to keep memory consumption low by only keeping assets loaded while they are in use.

A package is defined by a `.package` file in your mod's `resource_packages` directory (sub-directories are optional, but highly recommended).
Every mod has a main package, that is required for the mod to be loaded and can have any number of additional packages to arbitrarily group assets.

For documentation on how to define `.package` files read [the offical Stingray docs](https://help.autodesk.com/view/Stingray/ENU/?guid=__stingray_help_managing_content_loading_unloading_defining_packages_html) or checkout examples from other mods.

<!--========================================================================-->
## Functions


<!--========================================================================-->
### `VMFMod:load_package`
Load a package.

> **Packages should be loaded asynchronously.** Loading a package synchronously will freeze the game until the data is fully loaded. Therefore it is recommended to always load packages asynchronously.

**Parameters**

+ `package_name` _[string]_ Name of the package.
+ `callback` _[function?]_ Callback function to call when the package has been loaded.
+ `sync` _[boolean?]_ If this is true, the package will be loaded synchronously. Loading will have finished when the function returns but freezes the game.

<!--========================================================================-->
### `VMFMod:unload_package`
Unload a package.

**Parameters**

+ `package_name` _[string]_ Name of the package.

<!--========================================================================-->
### `VMFMod:is_package_loading`
Returns whether a package is currently loading asynchrounously.

**Parameters**

+ `package_name` _[string]_ Name of the package.

**Returns**

+ _[boolean]_ True if the package is currently being loaded.

<!--========================================================================-->
### `VMFMod:has_package_loaded`
Returns whether a package has been fully loaded.

**Parameters**

+ `package_name` _[string]_ Name of the package.

**Returns**

+ _[boolean]_ True if the package is fully loaded.
