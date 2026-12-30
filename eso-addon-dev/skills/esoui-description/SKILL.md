---
description: Writing or updating the public description of an ESO addon — the ESOUI page text in BBCode, the change log, screenshot captions, and the matching manifest, README and GitHub one-liners. Covers what to put first, dependencies with links, the AI disclosure, credits, source URL and license, and checking every claim against the code. Use when preparing a release, drafting or reviewing an ESOUI description, or when a feature change makes the existing page text stale.
---

# Writing an ESO addon description

The ESOUI page is where a player decides whether to install the addon, usually within the first two lines. It's also what the moderators review. This skill covers what to write. To put it on the site, see `esoui-upload`.

## 1. Where the text lives

Keep the page text in the repo so that it's reviewed and versioned with the code:

```
docs/esoui-description.txt          -- the whole page text, BBCode, pasted as is
docs/esoui-changelog-1.2.0.txt      -- the change log entry for that version
docs/screenshots/                   -- the images on the page, also used by the README
```

If the repo already keeps them somewhere else, follow that. Update the file first, then the site, never the site alone.

An `esoui.json` at the root of the repo points at the page text and the change log, and releases read them through it (`esoui-upload`, section 7). If you rename or move either, update it in the same commit. When its `changelog` path contains `{version}`, each version needs its own file, named with the exact `## Version`: add a new one for every release, and keep the old ones, because the log on the page is built from all of them.

**Before writing, read the code**, not only the README: the manifest (dependencies, version), the slash commands, the settings panel and its defaults, and the localization files. For an update, also read what changed since the last release tag.

## 2. Structure

Use this order, and leave out any section with nothing to say:

1. **Headline**: the benefit to the player, in one line. Not the addon's name, which the page already shows. "Never miss a riding lesson", not "Riding Trainer 1.0".
2. **One short paragraph**: what it does and where the player sees it.
3. **How to use**: numbered steps with the real commands or clicks. If the addon works without any action, skip this.
4. **What it does**: a list, each item starting with a bold phrase that makes sense alone.
5. **Commands** and **Settings**: with the defaults.
6. **Good to know**: surprises the player would otherwise report as bugs, such as gold being moved, or data that only appears after logging in on each character.
7. **Limits**: PC only, languages, gamepad mode not tested, what the game doesn't let addons do.
8. **Dependencies**: required, then optional. See §3.
9. **Credits**: whenever they apply. See §4.
10. **AI disclosure**: when AI was used, at the bottom, just before the source line. See §5.
11. **Source code, issues and license**: one line.

Most popular pages are 1,000 to 5,000 characters. Large ones (Combat Metrics, AwesomeGuildStore) add an FAQ, which is worth doing once the same question has come up twice in the comments. Libraries are different: their readers are developers, so lead with what the library provides and a short code example.

## 3. Dependencies

ESOUI's rules require every **non-optional** dependency to be listed in the description. Take the list from the manifest and never from memory:

- `## DependsOn` and `## PCDependsOn` → **Requires**. The addon won't load without these.
- `## OptionalDependsOn` → **Optional**, with what each one adds for the player: "LibAddonMenu-2.0 (the settings panel)". Leave out the ones that only help you, such as a debug logger.
- No required ones → say "None required."

Link each library to its ESOUI page. Look the page up instead of guessing the number in the URL. Also name anything needed that the manifest can't express, such as "at least one price addon for LibPrice to read".

**Placement.** ESOUI suggests the top "at best", so that players see them in Minion, and many popular pages do that. The template puts them near the end so that the page opens with what the addon does. Move the **Requires** line up, under the first paragraph, if a dependency is unusual or players keep missing it.

## 4. Credits

ESOUI's rules ask for credit for code, ideas, data or assets taken from other addons, including anything an AI assistant drew on. A page without them can be put on hold.

- Name the addon **and** its author, and what came from it.
- Search ESOUI for addons that do something similar. If one inspired yours, say so. If it's only similar, tell the user and let them decide.
- Check the license of anything copied. Credit doesn't replace permission.

Don't use the page to advertise the author's other addons unless they ask for it.

## 5. AI disclosure

If AI helped write the addon, say so in one short paragraph:

```
[b]AI disclosure:[/b] this addon was written with the help of an AI coding assistant. I review every change and test it in game.
```

