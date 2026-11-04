# Making folder icons

[folder-icon-maker](https://vscode-icons.github.io/folder-icon-maker/) ([source](https://github.com/vscode-icons/folder-icon-maker)) turns an existing file icon into a matching pair of folder icons. It uses the same badge size and position as the built-in folder icons, and picks a folder color from the icon's main color, so new folder icons look consistent with the rest of the set.

Everything runs in your browser. Your files are not uploaded anywhere.

## 1. Pick the input

Take the file icon from the [`icons`](https://github.com/vscode-icons/vscode-icons/tree/master/icons) folder:

| Theme | Input                        |
| ----- | ---------------------------- |
| Dark  | `file_type_{name}.svg`       |
| Light | `file_type_light_{name}.svg` |

The tool treats any file named `file_type_light_*` (or `folder_type_light_*`) as a light theme icon.

## 2. Check the output

For each input, the tool exports a closed and an opened folder icon:

| Theme | Closed                         | Opened                                |
| ----- | ------------------------------ | ------------------------------------- |
| Dark  | `folder_type_{name}.svg`       | `folder_type_{name}_opened.svg`       |
| Light | `folder_type_light_{name}.svg` | `folder_type_light_{name}_opened.svg` |

Copy the files into `icons/`. Light variants are only needed if the entry in `src/iconsManifest/supportedFolders.ts` sets `light: true`.

## 3. Adjust the options (optional)

The defaults match the built-in folder icons, so most icons need no changes.

- **Badge box**: by default the badge sits in a 21×21 box from 10 to 31 on the 32×32 canvas. You can change its size, center x/y, and alignment (bottom right of the box, or centered).
- **Fit mode**:
  - _Fit to artwork_ sizes the badge from the icon's visible pixels. Good for icons with a lot of empty space around them.
  - _Fit to viewBox_ sizes the badge from the SVG's `viewBox`.
- **Colors**: you can override the folder color and the opened folder color. _Reset colors_ goes back to the colors picked from the icon.

## 4. Open the pull request

1. Put the downloaded SVG files in the `icons` folder.
2. In `src/iconsManifest/supportedFolders.ts`, add your icon name and the folder names it should match, for example:

   `{ icon: 'docs', extensions: ['docs', 'doc'] },`

   Keep the list in alphabetical order. Add `light: true` if you also made light icons.
3. Open the pull request. At the end of the page's address, add `&template=folder_icon.md` and press Enter to load the folder icon checklist. For example:

   `https://github.com/vscode-icons/vscode-icons/compare/master...your-name:your-branch?expand=1&template=folder_icon.md`
4. Fill in the checklist, including whether you changed any settings in the tool.

See also [Contributing Icons](Contributing) and [Submit a Pull Request](PullRequest).
