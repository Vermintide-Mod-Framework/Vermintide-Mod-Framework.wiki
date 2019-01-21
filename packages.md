# Packages

Every mod includes a mandatory main package (usually named the same as the mod itself), that is loaded by the game automatically and needs to include the base definitions for the mod to be registered with VMF. Additionally, a mod may define any number of additional packages to arbitrarily group assets.

VMF provides facilities for mods to load and unload these additional resource packages dynamically. This is useful to keep memory consumption low by only keeping assets loaded while they are in use.

> **The VMF package manager is only available for Vermintide 2.** Vermintide 1 mods have to include all assets in their main resource package. 

A package is defined by a `.package` file in your mod's `resource_packages` directory. Sub-directories are highly recommended as they serve as namespaces.

When passing a `package_path` as parameter to one of the functions documented below, the extension is to be omitted and the path must be relative to your mod's root directory without leading dots (Example: `resource_packages/package_management_example/package_one`).

For documentation on how to define `.package` files read [the official Stingray docs](https://help.autodesk.com/view/Stingray/ENU/?guid=__stingray_help_managing_content_loading_unloading_defining_packages_html) and check out the example mod linked at the end of this page.


<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:load_package`
Load a package into memory, making its contents available for use.

By default, `load_package` operates asynchronously. The function returns immediately without waiting for the operation to finish and instead makes sure the provided callback is called once the package has been fully loaded.

While not recommended, in cases where execution cannot continue without the required resources, a package may be loaded synchronously by providing `true` for the third parameter. However, this will block the main thread, freezing the game until the package is fully loaded. 

Due to limitations in the game's engine, synchronous loading only works for small packages. The engine runs an internal timer that monitors the main update loop. If a package takes too long to load it will cause the update loop to stall for longer than 15 seconds, the game will shut down immediately.

> Even a small package only containing a single image file is enough to stall the game long enough in certain situations, e.g. during loading screens, where the engine is already busy loading other packages, for it to shut down.

**Parameters**

+ `package_path` _[string]_ Path to a `.package` file.
+ `callback` _[function?]_ Callback function executed when the package has been loaded.
+ `sync` _[boolean?]_ When true, the package will be loaded synchronously.

**Callback**

The callback receives the following parameters when executed:

+ `package_path` _[string]_ `package_path` of the package that finished loading.


<!--========================================================================-->
### `VMFMod:unload_package`
Unload a package from memory.

`unload_package` may be called even before the package finished loading without causing memory leaks.

**Parameters**

+ `package_path` _[string]_ Path to a `.package` file.


<!--========================================================================-->
### `VMFMod:package_status`
Returns the current status of a package.

**Parameters**

+ `package_path` _[string]_ Path to a `.package` file.

**Returns**

The current status of a package as a _[string?]_. Pssible values:

+ `nil` The package is unloaded and is not being loaded.
+ `"loading"` The package is currently being loaded. The callback has not yet been executed.
+ `"loaded"` The package is fully loaded into memory and its contents can be used safely.


<!--========================================================================-->
## Examples

See the following link for an example mod with multiple packages: https://github.com/Vermintide-Mod-Framework/VMF-Mods-Examples/tree/master/package_management_example
