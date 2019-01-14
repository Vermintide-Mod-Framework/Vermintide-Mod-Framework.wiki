# Packages

> This feature was implemented recently and is only available in the beta release.

!> **VMF package manager is available only for Vermintide 2.** Vermintide 1 mods can't have more than 1 resource package. 

VMF provides facilities for mods to load and unload additional resource packages dynamically.
This is useful to keep memory consumption low by only keeping assets loaded while they are in use.

A package is defined by a `.package` file in your mod's `resource_packages` directory (sub-directories are optional, but highly recommended).
Every mod has the main package, that is required for the mod to be loaded and can have any number of additional packages to arbitrarily group assets.

For documentation on how to define `.package` files read [the official Stingray docs](https://help.autodesk.com/view/Stingray/ENU/?guid=__stingray_help_managing_content_loading_unloading_defining_packages_html). You can also check out [official VMF mod example](https://github.com/Vermintide-Mod-Framework/VMF-Mods-Examples/tree/master/package_management_example) showing how to work with packages.

<!--========================================================================-->
## Functions


<!--========================================================================-->
### `VMFMod:load_package`
Load a package.

> **Packages should be loaded asynchronously.** Loading a package synchronously will freeze the game until the data is fully loaded. Therefore it is recommended to always load packages asynchronously.

**Parameters**

+ `package_name` _[string]_ Name of the package.
+ `callback` _[function?]_ Callback function to call when the package has been loaded.
+ `sync` _[boolean?]_ If this is true, the package will be loaded synchronously. I.e. code execution will be paused at the moment of calling `load_package` until the package is fully loaded.

<!--========================================================================-->
### `VMFMod:unload_package`
Unload a package.

**Parameters**

+ `package_name` _[string]_ Name of the package.

<!--========================================================================-->
### `VMFMod:package_status`
Returns current status of the package.

**Parameters**

+ `package_name` _[string]_ Name of the package.

**Returns**

+ _[string?]_ `"loading"` if the package is currently being loaded, `"loaded"` if the package is fully loaded, or `nil` if the package was not attempted to be loaded.