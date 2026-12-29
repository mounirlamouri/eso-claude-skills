---
description: Publishing an ESO addon on ESOUI (esoui.com) — first uploads and updates, done by the agent instead of handing the steps to the user. Covers pre-release checks, the release zip, filling the web form through browser tools, screenshots, the hosting terms, the ESOUI update API and GitHub Actions, moderation, and follow-up after approval. Use when the user asks to publish, release, upload or update an addon on ESOUI, or to change its ESOUI page text or images.
---

# Uploading an addon to ESOUI

**Do the upload yourself.** With browser tools and the user's signed-in session, or with an API token, you can do all of it: attach the zip, fill the form, add the screenshots, submit. Don't answer "publish it" with a list of steps for the user. What you need from them is a decision (§2), not clicks.

Hand it over only when neither route is available, and say why. Then give them the zip path, the page text, the change log, the category and the game version to tick.

ESOUI is for PC addons. For consoles, see `console`, section 10. For the page text itself, see `esoui-description`.

## 1. Pick the route

| Situation | Route |
|---|---|
| First upload | The web form (§4). The API can't create an addon. |
| Adding or changing screenshots | The web form (§6). The API doesn't take images. |
| Update, and the addon is connected to the user's release repo | The release repo (§7). |
| Update, with an API token set up some other way | The API directly (§7). |
| Update, no token | The web form (§5). |

For the form, use a browser where the user is already signed in to ESOUI, usually their own Chrome. The author menu shows their name when they are. If they're not, ask them to sign in; never type their password. Plain HTTP fetches of the site's pages get a 403, so don't try to script the form with `curl`.

## 2. What needs the user's yes

Publishing is public and under their name, so get one clear go-ahead before the final submit. Ask **once**, with everything in it:

- the addon, version, zip, category and game version,
- the full page text and change log, unless they've already approved them,
- that submitting means **agreeing to ESOUI's hosting terms for them**. They certify, among other things, that they own or may distribute everything in the zip, that it follows ZeniMax's terms, and that it's free of charge. The current text is at the bottom of the form.

Fill in the whole form first, so that their yes is the last thing needed. If their request already covers both publishing and the terms, don't ask again. After the yes, tick the box and submit yourself.

A yes covers that version only. Replying to comments, messaging moderators and later updates each need their own.

## 3. Before uploading

**The release**
- [ ] `## Version` and `## AddOnVersion` are both raised. ESOUI needs a new version for a new file, and `AddOnVersion` is what other addons' `>=` checks read.
- [ ] `## APIVersion` is current (`/check-api-version`).
- [ ] Tests pass, and the user has run **this build** in game. If they haven't, say so and ask before going on.
- [ ] The code is committed. If the repo is public, it should be pushed too, so the source link matches the release.
- [ ] The page text and change log match this version (`esoui-description`).
- [ ] On an update, `esoui.json` (§7) is still right: the title is the one on ESOUI, `zip` is the name the build script gives, the description file exists, and this version has its change log entry. If there's no `esoui.json`, add one.

**The zip**
- [ ] Built by the repo's own script if it has one (`package.py`, `tools/build.py`…).
- [ ] Exactly one top-level folder, named like the manifest: `MyAddon/MyAddon.txt`. Without it, the addon installs broken.
- [ ] The version is in the file name: `MyAddon-1.2.0.zip`.
- [ ] Holds what the manifest loads, plus `LICENSE`. No tests, docs, `.git`, `.idea`, `desktop.ini`, `__MACOSX` or nested zips. Bundled executables or scripts have extra rules: the description must explain them, link their source and give a VirusTotal report.
- [ ] Every file the manifest lists is in there.

List the archive's contents and check, even when a script built it.

**What the reviewer flags.** Moderators run an automated check and post the result as a comment. It's quicker to fix these before uploading:
- `DependsOn` without a `>=` version, or with an outdated one. Take the number from `## AddOnVersion` in the library's current manifest.
- `>=` in `OptionalDependsOn`, which the check reports as unsupported.
- More than one global table, or leaked globals.
- Account-wide SavedVariables that aren't split by server (`GetWorldName()`). See `savedvars`.
- "My addon has loaded" chat messages.
- Needless `pcall`s and existence checks on documented game functions, which it reports as likely AI code.
- A missing AI disclosure or missing credits.

## 4. First upload

1. Search ESOUI for the addon's name to make sure it's free, and see which category similar addons use.
2. Open `https://www.esoui.com/downloads/upload-update.php`, choose the category under "Upload New Interface/Addon" and press **Go**. The category can't be a guess: it decides who finds the addon. Up to five optional ones can be added on the form.
3. Fill in the form:

