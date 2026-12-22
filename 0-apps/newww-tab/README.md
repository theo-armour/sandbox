# NewwwTab README.md 

* https://theo-armour.github.io/sandbox/0-apps/newww-tab/

A home page and new-tab page: columns of sections of short links, in one HTML file. The links live in a Markdown file, and the page edits that file itself: rename, drag, add and delete, each saved as a commit to GitHub so every browser shows the same links.

## Releases

The page my browsers open, `newww-tab.html`, is a release: it only changes when I type `release` in a chat with an AI agent. Changes are made and tried out in `newww-tab-dev.html`, the working copy. The small `r1` or `dev` beside the page title says which one is showing; point at it to see when that release was made.

* `release` tests the working copy, copies it over `newww-tab.html` with the next number, and keeps a frozen copy in `releases/`
* `rollback rN` puts an earlier release back
* `newww-tab-tests.html` runs the tests against a pretend GitHub: open it in a browser, nothing is committed
* Both copies edit the same data file, so links changed while trying out the working copy are really changed
* The steps are written out in [AGENTS.md](AGENTS.md)

## Column widths

Each column is as wide as its longest link name or section title, so shortening the longest name in a column makes that column narrower and leaves room for more columns. Names in closed sections count too, so a column does not jump when a section opens. Two limits in `:root` at the top of the file: `--col-width` is the widest a column may be (longer names are cut with …) and `--col-min` the narrowest.

## Scratch pad

The small text box in the title bar is a place to park text: type, cut, copy and paste as you like. It saves as you type and stays in that browser until you clear it, so text pasted in one tab is there in the next new tab. Drag its corner to make it bigger. It is never sent to GitHub.

## Open and closed sections

Click a section title to open or close it. Each browser remembers your choice for the next visit. A section you have never clicked follows the data file: `### + Title` starts open, `### - Title` starts closed. Hovering a closed section still opens it for a peek without changing what is remembered.

## Editing links

Links live in `newwwtab-data-default.md`.

* Click ✏️ to turn on edit mode, then click any link or section title to rename it. Enter saves to the data file; Escape cancels. Click ✏️ again to go back to normal.
* In edit mode, drag a link to move it. A line shows where it will land: above or below another link, in the same section or a different one. Drop it on a section title to put it at the end of that section.
* In edit mode, drag a section by its title to move the whole section. Drop it on the top half of another section to land above it, or the bottom half to land below it, in any column.
* In edit mode, point at a link and click the ✕ at its right to delete it. It asks first.
* In edit mode, click **＋ section** at the foot of a column to add an empty section there. Its title opens for editing at once. Fill it by dragging links onto its title.
* In edit mode, point at a section title and click the ✕ at its right to delete the whole section, links included. It asks first, and says how many links will go.
* In edit mode, click **＋ column** at the right of the board to add a column. It comes with one empty section, whose title opens for editing. A column's own `##` title is never shown, so it is written as `## New column` in the file.
* In edit mode, each column has a dashed **⋮⋮** handle at its top. Drag it onto the left half of another column to land before it, or the right half to land after it. Click the ✕ on the handle to delete the column with everything in it. It asks first, and says how many sections and links will go.
* To add a page, drag a link from another tab or window (a link on a page, or the icon at the left of the address bar) onto the board. This works with or without edit mode. Drop it above or below a link, or on a section title to put it at the end of that section. Its name opens for editing at once: shorten it and press Enter, or press Escape to keep the name it came with.
* Each rename, move, addition or deletion is a commit to the data file on GitHub, so every browser sees it. Run `git pull` before editing the file by hand.
* The first save in a browser asks for a GitHub token. Make one at GitHub → Settings → Developer settings → Fine-grained tokens: repository access "Only select repositories" → `sandbox`; permission Contents → Read and write. The token is kept in that browser's localStorage.
* Once a browser has a token, the page reads its links straight from GitHub, so a rename shows at once, without waiting for Pages to rebuild. This is also true of the local copy: hand edits show there after they are pushed.
* Alt+click a link or section title, in any mode, to open the data file at that line (VS Code when local, github.dev on the web).

## Changelog

### r2 — 2026-12-21

* Point at the release number beside the title to see the date and time of that release
* Fixed: the local copy refused every save ("has changed on GitHub") when it had read the data file beside it, because that file has Windows line endings
* A section with no links takes a dropped link anywhere on it, not only on its title, and a title now lights up under a dragged link outside edit mode too

### r1 — 2026-12-18

* Release system: a working copy, numbered releases in `releases/`, a tests page, and the release number beside the title
* Tidy-up: ＋ column now works on an empty data file, small code cleanups, old dated backups pruned
* Removed the 📌 +NewwwTab bookmarklet button: dragging a link in replaces it

### 2026-12-17

* Edit mode renames in place: click a link or section title, type, Enter. The change is committed to the data file on GitHub, using a token pasted once per browser
* Edit mode moves links: drag one to a new place in its section or another one
* Edit mode moves sections: drag one by its title to a new place in any column
* Drag a link in from another tab or window to add it, in any mode; its name opens for editing straight away
* Edit mode deletes a link (✕ at its right, with a confirmation) and adds a section (＋ section at the foot of a column)
* Each browser remembers which sections you opened or closed
* Edit mode deletes a section (✕ at the right of its title, with a confirmation) and adds a column (＋ column at the right of the board)
* Edit mode moves and deletes columns: each has a handle at its top to drag, with a ✕
* Code cleanup: the board is built by small functions (link, section, column), repeated code is shared, and a dropped link must be an `http`, `https` or `file` address
* Scratch pad in the title bar: a small text box that keeps its text in the browser
* Each column shrinks to its longest name, up to the old fixed width
* Alt+click still opens the data file at that line

### 2026-10-21

* Edit mode (✏️): click a link or section title to jump to its line in the data file
* 📌 +NewwwTab bookmarklet copies the current page as a link line
* Favicon: `favicon-newww-tab.svg`
* Hovering a closed section opens it; moving away closes it (click to keep it open)
* Larger section toggle arrows
* Sections of only `file://` links are hidden on the web
* Fixed broken links in the data file
