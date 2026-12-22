# NewwwTab: rules for AI agents

NewwwTab is Theo's home page and new-tab page, used all day in every browser. The repo's [AGENTS.md](../../AGENTS.md) applies here too; this file adds the release rules.

## The files

- `newww-tab-dev.html`: the working copy. **All changes are made here.** Its release stamp is `dev`.
- `newww-tab.html`: the latest release, the page Theo's browsers open. Never edit it by hand: it only changes through `release`.
- `releases/newww-tab-rN.html`: a frozen copy of each release, kept for rolling back. Never edit, move or delete one. (Opened from that folder a copy finds no data file; it is an archive, not a page to use.)
- `newww-tab-tests.html`: the tests. They load the app in a frame and talk to a pretend GitHub, so nothing is committed.
- `newwwtab-data-default.md`: the links. Both the working copy and the release read and write this one file on GitHub, so an edit made while trying out the working copy is a real edit.

The release stamp is the `<meta name="newwwtab-release">` tag in the head. The page shows it beside its title, with the `revised` date and time as its tooltip.

## Every change

1. Edit `newww-tab-dev.html` and update its `<meta name="revised">`. No dated backup copies: the releases are the backups.
2. Run the tests (below) and get `FAIL 0`. Add a test when a change adds behavior.
3. Add a bullet under `### Unreleased` at the top of the README changelog (create the heading if it is missing).

## Running the tests

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless --disable-gpu --allow-file-access-from-files \
  --user-data-dir="$TEMP/nt-profile" --virtual-time-budget=15000 --dump-dom \
  "file:///G:/My%20Drive/2026-theo-github/theo-armour-sandbox/0-apps/newww-tab/newww-tab-tests.html"
```

The last line of the `<pre>` reads `PASS n  FAIL 0`. Add `?app=newww-tab.html` to test the release. Theo can also just open the tests page in his browser.

## Commands

Theo types them in chat; the agent runs the whole step and reports back.

| Command | Does |
| --- | --- |
| `test` | Runs the tests on the working copy and reports the `PASS / FAIL` line |
| `release` | 1. Runs the tests on the working copy: stop unless `FAIL 0`. 2. The next number N is one more than the highest in `releases/`. 3. Copies `newww-tab-dev.html` to `releases/newww-tab-rN.html` with the stamp changed from `dev` to `rN` and `<meta name="revised">` set to the time of the release (Pacific, `YYYY-MM-DD HH:MM`: the page shows it as the tooltip of the release number), then copies that file over `newww-tab.html`. 4. Runs the tests with `?app=newww-tab.html`: stop unless `FAIL 0` and the stamp reads `rN`. 5. In the README changelog, renames `### Unreleased` to `### rN — YYYY-MM-DD`. 6. Stages the changes (`git add`) and hands off |
| `rollback rN` | Copies `releases/newww-tab-rN.html` over `newww-tab.html`, tests it, stages it. The working copy is left alone |

No git commits, pushes or tags: Theo commits in VS Code. A release is live once he pushes and Pages rebuilds.