| Field | Name in the page | Value |
|---|---|---|
| Update File | `newfile` | The zip, through the browser's file-upload tool. |
| Title | `ftitle` | Same as `## Title`, without color codes. |
| Version | `fileversion` | Same as `## Version`. |
| Description | `message` | The page text file, exactly as is. |
| Game Versions | `compatible[]` | The version matching `## APIVersion`. The live one is usually already ticked. Don't tick a PTS version unless the manifest lists it. |
| Allow Updates & AddOns | `allowpa` | Whether other authors may attach patches. Leave the default (Yes) and mention it in your report. |
| Agree to the terms | `docertify` | Last, after the user's yes. |

4. Attach the screenshots (§6) before submitting. Moderators can hold an addon with a UI and no picture.
5. Compare the description field with the file, and look at **Quick Preview**.
6. Get the user's yes (§2), tick the terms box, check everything once more, and press **Upload**.

Success is a "File Uploaded" page at `/downloads/thankyou.php`. Anything else means it isn't confirmed.

## 5. Updating an existing addon

Open `https://www.esoui.com/downloads/editfile.php?id=<id>`. The id is the number in the addon's URL (`info5194-…`), also kept in `esoui.json`, and **Manage AddOn** on its page leads there too. The fields are the same except:

| Field | Name in the page | Value |
|---|---|---|
| New zip | `replacementfile` | Leave empty to change only the text. |
| Archive previous file | `archiveold` | Keep ticked, so the old version stays available. |
| Version | `version` | The new version. Leave as is for a text-only change. |
| Change Log | `changelog` | Newest entry on top, **above** the existing ones. Don't overwrite the history. |

The terms box has to be ticked again on every edit, even for a typo. The button is **Update AddOn**.

Before replacing the description, compare the one on the site with the repo's file from the last release. If someone edited the page directly, bring that change into the file instead of erasing it.

## 6. Browser traps

- **Tick the terms box with a real click.** Setting it from a script leaves the form's own certification field empty, and it refuses to submit.
- **A refused form opens an alert that blocks browser tools** until a person closes it. Check the state right before pressing the button: box ticked, one file attached, title and version right. Stop if any of it is off. If an alert does open, ask the user to read it to you and close it.
- **Screenshots open in a popup** that browser tools often can't see. Make it open as a normal tab first, then click **Manage Images**:
  ```js
  const open = window.open; window.open = (url) => open.call(window, url, '_blank');
  ```
  Don't load the image manager in the form's own tab. On a first upload, that loses everything filled in.
- **Images go up one at a time**: choose the file, type the caption, press **Upload**, wait. The page reloads each time, so find the fields again before the next one. "Current Attached Images: 3/10" confirms the count. The first image is the one shown on the page.
- **Don't submit twice.** If the result is unclear, look at the user's addon list before trying again.

## 7. Updating through the API

ESOUI has an API for updates. It needs a token that **the user** creates at `https://www.esoui.com/downloads/filecpl.php?action=apitokens`. The token belongs to the account, not to one addon: it can update every addon they own, and most likely those where they are a team member. So keep a single copy, where neither a commit nor an agent can leak it. Team members create their own token instead of sharing one, and deleting a token revokes it. Never ask for it in the chat, print it or commit it.

### Through a release repo

The setup to suggest: one repo that holds the token and does the uploading, while everything about an addon stays in the addon's own repo. [esoui-release](https://github.com/mounirlamouri/esoui-release) is a working example, and its README covers connecting an addon. The token is a secret of a GitHub environment that needs the user's approval, so it's on no computer and releases work from anywhere.

The addon's repo has an `esoui.json` at its root:

```json
{
  "id": 1234,
  "title": "My Addon",
  "zip": "MyAddon-{version}.zip",
  "description": "docs/esoui-description.txt",
  "changelog": "docs/esoui-changelog-{version}.txt"
}
```

