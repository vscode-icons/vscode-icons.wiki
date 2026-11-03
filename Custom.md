# Custom Icons

In order to place your custom icons you will have to create a specific folder named **`vsicons-custom-icons`**.

On `Installed mode`, depending on your OS the path will be:

- Windows: `C:\Users\<your_user>\AppData\Roaming\<Code Folder>\User\vsicons-custom-icons`
- Linux: `/home/<your_user>/.config/<Code Folder>/User/vsicons-custom-icons`
- Mac: `/Users/<your_user>/Library/Application Support/<Code Folder>/User/vsicons-custom-icons`

`<Code Folder>` refers to the name of the folder of `VSCode` depending on the version:

- `Code` for the stable version.
- `Code - Insiders` for the insiders version.
- `Code - OSS` for the 3rd party distribution version.
- `code-oss-dev` for the development version.

On `Portable mode`, depending on your OS the path will be:

- Windows: `<path_to_the_application>\<Data Folder>\user-data\User\vsicons-custom-icons`
- Linux: `<path_to_the_application>/<Data Folder>/user-data/User/vsicons-custom-icons`
- Mac: `<path_to_the_application>/<Data Folder>/user-data/User/vsicons-custom-icons`

`<Data Folder>` refers to the name of the folder where `VSCode` stores the data depending on the OS:

- `data` for `Windows` and `Linux`, no matter the `VSCode` version.
- `code-portable-data` for `Mac` and the stable `VSCode` version.
- `code-insiders-portable-data` for `Mac` and the insiders `VSCode` version.

More info on `Portable Mode` can be found [here](https://code.visualstudio.com/docs/editor/portable).

Once you have created the folder, follow these steps:

1. Declare the icon in your settings, using `vsicons.associations.files` for files or `vsicons.associations.folders` for folders (see [Fine tuning](FineTuning)).
2. Put the icon files in the `vsicons-custom-icons` folder, following the naming conventions below.
3. Press `F1` and execute the following command: `Apply Icons Customization`. The icons won't show up until you run this command.

The icon files have to follow `vscode-icons` naming conventions:

- Files: `file_type_<value_of_icon_property>.svg`
- Folders: `folder_type_<value_of_icon_property>.svg` & `folder_type_<value_of_icon_property>_opened.svg`
- Default Files & Folders: `default_<value_of_icon_property>.svg`

**Note that an icon with the same name as a bundled icon will replace it, even
if you didn't declare it in your settings**. i.e. Placing a `file_type_js.svg`
in the `vsicons-custom-icons` folder will replace the bundled `js` icon after
running `Apply Icons Customization`. On `Windows` and `Mac` the names are case
insensitive, so `file_type_JS.svg` will replace it too.

### File icons

For example if you have declared a new file icon like:

```json
"vsicons.associations.files": [
  { "icon": "my-awesome-icon", "extensions": ["mai"] }
]
```

then the filename of the icon must be `file_type_my-awesome-icon.svg`.

> **Important!**
>
> The default icon file extension is `svg`. The supported `VSCode` icon file extensions are `svg` and `png`. If you intent to use a `png` icon then you need to specify the file format by adding `format: 'png'` or `format: FileFormat.png`, i.e. `{ "icon": "my-awesome-icon", "extensions": ["mai"], format: 'png' }`.

### Folder icons

For example if you have declared a new folder icon like:

```json
"vsicons.associations.folders": [
  { "icon": "my-awesome-folder", "extensions": ["awesome", ".awesome"] }
]
```

then the filenames of the icons must be

- `folder_type_my-awesome-folder.svg`
- `folder_type_my-awesome-folder_opened.svg`

For folders, `extensions` holds the folder names the icon should match.

**Note that folders must have two icons!!** One for the closed folder and one for the opened folder (`_opened`).

> **Important!**
>
> The default icon file extension is `svg`. The supported `VSCode` icon file extensions are `svg` and `png`. If you intent to use a `png` icon then you need to specify the file format by adding `format: 'png'` or `format: FileFormat.png`, i.e. ` { "icon": "my-awesome-folder", "extensions": ["awesome", ".awesome"], format: 'png' }`.

### Default icons

To override the default file or folder icon, use `vsicons.associations.fileDefault.file` or `vsicons.associations.folderDefault.folder` instead (see [Fine tuning](FineTuning)). For example:

```json
"vsicons.associations.fileDefault.file": { "icon": "my-default-file" },
"vsicons.associations.folderDefault.folder": { "icon": "my-default-folder" }
```

then the filenames of the icons must be

- `default_my-default-file.svg`
- `default_my-default-folder.svg`
- `default_my-default-folder_opened.svg`

> **Important!**
>
> The default icon file extension is `svg`. The supported `VSCode` icon file extensions are `svg` and `png`. If you intent to use a `png` icon then you need to specify the file format by adding `format: 'png'` or `format: FileFormat.png`, i.e. `{ "icon": "my-default-file", format: 'png' }`.

With **7.11.0**, we shipped a new feature allowing you to provide your own specific `custom icons folder` path. This can be useful if you have a network share with your team or you want to deliver your own icons along your own repository.

If you want to take advantage of this feature, just go to your settings and set `vsicons.customIconFolderPath` with the path to the folder containing the `vsicons-custom-icons` folder.

**Note that the name of the folder containing the icons must be `vsicons-custom-icons`**.

You have to specifically set the path, to the folder where this folder is going to be placed, not the folder itself. This is very important as it may lead to confusion.

i.e. If the path to the above folder is `/path/to/custom/icons/folder/vsicons-custom-icons/`, then the path set in the configuration has to be `/path/to/custom/icons/folder/`.

On `Windows` the folder containing your custom icons (a.k.a.`vsicons-custom-icons`) must be on the same drive as your `vscode` installation. This is because `vscode` resolves the path to the icon from a relative path to the `vscode` installation. A workaround is to assign the drive as a network drive.