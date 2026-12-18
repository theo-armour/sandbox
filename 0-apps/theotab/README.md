# TheoTab

## 2026-12-17

TheoTab may borrow some ideas from:

G:\My Drive\2026-theo-github\theo-armour-sandbox\0-apps\newww-tab\newww-tab.html

The audience/user is simply just me.

In order to test the products I'm building: gubgub, Tootoo, and more, I would like to open, in a very speedy fashion, many of the websites that come out of these projects.

Every organization I built, and all its repos, and everything under theo-armour

https://theo-armour.github.io/

https://github.com/theo-armour/theo-armour.github.io


As usual, it should be a single self-contained HTML app.

Any website that comes out of these projects should be easily accessible through TheoTab.

It should provide a fast and convenient way to navigate between these websites without the need to manually open each one in a separate browser tab.

No need:TheoTab should also remember the state of each website, so that when I switch back to a previously opened site, it resumes from where I left off.

It should update itself the first time it's loaded in a day and any time I ask for it to be updated.

## Releases

Git is the backup; a release is a frozen copy.

- [theotab.html](theotab.html) is the working file, stamped `dev`. Edit this one.
- [releases/r1/theotab.html](releases/r1/theotab.html) is release 1. A release is never edited once cut.
- [index.html](index.html) is a copy of the latest release, so the folder opens on GitHub Pages.
- The stamp is the `<meta name="release">` tag, and it shows at the end of the footer line.

To cut release N: copy `theotab.html` to `releases/rN/theotab.html` and to `index.html`, change the stamp in both copies from `dev` to `rN`, add an `rN` heading to the changelog, then commit.

## Changelog

### r1 — 2026-12-17

- First build: [theotab.html](theotab.html), one self-contained file. Owners on the left, the chosen site in a frame on the right.
- The list comes from the GitHub API: every repo with Pages turned on, for `theo-armour` and each organization on the profile. It is kept in localStorage and refreshed on the first load of the day or with 🔄.
- Filter box: type to narrow the list, Enter opens the first match.
- Header: GitHub icon opens the source, the title reloads the page, 🔑 stores a GitHub token in localStorage. Its tooltip shows requests used / available this hour.
- Owners where I'm not the primary owner (the `OTHERS` list in the script) come last, and show only the repos that have my commits. Each repo is checked once and remembered.
- Lighter on GitHub's tokenless allowance, which the sites in the frame share: one automatic update a day even if it failed, and the checks for my commits run only when a token is saved.
- 🕘 Recent section at the top: the ten sites pushed most recently, across every owner shown.
- Frame controls above the site: ☰ hides the left panel, ↻ reloads the site, 📱 shows it at phone width (390px).
- Open / collapse: ⊟ in the header collapses every section (⊞ opens them all), and each section has a ▸ arrow that turns down when it is open.
- Favicon: 🗂️, drawn inside the file so it stays self-contained.
- Clean-up: a second 🔄 click while an update is running is ignored, a refused token gets its own error message, and helper functions now sit above the code that uses them.
- Keyboard: Up/Down move through the tree, Right/Left open and close an owner, Space views a site.


