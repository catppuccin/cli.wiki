# What exactly does this define?

This wiki defines the structure of a `.catppuccin.yaml` file. The `.catppuccin.yaml` is the file `ctp` reads to determine the installation location, app name as well as the flavours and their directories. This file needs to be placed in the root directory of your project's repository. A spec has been defined here which gives a general outline on the construction of a `.catppuccin.yaml` for your port. An example of the `.catppuccin.yaml` file can be found [here](https://github.com/catppuccin-rfc/helix/blob/main/.catppuccin.yaml) or [here's another example using vscode](https://github.com/catppuccin-rfc/vscode/blob/main/.catppuccin.yaml)

> :warning: **This spec is still in beta and is subject to frequent changes. Keep an eye on this wiki for any changes** 
# Attributes 
### `app_name`
- **Type: `string`**
    - The name of the application. This name should be the simplest name of the app and should be same as the name of the app on the repository. 

### `binary_name`
- **Type: `string`**

    - The name of the executable. You use this name to call the program from the command line.


## `installation`
- This holds all the entries to determine the installation location, the flavours and the installation locations on different OSes. Here are all the possible entries. 

### `location`
- **Type: `object`**

    - The location to install. This may be different for Linux, macOS and Windows, therefore `install_location` has three sub-entries for each major OS. 
#### `macos`
- **Type: `string`**

    - The install location for MacOS.
#### `linux`
- **Type: `string`**

    - The install location for Linux-based systems.
#### `windows`
- **Type: `string`**

    - The install location for Windows 
> note: You might need to mention the relative path for Windows inside quotes since YAML can have issues with bare `%` which are used in Windows path. Example: `"%appdata%/helix"`


### `flavours`
- **Type: `list` of `Flavour`s**

    - Determines the type of flavour to be installed. It is possible to install all flavours at the same time or have only one flavour install at a time. 

#### `Flavour` (type)
- All of the flavours in `flavour` are of type `Flavour`. It has the following entries:

##### `Entry` (type)
- A list of strings, with the name of the `Entry` being a mode or `default`.

##### `default`
- **Type: `Entry`**

    - The default version of the theme. If the theme has no "variants"(e.g., an italic variant, or a transparent variant), then this will be the only field you provide. 
    - Default is a ***list* of *file locations***. These file locations will be copied to the directory specified by `to`.

##### `additional`
- **Type: `list` of `Entry`s**

    - Additional is a list of additional modes. They are in the format `<name of mode>: <list of files>`, similar to `default`.


- The possible `Flavour`s you can define in `flavours` are:

#### `all`
- **Type: `Flavour`**

    - Installation instructions for all flavours. If possible, populate this. 

#### `latte`
- **Type: `Flavour`**

    - Instructions for latte. **Required**.

#### `frappe`
- **Type: `Flavour`**

    - Instructions for frappe. **Required**.

#### `macchiato`
- **Type: `Flavour`**

    - Instructions for macchiato. **Required**.

#### `mocha`
- **Type: `Flavour`**

    - Instructions for mocha. **Required**.


**The remaining attributes for `installation` are:**

### `to`
- **Type: `string`**

    - Where to install the theme files to.

### `one_flavour`
- **Type: `bool`**

    - Boolean. Whether or not you can install only one flavour.

### `comments`
- **Type: `string`**
    - This is an optional field. If a package needs extra post-install steps by the user, mention them here. 

### `modes`
- **Type: `list` of `string`s**

    - What additional modes this theme has.
> :bangbang: When your port has additional folders which are named with more than one word, make sure to use `-` instead of `_` or a whitespace to join the two words of the folder for the purpose of consistency. Example `no-italics` folder name is preferred over `no_italics`. 