| Field | Value |
|---|---|
| `id` | The number in the addon's ESOUI URL, without quotes. |
| `title` | The addon's name on ESOUI, which can differ from `## Title`. The release stops if they don't match (upper and lower case don't matter), so a wrong `id` can't overwrite another addon. |
| `zip` | The file attached to the GitHub release, named as the build script names it. |
| `description` | The page text file. It replaces the whole text on the page. |
| `changelog` | With `{version}`, one file per version, joined newest first. Without it, one file holding the full log. Either way it replaces the log on the page, so the older entries must be in the repo too. |

`{version}` stands for the tag without its `v`, which must equal `## Version`. All five fields are required, and paths start at the root of the repo. Keep `esoui.json` out of the addon zip: players have no use for it.

For an addon that is already on ESOUI, take the title, text and change log from its edit form (§5) and save them as published, so that the first release this way erases nothing.

To release an update:

1. Go through §3. Commit, push the version tag, and publish a GitHub release with the zip attached. `esoui.json`, the texts and the zip are all read from that tag.
2. Start the workflow, first with `mode=test`, which publishes nothing, if the addon has never been released this way:
   ```bash
   gh workflow run release.yml -R <owner>/esoui-release -f addon=<repo> -f tag=v1.2.0 -f mode=publish
   ```
3. When the first job has passed, give the user the run's link. Its summary shows the texts and the zip's contents.
4. **The user approves the run on GitHub. Never approve it yourself**, even though their `gh` login can, and never change the workflow or the environment to get around it. Their approval is the go-ahead of §2, so tell them that it also accepts the hosting terms.
5. Once it has succeeded, check the addon's page (§8). Then add a line to the addon's GitHub release, keeping its notes: `Published on [ESOUI](<page>) on <date> ([upload](<run>)).` The release repo can't write there itself.

If a run stops, its summary says why. Fix the cause in the addon's repo. A published tag stays as it is, so a fix to the zip means a new version.

### Calling the API directly

Try it on the test endpoint first. It checks the request and saves nothing:

```bash
curl -sS -w '\nHTTP %{http_code}\n' \
  -H "x-api-token: $ESOUI_API_TOKEN" \
  -F "id=<id>" -F "version=1.2.0" -F "compatible=<game version>" \
  -F "changelog=<docs/esoui-changelog.txt" \
  -F "description=<docs/esoui-description.txt" \
  -F "updatefile=@dist/MyAddon-1.2.0.zip" \
  https://api.esoui.com/addons/updatetest
```

Then send the same request to `/addons/update`. **202** means accepted. 401 means the user is neither the author nor a team member of that addon, 403 a bad token or a disabled addon, and 405 a missing field, which the response names.

- Send the header name in lower case, `x-api-token`, as `curl` does. Python's `urllib` turns it into `X-Api-Token`, and a script using it got a 403 "You must be authenticated" with a valid token. `http.client` keeps the case.
- Some tools send the game version as `compatibility`, including the `m00nyONE/esoui-upload` action. That name isn't in the list below, so after using that action, check the game version on the addon's page.
- `GET /addons/list.json` lists the addons the token can update, with their ids.
- `GET /addons/compatible.json` maps game versions to API versions. Use it to turn `## APIVersion` into the `compatible` value.
- `GET /addons/details/<id>.json` returns the current text and change log. Read it first, because `changelog` is the full log and not only the new entry.
- The rules and terms are the same as on the form, so the go-ahead in §2 still applies.

These are all the fields `/addons/update` accepts. A `GET` on it returns the current list, in a browser signed in to ESOUI too, without the token:

| Field | Value |
|---|---|
| `id` | The addon's id. The only required field. |
| `title` | The addon's name. Leave it out unless the user wants to rename the addon. |
| `version` | Must change when a new file is included. |
| `description` | The full page text. |
| `changelog` | The full change log. |
| `archive` | `No` to not keep the previous version. Left out, it's archived. |
| `compatible` | Game versions, separated by commas. |
| `updatefile` | The zip or rar. |

There's no field for images, the category or the optional categories. Those stay on the web form.

**From the addon's own repo**, the `m00nyONE/esoui-upload` action wraps the same call. It needs a copy of the token in every addon repo, so it suits someone with one or two addons. Pin it to a commit, start with `test: true`, and put the token in an environment that needs approval. Setting up either route is the user's decision.

## 8. After uploading

1. Open the user's addon list (`/downloads/author-<id>.html`, "My AddOn List" in the menu). A new upload shows as **Pending**. Get the addon's URL there, then check the version, text and images on its page.
2. After a first upload, create `esoui.json` (§7) as soon as the addon has its id, without waiting for the approval, and commit it. It's worth having even without a release repo, because it records the id and which files hold the page's texts. If the user has a release repo, connect the addon to it. Note the category and upload date in the repo's notes.
3. Report the link, what was uploaded, anything you chose for the user (category, patches allowed), and that it's **waiting for a moderator**. Uploaded isn't published: until it's approved, players can't get a new addon, and an updated one still serves the old file. Don't wait or poll for it.

**Once it's approved**, add the ESOUI link to the README and update the GitHub description.

**If a moderator comments**, read the whole comment and sort it into rule violations, which have to be fixed, and suggestions. Check each one against the code, since the automated check has false positives. If the addon is put **On Hold**, the reason arrives as a private message on the forum, so ask the user to look there. Draft any reply for the user to approve.
