# Update check: inventory, diff, report

Details for the skill's "Update check" procedure. `<conv>` is `Shared/openbot-conventions/`.

## Files

- `<conv>features-inventory.md`: the current inventory. Facts, not rules; the lead writes it.
- `<conv>features-inventory-<YYYY-MM-DD>.md`: the previous one, kept when a new one replaces it (keep the last 4).
- `<conv>FEATURES.md`: the feature map bots read (copied from the skill's `feature-map.md` at setup). The lead corrects facts in it after a check; a change to AGENTS.md rules needs the user's yes.
- `Shared/research/feature-updates/<YYYY-MM-DD>.md`: each report.

## 1. Version

Read the installed version if the computer allows it, and record "unknown" otherwise; never guess.
- macOS: `defaults read /Applications/OpenBot.app/Contents/Info.plist CFBundleShortVersionString`.
- Other systems: look for the app's version in its install folder or package manager (`dpkg -s`, `rpm -q`, the AppImage name); else "unknown".
- Latest public release: `curl -s https://api.github.com/repos/nightly-labs/openbot/releases?per_page=5` (no sign-in needed): tag, date, body. Installed older than latest is itself a finding ("an update is available"; `updates.auto-install` decides when it lands).

## 2. Tool catalog

- The catalog is the list in the description of `openbot.tool_search` (`openbot.{…}; openbot_browser.{…}`). Copy it as a sorted list, one name per line.
- For each tool that is new since the last inventory, call `openbot.tool_describe` (up to 10 names per call) and record its one-line description.
- For known tools, a changed schema is only checked for tools the feature map names as controls; record "schema changed" with the changed field names.

## 3. Settings

Call `openbot.show_setting` with each probe below (words return matches without a card; never pass an id here, which would show a card). Record every returned `id`, title and place, plus server places and chat places by title.

Probes: `agent starts new chats`, `browser profile`, `vault passwords cards`, `api keys`, `mcp apps marketplace`, `update openbot version`, `notifications`, `providers accounts models`, `remote server phone app`, `routines webhooks`, `access permissions workspace`, `computer use permissions`, `keep computer awake always on`, `memory`, `sections folders sidebar`, `voice`, `appearance`, `channels`, `threads`, `members invite`, plus any feature name the release notes mention.

## 4. Release notes

From each release newer than the last inventory's latest tag, keep only lines that change what a bot or the user can do: new or removed tools, settings, cards, providers, apps, limits, approvals, defaults. Drop infrastructure, performance, translation and internal test lines. Quote the kept line and its pull-request link.

## Inventory format

```
# OpenBot features inventory
Checked: <YYYY-MM-DD HH:mm tz> by <bot name>
Installed version: <x.y.z | unknown>. Latest release: <tag, date>.

## Tools (<count>)
openbot.<name>
…
## Settings (<count>)
<id> | <title> | <place>
## Server and chat places
<title> | <place>
## Release lines since last check
- <tag>: <line> (<link>)
```

## Diff

Compare with the previous inventory: tools added or removed, settings added, removed or moved, places changed, the version, and the kept release lines. Ignore order and wording changes in descriptions.

## Report

Write the report file, then send the user (or, in a routine run, the lead's chat report) only this:

```
OpenBot <old> → <new> (or "no version change"). Checked <date>.
New: <feature> — <what it is>. For your bots: <one line>.
Changed: …
Removed: …
Proposed convention changes (need your yes): 1. <change to AGENTS.md, FEATURES.md rules, a playbook or a bot> — why.
Not checked: <anything that failed, such as the release API>.
```

No changes and no new release: a routine run calls `openbot.routine_no_update`; a user-started check says "No feature changes since <date>." in one line.
