Here is the spec.


### `app_name`
**Type: `string`**

The name of the application.

### `binary_name`
**Type: `string`**

The name of the executable. You use this name to call the program from the command line.


## `installation`
This section contains ALL installation instructions. Here are it's entries:

### `location`
**Type: `object`**

The location to install. This may be different for Unix and Windows, therefore `install_location` has three sub-entries(for each major OS):
#### `macos`
**Type: `string`**

The install location for MacOS.
#### `linux`
**Type: `string`**

The install location for Linux-based systems.
#### `windows`
**Type: `string`**

The install location for Windows systems.


### `flavours`
**Type: `list` of `Flavour`s**

The install per-flavour or for all flavours. If you can install all flavours, then you can also install each flavour individually. It's entries are all of a type `Flavour`.

#### `Flavour` (type)
All of the flavours in `flavour` are of type `Flavour`. It has the following entries:

##### `Entry` (type)
A list of strings, with the name of the `Entry` being a mode or `default`.

##### `default`
**Type: `Entry`**

The default version of the theme. If the theme has no "variants"(e.g., an italic variant, or a transparent variant), then this will be the only field you provide. 
Default is a *list* of *file locations*. These file locations will be copied to the directory specified by `to`.

##### `additional`
**Type: `list` of `Entry`s**

Additional is a list of additional modes. They are in the format `<name of mode>: <list of files>`, similar to `default`.


The possible `Flavour`s you can define in `flavours` are:

#### `all`
**Type: `Flavour`**

All flavour installation instructions. If possible, provide this.

#### `latte`
**Type: `Flavour`**

Instructions for latte. Required.

#### `frappe`
**Type: `Flavour`**

Instructions for frappe. Required.

#### `macchiato`
**Type: `Flavour`**

Instructions for macchiato. Required.

#### `mocha`
**Type: `Flavour`**

Instructions for mocha. Required.


We also have the remaining settings present in `installation`:

### `to`
**Type: `string`**

Where to install the theme files to.

### `one_flavour`
**Type: `bool`**

Boolean. Whether or not you can install only one flavour.

### `modes`
**Type: `list` of `string`s**

What additional modes this theme has.