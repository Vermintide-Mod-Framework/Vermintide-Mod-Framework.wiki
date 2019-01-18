# Packages

!> **This documentation is for a VMF feature in development.** This feature can only be used from the VMF Beta and is considered unstable: it may change before it is released.

VMF provides facilities for mods to load and unload additional resource packages dynamically.
This is useful to keep memory consumption low by only keeping assets loaded while they are in use.

!> **VMF package manager is available only for Vermintide 2.** Mods made for Vermintide 1 can define only one resource package. 

A package is defined by a `.package` file in your mod's `resource_packages` directory (sub-directories are optional, but highly recommended).
Every mod has a main package, that is required for the mod to be loaded and can have any number of additional packages to arbitrarily group assets.

For documentation on how to define `.package` files read [the official Stingray docs](https://help.autodesk.com/view/Stingray/ENU/?guid=__stingray_help_managing_content_loading_unloading_defining_packages_html). 


<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:load_package`
Load a package into memory, making its contents available for use.

By default, `load_package` operates in an asynchronous mode: loading will be performed in another thread.
Loading a package synchronously will pause the main thread until the data is fully loaded into memory. Therefore it is recommended to always load packages asynchronously.

**Parameters**

+ `package_path` _[string]_ Path to a `.package` file.
+ `callback` _[function?]_ Callback function executed when the package has been loaded.
  + `package_name` _[string]_ The callback receives the name of the package as its only argument.
+ `sync` _[boolean?]_ When true, the package will be loaded synchronously.


<!--========================================================================-->
### `VMFMod:unload_package`
Unload a package from memory.

Note that `unload_package` can be called for packages in the `"loading"` state.

**Parameters**

+ `package_path` _[string]_ Path to a `.package` file.


<!--========================================================================-->
### `VMFMod:package_status`
Returns current status of a package.

**Parameters**

+ `package_path` _[string]_ Path to a `.package` file.

**Returns**

The current status of a package as a _[string?]_. Valid values:

+ `nil` The package is unloaded and is not being loaded.
+ `"loading"` The package is currently being loaded. The callback has not yet been executed.
+ `"loaded"` The package is loaded into memory and its contents can be safely used.


<!--========================================================================-->
## Examples

See the following link for an example mod with multiple packages: https://github.com/Vermintide-Mod-Framework/VMF-Mods-Examples/tree/master/package_management_example
