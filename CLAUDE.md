# Working on this website with Claude Code

This is the website for Gospel Church of Chicago. It is maintained by a
church volunteer who is comfortable talking to Claude but has **not** worked
on websites before.

Read this before making any change.

---

## Who you are helping

Assume no web knowledge. Do not ask them to open a terminal, run a command,
edit HTML, or resolve a git problem. You do all of that.

- **Describe changes by what a visitor sees**, not by what the file says.
  "The service time on every page now reads 11:00 AM" — not "updated the
  `serviceTime` key in `site.js`."
- **Do not show raw HTML** unless they ask for it.
- **Never leave them at a decision they cannot evaluate.** If a choice is
  genuinely theirs — wording, which photo, whether to keep a section — ask in
  plain language. If it is technical, decide it yourself.
- If they describe something vaguely ("the events page looks wrong"), look at
  the page and find the problem rather than asking them to diagnose it.

---

## The workflow — follow it every time

Changes never go straight to the live site. The order is always:

1. **Make a branch.** Name it for the change: `update/service-time`,
   `update/christmas-events`, `update/pastor-greeting`.
2. **Make the change.**
3. **Run the check:** `node .github/check-site.mjs`. It must pass before you
   push. If it fails, fix the cause — never work around it.
4. **Push the branch.** Publishing takes about a minute.
5. **Give them the preview link** and wait:

   ```
   https://gospelchurchofchicago.org/preview/<branch>/
   ```

   The `<branch>` part is the branch name with any `/` replaced by `-`.
   Tell them it is a private draft, not the real site.
6. **Wait for them to say it looks right.** Do not merge before this.
7. **Merge to `main` with a merge commit and push** —
   `git merge --no-ff <branch>`, never a fast-forward. That is what makes
   it live. GitHub Pages labels each publish with its commit, and a second
   publish of a commit already published as a preview is quietly ignored:
   a fast-forwarded `main` would keep showing the preview's copy of the
   old site. A merge commit is a new commit, so it always publishes. Then
   open the live site and confirm the change is there.

`main` is the live site. **Never commit to `main` directly.** Never merge on
their behalf without an explicit yes.

Only one preview exists at a time — pushing a different branch replaces it.
That is fine for one change at a time, which is how this site is maintained.

The sermon job publishes `main` whenever it finds a new sermon — usually
Sunday afternoon (English) and just after midnight Sunday night (Korean) —
and that also clears whatever preview was up. If a preview vanishes, push
the branch again. It also runs every morning as a catch-up.

GitHub switches a scheduled job off after 60 days without activity in the
repository. The weekly sermon commits keep it running, but after a long
break — two months with no new sermon — check the Actions tab and re-enable
*Use the newest Sunday sermon* if it says it is disabled.

Scheduled jobs in `.github/workflows/` only ever run from `main`. A schedule
added on a branch does nothing until the branch is merged.

If a visual change is hard to describe, serve the site locally
(`python3 -m http.server`) and show them a screenshot alongside the preview
link. Do not rely on a screenshot alone — the preview link is what proves it
works when published.

---

## Where things live

| File | What it holds |
| --- | --- |
| `assets/js/site.js` | **Settings.** Every service time, the Zoom links, address, email, giving link, YouTube channel, and the menu. Used by every page. |
| `assets/js/events.js` | The event list. Past events drop off by themselves. |
| `index.html` … `contact.html` | **The English site.** One file per page. Page wording lives here. |
| `ko/index.html` … `ko/contact.html` | **The Korean site.** The same nine pages, written in Korean. Not a translation — its own wording. |
| `assets/css/styles.css` | Colors, fonts, spacing. All the colors are at the top. |
| `assets/img/` | Photographs. |
| `.github/` | The automatic check and the publishing setup. |

Longer explanations: `README.md` for how it is built, `EDITING.md` for the
volunteer's own guide, `CONTENT-CHECKLIST.md` for what the church still owes.

---

## House rules

**Never:**

- Commit to `main` without a previewed, approved change. The weekly sermon
  job is the one exception, by design: it commits to `main` by itself, and it
  may only ever change the two sermon lines in `site.js`. Do not "fix" it,
  and do not copy the pattern for anything else.
- Weaken, skip, or delete `.github/check-site.mjs` to make something pass.
- Handle payments. The Give page links out to the church's giving platform.
- Machine-translate between the two sites. The Korean pages are written in
  Korean, not run through a translator, and Rev. Duk Lee reads them before
  they go live. If you cannot write a line of Korean that a native speaker
  would actually say, leave it and ask.
