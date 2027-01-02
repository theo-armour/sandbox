# TRMNL

Notes on what my TRMNL e-ink display shows and how it is set up.

* https://usetrmnl.com/dashboard
* The device ID, MAC address and API key are kept in my private notes, not here

## Agenda Reminders plugin ~ 2026-12-13

The device shows the current time slot from `0-agenda-reminders.md` in my private agenda repo, with the following slots below it for as far as the screen has room.

* Plugin: Private Plugin "Agenda Reminders" ~ https://trmnl.com/plugin_settings/2964/edit
* Playlist: Agenda Reminders only. Weather was removed from the playlist; the plugin is still connected
* Strategy: Polling, GET, every 15 minutes
* Polling URL: `https://api.github.com/repos/theo-armour/agenda/contents/0-agenda-reminders.md`
* Headers: `Authorization: Bearer {{ github_token }}` and `Accept: application/vnd.github+json`
* Token: a GitHub fine-grained token ~ only the `agenda` repo ~ Contents: Read-only. It lives in the plugin's "GitHub Token" field and nowhere else
* Markup: a script in the plugin's Full layout decodes the file, finds the slot for the current Pacific time and fills the screen from there, carrying on into the following slots until no more whole lines fit (about 12 lines)
* Bottom right corner: the date and time the screen was drawn, then the current San Francisco temperature in °F and °C, like `Sun 12/13·8:03pm·50°F·10°C`. The script fetches the temperature from Open-Meteo (free, no key); if the service doesn't answer, the temperature is left out
* The time is when the screen was last drawn, not a running clock, so it can be 15 to 30 minutes behind

### Editing the reminders

* Edits must be pushed to GitHub. The device updates within 15 to 30 minutes, or right away with "Refresh now" on the plugin page
* A slot needs a heading like `## 09:15 Breakfast`: two or three `#`, a 24-hour time with two digits each side, then the title
* A heading without a time is folded into the slot above it
* The file keeps 24-hour times; the device shows them as `8:00pm`

### If it stops working

* "No reminders yet" on the device: the token has expired or is missing. Make a new one and paste it into the plugin
* "Malformed JSON" on the plugin page: check that the Accept header is `application/vnd.github+json`, not the `raw` one

## Monitor page ~ 2026-12-13

`0-agenda-reminders.html`, in the agenda repo, shows the same screen on a small PC monitor. Double-click it and press F11 for full screen.

* It reads `0-agenda-reminders.md` from the same folder: no token, no push. An edit shows up within a minute, once Google Drive has synced it to that machine
* The time and the current slot update every minute; the temperature every 15 minutes
* The text scales with the window, so it keeps about 12 lines on any monitor
* The browser must be running with `--allow-file-access-from-files`. Without it the page says "Cannot read 0-agenda-reminders.md"
* If the shortcut has the flag and the page still can't read the file: a background process started first without it. Turn off Edge's "Startup boost" (or Chrome's "Continue running background apps"), close every window and start from the shortcut. `edge://version` or `chrome://version` shows the command line in use

## Links

* https://help.trmnl.com/en/
* https://trmnl.com/plugin_settings/2964/edit
* https://trmnl.com/plugin_settings/2964/markup/edit?size=markup_full
* https://github.com/settings/personal-access-tokens

