# NewwwTab README.md 

* https://theo-armour.github.io/sandbox/0-apps/newww-tab/

## Editing links

Links live in `newwwtab-data-default.md`.

* Click ✏️ to turn on edit mode, then click any link or section title to rename it. Enter saves to the data file; Escape cancels. Click ✏️ again to go back to normal.
* In edit mode, drag a link to move it. A line shows where it will land: above or below another link, in the same section or a different one. Drop it on a section title to put it at the end of that section.
* In edit mode, drag a section by its title to move the whole section. Drop it on the top half of another section to land above it, or the bottom half to land below it, in any column.
* To add a page, drag a link from another tab or window (a link on a page, or the icon at the left of the address bar) onto the board. This works with or without edit mode. Drop it above or below a link, or on a section title to put it at the end of that section. Its name opens for editing at once: shorten it and press Enter, or press Escape to keep the name it came with.
  * Each rename, move or added link is a commit to the data file on GitHub, so every browser sees it. Run `git pull` before editing the file by hand.
  * The first save in a browser asks for a GitHub token. Make one at GitHub → Settings → Developer settings → Fine-grained tokens: repository access "Only select repositories" → `sandbox`; permission Contents → Read and write. The token is kept in that browser's localStorage.
  * Once a browser has a token, the page reads its links straight from GitHub, so a rename shows at once, without waiting for Pages to rebuild. This is also true of the local copy: hand edits show there after they are pushed.
* Alt+click a link or section title, in any mode, to open the data file at that line (VS Code when local, github.dev on the web).
* Another way to add a page: in edit mode, drag **📌 +NewwwTab** to the bookmarks bar (once). On any website, click that bookmark to copy `- Page Title https://url`, then paste it into a section.

## Changelog

### 2026-12-17

* Edit mode renames in place: click a link or section title, type, Enter. The change is committed to the data file on GitHub, using a token pasted once per browser
* Edit mode moves links: drag one to a new place in its section or another one
* Edit mode moves sections: drag one by its title to a new place in any column
* Drag a link in from another tab or window to add it, in any mode; its name opens for editing straight away
* Alt+click still opens the data file at that line

### 2026-10-21

* Edit mode (✏️): click a link or section title to jump to its line in the data file
* 📌 +NewwwTab bookmarklet copies the current page as a link line
* Favicon: `favicon-newww-tab.svg`
* Hovering a closed section opens it; moving away closes it (click to keep it open)
* Larger section toggle arrows
* Sections of only `file://` links are hidden on the web
* Fixed broken links in the data file