- **Don't name the tool.** Which assistant it was is a detail to the reader.
- **The second sentence is a claim by the author, so it must be true.** Ask the first time you use it for an addon. Don't write it on their behalf.
- **Put it at the bottom**, just before the source and license line. The page opens with what the addon does for the player, and the disclosure is there for whoever looks for it. ESOUI's rules ask for it at the beginning, so a moderator may bring it up. Don't move it up on your own: that's the author's decision.
- **Don't leave it out** when an assistant wrote any of the code, even if the author reviewed it all. ESOUI makes it optional only when AI was limited to research and ideas, and the author wrote, reviewed and tested the final code themselves.
- **If the author can't vouch for the generated code**, drop the second sentence.

## 6. Source and license

End with one line:

```
Source code and issues: [url=https://github.com/<owner>/<repo>]github.com/<owner>/<repo>[/url] (GPL-3.0).
```

Take the URL from `git remote get-url origin` and the license from the `LICENSE` file. Check that the repo is public, because a private one gives players a 404. If there's no `LICENSE` file, tell the user instead of naming a license.

## 7. Template

```
[size=4][b]<The benefit, in one line>[/b][/size]

<Addon> <does what>, <where the player sees it>.

[size=3][b]How to use[/b][/size]
[list=1]
[*]<First step, with the real command: [i]/mycommand[/i]>
[*]<Second step>
[/list]

[size=3][b]What it does[/b][/size]
[list]
[*][b]<Feature>.[/b] <What the player gets from it.>
[/list]

[size=3][b]Commands[/b][/size]
[list]
[*][b]/mycommand[/b]: <what it does>.
[/list]

[size=3][b]Limits[/b][/size]
[list]
[*]PC only. In English.
[/list]

[size=3][b]Dependencies[/b][/size]
[b]Requires:[/b] [url=https://www.esoui.com/downloads/info7-LibAddonMenu.html]LibAddonMenu-2.0[/url].
[b]Optional:[/b] [url=<ESOUI page>]<Library>[/url] (<what it adds>).

[b]Credits:[/b] <Addon> by <author>, for <what>.

[b]AI disclosure:[/b] this addon was written with the help of an AI coding assistant. I review every change and test it in game.

Source code and issues: [url=https://github.com/<owner>/<repo>]github.com/<owner>/<repo>[/url] (<license>).
```

**BBCode, not Markdown.** ESOUI runs on vBulletin, so `**bold**`, `#` headings and backticks show up as typed. Use `[code]` for blocks of code or aligned numbers.

**Don't wrap lines.** Every newline in the file becomes a line break on the page, so keep each paragraph and list item on a single line, however long.

## 8. Style

- Write for a player. "Trains your riding skills when you talk to a stablemaster", not "hooks the stable interaction event".
- Use the game's own words for zones, stations, currencies and menus.
- Give numbers where they help: "30,000g for 60 lessons at 500g".
- Be plain. No "ultimate", no "must-have", no emoji.
- Write in English, even if the addon is localized. List the languages it supports.
- **Check every claim against the code.** Commands exist, defaults match, limits are current. Don't write "tested" or "confirmed in game" for something the user hasn't confirmed, and don't understate it either: ask.

## 9. Change log

It goes in ESOUI's separate Change Log tab, never in the description. Newest version first:

```
[b]1.1.0[/b]
[list]
[*]New: a confirmation before buying the more expensive coffer. It can be turned off in the settings.
[*]Fixed: the window opened off screen after a resolution change.
[/list]
```

Write what players will notice, not commit messages. Mention changed defaults and any setting that gets reset. For a first version, "First release." is enough.

## 10. Screenshots

- Suggest two to four that show the addon doing its job, and put the most telling one first. ESOUI wants a picture for anything with a UI. It takes .png, .jpg and .gif, up to 10 images, each at most 1920 x 1920 and 5 MB.
- The user takes them in game. Tell them exactly what to have on screen, and crop to the addon.
- Look at each image before it goes out: account names, chat and guild names are personal.
- Give each a caption that says what the player is looking at.

## 11. Keep the other descriptions in step

The same addon is described in several places. After changing one, check the rest:

| Where | Form |
|---|---|
| `## Description:` in the manifest | One plain sentence, no BBCode. |
| GitHub repo description | One sentence. Remove "not yet released" once it is. |
| `README.md` | Markdown. The same facts, plus install and development notes. |
| Bethesda.net (console) | Different markup. See `console`, section 10. |

## 12. Before showing it

- [ ] The first two lines say what the player gets.
- [ ] Every `DependsOn` entry is listed and linked.
- [ ] Commands, defaults and limits match the code.
- [ ] Credits are given or confirmed unnecessary.
- [ ] The AI disclosure is there if it applies, at the bottom, names no tool, and the author stands behind it.
- [ ] The source URL works and the license matches `LICENSE`.
- [ ] BBCode tags are balanced and paragraphs aren't wrapped.

Then show the user the full text, not a summary. It's published under their name.
