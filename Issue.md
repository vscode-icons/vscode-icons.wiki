# How to submit an Issue

**IMPORTANT:** For folder icon requests please first see [our supported folder list](https://github.com/vscode-icons/vscode-icons/wiki/ListOfFolders).

- Do a [search](https://github.com/vscode-icons/vscode-icons/issues?q=is%3Aopen+is%3Aissue) before opening a new issue. If it exists, add a comment to it instead of opening a new one.

- Screenshots are more than welcome!

In order to submit a useful issue, we would highly appreciate if you fill the provided template according to the following instructions:

- Use the `Icon Request` form if you want to submit an icon request, and add the tool or language name after the `[Icon Request]: ` title. Otherwise use the `Other Issues` form with a meaningful title, so you won't have to fill in the icon request fields.

- Keep the proposed markdown format, as shown in the `APPENDIX` section, for the filled in info (i.e. `txt`, `conf`).

- Tick the checkbox to confirm the issue is not a duplicate. It is required.

> i.e. - [x] I'm sure this issue is _not_ a duplicate

- If you are requesting an icon, make sure to fill in these **mandatory** info:
  - `Icon Category:` <- tick `File Icon`, `Folder Icon` or both
  - `Icon Type:` <- tick one or more of `Extension`, `Filename`, `Language ID` (see `APPENDIX` section)
  - `Original Icon:` <- attach the original icon, in `.svg` format only, preferable a 32x32, transparent icon if possible
  - `Icon Information:` <- fill in the following info according to what you ticked in `Icon Category` and `Icon Type` (see `APPENDIX` section).
    - `Icon Name:` <- suggest an icon name, usually this is the tool or language name
    - `Folder names:` <- if `Icon Category` includes `Folder Icon`, provide comma separated list of folder names.
    - `Extensions:` <- if `Icon Type` includes `Extension`, provide comma separated list of file extensions.
    - `Filenames:` <- if `Icon Type` includes `Filename`, provide comma separated list of filenames.
    - `Language ids:` <- if `Icon Type` includes `Language ID`, provide comma separated language ids.
    - `Language Extensions:` <- if `Icon Type` includes `Language ID`, provide links to the `vscode` extensions, found in the [marketplace](https://marketplace.visualstudio.com/vscode), that support language highlighting.
  - `More Information:` <- optional, but appreciated: provide a link to the site or any documentation, on where we could get more info about your request.

## APPENDIX

Possible values for `Icon Type` are:

- `Extension`, when the request refers to file extension/s (i.e. `.txt`).
- `Filename`, when the request refers to filename/s (i.e. `filename.txt`).
- `Language ID`, when the request refers to a, `vscode` or a 3rd party extension, `language id` (if you are not sure use any of the above).

There are cases where an icon can be supported via more than one way.
For example an icon could show up using a `Language ID` but the extension registering it doesn't support a certain file extension or filename.

In that case `Icon Type` can be set as:

> Icon Type: `Extension, Language ID`

or

> Icon Type: `Filename, Language ID`

or even

> Icon Type: `Extension, Filename, Language ID`

and thus the `Icon Information` section should be like:

- Extensions: `txt`, `conf`, `ini` (if `Icon Type` has `Extension`)
- Filenames: `somefilename.txt`, `somefilename.conf.js` (if `Icon Type` has `Filename`)
- Language ids: `ruby`, `elixir`, `elm` (if `Icon Type` has `Language ID`)
