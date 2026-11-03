# Fine tuning

In this section you will find out how to change the icons associated to each
extension. If you're looking for further customization in the
[Custom Icons section](https://github.com/vscode-icons/vscode-icons/wiki/Custom)
you will find information about how to use your own custom icons instead of the
ones provided with the extension. Take into account that it's strongly
recommended to read this section before proceeding to the
[Custom Icons section](https://github.com/vscode-icons/vscode-icons/wiki/Custom).

Along with the commands we introduced in the
[Preset section](https://github.com/vscode-icons/vscode-icons/wiki/Presets), you
will find some more (just press `F1` and type `icons`):

- `Apply Icons Customization`: This command will regenerate the `Icons manifest`
  with your customizations and restart the IDE for the changes to take effect.
- `Reset Project Detection Defaults`: This command will reset the project
  detection settings to their default values.
- `Restore Default Icon Manifest`: This command will revert any changes you may
  have applied and restore the extension to its default state.

But before you can even use them you will have to go to your `settings` and make
your magic. The settings will provide you 2 different `array items`:

- `vsicons.associations.files`:
  [FileExtension\[\]](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)
- `vsicons.associations.folders`:
  [FolderExtension\[\]](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)

Each item of the array represents a file or a folder icon. The functionality is
the same for `files` and `folders`.

Note that it's important to know what the current
[supported file extensions / icons](https://github.com/vscode-icons/vscode-icons/blob/master/src/iconsManifest/supportedExtensions.ts)
and
[supported folder extensions / icons](https://github.com/vscode-icons/vscode-icons/blob/master/src/iconsManifest/supportedFolders.ts)
are.

The basic steps for customization are:

1. Find the extension or folder you want to customize in the
   [supported file extensions file](https://github.com/vscode-icons/vscode-icons/blob/master/src/iconsManifest/supportedExtensions.ts)
   or in the
   [supported folder file](https://github.com/vscode-icons/vscode-icons/blob/master/src/iconsManifest/supportedFolders.ts).

2. Copy the whole entry.

3. Paste the content into your settings in one of the provided keys (i.e.
   _"vsicons.associations.files": \[your copied entry here]_).

   Note: The entries are written in `TypeScript`, so you will have to convert
   them to `JSON` before your settings accept them. Just remember to use double
   quotes for the property names and values, and to replace the
   `languages.<name>` references with an object holding the language ID (you
   can find it in the
   [languages file](https://github.com/vscode-icons/vscode-icons/blob/master/src/iconsManifest/languages.ts)).
   i.e. `{ icon: 'js', languages: [languages.javascript], light: true }` becomes
   `{ "icon": "js", "languages": [{ "ids": "javascript" }], "light": true }`.

4. Modify the copied to suit your needs (see the `Some Examples` section below).

Along with the previous arrays, you will have 6 more settings available that
will help you customize how the default icons for files and folders look like:

- `vsicons.associations.fileDefault.file`:
  [DefaultExtension](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)
- `vsicons.associations.fileDefault.file_light`:
  [DefaultExtension](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)
- `vsicons.associations.folderDefault.folder`:
  [DefaultExtension](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)
- `vsicons.associations.folderDefault.folder_light`:
  [DefaultExtension](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)
- `vsicons.associations.folderDefault.root_folder`:
  [DefaultExtension](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)
- `vsicons.associations.folderDefault.root_folder_light`:
  [DefaultExtension](https://github.com/vscode-icons/vscode-icons/blob/master/src/types/vsicons.ts)

This is a very simple interface. Your configuration will simply replace the
default icon. See Custom Icons sections. Set `useBundledIcon` to true if you want
to reuse one of the bundled icons for the default file or folder.

```json
"vsicons.associations.fileDefault.file": { "icon": "myfile", "useBundledIcon": true },
```

If you want to disable default icons for folders that will do the trick

```json
"vsicons.associations.folderDefault.folder": { "icon": "myfile", "disabled": true }
```

## Some examples

Adding new extensions to an already supported icon.

```json
"vsicons.associations.files": [
  { "icon": "js", "extensions": ["myExt1", "myExt2.custom.js"] }
]
```

Providing an alternate light-mode icon. If you want to render a different icon
in dark-mode vs. light-mode, set `light` to `true` to instruct vscode-icons to
check for a file matching `file_type_light_<icon>`.

```json
"vsicons.associations.folders": [
  { "icon": "src", "extensions": ["src"], "light": true }
]
```

Adding new filename extensions to an already supported icon.

```json
"vsicons.associations.files": [
  { "icon": "webpack",  "extensions": ["webpack.config.test.js"], "filename": true }
]
```

Adding filename and extension combinations to an icon.

Note: Each entry of `filenamesGlob` will be combined with each entry of
`extensionsGlob`, so the example below will match `webpack.config.test.js`,
`webpack.config.test.ts`, `webpack.config.custom.js` and
`webpack.config.custom.ts`. Take into account that these are not wildcards, so
patterns like `*.service` won't work, as `VSCode` only supports exact filenames
and extensions.

```json
"vsicons.associations.files": [
  {
    "icon": "webpack",
    "filenamesGlob": ["webpack.config.test", "webpack.config.custom"],
    "extensionsGlob": ["js", "ts"],
    "filename": true
  }
]
```

Adding a language ID to an icon.

Note: The icon will be applied to every file with that language, even if you
changed it with `Change Language Mode`. Take into account that the language ID
has to be known by `VSCode`, so you may need to install the extension that
provides the language first. You can find the language ID in parentheses when
running `Change Language Mode`. Just remember that each entry of `languages`
has to be an object with an `ids` property, which can be a single language ID
or an array of language IDs.

```json
"vsicons.associations.files": [
  { "icon": "custom", "languages": [{ "ids": "custom" }] }
]
```

```json
"vsicons.associations.files": [
  { "icon": "custom", "languages": [{ "ids": ["custom", "custom2"] }] }
]
```

Using the light version of an already supported icon in dark-mode.

Note: Light icons are named `file_type_light_<icon>`, so adding the `light_`
prefix to the icon name will do the trick.

```json
"vsicons.associations.files": [
  { "icon": "light_js", "extensions": ["js"] }
]
```

Disabling an already supported icon.

Note: This is, indeed, the functionality that presets are leveraging. Take into
account that the disable property will hide all the icon occurrences. So it's an
all or nothing toggle. If you want to enable the icon for just a few extensions
instead of all the defined extensions take a look at the Overrides example
below.

```json
"vsicons.associations.files": [
  { "icon": "js", "disabled": true }
]
```

Adding a new extension.

Note: See instructions below on custom icons.

```json
"vsicons.associations.files": [
  { "icon": "custom", "extensions": ["custom", "my.custom"] }
]
```

Changing the icon to an already supported icon.

```json
"vsicons.associations.files": [
  { "icon": "newIcon", "extends": "js" }
]
```

Overriding an already supported icon.

Note: The difference between overrides and extends is that overrides will
completely remove the older icon functionality while extends will keep older
settings by putting yours on top.

```json
"vsicons.associations.files": [
  { "icon": "myJs", "extensions": ["js", "custom.js"], "overrides": "js" }
]
```

Partially disabling an icon. In this case, you only want to show the `src` icon
for `src` folders, not `sources, source` and the other defined icons. You may be
tempted to use the `disabled` property but `overrides` is your friend here. Just
remember that `overrides` will remove the older entry and add yours.

```json
"vsicons.associations.folders": [
  { "icon": "src", "extensions": ["src"], "overrides": "src" }
]
```

> **Important!**
>
> The default icon file extension is `svg`. The supported `VSCode` icon file
> extensions are `svg` and `png`. If you intent to use a `png` icon then you
> need to specify the file format by adding `"format": "png"`.