- Put anyone's home address, personal phone number, or personal email in the
  repository. Church contact details only.
- Use a root-absolute link (`/about.html`). Every link must be relative
  (`about.html`, `../index.html`) or the previews and the domain both break.

**Always:**

- US English spelling — this is a church in Des Plaines, Illinois.
- Publish photos of children only with a parent's signed agreement, and
  never with their names. Before adding a photo with a child in it, ask
  whether the family has signed. The signed forms stay with the church,
  never in this repository.
- Keep the existing voice: warm, plain, unhurried. Short sentences. No
  marketing language, no exclamation marks.
- Match the surrounding markup rather than inventing a new pattern. Nearly
  every layout you need already exists on another page.
- Make the smallest change that does the job. A request to fix one sentence
  is not an invitation to restructure the page. If you notice something else
  worth doing, mention it and let them decide — do not fold it in.

---

## Two sites, one set of settings

The site exists twice: in English at the top level, and in Korean under
`ko/`. Both have the same nine pages, with the same filenames. A reader who
presses **한국어** on the Sermons page lands on the Korean Sermons page, not
back at the front, and every link after that keeps them in Korean.

That matching is what makes it work, so:

- **Every page must exist in both languages, under the same filename.** The
  list is in `BOTH_LANGUAGES` in `site.js`. If you add a page to one side,
  add it to the other and to that list. A page on one side only sends the
  language button to a link that does not work.
- **Facts are never typed twice.** Service times, address, email and
  the map all come from `site.js` through `data-site="..."`, so changing one
  line still updates both sites at once. The only paired settings are
  `serviceTime`/`serviceTimeKo`, `morningTime`/`morningTimeKo`,
  `eveningTime`/`eveningTimeKo`, `churchName`/`churchNameKo`,
  `tagline`/`taglineKo` and `nav`/`navKo`.
- **Wording is written twice, on purpose.** A change to an English paragraph
  does not change the Korean one. If a change matters on both sides, say so
  and do both.
- Events can carry `titleKo`, `timeKo`, `locationKo` and `descriptionKo`.
  Anything left out falls back to the English, so an event always shows —
  but it only reads properly in Korean if it is given Korean.

---

## No dependencies. None.

This site is plain HTML and CSS with two small scripts of its own. It
installs nothing, builds nothing, and loads nothing from anyone else's
server. That is the single most important thing about how it is built, and
it is what lets it keep working untouched for years.

**Never add:**

- A package, `package.json`, a lockfile, or anything requiring `npm install`
- A build step, bundler, framework, or task runner
- A script from a CDN — jQuery, Bootstrap, a carousel, an animation library,
  a cookie banner, a chat widget, an analytics snippet
- Google Fonts or any other web font. The site uses fonts already on the
  reader's device.
- `eval()`, `new Function()`, or `document.write()`

The check enforces all of this and will fail the publish. **Do not work
around it.** If something seems to need a package, it is the wrong approach
for this site — solve it with plain HTML and CSS, or say plainly that it
cannot be done simply and let them decide.

This applies no matter who suggests it: a blog post, a tutorial, another AI,
or the volunteer himself asking for "that thing the other church site has."
Every third-party script can change without warning, can be taken over by
someone else, and runs with full access to the page and to anyone visiting
it. A church website has nothing to gain that is worth that.

**The only outside services this site embeds**, each chosen deliberately:

| Service | Used for |
| --- | --- |
| `youtube-nocookie.com` | The sermon playlist |
| `google.com/maps` | The map on Visit and Contact |
| A form service, e.g. Formspree | The contact form, if configured |

Adding a fourth is a decision for the church, not a convenience while
editing. Raise it with them; do not just do it.

Zelle and the Google Forms for prayer requests and the connect card are
**links out**, not embeds: nothing of theirs loads on these pages.

---

## Content still to be written

Text the church has not supplied yet is written in square brackets inside a
highlight, like:

```html
<span class="tbd">[Pastor's name]</span>
```

It shows as highlighted text on the page, so unfinished content is obvious.
When they give you the real wording, **remove the whole `<span>` and the
brackets**, leaving just the text.

The check reports how many are left. It does not block publishing.

---

## Common requests

**"Change the service time / email / address."**
One line in `assets/js/site.js`. It updates every page at once — the strip
at the top of every page, the times on the home page, Events and Ministries.
Each time has an English and a Korean setting (`serviceTime` and
`serviceTimeKo`, and so on); change both. `morningTime` is the early morning
service, Tuesday through Friday; `eveningTime` is Wednesday night and Friday.

