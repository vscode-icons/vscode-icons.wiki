<!-- markdownlint-disable MD041-->
<!-- markdownlint-disable MD004-->

**Use imperative for the title.**

Since this usually will be the same as the commit message, use imperative for it too.
For more info, see this [guideline](
https://github.com/trein/dev-best-practices/wiki/Git-Commit-Best-Practices#write-good-commit-messages).

> _**Fixes #IssueNumber**_

Reference the issue, if it exists. Use:

- 'Fixes', if the request fixes an issue (<https://help.github.com/articles/closing-issues-using-keywords/>).
- 'References', if the request is about an issue but that issue should not be closed.

> **Changes proposed:**
> - [ ] Add
> - [ ] Delete
> - [ ] Fix
> - [ ] Prepare

- Put an 'x' between the brackets of the action, that describes your proposed changes. Make sure to remove any excess spaces.
- A change can consist of multiple actions.
- Remove those actions not used.

Add a short comment after, if any.

**Folder icons**

For a folder icon pull request, use the folder icon template by adding `?template=folder_icon.md` to the compare URL. It adds a checklist for the closed and opened icons and asks whether you used [folder-icon-maker](FolderIcons).