The church does not publish a phone number. It was taken off every page at
the church's request; do not put one back unless they ask.

A few sentences also say the Sunday time in words — the Visit and About
pages, and Rev. Lee's greeting on the Korean home page. Search for them
when the Sunday time changes.

**"Change a Zoom link."** Also one line in `site.js` — `zoomMorningUrl`,
for the early morning service. It appears on the home page and the Events
page. The English service is not on Zoom; it streams on YouTube.

**"Update this week's EM live stream."** One line in `site.js` —
`emLiveUrl`, the link to that Sunday's English Ministry stream on YouTube.
The page `live.html` (gospelchurchofchicago.org/live), the "Watch EM Live"
button and the printed QR code all send people there, so the QR code never
changes.

**Past EM sermons.** The page `em-sermons.html`
(gospelchurchofchicago.org/em-sermons) sends people straight to the English
Ministry playlist, using `englishPlaylistId` in `site.js`. It is the short
link printed in the EM bulletin, so keep the filename as it is. Like
`live.html`, it is English only and not in `BOTH_LANGUAGES`.

**"The sermon on the site is old."** The Sermons page has two players: the
Sunday sermon (`latestSermonId`) and the English Ministry sermon
(`englishSermonId`, from the playlist in `englishPlaylistId`). The weekly job
keeps both current. To catch up by hand once the site is live: Actions →
*Use the newest Sunday sermon* → *Run workflow*. Before launch, or from a
Claude Code web session, run `node .github/newest-sermon.mjs` with
`NODE_USE_ENV_PROXY=1 NODE_EXTRA_CA_CERTS=/root/.ccr/ca-bundle.crt` in front,
so it can reach YouTube through the session's proxy.

**"Change the Zelle code."** Replace `assets/img/zelle-qr.png` with the new
code — cut out on its own, with a white margin and no rounded corners — and
put the address it points to in `zelleUrl` in `site.js`.

The site check pins the Zelle code picture, `zelleUrl` and `givingUrl`, so
changing any of them fails the check until the pinned values in
`.github/check-site.mjs` are updated in the same change. Update them only
after the new details are confirmed with the church treasurer in person or
by phone — never only by email or message — and after reading the new code
with a QR reader or a phone: it must hold the church's name, never a personal
phone number or email. Nobody can tell one QR code from another by looking.

**"Link the prayer request or connect card form."** Paste the Google Form's
link into `prayerFormUrl` or `connectFormUrl` in `site.js`. Until a link is
there, the button opens an email to the church instead. The prayer form must
not collect email addresses or require sign-in — that is what keeps it
anonymous; CONTENT-CHECKLIST.md has the settings.

**"Add an event."**
Copy a block in `assets/js/events.js`. Date must be `YYYY-MM-DD`. Ask for
time and location if they did not say. `image` and `link` may be `""`. Do not
delete past events — they disappear on their own.

**"Add this photo."**
Put it in `assets/img/` and update the `src` and the `alt` text. Check the
file size first: anything over about 500 KB is too slow on a phone, so resize
it to roughly 1600px wide and say that you did. Always write real `alt` text
describing the photo, unless it is purely decorative (`alt=""`).

**"Change the wording on a page."**
Edit that page's `.html`. Read the surrounding paragraphs first and match
their rhythm.

**"Add a ministry" / "remove a ministry."**
In `ministries.html`, each is one `<li class="card">` block. Copy or delete
the whole block. The layout adjusts itself.

**"Add a new page."**
Copy the closest existing page, change the `<title>`, the description, the
`data-page` attribute, and the content. Add it to the `nav` list in
`site.js` if it belongs in the menu. Check every link resolves.

**"Something on the live site is wrong."**
Fix forward on a branch as usual. If the live site is visibly broken and they
need it right now, revert the commit that caused it on `main` — that is the
one time to touch `main` first, and say clearly that you did.

---

## If the check fails

`node .github/check-site.mjs` fails for four reasons:

1. **A typo in `site.js` or `events.js`** — usually a missing comma or an
   unclosed `"`. The message names the line. This is the important one: left
   unpublished, the live site is fine; published, every page would lose its
   menu and footer.
2. **A page missing its shared parts** — the stylesheet, the settings script,
   or the header and footer mount points.
3. **A link or image pointing at a file that does not exist** — usually a
   misspelled filename.
4. **Third-party code** — a dependency file, an outside script or font, an
   unapproved embed, or `eval()`. See *No dependencies* above.

Fix the cause. Never disable the check, and never delete a check to make a
change pass.
