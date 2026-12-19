# Changelog

`/wong-sync` reads the entries newer than your installed version
(`.claude/.wong-stack.json`) as context for planning the update. Newest first.

## Next (minor) — The agent's browser is now Camoucat 159

- **The browser moves to Camoucat.** Camoufox has a new name, Camoucat. The `camoufox` library on PyPI stops at 0.5.11, so the browser can get no new version under the old name. The install now takes the `camoucat` library 0.5.12 and its Firefox build `v159.0-beta.48` ([installing it](wiki/development/required-tools.md#installing-camoufox)). Your logins stay: the browser keeps its folder, `~/.wong-stack/camoufox/`.
- **The install needs Python 3.11 to 3.14.** The new library does not work on Python 3.10 or 3.15. With no Python in that range, the install stops with `BROWSE_NEEDS=python`.
- **The library's telemetry is off.** The new library can send counts of the sites that let it in or block it. The browser now runs it with `DO_NOT_TRACK=1`, so it sends nothing.
- **The install puts the build where the browser looks.** At its first start, the browser makes an empty `camoucat` cache folder, and the library then looks only there. The install now makes that folder before it gets the build, so the build is not missing after a start.
- **The live view finds the new browser.** The browser now runs as `camoucat-bin`, and its pop-ups, such as an add-on's, are `Camoucat` windows. The live view finds both the new and the old names, so a pop-up stays open during your turn. On a Mac, click *Camoucat* in the Dock to bring the window to the front.
- **The status names the first proxy.** When the first proxy carries the traffic, `browse.mjs status` prints `BROWSE_NETWORK=upstream (first proxy)`. Before, it printed `upstream`, the same as the backup with no first proxy ([check the live route](.agents/skills/browser/references/browser-proxy.md#check-the-live-route)).
- **The dependency update checks the new library.** It now reads the newest version from `camoucat` on PyPI, not from `camoufox`.

**Updating.** The next errand on your accounts asks once to install the new browser, then installs it. It needs Python 3.11 to 3.14. Your logins stay. The browser gets a new device identity for the new version, so some sites can ask you to confirm the device by an email or a code. All the WongStack projects on one computer share one browser: update them together, or a project on an older version asks to install the older browser again. When the new browser works, you can delete `~/.wong-stack/camoufox/venv/0.5.9/` and the older build in `~/.wong-stack/camoufox/cache/camoufox/` to free disk.

## 62.2.4 — Memory finds live-view facts on their own

- **The live view is a memory topic.** Facts about the live view, such as its Hand back button, its fit on a phone, or its tunnel, now lead to [the live view page](.agents/skills/hand-over/references/live-view.md) when a chat pulls them. Before, they sat only in the large browser topic.

**Updating.** Nothing to do by hand.

## 62.2.3 — Memory finds kept-check facts on their own

- **Kept checks are a memory topic.** Facts about kept checks, such as a replay that runs out of time or a journey that waits for gone text, now lead to [the kept checks page](wiki/development/kept-checks.md) when a chat pulls them, in the WongStack source repo. Before, they sat only in the large `/verify` topic.

**Updating.** Nothing to do by hand.

## 62.2.2 — Memory's Paseo topic leads to the Paseo settings page

- **The Paseo topic opens a wiki page.** When a chat pulls facts tagged `paseo`, memory now leads first to [required tools](wiki/development/required-tools.md#paseo), whose new Paseo section says what WongStack sets in Paseo, not only to the spec. Facts about opening a workspace through `workspace.mjs` now count as Paseo facts too.
- **The daily guide links the Paseo settings.** [The daily guide](wiki/development/daily.md#close-finished-chats) needs Paseo to close finished chats, and now links the page that says what WongStack sets there.
- **The change loop links the Paseo settings too.** [One task, one workspace](wiki/development/the-change-loop.md#one-task-one-workspace) now says a workspace opens only through `workspace.mjs`, and links why.

**Updating.** Nothing to do by hand.

## 62.2.1 — Memory finds skill-writing facts; the daily guide links review pages

- **Skill writing is a memory topic.** Facts tagged `skills`, such as the description limit and when a skill hides from the `/` menu, now lead to the page on adding a skill when a chat pulls them, in the WongStack source repo.
- **The daily guide links review pages.** A background schedule's chat makes a [review page](wiki/review-pages.md); [the daily guide](wiki/development/daily.md) now links it there.

**Updating.** Nothing to do by hand.

## 62.2.0 — Every reply-link page opens in your Inbox; Open and Artifacts

- **Every page a chat opens with a reply link opens in your Inbox.** A plan, a built preview, a page for other work, and a page a chat wrote itself, such as a form, all open there, titled by the page's own title. The page's buttons reach the same chat as before, and its file never changes. A page you write yourself reads its key as `window.REPLY_KEY` first ([reply link pages](wiki/development/reply-link-pages.md#the-page-bridge)).
- **A project with a company app never starts a tunnel for a reply link.** Signed out, or with the Inbox out of reach, the chat gives you the page's file and the sign-in link from `node scripts/company-api.mjs login`, and takes your answer in the chat. `reply-link.mjs open` says why with `REPLY_REASON=signed-out` or `inbox-down`. A project with no app opens its links at a tunnel, as before, and no longer lists them in an Inbox ([where no link opens](wiki/development/reply-links.md#where-no-link-opens)).
- **The Inbox's lists are *Open* and *Artifacts*.** *Needs you* is now *Open*, and with nothing there it says *Nothing open.* The Archive is now *Artifacts*: every closed page, newest first. Search finds a page, open or closed, and no page shows twice.
- **A build need can be *Optional*.** On a plan's page, an *Optional* item in *What the build needs* shows its form, and the build buttons never wait for it ([what the build needs](wiki/review-pages.md#what-the-build-needs)).
- **The reply-link guide is two pages.** [Reply links](wiki/development/reply-links.md) says how a link works for you; [reply link pages](wiki/development/reply-link-pages.md) says how to open one for a page you write.

**Updating.** Nothing to do by hand. The next reply link replaces the running reply-link helper.

## 62.1.0 — Send a file on a page, and put the review on the card

- **Ask a chat for a file.** Say *send me the file*, and the chat puts it on a page in your Inbox with `/page --file`. Tap the link it prints: the page opens and the file downloads. A page carries up to 5 files, 25 MB each, of any kind.
- **Get the file again.** Open the page from the Archive and tap **Download** at the top. A page opened from the Archive downloads nothing by itself.
- **Share the file with the team.** A teammate who opens the page's team link gets the files at once. A stopped link gives no file.
- **The review goes on the question card.** Some hosts hide the text above a question card, so a question now holds what you must read to answer, or a link to a page when it is long. In Claude Code, a check sends a question back one time when it leaves out a draft, a table, or a quote that the reply showed.

**Updating.** The update adds two tables to your app's database; the next publish applies them. Nothing to do by hand.

## 62.0.0 — WongStack is one stack

- **Every command is a normal folder.** `/plan`, `/memory`, `/daily`, `/schedule`, `/services`, the browser, and the others each sit in one folder in `.claude/skills/`. The build loop's shared files sit in `.claude/loop/`. The old `plugins` folder goes.
- **The code calls the code it needs.** The go-between files (`profile.mjs` and `slot.mjs`) go. A step that needs the chat's title, a preview, or the memory store calls that code straight.
- **One version.** WongStack's version is the only one. Each part's own version, README, setup guide, and second copy of its hooks go.
- **Nothing you use changes.** Each command does the same thing under the same name. Your memory, schedules, keys, and app stay as they are.
- **BREAKING:** a project that added one part alone, by its setup guide, can no longer update that part by itself. Links to the old setup guides on GitHub stop working.

**Updating.** The update moves your copy to the new folders and keeps your own files, such as Daily's team page and people pages. A file you changed in an old folder moves to its new folder first, then takes the update. Unfinished work on another branch can add a new file in an old folder: `.claude/skills/loop/`, or a `skills/` folder inside memory, Daily, the browser, or Access. Before you save that work again, move the file by hand to its new folder: `.claude/loop/`, or `.claude/skills/<command>/`.

## 61.13.0 — A short review page top, and more notes on one part

- **A review page opens with a short top.** It shows the name, *Review · 0 notes*, and the section links in one row, which scrolls sideways on a phone. The how-to hint moves into the empty *Your notes* section. On a phone, *Why* now starts about a third of the way down, not half way.
- **A part you noted before takes a new note.** A sent note stays on its part, marked *Sent*. *Note* or *+ Note* beside it opens an empty note, and *Send notes* sends only the new one. Tap the *Sent* pin to read the old note. A note not yet sent opens again to edit, so *Note* never starts a second one.

**Updating.** Nothing to do by hand. A review page made before the update keeps its old top until its chat builds it again.

## 61.12.0 — Make a page and share it with the team

- **Ask a chat for a page.** Say *make me an HTML page* or type `/page`, and the chat makes a chart, a small tool, or a report and puts it in your Inbox. A plain page asks for no answer: it has no bar, and it goes directly to the Archive, marked *Page*.
- **Share any page with the team.** An opened page has **Share with team**. Then **Copy link** gives a link that each person who can open the Inbox can open, read-only, with your email's name and the date of the last change. **Stop sharing** turns the link off for good.
- **A page can't leave its frame.** A page that loads a different address starts again; after three tries it stops and says so. Its links open in a new tab.

**Updating.** The update adds one table to your app's database; the next publish applies it. Nothing to do by hand.

## 61.11.1 — Daily tidy of the wiki pages

- **The development hub says where a schedule lives.** Its line for host schedules now says that with no app, a schedule is a Paseo schedule on this computer, as the host schedules page says.
- **Adding a module counts the build loop's commands right.** It has seven commands, not eight.
- **The Notion page says how search sorts.** Notion search sorts only by the last edit, so *the newest pages* are the pages edited most recently.

**Updating.** Nothing to do by hand.

## 61.11.0 — Each finished plan is kept as one file, so Paseo stops lagging

- **A finished plan is one file.** `openspec/changes/archive/<date>-<name>.md` holds every file the plan's folder held: the proposal, design, tasks, specs, review page, and pictures. Each comes back byte for byte. GitHub shows the plan as one page. Before, each plan kept a folder, plus one per spec, and a repo past 5,000 folders made every Paseo chat on it lag.
- **`/ship`'s save packs the plan into its commit.** The OpenSpec tool never reads the archive, so listing, checking, and archiving plans work as before.
- **Every step that reads finished plans reads the packed file.** Memory's `pull`, recall, and daily tidy, the review page builder, the other-work check, and `/save` find a finished plan as before. An old path to a file inside a plan, in a fact or a page, still finds that file.
- **An old review page still opens.** `build-review.mjs <name>` unpacks the plan to `.scratch/archive/<folder>/` and prints its page there. `archive.mjs unpack <name>` writes its files the same way; `--edit` turns it back into its folder, and the next save packs it again.
- **New commands.** `.claude/skills/loop/scripts/archive.mjs pack`, `unpack`, `migrate`, and `check`. The memory profile gets an `archive` slot, which reads finished plans through the loop.

**Updating.** The update plan gets one to-do: pack every finished plan in one go, with `node .claude/skills/loop/scripts/archive.mjs migrate`. It checks that each packed file gives back the same files before it removes a folder, and keeps any folder that does not. If your repo keeps its own changes to the memory profile (`.claude/memory/profile.mjs`), keep the new `archive` line, or memory finds no finished plan.

## 61.10.0 — Each chat gets its own company folder, and a save never gets stuck

- **Each chat has its own `knowledge/` folder.** It is a git worktree of the computer's shared copy, on the branch `chat/<workspace>`. One chat's unsaved edits are never in another chat's folder, so they can't stop another chat's save. Only `main` goes to the app; a chat's branch stays on the computer.
- **Open chats switch by themselves.** At the next chat start, the old `knowledge` link becomes the chat's own folder. Only the link is removed: the shared copy keeps every file and save. A save that names a page the chat edited through the link carries it over.
- **A save builds on the newest published version and never waits for the folder.** Then the folder moves forward, with its unsaved edits merged on top. Unsaved edits, here or in another chat, never stop a save.
- **A clash publishes everything else.** When another save changed the same lines first, the rest goes live, the page keeps the published text, and your version sits beside it as `<page>.mine.md`. The save prints `saved=` and one `conflict=` line per page, and exits 4.
- **Only a link problem the save adds stops it.** A broken link someone else already published no longer holds every save.
- **New commands.** `knowledge.mjs remove [--discard]` removes this folder; unsaved pages stop it unless `--discard`, and a save not sent yet keeps its branch. `knowledge.mjs folders [--send]` lists every folder's held saves and unsaved pages, and `--send` publishes the held saves.
- **`/close` removes the chat's folder.** It stops with exit 7 and names the pages while some are unsaved or clashing, and with exit 8 while another save runs. On discard, it drops them.
- **The daily tidy sends what chats left behind.** Before its first map, it sends every chat's held saves, and it merges an ended chat's clash. When its run ends, it removes its own folder, through the memory profile's new `tidy.cleanup` slot.

**Updating.** Nothing to do by hand. Each open chat gets its own folder at its next start. If your repo keeps its own changes to the memory profile (`.claude/memory/profile.mjs`) or the loop profile (`.claude/loop/profile.mjs`), keep the new `tidy.cleanup` line and the new close step from this version, or the daily tidy leaves its folder behind and `/close` leaves the chat's folder.

## 61.9.1 — A run can't end a repeating schedule by mistake

- **A run can't end a schedule that has no end.** Before, a run of a repeating schedule with no *Ends when* could finish with `--done` because its own work was done. That ended the whole schedule for good. Now the finish is refused: nothing is saved, the run keeps its place, and it finishes again without `--done`. The schedule keeps its next run.
- **A run sees `--done` only when its schedule has an end.** The last line of a run's first message offers `--done` only beside *Ends when*.
- **The run guide says it plainly.** `--done` is only for a schedule with an end, when that end is met. A run never ends its schedule another way.

**Updating.** Nothing to do by hand. A schedule that a run ended this way stays ended: save it again under a new key to bring it back.

## 61.9.0 — A plan shows each screen as HTML in the app's real look

- **A plan shows a screen as an HTML page in the app's real look.** The chat writes *Before*, today's screen, and each *After* state as pages, with the app's colors, fonts, corners, real words, and sample data. It runs no copy of the app. For this app, `look.mjs page` writes the page's stylesheet: the app's colors and parts, and the Tailwind classes the page names, made by the app's own Tailwind. A phone or desktop app's page copies its theme's colors and fonts by hand.
- **The plan no longer runs a copy of the app.** The step that made a copy, put it online, or drew it with the app's screen test is gone. The build makes each screen match the page you approved.
- **A plan can't show a screen as a sketch alone.** The review page stops on a card whose only screen is a sketch, and a "No real picture" line no longer lets it through. A sketch stays only for a part the phone or computer draws itself, such as the keyboard, beside the page. Its label says *Sketch*, and it shows real words: the gray `bar` and `skeleton` placeholders stop the build.

**Updating.** An open plan with a screen shown only as a sketch, or with a copy of the app for its pictures, needs its screens as pages: its next review-page build stops and says so. Your repo's own steps for drawing plan pictures with a screen test, such as a phone app's picture steps, are no longer read; keep them only for your own tests. A link to an old heading of `wiki/prototypes.md` needs the new heading.

## 61.8.0 — The key link takes longer keys and any file

- **A key can be up to 32 KB.** Before, the key link refused a key over 4,096 characters with *Couldn't save this one*. A signing certificate, a long key file, or a chain of certificates now fits. GitHub holds up to 48 KB a secret, so each saved key still fits there. A Worker secret still holds at most 5 KB, and `npm run secrets:push` fails on a longer one.
- **Any file goes through *or pick a file*.** A text file, such as a JSON key file, works as before. A file that is not text, such as a `.p12` certificate, is changed on the person's own device to base64: one line of plain letters and digits that decodes to the same bytes, as a build step reads it back with `base64 --decode`. The page shows the file's name and size, never its content. A file can be up to 24 KB.

**Updating.** Nothing to do by hand. The next key link you open takes the longer keys and files.

## 61.7.2 — Pop-ups and the toolbar fit a phone's live view

- **A pop-up shows whole on a phone.** In a live view on a phone, a pop-up that opens past the right edge of your view, such as 1Password's list or the browser's menu, moves left until it fits. You can tap it and type in it as before. A pop-up wider than your view starts at its left edge.
- **The whole toolbar shows on a phone.** The browser's window is a little wider than the page, so the view now shows the window's full width, the menu button included. The page looks a little smaller.
- **A laptop sees no change.** A wide view already shows the whole screen.

**Updating.** Nothing to do by hand.

## 61.7.1 — The Hand back button looks exactly like ✅

- **The browser's *Hand back* button is the ✅ emoji itself.** Each line says *tap ✅ at the top right*, and the button there is now the same drawing the browser uses for ✅ in a page: a light green square with round corners and a white check. Before, it was a dark green circle. It still counts the tabs that wait on you, and it is still grey when nothing waits.

**Updating.** Nothing to do by hand. The new button shows at the browser's next start.

## 61.7.0 — A green check you click when you're done

- **The browser's *Hand back* button is a green check.** It sits at the right end of the toolbar and still counts the tabs that wait on you. When nothing waits, it is grey and does nothing. The 🔔 stays on each tab that needs you: the bell means *this tab needs you*, and the check means *I'm done*.
- **Each line that gives you the browser names the check, in few words.** *Sign in to Netflix, then tap ✅ at the top right.* In the window on your own screen, it says *click*. The watch link keeps its own *Hand back* under the page.
- **uBlock Origin leaves the toolbar.** It still blocks ads on every page. Its button moves into the puzzle-piece menu at the right of the toolbar, once. If you pin it back, it stays. Add-ons you asked for, such as 1Password, stay on the toolbar.

**Updating.** Nothing to do by hand. The green check and the tidier toolbar show at the browser's next start.

## 61.6.0 — One command for screen work, a design guide, and a friendlier starter look

- **`/ui` opens all screen work.** Before the assistant designs, builds, or changes a screen, it loads `/ui`, which sends it to four sources in order: the [UX principles](wiki/ux-principles.md), the design guide, the ready-made parts, and web guidance at need. You can type `/ui` too.
- **A design guide holds the look every screen shares.** [The design guide](wiki/design-guide.md) is calm, roomy, and friendly, in your own colours: colour, type, space, shape and depth, pictures, words, and motion. It names no brand.
- **Your brand is one short list in one file.** The accent, the text on it, the focus ring, the font, the corner size, and three shadows sit in `app/src/index.css`. Change one and every screen, every ready-made part, the plan's review page, and the private pages follow ([set your brand](wiki/design-guide.md#set-your-brand)).
- **The starter app wears the look.** Main buttons are violet, corners are rounder, shadows are softer, and titles are larger. The font stays the device's own, and no screen gets a new layout.
- **The app's checks hold the look.** A check fails when text on your accent, your page, or your muted colour is under 4.5 to 1, in light or in dark. Four design rules stop a colour outside your set, a style written on one element, a class that makes no style, and a class the check can't read ([the check](wiki/design-guide.md#the-check)).
- **Web guidance comes from one fixed version.** The assistant asks `modern-web-guidance@1.0.0` for one guide at a time and copies none. Only a WongStack update moves the version. With no internet, the work goes on without it.

**Updating.** The update brings `/ui` and the design guide. The starter's new look is offered, not forced: an install with its own colours keeps them and adds only the new brand values, the font and the three shadows, beside them. Run the app's checks after the update. If a design rule or the readable-colour check flags your own screens, the update plan lists each one with its fix. Screens that can't meet a design rule yet turn it off for those files alone, in an `overrides` entry of `app/.oxlintrc.json`, with a `Check:` bullet; the rule stays on for every other file. Write a brand colour that is in `hsl()` as `oklch()` or hex, once.

## 61.5.0 — Each project runs its own background helper, and a run with no sign-in says so

- **Each project gets its own background helper.** It runs that project's own code and sign-in, and serves only that project's app, schedules and inbox taps. Another project's update can no longer stop your schedules with *needs your OK* ([the helper](wiki/stack/live-line.md#the-helper)).
- **Nothing to approve again.** Your OKs stay in one file for all projects, because each OK names its app. A project's helper takes over the runs that already started and its open inbox taps, so no run starts twice or too soon, and each tap arrives once.
- **The old shared helper stays for projects with no helper of their own.** A chat never points it at its own project's copy again; it only starts it when it stopped ([the old shared helper](wiki/stack/live-line.md#the-old-shared-helper)).
- **A run that can't see your sign-in says so.** When this computer isn't signed in to the app, the run shows *didn't start, this computer isn't signed in*, not *Needs your OK*, and the page asks for no OK ([the OK on each computer](wiki/stack/host-schedules.md#the-ok-on-each-computer)).

**Updating.** In each project on this computer that used the background helper, say yes to install the project's own helper: `node .claude/skills/reply-link/scripts/helper.mjs install`. It makes the helper start with the computer and moves the project off the shared one. Do it at a quiet minute, not on the hour or a 5-minute mark, so the shared helper claims no due run in between.

## 61.4.0 — Another chat's browser turn never stops your chat

- **Your chat's own tab always works.** While you have a turn in another chat's tab, this chat reads, clicks, types, and resizes in its own tab at once. Before, a click on a part of a page that takes no key waited for your turn to end, and every later step on that page was refused, for as long as a live view stayed open.
- **Your tab stays in front.** A step that must show its tab, such as a resize or the password manager's list, shows it for a moment; then the 🔔 tab you were on comes back. Another chat's `front` or `show` prints `BROWSE_FRONT=behind` and leaves your tab in front.
- **`wait-click` finishes at once.** A click never waits now. Against a browser that started before this update, `wait-click` stops after 3 minutes with a clear message, not after an hour.
- **A browser update starts by itself.** A running browser whose own scripts changed stops once no chat has a tab or a turn open in it. The next browser command starts the new code. A browser that a chat is using never stops.

**Updating.** Nothing to do by hand. The running browser takes the update by itself once no chat uses it.

## 61.3.0 — A bell on each tab that waits on you, and one Hand back in the browser

- **Each tab that waits on you shows 🔔 in its title.** When a sign-in, a payment, a robot check, or a stuck step needs you, its chat's tab gets the bell, in the browser window and in a live view. The site can change the title; the bell comes back.
- **One *Hand back* button sits at the top of the browser.** Its number counts the tabs that wait on you. One click ends every open turn, and each chat carries on. Saying *done* in a chat still ends only that chat's turn.
- **Two chats can wait on you at once in the window.** Before, a second chat's turn stopped with *the person is using the browser*. Now its tab gets a bell and waits behind yours, and it never takes the page by itself.
- **A live view lists each open turn's line, with no row of tabs.** You pick a 🔔 tab in the browser itself, and the view fits the tab you see. The live view's own *Hand back* is gone; the watch link keeps its *Take over* and *Hand back*.

**Updating.** Nothing to do by hand. The *Hand back* button shows after the browser's next start; until then, say *done* in each chat to end its turn.

## 61.2.0 — Build loop chat names start with an emoji

- **A chat's name starts with one emoji for its build step**, not a capital word and a colon: 🔍 explore, 📝 plan, 🔨 build, 🚀 publish, ✅ done. `PLAN: Fix the invoice total` is now `📝 Fix the invoice total`. The task words stay the same ([the change loop](wiki/development/the-change-loop.md#what-each-step-may-change)).
- **Other commands keep the chat's name.** Typing `/verify`, `/schedule` or another command outside the build steps no longer puts its name in front, such as `VERIFY:`.
- **Old names still read right.** A chat named the old way, such as `PLAN: Fix the invoice total`, gets its emoji at its next step, with the same task words.

**Updating.** Nothing to do by hand: open chats move to the emoji at their next step.

## 61.1.0 — The agent signs in with 1Password's icon and passkeys, and closes its boxes

- **The agent tries 1Password first at every sign-in.** When 1Password's list doesn't open by itself, the agent clicks the small 1Password icon in the email box. It reads only the names of the logins, asks you, and picks one only after your yes, as before.
- **A passkey saved in your 1Password works too.** The agent presses the site's passkey button, reads the passkey names in 1Password's box, and asks you: the passkey, the site, and the steps it will take once signed in. After your yes, it presses that box's sign-in once. A passkey on your own phone or computer stays yours.
- **The agent closes 1Password's boxes by itself.** When a box such as *Save login?* covers the page, the agent presses the box's own close button and goes on, with no ask and no live view. It never presses *Save*, *Update*, or *Never*, so nothing goes into your vault. A box with no close button still comes to you in a live view.
- **Every other click in 1Password stays blocked**, and the agent still never unlocks it.

**Updating.** Nothing to do by hand. The browser uses the new steps from its next start.

## 61.0.0 — Every chat runs WongStack's checks, with no plugins

- **Every chat runs each module's checks, trusted folder or not.** Memory's start digest, Daily's check-ins and stop check, and Access's start check now run from your project's own settings, the same place `/plan`'s checks run from. Before, they ran through a plugin, which loads only in a folder you trusted, so a new Paseo workspace stayed silent.
- **No module loads as a plugin.** The plugin files are gone. Each module keeps its version in a one-line `VERSION` file.
- **`/daily:schedule` is now `/schedule` everywhere**, also in a repo that added Daily alone. The browser's private-link and shop commands, and `/services`, load by their own names too.
- **A repo that added one module alone** follows that module's update guide. It adds the module's checks to the project's settings, links its commands, and removes the plugin files.
- **Codex has no WongStack plugin any more.** The project's `.codex/hooks.json` runs each module's checks once you trust the project.

**Updating.** `/wong-sync` removes the plugin files and adds each module's checks to your project's settings. It also deletes any setting that turns a WongStack plugin on or off, such as `daily@skills-dir`, and removes a check you added by hand that would now run twice; it keeps every other check of yours. At the end it runs `codex-plugin.mjs`, which takes WongStack's old plugins out of Codex on this computer. On another computer, the next Codex chat names the one command to run. From now on, type `/schedule`, not `/daily:schedule`.

## 60.0.0 — /schedule works in every chat again

- **`/schedule` loads in every chat again, as it did before 57.0.0.** Since 57.0.0 it was `/daily:schedule`, and Claude Code loaded it only in a folder you trusted. In a new Paseo workspace it was missing, so *make a schedule* could open Claude Code's own cloud schedules, not yours. Now each update gives the command its own place in your skills folder, beside `/plan` and `/ship`.
- **The browser's two private commands and the services helper load the same way**, by their bare names.
- **Only each command's main file moves.** Its scripts and guides stay in its module's folder, so nothing else changes.
- **Every guide and message in your project says `/schedule`**, so no page sends you to a command that is gone.
- **A command of your own with the same name stays.** The update plan names the clash and keeps yours. Your install record can give WongStack's command another name.
- **A repo that added Daily or the browser alone** keeps them in one folder, and keeps `/daily:schedule`.

**Updating.** `/wong-sync` moves the files. Nothing to do by hand. From now on, type `/schedule` to make a schedule, not `/daily:schedule`.

## 59.0.0 — Memory cleans itself each day, with no command to type

- **The command `/dream-memory` is gone.** The [daily tidy](wiki/development/wiki-dream.md) your first chat of the day starts now does the full job. You type nothing, and it asks you nothing.
- **The tidy chooses its own work from a map.** Plain code counts where memory is weak: new facts not yet read, facts with no topic, labels with no page, topics too big to read, facts that name a file that is gone, pages due a check, and questions that found no answer. The tidy works on the weakest place first. It has a goal and a short list of things it must never do, in place of fixed steps and counts ([the goal and the map](wiki/development/wiki-dream.md#the-goal-and-the-map)).
- **Memory counts how chats use it.** Each look-up adds one line to a file on your computer: the topic, the fact numbers, and the words only of a question that found nothing. A question that got only unrelated facts counts as one that found nothing. Lines last 30 days and never leave the computer. Ask *how is memory used?* to see them ([how use is counted](wiki/development/memory-search.md#how-use-is-counted)).
- **The tidy shows what got better.** The *Last tidy* line at the start of a chat lists each map number that changed, such as *facts with no topic 40 -> 12*. When the map could not be read after the tidy, the line says so ([how it shows its work](wiki/development/wiki-dream.md#how-it-shows-its-work)).
- **The tidy sees your company pages.** Its copy of the repo now links this computer's company knowledge, so a company page can be due a check, and a label with a company page counts as one with a page. The tidy saves a company page right after it edits it ([your pages and shipped pages](wiki/development/wiki-dream.md#your-pages-and-shipped-pages)).
- **A tidy has 60 minutes.** At the limit it publishes the parts it finished, and the rest is on the next day's map, with the questions it did not reach. Before, a tidy that reached its limit kept nothing ([the time limit](wiki/development/wiki-dream.md#the-time-limit)).
- **The tidy no longer lists specs or plans for you.** It reads them as evidence and changes none. It leaves alone what it may not fix, and looks again after 7 days.

**Updating.** Nothing to do by hand, with one exception: if you made a schedule that runs the old `/dream-memory` command, delete it. The daily tidy does that work now.

## 58.0.1 — Closing a chat works again

- **Closing a chat works again**, and so does opening a new workspace. Since 57.0.0 both stopped with an error, because the build loop still looked for the browser's and Daily's helpers in their old folders. Closing a chat also closes its live-view link again.

**Updating.** Nothing to do by hand.

## 58.0.0 — Search by words only, and the old schedule paths go

- **Memory search uses words only.** Meaning-based search (QMD) is gone, with its setup, status, and refresh commands. A search finds a page when your question shares words with the page ([recall facts and documents](wiki/development/document-retrieval.md)). Search needs no setup on any computer, and it keeps no index.
- **A search answer is shorter.** It is now version 2, and no longer says which search mode ran or how much the meaning search covered. A request for the `semantic` or `deep` mode stops and says that meaning-based search was removed; `keyword` and `auto` still work and change nothing.
- **Old schedules no longer move into the app by themselves.** A routine in a daily settings file, a timed job in your own daily list, and a `schedules/` file in the repo stay where they are and do not run. You ask the assistant to save each one as a schedule in the app ([existing schedules](wiki/stack/host-schedules.md#existing-schedules)). While a routine or a timed job is left, the daily journal says so once a day. A `schedules/` file gets no journal line.
- **The commands for the older Cloudflare runner are gone**: the ones that list, pause, move, and remove its jobs, and their page. The runner itself, its jobs, and its keys are not touched. `/daily:schedule move`, which moved one old schedule on request, goes too.
- **The list of retired names has no dead exceptions**, and its check now fails on one. Each retired name stays.

**Updating.** Search needs no step. Three things can need you:

- **Before the update, let any schedule move finish.** If the assistant still says that a routine or schedule waits to move to the app, open a chat and let it finish first, because this update removes the mover. After the update, ask the assistant to save any routine or schedule file that is left as a schedule.
- **If this install still has the older Cloudflare runner** (set up before version 40), pause its jobs and remove it before the update, because the commands that do this go. After the update, you remove its Worker, its AI Gateway, and its keys by hand in the Cloudflare dashboard.
- **A computer that ran the QMD setup can delete one folder**: `wongstack/documents` in your user data folder (on Linux, `~/.local/share/wongstack/documents`), about 1 GB. Nothing reads it now. The update does not delete it, because it is outside the repo.

## 57.2.0 — A waiting chat goes on with your command

- **A chat that waited in the middle of a command you typed goes on with it.** You type `/ship`, and the chat stops to wait for another chat's work, a merge, or your answer elsewhere. When that wait ends, Daily's note tells the chat to go on with your `/ship` from where it stopped. Before, the note gave only the news, and the chat waited for you to say *go on* ([your chats in line](wiki/development/chats-in-line.md)).
- **Your typed command is your yes for its own steps only.** The chat starts no new risky step of its own, such as a merge you never asked for: that still waits for you.
- **A wait outside a command you typed gets the news only**, as before.

## 57.1.2 — Each plugin's guide stands on its own

- **The build loop, memory, and Daily carry the rules they follow.** Before, their steps sent the assistant to WongStack's own guide pages, which a project with only the plugin does not have. Now the loop's shared rules are in [its own page](.agents/plugins/loop/references/rules.md), the plan's review page and prototype steps are in [the plan's](.agents/plugins/loop/skills/plan/references/review-page.md) [own pages](.agents/plugins/loop/skills/plan/references/prototypes.md), memory's [who sees what](.agents/plugins/memory/README.md#who-sees-what) and its [fact placing](.agents/plugins/memory/references/placing-facts.md) are in memory, and [your Daily settings](.agents/plugins/daily/README.md#your-settings), add-ons and own jobs are in Daily.
- **WongStack's guide points down to the plugin.** Each moved heading stays, with a short line and a link, so older links still open.
- **A WongStack-only page is linked by its full web address**, so it opens from any project. Links that only explained why are gone.
- **A check keeps it so**: the plugin test fails on a link that leaves the plugin's own folder by a short path ([adding a module](wiki/maintaining/adding-a-module.md#what-it-may-reach)).

**Updating.** Nothing to do by hand.

## 57.1.1 — A retired server part opens no Needs-you chat

- **When the server has retired a part your computer still uses, the daily no longer opens a *Needs you* chat.** It writes one line a day in its journal: your computer runs older code and updates itself. Before, two of these answers in a row opened a chat with steps that did not fit, such as *sign in*. A real fault still opens its chat as before.

**Updating.** Nothing to do by hand.

## 57.1.0 — Every question for you comes on a card

- **A chat that ends its turn on a typed question asks it again on a card, at once.** Before, only a typed list of choices came back as a card. Now any question for you does, such as *Close this chat?*: the chat gets one short message to ask it on a card, with a few short answers and its recommended one first. A question that needs no answer ends the turn with no new words. This works in Claude Code chats ([which tool carries it](.agents/plugins/loop/skills/explore/references/asking-the-user.md#which-tool-carries-it)).
- **Daily catches the rest when you ask *what's going on?*** A chat that still waits on a typed question, such as a Codex chat, gets one message to ask it again on a card, with the new `D reask`. That chat then waits in its own chat, so Daily leaves it out of its *which to close?* question ([close finished chats](wiki/development/daily.md#close-finished-chats)).
- **Daily never answers a close card.** Its check-ins and helpers leave *Close it* / *Keep it open* for you, even when *Close it* is recommended.
- **A new profile part, `askedInText`**, tells Daily whether a chat's last words ask you something. Without it, Daily asks no chat again.

**Updating.** Nothing to do by hand.

## 57.0.0 — The browser and Daily each come in one folder

- **The browser and Daily each install as one folder** in your skills folder: `.claude/skills/browser/` and `.claude/skills/daily/`. Their other commands sit inside it, in `skills/` ([adding a module](wiki/maintaining/adding-a-module.md)). Before, each one came in two or three folders.
- **`/schedule` is now `/daily:schedule`.** It does the same work. Its scripts are in `.claude/skills/daily/skills/schedule/scripts/`. In Claude Code, a typed `/schedule` now opens Claude Code's own cloud schedules, not yours. To make a schedule, type `/daily:schedule` or ask in plain words.
- **A module links no file in another module.** Each one asks you in one sentence, with your assistant's question tool or a short numbered list ([the browser](.agents/plugins/browser/README.md), [Daily](.agents/plugins/daily/README.md)).
- **Access no longer sets up memory.** Its setup has ten steps, not eleven, and changes no other tool's files ([Access](.agents/plugins/access/README.md)).
- **Each module's version is in its two `plugin.json` files.** The `module.json` files are gone.

**Updating.** `/wong-sync` moves the folders. Nothing to do by hand. If you type `/schedule` to make a schedule, type `/daily:schedule` from now on. A repo with only the browser or Daily copies the update message from that module's README on GitHub, because the old link to its update steps no longer opens.

## 56.0.0 — The build loop stands on its own

- **`/continue` is gone: type `/apply <name>` to pick up saved work**, or `/apply` alone to choose from a list. It switches to the change's branch first, and still shows work new to this computer and asks before it runs it ([pick up saved work](.agents/plugins/loop/skills/apply/references/pick-up.md)). The loop now has seven commands. `/save` stays.
- **`/close` keeps unfinished work and closes the workspace, and that is all.** It no longer reads the chat for lessons or edits the wiki. With memory installed, its [daily tidy](wiki/development/wiki-dream.md#the-daily-tidy) puts lasting lessons on the wiki, as it already did for chats closed another way.
- **No build command reads or writes memory**, so the loop works the same in a project without it. With memory installed, memory still brings what it knows at the start of each chat and when a message names a topic, and it records each chat when it ends.
- **A half-done errand is memory's to pick up.** Its start-of-chat note lists open errands; say *pick up the supplier email* and the assistant carries on.

**Updating.** `/continue` no longer exists: to pick up saved work, type `/apply` and the work's name. If the update leaves a `.claude/skills/continue` folder, delete it, so the old command stops showing in the command list.

## 55.3.1 — A chat's live-view link opens its own tab

- **Each chat's live-view link now opens that chat's tab.** When two chats need you at once, you open the second chat's link and its tab shows at once. Before, both chats sent the same link, and the view opened on the first chat's tab ([one live view, a tab for each chat](.agents/plugins/browser/hand-over/references/live-view.md#what-the-link-can-do)).
- **A link whose tab has ended opens the view as it is**, and a reload keeps the tab you chose. The inbox link still opens the tab shown now.

**Updating.** Nothing to do by hand.

## 55.3.0 — The agent signs in with your unlocked 1Password, after your yes

- **1Password comes with the agent's browser.** A new browser adds it, and an older one gets it once, at its next start, by the same checks as an add you ask for. It is not added when you removed it, said no to a password manager before, or when the agent already added another one. A failed download never stops a start; a start a day later tries again ([your password manager](.agents/plugins/browser/browser/references/password-manager.md)).
- **The agent signs in with a login from your unlocked 1Password, after your yes.** At a login page it reads only the names of the logins 1Password offers there, and asks you every time: the login, the site, and the steps it will take once signed in. On your yes it picks that one login, does only those steps, and names them at the end. It never unlocks 1Password and never reads a password. Locked, or no login for the site: you sign in yourself, as before ([use it at a sign-in](.agents/plugins/browser/browser/references/password-manager.md#use-it-at-a-sign-in)).
- **New advice: set your password manager to lock after 8 hours**, so one unlock lasts the workday. The old advice, a separate vault and a 5-minute lock, ends.
- **New commands:** `browse.mjs addon logins` and `addon pick <n>`. Every other step aimed at an add-on is still refused, and so is a key that could pick from 1Password's open list.

**Updating.** Nothing to do by hand. The browser adds 1Password at its next start. Sign in to it once, in the browser the agent sends you, and set its auto-lock to 8 hours. If you don't want it, ask the agent to *remove my password manager*: it stays removed.

## 55.2.1 — The password manager's page fits a phone in a live view

- **On a phone, the password manager's own page narrows to the phone's width**, as a site's page does. The whole sign-in form shows, its right side included ([password manager](.agents/plugins/browser/browser/references/password-manager.md)). Before, the page stayed as wide as the computer's screen, and the view showed only a narrow strip at its left.
- **A laptop sees no change**, and the site gets its own size back when you leave that page or the view ends.

**Updating.** Nothing to do by hand.

## 55.2.0 — One live view, a tab for each chat

- **Several chats share one live view link.** When a second chat needs you while a view is open, its step joins that view as a tab in a row above the page, and the chat sends you the same link. Before, its view could not open until the first one closed ([one live view, a tab for each chat](.agents/plugins/browser/hand-over/references/live-view.md#what-the-link-can-do)).
- **A new tab waits for your tap.** It shows a dot and never takes the page from you while you type. You tap a tab to show its page.
- ***Hand back* ends only the tab you see.** Only its chat is told, and it carries on. The oldest tab left then shows. The link closes after the last tab.
- **Each tab keeps its own 8-hour limit**, from when its chat joins. A chat's `close` ends only its own tab.
- **A browser in a window, and the watch link, work as before.**

**Updating.** Nothing to do by hand.

## 55.1.1 — A note on checking the inbox on a preview

- **Clear the browser's cookies before you check the inbox on a preview as yourself.** A browser that opened the preview as the checker keeps that sign-in, and the inbox refuses it ([an app that serves only the signed-in person](wiki/stack/cloudflare-access.md#setup)).

**Updating.** Nothing to do by hand.

## 55.1.0 — Memory shows the files behind each fact

- **A memory answer ends with a short list of files.** After its facts and passages, `recall` lists up to eight files and docs those facts are about, each with the facts that led to it, so the AI opens the right place first ([files behind the facts](wiki/development/document-retrieval.md#files-behind-the-facts)). The list says it is a place to start, not a full list.
- **The files come from the past change behind each fact**, read fresh from the repo's history, plus any path a fact names and, for a fact with neither, its topic's docs. A file that moved shows at its new place.
- **A look at one fact or one past change lists its files too**: `memory.mjs pull #<id>` and `pull <change>`.

**Updating.** Nothing to do by hand.

## 55.0.0 — Daily becomes a module any project can add

- **Daily is now one module, the same for any repo.** It lives in [`.agents/plugins/daily/`](.agents/plugins/daily/daily/README.md), in two folders, `daily` and `schedule`, and brings its own hooks. A project without WongStack adds Daily alone with one pasted message ([the module](wiki/development/daily.md#the-module)).
- **A repo fills Daily's parts in one profile**, `.agents/daily/profile.mjs`: where schedules live, who you are, the chat names, and more ([the profile](wiki/development/daily.md#the-profile)). A part that fails counts as empty and writes one journal line a day.
- **Daily works with no company app.** Schedules then go to Paseo on this computer, and the line-up runs from Daily's worker. A Paseo schedule runs with full permissions, as the app's schedules do, unless it names its own. With no Paseo either, `/schedule` is off, says what it needs, and gives the line to add to the computer's own timer to run a script ([with no app](wiki/stack/host-schedules.md#with-no-app)).
- **The Inbox opens on the plans waiting for you**, one row per review page, newest first. It keeps no list of your chats ([your chat list](wiki/development/daily.md#your-chat-list)).
- **Removed:** *remind me* as its own feature, and the *tell* and *watch* asks. Ask *remind me* in any chat, and `/schedule` saves a one-time schedule. A `chats` entry in Daily's `sources` setting does nothing now.

**Updating.** Daily moves into its own folders and keeps every schedule, OK and setting. The update also adds Daily to Codex on this computer, so its check-ins run there. On each other computer you use Codex on, the next chat names one command to run; until you run it, Daily's check-ins do not run in Codex there. The Inbox now opens on the plans waiting for you. To get a reminder, ask *remind me* in a chat: it becomes a one-time schedule through `/schedule`. The *tell* and *watch* asks are gone. The app deletes its saved list of your chats when it deploys.

## 54.0.1 — Two notes on the company sign-in and preview walks

- **The company sign-in link works for about two minutes.** Start it when the person can open it at once ([connect and call](wiki/stack/company-api.md#connect-and-call)).
- **A preview walk can't show a refusal.** The checker and the owner open every app there, so the code tests show it ([the checker on a preview](wiki/stack/preview-access.md#the-checker-on-a-preview)).

**Updating.** Nothing to do by hand.

## 54.0.0 — Access is a module any app can add

- **Access is now one module, the same for any app.** It lives in [`.agents/plugins/access/`](.agents/plugins/access/README.md), and your project gets it at `.claude/skills/access/`. Your app gives it one object, its slots: who is signed in, where people are stored, and who the owner is. An app with no WongStack adds Access by one message pasted into a chat; [its setup guide](.agents/plugins/access/references/setup.md) connects the app's sign-in and database. The Access page, people, roles, apps and key levels stay the same ([employee access](wiki/stack/employee-access.md)).
- **Services come with it.** The services list, direct calls, keys sent sealed, tools added from a chat, and the services skill are now in the same folder. `company-api.mjs services`, `api`, `record`, `key` and `tool` work as before ([the services list](wiki/stack/service-catalogue.md)).
- **`/access` reads and changes people from a chat.** It says who has what, and adds, changes or removes a person after you say yes.
- **The app no longer uses MCP servers.** A tool that has only an MCP server shows *not connected yet* ([connect your tools](wiki/stack/connect-your-tools.md#work-out-how-to-add-a-new-tool)).
- **Memory works without Access, and Access without memory.** The app helper loads each one only when it is there.

**Updating.** Nothing to do by hand for most projects: no database change, and every person keeps what they have. If you added a tool through its MCP server, it stops working, and the change record names it once: add the tool again through its API, or ask its maker for one. If one of your own pages or skills links `.agents/skills/services/SKILL.md`, the update's link check names it: the skill is now `.claude/skills/access/skills/services/SKILL.md`. The service-records check moves too: `scripts/check-service-definitions.mjs` is now `.claude/skills/access/scripts/check-definitions.mjs`, and the app's `npm test` runs it there. If one of your own scripts runs the old file, point it at the new one.

## 53.3.0 — The browser is a module any project can add

- **The browser, private links, and shopping are one module** that any project can add with one pasted message, in any AI tool ([the browser module](.agents/plugins/browser/browser/README.md)). Your project still gets the same three skills, `browser`, `hand-over`, and `shop`, as real folders at `.agents/skills/`.
- **Their guides moved into the module.** Browsing, login codes, your password manager, the browser window, proxies, the live view, saved details, and shopping are now in each skill's `references/` folder. [The key link](.agents/plugins/browser/hand-over/references/key-link.md) has its own page; the secrets page links it.
- **Your project's own parts sit in one profile**, `.agents/browser/profile.mjs`: the app's look on private pages, waking the chat, the inbox, which file takes each key, and sending a key to the app. A project with no profile gets a plain look, and every key goes to its git-ignored `.env`.
- **Reply links and the live line's helper moved to a hidden `reply-link` skill.** The helper finds its new place at the next chat start.

**Updating.** One step, done in the update's plan. Your project's own list of development guides, `wiki/development/README.md`, still links the eight browser guides at their old place, and the update removes those pages. Point each of those links at the guide's new place:

- `browsing.md`, `login-codes.md`, `browser-window.md`, `browser-proxy.md`, and `password-manager.md` → `../../.agents/skills/browser/references/`
- `live-view.md` and `saved-details.md` → `../../.agents/skills/hand-over/references/`
- `shopping.md` → `../../.agents/skills/shop/references/`

Do the same in any other page of your own that links one of these guides. Everything else changes by itself.

## 53.2.1 — Two small notes on new chats and shipped plans

- **Opening a new chat for another part names the right folder.** The scratch command prints JSON; the brief goes in its `path` ([open each workspace](.agents/plugins/loop/skills/plan/references/new-workspace.md#open-each-workspace)).
- **A shipped plan's link is its saved file, on purpose** ([review pages](wiki/review-pages.md#the-frame)). A live page would wait for an answer again.

**Updating.** Nothing to do by hand.

## 53.2.0 — Another chat's click goes on behind your turn

- **A chat's click no longer stops during your turn.** While you use the browser in one chat's tab, another chat clicks a button, a link, or a tick box in its own tab by its key, as you would press Tab and Enter. The page acts as on a mouse click, and your tab stays in front. Before, the click waited 20 seconds, then gave up with *the person is using the browser* ([your turn keeps its tab in front](wiki/development/browser-window.md#a-tab-for-each-chat)).
- **A part of a page that reacts only to a mouse waits for your turn to end.** The chat hears at once that its click waits. The click then runs by itself when you hand back or say *done*, and the chat hears that it ran. Until then, that chat takes no other step on its page, so nothing happens out of order.
- **With no turn open, a click works as before.**

**Updating.** Nothing to do by hand. A browser that is running keeps the old behavior until it next starts.

## 53.1.0 — The build loop is a module any project can add

- **Any project can add the build loop with one pasted message.** The eight commands, `/explore`, `/plan`, `/apply`, `/save`, `/ship`, `/verify`, `/continue`, and `/close`, are now one module in [`.agents/plugins/loop/`](.agents/plugins/loop/README.md). Its [setup guide](.agents/plugins/loop/references/setup.md) copies them in, installs OpenSpec after a yes, finds the project's test command, and builds a sample plan page. Each command keeps its name.
- **It works alone, and does more where the project has more.** Each part that differs by project comes through one part of a profile file, `.agents/loop/profile.mjs`. A missing part turns off only its own feature: a review page then opens as a file, and you reply in the chat.
- **A project with no GitHub still saves and publishes.** `/save` commits on the change's branch and pushes nothing. `/ship` merges into the main branch on this computer after the tests pass, and asks before any push.
- **WongStack works as before.** Its own parts of the loop moved to `.claude/loop/`: chat names, the check for other work, company git, Artifacts, Cloudflare previews, and the staging walk. [WongStack's profile](.agents/loop/profile.mjs) connects each one to the loop.

**Updating.** Nothing to do by hand for most projects: the eight commands stay at `.claude/skills/<name>/`, and the update moves WongStack's own scripts. If one of your project's own skills, hooks, or scripts runs a file that moved, change its path: `.claude/skills/explore/scripts/step-title.mjs` is now `.claude/loop/step-title.mjs`, the Artifacts and company-git scripts are in `.claude/loop/routes/`, and the staging scripts are in `.claude/loop/staging/`.

## 53.0.0 — Memory links its topics and tidies itself each day

- **One daily tidy, started by your first chat of the day.** It runs in the background, and the chat never waits. It saves what your chats learned, merges facts that say the same thing, puts lasting facts on their topic's page, links topics that connect, and checks three old pages and one spec. It uses your own AI plan. Its own work stops after 30 minutes, and the wait for the project's checks can add up to an hour. With two computers, only one tidies each day ([the daily tidy](wiki/development/wiki-dream.md#the-daily-tidy)).
- **You control it from any chat**: *when did memory last tidy*, *stop the daily memory tidy* (on that computer), *start it again*, and *tidy memory now*.
- **The *Wiki tidy* schedule ends.** The daily tidy does its work, so the first chat after the update ends it in your *Schedules* list, also if you changed or paused it. This can't be undone.
- **One pull reads any point in memory.** `memory.mjs pull <name>` takes a topic, a file path, a change, or a fact number, and names each thing it connects to: the page, related topics, changes, open questions, preferences, and decisions. `memory.mjs related <topic>` lists the topics that share facts ([pull a thread](wiki/development/memory-search.md#pull-a-thread)). `areas` and `show` still work.
- **A memory helper reads for a task that spans topics**, and gives the chat a brief of about 300 words, each line with its source ([the memory helper](wiki/development/memory-search.md#the-memory-helper)).
- **A shorter chat start.** It shows threads, not facts: the last tidy, your open questions, the topics that changed lately, your page, and only the preferences you stated since the last tidy.
- **A fact gets every topic it touches**, so topics that share facts find each other.
- **Removed:** the experimental `extract` and `extract-task` commands, and `memory.mjs due`.

**Updating.** Nothing to do by hand for most projects. The first chat after the update ends the *Wiki tidy* schedule by itself, and the first chat of the next day starts the first daily tidy. To turn the daily tidy off on a computer, ask a chat there to *stop the daily memory tidy*. The app's memory store gets one database change: an admin runs `memory.mjs migrate` after the app deploys; until then, memory works as before and starts no daily tidy. If one of your project's own skills runs `memory.mjs extract`, `extract-task` or `due`, change it to `memory.mjs pull <name>`, or to the memory helper's steps in `.claude/skills/memory/references/recall-helper.md`.

## 52.0.1 — Two notes from the memory plugin release

- **A plan keeps checks that run after the deploy out of its task list**, because `/ship` archives a plan only when every task is ticked. The design names the check, and `/ship` runs it after the merge.
- **The memory page says Codex asks once to trust the plugin's hooks.** Until you say yes in an open Codex chat, a headless `codex exec` test shows no memory digest.

## 52.0.0 — Memory becomes a plugin, and learns your topics

- **Memory is now one plugin, the same for any repo.** It lives in [`.agents/plugins/memory/`](.agents/plugins/memory/README.md) and brings its own hooks, so your settings name no memory hook. Your project gets it as a real folder at `.agents/skills/memory/`, where memory already is, and Claude Code loads it from there with no install step. A project without WongStack adds memory alone, and later updates it, by one message pasted into a chat; [its setup guide](.agents/plugins/memory/references/setup.md) builds or connects a store ([two installs](wiki/development/memory.md#two-installs)).
- **The plugin asks the store only by name.** It sends twelve named requests, never a database query. The app's memory route is now `/_memory/v2/`, and the server decides what each person may see, by the same rules as before ([who sees what](wiki/development/memory.md#who-sees-what)).
- **WongStack's own parts moved to `.agents/memory/`**: [the profile](wiki/development/memory.md#the-profile), the database code, the sign-in, and the code areas. `knowledge.mjs` is now `node .claude/memory/knowledge.mjs`, and `operations.mjs` is now `node .claude/memory/operations.mjs`.
- **Your company pages are topics.** The start-of-chat digest lists them with a one-line summary each. A message that names one gets its summary, and `memory.mjs areas <topic>` pulls its page and facts ([topics](wiki/development/memory.md#topics)). The tidy puts each topic's lasting facts on its page, so open each page with one true sentence about it.
- **Memory saves each chat by itself.** When a chat ends, memory keeps its transcript and records what it set out to do, what got done, and what is left. `/save` and `/close` no longer save facts; `/close` reads the chat itself for the wiki.
- **The tidy is now `/memory:dream-memory`.**

**Updating.** Nothing to do by hand. The update moves memory into a plugin and keeps every fact, with no database change. It also installs the plugin into Codex on this computer. On each other computer you use Codex on, the next chat names one command to run. Until production has the update, a chat shows its last saved digest and keeps new facts on the computer; they are sent after the update. A link in your own pages to an old memory path, such as `.agents/skills/memory/references/areas.json` or `.agents/skills/dream-memory/`, now goes to its new place: the update's link check names each one.

## 51.11.0 — A plan for a phone app shows the real app

- **A plan for a phone or desktop app shows real pictures, not a gray sketch.** The plan draws the app with the app's own screen test, in the throwaway copy, with sample data: *Before* from the copy as it is today, *After* from the same copy with the plan's edits ([prototypes](wiki/prototypes.md#an-app-the-preview-cant-serve)).
- **Each repo writes down its own way once.** The first plan that needs such pictures works out the steps and writes them on the repo's own page for that app, so the next plan only follows them.
- **A sketch stays only for what no test can draw**, such as the phone's own menus, keyboard, share sheet, or permission questions. The plan still shows the real *Before*, and one line names the part only the phone draws.
- **How a plan makes its pictures moved to its own page**, [prototypes](wiki/prototypes.md). [Review pages](wiki/review-pages.md#the-prototype) keeps a short summary under the same heading, so your links to it still work.

**Updating.** Nothing to do now. If your repo has a phone or desktop app, the next plan that changes one of its screens writes a page with the steps to draw it, and later plans use that page.

## 51.10.0 — A scheduled chat starts with your instructions

- **The chat's first message is the instructions you approved, word for word**, then a short footer: what it may do, when it ends, the progress so far, and the one command to run when it stops. Instructions that start with a skill, such as `/news`, run that skill. Your computer still opens the chat only when the text is the version you approved there ([how a run works](wiki/stack/host-schedules.md#how-a-run-works)).
- **A schedule that is already running opens no second chat.** The run shows *didn't start, it's already running*.
- **A run ends with one command, `schedule.mjs finish`.** It saves progress, ends a met goal, and gives the claim back. `schedule.mjs start`, `progress` and `release` are gone.

**Updating.** Nothing to do. A scheduled chat that is already open keeps its old first message and still runs the old `schedule.mjs start`, which is gone: close it, and the next run starts the new way.

## 51.9.0 — Scheduled chats open in their own named workspace

- **A chat that a schedule starts opens in its own workspace, named after the schedule.** The Paseo sidebar shows *Standup*, not *main*. In a git project the workspace is its own copy of the project from the latest default branch, so the chat never works on the main copy ([host schedules](wiki/stack/host-schedules.md)).
- **A folder that is not a git project opens in place, still named.**
- **A fetch or rename problem never stops the run.** It starts from the last fetched copy, or keeps Paseo's name, and [the helper's log](wiki/stack/live-line.md#the-log) says why. A fetch that hangs stops after 60 seconds.

**Updating.** Nothing to do. Workspaces that earlier scheduled chats left as *main* keep that name: rename one in Paseo if you want.

## 51.8.0 — Questions in the chat, the review page for the final OK

- **Every question comes to you in the chat, as a question card**: picks, typed answers, dates, and a choice between pictures. The chat asks them all before it makes the review page, and asks a new one that your notes open the same way ([choices go in the chat](.agents/skills/explore/references/asking-the-user.md#choices-go-in-the-chat)).
- **A review page only shows the result for you to approve.** You read it, tap *OK*, and add notes if you want. A `form` fence in a card now stops the page's build and says to ask it in the chat ([review pages](wiki/review-pages.md)).
- **Files stay on the page, in *What the build needs*.** A need's `form` fence takes only `file:` lines, and *Build it* still waits until each file is sent ([files](wiki/review-pages.md#files)).
- **A live card is a sample to try, and sends nothing.** A sample that calls `review.answer` still runs; the call does nothing ([the live card](wiki/review-pages.md#the-live-card)).
- **A page of other work, opened as a file, ends on** *Look it over, then say OK or paste your notes here.*

**Updating.** A page with a question in a card stops on its next build: ask the question in the chat, take it out of the plan, and build again.

## 51.7.3 — The plan's link is one tap, with a pointing hand

- **The whole link line opens the page.** A plan, preview, or review link now prints as *👉 Tap here to see the plan*, one link, not *Click here to see the plan:* followed by a small *review.html* link ([print the plan's link](.agents/skills/explore/references/asking-the-user.md#print-the-plans-link)).
- **A question that leaves out the link is still sent back.** The check reads the new line.

**Updating.** Nothing to do.

## 51.7.2 — Every review card has the same width

- **On a computer, every part of a review page has the same width.** The title, *Why*, every card, *What the build needs*, *Decisions*, and your notes use the wide width of a card with pictures. They start at one left edge and stop at one right edge, so the edge no longer jumps as you scroll ([the frame](wiki/review-pages.md#the-frame)).
- **A card with only words is as wide as a card with pictures**, and a page with no pictures is wide too.
- **The bar at the bottom lines up with the same edges.**
- **On a phone, and on a screen narrower than 900 px, nothing changes.**

**Updating.** Nothing to do. Rebuild an open plan's page to see it.

## 51.7.1 — The UX guide matches the new review cards

- **The UX guide no longer names tabs on a build's preview page.** *Live now* and *Preview* sit side by side, and a spot note is placed full screen ([UX principles](wiki/ux-principles.md#principles)).
- **New principle: *Close* stands alone.** In a full-screen view or a pop-up, the other controls sit away from *Close*.

## 51.7.0 — Simpler review cards: the words set the picture's height

- **A card shows all its pictures side by side, with no tabs.** On a computer, the pictures are as tall as the card's words: at least 420 px and at most the window. Each one shrinks whole to fit. A page or a live card shows its top, with a fade when there is more. All the words show, with no *More* ([the card view](wiki/review-pages.md#the-card-view)).
- **A click opens a picture full screen.** The labels sit on top, and *Close* sits alone at the right. Tap a label, swipe, or use the arrow keys to see the next. *Phone* / *Computer*, for a page or a live card only, and *Try it* move to a bar at the bottom. A tap on the background no longer closes it.
- **On a phone, a card shows its words, then a row of small pictures.** A tap opens one full screen. Long words fold, with *More* at the end of the words.
- **A card has *OK* and *Note*.** *Change* and the *+ Note* in the card's words go, because both opened the same note ([OK and Note](wiki/review-pages.md#ok-and-note)).
- **A spot note works on every picture, drawing, ad, and page**, placed full screen. Its pin shows on the card's picture too. An older spot note can show as possibly moved.
- **A live card is one of the pictures**, such as ```` ```live After ````, and opens full screen to use. The *Before and after*, *All*, and *Full screen* buttons go.
- **The red line *Review script error: ResizeObserver loop…* goes away.** It was a harmless browser notice.

**Updating.** Nothing to do. Rebuild an open plan's page to see it.

## 51.6.1 — A browser check uses its own profile

- **A check run with `agent-browser` uses a profile of its own.** The shared one stops Chrome when another chat holds it ([browsing](wiki/development/browsing.md#saved-browser-logins)).

## 51.6.0 — Review pages show the real screen first, in tabs

- **A card shows the picture first.** On a computer, the picture is big on the right and the short words sit on the left. On a phone, the picture comes first. Tabs above the picture switch between *Before*, *After*, and each state; *Before and after* puts two side by side. The *After* picture shows first. Long words fold behind *More* ([the card view](wiki/review-pages.md#the-card-view)).
- **A whole page, such as an email, gets its own card.** A `page` fence shows each version in a tab, and *All* shows them side by side, at phone or computer width. The page runs none of its own script, and its links look real but go nowhere. A tap on the page places a note that names the version ([the page card](wiki/review-pages.md#the-page-card)).
- **Each ad gets a tab**, and *All* shows them side by side.
- **A question can ask you to pick a picture**: `pictures: Top picture | a.png, b.png` in a `form` fence ([questions and files](wiki/review-pages.md#files)).
- **More plans show real screens.** A plan's prototype uses sample data for what the copy can't reach. When the copy can't go to the preview address, `prototype.mjs serve` runs it on this computer for the pictures. A gray sketch with no real picture now warns, unless the plan says why ([the prototype](wiki/review-pages.md#the-prototype)).
- **A finished build's page uses the same tabs**: *Approved* and *Built*, or *Live now* and *Preview*.

**Updating.** Nothing to do. Rebuild an open plan's page to see the new layout.

## 51.5.0 — Chats close only when you say yes

- **A finished chat asks before it closes.** In Paseo, when a chat's work is done, it asks *Close this chat?*, with *Close it*, *Keep it open*, and an offer to make it a routine or an app when the task will come back. It closes only when you pick *Close it*. It never asks at a plan's review, during a build, or on a problem ([one task, one workspace](wiki/development/the-change-loop.md#one-task-one-workspace)).
- **The tidy-up stops closing chats.** The background tidy-up at a chat's start no longer closes chats left alone for 3 days. It still deletes old temporary and scratch files, and stops servers left running from a closed chat's folder. Close a chat with *Close chat* in the Inbox, or ask *what's going on?* ([close finished chats](wiki/development/daily.md#close-finished-chats)).
- **A schedule's chat shows in the Inbox only when it needs you.** While a schedule's chat works, the Inbox does not show it. When it stops and stays open, such as a run that failed, it shows under *Working*, marked *From a schedule*, about 2 minutes later. A run that closes itself never shows ([your chat list](wiki/development/daily.md#your-chat-list)).

**Updating.** Nothing to do.

## 51.4.0 — A question that needs you to open a link shows the link

- **The link is also inside the question.** When a chat asks you to open, read, or do something at a link, such as *review the plan* or *sign in on this page*, the question itself now shows the full link. The link also stays on its own line above the question, so you can click it there. The answer buttons still only name the link, such as *Review the plan* ([end every reply with the next step](.agents/skills/explore/references/asking-the-user.md#end-every-reply-with-the-next-step)).
- **A check catches a question with no link.** In Claude Code, just before a question goes out, a check looks at the reply. If the reply showed a link, or the plan or preview builder printed one, and the question leaves it out, the check sends the question back once. The chat then asks again with the link. You may see a short hook notice when this happens. Codex follows the written rule, with no check.

**Updating.** Nothing to do. If the install's own `.claude/settings.json` was changed, keep the new `PreToolUse` entry for `AskUserQuestion`.

## 51.3.1 — Default schedules setup says when it fails and tries again

- **A failed setup of the default schedules tries again the same day.** A chat start sets up *Keep my chats in line* and *Wiki tidy* in the background. Before, it marked the day done before it tried, so a try that failed left you with no defaults until the next day. Now the day counts as done only after a try works. A chat start about an hour after a failed try tries again ([default schedules](wiki/stack/host-schedules.md#default-schedules)).
- **The journal says why.** A failure writes one line in [the journal](wiki/development/daily.md#the-journal) with its reason, such as *wiki-tidy: invalid*, so *what's going on?* tells you. The same reason writes one line a day, not one for each try. A try that stops with no word is journaled at the next chat start as *the last try stopped with no result*.
- **Stop check-ins and start check-ins still answer** when the setup can not start.

**Updating.** Nothing to do. The next chat start tries the setup again if the last one failed.

## 51.3.0 — The line-up keeps every chat in line, in Paseo or not

- **Your chats stay in line in any app.** The *Keep my chats in line* schedule now sees every Claude Code and Codex chat open in the project: in Paseo, in a plain terminal, or in another app. Before, it saw only chats in Paseo, so a terminal chat could build what another chat had already dropped ([your chats in line](wiki/development/chats-in-line.md)).
- **Two ways to get a note to a chat.** A chat in Paseo, Claude Code or Codex, gets it through Paseo, as before. Any other chat gets it at its next stop, or with your next message. A note Paseo fails to send waits the same way, so no note is lost.
- **Each chat tells the daily it is open.** Its own hooks write a small status card at its start, each message and each stop, so the line-up finds chats outside Paseo too.
- **The same limits hold.** Each note starts *From the daily:*, writes one journal line, and counts toward the five actions in a row. An agent's words never count as your answer. *Tell flashy-crab: yes, merge* still needs Paseo, so your words arrive as your own message.

**Updating.** Nothing to do.

## 51.2.0 — A chat that asks you in plain text asks again with tap answers

- **A typed question comes back as tap answers.** While you are away, a chat that stops on a question it typed as plain text, such as *Should I keep the old page or remove it?*, is sent back once. It then asks with 2 to 4 short answers, its recommended answer first, and waits for your tap. You can also type your own answer ([check-ins](wiki/development/daily.md#check-ins)).
- **The check-in answers a small question itself.** A small, safe decision or an obvious question, such as *should I run the tests?*, gets the plain best answer, even when the chat recommended none, and the chat goes on. A risky question, such as *send this email?*, always waits for your tap.
- **Some stops stay as they are.** A finished plan, a sign-in, key or payment step, and a question that already has answer buttons wait for you as before. A chat that stops again with no buttons after the one send-back waits for you, so no chat goes around in a loop. The send-back counts toward the five check-ins in a row.

## 51.1.1 — A shipped plan leaves Needs you

- **Shipping a change closes its plan in the Inbox.** Once the change is live, its plan moves from *Needs you* to the Archive, whichever chat, folder or computer made it. If the Inbox does not answer, the ship report says so in one line, and the ship goes on ([in your inbox first](wiki/development/reply-links.md#in-your-inbox-first)).
- **A closed chat's plan still closes.** When the chat's folder is gone, the computer closes its page through another folder that uses the same app.
- **Asking for a shipped plan's link opens nothing new.** You get the saved page, not a new one under *Needs you* with build buttons.

**Updating.** Nothing to do.

## 51.1.0 — The browser comes back only when you tap Hand back

- **Your turn ends only when you tap *Hand back*.** The agent no longer takes its browser back when the page looks finished, such as a signed-in page or a receipt. The live view stays open through every page until you tap *Hand back*, say *done* in the chat, or the time limit passes. This applies to a sign-in, a payment, a backup code, a robot check, a stuck step, and a view you ask for ([live view](wiki/development/live-view.md#when-it-opens)).
- **The same in the browser window on your own computer.** Your turn there ends when you say *done* in the chat, not when the page changes ([your turn in the window](wiki/development/browser-window.md#your-turn-in-the-window)).
- **The same when you connect your tools.** The sign-in turn on the watch link says *Sign in to Notion, then tap Hand back.*, and ends on that tap, or on *done* for the window ([watch link](wiki/development/watch-link.md)).
- **After a payment, you tap *Hand back* too.** The agent still checks the payment from the page after you hand back. A key link still closes when you save.

**Updating.** If one of the install's own skills or pages runs `hand-over.mjs` with `--until`, `--until-gone`, `--until-text` or `--keep-open`, remove that flag and keep `--note`, and end the note with *then tap Hand back*: the script now refuses these flags. If one waits for `HANDOVER_RESULT=signed-in` or `done` from a live view, wait for `handed-back` instead.

## 51.0.0 — The Inbox shows your chats

- **The Inbox opens on your chats.** Each open chat is one row, with its name, its step, such as *Plan* or *Apply*, and its folder. A chat that waits on your review sits on top under *Needs you*; a tap opens the review. The chats that are working come next, then the *Archive* of past reviews with its search. Rows show no dates ([in your inbox first](wiki/development/reply-links.md#in-your-inbox-first)).
- **A row follows its chat.** It shows the step the chat is on now, and it leaves when the chat closes. *Close chat* in a row's menu sends that chat `/close` once you have been quiet there for 15 minutes ([your chat list](wiki/development/daily.md#your-chat-list)).
- **A schedule's run opens a chat when it has something for you.** A background run that finds something, such as *3 invoices are late*, opens one chat named for the schedule, with what it found. A run that finds nothing opens no chat ([the handoff](wiki/development/daily.md#a-background-runs-handoff)).
- **Schedules is one button in the Inbox's top bar.** Its *Back* returns to your chats.
- **The week board is deleted.** Its days, tasks, backlog groups, week goals and task search go, with *start a task* and *clean up my board*. *Remind me Friday to call Kim* still works: it makes a one-time schedule that opens a chat on Friday ([reminders](wiki/development/daily.md#reminders)). If a *Needs you* chat opens about the chat list, sign in to the app again.

**Updating.** This update deletes the week board and every task on it, and you can not get them back. Before the update goes live, list the undone tasks on the board for the person, and ask which ones to keep as reminders; make each one they name a one-time schedule with `/schedule`. If the install's own code, outside WongStack's files, uses a table named `tasks`, `backlog_groups` or `week_goals`, keep that table: leave out the lines of the new database step that remove it, and tell the person. The `tasks` entry in a daily settings file now does nothing; you can remove it. If one of the install's own mini apps imports `checkerOwns` from `app/worker/api/contract.ts`, change that app to check the owner itself, because the shared code no longer gives `checkerOwns`.

## 50.12.0 — The browser goes through your home proxy, with a backup

- **With the proxy on, the browser goes through your saved proxies first.** You can save two: a first proxy, such as one at your home, and a backup, such as a paid home address. Each page tries the first proxy, then the backup, then this computer's own network, so a page still loads when both are down. Sites see your home address, and the browser's language and clock follow it ([the order of routes](wiki/development/browser-proxy.md#the-order-of-routes)).
- **A first proxy that is off does not slow you down.** When it fails and the backup works, the browser skips it for one minute, then tries it again. Pages on this computer always go straight.
- **It is the same whichever repo starts the browser.** The saved proxies stay on this computer, readable only by you. A proxy saved in one repo's keys is copied to this computer at the next start, so a changed proxy spreads to every repo ([save the proxies](wiki/development/browser-proxy.md#save-the-proxies)).
- **You can see which way the browser goes.** Ask *which network is the browser on?*: the assistant says home proxy, backup, or this computer's own network, and tells you to check your home proxy when it is on the backup ([check the live route](wiki/development/browser-proxy.md#check-the-live-route)).
- **Proxy off still means straight to sites.** *Turn the browser proxy off* sends the browser straight to sites from its next start, and keeps your saved proxies for when you turn it on again. With no saved proxies, the proxy works as before.

**Updating.** Nothing to do: the home and backup proxies this computer already saved carry over with no step, and so do `BROWSE_FIRST_PROXY` and `BROWSE_UPSTREAM_PROXY` in your `.env`. A repo with its own copy of the browser's proxy route keeps it until this update, which takes this one in its place. The running browser keeps its route until it starts again: ask the person before you stop it.

## 50.11.1 — A memory area for WongStack's own admin address

Memory's list of areas gains one entry, for the address of the app the WongStack source runs for itself. Your install has no such files, so nothing changes in how memory files or finds your facts.

**Updating.** Nothing to do.

## 50.11.0 — Each chat is named for its current work

- **Each step names the work at that time.** When a step starts, the chat's name changes to a few words for the work: the idea while you explore, then the plan's title while it is planned, built, and published. `DONE` keeps the words it has ([chat names](wiki/development/the-change-loop.md#what-each-step-may-change)).
- **A name Paseo made gives way.** A Paseo name from your first message, a handed-over chat, or a later message changes to the step's words.
- **A name you give stays.** Rename a chat in Paseo after it has a step name, and the next steps keep your words; only the step word changes.
- **Names stay short.** Words longer than 60 characters are cut at a word.

**Updating.** Nothing to do. Old chats keep their names until their next step.

## 50.10.1 — Access starts when the sign-in rule has no session time

- **Access starts when Cloudflare sends the sign-in rule without a session time.** At your first open, the app reads who can sign in, adds them to People, and turns Access on. Company knowledge and project code then work ([company knowledge](wiki/stack/company-knowledge.md)).
- **Changes to who can sign in save on that rule too.** The app sends the new list and keeps the session time as it was: kept when there is one, left out when there is none.
- **A failed start says why.** The app writes one log line with the reason, and People shows a *Why:* line under *The sign-in list could not be read yet*, with the reason code to give your assistant.

**Updating.** Nothing to do: your next open of Access starts it.

## 50.10.0 — Default schedules wait paused while check-ins are off

- **Stop check-ins, and the default schedules pause.** *Keep my chats in line* and *Wiki tidy* show *Paused* in the Inbox's *Schedules* list on this computer, so their run lists get no more *didn't start, check-ins are off* lines. *Start check-ins*, and both go on again ([default schedules](wiki/stack/host-schedules.md#default-schedules)).
- **Your own choice wins.** A default you paused, changed or ended stays as you set it. One you resume while check-ins are off stays on.

**Updating.** Nothing to do: if check-ins are off on a computer, its next chat pauses both default schedules.

## 50.9.0 — Your chats hear each other's news

- **The daily keeps your chats in line.** A few minutes after a chat has something new, one background run reads it and tells the other chats in this project what changes their work: a newer choice you made, work another chat already does, or an answer you already gave. Each note names the chat and time it came from ([your chats in line](wiki/development/chats-in-line.md)).
- **It picks when.** A note goes straight into a working chat's running step when waiting would waste work, else at the chat's next stop. Nothing stops a step in the middle.
- **A waiting chat goes on.** When the change or the work a chat waits for lands, the daily tells that chat.
- **Covered chats.** A chat told that another chat covers its work hands over and waits; *what's going on?* offers to close it with the finished chats.
- **Check-ins use your other chats.** A check-in takes an answer you gave in another chat as settled, your newest answers first.
- **The same limits.** Risky steps wait for you, no chat closes without your pick, and notes count toward the five actions in a row. Each note writes one journal line.
- **Default schedules.** The line-up and the small wiki tidy are now two schedules in the Inbox's *Schedules* list, *Keep my chats in line* and *Wiki tidy*, so you pause or change them where your other schedules live ([default schedules](wiki/stack/host-schedules.md#default-schedules)). An update changes only a default you did not change.
- **Quieter run lists.** A schedule's runs leave out the checks that found nothing to do, and show how many there were.

**Updating.** Nothing to do: your next chat adds both schedules. To turn off only one, pause it in the Inbox's *Schedules* list.

## 50.8.0 — The assistant adds a well-known add-on when you ask

- **Your ask is your yes for a well-known add-on.** Say *add 1Password*: when one add-on fits your words, and Mozilla features it or 10,000 or more people use it each day, the assistant names its maker, website, and daily users, and adds it at once. It still asks first when your words fit more than one add-on, or when the add-on is little-used ([the checks](wiki/development/password-manager.md#the-checks)).
- **Then it opens a password manager's sign-in page for you**, in the browser window or a live view. You sign in there: that is your only step. The assistant never sends you to Firefox's add-on site to add it yourself.

**Updating.** Nothing to do.

## 50.7.0 — Any add-on, side by side, and a live view that shows the whole window

- **The assistant adds any add-on you ask for**, not only a password manager: Dark Reader, a translator, anything on Firefox's add-on site. It names the maker, website, and daily users, warns on a little-used one, checks the file, and waits for your yes ([ask the agent](wiki/development/password-manager.md#ask-the-agent)). For an add-on the browser already has, such as uBlock Origin, it says it is built in and adds nothing.
- **Your add-ons stay side by side.** A second one no longer removes the first. Ask what's added, or remove one by name. Each still updates once a week.
- **Its add replaces a copy you added yourself.** 1Password added from Firefox's add-on site never worked in the assistant's browser: no setup page, and a button that did nothing. When you ask for an add-on you already added, your copy and anything saved in it go, and the working copy loads.
- **The vault advice comes only with a password manager.** "Keep a separate vault, lock after 5 minutes" is no longer said for another add-on, such as Dark Reader.
- **A live view shows the whole browser window on your password manager's own page too.** Before, the window could stay bigger than the screen, and the toolbar's right side and the page's bottom were cut off.

**Updating.** Nothing to do. An add-on the assistant added before stays, and moves to the new list by itself.

## 50.6.2 — The browser tells sites your computer's real system

- **The browser tells sites the real system:** Mac on a Mac, Windows on Windows, Linux on Linux. Before, it told every site it ran on Linux, and put Linux fonts over your Mac's own. Now it uses your computer's own fonts, so its own pages, such as its add-ons page and your password manager's pop-up, read correctly. Websites look the same as before ([the device identity](wiki/development/browsing.md#saved-browser-logins)).

**Updating.** On a Mac or Windows computer, the browser's next start makes a new device identity, once. A site may ask you to sign in again, one time. A Linux computer keeps its identity.

## 50.6.1 — A live view keeps an add-on's pop-up open

- **An add-on's pop-up stays open in a live view.** Before, it closed about a second after you tapped its toolbar button, because the view brought the page back to the front every 2 seconds. Now the view waits while a pop-up shows, such as your password manager's, until you pick from it or tap outside it. Then your page comes back to the front ([a pop-up stays open](wiki/development/live-view.md#what-the-link-can-do)).
- **You can type in it.** Tap its box, then type, such as your password to unlock your password manager ([use it at a sign-in](wiki/development/password-manager.md#use-it-at-a-sign-in)).

**Updating.** Nothing to do.

## 50.6.0 — Keep the browser window shown on a Mac

- **The browser window stays shown on a Mac**, as it does on Windows and a Linux computer with a screen. It no longer hides while the assistant works, and it no longer flashes up for a click. You can minimize it or move it like any window ([where it shows](wiki/development/browser-window.md#where-it-shows)).
- **Your turn works as before, without the hiding.** When a step needs you, your chat's tab comes to the front, and the chat tells you what to do and to say *done*. If the window is behind another app, click *Camoufox* in the Dock ([your turn in the window](wiki/development/browser-window.md#your-turn-in-the-window)).
- **Tabs stay as they are.** Each chat still gets its own tab in the one window, and no other chat switches away from your tab during your turn.

**Updating.** On a Mac, a browser that started hidden stays hidden until it stops. To see it, click *Camoufox* in the Dock, or ask the assistant to stop the browser once; the next start keeps the window shown.

## 50.5.0 — One browser window with a tab for each chat, and browser settings on each computer

- **One window, a tab for each chat.** Each chat, and each scheduled run, gets its own tab in the one browser window, not a window of its own. The chats work at the same time. While it is your turn in a tab, the other chats keep working in theirs and never show their tab over yours ([a tab for each chat](wiki/development/browser-window.md#a-tab-for-each-chat)).
- **The browser shows on your screen by default, Linux too.** A Linux computer with a screen now shows the browser in a window, as a Mac or Windows computer does, and your turn happens there. On Linux, `window off` is the link setting: the browser hides on its virtual screen, and your turn comes as a live-view link. A Linux server with no screen always uses the link ([where it shows](wiki/development/browser-window.md#where-it-shows)).
- **Ask for the browser at any time.** Say *send me the browser*: with a window, your chat's tab comes to the front and stays yours until you say *done*; with the link, you get a live view of your chat's tab that stays open until you tap *Hand back*. No other chat takes the window away meanwhile ([ask for the browser](wiki/development/browser-window.md#ask-for-the-browser)).
- **On a Mac, the browser window stays out of sight until your turn.** The assistant works in it hidden, so it never covers what you do. It comes to the front on your chat's tab when a step needs you, and hides again when your turn ends. Say *show me the browser* to see it at any time ([where it shows](wiki/development/browser-window.md#where-it-shows)).
- **The proxy is a setting, off by default.** The browser goes straight to sites. Say *turn the browser proxy on* if a site does not load; it applies from the browser's next start ([the proxy setting](wiki/development/browsing.md#the-proxy-setting)).
- **Both settings stay on each computer**, in `~/.wong-stack/browser-settings.json`, never in a repo, so no teammate gets yours ([settings stay on this computer](wiki/development/browser-window.md#settings-stay-on-this-computer)).
- **No password manager question.** The assistant no longer asks which password manager you use. You add one yourself in the browser, from Firefox's add-on site, like any add-on; or ask the assistant to add one with its checks. The assistant still never opens, reads, or types into any add-on ([ask the agent](wiki/development/password-manager.md#ask-the-agent)).

**Updating.** Nothing to do for most computers. The proxy is now off from the browser's next start, on every computer. If a site that loaded before stops loading, such as UPS, say *turn the browser proxy on*, then ask the assistant to restart the browser. A browser that is running now keeps its proxy until it stops.

## 50.4.0 — Connect your tools in the assistant's browser, with keys sent through the app

- **Connecting uses the assistant's own browser on every computer.** On a Mac or Windows computer, it is the window you already use for robot checks; on a server, the watch link. The *use your own Chrome* question is gone. When a tool asks you to sign in, the chat says *Sign in to Shopify in the browser window, then say done*, and the assistant carries on once the site lets you in ([use the assistant's browser](wiki/stack/connect-your-tools.md#use-the-assistants-browser)).
- **Each key goes to your app locked, with your company sign-in.** The computer needs no Cloudflare login. The key is locked before it leaves the page, and only the next publish can open it and put it in your app's secrets. Even the app can't read it while it waits. The chat shows only the last four characters, and offers to publish just the keys when nothing else waits ([how a key reaches the app](wiki/stack/connect-your-tools.md#how-a-key-reaches-the-app)).
- **You can paste a key in Access.** Each row in Services has *Paste key*, or *Replace key*. The key is locked in your browser, and the row says *Waiting for the next publish* until it goes live ([the Services view](wiki/stack/access-screens.md#the-services-view)).
- **Tools that give an ID and a secret work.** The app trades them for a short token itself, keeps it until it runs out, and gets a new one. So Shopify can use a key that only reads ([a tool with an ID and a secret](wiki/stack/connect-your-tools.md#a-tool-with-an-id-and-a-secret)).

**Updating.** The assistant makes your app's pair of locks once: it runs `node scripts/seal-keys.mjs pair`, which keeps one half where your app is published and writes the other half in your app's settings. Until then, a key sent to the app is refused and the assistant says so. Keys already saved keep working.

## 50.3.0 — Each outside service keeps the calls you use, with examples, in one place

- **A short view of each call before you use it.** `node scripts/company-api.mjs api notion` lists the calls you use with Notion, one line each. `api notion search` shows how you use one, what to send, what comes back, and its saved examples. `api company` shows the app's own calls ([each service's definition](wiki/stack/service-catalogue.md#each-services-definition)).
- **A new call is saved once, with its private values made up.** After a direct call that isn't saved yet, the helper prints the one `record` command that saves it. A look-up is sent again to save it; a change is saved from the last one made, never sent again. Emails, IDs and free text become made-up values first, and a check fails on one that looks real.
- **Each call says what you use it for and how.** You write a call's summary and description once; a later example widens its shape and keeps your words. A quirk of one call goes in its description, and the service's notes page keeps what is about the whole service.
- **`record --refresh` checks the saved calls still fit.** It asks each saved look-up again, never a change, and names an answer that no longer fits.
- **App code types a service's answer and tests on its examples.** Each service gets a types file in `app/worker/services/`. The real-database tests answer the app's requests to that service from its saved examples, and a request with no example fails by name ([service examples](wiki/stack/testing.md#service-examples)).
- **A services skill tells the assistant these steps**, and the app's own API description is now OpenAPI 3.2.

**Updating.** The update adds a services skill. Nothing to do by hand: an install makes a folder for an outside service, `schema/services/<name>/`, the first time it saves a call to it.

## 50.2.2 — The last pretend database goes

- **Three more server tests read real rows.** The tests for who may open which app, which keys and tools a person holds, and the list of actions an AI can call now run real queries on the test copy of the database. A test of a failed database closes that copy, so the read fails for real.
- **The pretend database is gone.** `fakeDatabase` in `app/tests/env.ts` had no other use. Every line is still tested, and the tests take no longer.
- **The testing guide says why the runtime tests don't count toward the 100% rule.** The local server gives only whole-function coverage, not line by line ([testing the app](wiki/stack/testing.md#the-real-database-tests)).

**Updating.** If your own tests use `fakeDatabase`, they stop building after the update. Add this line to those tests: `const fakeDatabase = <Calls extends object>(calls: Calls) => calls as D1Database & Calls;`. Or move them to the `database()` test helper in `app/tests/employee-access/connections.ts`, which builds a real test database from your migrations.

## 50.2.1 — The testing guide says how to test an app whose data comes from an outside service

- **An app that reads from a service the local tests can't reach tests what a preview has.** The testing guide uses Knowledge as the example: its real-database test checks who may open it and its *not set up* answer, and the fast tests check its pages ([add an app's tests](wiki/stack/testing.md#add-an-apps-tests)).

**Updating.** Nothing to do.

## 50.2.0 — Test every part of the app on a real local database with staging's sample rows

- **Each test run starts the app once, on a fresh database that holds staging's sample rows.** The database gets your real setup, then the same sample people, inbox items and schedules a preview shows. Each app part's tests start from those rows, and a test that changes them puts them back ([the real-database tests](wiki/stack/testing.md#the-real-database-tests)).
- **Every app part with server code has its own tests, and a check blocks one with none.** Hello gets a greeting test. Inbox gets item and schedule tests beside its week board. Knowledge gets tests for who may open it and its *not set up* answer ([add an app's tests](wiki/stack/testing.md#add-an-apps-tests)).
- **The full set stays under 30 seconds, or the check fails and names the three slowest parts.** While the AI works on one part, it runs only that part's tests, then the full set once ([the 30-second limit](wiki/stack/testing.md#the-30-second-limit)).
- **The testing guide says who checks what.** Local tests cover the database and block a mistake before it is published. `/verify` and its kept checks cover screens and real sign-in on the preview. A bug `/verify` finds first becomes a failing local test, then gets fixed ([who checks what](wiki/stack/testing.md#who-checks-what)).

**Updating.** The update plan adds a real-database test for each of your own app parts with server code, the folders in `app/worker/apps/`. Hello, Inbox and Knowledge come with theirs. After the update, the app's tests name any part still missing one, with the file to add. Each test starts from your sample rows in `schema/seed.sql`.

## 50.1.0 — Your password manager in the assistant's browser

- **Add your password manager to the assistant's browser.** The assistant asks once which one you use, such as 1Password or Bitwarden, right after its browser installs. It finds the add-on on Firefox's add-on site and names its maker, website and daily users before your yes. It warns you when an add-on is not featured and few people use it ([your password manager](wiki/development/password-manager.md)).
- **Only a checked file is added.** A download that does not match the site's fingerprint is refused. One password manager at a time: a new one replaces the old one and deletes its stored data.
- **You sign in to it in a live view, and fill from it.** At a sign-in, the assistant opens the password manager's page first. You sign in or unlock it there, then fill the login from its list on the site. It stays signed in through a browser restart.
- **The assistant never uses it.** Its reading, clicks and typing skip the password manager's pages and boxes. Use a separate vault with a 5-minute auto-lock.
- **It stays up to date, and goes with no trace.** The browser checks for a newer version once a week. *Remove my password manager* deletes it with its stored data. A no is kept: say *add my password manager* to add one later.

**Updating.** Nothing to do by hand. The assistant asks once which password manager you use, at the next errand that uses its browser.

## 50.0.0 — The live view is the one place for sensitive input

- **You type a card, a backup code or a password on the real site, in the live view.** The assistant fills in the rest of the page first, then asks *Ready?* in the chat. The link shows its browser on that page, with one bar under it: a short line that says what to do now, the type box and *Hand back*. You type, or paste from your password manager. The assistant sees nothing you do until you tap *Hand back* ([live view](wiki/development/live-view.md)).
- **You press the site's own Pay button.** You see the real total, and the assistant never presses Pay with your card. The view ends by itself at the site's receipt, or when you tap *Hand back*. The assistant then reads the page as text, with every card box hidden, and tells you whether the payment went through. It never asks you to pay again while the payment may have gone through ([pay or type a code](wiki/development/live-view.md#pay-or-type-a-code)).
- **You sign in to a site in the live view, and the browser stays signed in.** The line says *Sign in to Netflix, then tap Hand back*. Next time, the browser is still signed in. A one-time code still comes through the chat or your email ([sign in](wiki/development/live-view.md#sign-in)).
- **Every live view has the same bar: one line and *Hand back*.** A robot check, a stuck step, a payment and a sign-in all look the same. *I'm finished* becomes *Hand back*. *Stop* is gone, from the connect link too: to give up, tap *Hand back*, or say so in the chat.
- **On a Mac or a Windows computer, the browser shows in a window on your screen.** Your turn happens in that window, and you say *done* in the chat. Say *don't show the browser window* to turn it off for a computer you do not sit at; a step that needs you then ends with steps to finish in your own browser ([on a Mac or Windows](wiki/development/live-view.md#on-a-mac-or-windows)).
- **The card form and the password page are gone.** The private key link for API keys stays. Saved everyday answers, such as your email and address, stay, and the chat still asks before it uses them ([saved details](wiki/development/saved-details.md)).

**Updating.** The card form and the password page are gone. Saved passwords stop working: each site asks you to sign in once, in the live view, the next time it needs you. Sites already signed in in the assistant's browser stay signed in. After the update, the assistant asks you once whether to delete the old file of saved passwords, `~/.wong-stack/logins.json`, because it holds them in plain text. It deletes the file only if you say yes, and a delete can not be undone. On a Mac, the browser now opens in a window; say *don't show the browser window* to turn it off.

## 49.2.0 — The chat name waits for a step, and a typed command names it at once

- **A question or errand gets no step in its name.** The step word comes only when a step starts, such as `PLAN` when a plan starts. A chat that only answers you keeps its name ([the change loop](wiki/development/the-change-loop.md#what-each-step-may-change)).
- **A command you type names the chat at once.** `/explore` shows `EXPLORE`, and `/plan` or `/improve-code` shows `PLAN`. Another command shows its own name in capitals: `/verify the invoice page` shows `VERIFY: The invoice page`. `/apply`, `/continue` and `/ship` still wait for the step that starts. A command that a step runs for you, such as the save inside a publish, does not change the name.
- **A plan's title replaces a name copied from your first message.** When Paseo names a chat from the start of your first message, the plan's title now replaces it. A name that you gave the chat stays.

**Updating.** Nothing to do by hand.

## 49.1.0 — Connect your tools when the assistant runs on a server

- **On a server, the assistant makes each key in its own browser, at once.** Say *connect my Notion*. It asks no Chrome question when no Chrome can be there, and sends no link unless a tool asks you to sign in, or you ask to watch ([connect your tools](wiki/stack/connect-your-tools.md#use-the-assistants-browser)).
- **Take over, hand back, or stop at any time while a link is open.** One short line at the top says what to do now. *Take over* pauses the assistant and gives you the browser. *Hand back* lets it go on. *Stop* ends the run. A stray tap never takes the browser.
- **Signed out? The assistant sends you a link to sign in.** The line says *Sign in to Notion. I go on once you're in.* When you are in, it goes on by itself. Your sign-in stays in the assistant's browser for next time. A site that refuses that browser takes the key link at the end.
- **Keys stay unseen, as in your Chrome.** The chat shows only a key's last four characters, and the assistant's view of the page hides the key.
- **Paste works in every live view.** A paste on the browser or in the type box types the text into the browser ([live view](wiki/development/live-view.md#what-you-see)).

**Updating.** Nothing to do by hand.

## 49.0.0 — Every schedule lives in the app

- **Every schedule lives in your app, in one list.** Morning routines, weekly and monthly jobs, timed background jobs and one-time tasks all live in your company app. The app keeps what each one does, when it runs, whether it is on, its progress and every run. Your daily settings file holds no routines, and the repo holds no schedule files ([host schedules](wiki/stack/host-schedules.md)).
- **You make or change a schedule in a chat, with no publish.** The chat shows what the schedule will do and asks for your OK. Your yes saves it in the app in seconds.
- **Your computer runs only a version you approved on it.** The OK stays on your computer, not in the app. A schedule changed somewhere else, a team copy, or a schedule on a new computer waits for your OK in a chat there. Someone who breaks into the app can not make your computer run new instructions ([the OK on each computer](wiki/stack/host-schedules.md#the-ok-on-each-computer)).
- **Each person has their own schedules.** You see, change and run only yours. The owner can make one schedule for everyone, and each teammate gets their own copy to approve.
- **The Inbox has a Schedules list again.** It shows each schedule's next run and last run, with *Pause*, *Resume* and *Run now*. A schedule that waits for your OK says *Needs your OK*, with the computer's name. A tap shows its last ten runs and its instructions.
- **A late run starts once.** A run due while your computer is off starts once when it is back, if still in time. A morning routine stays in time until the end of its day.
- **A goal is a schedule with an end.** A task that stops when its goal is met, such as a reminder until an invoice is paid, ends itself when a run proves the goal is met. The goal plans that a publish saved, and their separate publish, are gone.
- **Some things stay as they are.** Morning add-ons, check-ins and the small wiki tidy stay on the daily worker. Paseo and old cloud schedules stay where they are until you ask to move them.

**Updating.** After the update is live, the assistant moves your routines and schedules to the app and asks about any two that look the same, so you keep one. Then it removes the old lists in a small save. When the owner moves them, the team's shared routines leave the team file too. Nothing runs twice. A teammate's routines move on their own computer at their next chat. A routine set to start on a later date moves paused, and the assistant tells you the date to resume it.

## 48.4.1 — The chat name shows the step that runs now

- **The name changes when a step starts its work, not when you type it.** Type publish from a plan, and the chat's name shows `APPLY` while it builds, then `SHIP` while it publishes, then `DONE` when the work is live. If the plan is not finished, it shows `PLAN` first ([the change loop](wiki/development/the-change-loop.md#what-each-step-may-change)).
- **The name can go back to an earlier step**, so it always shows what the chat does now.
- **A chat's first message still names the task**, and a first message with no step word still starts at `PLAN`. In Claude Code alone, a new step shows at your next message.

**Updating.** Nothing to do by hand.

## 48.4.0 — Connect your tools in your own browser

- **Your tools are suggested, then connected first.** After install, the chat suggests the tools it learned you use, such as *You seem to use Stripe, Notion and Figma. Connect these?* You say yes, or change the list ([connect your tools](wiki/stack/connect-your-tools.md)).
- **The assistant makes each key in your own Chrome.** It asks first. You turn on one Chrome setting once, and Chrome asks you to allow it. The assistant works only in new tabs it opens, makes the narrowest key that only reads, and closes only its own tabs. When you are signed out, you sign in yourself in that tab: it never asks for a password. When your Chrome is on another computer, or you say no, the private key link works as before.
- **Keys go to your app unseen.** Each key goes from the page to your live app. The chat shows only its last four characters, and the assistant's view of the page hides the key and takes no picture while it shows.
- **A new tool works in seconds, with no publish.** The app keeps a tool added in a chat as data, held to the same rules as a key in the code, and refuses one that breaks them, naming the rule. Previews hold no such tool. When an app is first built on one, that change moves it into the code.
- **Services in Access shows each tool added in a chat**, marked *Added in a chat*, with the requests it counts as reads, so you see what *Read* allows before you give a teammate a level.
- **Your first app comes next, in the same chat.** When your tools work, setup offers a first app built on them. The *Make it yours* box stays on the site for anyone who skips. Your sign-in on the live site during setup now also counts as the check that you can sign in, as seeing your app from its link does.

**Updating.** Nothing to do by hand.

## 48.3.0 — Connect your tools after install

- **Install goes on to connecting your tools.** After setup's closing report, the same chat asks which tools you use for your work, such as Stripe, Notion or Figma. When they are connected, or you say *skip*, it gives the usual last step: open your site and paste the *Make it yours* request ([connect your tools](wiki/stack/connect-your-tools.md)).
- **Say *connect my tools* or *connect my Figma* at any time.** A new helper puts each tool in one of three groups. A tool the app can already use gets one look-up that changes nothing, so you see it work. A tool the app does not know yet gets added. A website with no API, a tool that offers only a sign-in, or your own mail is *not connected yet*: the helper opens no browser and sends no password link. It ends with a short list.
- **The helper works out how to add each new tool.** It reads the tool's own developer pages and finds a key you can make there, or the tool's own AI connector that takes a key. It writes what it found on the tool's notes page, so the next chat does not find it again. Then one private link takes every key, one change adds every new tool to the app, and you answer *publish it?* once, with no plan to review. When it is live, the keys go to the app and each tool shows a look-up working.
- **A teammate gets a message for the owner.** A teammate's computer can not store a key in the app, so the helper writes a short message to send to the owner. The owner says *connect Figma for Ana*, and the helper then reminds the owner to give Ana a level in Access. The assistant never changes Access itself.

**Updating.** If you installed before this version, type *connect my tools* in a chat to connect the tools you work with.

## 48.2.0 — A card form shows the site live from the press

- **When you press Pay, you see the site.** The same private form link shows the store's page live, under one line such as *Paying Example Shop · 4 s*. If the site stops on a step, you tap through it there. Where no live view can open, such as on a Mac, the form shows the same line and a counter ([the private form](wiki/development/private-form.md#what-you-see)).
- **A saved card no longer reads as "not confirmed".** A card box the site hides counts as gone. A form can also wait for words the site shows once it accepts, such as *Review your order*.
- **A page that changed before you typed says so.** The form checks the boxes and the button before it types. If one is gone, it types nothing, says *Nothing was sent*, and the assistant sends a new form with no second question.
- **The form keeps a card the site already took.** After the press, it leaves the boxes as they are, because the site's next step can check them again.
- **After an unclear end, the assistant checks for you.** It reads the page as text, where each card box shows as hidden, and tells you if the site took the card, declined it, or it still can't tell ([check an unclear payment](wiki/development/private-form.md#check-an-unclear-payment)).
- **Saving a password can sign you in, live.** The password link can sign in to the site when you save, and shows the site while it does ([passwords](wiki/development/passwords.md)).
- **A stuck step gets a live view that stays open.** It stays open until you tap *I'm finished*. A click that only the page's own script took is reported, so the assistant sends this view instead of clicking again. It waits up to 30 seconds before it calls a step stuck ([live view](wiki/development/live-view.md#when-it-opens)).
- **PayPal is a second way to pay.** Where a store takes PayPal, you sign in and approve in a live view ([other ways to pay](wiki/development/private-form.md#other-ways-to-pay)).

**Updating.** Nothing to do by hand. The running browser gets the new way to bring a page to the front the next time it starts; until then, the live view works without it.

## 48.1.0 — A guided first day for a new teammate

- **Setup now says what to do next.** After setup puts the project on a new teammate's computer for the first time, its last words tell them to open a new chat in the project's folder and type `lesson 1`. Inside Paseo, the words say to open a new workspace on *New worktree* from *main*. An update, or a person who gets the apps only, still reads *Nothing else is needed* ([install in one step](wiki/stack/employee-project.md#install-in-one-step)).
- **Lesson 1 teaches skills.** In about 20 minutes, the assistant learns who the person is and saves a short page about them in the company knowledge. It shows what a skill is, how `/` lists them, how to answer a question card, and one task per chat. The person runs one real skill for their job, and no project file changes ([use skills](wiki/development/first-day/use-skills.md)).
- **Lesson 2 makes a first change.** The person plans, builds and saves one small, real change from their job. The lesson always stops at the save and names who makes it live, so you see each new person's first change before it goes live ([make your first change](wiki/development/first-day/make-a-change.md)).
- **One page for the whole first day.** [A teammate's first day](wiki/development/first-day/README.md) gives the owner and the new person each step in order, in words for Paseo and for any other assistant.

**Updating.** The update adds the first-day pages and links them from your wiki's development page. Teammates who already set up can type `lesson 1` in a new chat in the project to take the first lesson.

## 48.0.0 — The browser runs Camoufox 158

- **The browser is Camoufox 158 and tells sites its true version.** The personal browser now runs the build that the official [Camoufox](https://github.com/daijro/camoufox) library pins, with a disguise made for that build. A site that checks the browser version, such as an online store's admin, sees the version that really runs, so it shows no "unsupported browser" page ([browsing](wiki/development/browsing.md)).
- **Our own small browser server replaces camofox.** [`browser-server.mjs`](.agents/skills/browser/scripts/browser-server.mjs) drives the browser, with the same `browse.mjs` commands as before. Your skills and scripts need no change.
- **Logins stay in a real profile folder, with one kept identity.** Site logins and site storage stay in `~/.wong-stack/camoufox/profile/`. The browser keeps one disguise from start to start, so sites see the same browser after a restart.
- **Your logins move once, and Meta logins never move.** The first start copies the old browser's site logins one time. It never copies a Facebook, Messenger, Instagram or other Meta login, because Meta can lock an account when its login shows up in another browser. You sign in to those again yourself. A test never copies a Facebook or Messenger login to another browser or network, for the same reason ([browsing](wiki/development/browsing.md)).
- **The install needs Python.** The first errand asks before it installs about 3 GB into your home folder. It needs Python 3.10 or newer with its `venv` part; with none, it says how to get it. On a Mac, the browser runs with no window ([installing Camoufox](wiki/development/required-tools.md#installing-camoufox)).
- **The dependency update watches the new pin.** `/update-dependencies` checks for a newer Camoufox library and hands it to you. It never moves the pin itself.

**Updating.** Before you update, stop the old browser: run `node .claude/skills/browser/scripts/browse.mjs stop`. After the update, the first browsing task asks to install the new browser, which needs Python 3.10 or newer. Your site logins move over once, except Meta's: sign in to Facebook, Messenger and Instagram again. When the new browser has your logins, you can delete the old folders `~/.wong-stack/camofox/` and `~/.cache/camoufox` to get the space back.

## 47.5.0 — Small lessons from WongOS that help every install

- **Any chat can clean up your board.** Ask *clean up my board*: the chat can rename, move or delete any task on your week board, not only a chat's to-do. Before it deletes, it lists the tasks and asks you one time, because a deleted task can't be brought back ([the week board](wiki/development/daily.md#the-week-board)).
- **A delete with no data is no longer refused.** The live app refused a request to delete a task or a backlog group as if it carried data, which also blocks the Inbox's Delete buttons. An empty request now passes; one with data is still refused.
- **Google sign-in gets two tips.** When Google asks for a passkey first, the assistant taps *Try another way* and picks the password. While it waits for your phone, it checks the start of the page address, so a sign-in page that only names the site does not count as signed in ([approve on your phone](wiki/development/login-codes.md#approve-on-your-phone)).
- **A renamed database change no longer leaves staging stuck.** When a change's database file gets a new name after its preview ran, the next preview fails with *duplicate column name*. The recovery page now says how to fix it on staging only; your live database is not touched ([D1 recovery](wiki/stack/d1-recovery.md#production-schema-drifted-from-d1_migrations)).
- **Messenger's live view stays open until you are signed in.** The live view page names Messenger's signed-in address as the finish, because its password box goes away before the sign-in is done ([live view](wiki/development/live-view.md)).

## 47.4.0 — Background runs can be denied tools

- **Your install can name tools no background run may use.** Add a `deny` list of tool patterns to your own jobs file, such as `"deny": ["Bash(*send-approved*)"]`. Each run of a timed job or an event gets the list, and Claude Code refuses those tools in that run ([your own jobs](wiki/development/daily.md#your-own-jobs)). A morning routine does not get the list: it opens its own chat. WongStack ships no list of its own.
- **A bad list stops with a clear message.** A `deny` that is not a list of patterns is a bad entry, the same as any other bad entry in that file.
- **Claude Code only.** Codex can not refuse a tool by such a pattern. With Codex and a `deny` list, the helper starts no background run and writes why in the journal, so no run works without the block you set.

**Updating.** Nothing to do.

## 47.3.0 — A problem that needs you opens one chat

- **A problem that stays broken opens one chat.** When the helper that runs in the background fails the same way two times in a row, at reading your week board, starting your morning, running one of your jobs, or reaching Paseo, it opens one chat named *Needs you: <what broke>*, such as *Needs you: the week board*. Its first message says what failed, why, and the steps to fix it. The chat does the steps it can and asks you only for a step that needs you, such as a sign-in ([the journal](wiki/development/daily.md#the-journal)).
- **One failure is still one journal line.** A problem that happens one time and goes away opens nothing. A success starts the count again, and at most one chat opens for each kind of problem each day.
- **Your own fix steps.** When your daily `guide` file gives its own fix for a problem, the chat follows that ([your settings file](wiki/development/daily.md#your-settings-file)).
- **The chat waits for you.** No check-in tells it to keep going. If Paseo can not open the chat, the journal says so, with Paseo's reason.

## 47.2.0 — Faster checks: a save that matches a branch that already passed skips the full test run

- **A save that changes only notes reuses the last pass.** When an earlier save of the same change passed the tests, and everything changed since is plans, wiki pages or other notes, the tests do not run again. Before, a change's last save, which often only files its plan away, ran the full suite again and the change waited minutes to go live ([the gate](wiki/development/the-change-loop.md#the-gate)).
- **The other checks still run.** The notes, loosened-check and skill checks look at the whole change, and the check's summary names the save that passed.
- **Any doubt runs the tests.** No earlier pass, changed code, or an answer from GitHub that can not be read runs them, as before.

**Updating.** Nothing to do: the next save after this update uses it.

## 47.1.0 — Chats opened for you think at medium or more and show their names

- **A chat opened for you never thinks below medium.** The workspace launcher and a schedule on the app's clock pass `--thinking`. Low, off, or none becomes medium. High and above stay. An unset level stays unset when the model's own default is medium or more, so a model that defaults to high keeps high; when the default is lower or can not be read, it becomes medium ([`workspace.mjs`](.agents/plugins/daily/schedule/scripts/workspace.mjs)). A chat you start yourself keeps the level you pick.
- **Open a workspace only through the launcher.** A raw `paseo run --new-workspace` with `--new-branch`, or Paseo's Handoff skill, keeps a slug name such as `roadmap-week-bricks` and the caller's thinking level ([new workspaces](.agents/skills/plan/references/new-workspace.md)).
- **Your day shows a chat's workspace name, not its folder.** The chat on a board to-do, the chats in *what's going on?*, and the journal show *Task: Call Kim*, not `potent-quail`. The folder name still finds the chat.

**Updating.** Nothing to do. If your repo added its own thinking floor to `workspace.mjs`, take this one in its place.

## 47.0.0 — Your day runs without a Daily chat

- **The morning starts by itself.** At `morning` in your settings file, 08:00 by default, the helper that runs in the background starts your due routines and morning add-ons, one time per day. You open no chat for it, and you get no morning list: your tasks are on your week in the Inbox ([the daily routine](wiki/development/daily.md#what-it-does)).
- **Ask any chat.** *Remind me Friday to …*, *start the supplier list*, *watch flashy-crab*, *tell flashy-crab: yes, merge*, *stop check-ins* and changes to your daily settings work in any chat. `/daily` is no longer a command ([ask in any chat](wiki/development/daily.md#ask-in-any-chat)).
- **What's going on, from any chat.** It tells what the background runs did since that chat last asked, and in Paseo it offers to close the finished chats you pick ([close finished chats](wiki/development/daily.md#close-finished-chats)).
- **Everything goes to the journal.** A week board the helper can not read is now one journal line per day, not a message. Your messages no longer carry the journal's new lines.
- **Stop check-ins also stops the morning.** *Start check-ins* turns both back on.

**Updating.** If a timer on your computer runs `daily.mjs open-daily`, remove it: the helper now starts your morning by itself. To start it at another time, add `"morning": "HH:MM"` to your settings file. Close your old Daily chat when you like.

## 46.3.1 — Pages marked public can be saved

- **A page may start with its settings block.** A knowledge or wiki page can open with a short block between two `---` lines, such as `public: true`. The page check reads past that block and wants the title right after it, so a save of a public page goes through ([wiki style](wiki/wiki-style.md#every-page-stands-on-its-own)). Before, the save refused every page marked public.
- **Moving older pages keeps the block.** A page that moves to the knowledge repo arrives with its settings block as it was.

## 46.3.0 — Ship goes all the way

- **Ship goes with its own best answer.** When a question comes up while `/ship` builds, saves, checks or publishes, and the recommended answer stays inside the work and can be undone, ship takes it and keeps going. It still stops before it uses a key, signs in, changes access, spends money, sends or posts, changes a business record or real data, deletes something outside the change, accepts terms or weakens a check, and when something still fails after two fixes or no answer is clearly best ([fix it or ask inside `/ship`](wiki/development/the-change-loop.md#inside-ship)). `/apply`, `/save` and `/verify` typed on their own still ask.
- **You see every choice it made.** The ship report gets a *Choices I made* list, and the plan's Decision log keeps each one as an `Assumed` line. To change one, ask for one more small change.
- **Other plans no longer stop a publish.** A plan that the main branch already has is left alone, with no question. A second plan that only this branch adds moves to its own saved branch: `ship.mjs prepare --move-others`.
- **A failed check on the preview gets one fix first.** Ship fixes the problem once, saves, and checks again. It asks *fix more, or publish anyway?* only if the check still fails.
- **An old test that breaks for its own reason gets one fix inside ship.** When a check fails in code the change never touched, ship fixes it once, if the fix keeps the check as strong. A plain `/save` still stops, as before.

## 46.2.0 — A live reader for company knowledge

- **A Knowledge app on Home.** It lists every company knowledge page by folder, and opens each one as the newest save has it. A save from any chat shows on the next open, with no publish. Links between pages open in the app, and diagrams draw as pictures ([the knowledge reader](wiki/stack/knowledge-reader.md)).
- **Search by words.** The box on the list finds a page by its title or its text, and shows the line that matched.
- **The Access page decides who reads it.** The owner has it from the start. A teammate gets it when you tick Knowledge for them or give it in a role. A skill can read pages with the person's own access, through company actions.
- **Pages marked public open for anyone.** A page whose first lines say `public: true` opens at `/public/<page>` with no sign-in. Every other path there says *not found*, so a private page's name never leaks. A public page leaves out pictures and shows diagrams as text.
- **Page content never runs code.** Raw HTML and unsafe links in a page show as text.

**Updating.** On the Access page, tick Knowledge for the people who should read company pages. Then, once this update is live, run setup's Access step once, so pages marked public open with no sign-in. Not before: until then the publish check doesn't know the new route and refuses every publish ([public pages](wiki/stack/knowledge-reader.md#public-pages)). Until you do, each publish warns, and public pages stay behind the sign-in.

## 46.1.0 — Show the step in the chat title

- **Each chat's name starts with its step.** The five words are EXPLORE, PLAN, APPLY, SHIP and DONE, then the task: `APPLY: Fix the invoice total`. You see what each chat is doing without opening it ([the change loop](wiki/development/the-change-loop.md#what-each-step-may-change)).
- **The name moves with the chat.** A new chat starts in PLAN, or EXPLORE when you ask it only to think. It moves to APPLY when you say build, SHIP when you say publish, and DONE when the work is live or a to-do is finished. A step inside another step does not move the name back.
- **With or without Paseo.** In Paseo, the chat and its workspace change at once. In Codex, the list of past chats changes at once. In Claude Code alone, a step you type shows at once; a move the chat makes shows at your next message.
- **Each step writes the whole name.** A name you typed by hand is replaced at the next step. The Daily chat, routines and helper chats keep their names.

**Updating.** Nothing to do.

## 46.0.0 — Your own pages move to the knowledge repo

- **One update moves your pages, after one yes.** The update plan lists each of your own pages that moves from the code repo to the knowledge repo, by folder, with counts. Pages that WongStack ships stay in the code repo.
- **Every link to a moved page is fixed.** Links in skills, rules, code comments, specs and other pages now point to the new place. A link that the update can't fix safely, such as a path that code builds as it runs, is a step on the plan for you to do.
- **Pages your app reads stay with the code.** A page that the app or a script reads as it runs goes next to the code that reads it, so the app works the same.
- **No edit is lost while the update waits.** Just before the update goes live, it copies each page that changed in the code repo since the move. If the same page changed in both places, it stops and names the page.
- **An old chat can't bring a page back.** The wiki check fails on a page at a moved path and names its new place. `.agents/knowledge-moves.json` maps each old path to its new place, and `memory.mjs areas <old path>` prints it.

**Updating.** Say yes to the list of pages in the update plan. The update moves the pages and fixes the links. Look at the steps it lists for you, do them, then publish. If your app shows your pages from the code repo, the pages wait: they move in the update that brings the live reader.

## 45.10.1 — Try a changed reply link without stopping the running one

- **The reply-link guide says how to try a changed copy safely.** Run it with a temporary home folder and a stand-in `paseo`, so the computer's running helper and its open pages stay as they are ([reply links](wiki/development/reply-link-pages.md#open-one-for-another-page)).

## 45.10.0 — Review pages that ask and run the real thing

- **A live card runs the real page inside the review page.** The chat makes a page, such as a shop page or a small tool, and it runs sealed in its card, with no internet. Switch it between *Phone* and *Computer* width, or open it full screen. A card can have the chat's own control, such as *put these in order*, and your pick goes to the chat with your notes ([the live card](wiki/review-pages.md#the-live-card)).
- **A website is planned as a live prototype, and built from it.** For a site this app doesn't run, the chat writes the real files in the plan's `prototypes/` folder. Your notes change them, the build starts from the files you approved, and the check after it shows *Approved* beside *Built* ([a website prototype](wiki/review-pages.md#a-website-prototype)).
- **A page can ask you questions.** Words, a choice, a date, a tick, or a file. Your answers go with your notes or with *Build it*, so the chat doesn't ask again in the chat. A question that asks for a password, key, or card stops the page's build ([questions and files](wiki/review-pages.md#files)).
- **Send files from the page.** Drop a file, or tap to pick one on a phone: 25 MB a file and 100 MB a page. It goes to the computer the chat runs on. From your Inbox it waits in your company app until the computer takes it. No one can open it after 24 hours, and the app deletes it the next time the Inbox is used ([files from a page](wiki/development/reply-links.md#files-from-a-page)).
- **Every plan says what the build needs.** Each key, login, file, or answer says *Ready* or *Needs you*. While one needs you, the build buttons say how many and show the first, so a build never stops halfway to ask ([what the build needs](wiki/review-pages.md#what-the-build-needs)).
- **An answered page looks answered at once.** After you tap a button in the Inbox and the chat gets it, the page shows your answer and its time above it, as the Archive does. It has no *Send notes* bar and no *Remove* on a sent file.
- **A page can be larger.** A review page can be 1.5 MB, not 500 KB, and the builder warns over 800 KB, because a page that big opens slowly on a phone.

**Updating.** Nothing to do by hand. The app's next deploy adds two tables to its database, which hold files sent from the Inbox until your computer takes them.

## 45.9.0 — Close finished chats only when you pick them

- **The daily stops closing chats by itself.** A chat whose work is live now stays open until you close it, mark it Done on the board, or it sits idle for 3 days. A live chat that is still open is usually one you kept open: for a follow-up, to check the result, or after a break. What it learned still reaches memory and the wiki without a close.
- **Ask the Daily chat what's going on, and close the finished ones.** It marks each chat whose work is live and that has nothing new, and asks which ones to close. Each chat you pick gets `/close`; a chat you do not pick stays open ([close finished chats](wiki/development/daily.md#close-finished-chats)).
- **The small wiki tidy stays.** It is now the daily's one default job.

**Updating.** Nothing to do. A jobs file that turns `wrap-up` off keeps working.

## 45.8.0 — Company knowledge in its own repo

- **Company pages go live at once.** The team's own pages, such as people, customers and how the company works, now live in a repository of their own in Cloudflare, not in the code repository. A save makes them live for the team at once, with no pull request and no wait for checks. Pages about the code stay in `wiki/` ([company knowledge](wiki/stack/company-knowledge.md)).
- **One copy on each computer.** The pages are at `knowledge/` in every workspace: one copy in the main checkout, and a link to it in each workspace. When a chat starts, the copy moves to the newest version in the background. A copy with unsaved edits is left as it is, and the chat names those pages.
- **A save takes only the pages it names.** `knowledge.mjs save` checks the links, puts the save on top of the newest version, and tells you how to undo it. When someone saved the same lines first, you get both versions to join. A save made while the app can't be reached waits and goes live with the next one.
- **Undo and restore.** `knowledge.mjs undo <commit>` takes one save back. If someone forces an older history, the next update says so, and `knowledge.mjs restore` puts the lost saves back.
- **The app hands it out to the same people as the project.** The **Project code** tick also covers company knowledge. Only the live app holds it; previews never read or change it.
- **Memory reads it.** The digest reads your people page from `knowledge/people/` first, and memory search finds the other knowledge pages. `/close` and `/dream-memory` save knowledge pages at once.
- **Every install needs Cloudflare's paid plan**, about $5 a month, on both ways to install. Setup stops on a free plan and asks you to turn it on or stop. The landing page now says *Install*, not *Install for free*.

**Updating.** Nothing changes for an existing install: your pages stay in `wiki/`, and saves work as before, until a later update moves them after one yes. A new install needs Cloudflare's paid plan.

## 45.7.0 — Check-ins for everyone, with or without Paseo

- **Each chat checks its own stops.** When a chat in Claude Code or Codex stops and your last message there is more than 15 minutes old, one read-only AI run sorts the stop. A next step or a safe pick goes back to the chat, and it carries on. Everything else waits for you, as before. It works with or without Paseo, and no Daily chat has to stay open ([check-ins](wiki/development/daily.md#check-ins)).
- **No settings file needed for check-ins.** With none, they use your email and this computer's time zone. Routines, the board and the morning list still need your file.
- **One off switch.** Say *stop check-ins* in the Daily chat, or run `daily.mjs checkins off`. *Start check-ins* turns them back on.
- **The Daily chat stays open for days.** It no longer watches chats itself. On a new day, your first message there starts the day before it answers.
- **The worker starts itself.** Each chat start starts `daily.mjs serve` in the background, and only one runs per person and checkout. The wrap-up and the wiki tidy from 45.5.0 are default jobs, so they now run for everyone, not only where someone set up the daily on a computer. It does not start when check-ins are off, or when you turned both jobs off and have no other job. It watches only chats in this repo. Without Paseo it still runs the wiki tidy and your timed jobs; the wrap-up waits for Paseo, because it sends `/close` through Paseo ([the daily on a computer](wiki/development/daily.md#the-daily-on-a-computer)).

**Updating.** If your settings file does not list the email you commit with or sign in with, add it to `emails`: the daily now finds a file only by its emails, never because it is the only one. Check-ins now come from each chat's stop step, so `daily.mjs watch` is gone: `/daily` runs `daily.mjs ensure` instead. A computer that runs `daily.mjs serve` as a service keeps it; the new lock stops a second copy. The wrap-up and the wiki tidy now start for every person at their next chat; to keep one off, add its `off` entry from 45.5.0 to your own jobs file. An install that added its own `stopped` or `asking` job in its `sweeps` file keeps it. If another checkout on the same computer still runs an older WongStack worker, update it too, or run `node .claude/skills/daily/scripts/daily.mjs checkins off` in one of them, so a chat does not get two check-ins.

## 45.6.1 — Check your own screens on a preview

- **Access page.** It now says how a browser check signs in as you on a preview, and that your own lists start empty there, because the sample data belongs to a made-up person.

**Updating.** Nothing to do.

## 45.6.0 — Review pages kept in the Inbox

- **Reviews in the Inbox.** A new *Reviews* choice beside *Day* and *Week* lists the review pages that wait on you, with the time left, then the *Archive* of closed ones, newest first. Search finds a page by its title ([in your inbox first](wiki/development/reply-links.md#in-your-inbox-first)).
- **A closed review page stays.** It opens read-only, under a line that says what reached the chat and when, with your notes. Before, it went a day after it closed. Other items, such as an approval, still go after a day.
- **Sample pages.** The sample data has waiting and archived review pages, so a check can open each kind.

**Updating.** Nothing to do. The app's database gets new indexes the next time you publish the app.

## 45.5.0 — Wrap up finished chats, and tidy the wiki after memory

- **A finished chat wraps itself up.** Where the daily runs on a computer, a chat whose work is merged gets `/close` after you have been quiet there for 15 minutes. The chat saves what it learned, adds what lasts to the wiki, and closes its workspace. A chat with new work since the merge, or one you write in again, stays open. Each chat gets `/close` one time, counting a Done on the board ([wrap up a finished chat](wiki/development/daily.md#wrap-up-a-finished-chat)).
- **The wiki gets a small tidy each time memory tidies itself.** After each memory consolidation, about once a day, a background run puts each lasting fact saved since the last tidy on the page that owns it, and publishes that change through the normal checks. It works in its own copy of the repo, never in your checkout. It never edits a page WongStack ships, a spec, a plan or a saved fact. `/dream-memory` still runs only when you type it ([the small wiki tidy](wiki/development/wiki-dream.md#the-small-wiki-tidy)).
- **You see what they did when you ask.** Each wrap-up and each tidy writes one line to the journal: ask the Daily chat *what's going on?*.
- **Default jobs merge with your own.** Your `sweeps` file keeps the default timed jobs. An entry with a default's `id` replaces it, and `"off": true` turns it off. A job can take `"minutes"` for a longer run, `"place": "copy"` to run in its own copy of the repo, and `"do"` for one of the daily's own jobs ([your own jobs](wiki/development/daily.md#your-own-jobs)).

**Updating.** Nothing to do: both jobs start with the next run of `daily.mjs serve`. To turn one off, add `{"id": "wrap-up", "off": true}` or `{"id": "wiki-tidy", "off": true}` to the `sweeps` list in your own jobs file. Before you go back to an earlier version, remove those `off` entries: an earlier version refuses them.

## 45.4.0 — Small fixes from WongOS

- **A script can open a tagged chat and find it again.** `workspace.mjs open` takes `--label key=value`, such as `--label job=42`, and your own script can import `openWorkspace` from it with the same checks. Find those chats later with `paseo ls --label job=42`. A tag of any other shape opens nothing ([`workspace.mjs`](.agents/plugins/daily/schedule/scripts/workspace.mjs)).
- **A new workspace keeps your chat settings.** The worktree setup now also copies your `.claude/settings.local.json`, such as the commands you allowed, into a new workspace that has none. So a new chat does not ask for them again ([worktrees and branch copies](wiki/development/secrets.md#worktrees-and-branch-copies)).
- **The app opens like a real app from a phone's home screen.** Add it to the home screen, and it opens full screen with no browser bar.
- **Two lessons for checks.** A kept check points at sample data, not at a record a check made: a fresh rebuild removes that record ([kept checks](wiki/development/kept-checks.md)). A check reads a date or time field again after it types in it, because the browser tool can say the typing worked while the field stays empty.

**Updating.** Nothing to do. A repo with its own `paseo.json` keeps it; its existing setup step copies the chat settings too.

## 45.3.0 — A quiet Daily chat

- **The 15-minute wait holds.** A chat that stops soon after your own message waits 15 minutes from that message, even when it runs and stops again in between. A new message from you starts the wait again.
- **The daily on a computer works in the background.** `daily.mjs serve` no longer sends the Daily chat a `Watch ·` message each pass. It starts one background run of your AI tool for each stop, at most 3 at one time and one per chat, and stops a run after 30 minutes ([the daily on a computer](wiki/development/daily.md#the-daily-on-a-computer)).
- **A journal in place of messages.** Each run's end line, and each closed chat or source it could not read, goes to a private journal. The Daily chat gets its new lines with your next message, and you see none of them. Only a week board it can not read still sends one line per day ([the journal](wiki/development/daily.md#the-journal)).
- **Your own jobs.** A `sweeps` file named in your settings adds event jobs and timed jobs, each with its own brief. `runs.agent` picks Claude Code or Codex for the runs ([your own jobs](wiki/development/daily.md#your-own-jobs)).

**Updating.** Nothing to do if you do not run `daily.mjs serve`. If a service on your computer runs it, it gets the new way after the update with no change. An install with its own copy of the worker and journal (WongOS): set your settings file's `sweeps` to `.agents/daily/sweeps.json`, give its fill job `lane` and `ownPlace` fields, and change the service's `ExecStart` to `daily.mjs serve`. In your own `.agents/daily/briefs/header.md`, change the last command to `D journal --run {{run}} --line "<the line>"`, or delete that file to use the skill's header. In your guide, change `journal.mjs read` to `D journal`. Then delete your own `worker.mjs` and `journal.mjs` and the `.agents/settings.json` hook you added for them.

## 45.2.0 — One review standard

- **Every review page looks and works the same.** A plan, a finished build, and other work, such as ads to approve, all show the ask, why, numbered cards, decisions only when there are some, and one bar at the bottom. A page with no decisions shows no Decisions section ([review pages](wiki/review-pages.md)).
- **Each card takes OK or Change.** *OK* marks the card accepted, and *Undo* takes it back. *Change* opens a note on the card. Each OK goes to the chat with your notes, such as *Card #2: OK*. An OK alone starts nothing.
- **Notes on words and on a spot of a picture.** Select words to note just those words. In the full-screen view, tap a point on a screenshot or an ad to pin a note there. The notes list groups notes by card.
- **A review page for work that is not a plan.** An agent can make a page with its own question and up to 6 buttons, such as *Approve* and *Launch*. A button that can't be undone asks once more. The page opens in your Inbox, like a plan.
- **Ads show as they run.** An ad card shows a feed or story ad with its account, picture, words, headline, and button. Several ads sit side by side where they fit.
- **A plan that changes a screen shows the real new screen.** `/plan` makes a throwaway copy of the app with sample data and puts it on the preview address. The plan shows *Before*, *After* for each state, and a *Try it* link. When no copy can run, the plan shows a sketch and says why. Later notes keep the earlier edits, and the build starts from the copy. After the build, the preview page shows *Approved* beside *Built*.
- **Links come first in the chat.** A reply with a plan, a preview, or any page to open puts the link near the top, so a chat that folds a long reply into *See more* no longer hides it.

**Updating.** Nothing to do. Plans you already have keep their pages until you change them.

## 45.1.1 — The app's top bar stays put

- **The app's bar stays at the top of every page.** It no longer hides when you read down a plan, and it no longer slides back over the plan when you scroll up. On the week board, Access and every other page, it stays at the top as you scroll, as before 44.15.0.
- **_Back_ and the plan's name scroll away with the plan.** They sit at the top of the plan's own page, above its title, and go up with its words. The plan never changes size. Scroll back to the top to tap *Back*.

**Updating.** Nothing to do. A plan sent before this update keeps *Back* fixed above it until its chat builds the plan again.

## 45.1.0 — Real pictures in plans, and a review page for the built screens

- **A plan can show real pictures.** A `picture` fence in a What Changes bullet shows PNG, JPEG or WebP files from the change's own folder, open at the start. Two sit side by side, each with its label, such as *Before* and *After*. The page carries each picture inside itself, so it still opens with no internet. A tap on a picture leaves a note on it. A web address or a file outside the folder stops the build. A picture over 150 KB warns. A picture over 300 KB, or a page over 500 KB, stops the build, so every page fits in the Inbox: take only the visible part at phone width ([the review file](wiki/ux-principles.md#the-review-file)).
- **A plan that changes a screen you can open today shows a screenshot of it.** `/plan` opens the screen as you, takes a picture, and shows it as the *Before* above the sketch of the new screen. When the screen can not open, the plan says why.
- **Sketches use real words.** A screen sketch uses real labels and the app's parts, not gray bars. The rule that asked for low detail is gone.
- **After a build, one review page shows the changed screens.** Each screen shows *Live now* beside *Preview*, at phone width. You tap a picture to leave a note, then **Send notes**, or tap **Publish**, which asks *Goes live, can't be undone* first. This page takes the place of the pictures in chat ([the preview page](wiki/ux-principles.md#the-preview-page)).
- **A page shows only the buttons its link offers.** Before, *Build it* and *Build and publish* showed only when the link offered both. A plan page still offers both, so it looks as before.

**Updating.** Nothing to do. Plans you already have keep their pages until you change them.

## 45.0.0 — A week board for your tasks, and a personal daily

- **The Inbox opens on your week.** The app keeps the app owner's tasks by day and week, with a backlog. You tick, drag, move and delete them, and type a new one. Teammates get no board yet. A plan still opens from its link. The list of chat questions and the Schedules view are gone: a chat's question waits in that chat.
- **Each chat you open gets one to-do on today.** It moves to today each new day while the chat lives, and leaves the board, or is marked done on proof, when the chat closes.
- **`/daily` reads your settings file.** Each person has `.agents/daily/<name>.json`: what to read, places, and routines with their days. An optional `.agents/daily/team.json` adds routines for everyone. Each due routine starts one time per day in its own chat. Then you get one ordered list of today's tasks and the link to your week ([the daily routine](wiki/development/daily.md)).
- **The Daily chat keeps your chats going with background helpers.** When a chat stops, the Daily chat starts one helper with fresh context for that stop. It keeps the chat going, picks a safe choice, or leaves the question in its chat. The Daily chat posts nothing for these; ask it *what's going on?*.
- **Your own parts plug in.** A settings file can name add-on scripts that run at the morning and at each watch pass, and a guide with your own rules. `daily.mjs serve` runs the watch outside a chat if you want it as a service; WongStack installs none.

**Updating.** Your old daily steps files stop working. The update turns each line of `.claude/skills/daily/team.md` into a routine in `.agents/daily/team.json`, and each person's `people/<name>.md` into `.agents/daily/<name>.json`, then removes the old files. Reminders saved in memory are not moved: ask the Daily chat to add each one again. The app update adds the board's tables; tasks you already have stay.

## 44.23.0 — One task, one workspace

- **A finished task closes its own workspace.** In a Paseo workspace, when the change is live or the work is done and reported, the agent runs `/close` by itself, with no *Close this workspace?* question. Unsaved work stays saved. It does not close at a plan's review, during a build, on a blocker, a failed check, a declined publish or a question to you. A routine or app offer still comes first ([one task, one workspace](wiki/development/the-change-loop.md#one-task-one-workspace)).
- **A new task opens a new workspace.** Ask a chat for something that is not its task, and the agent opens a new workspace with a short brief and says `Opened: <title>`. A quick question about the chat's task stays, and *do it here* keeps a new task here.
- **`/ship` opens the work left, then closes.** In a Paseo workspace it opens each part you asked for that has no workspace yet, then runs `/close`. Elsewhere it asks the next step as before.

**Updating.** Nothing to do.

## 44.22.0 — Hidden Inbox items

- **A chat can put an item in the Inbox with no page.** `reply-link.mjs item` gives it a title, the first line of each message and its buttons; the same chat and title replaces it ([put an item with no page](wiki/development/reply-link-pages.md#put-an-item-with-no-page)).
- **A hidden item shows no card.** A tap on it, such as a Submit in a mini app, still reaches its chat.
- **A kept-open item stays open.** Each tap wakes the chat again and moves its close; when time runs out, the chat gets one stop message.
- **Publishing no longer stops when a spec has the change's name.** The check asks for the change by its kind.

**Updating.** Nothing to do. The app's database gets a new column at the next deploy.

## 44.21.0 — Each step says what it may change

- **Each step says what it may change, and every chat starts in plan.** Explore changes nothing in the repo; plan, and `/improve-code`, change only plans, wiki pages and schedules, so a plain *remind me every Monday* still just works; build, publish and any other step you type may change anything. Every step may still read, research, run the repo's tests and scripts, and try things in a throwaway folder. [What each step may change](wiki/development/the-change-loop.md#what-each-step-may-change) holds the table.
- **Only you move a chat past plan.** Code changes start when you type a step, tap *Build it* or *Build and publish* on a plan's page, or pick build or publish when the agent asks.
- **Explore goes and tries things.** Ask it to test something and it runs the code and reports the results before it offers a plan. New code for a try goes in the throwaway `.scratch/` folder, never in the repo. With no step named, *go test X* is research too, done before any plan.

**Updating.** Nothing to do.

## 44.20.0 — Each chat gets its own private link

- **Each chat has its own private link.** A key link, password link or private form from one chat stays open while another chat opens, waits on or closes its own. A chat's `/close` closes only its own link ([how private links work](wiki/development/browsing.md#how-private-links-work)).
- **In one chat, an unopened key link still gives way** to that chat's newer link, as before. Another chat's link never blocks it.
- **The computer still has one live view.** The browser has one screen, so a second view can't open. Its message names the chat that holds it, such as `A live view is already open in modest-toad.` ([live view](wiki/development/live-view.md#what-the-link-can-do)).
- **`wait` reads a result that lands as the link closes**, so it no longer says *No private link is open* in that short gap.

**Updating.** Nothing to do. A link open during the update keeps working until it closes.

## 44.19.1 — Agents write in Simplified Technical English

- **Agents write user-facing text in Simplified Technical English.** A new rule in `AGENTS.md` asks for ASD-STE100, best effort: one meaning per word, short sentences, active voice. Code, commands, names, quotations and prescribed text stay exact ([voice and tone](wiki/voice.md#voice-and-tone)).

**Updating.** Nothing to do.

## 44.19.0 — A saved login gets one try on a sibling subdomain

- **A saved login can try a sibling subdomain once.** Some sites, such as Jane booking pages, give each clinic its own subdomain and may keep one account across them. With `--main-domain`, a login saved for `clinic.janeapp.com` also types on `myodetox.janeapp.com`, which shares the main domain `janeapp.com`. The agent tries it once, since a repeat can lock the account ([saved browser logins](wiki/development/browsing.md#saved-browser-logins)).
- **Another main domain still gets nothing.** `janeapp.attacker.example` is not `janeapp.com`, so the login says `wrong-site` and types nothing. Without the flag, a login types only on its own site, as before.

**Updating.** Nothing to do.

## 44.18.0 — Saved logins work in sign-in boxes from another site

- **The page text says where a sign-in box from another site is.** Many sites put their sign-in box in a frame from another of their own sites, at the very end of the page text. The first line now says frame boxes are at the end and names each frame's site, and each frame's header names its site too ([saved browser logins](wiki/development/browsing.md#saved-browser-logins)).
- **A saved login types into a box in a frame, but only on its own site.** Before it types, the login checks the site of the frame holding each box, not only the page's address. A frame from another site, or one whose site can't be read, gets nothing, and the login says `wrong-site`.
- **A password typed into a frame stays hidden.** The login keeps a scrambled record of what it typed, so the box reads `[hidden]` even when the site shows the password as text. The record can't be turned back into the password.
- **Enter goes to the box the login typed into**, so a sign-in in a frame submits without a button.
- **A code page after the password is `next-step`, not `rejected`.** When the page stays but its password box is gone, the agent asks for the code in the chat ([login codes](wiki/development/login-codes.md)).
- **A selector that can't reach a frame says why.** It reads only the main page; the command now says to use the box's ref instead of showing a code error.
- **The browsing guide tries a frame's boxes and the saved login, or the password link, before a live view.** Its list of steps for you to finish moved to [its own page](wiki/development/finish-steps.md).

**Updating.** Nothing to do.

## 44.17.0 — Private links come in the last message

- **A private link comes in the agent's last message.** A password link, key link, private form or live view used to arrive between the agent's steps, where many chat apps hide text. The agent now starts waiting for the link and then ends its turn with the link on its own line ([how private links work](wiki/development/browsing.md#how-private-links-work)).
- **The link tool reminds the agent.** Right under `HANDOVER_LINK=`, `hand-over.mjs open` prints a `HANDOVER_SEND=` line telling the agent to end its turn with the link. It holds no part of the link or its key, and a link that fails to open prints neither line.

**Updating.** Nothing to do.

## 44.16.1 — A failed save says why

- **A save that fails where the project is kept says why.** Git used to show only an error number. Now it prints *The app could not finish this save (GitHub answered 403)*, or *could not be reached*, naming the place and never its own words or a key. The live app logs one `code_save_failed` line per failed save, and [the save page](wiki/stack/employee-project.md#what-the-app-takes-and-refuses) says what to do for each reason.
- **A screen-sharing link past its time limit closes at once.** A limit long past could wrap, in the browser's timer, to a wait of weeks, so the page stayed open.

**Updating.** Nothing to do.

## 44.16.0 — The plan prints in the chat

- **A finished plan prints in the chat, above its link.** The reply shows the plan's why, each change as a numbered point, and the choices assumed for you, so you can read it without opening the review page. Pictures the chat can't show become a pointer to the page. The page builder writes this copy from the same plan as the page, and only a reply that waits on your review prints it ([print the plan's link](.agents/skills/explore/references/asking-the-user.md#print-the-plans-link)).

**Updating.** Nothing to do.

## 44.15.5 — Scrolling a plan in a preview check

- **A preview check scrolls a plan in the inbox with the keyboard.** A tap on the plan's text, then `PageDown`, `ArrowUp` or `Home`, scrolls it; no script added to the sample plan is needed. [Mini apps](wiki/stack/mini-apps.md) says how.

**Updating.** Nothing to do.

## 44.15.4 — Only the app's bar comes back on a plan

- **Scrolling back up a plan no longer pushes it down.** Only the app's bar comes back, laid over the plan, so the line you were reading stays put. *Back* and where the plan came from show again when you reach the plan's top. Reading down still hides everything.

**Updating.** Nothing to do. A plan sent before the update brings both bars back on a scroll up, as before, until its chat rebuilds it.

## 44.15.3 — Two notes for checking previews

- **Checking a plan in the inbox.** The wiki now says how a preview check reaches a plan shown in the inbox: a tap at its place on the screen works, but scrolling needs a short script in the sample plan.
- **Checks kept for later.** A check whose steps hold any web address, even inside sample data, is not kept to rerun.

**Updating.** Nothing to do.

## 44.15.2 — A plan's section links jump inside the inbox

- **A section link scrolls the plan.** In the inbox, tapping *Why*, *Changes*, *Decisions* or *Notes* at the top of a plan used to blank it. Now the plan scrolls to that section and stays on the screen. A link to another page still opens in its own tab.
- **A real-browser check.** A test opens a plan in a sealed frame, as the inbox does, taps *Changes*, and fails if the plan leaves the frame or doesn't scroll.

**Updating.** Nothing to do. A plan sent before the update keeps the old links until its chat rebuilds it.

## 44.15.1 — The test line's delete can look like it failed

- **Deleting the old test line may end with an error, but the delete worked.** After removing the Worker, Cloudflare's tool can print an error asking for a permission to read your account's members. The test line is gone all the same; [the live line page](wiki/stack/live-line.md#its-own-worker) says how to check.

**Updating.** If you deleted your old test line and saw an error about reading memberships, check that the line is gone from the Workers list in your Cloudflare dashboard; you don't need a new permission. Nothing else to do.

## 44.15.0 — The inbox reads well on a phone

- **A question opened by its link shows as a question.** The daily's links used to show a question's raw code: braces, quote marks and `\n`. Now a question, an approval or a morning plan opened by its link shows the same card as the inbox, with its answers, the box for your own and *Send*. A plan still opens as its review page.
- **Long answers wrap.** Each answer grows to as many lines as it needs and stays inside its card and the screen.
- **A plan gets the whole screen while you read.** Scrolling down a plan hides the app's bar and *Back*; scrolling up brings them back. On every other page the app's bar now scrolls away with the page instead of staying pinned.
- **A phone-width check.** The app's tests now open the inbox in a real browser 390 px wide and fail if a long answer leaves its card. They use your computer's Chrome; with none, they're skipped on your computer and still run in CI.

**Updating.** Nothing to do. A plan sent before the update keeps its bars pinned until its chat rebuilds it.

## 44.14.0 — One live line, for the live app only

- **The test copy of your app has no live line.** Nothing real ever talked to the test line: your computer connects only to the live app. A preview's inbox now checks every few seconds instead of updating at once, and it never reaches the live line or a live computer.
- **A change to the line is tried on this computer, then on the live app.** Your computer runs the app and its line together; after publishing, a tap in the live inbox shows it working.
- **Setup makes no line.** It writes the live line's settings, and the first publish makes the line before the app. It still checks that no other project uses the line's name.

**Updating.** Publish 44.13.0, *The test copy may run without the live line*, first if your live app doesn't have it yet, or this update's first save fails a check. The update's setup step removes the test line from your app's settings files, keeping the rest. After you publish, delete the old test line from Cloudflare: in `app/`, run `npx wrangler delete --name <your-app>-line-staging`, with your app's Worker name. The delete can't be undone; it held only test state.

## 44.13.0 — The test copy may run without the live line

The check that keeps your test app apart from the live one now passes when the test app has no live line at all. It still fails when the test app points at the live line. Nothing you see changes; this clears the way for the next release, which takes the test app's line away.

**Updating.** Nothing to do. Publish this update before the next one.

## 44.12.0 — App changes get their preview link back

- **Every app change gets its own link again.** Since the live line arrived, saving an app change printed no preview link: Cloudflare makes none for an app that holds the line. The line now runs in a small app of its own beside yours, so your app gets its links back.
- **Nothing changes in how the line works.** Taps, the inbox and schedules behave as before. A change to the line itself shows on the shared test app, not on its own link.
- **Deploys stay safe.** The line's settings always come from your published version, never a change being tested, and a test link can only reach the test line.

**Updating.** The update makes two small Cloudflare Workers for the live line, one live and one for test links, and points your app's settings file, `app/wrangler.jsonc`, at them; it shows you the change first. Let setup's Cloudflare step run before the update is first saved, not just before it's published: it makes the two Workers, and even the first save's test link fails without them. If another project in your Cloudflare account already uses their names, the step leaves them alone and lists a step for you instead; don't save the update until that's settled. The line's old saved state inside your app is deleted, which can't be undone; your computer puts it back on its own when it reconnects, within seconds. Your schedules and inbox are untouched. Then publish the update as usual.

## 44.11.1 — How to test the live line

The live line's page now says how to test it against your test app from a script, and why the line must answer a goodbye.

**Updating.** Nothing to do.

## 44.11.0 — A live line to your computer, and schedules in the app

- **Taps reach your chat right away.** Your computer keeps one line open to your company app, connecting out the way a browser tab does. When you tap in the inbox, the app says *look now*, and your computer picks the tap up at once. Nothing opens a way into your computer: no open port and no webhook. If the line drops, your computer checks every 10 seconds, as before, until it reconnects.
- **The line can't tell your computer to do anything.** It only says *look now*. Your computer then asks for its work, signed in as you, and acts only on what it set up itself. Anything else is ignored and written in its log.
- **The inbox updates at once.** An open inbox joins the line, so a new card, *Sent* or *Didn't arrive* shows without waiting for a refresh.
- **A small background helper keeps the line.** It starts with the computer, runs as you, and warns when your Node is too old for its security fixes. Any chat restarts it if it stopped, and you can turn it off.
- **Your schedules, in your inbox.** A new *Schedules* view beside your agents lists the schedules you own: what each does, when it runs next, and how its last run went, with *Pause*, *Resume* and *Run now*. Only you see yours.
- **The app's clock starts new schedules.** At the due time your computer opens the schedule's chat from the instructions saved in your repo, only while they match what you approved. A run due while your computer is off starts once when it's back, if not too late, and otherwise shows as *Missed*. Your computer never starts one run twice, nor one schedule more often than every 10 minutes unless its record allows it, so even a broken-into app can't open chat after chat.
- **The morning check hears a chat stop in seconds.** Each chat says when it stops; the minute check stays as a backstop.

**Updating.** The update offers a small background helper, after asking: it starts with your computer and keeps your inbox and schedules instant. Say yes to install it with `node .claude/skills/hand-over/scripts/helper.mjs install`. The update also adds the line to your app's settings file, `app/wrangler.jsonc`, after showing you the change; it turns on at your next publish. Without it, everything works as before, by checking while a chat runs. Your existing Paseo schedules stay where they are and keep running; ask your assistant to move one to the app when you want it in your inbox's *Schedules* view.

## 44.10.4 — Plan taps reach their chat from every company app

- **One helper asks every app.** Your computer's inbox helper now asks each project's company app for the taps on its own items, and reports each result back to that app. Before, it asked only the app of the project that started it, so a tap on another project's plan was never picked up.
- **Closing goes to the right app too.** A plan, approval or form closes in the app that lists it.
- **One app you can't reach doesn't stop the rest.** Its items wait; the other apps' taps still arrive.

**Updating.** No step needed. The next plan opened on this computer replaces the helper already running, even one started by another project not yet updated.

## 44.10.3 — Checking a screen that only answers a person

- **The wiki says how a preview check opens a person-only screen.** The inbox, for one, refuses the checker's machine sign-in, so the check fills it with sample data in the browser, says so, and judges the screen the preview draws.

**Updating.** No step needed.

## 44.10.2 — New workspaces get a name you can read

- **Every new workspace gets a name in plain words.** A code-style name becomes words: `customer-brain-confidence` shows as *Customer brain confidence*. A workspace that picks up a saved plan takes the plan's title, not its short code.
- **A placeholder name is refused.** A name like *main*, *test* or *hello-world* opens nothing, and the agent picks one that says what the work is.
- **Agents open workspaces one way.** The instructions say every new workspace opens through the one helper that names it; one opened any other way shows its branch as its name.

**Updating.** No step needed. A workspace already open with a code-style name keeps it; rename it in Paseo if you like.

## 44.10.1 — A plan in the inbox fills the screen

- **The plan is the page.** A plan opened in the inbox now runs edge to edge and down to the bottom of the screen, under *Back* and its workspace name, with no box around it. Its *Send notes* and *Build it* bar sits on the screen's bottom edge, and only the plan scrolls. Notes, drawings opened full screen and the light and dark switch work as before.

**Updating.** No step needed.

## 44.10.0 — Ask for a change, get a plan to review

- **A request goes straight to a plan.** Ask for a change in plain words, and the assistant asks only what it must, then writes the plan. It no longer stops at *Plan it?* or says which step it is on. Typing `/explore` yourself still asks *Plan it?* before writing anything.
- **A finished plan ends with its link, not a question.** The reply sums up the plan, gives the link, and tells you to review it. You tap *Build it* or *Build and publish* on the page. When the page opens from its file, with no buttons, you say *build it* or *build and publish* in the chat.
- **Say something about a waiting plan, and it updates.** The assistant asks only what your message opens, updates the plan, and gives the new link, with no restart.
- **The morning chief of staff leaves plans to you.** It no longer builds a plan from an agent it watches. The plan waits under *Needs you* in your inbox, or as a link in the daily chat.

**Updating.** No step needed.

## 44.9.3 — A plan leaves the inbox once you send notes

- **A plan leaves once the chat has your answer.** Send notes, *Build it* or *Build and publish*, and the plan leaves *Needs you* as soon as the chat gets it, the way an answered question does. Before, it stayed there as if it still waited on you. A send that doesn't arrive keeps the plan, so you can try again.
- **The updated plan comes back.** Once the chat has made your changes and rebuilt the plan, the new version shows under *Needs you* again, at a new link the chat gives you.

**Updating.** No step needed. The next plan opened on this computer replaces the inbox's helper still running from older code.

## 44.9.2 — Daily's inbox works from every workspace

- **Every workspace uses this computer's sign-in.** A workspace's copy of the project finds the sign-in its main copy uses, so plan cards, questions and approvals reach your inbox with no extra login. A sign-in made before this update works too; one for another app is never used.
- **A brief written as a list opens its workspace.** A brief that starts with a list dash opens its agent's own workspace, instead of being refused.

**Updating.** No step needed.

## 44.9.1 — Page sends arrive as your own message

- **A page's send shows as yours.** Notes, *Build it*, a form's answers and an inbox tap reach the chat as your own message, the same as if you typed them. Before, they showed under the name of whichever chat first opened a page on this computer.

**Updating.** No step needed. The next page to open replaces the page server still running from older code, and every open link keeps its address. The inbox's helper is replaced the same way the next time a plan goes to the inbox.

## 44.9.0 — People who can push on GitHub can open previews

- **Push rights on GitHub open previews.** Every 15 minutes, and whenever Access opens, the live app reads who can push to the project and lets them sign in to previews. Never the live app. Take their push rights away, and within 15 minutes they leave the previews' sign-in list and their preview sessions end.
- **The app finds their email itself** from their GitHub profile or their own commits in the project. When neither has one, Access lists them under People as *Needs an email*, and you type it once.
- **A preview opens every app for a signed-in person outside its practice list**, with nothing to manage. Practice people keep exactly what the list gives them.
- **A project kept in Cloudflare, or with no GitHub key, works as before.** Access says what's missing.

**Updating.** Publish the update. Nothing else is needed when the app already holds the project's GitHub key; otherwise Access says which step is left. Your app's settings file gains a 15-minute schedule on the live app and an empty one on previews: the sync plan shows both lines to add.

## 44.8.0 — The chief hands off big tasks by itself

- **The daily chat stays free for you.** After `/daily`, the chief of staff answers quick things itself: a question, a reminder, where its agents stand, a quick lookup. A bigger task, one that edits files, takes several steps, or needs more than a few minutes, goes to its own workspace without you asking. It says `Handed to its own workspace: <title>` and watches it like any agent it starts.
- **Say *do it here* to keep a task in the chat**, with the ask or right after it was handed off. Right after, the chief closes the workspace it just opened, so the task never runs twice. Where your chat app can't open a workspace, the task runs in the chat as before.

**Updating.** No step needed.

## 44.7.0 — One inbox for your agents, planned before they work

- **The inbox is a list of your agents.** One card per agent, in three groups: *Needs you* when anything waits on your answer, *Working* with its latest step and the chief's last action, and *Done* with the proof the chief checked. Questions, approvals, plans and private links sit inside their agent's card.
- **Morning agents plan before they work.** Each agent `/daily` opens in the morning reads, writes a short plan, and stops. Once the plans are in, or 15 minutes after the first, each waits in the inbox as a card on *Go*: flip any to *Not today*, answer its questions, add a note, and tap *Start N agents*.
- **Not today closes the agent's workspace.** A one-off task comes back as tomorrow's reminder.
- **Tasks you hand the daily chat later start at once**, with no plan first.
- **Without the inbox, the daily chat asks** which agents go today, in one question.

**Updating.** No step needed. *Done* cards clear when the next day's `/daily` starts watching.

## 44.6.1 — A preview check signs in as you for a per-person app

- **A preview check can reach a per-person app**, such as the inbox, by signing in as you; the Cloudflare Access page says how.

**Updating.** No step needed.

## 44.6.0 — Every private link and form listed in your inbox

- **Private links wait in your inbox.** A key, password, card or form link, and a live view, shows under *Needs you* until it closes. *Open* opens it in a new tab. The app holds only its address, kind, title and closing time: never what you type, a username, or a note, so a password link opened there asks for the username.
- **Forms opened for you show there too**, beside the plan links already in the inbox.
- **Type your own answer on any decision.** Each question and approval has one box under its choices; what you type is the answer, in place of the old note. A question that allows several answers has tick boxes, sent together with your words.
- **Links in a question open in a new tab**, without picking a choice.
- **A question answered in its own chat leaves the inbox.** The daily chief of staff spots it at its next check and says *Answered in its chat*.

**Updating.** No step needed. Links show in the inbox once this computer is signed in to the company app. A note you started on a decision before the update is dropped; type it again in the answer box.

## 44.5.1 — A check never clears a signed-in browser

- **Browser checks keep your sign-ins.** The browsing page now says a helper that needs a clean browser for a test makes a throwaway profile and deletes it, and never clears the cookies of a browser that holds your sign-ins, because that logs you out of every site for good.

**Updating.** Nothing to do.

## 44.5.0 — Tidy two inbox display details

- **A plan in the inbox has one light and dark switch.** The app's own switch now changes the plan's page too, in place, with your notes kept, and the page opens in the app's look. The review page hides its own switch inside the inbox; opened from its private link, it keeps it.
- **A long approval's top line wraps on a phone.** Its title and workspace run onto a second line instead of ending in "…".

**Updating.** No step needed. Plans written before this update still show their own switch in the inbox.

## 44.4.0 — One inbox for plans to review and decisions waiting on you

- **One page lists what waits on you.** The new Inbox app, at `/apps/inbox/` in your company app, shows *Needs you* questions, *Approvals* and *Plans to review*, each for the person signed in. It refreshes while open. Questions and approvals work like a decisions page: tap a choice on each card, add a note if you like, then one *Send* passes on every answer you picked. Picks and notes stay on that device until you send them, and a computer has keys for each step.
- **A plan's link opens in the inbox.** When your computer is signed in to the company app, a new plan opens there, behind your company sign-in, with no tunnel. Otherwise its link works as before.
- **A tap reaches the chat once your computer takes it.** The inbox shows *Waiting…*, *Waiting for your computer* while it's off, *Sending…*, then *Sent*. You can cancel a tap until your computer takes it, one left when its item closes is never sent, and none is sent twice.
- **The daily chief of staff asks there too.** Its approvals and questions wait in the inbox with one line in the chat; an answer typed in the chat still works.
- **Plan, key, password and form links stay open 24 hours**, not 8; the live view keeps 8. A private page that closes on another day says so: *Open until 5:30 AM tomorrow*.
- **Keys, passwords and cards never go to the inbox.** Their private links stay as they are.

**Updating.** No step needed. Publishing adds the inbox's table to your app's database. Plans open in the inbox once this computer is signed in to the company app; until then, links open as before. Teammates don't get the Inbox app on their own: to let one use it, open Access and tick *Inbox* for them or their role. Until then, their plans open at a link as before.

## 44.3.0 — MCP servers go through the app

- **An MCP server goes through the app, called only when a task needs it.** The app holds the server's address and key, and a chat runs one short command when it needs the service. A server connected straight to a chat loads all its tool descriptions into every chat, so it never goes in a chat's own settings.
- **Each call counts as a look-up or a change, by its tool.** Opening the session, listing tools and the tools named as look-ups need *Read*. Any other tool, including one the service adds later, needs *Read & write*.
- **One command works for every MCP server.** `services` shows how to list an MCP service's tools, and `node scripts/company-api.mjs mcp <key> tools` lists them; `mcp <key> tool <name>` runs one.
- **A public service needs no key.** It is set up with no secret and still goes through the app, so people's levels still apply.

**Updating.** Nothing to do. An MCP server already in a chat's own settings keeps working; to move it, ask your assistant to set it up through the app.

## 44.2.0 — Memory guards hold against crafted searches, old keys and future dates

- **A search can't reach notes you aren't allowed to see.** However a teammate writes a memory search, it looks only through shared team notes and their own. Before, a hand-written search could probe, word by word, what someone else's private notes said.
- **Your start-of-chat summary shows only your own background run.** Its run line is one short line within the summary's size, and a broken run record is left out instead of blanking the summary. When your next memory tidy-up is due is counted from your own runs too. A teammate's own memory lookups see only their own runs.
- **The setup key stops once the app has a sign-in.** The memory store refuses the key an open app keeps in `.env` as soon as the app is private, and rerunning setup after adding the card turns it off and removes it.
- **A note's date is the date it was saved.** A teammate or a cloud schedule can't date a note in the future; a re-tagged note keeps its earlier date. The wiki tidy-up also ignores a record of its last run that is dated ahead or claims to have read later notes.

**Updating.** Before publishing, the admin runs `node .claude/skills/memory/scripts/memory.mjs migrate` once: it records who wrote each background run. Runs saved before it reach no one, so everyone's summary, a cloud schedule's too, shows no run line until their next background run. Skip it and memory still searches and saves, but chats start without their summary and background runs aren't recorded until it runs. If memory still used an old key on a private app, it now asks for the company sign-in; `memory.mjs migrate-people` gives notes still waiting to their people.

## 44.1.0 — Branch code never holds the deploy key

- **A saved branch can't reach your Cloudflare deploy key.** On GitHub, the app's deploy now runs in two jobs. The first installs, tests and builds the branch with no key. The second uses your published branch's own scripts and tools, installed with their install scripts off, takes in only the built files, and deploys with the key. The same goes for the check runner on a project kept in Cloudflare.
- **The key has a new name, so older branches can't reach it either.** A branch started before this update carries the old deploy steps, which look for the key under its old name. That old copy is deleted.
- **A preview stays on its own staging app.** The deploy refuses a build that names any app but your staging one, claims a web address, runs a command of its own, uses any database but your staging one, or reads a file from outside the project. A change that adds a database previews once published.
- **The live deploy gets the same checks.** It refuses a build that runs a command of its own, reads a file from outside the project, or uses a database or web address your published settings don't. It keeps your published settings and database changes.
- **A fork's pull request only builds.** Even one from a branch named `main`, it never deploys.
- **A change to the deploy scripts shows once published.** Its preview runs the published scripts.
- **Anyone who can edit a workflow on GitHub can still reach the key.** Give a teammate the app's save access, not GitHub write access.

**Updating.** While it builds this update, before publishing, your assistant runs setup's deploy key step once. It gives the key a new value under its new name, then deletes the old copy. Deleting it can't be undone. From then until the update is published, the live app doesn't update. This update's own preview runs your old published scripts, so it previews only once it is published; after that, every change previews as before.

## 44.0.2 — Keys and passwords go only to their own site

- **A saved password is typed only on its own site.** Before typing a saved login, the assistant's browser checks the page is on the site the login was saved for, or one under it, as `login.netflix.com` sits under `netflix.com`. It checks again right before the password, so a page that jumps elsewhere after the email gets nothing more. On any other site it types nothing and says *wrong site*, and you get the password link for the page's real site instead.
- **Checking a preview sends its access pass only to your own site.** The pass that opens your previews goes only to a secure address on your own app's site: the live address, and the staging and preview addresses Cloudflare gives your account. Any other address is checked without it, and the report says the key was not sent. A login wall there is reported as *not your site*, and no new key is made for it.
- **The key reaches only the preview itself.** A font or script a page loads from another site no longer gets it, and nor does a request check naming another site's address.
- **Only a deploy app's comment names the preview.** Finding the preview from pull request comments now reads only comments posted by an installed app, such as Cloudflare's or Vercel's deploy bot, never a person's. Every way of finding it takes only a secure (`https`) address.
- `browse.mjs login` can print `BROWSE_LOGIN=wrong-site`; `verify-staging.sh run` can print `ACCESS=withheld` and `BLOCK=not-own-site`.

**Updating.** Nothing to do by hand. A preview announced only by a person's comment is no longer found; one announced by a deploy, a status, or a check still is. A copy with no recorded live address now checks previews without the access key; setting up the memory store with `/wong-sync` records one.

## 44.0.1 — Recover a preview whose staging rebuild was cut off

- **A preview that says *Access unavailable* everywhere after a walk** had its staging rebuild cut off. The [D1 pipeline page](wiki/stack/d1-pipeline.md#seeded-staging-production-untouched) now says to run the reset again.

## 44.0.0 — Previews get their own sign-in and keys

- **A preview can't act as the live app.** Previews run changes nobody has published yet, so they now have their own private app. A sign-in made on a preview no longer opens the live app, its memory or its keys. The same people sign in to both: when you add or remove someone in Access, both lists change together.
- **Previews hold only their own keys.** The live app's keys no longer reach previews. Previews load only `app/.dev.vars.staging`, for test keys such as a payment test key; with no such file they hold none, and the save names what they lack. A file that copies a live key's value, or names a live-app-only key, is refused.
- **Saving changes and Cloudflare look-ups are live-app only.** Access on a preview shows *Live app only* for Project code and Cloudflare, and a business key a preview lacks says *Not on previews yet*.
- **The preview checker has its own pass,** saved as `CF_ACCESS_STAGING_CLIENT_ID` and `CF_ACCESS_STAGING_CLIENT_SECRET` in `.env`. The live checker no longer opens previews.
- **A preview still on the live app's sign-in stops publishing.** The live app keeps publishing, with a warning that names the step below.

**Updating.** Three steps, in this order. First publish the update: the live app publishes as before, and previews pause. Then run setup's Access step once, as [Finish Access setup](wiki/stack/employee-access.md#finish-access-setup) says. It makes the previews' own private app with your people and login methods on it, and moves previews onto it. It leaves previews holding only the test keys in `app/.dev.vars.staging`, none without that file; the live app keeps all its keys. Then publish the settings change the step made, and previews come back. Run the step after the update is live, not before: the step changes the live app's key for managing people, and the old live app can't read the new one. Until the step runs, saving a key fills the live app and leaves previews as they are. The keys previews held were open to unpublished changes, and preview links made before keep their copies until each key changes: rotate your GitHub key, and every business key previews held, which the step's report names. The step changes the read-only Cloudflare key itself.

## 43.20.1 — Note how Paseo opens a saved branch

- **The tools page says how a new workspace on a saved branch starts.** Paseo uses the branch already on your computer and runs that branch's own setup without asking, which is why a teammate's change is reviewed before it opens.

**Updating.** Nothing to do by hand.

## 43.20.0 — Picking up a teammate's change asks first

- **You see a teammate's work before it runs.** When `/continue` picks up a saved change that holds work this computer has never had, it shows the files that work changes, code first, and asks. Nothing switches, and nothing from it runs, until you say yes. Before, a teammate's saved change could run its own code as you the moment you picked it up.
- **A yes covers what you saw.** If the teammate saves more after you looked, you're shown the new part and asked again. After a yes, the assistant recaps the change and asks before building it, since building runs the change's own tests.
- **A new workspace asks the same way.** Opening someone else's change in a new workspace needs the same yes, and the workspace starts at exactly what you saw.
- **Names don't count.** Anyone can type your email onto their work, so the check asks about anything new to this computer, your own work from another computer included, once.
- New `continue/scripts/pickup.mjs` does the switch; `workspace.mjs open --checkout` takes `--reviewed <commit>`.

**Updating.** Nothing to do by hand. The first time you pick up each teammate's change, the assistant shows it and asks.

## 43.19.1 — A removed person is blocked before Access setup finishes

- **Removed means blocked at once, even before setup finishes.** On a live app whose Access setup isn't finished, a person you remove is now refused on their next app page, app request or memory request. Before, they kept every app until setup finished. Everyone else still keeps every app until then, and adding them back gives every app back.
- **The remove box says what waits.** Before setup finishes, it says they leave the sign-in list, and everyone is signed out, once Access setup finishes. After setup, it reads as before.

**Updating.** Nothing to do by hand.

## 43.19.0 — Run each person's day with /daily, a chief of staff that keeps agents moving

- **One command starts the day.** Type `/daily`: the assistant checks who you are from your company sign-in, runs the steps the whole team shares, then your own, and replies with what it did and what is left for today.
- **Signed out, it asks you to sign in first.** It shows the sign-in link, waits, and carries on once you are in. It runs no step under a guessed name. Without the company app, it uses your git email and says so.
- **You teach it as you go.** Say *add checking yesterday's orders to my daily*: it adds the step to your own list, shows it, and saves it like any other edit. The team's steps change only with the owner's review. A new person gets the team's steps and an offer to start their own.
- **A long step gets its own workspace where your chat app allows it.** Mark a step `(own workspace)` and it opens apart, once a day: a second `/daily` opens nothing twice. Elsewhere it runs in the chat.
- **It keeps your reminders.** Say *remind me Friday to call Kim back*: it saves a private note teammates never see, with no edit to save. Each `/daily` lists what's due today or overdue, with work you left open, until you say it's done.
- **The daily chat stays on as your chief of staff.** For up to 10 hours it watches each agent it started and each chat you hand it, and no other. When one stops, it replies *keep going* itself, picks a safe recommended answer itself, or tells you at once, and shows each thing it did as one line. Ask it to start a task, watch a chat, or say where everything stands.
- **It never approves a risky step alone.** Sending, paying, publishing, merging, deleting or signing up waits on one approval list you clear in a single answer. After five replies in a row to one agent with no word from you, the next stop comes to you.
- **Done means checked.** An agent's *done* reaches you only with proof the chief looked at: a link that opens, checks that passed, or the file it made.
- **Updates never touch your steps.** The team's file and each person's file belong to your install; an update brings the new `/daily` only.

**Updating.** Nothing to do. To give everyone a first shared step, ask the assistant to *add a team step to /daily*, such as *check yesterday's orders*; the owner reviews it before it saves. [The daily routine](wiki/development/daily.md) shows a step's shape.

## 43.18.2 — The browser hides typed passwords and cards

- **The assistant never sees a password you saved, even on a failed login.** When a site turns a login down, the password stays in its box. The assistant's view of the page now shows that box as `[hidden]`, not the password.
- **Cards and codes too.** A card number, expiry, security code, PIN, or one-time code still sitting in a box reads as `[hidden]`. An empty box, and every other box, reads as before.
- **It stays hidden when the site shows it.** A password typed from your saved logins stays hidden after the site's *show password* button turns it into plain text.
- **A very long page reads once, start to end.** It used to come back in pieces with its end repeated, and a box cut between two pieces could show part of what it held.

**Updating.** Nothing to do by hand.

## 43.18.1 — The browser types into the right box

- **Your answers land in the box you meant.** When a payment box inside a page has boxes with the same names as the page's own, such as *Email* and *Full name*, the assistant's browser now labels each one for itself. Before, your email and name could land in the payment box and tick its *Save my information* for you.
- **When it can't tell them apart, it doesn't guess.** Those boxes get no label, and the assistant reaches them another way.
- **A tick box that won't tick gets the keyboard.** After clicking a tick box, a round choice, or a switch, the assistant checks it changed. If not, it presses Space on it, as you would; if it still didn't change, the assistant hears so, instead of a quiet *done*. Ticking *I agree* still needs your yes first.

**Updating.** Nothing to do by hand.

## 43.18.0 — A payment form that never calls a slow payment refused

- **A slow site isn't a refusal.** If the site hasn't answered a minute after the private form presses Pay, your phone says *Sent, waiting for the site* and *Don't pay again*, and so does your chat. The form keeps watching for ten more minutes, then your chat says how it went, *Sent* included.
- **Not accepted means the site kept its page.** The form says *Not accepted* only when nothing was pressed, or the card page stayed put for the whole watch. It no longer says "nothing is sent again", which read as "you weren't charged".
- **Card boxes are emptied only when it's safe.** Never while the site may still be paying, and never on a page that moved on.
- **You see each step.** While it sends: *Typing your details… Pressing Pay… Waiting for the site…*
- **Faster to hear back.** The form checks for the site's answer four times as often, and its minute starts when it presses Pay.
- **A timing record.** Each send notes how long each step took and what ended each link, in `~/.wong-stack/hand-over/timings.jsonl`, never what you typed.
- `hand-over.mjs wait` can print `HANDOVER_RESULT=unconfirmed` with `HANDOVER_WATCHING=10`; a second `wait` prints the final result.

**Updating.** Nothing to do by hand.

## 43.17.0 — Show the browser when a login is stuck

- **No API? The assistant uses its browser.** When no saved key or company action can do a task on a website, the assistant does it in its browser as you, without being asked, instead of sending you steps first.
- **A stuck login shows you the browser.** When a login keeps reloading, or sits with no error and no check, you get the same private link a robot check gets: it shows the assistant's browser, and you sign in there yourself. A saved login, the password link, and a code from your email still come first. A password you type there isn't saved.
- **One ask for email and password.** When a site asks for your email on one page and your password on the next, the password link asks for both at once. The password is optional there, since some of those sites send a code instead. Leave it blank and the site does want one? The link comes back for the password only.
- **Steps are only steps.** When you do get steps to finish something yourself, you get one line on what stopped it, the numbered steps, and what to tell the assistant after. Nothing else.

**Updating.** Nothing to do by hand.

## 43.16.1 — The code lookup follows shared-code shortcuts

- **Shared code's shortcut links now show.** When a folder of shared code has no settings of its own, the lookup reads the settings of the apps that list it as theirs, so its `@/` links count. On one private repo that's 2,302 more links, nearly all of its shared app code. Settings that build on another settings file get that file's shortcuts too.

**Updating.** Nothing to do by hand.

## 43.16.0 — Cards are never saved

- **The private form saves nothing.** The *Save for next time* tick is gone. You type your card through the private form for every payment, and it isn't kept on the computer.
- **Every payment asks for the private form.** The chat no longer offers *Pay with your card ending 4242?*; it asks whether you're ready and sends the form.
- **Everyday answers still save.** After you give an email, name, address, or phone in the chat, the assistant still asks once whether to keep them, and next time asks *Use 1 Main St?* before typing them.
- **A card saved before this update is deleted** the first time saved details are read. You type it again next time.
- `hand-over.mjs fill` and its `--use` flag are removed; `wait` no longer prints `HANDOVER_SAVED_HINT`.

**Updating.** Run `node .claude/skills/hand-over/scripts/details.mjs list` once. It deletes any saved card and lists the everyday answers that stay.

## 43.15.0 — The lookup lists the code that uses a file

- **Looking up a file or folder now lists the code that uses it.** Below the pages that link to it, the lookup shows each file that loads its functions and uses them, with line numbers — including through the `.claude` shortcut folder, a file that passes it on, or a folder shortcut your repo's own settings define. A file that only has its own function of the same name doesn't count. The list is read fresh on each call and still prints when memory is offline.
- **Looking up a spec or wiki page lands on its own subject.** A page listed among a subject's docs now matches that subject, not only the folder that holds it, and every lookup prints the subject's code folders, so a spec and its code find each other in one step.

**Updating.** Nothing to do by hand.

## 43.14.0 — See the page, and save what you fill

- **A private form shows the site's page.** One picture, taken before you type anything, so you see what you are paying or signing into. Tap it to open it full screen, then pinch or use + and − to zoom and drag to move around.
- **A login link for one site shows that site's login page too**, when the assistant's browser is on it. On every login link, the form now comes first and the export box sits under it.
- **Save a card for next time.** Tick *Save for next time* on the private form; once the site accepts the card, it stays on your computer. Next time the chat asks *Pay with your card ending 4242?* and one tap pays. The assistant only ever sees *card ending 4242*. Say *forget my card* to delete it.
- **Keep everyday answers too.** After you give an email, name, address, or phone for a form, the assistant asks once whether to keep them.

**Updating.** Nothing to do by hand. Saved cards and answers sit in `~/.wong-stack/details.json` on the computer the assistant runs on, readable only by your user, beside your saved logins.

## 43.13.2 — Reading CI failures

- **The wiki explains a run that fails before any step.** Its workflow file doesn't load; the page shows the usual cause and how to check a file before saving.
- **Waiting out a Cloudflare outage:** rerun once the login check passes twice in a row, since one answer can succeed mid-outage.
- **The wiki shows how to see where GitHub minutes go**, per workflow and per repo.

**Updating.** Nothing to do by hand.

## 43.13.1 — What a Cloudflare outage looks like in a deploy

- **The Cloudflare Access page explains one confusing deploy error.** `private-access: Unexpected token '<'` means Cloudflare itself is down, not that your setup broke: check its status page and rerun the deploy once it clears.

**Updating.** Nothing to do by hand.

## 43.13.0 — Tests don't run twice

- **Code that already passed isn't tested again when it goes live.** When a change goes live and its files are exactly what passed on its branch, the test check passes in seconds and names the pull request it trusted. When anything differs, such as another change going live first, or the check can't tell, the tests run as before. The app still deploys every time.
- **This saves GitHub minutes.** About 6 in 10 changes go live unchanged, so each skips a full test run.

**Updating.** If your deploy step runs its own lint or tests, remove them, because the test check already runs them. Keep any other edit there.

## 43.12.1 — A plan's tables stay in their step

- **A table cut off from its step by a blank line no longer shows as a run of pipes.** Before, it fell out of its step on the plan page as plain text. Now the page build stops and names the line, so the assistant moves the table back under its step and you see a real table.

**Updating.** Nothing to do by hand.

## 43.12.0 — Screens drawn as pictures

- **A plan's screen sketches are now real pictures.** The assistant draws boxes, buttons, and shading instead of typing them out of line characters, so nothing comes out crooked. Sketches use the page's own colors, so they look right in light and dark mode. They open full screen, zoom, and take a note like flow pictures do.
- **A table on a plan page is a real table**, and you can leave a note on one row.
- **A sketch that could do harm never reaches the page.** Anything beyond simple shapes and text, such as a script, a link, or an outside image, stops the page build and names the line; the last good page stays.
- **Flows stay as they were.** Small listings such as a file list, and drawings in chat, stay plain text. Older plans' pages still build.

## 43.11.0 — A second look before the preview

- **A second agent reads every finished build before you see the preview.** It starts fresh, with none of the builder's reasoning, and checks the changes against the plan: bugs, missing or weak tests, and work the plan didn't ask for. What it finds goes back to a builder, at most twice, and the report says what was found and fixed.
- **One rule decides what the agent fixes alone and what comes to you.** It fixes what the plan already settles: a broken plan step, a failing check, or a bug the reviewer found. It asks you when a fix goes outside the plan, would weaken a check, can't be undone or is risky, still fails after two tries, or when the builder and reviewer disagree. You get one plain question with a recommended answer.
- **Building, saving and the preview check follow the same rule**, so a problem gets the same treatment wherever it turns up.
- **A reviewer can't quietly stop early.** Like the builder, it is sent back once if it stops without its short report.

**Updating.** Nothing to do by hand. Each build takes one more agent run.

## 43.10.0 — Cheapest place first, and a hook for repeat mistakes

- **A building helper can't quietly stop early.** When the helper building a change stops without its short report, it's sent back once: wait for anything still running, then report. Its next stop always goes through, so it never gets stuck. Every other stop passes untouched. This works in Claude Code and in Codex.
- **One list says where new guidance goes, cheapest first.** The page that explains WongStack's parts now orders it: a page or skill opened only when needed, then a script or a check, a helper, a hook, and always-loaded text last. A line added to always-loaded text is paid for with a line cut.
- **Hooks fit one kind of mistake.** Written rules still handle judgment calls. A hook is for a mechanical mistake that keeps happening in the chat, when a script can spot it in the moment. `/improve-code` can now plan one for a mistake no file shows.

**Updating.** Codex may ask once to trust the new hook; say yes. If you changed your hook files, the update adds the new entry beside yours.

## 43.9.0 — Ask next steps with the question box

- **A typed list of choices gets sent back.** When a reply in Claude Code ends with a question and a short list of options, and the question box wasn't used, the assistant is sent back once to ask with the box. You may see the typed list once, with the box below it. Normal reports aren't touched: tried on 1,762 past replies that didn't use the box, it flagged 25, all real slips.
- **A reminder after a long chat is shortened.** When Claude Code shortens a long conversation to keep going, one line about the question box is added back.
- **The instructions say "ask with the question box".** The closing lines of building, saving, publishing and checking now say it, and the example question looks like a box, not a typed list. A preview check still writes its open items into the note on the change, but in chat it asks with the box.

**Updating.** The update adds two small Claude Code hooks to your project settings: one checks how each reply ends, the other adds the reminder line. Your own hooks stay. Codex is unchanged.

## 43.8.0 — A light and dark switch on every page

- **A sun or moon button sits in the top right of every page.** In the app it's at the right of the top bar, beside *Sign out*, on Home and every mini app. On a plan's review page and the private key, password, form, and live view pages it's in the top right corner.
- **Pages still start light; one tap turns them dark.** The page switches at once, with no reload. Your browser remembers the choice, so the next page you open on that site starts the same way. Your device's own light or dark setting doesn't change it.
- **Dark uses the app's own dark colours**, kept beside the light ones in the app's one stylesheet, so the review and private pages turn the same dark. Red still marks only a problem.

**Updating.** If you changed the app's colours in `app/src/index.css`, add your own dark colours as a `.dark` block right after the light `:root` block; without one, the dark look uses plain near-black and greys. A plan page already open gets the switch at its next save.

## 43.7.0 — One calm look on every page

- **Every page takes the app's colours.** The plan review page and the private key, password, and form pages now use the app's black, white, and soft greys. Red marks only a problem.
- **Every page stays light**, the app included, even when your device is set to dark.
- **The plan review page looks like the app.** A plain background, white cards, rounded buttons, and quiet section labels. The three bottom buttons stay where they are: *Send notes* is filled, *Build it* and *Build and publish* are outlined. Adding a note opens a box with a clear shadow, so it plainly sits on top of the page.
- **The private pages lose the blue.** The *Private link* label is a small grey tag with its lock. Steps, fields, and *Save and continue* match the app's, and a saved key shows a black or white tick.
- **A closed link shows a small card**, not bare text.
- **Loading shows the shape of what's coming.** While Home, an app, Access, the assistant steps, or the key page wait, soft grey blocks shaped like the result stand in, not a line of text. A screen reader still hears that it's loading, and the blocks hold still if you turn motion off.
- **The app gets a light polish.** Headings are a touch lighter, the top bar is slimmer and softly see-through, and text renders smoother. Nothing moves.

**Updating.** If you changed the app's colours in `app/src/index.css`, the review and private pages now wear them too. Keep its colours as one plain `:root` block, or the checks fail. If you relied on the app turning dark with your device, it now stays light: the update removes the dark colours from `app/src/index.css`, and the pages ignore any left behind. A plan page already open keeps its old look until its next save rebuilds it.

## 43.6.0 — The API spec names each service and its guide

- **Opening one action tells a chat what each service is for.** It shows each service the action uses with its purpose line and a link to that service's own API guide. The helper adds the service's notes page in your wiki, and says whether it exists yet. A chat that goes straight to an action no longer needs the services list first.
- **The app's API description groups actions by service.** Each service shows once, with its purpose and guide link, above its actions. A service's own look-up and change actions also link the guide. Someone who can't use a service doesn't see its group.
- **The description opens with where to start**: search, open one action before calling it, every error's shape, and check a timed-out change before repeating it.

**Updating.** Nothing to do. A service with no guide link shows none.

## 43.5.0 — Every key-based service in one list, with short answers

- **A chat sees every service it can use in one short list.** `services` lists each saved key you hold a level for, with a line on what it's for and whether it's ready. Keys you'd need access for show as one count. The always-read instructions now start every outside service here, so a chat no longer reads business keys from a file on your computer.
- **Search, open one, and get short answers.** A search prints one line per match, across the app's own actions and keys used directly. A long answer shows its first part in the chat and is saved whole to a private file the chat can read, so one big list can't fill the chat.
- **Each key says what it's for.** Every key in the app's key list has a one-line purpose, and a key used directly also links its service's API guide. The checks fail on a key without them. Each key-based service also gets a notes page in your wiki, made by the first chat that uses it, where chats write down the calls they worked out.
- **A Services view in Access.** Beside People and Roles, the owner and Admins see every saved key, what it's for, and whether it's saved, never its value. A teammate doesn't see it.

**Updating.** Add a one-line purpose to each key your install added to the app's key list, and a link to the service's API guide for any key used directly: the checks fail until each has one, and the assistant can write them from each service's help pages. If a script of yours reads a long answer from the action helper (`company-api.mjs call`), add `--full` so it still gets the whole answer; short answers are unchanged. There is no new secret and no setup step.

## 43.4.0 — Friendlier private pages

- **The page where you paste a key reads as a short guided task.** It opens with a small *Private link* label, the key's name, one line from your assistant saying what the key is for, and a line saying the key never goes into the chat. The steps sit in numbered circles: the button to the service is step 1, and the paste box is the last step, *Paste it here*. The test line says *We'll check it with api.stripe.com*.
- **Clear good news, and a kind no.** A key that works gets a green tick. With several keys, each sits in its own card and the page counts how many are saved. When every key is in, the page shows a big tick and *All set*. A key the service turns down says so, with what to do next, and keeps *Save anyway*.
- **No code names.** A key your assistant gave no guide for shows a readable name, such as *Maps API key*, with the code name small underneath.
- **A gentler clock and a softer way out.** The key page and the private form show when they close, such as *Open until 1:30 PM*, and count minutes only in the last ten. *Close without continuing* and *Close without sending* are now *Not now*; it still closes the link, and your assistant hears it.
- **The password page and the private form match.** Same label, colours, and buttons, with the privacy line at the top. The password page says *assistant*, not *agent*.
- **Guides gain a `why` line**, up to 140 characters on one line: what the assistant will do with the key.

**Updating.** Nothing to do. Nothing the pages save or send changes.

## 43.3.0 — Plan pages draw flows as pictures

- **A plan's steps, states, and back-and-forth flows show as clean pictures.** The plan writes a flow as a short Mermaid diagram, and the review page shows it laid out for you, with no crooked boxes. The picture is made when the page is built, so the page still works offline, from a clone, on a laptop or a phone.
- **Screens, tables, and before-and-after sketches stay text drawings**, and drawings in chat stay text, because chat can't show a picture.
- **A note on a picture names the picture.** Tap the picture full screen to note it; the copied note says *Change #1, picture 1*.
- **A mistake in a picture says where, in one line.** The build stops, names the item, the picture, and the line, and the last good page stays. A label that only mentions a link word, such as `src=x`, still draws.

**Updating.** Nothing to do. Plans already written keep their text drawings and look the same.

## 43.2.1 — Every link in the chat

- **Every link you need sits in the chat message, on its own line.** Before, a pull request, key link, or private form sometimes landed inside a question box, where it can't be clicked, or only in the assistant's hidden reasoning, where nobody sees it. A choice may still point at the link above it, such as *Review the plan*, but never repeats the address.

**Updating.** Nothing to do.

## 43.2.0 — A clear invite for teammates

- **When you give someone the project in Access, a popup gives you the message to forward.** A save that newly lets a person install the project, whether you just added them, they were already listed, or a role you picked in their row gives it, opens a popup with the message and a *Copy* button. It names the app's address and the email to sign in with, says to install an assistant if they have none, such as Claude Code or Codex, and carries the setup message, so they paste the whole message into their assistant's chat and sign in. The app sends nothing; you send it however you like. Other saves just say *Saved.*. To copy it again, open the person: *Message to send them* folds out under their *Can install the project* tick.
- **Connect your assistant starts with getting an assistant.** A new first step, *Have an AI assistant on your computer*, links to install pages for Claude Code and Codex, named as examples. Copy, paste and approve follow as steps 2 to 4.

**Updating.** Nothing to do.

## 43.1.1 — Steadier browser starts

- **The browser starts even when its first start fails.** A start can die at once when something else takes its address first. It now picks a new address and tries again, three starts at most, before it says *the browser did not start*.
- **A browsing task waiting on another's start takes over when that start fails.** Before, it waited out the full minute and reported that the browser did not start.
- **The browser script's tests pass on a busy machine.** Three tests failed now and then on the automatic checks and stopped a publish until rerun. They now end their waits by what they wait for, not by a short clock.

**Updating.** Nothing to do.

## 43.1.0 — Smoother install and connect

- **Setup puts the files in place in one ready-made step.** The assistant no longer writes its own copy step. One step copies everything, makes the folder links, the wiki's starting pages, the ignore rules and the install record, the same way on every install. If this computer refuses a folder link, it stops, leaves the folder as it found it, and says how to fix it.
- **A new install's first save passes the loosened-checks check.** Nothing existed before the first change, so nothing could have been weakened: the check says so and passes, with no reason asked per settings file. Its quick run on your computer no longer crashes on brand-new files or the folder links.
- **The first save already matches your project's settings.** Setup refreshes one generated file to fit your project, so it no longer shows up as a stray change when you publish.
- **Publishing restarts a cut-off check run by itself.** When Cloudflare cuts off the main version's last check run, publishing starts it again once, waits, and carries on.
- **After publishing, your folder is on the live version.** When you work straight in the project folder and nothing is unsaved, publishing moves it to `main`, the version that went live. A folder with unsaved work, or a separate workspace, stays as it is.
- **A save explains a missing summary file.** A passing save deletes its summary file; reusing it now says so and asks for a new one.
- **The project's own tools find your sign-in right after connect.** Before, they said *Connect first* until given a hidden folder path. Setup now checks this before it says nothing else is needed. Computers already connected are fixed by the update, with nothing to rerun.
- **Connect says when it reused a sign-in, and whose.** On a computer that was already signed in, the report says *Used this computer's existing sign-in as <email>*, so a shared computer can't silently connect as someone else.
- **Listing actions says when the company ones are missing.** When you're not signed in, the list still shows memory actions and now adds one plain line: company actions are missing, and how to sign in.
- **Setup asks for a new enough Node.** The tool check now asks for the Node version the app's packages accept, such as 24.15 or later on Node 24, so installs stop printing engine warnings.

## 43.0.1 — Memory search stays fast on a big store

- **A search runs its text match once, not once per stored fact.** The search fragment let SQLite look facts up one at a time and re-run the full-text match for each. On a store of about 2,850 facts one search took 12–14 seconds; D1 then hit its CPU limit, reset (code 7429), and failed other people's calls with it. The search now takes about 10 ms and finds the same top matches. The memory Worker still accepts the old fragment from a computer that has not updated yet.
- **One refused session no longer reads as a refused sign-in.** When the store refuses to save one past session (another person's, or old history no one owns), `strip` prints `refused:`, skips that session, and does not offer it again. The background run counts it skipped and carries on; before, the run stopped.
- **A sandbox that blocks a permission change can still read the computer's identity.** Codex's background run may refuse the `chmod` that keeps the identity file private. The file is already private, so memory now reads on.

**Updating.** Nothing to do. The faster search starts working once your app is published with the update; until then a computer's searches still work, only slowly.

## 43.0.0 — One company sign-in for everything

- **One sign-in opens everything.** The company sign-in a person makes once at setup now also opens memory and the project's updates, not only company actions. It lasts 30 days. There is no memory key to hand out.
- **Old memory keys stop working.** The update hands each computer's private notes to the person it was signed in as, then turns every memory key off. Each computer signs in instead. Turning the keys off can't be undone: a computer that never signed in needs the new sign-in, not a new key.
- **Private notes follow the person, not the computer.** They are the same on every computer a person signs in on. Teammates still never see each other's. Notes from a computer that was never linked to a sign-in stay visible to the owner and Admins only, until one of them hands the notes to a person.
- **Who sees what follows Access.** The owner and Admins see all memory; anyone who can install the project is a member; anyone else signed in is a reader. A change in Access applies on the person's next memory call.
- **New chats and worktrees start from the latest version.** Plain git, Paseo's included, now gets the project through the app with the person's sign-in. A new chat in a teammate's unchanged copy moves it forward in the background; edits are never touched.
- **A new *Can publish* tick in Access.** The owner can let a trusted teammate or role publish, not only save: the app publishes their change once its checks pass, with no GitHub account. The owner and Admins always hold it; nobody else gets it on update. A push straight to the published project is still refused.
- **Cloud schedules get their own sign-in.** The owner makes one per schedule and can switch it off. It sees and writes team notes only.
- **The sign-in warns before it runs out.** Five days ahead, each new chat says when it ends. Once it has run out, chats keep working from the last saved memory and the last downloaded project, and company actions show the sign-in link.
- **The setup message names your business** and says what the file does, so an assistant does not mistake it for phishing. Setup ends with a plain summary and no command to run.

**Updating.** Your assistant signs you in once and shows the link: open it and approve with your company email. It then moves your memory notes to you and turns the old memory keys off; it reports how many notes moved and how many wait for an owner. Each teammate's next chat shows a sign-in link if they have not signed in since setup. A site that is open until the card keeps its memory key for now. The update also runs the private sign-in step once more, so git can reach the app; until it does, a teammate's updates keep coming from setup only.

## 42.0.0 — Short comments only

- **A check fails on a long comment.** A comment longer than two lines, or a comment line wider than 120 characters, now fails the code checks and names the file and the line. It covers the app's JavaScript and TypeScript. A code line has no width limit. A short, helpful comment still passes.
- **Some comments are never counted.** A license header, the first line that makes a script runnable, and the lines a tool reads, such as one that switches a single check off. The ready-made parts in `app/src/components/ui/` and the machine-written types file are skipped too.
- **The shipped code already passes.** Every long comment was cut to two lines, or removed when it only repeated the code. Short, helpful comments stayed as they were.
- **The assistant comments less.** [The coding rules](.agents/rules/code.md) now say: comment only what the code can not say, why and not what, two lines at most. A longer reason goes in a test, a clearer name, or the wiki.

**Updating.** After the update, the check fails on any comment over two lines, or any comment line wider than 120 characters, in your app's code. Ask your assistant: *shorten the long comments in the app*. It cuts each one to two lines, turns any that stated a rule into a test, and lists what it removed. Nothing about how your app works changes.

## 41.3.0 — One connect message for every assistant

- **One short setup message, the same for everyone.** *Connect your assistant* no longer picks between a project message and an apps-only one, and the message carries no fingerprint and no rules about folders. Setup works out what the person is allowed when it runs.
- **The assistant downloads the setup file from your own app**, at a fixed link: your app's address plus `/_memory/setup.mjs`. The link is the same for everyone and needs no sign-in. The file holds no key, and nothing works until the person signs in. [The setup file's fixed link](wiki/stack/employee-project.md#the-setup-files-fixed-link) has the details.
- **Setup installs into the folder the chat is in**, not a fixed folder in your home. An empty folder gets the project; the read-only copy is updated; another copy of the project, such as one from GitHub, is left as it is; a folder with other files is left untouched and setup stops.
- **The downloaded setup file removes itself when it finishes.** With no project to install, it keeps a copy beside the person's sign-in so their assistant can still call the apps.
- **Signing in waits ten minutes**, up from two: a person needs longer than that to see the link and approve.
- **No fingerprint to match at each release.** The record of a fixed address and fingerprint, `app/worker/employee-access/bootstrap-release.json`, is gone, so an app can no longer show *Ask your employer to finish the reviewed assistant setup*.

**Updating.** Nothing needs doing by hand. A message copied earlier keeps working. The update removes `app/worker/employee-access/bootstrap-release.json` and adds the file that serves the setup link; your sign-in rules do not change. A preview's link asks for a sign-in, so people connect to the live app.

## 41.2.1 — A new install's first save passes

- **A brand-new install can save its first change.** Setup stamped a new app with the day it was installed. The app's own checks run on a test engine that ships with WongStack, and that engine refuses a date more than a week newer than itself. So an install made more than a week after the engine was last updated failed its first save. Setup now gives a new app the date WongStack itself is tested on, on any day, wherever the project is kept.
- **WongStack's own checks now catch this.** The check that builds a pretend install used a made-up old date; it now uses the date setup really writes. A second check fails if that date and WongStack's own app's date ever differ.
- **Installs you already have keep their date.** An update never changed it and still doesn't.

**Updating.** Nothing to do. Only an install made in the last few days can be affected: if a save fails saying the app *requires compatibility date*, ask your assistant to set the app's date to the one in that message.

## 41.2.0 — Teammates save changes through the app

- **A teammate who can install the project can now save a change.** They ask their assistant, and the change is saved from their copy with their app sign-in alone: no GitHub or Cloudflare account. Their assistant reports the automatic checks and a link to look at, then says the owner or an Admin publishes it. On GitHub the saved change is a pull request that names who saved it.
- **They save; you publish.** The app takes one new commit on one branch. It refuses a push to the published branch, a delete, a tag and more than one branch, each with a plain line, before anything reaches where the project is kept. It never merges, closes or deletes.
- **One tick still.** *Can install the project* in Access now says under it: *They can save changes too.* There is no second tick or level.
- **A change to the files that define the checks can't be saved this way.** On GitHub the app's key may not write workflow files, so such a change is refused with a line that says to ask the owner.
- **On GitHub the app's key is wider.** One key, `WONG_CODE_WRITE`, now both hands the project out and saves changes. The older read-only key keeps handing the project out; Access says *Saving needs one more step* until the new key is in.
- **A project kept in Cloudflare needs no key.** The app reads a saved change's check run through a new link to the check runner, which Access setup adds.
- [Employee assistant connection](wiki/stack/employee-project.md#save-a-change-through-the-app) owns the details.

**Updating.** Everyone who can install the project can now save changes for you to publish. Open Access and untick *Can install the project* for anyone who should not. Then one step, by where your project is kept. In Cloudflare: ask your assistant to *finish Access setup* once more, then publish; saving works after that, with no key. On GitHub: Access shows *Saving needs one more step* under the tick, with a request to copy for your assistant. It sends you a private link and the steps to make one new key on GitHub, which lets the app save changes to this one project. Until then teammates keep installing the project as before, and saving is refused with a plain line. So that nothing reaches your published branch without you, set that branch on GitHub to require a pull request.

## 41.1.0 — Checks the assistant can't quietly change

- **A rewritten or removed saved check is reported.** Before each publish the assistant replays the saved checks of older features. It could re-record or delete one with no word to you. Now the automatic checks fail until it writes down why, and you read that reason under *Checks loosened* in the build and publish reports. A new saved check needs no reason. Neither does one recorded again with the same steps and expectations, or one whose promise your change rewrites or removes.
- **A change can't edit the guard that judges it.** The guard that catches a loosened check ran from the change's own copy, so a change that weakened the guard was judged by the weakened one. On GitHub a second check, named `guard`, now runs the copy already published and reads your change only as text; it runs none of it. A change to the guard still needs a written reason, and the published guard is the one that asks for it. A project kept elsewhere keeps the one guard it has today.
- **Shared steps of the automatic checks count as settings.** A change to a file under `.github/actions/` now needs a reason, like a change to any other check setting.
- **Saving waits for the new check.** GitHub starts `guard` a moment after the others, so a save waits for it by name, up to a minute, before it calls the checks passed.
- **A new page lists what is flagged**: [Loosened checks](wiki/development/loosened-checks.md). The list moved there from [the change loop](wiki/development/the-change-loop.md#a-loosened-check-needs-a-reason), which keeps the rule.

**Updating.** Nothing to do by hand. `/wong-sync` brings the new workflow file, `.github/workflows/guard.yml`, and two changed guard scripts, `.github/scripts/loosened-checks.mjs` and `.github/scripts/check-settings.mjs`; each needs a `Check:` bullet in the sync plan's Decision log. The `guard` check first shows on the pull request after the one that brings it. Optional: `/ship` already stops on a red `guard`, but a person merging by hand on GitHub can pass one. To stop that, open the project on GitHub, go to *Settings → Rules → Rulesets*, open the rule set for your main branch, and add `guard` under *Require status checks to pass*.

## 41.0.1 — Setup shows the sign-in link at once

- **The assistant shows the sign-in link the moment setup prints it, then waits.** A person connecting their assistant had to ask for the link: the setup message said to keep login output out of the chat, so the assistant held the link back. Both setup messages now ask for the link, and the setup tool says beside it that it is safe to show.
- **Nothing else from the sign-in is shown.** Only this business's own sign-in address is passed on, as before.

**Updating.** Nothing needs doing. A person gets the new wording the next time they copy the setup message from the app.

## 41.0.0 — An Admin role that holds everything

- **Every Roles list has an Admin role.** It is first. It gives every app and every key at its highest level, ones added later included, and lets its holder manage Access. It can't be renamed, changed or removed. Nobody is given it for you: you pick who.
- **Admin replaces the *Can manage Access* tick.** A person's panel no longer has the *Managing* group. Make someone an Admin by picking it as their role, in their row or in their panel. The pick asks first, because it is full trust. The *Manager* mark beside an email is gone; the Role column says *Admin*.
- **Only the owner gives or takes Admin.** An Admin adds, changes and removes people and makes and edits roles, as a manager did. An Admin can't make another Admin, remove one, give up their own, or change the owner, and their role picker doesn't offer Admin.
- **Taking Admin away stops managing at once.** Moved to another role, the person has exactly that role. Moved to their own set, they keep every app and key until you untick them.
- **The old switch is refused.** Saving a person no longer takes a `manager` field. Anything you built that sends it gets an error; send the Admin role as the person's role instead.

**Updating.** Everyone who could manage Access now holds Admin, so they also have every app and every key. Their earlier role, or their own apps and key levels, is replaced, and this can't be undone. Open Access, go to People, and pick another role for anyone who should not have everything. A role you had named Admin is now *Admin (custom)*, with the same apps, keys and people. If a page of yours links *Managers* on the employee access page (`wiki/stack/employee-access.md#managers`), link *Admin* (`#admin`) instead. The database change comes with the update; there is no step to do by hand.

## 40.9.0 — Buy through Shop

- **The assistant shops through Shop.** Ask for a product and it searches Shop, Shopify's shopping service, before it opens a store's website: one search covers many stores, with no login and no robot check. Each option names the seller and the price and links the product. [Shopping](wiki/development/shopping.md) has the rules.
- **Looking needs no account.** It searches, compares, and fills a cart without one, and always gives you the store's checkout link, so you can pay yourself.
- **It connects your Shop account only on your yes.** It asks in the chat, sends you Shop's link and code, and you approve in Shop. One connection serves every project on the computer.
- **It pays only on a yes that names the purchase**: the store, the items, the total, the delivery address, and the card by brand and last digits. If the total moves after your yes, nothing is paid and it asks again.
- **A payment is sent once.** When no clear answer comes back, it looks the purchase up, tells you it is not confirmed, and gives you the checkout link. It never pays a second time or by a second route.
- **It never sees a card number or a payment secret.** Of a saved card it reads the brand and last digits. A card typed into a website's own form still goes through the private form.
- **Shopping adds one small tool on first use**: Shop's own command, about 2 MB in your home folder, in the one version WongStack has tried. A download that differs from that version installs nothing. The dependency check lists a newer version and leaves moving to it to a person.

**Updating.** The update installs nothing and connects nothing. The first time you ask the assistant to shop, it asks to add Shop's small tool to your home folder; say no and it shops in the browser as before. Connecting your Shop account is optional and is asked separately, only when a purchase needs it. Shop sees what the assistant searches for and which assistant app you use. Searching was tried for real; connecting an account and paying were tested only against a stand-in, so the first real purchase may end with the store's checkout link for you to finish. Not tried on Windows.

## 40.8.1 — The tip calculator is gone

- **WongStack's own site no longer has a tip calculator.** Hello is the one example app. The tip calculator never came with an install, so your home page and your apps are as they were.
- **The practice people in Access hold Hello alone.** On a preview, two of them were given a tip calculator your site never had. Those three rows did nothing and are gone, so Access on a preview looks the same.
- **"Make me a tip calculator" is still the example request** on an empty home page and in the guide. Ask for one and the assistant builds it for you.

**Updating.** Nothing to do. A tip calculator you built yourself stays as it is.

## 40.8.0 — Kept checks replay on their own site

- **A saved check remembers which site it belongs to.** Most belong to your app and say nothing. A check recorded on a second site with its own preview, such as a landing page, carries that site's name, and the replay before publishing opens it on that site's preview. Before, it opened every check on the app's preview, found nothing of the second site there, and called the check broken.
- **No preview of that site, no replay.** A change that leaves the second site alone gets no preview of it. Its checks are then listed as not run, with the reason that no address was posted for that site. They are never called broken, take no time from the two-minute limit, and never count as a pass.
- **The second site never gets your app's login key.** The replay sends the key only to the app's preview, and opens a second site as any visitor would.
- **Recording a check on a second site keeps its name.** The assistant passes `--site <name>` when it saves the check, where the name is the commit status that carries the site's preview address. `replay` also takes `--site-url <name>=<address>` to be given an address directly.

**Updating.** Nothing to do. Checks you already keep replay as before.

## 40.7.0 — The first message builds your first app

- **The *Make it yours* message asks for your first app.** Paste it into your chat and the assistant asks about your work and where your time goes, one question at a time, starting from what it already knows about you. It then suggests a few apps you would use, builds the one you pick, removes the welcome box, explains each step, and shows a preview before publishing.
- **The box says what the message is for.** The line under *Make it yours* now reads *Start with an app built for how you work.* The title and the *Copy your first request* button stay.
- **The message no longer renames the page.** Ask in your chat any time to change the heading.
- **It still reads no past chats.** Setup does that while it installs.

**Updating.** The welcome box's message changes only where your home page still shows it; a box you removed stays removed. Nothing else on your site changes.

## 40.6.0 — Fewer rules, each with its reason

- **Each step says what to achieve and why.** The pages behind thinking it through, planning, building, saving, publishing, picking up later, and checking read as lists of "never" lines. A rule now carries its reason, so the assistant can handle a case the list never named.
- **A rule is written once.** Where the same rule sat in a step's page, the wiki, and the always-loaded instructions, one copy stays and the others link to it. What a command already decides and prints is left to the command.
- **Guards read as before.** Rules about forced pushes, deleting, merging, sending messages, paying, and keeping keys out of saved files are untouched. A rule with a recorded mistake or a request behind it stays, as one line with its reason.
- **Eighteen rules are gone**, each because a goal beside it already covers it or a command already says it. Two were small limits: one progress line per wait during a build, and ten lines for the build helper's report. The rest were reminders, such as to ask when a request is unclear, to stay within the question tool's limits, and to do what a command had just printed. A release that added a rule no longer counts as a reason to keep it.
- **The build helper finishes before it reports.** It no longer ends its turn while a helper or check it started still runs, because the assistant reads a stop as done.
- **The written records hold promises again**, without step order or exact wording, and three tests no longer fail when an instruction is reworded.

**Updating.** Each changed skill comes with the update; a skill you adapted shows as a merge to review. No command, flag, or heading changed, so links from your own pages keep working.

## 40.5.0 — Setup learns from your past chats

- **Setup reads your past AI chats while it installs.** It says so in one line, then reads what you typed in the Claude Code and Codex chats on this computer, newest first, while the install carries on. It keeps short notes about you and your business on your wiki page, in the wiki, and in memory: never passwords, keys, copies of chats, or anything about health, family, or money. Say *skip the chats* and it stops and writes nothing. [Learning from past chats](wiki/stack/learning-from-chats.md) has the steps.
- **It reads every chat it can, up to a limit.** Helpers read side by side, one part each. A long history gets its newest eight parts, and setup says how far back that reached. No chats, no helpers, or a failed helper never stops setup.
- **The *Make it yours* message only changes the page.** It asks what to call the page, updates the heading, removes the welcome box, explains each step, and shows a preview before publishing. It no longer asks to read chats or asks rounds of questions.
- **The chat read comes in numbered parts.** `recent-chats` takes `--all` for every chat, `--parts` to count the parts and their dates, and `--part <k>` to print one. Without them it reads the last 30 days as before.

**Updating.** The welcome box changes only where your home page still shows it; its message now only changes the page. An update does not read your past chats. To have the assistant learn from them, ask it: *get to know me from my past chats*. It asks before it reads.

## 40.4.0 — Make design rules available in app checks

- **App checks load shadcn/lint.** The design-rule plugin joins the existing code checks. No new design rules are enabled; choose them separately when agreeing on a shared look.
- **The testing guide explains where to configure it.** Run `npm run lint` from the app folder for the checks alone.

**Updating.** Run `npm install` in the app folder after syncing to install shadcn/lint, the tool for checking design rules. Existing rules and screens stay as they are.

## 40.3.0 — Build straight from review notes

- **Three buttons stay visible below the plan.** Send notes, Build it, and Build and publish are available directly, including on small phones. Desktop text is larger, with shorter buttons aligned with the content. Publishing still asks once more.
- **Build with notes in one step.** Either build choice carries saved unsent notes with it. The assistant updates the plan and continues into building or publishing without waiting for another choice. Send notes alone only updates the plan.
- **Notes wait for acknowledgement.** Failed requests keep notes available, and edits made while a request waits remain unsent.

**Updating.** Ask your assistant to rebuild active review pages and reopen their reply links so the buttons and registered messages use this flow. Archived reviews and saved notes stay as they are.

## 40.2.0 — Smaller review controls with visible progress

- **The review bar stays on one row, including on small phones.** Send notes stays visible. The three dots open Build it and Build and publish above the bar, with the publish question there too. Escape or a tap outside closes the choices.
- **Slow replies show progress right away.** Connecting and sending show a spinner and status. Notes and build requests wait together to prevent duplicate taps, and success appears only after the chat answers. Closed links still let you copy your notes.

**Updating.** Ask your assistant to rebuild active review pages so they use the new controls. Archived reviews stay as they are. No saved notes or connection settings need changing.

## 40.1.1 — Explain the business foundation

- **The landing page and README show how the system works.** Three short Processes, Data and Reasons definitions lead into one chapter for each: repeatable processes as code, tools connecting data, and saved chats and memories keeping the why. A remembered decision and a compact team conversation with three context-gathering rows and an example answer show more context available for later tasks and new teammates in owned accounts. Setup stays in the operations description; data connections sit beside their explanation.
- **Examples keep a steady display.** Packing, profit and ad-brief samples sit in a keyboard-scrollable window without moving the page when screens change. The profit sample uses its “Profit by channel” name throughout. The laptop carries the single short, linked optional-Paseo caption; the team phone and old supporting strips are removed.
- **Models and setup are distinct.** Coding-agent compatibility retains the real assistant and memory limits without a duplicate Supports row. A visible boundary leads into short install steps, without the optional add-on block; setup questions keep the same account, computer, cost and consent facts. The closing card retains its comfortable spacing.
- **The landing-page guide identifies the examples and visuals.** It explains the process/data connections, static remembered-reason chat and team context, and preserves the original picture prompts.

**Updating.** Nothing needs doing by hand. The public landing page stays outside each install.

## 40.1.0 — Check requests in the Workers runtime

- **App tests check signed requests and database saves in the local Workers runtime.** A small suite uses real migrations and D1, checks refusal and rollback, and cleans up its temporary runtime. It reuses Wrangler and Vite without another dependency or service login.
- **The new check proves it can fail.** A deliberately wrong runtime expectation and a wrong runtime-test type are caught independently of the existing coverage proof.

**Updating.** Normal app tests gain local request and database checks. Nothing needs doing by hand; use `npm run test:runtime` in the app folder to run those checks alone.

## 40.0.0 — Future work uses your existing clock

- **Use `/schedule` for future work.** Predictable steps use a script on an existing clock first. Work needing judgment uses an available host scheduler after checking its future-session tools, connections, and uptime needs. No new cloud runner or model setup is installed.
- **Ongoing routines and finite goals stay visible together.** A routine keeps a small definition in the repo and remains configured after a successful run. A task with a finish line keeps an open goal plan until completion or cancellation and verified cleanup. Publishing its instructions never means its goal is finished.
- **Follow-ups check progress and wait for you when needed.** They retain receipts, guard against overlapping work, stay within agreed recipients and timing, and stop after confirmed completion. A call suggestion remains pending until you answer; scheduling alone grants no permission to call, pay, or publish code.
- **Existing jobs keep running.** This update preserves deployed cloud jobs and native host tasks. Legacy management remains available for installed cloud jobs. Moving one is explicit: pause and verify its original before the replacement can act. Removing old resources is a separate requested step.

**Updating.** Use `/schedule` instead of the retired `/routine` name. Ask your assistant to check existing job prompts for that old command before explicitly moving them; the update does not rewrite them or move jobs. Review each new destination and what must stay on: a local host may need its computer and app running. Keep ongoing routine definitions and finite goal plans owned by your install. Any script implementation uses the ordinary plan, staging check, and publishing steps. Preserve existing runner secrets while its jobs remain in use. After a replacement is verified, request old cloud-resource teardown separately if wanted; confirm the exact resources, revoke only their dedicated keys, and review permissions left on your Cloudflare token.

## 39.1.0 — Browse through a local proxy automatically

- **Personal browsing starts its own local forwarding proxy.** There is nothing extra to install or configure. It uses the assistant's computer's network, independently of WARP and Paseo's relay, and chooses no country. A site may still refuse the browser.
- **Secure website traffic stays encrypted, and the proxy keeps no browsing logs.** A proxy startup failure is reported. Stopping the browser closes its proxy too.
- **Running tasks keep their pages and saved logins.** The new default activates at the next deliberate browser stop and start. [Browsing](wiki/development/browsing.md#saved-browser-logins) owns the details.

**Updating.** Nothing needs doing by hand. An already-running browser keeps working as before until you ask your assistant to stop it; the next errand starts it with the new default.

## 39.0.0 — Apps by a tick, keys by a level

- **An app is a tick, a key is a level, and neither depends on the other.** In Access you tick the apps a person can use. Separately, you pick *None*, *Read* or *Read & write* for each key. Areas, and their *Look up* and *Look up & change* levels, are gone.
- **A ticked app does everything it was built to do.** Someone with Orders ticked can open it, look things up and change things, from the screen or through their assistant, whatever keys Orders uses. An app no longer refuses a person because their level for a key is too low.
- **A key's level decides only what a person's assistant may do with that key by itself.** That means the look-ups in Cloudflare, putting the project on their computer, and using a key directly. The *Keys* part of a person or a role says so in one line.
- **Giving an app gives no key level.** Before, a new app also gave *Read* on each key it used. A key level now changes only when you change it.
- **A person opens to their role, their apps and their keys.** A role opens to the same two lists. *Start from*, *Can reach* and *Can't yet* are gone, and so are the `!` gap marks on the People and Roles lists: nothing can fall short any more. *Can install the project* and *Can manage Access* stay where they are.
- **Access is two lists: People and Roles.** The Apps and Keys lists are gone. You set apps and key levels inside a person or a role, and nowhere else; to give one app or one level to several people, give it to their role.
- **A key's level alone decides direct use; the separate switch is gone.** Once a key's service is set up for it, *Read* lets a person's assistant look things up with the key directly, and *Read & write* lets it change things. There is no *Off*, *Look-ups only* or *Look-ups and changes* to pick, and no place in Access for it.
- **Each key says whether it is saved where you set its level.** Open a person or a role: beside each key's name is *Saved* or the step left, such as asking your assistant for the key's link.
- **Anyone who could only look at an app is unticked, and Access tells you who.** A tick can't say *look but don't change*, so nobody gains the power to change things by surprise. Access names each person and role, with the app, until your next save there.
- **Work with no screen sits inside an app or behind a key.** Work built only for skills and assistants is no longer given by itself. Inside an app, that app's tick covers it. Using a key, that key's level covers it. Work with neither can't be published, and the check names it.
- **The Skills list leaves Access.** Skills run as before, and each call is still allowed or refused by the caller's apps and keys.

[Employee access](wiki/stack/employee-access.md#apps) describes apps and key levels, [the Access screens](wiki/stack/access-screens.md#a-panel-has-apps-and-keys) the panel, and [mini apps](wiki/stack/mini-apps.md#work-with-no-screen) work with no screen.

**Updating.** Four things to do. First, open Access and read the notice at the top: anyone who could only look at an app has lost that app, and Access names each one until your next save there. Tick the app to give it back; a tick gives all of the app, and the old look-only setting can't be brought back. Second, look over each person's apps: a person with an app ticked can now do everything in it, even where a key level held them back before, so untick an app for anyone who should not change things in it. Third, ask your assistant to check any folder under `app/worker/apps/` that has no screen, which is work you built for skills or assistants alone: each one now needs a key or a screen, or the checks stop the update and name it. Fourth, if your assistant set a service up so its key can be used directly, look over that key: direct use is now on for you, and for anyone who holds a level for the key, whatever you had picked before. Set a person's level for the key to *None* to stop it for them. The Apps, Keys and Skills lists are gone, with nothing to do: skills run as before. Key levels people already hold are kept, and the app's database does not change.

## 38.4.0 — See the changed screens before choosing

- **Pictures appear in the chat before the publish choice.** After building, `/apply` shows two useful views of the changed screens, each with a short caption, then asks whether to publish, change more, or save. One view is enough when there is only one useful view.
- **The preview link stays.** If pictures cannot be taken or no screen changed, the assistant says why and keeps the choice. Asking to build and publish still goes straight through with no extra stop.

**Updating.** Nothing needs doing by hand.

## 38.3.0 — Tap through a robot check in a live view

- **A robot check gets a live view you tap through.** When a site asks whether a person is there, with a tick box or a picture puzzle, the assistant asks if you're ready. Then it sends a private link that shows its browser on that page. You tick the box or do the puzzle. The link closes itself once the site lets you through, and the assistant carries on. The assistant never ticks or solves a check itself.
- **The whole page fits your screen.** The view fits the page to what you hold, narrow on a phone and wide on a laptop, and puts it back when the link closes.
- **You can type and paste from a phone.** The browser fills the page, with one box under it. Tap a box in the browser, then type in ours: each letter lands in the browser as you type it, with no send button.
- **A page no longer closes under you.** The assistant's browser closes any page left alone for 5 minutes, and your taps don't count as use. A page now stays open for as long as a link is using it. Card forms get the same fix: one you took more than 5 minutes over could fail with nothing sent.
- **The link can drive a browser signed in as you, for up to eight hours.** Anyone who gets it while it's open can use the accounts that browser is signed in to. It closes when the site lets you through, when you say *done* in the chat, or after eight hours. Only one private link is open at a time, and the view shows nothing without the link's own secret.
- **Only for robot checks.** A password, a code, a card, and an ordinary answer keep the routes they have. *Let me take over* still opens nothing anywhere else. A passkey or an approval on your phone stays on your own device.
- **A site that still refuses after your try ends with steps for you**, as before. Each site gets one live view per task, so a site that won't be satisfied isn't tried again and again.
- **After a sign-in, the assistant looks for a check.** *Accepted* only means the password page was passed. The assistant reads the next page and offers the live view when it's a check, before it says it's signed in.
- **Three small tools, installed once with your yes.** One goes in your home folder. Two need admin rights on the computer. Where the assistant can't use admin rights without a password, it installs nothing and gives you one command to run.
- **On a Mac, nothing changes yet.** There the assistant's browser has no screen to show, so a check still ends with steps for you.
- **For the assistant:** [`hand-over.mjs`](.agents/skills/hand-over/scripts/hand-over.mjs) gains `open --view` and `install-view`, and [live view](wiki/development/live-view.md) says when and how to run them.

**Updating.** Nothing to do by hand. The first time a site shows a robot check, the assistant asks before installing three small tools that let you see its browser: one in your home folder, and two that need admin rights on the computer. While a live view is open, its link can use the accounts the assistant's browser is signed in to, so send it to nobody.

## 38.2.1 — The build buttons sit in the plan page's bottom bar

- ***Build it* and *Build and publish* are always in view.** Before, they sat under *Ready?* at the foot of the plan page, so on a phone you scrolled past the whole plan to reach them. Now they are in the bar at the bottom of the screen: a second row under *Send notes* on a phone, the same row on a wide screen. The *Ready?* section is gone.
- **One button stands out at a time.** With notes you have not sent, *Send notes* is the bold one. With none, *Build it* is.
- **The publish question and the page's answers show in the bar too.** *Build and publish* swaps the build row for *Goes live, can't be undone.* with *Yes, publish* and *Cancel*. After a tap the row says what happened, such as *Asked the chat to build.*
- **Nothing else changes.** A plan opened as a file, or through a closed link, shows the bar as before, with no build buttons. A tap sends what it sent before, and the stops for unsent notes and a changed plan stay.

**Updating.** Nothing needs doing by hand. A plan made before the update gets the new bar when your assistant builds its page again.

## 38.2.0 — Start the build from the plan page

- **A plan's page can now start the build.** Before, a plan that was right as it stood still sent you back to the chat to pick *Build it now* or *Build and publish*. Now the page has both under *Ready?*, below the decisions. A tap tells the chat that made the plan to start, as if you had picked that choice there.
- ***Build it* shows you the result before anything goes live. *Build and publish* asks once more on the page**, because publishing can't be undone.
- **The page stops a tap that could build the wrong plan.** With notes you have not sent, it says to send or delete them first. If the plan changed after you opened the page, it says to reload and read it. Each button works once for each version of the plan, so a double tap does nothing.
- **Notes still build nothing.** Only the two buttons start a build.
- **Whoever holds a plan's link can now start that plan's build and its publish.** Until now the link could only add notes. It is still printed only in your chat, carries its own secret, and closes after 8 hours. The page sends a button's name and nothing else, so nobody holding the link can tell the chat to do anything but those two things.
- **No live link, no buttons.** A plan opened as a file, or through a closed link, shows neither button; you choose in the chat as before.
- **Other pages can offer buttons the same way.** The assistant names each button and its exact message when it opens the link, such as *Send all* on a mail review page. [Reply links](wiki/development/reply-link-pages.md#give-a-page-a-button) says how.

**Updating.** Nothing needs doing by hand. A plan made before the update gets the two buttons when your assistant builds its page again.

## 38.1.0 — Private links stay open for eight hours

- **Password links, key links, and private forms stay open for eight hours by default.** You have more time to use them. Finishing or cancelling still closes them early, and a requested shorter time still works.

**Updating.** Nothing needs doing by hand. New links use the longer default; links already open keep their time limit.

## 38.0.0 — Browse your accounts with camofox

- **Your errands run in a browser more sites let in.** Booking, ordering, and anything else the assistant does on your accounts moves to [camofox](https://github.com/jo-inc/camofox-browser). In a trial it opened Uber Eats ten times out of ten, where the earlier browser was stopped. Checking a preview of your own app stays on the earlier browser.
- **Cloudflare's browser is gone.** A site that blocked the assistant used to move to a second browser, with your login copied across. There is one browser now. *Use the cloud browser first* does nothing.
- **A site that still refuses ends with steps for you.** DoorDash refuses both browsers. The assistant says so in one line, stops, and gives you numbered steps with the page's link to finish on your own phone or computer.
- **The no-disguise rule is removed.** The guides no longer say the assistant never changes how its browser looks to a site. camofox presents itself as an ordinary browser; that is why more sites load.
- **Puzzles, passkeys, and device checks are still yours.** The assistant does not solve a *prove you are human* puzzle, hire a network address, or use a puzzle-solving service.
- **Saved passwords move to a plain file on your computer.** The password link looks and works as before. What you save now goes into one file in your home folder, `~/.wong-stack/logins.json`, that only your user can read. Nothing else locks it: anyone with full access to that computer can read it. A small program reads the file and types the login into the site. The assistant still never sees a password, and learns only *accepted* or *rejected*.
- **Card details still go through the private form, and are never kept.** The form looks the same. Its button types your card straight into the site and presses the site's button once.
- **The first errand asks before a large download.** camofox needs about 1.4 GB of disk and about 700 MB of memory while it runs. The assistant asks once, installs it into your home folder with no admin password, and later errands start at once.
- **Two errands can run at once.** A second chat or a scheduled run used to find the browser busy and wait. Each now gets its own page and shares your logins.
- **Nothing is reported to camofox's makers.** camofox sends failure reports that name the sites you visit unless told not to. The assistant switches that off every time it starts the browser, and the browser listens only on your computer.
- **New installs stop giving your Cloudflare key the cloud browser's permission.** A key that already has *Browser Run Write* keeps it; nothing uses it.
- **The rule *Browse as the person* drops *one task at a time*.**
- **New script:** [`browse.mjs`](.agents/skills/browser/scripts/browse.mjs) installs, starts, and drives camofox. `cloud-browser.mjs` and the page `blocked-sites.md` are removed; [browsing](wiki/development/browsing.md#when-a-site-refuses-the-browser) says what happens when a site refuses.

**Updating.** Two things change for you, and neither needs a step now. The first time you ask for an errand on a website, the assistant asks to install the new browser: say yes when you have about 1.4 GB of disk free. The logins you saved before are not carried over: the first time an errand meets each site, the assistant sends the password link, and you save that login once more. Nothing is deleted from the old store.

## 37.4.0 — Send plan notes straight to the chat

- **A plan opens as a live link, and its button sends your notes to the chat.** Before, your notes took three steps: tap *Copy notes*, switch to the chat, paste. Now the chat prints a web address for the plan, and *Send notes* on that page puts your saved notes into the chat that made the plan, as if you had pasted them. The chat updates the plan and builds nothing.
- **Saving a note no longer copies on a live link.** One tap on *Send notes* sends every note not yet sent, and each sent note is marked *Sent*, so a second tap sends nothing twice.
- **A link stays open for 8 hours, and a closed one costs you nothing.** When the link has closed, or the chat can't be reached, the same tap copies your notes and says so, and you paste them as before. Say *new link* and the chat prints a fresh one.
- **Every plan gets one.** The first plan of the day takes 5 to 10 seconds longer to print its link. Later plans, from any chat on the same computer, share that connection and print at once.
- **Where a chat can't be woken, nothing changes.** A setup with no way to send a chat a message, or a computer without Cloudflare's tunnel tool, still gets the plan as a file with *Copy notes*. Nothing asks you to install anything.
- **Key, password, and card links are untouched.** A plan link has its own place, so it never blocks one of those, and their rule stays: nothing typed into them reaches the chat. Never send a password or a key through a plan's page.
- **Other pages can open the same way.** Any single page with one *Submit* button can send its answers to the chat that made it. [Reply links](wiki/development/reply-links.md) says how.

**Updating.** Nothing needs doing by hand. A plan made before the update keeps *Copy notes* until your assistant builds its page again. WongOS's mail review page can now open the same way; that page is built there, not here.

## 37.3.0 — An assistant can use a saved key directly, when you switch it on

- **A saved key can now be used directly, through the app.** Before, a teammate's assistant could only do work with a service that someone had already built into the app, so every new question needed a build first. Now the assistant can ask the app to pass one request on to the service. The app checks the person's level for that key, adds the key itself, and returns the answer. The key never reaches the person's device, and each use is recorded with who made it.
- **You switch it on per key, in Access.** Open a key in the Keys list and pick *Off*, *Look-ups only*, or *Look-ups and changes*. The page says what the choice opens and how many people it reaches before you save, and the Keys list shows the choice on the key's row.
- **A person's level decides what they can do.** *Read* passes on look-ups. *Read & write* also passes on changes, and only when you chose *Look-ups and changes*. A refusal says what is missing, such as *Notion: direct use is off*. The choice holds for the owner too.
- **The app passes on only what is safe to pass.** A request goes to that service's own address and nowhere else, a very large answer is refused with a note to narrow the request, and no answer can carry the key back.
- **Your assistant sets a service up when it saves the key.** No service comes ready-made. For a service that takes one fixed key, the assistant adds where it lives and which of its requests only look things up. A service whose key is renewed through a sign-in, such as Google, still needs work built into the app.
- **Skills can use a key this way.** The Skills view names the key and the level as before, and says *direct use is off* when that is what stops a skill.
- **Building the work into the app stays the first choice** for anything you do again and again, or that touches money or customers: only built work can limit a person to one record.

**Updating.** Nothing needs doing by hand. Direct use is *Off* for every key until you choose otherwise in Access, so nobody can do more than before. A key shows *Not set up for this key* until your assistant adds its service; ask it to when you want one.

## 37.2.5 — A new install kept in Cloudflare saves and publishes the first time

- **A new install kept in Cloudflare alone now gets its first preview and goes live with no fix by hand.** A real test install of 37.2.3 was set up correctly and then could not publish. Four faults stood in the way; each is fixed here.
- **A new install passes its own tests.** Its tests looked for two sample apps and a sample skill that only WongStack's own copy has, so they failed on day one. The tests an install receives now need only what the install receives.
- **The preview builds on an install kept in Cloudflare.** The last step before a preview rejected the part that hands the project to a teammate, because two descriptions of the same Cloudflare connection disagreed. The part always worked; its description is fixed. The checks now compare against the same description the preview build uses, so a disagreement like this fails early and says why.
- **The checker fetches the app's packages again before it builds a preview or the live site.** It sometimes lost some of them between checking a change and building it, a different one each time, and failed a change that had passed. The fetch runs with the publishing key out of reach.
- **A check run that Cloudflare cuts off is tried again, not counted as a failure.** It is tried up to three times by itself. If it still does not finish it is reported as *cut off*, not *failed*, and your assistant can start that same run again. Before, one cut-off run on a brand-new project blocked every publish for good.
- **WongStack now tests itself as an install does.** A new check builds the app from exactly the files an install receives, set up as an install kept in Cloudflare, and runs its tests. Two of the four faults could not be seen from WongStack's own copy.

**Updating.** Nothing needs doing by hand. An install kept in Cloudflare gets the new checker on this update: your assistant reinstalls it, the small program in your Cloudflare account that checks each save. An install kept on GitHub already saved and published, and keeps working the same way.

## 37.2.4 — The landing page guide says what the headline may name

- **The landing page guide has a new rule for the headline.** The headline and the text a shared link shows may name an assistant WongStack sets up, such as Claude Code or Codex, once it has been tried as a working assistant. The rule used to say they name no other product.
- **The guide says the site compares WongStack with no other product.** A wrong claim about another company's product is a liability, so the comparison table is gone, and its upkeep note with it.
- **This is a guide for people who maintain WongStack's own website.** Nothing in your install changes.

**Updating.** Nothing needs doing by hand.

## 37.2.3 — A later chat finds the tools setup installed

- **A later chat finds the tools setup put in your own folder.** When a computer gives setup no admin password, setup installs its tools in your own folder. A later chat could then report a missing program, and nothing you asked for worked. Two fixes, one for each assistant.
- **Setup writes its line at the top of your start-up file.** That one line tells a new chat where the tools are. It used to go at the bottom, and Ubuntu's file tells an assistant to stop reading near the top. This fixes Codex. A line an earlier setup wrote stays where it is.
- **Each new Claude Code chat adds the tools folder itself.** Claude Code knows only the folders its app started with, so no line in a file reaches it. The project now tells it at the start of every chat, and memory loads the same way.
- **A check keeps it fixed.** It runs setup's real line against Ubuntu's stock files, and the new chat step on a computer with and without the tools folder.
- **Not tried on a Mac yet.** The same fix is written for a Mac's shell, from how it is documented to start.

**Updating.** On a Mac or Linux computer where setup put its tools in your own folder, your assistant adds one line to the top of your shell's start-up file during this update, so every chat finds them. You do nothing. The assistant runs [the snippet in the tools step](https://github.com/matthewwong525/WongStack/blob/main/.agents/skills/wong-setup/references/tools.md#1-the-tools).

## 37.2.2 — The README, the guide, and the landing page say the same thing about what an install costs

- **Three places now agree on what an install costs.** The README, the getting-started guide, and the landing page each say the two ways to install. The free way keeps your project in a free GitHub account and runs your apps in a free Cloudflare account, on Mac, Windows, or Linux. The other way keeps everything in Cloudflare alone, on Mac or Linux, on Cloudflare's paid plan, about $5 a month.
- **Getting started states the cost once.** One table shows the two ways side by side. Its list of what you do by hand now has seven steps: it gains choosing where your project is kept on Mac or Linux, and marks the GitHub sign-up as the free way's step.
- **The README and the guide say you bring your own AI plan**, such as Claude or ChatGPT.
- **Nothing about setup changed.** On Mac or Linux it still asks which way you want before anything costs money.

**Updating.** Nothing needs doing by hand.

## 37.2.1 — The README and guides tell what WongStack is for, and name no assistant as needed

- **The README opens with what WongStack is for.** AI can write an app, but it has nowhere to put it. WongStack gives your assistant one place to build, remember, collaborate, and get things done.
- **No page tells you to get Claude Code or Paseo first.** The first step says to open any assistant that can work on your computer. Getting started lists six things you do by hand, not seven.
- **The pages say what still needs one of them.** A workspace for each assistant needs the free Paseo app. Memory loads by itself in Claude Code and Codex; another assistant looks it up when asked.
- **Setup's last message says to open your new folder in your assistant**, not in Paseo.

**Updating.** Nothing needs doing by hand.

## 37.2.0 — Publishing checks again after it brings in the latest work

- **Publishing checks your change again after it brings in the latest live work.** When other changes went live while yours was being built, publishing brings them in. The checks that ran after the build now run once more on this computer, before the save. A problem the other changes caused is repaired here in seconds, not found later by the slower online checks.
- **A publish that brings nothing in takes no longer.** The extra check runs only when other work came in.
- **The online checks still decide.** The check on this computer never blocks a save or a publish. A computer without the tools says so in one line and goes on.

**Updating.** Nothing needs doing by hand.

## 37.1.2 — A second memory dream in a day, and two specs put right

- **A second `/dream-memory` on the same day works.** It no longer stops because the day's first dream already used its branch name.
- **Two specs say what is true again.** One said a scheduled improvement run publishes a fix, and the code skill now only plans. One required a README section that was cut on purpose.

**Updating.** Nothing needs doing by hand.

## 37.1.1 — Three guides say what chats learned

- **The change loop says where a check goes when it can only happen after publishing**: a line in the plan's Decision log, not a task. A task like *confirm the live look* could never be ticked, because publishing files the plan away first.
- **Browsing says never to close every browser at once.** `agent-browser close --all` closes every chat's browser on the computer; a test names its own session.
- **Cloudflare credentials says how a one-off permission is handled**: ask first, then a 15-minute key for that permission alone, never written to a file.

**Updating.** Nothing needs doing by hand.

## 37.1.0 — Skills that work for the whole team, and Access built on what a person can reach

- **A skill does its business work through the app, never with a key.** Ask for a skill that touches orders, payments or other business data, and your assistant first builds that work into the app, then writes the skill to call it. The skill runs under the login of whoever uses it, so it works on every teammate's device and the app decides what each of them may do.
- **A check stops a skill that reads a key.** A skill that names a saved business key, or calls work in the app it does not list, can't be published. The check names the skill.
- **You give a person areas, each at *Look up* or *Look up & change*.** An area is one named group of work in the app, such as Orders. Every app you have is an area. *Look up* lets a person see things; only *Look up & change* lets them change or send anything. When the app refuses a change it says which area and which level is needed.
- **An area can have no screen.** Work built only for skills and assistants shows in Access marked *No screen*. You give it the same way as an app, and it adds no card to Home.
- **A person's or role's panel has three parts.** *Start from* is a row of your apps and skills: press one and the panel fills in what it needs, each raised line marked *new*. *Can reach* is the list the app enforces, which you can change by hand, and it names what each line opens. *Can't yet* lists each app or skill that is still missing something, with *Give what it needs*. *Can install the project* stays one tick of its own under that list. Nothing is saved until *Save access*.
- **Access has a fifth view, Skills.** It lists each skill that does business work, how much it needs, such as *1 app, 2 keys*, and how many people can run it. Open one to see who can, and what everyone else is missing. Nobody is given a skill: Access works it out from their areas and keys. A skill also needs the project on the person's device, so *Project code* counts.
- **A row's *! gap* counts skills too.** It shows when a person holds every area a skill calls and a level or a key falls short.

[Employee access](wiki/stack/employee-access.md#areas-and-their-levels) describes areas and who can run a skill, [the Access screens](wiki/stack/access-screens.md#a-set-has-three-parts) the panel, and [company actions](wiki/stack/company-api.md#build-a-skill-on-actions) how a skill is built.

**Updating.** Nobody loses anything: each person and role keeps every app they have, at *Look up & change*, which is what a tick gave. Lower one to *Look up* when you want to. The app's database gains one small change, applied when you publish. Three things to ask your assistant to check in an app you built yourself: a folder under `app/worker/apps/` that has no screen now needs a `title` and a `description` in its `api.ts`, or the checks name it; a route that only looks things up but is sent as a `POST` should be described as a read, or people at *Look up* can't use it; and a skill of your own that reads a key from a file should be rebuilt to call the app. If you ever go back to the version before this one, lowered levels read as full again, and Access can't save a change until you update again.

## 37.0.1 — The session speed guide says which logs count by address

- **A maintainers' guide is corrected.** [Measure session speed](wiki/maintaining/measure-session-speed.md) said any session log counts when it records this project's address. Only a Codex log records one; a Claude Code session counts by its folder alone. No install receives this page, so nothing changes for you.

## 37.0.0 — /improve-code plans code fixes and /dream-memory checks everything your project remembers

- **Two clearer names.** `/improve` is now `/improve-code` and `/dream` is now `/dream-memory`. Each name says what it works on.
- **Schedules you already made keep running.** A schedule that still uses an old name runs the renamed skill.
- **`/improve-code` works only on how the code is built.** It makes the code simpler and safer to change. A new feature or a wording fix is a normal request, and trouble with memory or the wiki goes to `/dream-memory`.
- **It plans, then stops for you.** It no longer builds or publishes on its own. It finds one improvement, writes the plan with the reason and the evidence, and ends at the plan's link, where you choose to build it, change it, or drop it. A scheduled run leaves the plan saved and waiting, and writes no second plan while one waits.
- **It looks where the trouble is.** It starts from where past chats struggled and where the code changes most, not from a checklist.
- **Its plan proves the change is safe, or undoes it.** Every plan first locks in what the code does today with a test, then reshapes it. If the built result is not easier to read, the build undoes it and says so.
- **It remembers a no.** An idea it turned down, or a plan you dropped, is saved with the reason, so a later run does not suggest it again.
- **Every run ends one of three ways**: clean, planned, or blocked.
- **`/dream-memory` reads everything your project remembers.** It compares the wiki, saved facts, the specs, and past plans with each other and with the code. It fixes your own wiki pages and saved facts itself. A spec that is wrong, or a plan left half done, it lists for your yes.
- **It corrects saved facts the project has outgrown.** A fact that names a file that is gone gets a newer fact saying what is true. The old one stays as history.
- **A stricter test for what goes on the wiki.** A fact is kept only if it will still be true in six months and would change what someone does. Guidance that exists but is buried gets moved or reworded, not written a second time.
- **A fault in the product is reported, not hidden.** When a page is right and the product is wrong, the page is left alone and the fault is passed to `/improve-code`.
- **A publish is no longer blocked by Dependabot's own update job.** When GitHub's automatic security update can not find a version to move to, its failed job sat on the newest commit and stopped every publish. The publish step now counts only the project's own checks.

[Code improvement](wiki/development/repository-improvement.md) and [Memory dream](wiki/development/wiki-dream.md) say how each works.

**Updating.** Type `/improve-code` where you typed `/improve`, and `/dream-memory` where you typed `/dream`; the old names no longer work when typed. Schedules you already made keep running with no change. `/improve-code` now stops at a plan, so nothing is built until you say yes.

## 36.4.0 — Checks that can't go quiet

- **A check that has stopped checking turns red.** A check can switch itself off and still pass: the repeated-code check once passed everything because its settings file held a comment. Now, when a change touches a check's settings or the version of a tool behind one, each check is handed a small piece of code that is wrong on purpose. A check that lets it through is named, and the change can't be published. Other changes skip this, so they take no longer.
- **Wrong-typed code is caught before you see a preview.** The type check used to run only while the preview was built, after the required check had passed. It now runs with the required check, and on your assistant's computer before work is saved. It also reads the server's test files, which nothing read before.
- **A small app keeps to its own folder.** A small app may use its own files and the shared parts and helpers. One that reaches into another app, a main page, or the server's core fails the check, which names the file. The supplied apps already keep to theirs.
- **WongStack's own scripts keep the testing they have.** 92 of every 100 of their lines are tested, and the floor that stops this from falling moves up from 85 to 92. This changes nothing in your project.

[Mini apps](wiki/stack/mini-apps.md#the-rules) says when a check is made to prove itself, and holds the folder rule.

**Updating.** Nothing needs doing by hand. After the update, the checks also read your app's types, test files included, and keep each small app to its own folder. If a check names something in a screen or a test your assistant built, the update's plan lists it and your assistant fixes it.

## 36.3.0 — /dream keeps your memory and wiki current

- **You can type `/dream`.** Your assistant goes back over what memory has gained since the last dream and brings your wiki up to date. It runs on the model you already use, and only when you type it: your assistant never starts one on its own.
- **It tidies memory first.** Duplicate facts merge, a contradicted fact gives way to the newer one, and an answered open thread closes, so the wiki is updated from clean facts. Memory still tidies itself in the background between dreams.
- **It adds what is worth keeping.** Each new fact is tested by the wiki's own rule: will this help a future task that is not this one? Those that pass go on the page that owns them. The rest stay in memory.
- **It cleans up, which is the main job.** It re-reads your own pages against memory, the files they link to, and each other, longest unchecked first, up to twenty a dream. It corrects what is out of date, merges duplicates, moves a fact to the page that owns it, and fixes links.
- **It checks the source before it changes a claim.** A fact that was the assistant's reading of you, not your words, is not written as your preference.
- **It edits only your own pages.** A discrepancy on a page WongStack ships is listed in its report, so you can say *fix those*.
- **It publishes through the normal checks**, with no question first, then tells you each page it changed and why. Where a change is half built, it stops and edits nothing.
- **You can look first.** `/dream --dry-run` lists the edits it would make and publishes nothing.
- **`/close` places facts by the same rules**, written once.

[Wiki dream](wiki/development/wiki-dream.md) says when to run one and how to undo it.

**Updating.** Nothing needs doing by hand. You can now type `/dream` to bring your wiki up to date from what your chats learned. It runs only when you ask, and `/dream --dry-run` shows what it would change first.

## 36.2.1 — Notes from the first real routines

- **The routines page says how long a run takes.** About 10 seconds to start, then 1 to 3 minutes for a small task on Cloudflare's own models, and up to 10 for one that searches memory and leaves a note.
- **It names what Cloudflare says when a model needs credit.** Picking Claude or GPT with no credit loaded gets *402 Insufficient wholesale credits*, and your routines keep the model they had.
- **The memory page says how a scheduled run writes a note.** A run has no chat session, so it leaves the session out; otherwise the note is held for a chat that never comes.

**Updating.** Nothing needs doing by hand.

## 36.2.0 — The project key is asked for when you share the project

- **Setup no longer mentions the read-only GitHub key.** Its last message dropped the line *One step is left before teammates can install the project*, and an update no longer lists the key as a to-do. If you work alone you are never asked. A project kept in Cloudflare needs no key and was never asked.
- **A person's panel has one tick: *Can install the project*.** It replaces the *None / Read* choice for *Project code* under *Keys no ticked app uses*, and the sentence *Project code is shared separately*. It is off for a new person. A role's panel has the same tick, so a whole role can get the project. *Keys* still lists *Project code*, and a tick is the same choice as *Read* there.
- **Ticking it asks for the key when the app still needs one.** Right under the tick the panel says one step comes first and gives you the words to say to your assistant, *Let teammates install the project*, with a button to copy the full request. Your assistant then sends the private link with the five GitHub steps. You can save the tick straight away: the person gets the project as soon as the key is in. A manager reads that the step is the owner's. *Project code* opened from *Keys* shows the same step.
- **The step names what is really missing.** An older install that has not yet told the app which project it hands out is told to finish Access setup, not to make a GitHub key.

[Employee access](wiki/stack/employee-access.md#give-an-app-and-its-level-in-one-place) describes the tick, and [the assistant connection](wiki/stack/project-git-route.md#the-owners-one-step-on-github) the key.

**Updating.** Nothing needs doing by hand. If your project is kept in GitHub and the app has no read-only key yet, Access asks for it the first time you let someone install the project. Anyone you already gave *Project code* keeps it, and shows as ticked.

## 36.1.0 — The key link says what happened

- **A key link that ends with nothing saved says whether you opened it.** Never opened: your assistant says so and asks whether the link loaded, before it sends another. Opened but nothing saved: it asks where you got stuck. Before, it could only say the link closed, and sent another.
- **A link that closed for another chat's link names that chat.** One private link is open at a time, so a key link nobody has opened closes when another chat needs one. The first chat now says which workspace took its place and offers a new link. Before, it could not tell this from a cancel.
- **Nothing else about the link changes.** The page looks the same, and an unopened key link still gives way to a newer one. Your assistant learns only a yes or no and a workspace's folder name: never a key, an address, or what was on the page.

[Secrets](wiki/development/secrets.md#receive-a-key-through-a-private-link) owns what the assistant says, and [API keys](wiki/stack/api-keys.md#give-it-through-the-private-link) is the plain version.

**Updating.** Nothing needs doing by hand.

## 36.0.1 — A "Used by" line that fits

- **The Keys list says what a key does in fewer words.** In Access, Project code's *Used by* line reads *Installs the project*, and Cloudflare's reads *Look-ups*. A key that apps use too still starts with the count: *1 app · Look-ups*. No line is cut short with "…" any more.
- **The opened key still says it all.** Its panel keeps *Installs the project, no app needed · Read only*, and the line under a key's level on a person or role is unchanged.

**Updating.** Nothing needs doing by hand.

## 36.0.0 — Schedules that run in your Cloudflare account, on any model key

- **Schedules run in your Cloudflare account, not through Paseo.** A clock there runs each one with your computer off, and `/routine` works the same in any app your assistant runs in. [Cloud routines](wiki/stack/cloud-routines.md) explains it.
- **Scheduled work takes one of two shapes, and `/routine` picks.** The same steps every time become a script in your app, built the usual way: a plan, a preview, then *publish it?* A step may still call an AI model. Work that finds its own way, such as finding news or `/improve`, gets a routine. `/routine` says which it picked before it makes anything, and you can change it.
- **A routine is an assistant in a short-lived cloud computer.** The clock starts a computer with a fresh copy of the project. The assistant there can search the web, read and change files, and run commands. It saves through the normal checks, and the computer is deleted when it ends.
- **Routines need Cloudflare's paid plan, about $5 a month.** On a free account `/routine` says so, gives the cost, and makes nothing. Scripts stay free.
- **You pick the model, and it runs through Cloudflare.** Your first routine asks which model to use, from a short list with one recommended. You paste no key, and Cloudflare bills its use. Some models there, such as Claude and GPT, need credit in your Cloudflare account. `/routine` tests your pick first and says so if it is refused.
- **Or paste your own model key.** Ask for the key link and paste one key: a Z.ai subscription key, Anthropic, OpenAI, Google, OpenRouter, and others. The assistant works out whose key it is, tests it, and tells you which service and model your routines now use.
- **Your first routine installs it.** Nothing is added until you ask for a routine. The first one lists what it adds to your Cloudflare account and asks first.
- **A scheduled run can't ask you anything.** It takes the safe choice, marks it as assumed, and leaves a note you see in your next chat. A run stops after 30 minutes, and a routine never runs twice at once. Every result shows how long the run took to start and to run.
- **A run gets only what it needs.** It gets this one project, a memory key, the model key, and any keys you name for it. It never gets your Cloudflare sign-in or the publishing key. The memory key is one made for runs: it can read and add the project's shared notes, but not your private facts or your chats.

**Updating.** Schedules now run in your Cloudflare account and need its paid plan, about $5 a month. Work that is the same steps every time becomes a script in your app and stays free. Any schedule you made before keeps running in Paseo until you delete it there. To move one, ask for it again with `/routine`, then delete the old one in the Paseo app. Nothing else needs doing.

## 35.2.2 — When a preview check needs a browser

- **A save that checks where a request came from is walked in a browser.** [Staging walkthrough](wiki/development/staging-walkthrough.md#walk-the-app-the-way-a-person-does) now says a plain request check sends no `Origin` header, so a save that needs one, such as a change in Access, is refused there and takes a browser check.

**Updating.** Nothing needs doing by hand.

## 35.2.1 — Access changes need a checked caller

- **A change in Access can't skip the sign-in check.** Every change to people, roles or levels takes a pass that says who is asking. Only the sign-in check hands that pass out now, and code that writes its own no longer builds.
- **Picking a manager needs the owner's pass.** The code that makes or unmakes a manager takes a pass only the owner gets, so a later change can't forget to ask *is this the owner?*
- **Nothing on the Access screen changes.** The owner and managers can do what they could before, and every refusal reads the same.
- **A check stops the old way coming back.** The tests fail, naming the file, when app code marks its own pass as checked.

[Access](wiki/stack/employee-access.md#managers) says what new code takes.

**Updating.** Nothing needs doing by hand, unless your own code builds an Access pass itself. That code now fails the type check, the step that reads the code for mistakes before it is published. Have it call the sign-in check instead.

## 35.2.0 — Screens that match

- **Every screen starts at the same left edge.** One wide frame holds Home, each small app and Access, and the logo in the top bar lines up with it. Every screen fills it: Home lays your apps side by side, a small app's fields share a line, and a table uses it all. Nothing jumps sideways when you move between screens.
- **Every row in an Access list is one line.** A person's row shows who, whether they can sign in, their role, and a count such as *2 apps, 1 key*. A row where an app can't do its job yet says *! 1 gap*. *You* and *Manager* sit beside the email. Roles, Apps and Keys follow the same rule, and the names show when you open one.
- **The four view names are the title.** *People · Roles · Apps · Keys* head the list under them, and the add button sits at the end of that line. Apps and Keys have nothing to add by hand, so a quiet line under their list says the assistant adds them.
- **A person, role, app or key opens in a side panel.** The list stays where it was, with that row marked. The panel has its own address, so a link or the Back button still works; on a phone it fills the screen. A key that isn't saved yet opens too and shows its next step there.
- **Every question is a popup.** *Remove?* and *Leave without saving?* open over the page with two buttons. What each says, and what each answer does, stays the same.
- **Connect your assistant is three numbered steps, reached from one place.** The card on Home is the one way in; the button on Access, and the box Access showed people who manage nothing, are gone. The popup says what an assistant is, has one main *Copy* button, names who you sign in as, and ends with what to ask and which apps it reaches. When it can't load it says so and offers *Try again*.

[Mini apps](wiki/stack/mini-apps.md#the-home-page-lists-the-apps) describes the frame, and [employee access](wiki/stack/employee-access.md#one-frame-on-every-screen) the lists and the panel.

**Updating.** Nothing needs doing by hand. A screen you built moves to the shared left edge and stretches to fill the wider frame; its address and data stay as they are. If one looks too stretched, ask your assistant to lay its fields side by side, as Hello and the tip calculator now do.

## 35.1.1 — What to do when the preview app refuses a key

- **A plain fix for a refused key.** When loading a new key puts it in the live app but the preview app refuses it, every later save fails a check. [Staging bindings](wiki/stack/staging-bindings.md#when-staging-refuses-a-key) now says how your assistant gives the preview app the key, and which command to avoid.

**Updating.** Nothing needs doing by hand.

## 35.1.0 — Connect your assistant installs the project

- **Connect puts the whole project on a person's device.** They paste a short setup text into their assistant and approve their app sign-in on that computer. The assistant downloads the project from the app's own address into a folder, and uses their apps from inside it. They need no GitHub or Cloudflare account, type no key, and install nothing by hand. Running the same step again brings the copy up to date.
- **The setup text is short.** It names the app, the checked installer and one step to run. The installer signs in, downloads, and reports what works.
- **You choose who gets the project, in Access.** *Project code* shows beside your keys, with two choices per person or role: None or Read. Nobody has it on the day this goes live but you. A manager can give it, as with any key.
- **A person without it sees Connect greyed.** The card is marked *No access*, opens nothing, and a click says *Ask your admin for access to Connect your assistant.*
- **The copy is for using, not for publishing.** A person can read the project and work in their copy. A change pushed to the app is refused. To let someone publish, you still add them where the project is kept, by hand.
- **Unticking or removing a person stops updates at once.** Their next download is refused. The copy already on their device stays there, and Access says so when you remove someone. The copy holds no keys or passwords.
- **An update never throws away what the person changed.** A copy with their own edits is kept as it is, and the assistant says the update was not applied. A folder that already holds other work is left alone.
- **Assistants already connected keep working** with their apps. A person gets the project once you give them Project code and they run Connect again.
- **Previews practise it too.** The practice list has one role with Project code and one person without.

[Employee assistant connection](wiki/stack/employee-project.md) owns how it works, and [Access](wiki/stack/employee-access.md#a-key-with-no-app) is where you give it.

**Updating.** The update runs the Access setup step, which tells your app which project it hands out. Then it depends on where your project is kept:

- **In Cloudflare, with no GitHub:** nothing to do by hand. The step connects the app to your project, and Connect installs it for the people you tick once the update is published.
- **On GitHub:** one step for you. Your assistant sends a private link with numbered steps. You make one GitHub key that can only read this one project, and paste it there once. Until then Connect works exactly as it does today for everyone, and Access says one step is left.

## 35.0.1 — Two notes on checks that fail without a cause

- **A check GitHub cancelled before it started is named.** [GitHub Actions](wiki/stack/github-actions.md) says how to tell one and to run it again, on the main branch too.
- **The repeated-code check's settings file takes no comments.** [Mini apps](wiki/stack/mini-apps.md#the-rules) says why: with one, the check passes everything.

**Updating.** Nothing needs doing by hand.

## 35.0.0 — Screens built from ready-made parts, not styled by hand

- **Every screen is built from one set of ready-made parts.** Buttons, fields, tables, menus, popups, boxes and labels come from shadcn, a well-known set of parts, on Tailwind, the styling tool it is built with. No screen keeps a style file of its own.
- **The look stays calm and familiar.** The device's own font, light or dark to match the device, black or white main buttons, the bar on top with *Sign out*, and each page at the width it has today. Spacing, corners and focus rings are tidier.
- **Access works as it did.** The four views, the tables, the role dropdown in the row, the notices and the *Connect your assistant* popup stay where they are. The `⋯` menu and the popup are ready-made now, so the menu also moves by arrow keys. On a phone each row still stacks into short lines.
- **Home and the Hello example are restyled the same way**, with the same words and steps.
- **Connect your assistant is a card among your apps.** The box that sat above the list on Home is gone. The card is last in the list, and a click opens the same steps in a popup over the page, for every signed-in person. The long setup text now wraps inside its box.
- **Apps a person can't use show greyed out.** Until now they were hidden. A greyed card is marked *No access*, opens nothing, and a click says to ask their admin for access. Opening its address directly is still refused. Every employee can now see the name and one-line description of every app.
- **Mini apps the assistant builds from now on use the parts.** When a screen needs a part the app does not have yet, the assistant adds it in one step. A check stops a screen from bringing a style file of its own.
- **The copied parts skip three checks.** The parts are code copied into one folder of the app. That folder is not held to *every line tested*, *nothing unused* and *nothing repeated*; the screens that use the parts still are.
- **Building takes a little longer.** The app gains several building blocks, so the first preview in a new workspace installs more.

[Mini apps](wiki/stack/mini-apps.md#the-rules) says how a screen uses the parts, and [the core stack](wiki/stack/core-stack.md#the-pieces) names the new pieces.

**Updating.** Nothing needs doing by hand. The built-in screens switch to the new parts. The assistant moves each screen you built onto the new parts too: the update's plan names every one, and each shows in the preview before anything is published. Your data and each screen's address stay as they are. The update is not finished while one of your screens still has a style file: a check names each one left.

## 34.0.0 — A private form replaces the live browser link

- **The live browser link is gone.** Your assistant no longer shows you its browser or lets you drive it, and *let me take over* opens nothing. Each kind of step has one simpler route.
- **A private form for sensitive details.** For card details, a backup code, or another lasting secret a site asks for, your assistant asks if you're ready, then sends a link to a plain form: one box per detail, labelled as on the site. A password manager or your phone can fill it in one tap. Your tap on the button, named as on the site, such as *Pay $45.00*, sends the details to the site and presses the site's own button once. That tap is your yes. Your assistant never sees what you typed, and the form never shows the site.
- **The form says how it went, and never sends twice.** *Sent* means the site moved on, and the chat carries on by itself. *Not accepted* means the site kept its page, say for a mistyped card: the form clears what it typed, and your assistant tells you what the site said and offers a new form.
- **Everything else on a form is asked in the chat.** An email, a name, an address, a choice, or agreeing to terms: your assistant asks you, types the answers itself, and shows you a picture of the page. It never ticks *I agree* without your yes.
- **Sign in with Google or Apple uses a saved login.** Your assistant opens the provider's own sign-in and logs in with the login you saved for it, or sends the password page for it. An emailed sign-in link is handled like a login code.
- **A step nothing can type ends with you.** For a picture puzzle, a passkey, or a login it can't get past, your assistant stops and gives you numbered steps, each with a direct link, to finish on your own phone.
- **Every private link goes through Cloudflare.** The password page, the key page, and the new form always open at a Cloudflare address, also when you sit at your assistant's computer; the `--local` option is removed. A link is sent only once it works from outside, so a quick tap no longer lands on a Cloudflare error page.

[When a step needs you](wiki/development/browsing.md#when-a-step-needs-you) lists each route, and [private links](wiki/development/browsing.md#how-private-links-work) covers what the three links share.

**Updating.** Let any private link that is open finish or time out before you update. Two things may need a hand. If a page of your own wiki links the *Hand the browser over* section of the browsing page, point that link at *When a step needs you* (`browsing.md#when-a-step-needs-you`): your wiki check names the page until you do. And the computer your assistant runs on needs Cloudflare's free tunnel tool, the small program that gives a private link its address, before its next password or key page: your assistant asks, then installs it.

## 33.4.0 — Access lists you can scan, in a frame that stays put

- **People is a table.** One row per person, with the same columns on every row: who, whether they can sign in, their role, and their apps and key levels. You are the first row, marked *Owner*. The page is wider on a computer so the columns fit; on a phone each row stacks into a few short lines.
- **Roles, Apps and Keys are tables too.** Each has its title on the left and its add button on the right. Apps and Keys have no button, so that spot says how one is added. The owner shows first wherever a list names who has something. Click a row to open it, as *Edit* did.
- **You change a role right in the row.** A person's role is a dropdown in the People table. A pick saves at once, and a box on top says what changed and offers *Undo*, which puts back what they had, their own ticks and levels included.
- **A row's buttons moved into one menu.** Each person's row ends with `⋯`, which holds *Open*, *Remove*, *Try again* and *Add back* as they apply.
- **The views and the notices stay in one place.** The four views, each with a count, show on every Access screen, an opened person, role, app or key included. Every notice shows in one spot under them. Leaving a page with changes not saved still asks first, from another view too.
- **Connect your assistant is a button that opens a popup.** The button sits beside the Access heading. The popup holds the same prompt and closes with *Close*, Escape or a click outside. Someone who manages nothing sees the steps on the page. Home keeps its box.
- **The top bar runs the full width.** On every page the bar with the logo spans the screen. Each page keeps its own width under it.
- **You can sign out.** *Sign out* sits on the right of the bar on every page. It ends your session in that browser, and the next visit asks for an emailed code. A site that is open with no sign-in shows no button.
- **Copy app link is gone.** Send people the website's address yourself.
- **A manager finds themselves in the table.** Their own row is marked *You*, where a separate *You can use* box sat, and the owner's row says who picks managers.

[Employee access](wiki/stack/employee-access.md#four-views) has the details, and [Cloudflare Access](wiki/stack/cloudflare-access.md#signing-out) covers signing out.

**Updating.** Nothing needs doing by hand. Your people, roles, levels and data stay as they are. If you changed the Access screen's own code, or the bar on top of every page, the assistant brings your changes onto the new ones and keeps each page at its width.

## 33.3.0 — Managers: people you trust can manage Access too

- **You choose who else manages Access.** A person's page has one new tick, *Can manage Access*, that only you see and set. Right under it the page says what it means: full trust. It works for a person with a role or with their own set.
- **A manager does what you do in Access, with three limits.** A manager adds and removes people, makes and edits roles, ticks apps and sets key levels, for anyone, themselves and other managers included. A manager can't pick managers, can't remove a manager, and can't change or remove you. Who the owner is stays a setup step, with no button for it.
- **Managing gives no app and no key.** A manager keeps their own apps, levels and home page, and does not hold every key as you do.
- **The lists show who manages.** People marks each manager and names the owner in one line. A manager sees what they can use, then the same four views you see, with a line saying who the owner is. A manager's row has no *Remove* for a manager.
- **Taking it back works at once.** Untick it and the person's next click in Access is refused, with no sign-out; they keep their apps and levels. Removing a manager ends it too, and adding them back later does not bring it back.
- **Each change records who made it.** No screen shows that record yet.
- **You can try it on a preview.** The practice list starts with one manager, so you can see the tick and the labels there.

[Employee access](wiki/stack/employee-access.md#managers) has the details.

**Updating.** Nothing needs doing by hand. Publishing the update adds the list of managers to your database by itself, and your people, roles, levels and data stay as they are. Nobody is a manager until you tick them. If you changed the Access screen's own code, the assistant brings your changes onto the new screens.

## 33.2.0 — An Access screen that is quicker to use and easier to read

- **An app's keys sit under its tick.** On a person's page and a role's page, ticking an app shows the level of each key it uses right there, so you give the app and pick the level in one place. Ticking still gives Read, never Read & write. A key two ticked apps share shows under both and is one level. Keys no ticked app uses sit in a short list below.
- **People and Roles show apps and levels as labels.** One small label per app and per key, with the level in words: *Stripe Read*. A line marked `!` says where an app can't do its job yet, such as *Hello can look up, not change*. A person with a role shows the role's name; one without shows *Own set*. A person with every app now shows each app, where the list said *All apps*.
- **Apps and Keys group who has what.** A key lists who has Read & write and who has Read on separate lines, and an app lists who has it as labels. Every list button says *Edit*.
- **Your own view uses the same labels.** Someone who is not the owner sees their apps and levels as labels too.
- **A save you can't miss, and no change lost by accident.** After a save the list opens with a *Saved* box on top, or a box that says the save did not finish. Leaving a page with changes you have not saved asks first.
- **The assistant can check your Access screens on a preview.** On a preview only, its checker opens and saves the owner's Access screens against the practice list, so it can click through a change and show you pictures. On the live app nothing changes: the checker keeps every app and never manages people.

[Employee access](wiki/stack/employee-access.md#four-views) has the details.

**Updating.** Nothing needs doing by hand. Your people, roles, levels and data stay as they are. If you changed the Access screen's own code, the assistant brings your changes onto the new layout.

## 33.1.1 — The Cloudflare key step finishes when the preview app can't take the key

- **The step that makes the read-only Cloudflare key no longer stops with an error.** Release 33.0.0 stored the key in your live app and then in your preview app. Cloudflare refuses a key for the preview app whenever a newer preview has been uploaded than the one in use, which is its normal state, so the step stopped after the live app already had its key.
- **The live app is enough.** The step stores the key in your live app, says in one line that the preview app is waiting, and finishes. When Cloudflare does accept the preview copy, it is stored too. Running the step again keeps the key your live app holds.
- **The check before publishing accepts that difference.** For this one key, which setup makes itself, the live app may hold it while the preview app does not. Every other key must still match in both.
- **Access on a preview says so.** In Keys on a preview, Cloudflare reads *Not on previews yet*, with nothing to copy, because no step can finish it there. The live app is unchanged.

**Updating.** If your update to 33.0.0 reported an error from the Access setup step, the assistant runs that step again after this update: `provision.mjs access`, the setup tool's step that makes the read-only Cloudflare key. It now finishes, and the assistant saves the record it writes. If that step finished for you, there is nothing to do.

## 33.1.0 — Old features are re-checked before publishing

- **A passed check is kept.** When the check before publishing passes a promise about a page or a request, it saves the clicks and what the page showed, beside your code. It is kept only after it replays cleanly once, by itself, from fresh sample data.
- **Kept checks replay before a change goes live,** with no AI. The replay stops after 2 minutes. The areas your change touches go first, and any check that did not fit is named.
- **A replay that looks different gets one fresh look.** When only the page changed, such as a renamed button, the kept check is updated and nothing stops. When your change broke the old feature, the assistant fixes it, saves, and replays that check without asking. It stops and asks only when two tries did not fix it, or when the break does not come from your change.
- **Some checks are never kept:** one that needs your login, triggers an outside service or a timed job, or carries a password.
- **Publishing takes a little longer:** up to 2 minutes for the replay, and one more short save when a check was kept or updated. Checks in the middle of a change stay as fast as today.
- No new tool, AI key, or dependency. A project whose staging can't be rebuilt from sample data keeps and replays nothing, and the check says so. [Kept checks](wiki/development/kept-checks.md) explains it all.

**Updating.** Nothing to do; the usual update delivers this. The first kept checks appear at your next publish that has a promise about a page or a request.

## 33.0.0 — Read or Read & write for each saved key, and roles

- **Each saved key gets a level per person: None, Read, or Read & write.** Read lets a person, and their assistant, look things up with that key. Read & write also lets them change or send things. A level is set once per key and holds in every app. Lowering one takes effect on the person's next request, and a refused request says which key and which level it needed.
- **Access has four views: People, Roles, Apps and Keys.** People opens first, as before, and each person's line also shows their role and key levels. Keys lists every key your app holds, whether it is saved, what uses it and who has which level. Apps is the quick way to give an app and the keys it needs in one place. A key's value is never shown.
- **A role gives several people the same access.** A role is a named set of apps and key levels, such as *Sales*. A person has one role or their own set, never both. Changing a role changes everyone in it on their next request, and removing a role leaves its people with what they had.
- **Ticking an app gives Read on the keys it uses, never Read & write.** Letting someone change things is always your own choice.
- **An app can only use the keys it lists.** Before, every app was handed every saved key, so nothing could say truthfully what an app reaches. Each app now names its keys and gets only those, and Access shows that same list. This is the breaking part: an app that lists no key gets none.
- **A key can work with no app.** Some look-ups belong to a key alone, and a person with that key's level can run them with no app ticked.
- **Cloudflare look-ups, Read only.** Setup makes a second, read-only Cloudflare key for your app; your main token stays on your computer. A person you give *Cloudflare: Read* can have their assistant look up settings, logs and usage. They can change nothing, they can't read your app's database, files or memory through it, and nobody is handed the key.
- **Nobody loses anything when this arrives.** The first time you open Access after the update, each person keeps exactly what their apps already use, as their own set. Nobody has a role or Cloudflare look-ups until you give them.
- **Each person sees what they can use.** Their own Access page lists their apps and key levels above the setup box. Previews hold practice roles and levels too.

**Updating.** Your people, their apps, your pages and your data stay as they are. The assistant does three things for you. First, for each app of your own it reads the code, lists the keys that app already uses, and adds each key to the app's key list with a name you will recognise, so every app keeps working; a check stops the update before publishing if one is missed. Second, it publishes, then runs `provision.mjs access`, the setup tool's step for Access, which makes the read-only Cloudflare key and stores it in your live app and your preview app. Third, it tells you to open Access once, which turns levels on with everyone keeping what they have. If your saved Cloudflare token can no longer make keys, the update still finishes: Access shows *One step left* beside Cloudflare, and the assistant sends you a private link to paste a token that can. Sample data you wrote for previews keeps working; the update adds a practice role and practice levels beside it.

## 32.0.1 — Access can read the sign-in list on the live app

- On the live app, Access said *The sign-in list could not be read yet* and every person you added stayed on *Can't sign in yet*. The app asked Cloudflare in a way the live app refuses, so the question was never sent. It now asks in a way that works, and lists everyone who can already sign in.
- Adding a person puts their email on the sign-in list, and removing one takes it off.
- The app's key is as safe as before: if Cloudflare ever points the app somewhere else, the app stops and the key is not sent on.
- A new check fails if app code asks in the refused way again.

**Updating.** After the update is live, open Access once: the notice goes. A person you added while the notice showed still reads *Can't sign in yet*; press *Try again* beside them and they can sign in, with no need to add them again.

## 32.0.0 — Company actions an assistant can use without guessing

- **A wrong input says which part is wrong and why.** The answer used to be only "Invalid input". It now lists each wrong input by name with the reason, so the assistant fixes it on the next try.
- **Search finds an action by its words, in any order.** "look up order" now finds an action whose name or description holds all three words, not only that exact phrase.
- **Every input of an action says what it is.** A new action whose input has no one-line description fails the checks, which name the action and the input.
- **A write can name the action that confirms it.** When a write times out, nobody knows whether it happened. The action that changes something can now name the read action that shows the result, and the assistant is told to run that one before trying again. Nothing is repeated automatically.
- **A failed call is reported as a failure.** The assistant's helper used to print the error but report success, so a script carried on. A call that returns an error now ends as failed.

[Company actions](wiki/stack/company-api.md) has the details.

**Updating.** Two things change for an existing install. First, add a one-line description to each input of each action your assistants use; until then the checks fail and name the action and the input, so ask the assistant to add them as part of the update. Second, a script of yours that calls `company-api.mjs call` (the helper that runs a company action) and read a failed call as a success now sees a failure, and stops unless it handles one.

## 31.4.1 — A link to the fork steps

The guide to making WongStack your own now links the fork steps in WongStack's contributing guide. They moved there from the README, which is now shorter.

**Updating.** Nothing to do; the usual update delivers this.

## 31.4.0 — Install with one Cloudflare account

- A new install on Mac or Linux can now live in one place: your project's files, its checks, its previews and its publishing all sit in your own Cloudflare account. No GitHub account and no server is needed. [The Artifacts route](wiki/stack/artifacts-route.md) explains it.
- It needs Cloudflare's paid plan, about $5 a month. Setup looks first: on a free account it stops before making anything, says the cost, and offers GitHub, which stays free.
- Every change is still checked before it goes live, now inside your Cloudflare account. A change that fails its checks is never published.
- These installs have no pull requests. You review the plan's page and the private preview, then answer *publish it?*
- For now it is one person per project, on Mac and Linux. On Windows, setup offers GitHub.
- Anyone who asks for GitHub still gets it, unchanged.

**Updating.** An install that uses GitHub needs to do nothing: it keeps its repository, checks, pull requests and publishing as they are. The update adds the new route's files, which stay unused, and nothing asks you to move.

## 31.3.0 — Fewer steps, faster tasks

- Saving takes one command once the files are chosen. It commits, uploads, opens or updates the change on GitHub, waits for the checks, and returns the result, the preview link, and what to do next. A failed check comes back with its cause, so nothing is looked up twice.
- Publishing takes two commands around that save: one to prepare, one to finish and look at the live app.
- A finished build is checked on your computer before the first upload, when its tools are installed there, and mistakes are fixed first. GitHub's checks still decide whether a change can be published.
- The main assistant waits quietly while its helper builds, with one short line now and then.
- The save and publish instructions are about a quarter shorter.

**Updating.** Nothing to do; the usual update delivers this. Checks run on a computer only where its tools are installed. Elsewhere the assistant says so in one line and carries on as before.

## 31.2.1 — A check that needs the live app is not a task

The staging-walkthrough guide now says where a check that can only run after publishing goes: it is kept as open work in memory, not written as a task in the plan. A task like that could never be ticked before publishing, and an unticked task stops the publish.

**Updating.** No action needed. The usual update delivers the new wording.

## 31.2.0 — Sign in and connect your assistant

- **Access opens for the owner.** A new mini app, Access, lists the people who can sign in and the apps each may use. The owner is the sign-in email setup recorded: open Access with that email and the list is there, with no hidden settings and no commands.
- **Add person does everything in one save.** Type an email, tick the apps, save. The app records the choices and adds the email to the sign-in list itself. One line per person says whether they can sign in, and *Try again* shows only when that step failed.
- **Nobody loses an app.** The first time the owner opens Access, everyone who could already sign in is listed with every app ticked. Until then, everyone keeps every app. A person added later starts with none, and a newly built app shows up unticked.
- **The same choices apply everywhere.** App cards, direct visits, app calls and assistant actions all check a person's current apps. Unticking an app blocks their next request, even while they stay signed in.
- **Removing a person blocks them at once and signs everyone out.** Their app use stops with the save. Taking them off the sign-in list ends every open session, so the people who remain sign in again. This can't be undone.
- **A preview has its own practice list.** On a preview link the owner can add people and choose apps to try the screen. Those choices stay on previews and never touch the real sign-in list.
- **Everyone gets the setup prompt.** Home and Access show one *Connect your assistant* box. Copy the prompt, paste it into an assistant on any computer, even in an empty folder, and approve the same sign-in there. The prompt holds no keys.
- **Access to the project's code stays separate.** Signing in to the app gives none; the owner grants that where the code is kept. Memory setup is separate too.

**Updating.** Your apps, pages, branding, customer data and memory stay as they are, and everyone who can sign in keeps every app until you untick one. The update adds your sign-in email to the app's settings file, so Access knows you are the owner. It then runs `provision.mjs access`, the setup tool's step that makes one new Cloudflare key and stores it in your live app only. The key can change sign-in rules across your Cloudflare account; the app uses it only for its own sign-in list. If your saved Cloudflare token can no longer make keys, the update still finishes: Access opens, saves app choices, and says one step is left, and the assistant sends you a private link to paste a token that can. A site that is open with no sign-in is unchanged: turn the sign-in on first.

## 31.1.0 — Learn from chats where the assistant struggled

- When a chat is saved, the assistant also writes a short note for each real moment of trouble: you corrected it, you typed your own answer instead of picking a choice it offered, a step failed again and again, or it hunted a long time for something. A smooth chat gets none, and a note never holds anything private.
- `/improve` reads those notes first, so a problem a real chat showed comes before one found by reading the project alone. You run it the same way as before.
- When the trouble is a mistake a machine could catch, `/improve` builds a check that fails, not one more written instruction. A written rule is kept for judgment calls.
- Fixing a problem closes its note. A note nobody acts on closes by itself after 30 days.

**Updating.** No action needed. The usual update delivers this, and notes begin with the next saved chat; older chats are not re-read.

## 31.0.2 — A memory area for WongStack's own landing page

Memory's list of areas gains one entry, for the landing page kept in the WongStack source. Your install has no such folder, so nothing changes in how memory files or finds your facts.

**Updating.** No action needed.

## 31.0.1 — Read a test file before deleting it

The change-loop guide now says to read a test file before deleting it along with its code: a test that guards files that stay is moved, not deleted.

**Updating.** No action needed. The usual update delivers the new wording.

## 31.0.0 — One way in: your own computer

- WongStack now installs one way: from your own computer, with your own GitHub and Cloudflare accounts. That route works exactly as before.
- The `server` folder is gone: the script that turned a fresh server into a workspace, the helper that ran on that server, and the installer it used.
- The pieces for projects hosted by wongstack.com are gone too. Setup, save, publish and resume no longer look for a hosted project first; they go straight to their GitHub steps.
- The guides describe one route. The managed-projects page is removed, and nothing promises a hosted service.
- The automatic checks no longer build a hosted starter or test the server pieces, so each run has less to do.

**Updating.** An installed project needs no step: the usual update removes pieces it never used. If you set up servers from the `server` folder of your own copy of WongStack, keep them by staying on version 30.10.0, or by copying that folder from 30.10.0.

## 30.10.0 — Build first, check once at the end

Build the complete change and its tests before automatic verification. Reuse the exact saved revision for the preview walkthrough, keeping required final checks and fresh evidence. Failed checks still get repairs and affected rechecks.

**Updating.** Existing per-part test checkpoints move to the end of the build. No account, credential or hosting change is needed.

## 30.9.0 — Clearer drawings in plans

- A plan's drawing now fits what it explains, not one column of steps. Steps run in one straight line, with what can go wrong in a row below.
- A back-and-forth between two parties, such as you and the assistant, gets its own drawing, showing who asks whom, in order.
- A thing that moves through stages, such as an order or a plan, gets a drawing of where it can stand and what moves it on or back.
- A changed flow is drawn before and after, with a `+` on what is new, as a changed screen already was.
- Two little-used patterns, the titled frame and the split that joins again, are gone to make room. Drawings stay plain text that reads on a phone.

**Updating.** No action needed. The usual update delivers the new drawing guide.

## 30.8.0 — A staging playground, and a look at the live app

- The check before publishing starts by wiping staging back to its made-up sample data, then creates, edits, and deletes freely, with no asking and no tidying up. Checks take turns, so two chats never trip over each other.
- A change that adds or alters a feature also adds the sample customers, orders, or records its check needs. A check that finds no sample data for a promise names it.
- The check uses an outside service, such as payments or email, only when staging has its own test key for it. A service still on the live app's key is left alone and named, so no real customer is emailed or charged.
- A job that runs on a timetable is started by hand in staging, so its work is checked before publishing.
- After publishing, the assistant waits for the release and opens the live app once, looking only. If the release failed or the app does not open, the same chat says what is wrong, builds a fix, and asks *publish it?*.

**Updating.** The usual update delivers this, and each check now wipes staging's data first. Staging uses the live app's keys unless you give it its own, so checks leave payments, email, and similar services alone. To let checks use one, give staging its own test key: copy the file `app/.dev.vars` to `app/.dev.vars.staging`, swap that service's key for its test-mode key, then ask the assistant to load your keys into staging.

## 30.7.0 — Safer building and publishing

- An answer you give in the middle of a build is written into the plan before the build carries on, so the next builder does not ask again or guess.
- A plan that deletes or reshapes data, sends a message, or removes a key says in one plain line that it can not be undone, and the build report repeats that line above the publish question. A change that can simply be reversed stays silent.
- When a check fails, the assistant first lists every failing check and what its log shows, then fixes them together in one go. A failure the change did not cause is run again once and, if it still fails, reported to you with no code edit.

**Updating.** No action needed. The usual update delivers the new wording.

## 30.6.0 — Check more than the web preview

- Verification can use captured command-line behavior from automated checks beside the web preview, with evidence tied to the version being reviewed. Missing access to one surface leaves independent checks available.
- Comparable earlier results show what a fix changed. Focused checks follow confirmed consumers and reopen saved results to confirm they last; practical checks for discovered bugs stay in the project's tests.

**Updating.** Preview checks need no setup. For command-line behavior, add a project-owned capture recipe and an observation step to your existing GitHub Actions checks. GitHub Actions is the currently supported capture host.

## 30.5.0 — Recall original wiki and OpenSpec evidence

- Ask one task question to retrieve permitted live facts and cited original document passages within a shared context budget.
- Current guidance is the default; proposed work and historical decisions keep explicit scopes and source labels. Changed sources are verified against this checkout with fresh keyword fallback.
- Optional pinned local QMD setup adds meaning-based search; ordinary lookup never installs packages or downloads models, and startup hooks stay model-free.

**Updating.** The usual update delivers working keyword recall. To enable meaning-based search on a supported computer, ask the assistant to run the documented document setup command; it installs a local search tool and downloads its models outside your project. Your fact store and credentials keep their existing access.

## 30.4.0 — Prepare account-free hosted projects

- The test workflow uses one portable check entry point with the whole change's base and exact saved head. It keeps test discovery, documentation-only skips, and the existing check and wiki reports together.
- Quality checks still report after failed installation or tests. The existing GitHub staging deployment runs independently.
- Prepare a separate HTTP/static hosted starter with pinned dependencies and private native previews. A negotiated workspace job verifies the project and reuses its checkout without personal provider sign-in or memory provisioning.
- Hosted setup requires a verified private handoff; a repository marker alone stops with reconnect guidance.
- Delivery verbs retain their plans and archives while a small hosted adapter records the exact candidate, private preview and approval. Publication remains pending until provider, live identity and saved main all agree; existing GitHub delivery stays supported.

**Updating.** The usual update adapts the test workflow and adds its shared check script. Existing GitHub projects keep their current setup and staging. Managed creation remains unavailable until the service integration and complete acceptance checks are finished; no starter is published by this update.

## 30.3.0 — Better thinking before a plan

- Exploration follows the relevant work, compares distinct approaches when a choice matters, and separates facts from assumptions and missing evidence.
- Questions follow their prerequisites. Changed premises reopen affected choices while unrelated answers stay settled; independent choices can move ahead of missing facts, and unanswered material preferences stay open before planning.

**Updating.** No action needed. The usual update delivers the exploration guidance.

## 30.2.0 — Company actions and memory discovery for agents

Employees can discover and call approved app actions using their own company login; service keys stay on the server. One helper also describes existing memory searches and topic reads with their existing access. API guides and request checks come from each action’s definition.

**Updating.** Choose which existing actions your team’s assistants should use. Add descriptions around those handlers through review, keeping their paths and access checks. Keep memory’s current credential and production target. Older installs can connect an explicit company origin until their public install record is filled. Company login must work before employee company access is available.

## 30.1.0 — See memory facts with their evidence

- Ask for a fresh brief of eight current facts by default, or up to twenty on request, within 6,144 bytes. It keeps the most relevant whole entries before grouping, with compact dates and source pointers. Facts keep their original words, and source access keeps its existing permissions.
- Structured search returns the same selected facts as ordinary search. A source-repo evaluation reports keyword matches and harder wording misses separately; it makes no claim that retrieval accuracy improved.

- Add explicitly experimental bounded extraction: tool-free Claude fact selection, task-wide byte/work allowances, verified fallback, and synthetic coverage/usage comparison. Codex remains a visible unsupported-host fallback until isolation can be established. Ordinary search, brief defaults, and startup loading stay unchanged.

**Updating.** No action needed. The memory commands arrive with the usual update; no data, configuration, or startup change is required.

## 30.0.0 — Machine-owned memory

- Private facts and transcripts follow a stable local installation ID across chats and linked workspaces. Repository contributors use trusted machine credentials to load and contribute team knowledge automatically; reader facts remain private.
- Normal email login through setup’s app link labels that machine, including existing machine-owned notes. Authors and permissions stay unchanged; unrelated visits identify no machine.
- Credentials last until explicit replacement or revocation. GitHub enrollment, account caps, and scheduled renewal are removed.

**Updating.** After the reviewed app update deploys, the admin runs the memory migration command, then replaces existing keys through trusted issuance and private-file installation. Shared history stays available. Historical private notes and transcripts remain unassigned and admin-readable; old local cache and pending work are not adopted. Use setup’s machine-context app link for ordinary login labels. No historical ownership remapper or extra service is included.

## 29.17.0 — Restore independent task chats

- Before planning, the assistant still sees this repo's other workspaces, their plans, and open pull requests. When work overlaps, it asks whether to keep going here, work there instead, or narrow the request.
- Remove the instructions for task chats to message each other, agree on responsibilities, update titles, and recover peer conversations. Each chat returns to focusing on its own task.

**Updating.** No action needed. The usual update removes the retired coordination guide and restores the previous instructions. Existing plans, release history, and publishing checks stay in place.

## 29.16.0 — Finish safe preview checks before asking for help

- Preview checks complete every independent safe check before bringing you in. One help list names the remaining checks, the login, permission, or manual action needed, and what each should show.
- Writes and deletes use disposable staging data with known cleanup and test integrations. Shared data and real-world actions keep their permission boundaries; an unsafe check stays unverified while the others run.
- Safe simulations cover as much of blocked checks as possible and explain what remains unproven. You can skip selected remaining checks or all of them; skipped checks stay unverified and are not requested again unless you reopen them.
- After you help, the assistant resumes the remaining checks and repeats completed checks only when their conditions changed.

**Updating.** No action needed. The updated skill and guide arrive with the usual update; no data or configuration migration is required.

## 29.15.0 — Use cf for Cloudflare management

- The assistant uses Cloudflare's cf tool for authorized account inspection and one-off resource work. A dedicated guide explains how to find commands and use the existing account credentials.
- Setup and app publishing keep their existing workflows. The tool stays optional and adds no project dependency or customer sign-in requirement.

**Updating.** No action needed for existing apps, and no migration is required. The assistant installs the optional Cloudflare management tool on its computer when a task needs it, following the existing installation convention.

## 29.14.0 — Smoother key link

Giving your assistant a key now takes one page and about a minute.

- **Everything is on the link's page.** It shows a plain name for the key, a button that opens the service's key page, and a few short steps, above the box. The assistant writes them for that service when it sends the link; nothing per service is stored. With no steps, the page looks as before.
- **The link comes straight away and stays open for 30 minutes**, up from 10, with no *Ready?* question. The page shows the time left. A link you haven't opened closes early when another private link is needed on the same computer; the assistant then offers a new one.
- **The key is tested when you save.** When the assistant knows a harmless request that proves a key works, the page tries it once and says *Works*. A key the service refuses is not saved unless you tap *Save anyway*. With no test, or no answer, the key is saved and the page says it was not tested. The page names the address it tests against.
- **Paste with one tap, and long keys work.** *Paste* fills the box from your clipboard. A key over several lines, or a small key file such as Google's, is accepted: paste it, or pick the file, which your device reads itself.

The password link and the live browser link keep their *Ready?* question and their 10 minutes. A key still never passes through the chat, a log, or a published file.

**Updating.** No action needed. The link's scripts and guides arrive with the usual update.

## 29.13.1 — A check that needs the published change is a thread

- The preview check page says what to do with a check only the published change can pass: record it as an open thread and run it right after publishing, not as a task that can never be ticked.

**Updating.** No action needed.

## 29.13.0 — Keep the pictures from a preview check

- A preview check keeps its pictures. They go into the private storage that holds the chat transcripts, and the report on the pull request links each one. Only people who can log in to your app can open a link.
- Ask in chat for a past check's pictures, and the assistant shows them again.
- When pictures aren't kept, the report says so and why: the Cloudflare account has no storage, the site has no login yet, or the live site doesn't serve them yet. It no longer names a file that is already deleted, and the verdict is unaffected.

**Updating.** The update adds two lines to the app's entry file, `app/worker/index.ts`: one loads the picture route, and one sends `/_walk/` addresses to it after the login check. Pictures are kept from the first check after your next publish; until then the report says the live site doesn't serve them yet. A public picture folder (`WALK_MEDIA_BUCKET` and `WALK_MEDIA_BASE_URL`) keeps working and still shows its pictures inside the report.

## 29.12.0 — The preview check says how much it showed

- When part of a promise can't be shown on the preview, such as an email being sent, the check marks that promise *partly shown* and names the part, in place of a plain pass. The overall result is still a pass when nothing was contradicted.
- Passwords, keys, and tokens are removed from a check's evidence and its report before anything is posted.
- The page that explains how the check works states what was measured: fresh agents walked 20 past checks again and disagreed with none, and the check passed none of 30 planted mistakes.

**Updating.** No action needed. Reports on your pull requests gain a "partly shown" mark and, when something was removed, a line saying so.

## 29.11.0 — Keep an existing server and private project

- Hosts can check and prepare an existing Ubuntu workspace without replacing compatible tools, services, files or GitHub identities.
- The source agent supports a chosen workspace account and reports private-project dependencies, configuration and Paseo separately, with safe retries. Its root runtime stays separate from writable user tools, and revoked preserved agents stop without changing shared Paseo.

**Updating.** Installed projects need no action. Server hosts must support contract 4 and check the preservation manifest before enabling existing-server attachment. Contract 4 does not include the separate Artifacts capabilities. Existing agents keep their pinned source; choose this release when rebuilding or explicitly enrolling a compatible server. Review the project's required setting names before marking its code workspace ready; do not copy production secrets.

## 29.10.0 — Task chats coordinate directly

- Chats find overlapping work by current titles and confirmed task context, then exchange brief messages with its owner. Each keeps its own task and publishing approval; agreements stay in existing plans.
- Each chat keeps its title aligned with meaningful task changes. Busy owners keep working, and dependent work waits until safe contact is available.

**Updating.** No action needed. Direct messages need the optional Paseo app; without it, the assistant still finds other saved and unsaved work and asks when an overlap cannot be resolved.

## 29.9.0 — Windows setup handles folder links

- Setup readies Windows folder links automatically, turning on the needed setting when links fail. Approve Windows' permission window if it appears; the assistant runs the commands and checks the links before installing.
- The README's copied message includes the setup guide's address, so the assistant can start before it finds the setup command.

**Updating.** No action needed. This changes fresh setup; existing projects keep their settings.

## 29.8.0 — Make WongStack your own

- A guide explains how to customize a fork's defaults, install it with one request, and keep projects updated from it.
- Easy setup uses the requested repository's guide, tool requirements, and payload, and records that source for later updates. With no custom source, it uses the original WongStack.

**Updating.** No action needed. Existing projects keep their recorded source. The guide arrives with the usual update.

## 29.7.0 — Log in with fewer taps

When your assistant meets a login or a code, you type less, and you get the live browser link only for steps only you can do on the page.

- **No saved password? You get the password page, with the website filled in.** You fill only your username and password, or pick them from your password manager, and tap *Save and continue*. The assistant logs in with it and carries on. You can still drop an export file there too.
- **A saved password that stopped working gets the same page**, with the website and your username filled in. You type only the new password, and it replaces the old one.
- **A code sent by email, the assistant fetches itself.** When its browser is already signed in to that email, it opens only the newest message from that site, takes the code, and says so in one line. It shows no picture of your inbox, and never logs in to your email just for a code.
- **A code sent to your phone or app is asked in the chat.** The assistant names the site and where the code went, you type it in the chat, and it carries on. No link.
- **"Approve on your phone" needs no link.** The assistant asks you to tap *Yes* in the site's app and waits.
- **A wrong or expired code is asked again**, after asking the site for a new one.
- **The live browser link stays for what only you can do on the page:** picture puzzles, passkeys, *Sign in with Google* or *Apple*, and backup codes. Passwords still never go in the chat.

The rules live on a new wiki page, [login codes](wiki/development/login-codes.md).

## 29.6.1 — Search memory with the words a note would use

The memory page now says that search matches word forms, not meanings: a question in other words can miss a note, so the assistant searches with the words the note itself would use.

## 29.6.0 — Memory finds what you mean and keeps itself tidy

Your assistant's memory now finds a note when you ask in other words, keeps its open questions tied to whoever should check them, and tidies itself on every save.

- **Search matches different forms of a word.** *Previews*, *checked*, and *checking* find notes that say *preview* and *check*. Filler words like *how* and *should* no longer pull in unrelated notes. A fixed set of real questions now runs in the automatic checks, so a later change can't quietly break search.
- **Every open question says who checks it, and stale ones close.** A new open question must name the step (*plan*, *verify*, *sync*) or the part of the code whose next visit should check it, or it isn't saved. Older ones get that label where their own words name one. One left unchecked for 30 days closes as *never checked*, and stays searchable.
- **Labels stay clean.** Look-alike labels merge under one name, so a search on *memory* also finds notes labelled *memory-worker*. The person who set up memory can now correct a label's description, and each code-area label's description follows the shipped list.
- **The simple tidying runs on every save, as plain code.** Labelling notes by folder, merging look-alike labels, and closing stale questions happen each time memory saves, with no AI and no waiting. The occasional AI tidy-up keeps only the work that needs judgment.
- **Notes about a folder show up on their own.** The first time the assistant changes a file in a folder during a chat, that folder's open questions and newest notes appear before the edit, once per folder. It works in Claude Code and in Codex; Codex asks once to trust the new step.

**Updating.** After this update is live, the person who set up memory runs `node .claude/skills/memory/scripts/memory.mjs migrate` once, to rebuild the search index so it matches word forms. Search works as before until then.

## 29.5.0 — Wiki pages stay short, titled, and their section links work

Every publish now checks each wiki page the way code is checked, and the three longest pages are split into shorter ones.

- **A page over 3,000 words fails the check.** The message names the page and its length, and says to split it by its sections into pages beside it. A long page is slow to read and costly for the assistant to load.
- **A link to a section must land on a heading.** A link like `browsing.md#hand-the-browser-over` fails when that heading is renamed or moved, naming the page and line that link it.
- **Every page opens with its title and a sentence.** A page with no `#` title, two titles, or a list straight after the title fails, because a reader who lands from search needs the first line to say what the page is.
- **Three long pages are split.** The deploy pipeline, browsing, and session memory pages each keep their address and their opening sections. Their longest later sections move to new pages beside them: [staging bindings and secrets](wiki/stack/staging-bindings.md), [CI on GitHub Actions](wiki/stack/github-actions.md), [when a site blocks the agent's browser](wiki/development/blocked-sites.md), [save your passwords](wiki/development/passwords.md), and [the memory key](wiki/development/memory-key.md). Each moved section leaves its heading behind with a sentence and a link, so links to it still work.
- **The wiki rules name the limit**, so the assistant splits a page before the check has to catch it.
- **A code-only change skips the wiki check.** It runs when a change touches any Markdown file or removes or moves a file, and the run page says when it skipped.

**Updating.** Your next publish runs the new checks on your own wiki pages too. Ask the assistant to split any of your pages over 3,000 words by its sections, and to fix any section link the check names. Five sections moved to new pages: *Twin every stateful binding* and *One declared list of secrets, two Workers* (now in `wiki/stack/staging-bindings.md`), *CI is GitHub Actions* (now `wiki/stack/github-actions.md`), *When a site blocks the agent's browser* (now `wiki/development/blocked-sites.md`), *Save your passwords* (now `wiki/development/passwords.md`), and *The memory key* (now `wiki/development/memory-key.md`). A link from your pages to one of those headings still works; a link to a smaller heading inside one, such as `memory.md#joining-through-github`, needs its page changed to the new one.

## 29.4.0 — One web of code, facts, wiki pages, specs, and past plans

When your assistant is about to change part of your code or a wiki page, one lookup now brings up everything tied to it, and every publish checks that no wiki page is lost.

- **One lookup shows everything linked.** Ask about a file, a wiki page, or a topic such as *mini-apps*, and you get its topic, the wiki pages and records that own it, the past plans that changed it, the pages that link to it, and the saved notes about it. Planning and building already run it before the first edit, so they get all of it.
- **Past plans come back when you touch the same code.** The five newest plans that named the file come first, then the ones about the same topic, so the assistant sees why the code has its shape before it changes it.
- **Each topic names the pages that explain it.** The topic list now names the wiki pages for each topic. Add your own pages beside your own topics, and the next update keeps them.
- **Every publish checks your wiki.** It fails when a page links to a page that's gone, when no other page links to a page, or when a section's main page skips one of its pages, and names each one. The assistant fixes it in the same change.

**Updating.** Your next publish checks your wiki's links for the first time. If it finds a lost page or a broken link, ask the assistant to fix the pages it names, then publish again.

## 29.3.0 — Link memory facts to the code they're about

A lesson your assistant saved about part of your code now comes back when a change touches that code, not only when a search happens to find it.

- **Each fact names the part of the code it's about.** A short list matches folders to areas, such as your app's server code to *worker* and the wiki to *wiki*. A saved fact about code gets its area, the way it already gets a topic.
- **Building a change loads the facts for the code it touches.** Before the first edit, the build reads which folders the plan names and loads the saved facts for those areas, so a warning about the server routes shows up before the routes change. Planning does the same for the files it expects to touch.
- **Older facts get their area too.** The background tidy-up re-saves each one about a mapped folder with its area, keeping its words, its date, who wrote it, and its link to the chat it came from. On a teammate's computer it changes only that teammate's own facts.
- **Your own folders can join the list.** Add a folder to `.claude/skills/memory/references/areas.json` with a name and a short definition, and the next update keeps it.

**Updating.** Nothing to do by hand: the next build loads areas, and the next tidy-up tags older facts.

## 29.2.0 — Setup from any folder, and a first message that gets to know you

Setup no longer needs an empty folder, and your starter site's first message now teaches the assistant who you are.

- **Paste the setup prompt anywhere.** In a folder that already has files, setup leaves it alone and installs into a new `wongstack` folder in your home folder, or `wongstack-2` when that one is taken. It tells you where it went and to open that folder in Paseo next time.
- **"Make it yours" gets to know you.** The box's message now asks the assistant to ask first, then skim your Claude Code and Codex chats from the last 30 days on this computer, ask two or three short rounds of questions, and save short notes about you before it makes the page yours. On a computer with no past chats, it goes straight to the questions.
- **Your past chats are read safely.** The assistant reads them through a small built-in tool that keeps only what you typed, hides passwords and keys, and keeps the reading short. The notes it saves never hold passwords, keys, or copies of your chats.

**Updating.** The new message reaches your home page only while the *Make it yours* box is still on it; once you've removed the box, it stays removed. Nothing to do by hand.

## 29.1.1 — Say why the assistant picks its own memory search

The memory guide now says why the assistant searches memory with its own words once it knows the task, instead of loading memory from your first message: what loads stays for the whole chat, and a search on your raw words pulls in unrelated notes.

**Updating.** Nothing to do by hand.

## 29.1.0 — Load what matters at session start

The briefing your assistant reads at the start of each chat now holds what applies to any task, and the assistant looks up the rest once it knows what you want.

- **Open questions on other work leave the briefing.** One line counts how many wait on each step, such as plan 3 or save 5. Open questions on the work you're on still come first.
- **Your own wiki page loads next**, up to a set size, with a line pointing to the rest. Then your newest preferences and decisions get the room the old notes took.
- **The assistant searches memory once it knows the task**, in its own words, before it acts on more than a quick question.
- **Open questions come back when their step starts.** Each one is tagged with the step that should check it, so `/plan` loads its few notes, not all of them. The background tidy adds the tag to older ones.

**Updating.** Nothing to do by hand: your next chat uses the new briefing.

## 29.0.1 — Say what you lose without Paseo

The required-tools page now lists everything that needs Paseo: chatting from your phone, closing a workspace, a browser hand-over waking the chat, and tidying idle workspaces. Nothing changes in how WongStack works.

## 29.0.0 — Mini apps live in the main app

A mini app used to be built a different way from the rest of your app, and could reach only the database. Now it's part of the main app: one way to build any page or tool.

- **Same addresses, same home page.** Each app keeps its own folders, its address at `/apps/<name>/`, and its card on the home page.
- **It can do more.** An app's server side can use your saved keys for outside services, such as a payment provider, and knows who's signed in. Your memory stays out of reach, as before.
- **The same checks as the rest of your app.** Every line of an app's code has tests. A change to one app runs all your app's checks, so it takes a few minutes, not seconds.
- **The home page never waits for its list.** The list is part of the page, so it no longer shows *Loading your apps…*. An app with no title or description fails the checks and names its folder.

**Updating.** The update moves each of your mini apps into the main app, at the same address and keeping its data, and shows each one in the preview before anything is published. You don't do anything by hand; the plan names every app it moves.

## 28.8.0 — Hosted setup finishes without a card

A wongstack.com server now finishes setting up your app even when your Cloudflare account has no card, the same way setup on your own computer already does.

- **Your site goes live with the login off.** When Cloudflare wants a card before it turns on the email login, the server install carries on instead of stopping, and your dashboard shows the login is off. Your memory stays private behind its own key.
- **Add the card later, then turn the login on.** Choose *Turn on the login* on your dashboard: the server turns it on and leaves the change for your assistant to publish. It never overwrites your work.
- **Older servers work as before.** A server built before this version still stops until the login is on.

**Updating.** Nothing to do by hand: installed repos never receive the server folder, and a site that already has the login keeps it.

## 28.7.0 — Setup finishes without a card

Cloudflare turns on the private email login only once your account has a card on file. Setup used to stop there and had to run again. Now it finishes in one pass.

- **Your site goes live without the card.** When Cloudflare wants a card first, the site goes live without the email login: anyone with the link can see it. Your memory stays private behind its own key.
- **The card is an optional last step.** The closing message lists three links to open in your own browser (add a card, turn on storage, pick the free login plan) and says what you miss without them. Tell the assistant when it's done: it turns the login on and publishes the change.
- **The final checks run themselves.** Setup checks your site with its own machine key instead of asking you to sign in by email code on every site. Opening your link and seeing your app is the human check.

**Updating.** Nothing to do by hand. A site that already has the private login keeps it, and the server installer still stops until the login is on.

## 28.6.0 — Get past sites that block the assistant's browser

Some sites show a *Verify you are human* check to the assistant's browser, or turn it away, and tapping the check yourself doesn't help. Now the assistant says so in one line and carries on in Cloudflare's own cloud browser, which many of those sites let in, such as Uber Eats and SkipTheDishes.

- **You stay logged in.** It copies just that site's login across before the switch and back after. Your other logins never move.
- **Hand-overs still work.** If Cloudflare's browser needs you, say for a login code, you get the same private link.
- **One setting flips the default.** Say *use the cloud browser first* if most of your sites block the assistant's own.
- **Nothing is disguised.** A site that turns both browsers away, like DoorDash, gets its link and the steps to do on your phone.

Cloudflare's browser runs on your Cloudflare account: the Workers Paid plan includes 10 browser hours a month, then $0.09 an hour, and the free plan 10 minutes a day.

**Updating.** Nothing to do by hand. The first time a site needs Cloudflare's browser, your Cloudflare key gives itself the one permission it needs, *Browser Run Write*, and the assistant tells you it did. New installs get it during setup.

## 28.5.0 — The server's helper lives in WongStack

The helper each wongstack.com server runs, which pairs devices, connects GitHub, installs WongStack, and copies a server, moves into WongStack's `server/agent/`, beside the setup script. A server built from WongStack or your fork runs the helper from that same copy, so a fork decides what its servers run. A running server keeps its helper until it is rebuilt.

- **A written agreement, version 1.** [`server/README.md`](server/README.md#the-agent) spells out every message between the helper and wongstack.com. Each check-in names that version and the commit the server was built from, so wongstack.com can check a fork before building from it.
- **No size limit on the setup script.** wongstack.com now downloads it, so a fork's setup script can grow freely.

**Updating.** Nothing to do by hand: installed repos never receive the server folder.

## 28.4.0 — Keep open questions from crowding the briefing

- **Room for decisions and preferences.** The briefing each session starts with still shows every open question on the work you are on first. Other open questions show only when under 30 days old, at most 8 of them, and a line says how many more there are and how to search them. Older questions stay saved and searchable.
- **A done check closes its question.** When a session saves what it learned, the save check also lists open questions that sound like what the session did, even ones filed under other work, and the writer closes each one it answered with a note of what was found.
- **The daily tidy-up closes answered questions** when a later note shows the answer.

**Updating.** Nothing to do by hand.

## 28.3.0 — Give the private links their own home

The tools behind the three private links (handing the browser to you, receiving a key, saving passwords) move out of `/verify`'s folder into their own hidden skill, `hand-over`. It stays out of your list of commands; the browsing and keys guides point the agent to it. The links look and work as before, and each session reads no more words at startup.

**Updating.** Let any open private link finish or expire before you update: it runs from the old folder, which the update removes. The update moves the files for you.

## 28.2.0 — You handle token websites

When a task needs a service's website to get or change an API key or token, the assistant gives you the service link and short steps for your own browser. It waits for new or replacement values through the private key link, or your confirmation for a change with no new value. Saved website logins, ordinary browsing, and existing authorized token management through APIs continue as usual.

**Updating.** Nothing to do by hand. Existing credentials and private key links need no migration.

## 28.1.0 — Check the preview toward a goal

- **One goal, not a script.** `/verify` states what a check must prove and what it may do on its own, and chooses how to check each promise. You still get pictures and answers from the live preview, a verdict, and one comment on the pull request, with the same limits: it fixes a failure in this change at most twice and never merges.
- **Plain checks.** Ask it to screenshot a page, test an address, or click through the app. It checks the address you name, else the live preview, shows what it saw in the chat, and posts nothing unless you ask.
- **Each point said once.** The walkthrough page keeps why a check works this way, and the how-to page keeps how to run one.

**Updating.** Nothing to do by hand.

## 28.0.0 — Business pages and previews require login

New standalone and managed installs protect pages, assets, APIs, mini apps, and old/new previews automatically with email login. Human sessions default to 30 days; machine and memory credentials keep their separate lifetimes. Deployment checks refuse publication without native Worker protection. Managed team changes retain owner/machine access and revoke the workspace's human sessions on removal, with failed provider work visibly pending.

Standalone installs also receive the Node version file their test and publishing workflows require.

The protected login address works for a first preview before business pages are published.

**Updating.** Review existing public pages, webhooks, protocols, and overlapping protection before the first updated push. Keep local business code and data; merge the signed login check instead of replacing handlers. Confirm the owner's reachable email and real team, attach protection to both existing Workers without a gap, and give the publishing key read permission to check it. Keep old versions protected. Managed workspaces also need their new encrypted management connection; report reconnection or failed membership/revocation work as pending until confirmed. Verify real email login, independent machine access, and memory before reporting the workspace private.

## 27.10.0 — Room to use the browser

Browser hand-over links separate the live website from its fields: switch between Page and Fill fields on a phone, or see both beside each other on a computer. Phone previews let you swipe up, down, left, or right through a readable login screen, then keep scrolling the website at its edges. Tap a supported text field on the page to open the phone keyboard; typing is shared with Fill fields. Wider forms expand the browser within its limits. Back and Forward arrows, a Reload icon, and a Return to start icon stay at the bottom so you can recover from an accidental click. Each has an accessible name and tooltip. Return to start opens the exact page where the private link began, even after visiting another website; when there is no browser history, Back and Forward explain that and preserve your typing and preview position. While the phone keyboard is open, the header, view tabs and navigation hide to give the selected field more room; they return when it closes, keeping your typing and the website's size.

**Updating.** Let existing private links finish or expire before opening another with the updated scripts. Saved logins need no migration.

## 27.9.0 — Improve toward an outcome

- **Ask for a useful result.** `/improve` finds and ships one supported improvement that makes the project more useful, reliable, or easier to maintain. Focus on an area or a desired outcome; the agent chooses its investigation using project goals, remembered problems, and current work.
- **Use the normal delivery process.** Invoking `/improve` authorizes one improvement through `/ship`, with its existing checks. The fixed scan, weekly rotation, and separate maintenance records are removed. Findings-only and no-change results remain available.

**Updating.** Nothing to do by hand. Existing area prompts and scheduled runs remain usable; no schedule migration is needed.

## 27.8.0 — A welcoming starter workspace

- **Make the workspace yours.** The starter home page has a permanent heading and one request to name it and remove the welcome guide, with explanations and a preview before publishing.
- **A familiar shared look.** Neutral light and dark colors, the colored WongStack mark, clear keyboard focus, and inviting app cards give the starter and Hello example one identity. Its name and logo are defaults you can change by asking in chat.
- **A finished little example.** Tap Hello's logo or WongStack name to return home. Its name field sits above its main action, with the greeting beneath it. It is labeled as an example, and an empty app list explains how to ask for a tool.

**Updating.** Adapt the welcome, shared look, and Hello example through the reviewed update plan, keeping your own heading and branding or explicitly agreeing how to adapt them. Keep a finished welcome guide removed.

## 27.7.0 — Forms return to the workspace

Password and token pages save and continue in one tap, keeping partial successes for correction. Completed private input wakes its requesting workspace with a result-only message and shows whether the chat was notified. Website hand-over pages mirror native form buttons below their fields, preserving the site's labels, validation, and code steps.

**Updating.** Let existing private links finish or expire before opening another with the updated scripts. Saved credentials need no migration.

## 27.6.1 — Refresh the app and test tools

- **The test tools update together.** The starter app uses matching Vitest and coverage versions, plus newer Cloudflare development tools, linting, and duplicate-code checks. Its HTTP client includes the available security fixes.
- **The repository's test linter is current.** WongStack's own script checks use the newer linter too.

**Updating.** Nothing to do by hand. Existing apps adapt their dependency files through the reviewed update plan.

## 27.6.0 — Memory uses your agent's model

- **Background memory follows your agent.** Claude Code and Codex use their normal model for unattended memory capture. You can still choose a separate memory model with `WONG_MEMORY_MODEL` or `WONG_MEMORY_CODEX_MODEL`.
- **Allow for a larger run.** Capture may use more of your model allowance when your normal model is larger than the old small model.

**Updating.** Nothing to do by hand.

## 27.5.1 — How to quote a pasted key

- **A pasted key reads back as pasted.** [The secrets page](wiki/development/secrets.md#receive-a-key-through-a-private-link) now says how the assistant quotes a pasted key in the private file, the same way the key link does, so a key with unusual characters still works.

**Updating.** Nothing to do by hand.

## 27.5.0 — Give API keys through a private link

- **A private link for keys.** When a task needs a key the assistant doesn't have, it asks first, then sends a private link. You paste the key there and tap *Save*, so it never sits in the chat's history. You can also ask for it: *send me the key link*. The link is new each time and closes once every key is saved, when you tap *Done*, or after 10 minutes.
- **One box per key.** The page names each key and says where to get it, and says when a new key replaces one saved now. A tick shows by each saved key.
- **The chat names keys, never shows them.** The key goes to the same private file as before, and to your live site and its test copy when the site uses it.
- **Pasting still works.** A key pasted into the chat is still saved, and the assistant says the link is safer next time.
- **The guides say so.** [API keys](wiki/stack/api-keys.md) now leads with the link; the developer page has [how the assistant sends it](wiki/development/secrets.md#receive-a-key-through-a-private-link).

**Updating.** Nothing to do by hand. From now on, the assistant sends you a private link when it needs a key.

## 27.4.0 — The password link is one screen

- **No choice to make first.** The password link opens straight onto one page: a box for your export file, the list of logins, and a small form to add one by hand, with *Save* and *Done* at the bottom. *Back* and *Add another* are gone.
- **Drop the file or tap to pick it.** On a laptop, drag your export onto the page. On a phone, tap the box and pick the file. A second file adds to the same list, skipping logins already there.
- **Typed logins join the same list, ticked.** Fill the form and tap *Add*. A form you filled but didn't add is saved too, so one login is still one tap.
- **One Save for everything ticked.** Saved logins show *Saved*. One that fails stays ticked, so tapping *Save* again retries it. Tapping *Done* with ticked logins not yet saved asks you to tap again.

**Updating.** Nothing to do by hand.

## 27.3.1 — The wiki names the shared script helpers

- **Where the shared pieces live, written down.** The deploy page's script table now says the wrangler-config helpers also decide which branch is live and hold the staging guards, and that the CLI helper is shared with the skills.

**Updating.** Nothing to do by hand.

## 27.3.0 — Tidy the shared helpers, checks, and test fakes

- **One copy of each shared piece.** Code about fifteen scripts repeated now lives in one place: the memory skill's `scripts/lib/cli.mjs`, and the routine skill's `scripts/lib/paseo.mjs`. Nothing you see changes; a later fix lands once.
- **One set of safety checks before a test upload.** The checks that stop a test copy of your app from overwriting the live one now run from one shared place, so the two upload paths can't disagree. A failed upload now keeps its full error in the log.
- **One answer to "which branch is live".** Every upload script now picks your live branch the same way: the one you set, else the default branch your code host names, else `main`.
- **Less repetition in the automatic checks.** The step that works out what a change touched is written once, in `.github/actions/change-scope/`, and shared by the three check runs.
- **Warnings in your app's code now fail its checks**, as they already do for WongStack's own code.
- **Unused code removed:** the usage-cost report nothing ran, and parts of three scripts that nothing called.

**Updating.** Your app's checks now fail on a lint warning, not only on an error. If the first check run after this update goes red, fix each warning it names.

## 27.2.2 — The deploy page names the test database's id rule

- **Why a test database needs its own id, written down.** The deploy page's table of test-copy resources now says the test database needs its own id as well as its own name, and that every test step stops when either matches the live database's. [Twin every stateful binding](wiki/stack/d1-pipeline.md#twin-every-stateful-binding) owns it.

**Updating.** Nothing to do by hand.

## 27.2.1 — Four bug fixes from a repo audit

- **A test branch can never touch the live app's data.** If the test copy of the app points at the live database, every test step now stops before it touches it: each branch push, each test deploy, each preview, and each staging reset. Before, only the preview and the reset checked, and only by the database's name, so a copied entry renamed by hand got past all of them. It now matches by name or by id.
- **A mini app's test files stay private.** One rule, in `mini-apps/is-test-file.mjs`, now decides which files are tests. CI runs them, the build leaves them off the site, the app refuses to serve them, and the check for switched-off tests reads them. Before, a file named like `foo_test.mjs` ran as a test and was also published under `/apps/`.
- **`/verify`'s staging reset runs.** After a failed check, it resets staging with a command that works wherever the app's folder is.
- **Setup keeps your keys in the right place.** When setup can't find the main copy of the repo, it now stops and says why, instead of saving the keys in a copy that may be deleted.

**Updating.** Nothing to do by hand. If a branch build now stops and says your test copy uses the live database, give the test copy its own database in the app's settings file, `wrangler.jsonc`, as the message says.

## 27.2.0 — Save your passwords for the agent's browser

- **The agent logs in for you.** When a site logs you out and you saved a login for it, the agent fills it in and carries on, with no link to open. If the login fails, or the site asks for a code sent to you, it hands you the browser as before. With two saved accounts for one site, it asks you which to use.
- **A private link to save logins.** Say *save my passwords* or *add my Netflix login*, and the agent sends a private link like the hand-over link. It closes when you tap *Done*, or after 10 minutes.
- **Upload an export, then tick what the agent may use.** Export your passwords as a CSV file from Chrome, Apple Passwords, LastPass, Bitwarden, 1Password, Dashlane, or Firefox, and pick it on the page. Your phone or laptop reads the file itself and lists every site, none ticked. Only the logins you tick leave your device.
- **Or add one login.** A small form takes the website, username, and password, filled from your password manager or typed.
- **The agent never sees a password.** It learns only which sites you saved, and it still never asks for a password in the chat. Say *forget my Netflix login* to remove one, or *which logins do you have?* to list them.
- **Where they're kept.** On the computer the agent runs on, in the browser tool's own locked store, never in your repo. The key to that store sits on the same computer, so it stops a copied file from exposing your logins, but not someone with full access to that computer. Keep bank and email out unless you trust the agent with them. [Save your passwords](wiki/development/browsing.md#save-your-passwords) owns the details.

**Updating.** Nothing to do by hand. Say *save my passwords* to start.

## 27.1.2 — Each rule has one home

- **Each rule is written once.** Where a page repeated a rule, it now links the one page that owns it, so the copies stop disagreeing: what an install gets, which commands save and publish, what to ask after a plan or a publish, and the choices when a request splits into parts.
- **After a plan, one way on.** *When you're ready, type `/apply` to build it.* now shows only after you pick *Review the plan*, where no question follows. Elsewhere the closing question already offers *Build it now*.
- **The Cloudflare setup is no longer called optional.** Every install takes it, so pages that said "if you took the stack" now just say what it does.
- **The record of what shipped matches the tools.** Pasted review notes that only ask a question get an answer, not a plan edit. `/verify` blocks nothing on its own run; inside `/ship`, a failed walk puts the choice in front of you. Plain words and link checks each have one owner.
- **Small mismatches fixed.** A new server gets Node 22, like everything else. The README's command list gains `/verify`, and the knowledge-center page gains `/improve` and `/routine`. `curl` joins the required tools, and the payload manifest says setup also copies the blank `.env.example`.

**Updating.** Nothing to do by hand.

## 27.1.1 — The wiki keeps WongStack upkeep apart, and database fixes on their own page

- **Database fixes have their own page.** The three guides for when your live database breaks (undo a bad update, never change it by hand, repair its record of updates) moved off the deploy page onto [Fix a broken production database](wiki/stack/d1-recovery.md), unchanged. The deploy page links it.
- **Each how-to lives in one place.** Sending an improvement to WongStack now points to [WongStack's contributing guide](.github/CONTRIBUTING.md) for the steps and keeps only what matters from an install. The release steps, and what *patch*, *minor*, and *major* mean, live in one rule the other pages link.
- **Pages say what they are.** The wiki's front page, the Cloudflare token page, and the login-wall page now open with what they cover. The wiki rulebook's *Adding a page* is a short numbered list.

**Updating.** If one of your own pages links the recovery sections at the bottom of the deploy page (`d1-pipeline.md`), point it at the new database fixes page, `wiki/stack/d1-recovery.md`, instead.

## 27.1.0 — A handed-over page fits your phone

- **Readable on a phone.** When the agent hands you its browser and you open the link on a phone, the site now shows its own phone layout at full size: text you can read and buttons you can tap, not a tiny desktop page squeezed into your screen.
- **It goes by the window's width.** A window narrower than 800 points gets the phone size, so a laptop window dragged narrow gets it too; a wider one keeps the desktop size. Turning the phone sideways re-fits the page, and opening the keyboard doesn't, so the page never jumps while you type.
- **The agent gets its desktop page back.** However the link closes, the page returns to its desktop size before the agent carries on. [Hand the browser over](wiki/development/browsing.md#hand-the-browser-over) owns the details.

**Updating.** Nothing to do by hand.

## 27.0.0 — Memory stays in its own repo

- **Each repo's memory is its own.** Nothing is sent to another repo, and nothing loads from one when a chat starts. Home becomes an ordinary repo you happen to use alone: setup no longer asks whether a repo is your home, and nothing records one on your computer.
- **One table says who sees what.** Inside a repo there are two levels: the team, or only you. Facts about you, a reader's facts, and your chats are only yours; the admin sees everything. [Who sees what](wiki/development/memory.md#who-sees-what) owns the table, and every other page links to it.
- **"Only you" is now a real lock.** Before, your computer hid a teammate's personal facts, and one flag showed them. Now the memory store itself holds them back, however a teammate asks. Only the admin's `--everyone` shows everyone's; in a repo only you use, you are the admin.
- **`#private` is gone.** Typing it no longer keeps a chat from being saved. Chats already marked private stay unsaved.
- **The cost.** Your likes no longer follow you from one repo to another: each repo learns them on its own. Something personal you say in a work chat stays in that work repo, where the admin can read it. For anything no one else should see, use a repo only you use.
- **The browser pages moved.** Saved logins, pictures of the browser, and handing it over now live on [Browsing](wiki/development/browsing.md), unchanged.

**Updating.** `#private` no longer keeps a chat out of memory, so leave anything no one else should see out of a shared repo's chats. Your likes and habits stop following you from your home repo into this one; each repo learns them again. You can delete `~/.wong-stack/machine.json`, the file that named your home: nothing reads it now. Your home repo's facts stay in home, where its own chats still see them. A teammate whose branch predates this update gets a refusal when they search memory, until they update that branch from main.

## 26.31.0 — A "See the preview" choice after a build

- **See what was built, even when the link is hidden.** Some apps hide the text written just above a question, so the preview link never showed after a build. The last question now offers *See the preview* next to *Publish it*, *Change it more*, and *Save it*. Picking it shows the link on its own, with no question after it, and builds, saves, or publishes nothing; your next message decides.
- **The link opens the page you changed.** A preview link now goes straight to the page that shows the change, such as a mini app's page or the settings page, not the home page. It shows on its own line as *Click here to see the preview:*, like the plan's link. Any reply that shows a preview link and then asks offers *See the preview*. [Print the preview's link](.agents/skills/explore/references/asking-the-user.md#print-the-previews-link) owns the rule.
- **A gap under the plan's link.** A blank line now separates the plan's link from *When you're ready, type `/apply` to build it.*, so the chat no longer runs them together.

**Updating.** Nothing to do by hand.

## 26.30.0 — Fill a handed-over form from a list of its fields

- **Every field in one list, dropdowns included.** When the agent hands you its browser, the page now lists the site's fields under the live view, each with its label: a box for each text field, a dropdown with the site's own choices, and a tick box. What you type or pick lands in that field as you go, so an expiry month or year dropdown works from a phone at last. You then tap the site's own *Pay* or *Sign in* button in the live view.
- **Your password manager fills it in one tap.** Each box says what it holds (card number, expiry, security code, email, password, one-time code), worked out from the site's own marks or the field's name and label. So 1Password or your phone's autofill can fill the whole list at once.
- **Private as before.** The list shows only labels and choices, never what's in a field. What you type goes to the site and nowhere else; the agent still sees only the page's address, or whether the box it waits on is gone.
- **A multiple choice before the link.** Before a hand-over, the agent now asks with two choices, *Ready, send the link* or *Not now*, instead of a plain question you have to type an answer to.
- **The old way still works.** A field the list can't reach, such as one inside a payment provider's embedded box, still works by tapping it in the live view and typing under *Other typing*. [Hand the browser over](wiki/development/home.md#hand-the-browser-over) owns the details.

**Updating.** Nothing to do by hand.

## 26.29.0 — Ask in chat before handing the browser over

- **A yes or no is a chat question.** Before the agent publishes, sends, books, pays for, or deletes something in its browser, it asks you in the chat, with a picture of the page, and waits for your yes. It never hands you the browser just to get that answer.
- **The link comes after you answer.** When a step needs you on the page (a login, a code, a card), the agent first asks in the chat whether you're ready, and sends the link only once you reply. A link dies after 10 minutes, so one sent while you're away was dead by the time you saw it. If you just said *let me take over*, the link comes straight away. [Hand the browser over](wiki/development/home.md#hand-the-browser-over) owns the rule.

**Updating.** Nothing to do by hand.

## 26.28.0 — Close a workspace from any finished task

- **A new `/close` wraps up a chat in one go.** It asks nothing. It saves what the chat learned, saves any unfinished work to GitHub, and otherwise updates the wiki. Then it closes the workspace; the chat stays readable in Paseo's archived list. [`/close`](.agents/skills/close/SKILL.md) owns the steps.
- **Nothing planned is forgotten.** Before it closes, `/close` writes a wrap-up to memory: what the chat set out to do, what got done, and one open to-do for each piece left. The next session start shows them, and `/continue` picks them up.
- **The whole conversation is kept.** `/close` uploads the chat's transcript, secrets blanked out, to the memory store's private storage right away, through the new `memory.mjs keep-transcript`. A chat marked `#private` is never uploaded, and a store without that storage skips it and says so.
- **Unfinished work is never lost.** It is saved to its own branch with an open pull request, off the live site, for `/continue` to pick up on any computer. Only *close and throw it away* deletes it: that closes the pull request and deletes the branch, through the new `tidy.mjs close --discard`. Your project's main folder is never closed or thrown away.
- **Only `/close` updates the wiki.** `/ship` now just puts code live. After a publish, `/close` writes the lasting facts into the wiki and publishes them as a small second update that changes only the wiki.
- **Every finished task offers to close.** In a Paseo workspace, the last question after a publish, a research answer, an errand, or a declined publish offers *Close this workspace*, which runs `/close`. A plan waiting for review or a build in progress gets no close offer.
- **Instructions got shorter to make room.** A few skill pages say the same rules in fewer words, so the new skill adds no reading to each session.

**Updating.** Nothing to do by hand. After this update, pick *Close this workspace* or type `/close` when a chat is done; it now also updates the wiki, which publishing no longer does.

## 26.27.0 — Plans ask until they're clear, and publish in one pick

- **Follow-up questions before a plan.** When your answers open a new choice, the assistant asks another short set of multiple-choice questions instead of guessing. It still asks only what would make the plan wrong, never asks the same thing twice, and stops once nothing is open. [The exit round](.agents/skills/explore/SKILL.md#the-exit-round) owns the rule.
- **Build and publish in one pick.** The question under a finished plan adds *Build and publish*, second after *Build it now*. It builds, checks, and makes the change live with no stop at the preview.
- **Updates go straight to a plan.** An update from WongStack goes directly into planning, with no *Plan it?* stop first, even when an older install's own update steps say to think it through first.
- **The upkeep check asks follow-ups too.** `/improve` may ask another set of questions before it picks a fix, when your answers leave a real choice open.

**Updating.** Nothing to do by hand.

## 26.26.0 — Review notes can be questions

- **Copied notes just say they are notes.** On a plan's review page, Copy notes now starts *Notes on the plan \<name\> from the review page. Don't build yet.*, not *Update the plan … with these notes*. Each note says for itself whether it asks or changes something. The bullets are unchanged.
- **A question gets an answer, not an edit.** The assistant answers a question note in chat and leaves the plan, its decision log, and its page alone. It changes the plan only for a note that asks for a change. When an answer shows the plan should change, it offers that edit in its closing question.
- **The page stops assuming a change.** The note box says *A question or a change*. After a copy, the page says *Paste them into chat.*

**Updating.** Nothing to do by hand. Review pages built before this release still copy *Update the plan …*, and the assistant handles those notes the same way. Each page picks up the new words the next time its plan changes.

## 26.25.0 — Type into the agent's browser during a hand-over

- **You can type from your phone.** A hand-over link now opens a page of our own: the live page, and a *Type here* box under it. Tap a field on the page, then tap the box, and your phone's keyboard types into that field. ⌫, Tab, and Enter sit under the box. On a laptop you can also click and type on the page itself. [Hand the browser over](wiki/development/home.md#hand-the-browser-over) owns the how.
- **Clicks land where you tap.** The picture was drawn at one size while clicks were worked out at another, so every click landed about a quarter lower and missed the box. The agent now sets the page's size before it sends the link, and the page works out each click from the picture itself.
- **The link opens on the right page.** The agent closes blank tabs and brings the task's page to the front first, so the link never opens on an empty page.
- **The link shows only the task.** agent-browser's control panel, which also showed the agent's other browser sessions and a chat box, is gone from the hand-over. The link is as safe as before: a new random address and secret key each time, closed when you're past the step, when you say *done*, or after 10 minutes.

**Updating.** Nothing to do by hand.

## 26.24.0 — Better drawings in plans and explore

- **Plans draw more than a column of steps.** A short [drawing guide](.agents/skills/plan/references/drawings.md) gives five patterns to copy: a titled frame, a branch that splits and joins, options side by side with labels under, a comparison table, and a screen before and after.
- **Wider when a drawing needs it.** Drawings still aim for 40 columns, the width of a phone, and may reach 56 for options side by side, a table, or a before-and-after. The plan's page still warns past 60.
- **Crooked boxes get caught.** When a box's right edge doesn't line up with its top corner, building the plan's page names the drawing and line. It still builds the page.
- **Screen sketches show the change.** A plan that changes a screen draws it before and after; one that adds a screen draws each state its steps name, such as empty or error.
- **Explore draws while you think.** `/explore` draws in the chat by the same guide when a picture makes the flow, the options, or their costs clearer. It still writes no files.

**Updating.** Nothing to do by hand.

## 26.23.0 — Setup installs the agent's browser and tunnel tool up front

- **Setup asks once for everything.** Its one install question now also covers the agent's browser and Cloudflare's free tunnel tool, `cloudflared`, which sends you a private link to that browser. Say yes, and nothing stops later to ask. [Get the computer ready](.agents/skills/wong-setup/references/tools.md#the-helpers-the-browser-and-the-link-tool) owns the how.
- **A failed browser or tunnel install doesn't stop setup.** Setup names the one that didn't install and carries on; the agent offers it again the first time it needs it.
- **A new agent server has both ready.** [`server/setup.sh`](server/README.md) now installs `cloudflared` from Cloudflare's package repository, with no question, and its final check lists it. It runs only while a link is open, never as a service. wongstack-cloud builds each new server from this script, so it needs no change.
- **The server check and its promise can't drift apart.** A test fails when the script's final check and *The end state* in `server/README.md` name different tools.

**Updating.** Nothing to do by hand. An existing computer or server asks once, the first time it needs the browser or the tunnel tool.

## 26.22.0 — Watch the agent browse, in the chat

- **You see pictures as it goes.** While the agent browses for you, it drops a picture of the page into the chat at each key moment: a new page, right before it sends, books, pays for, or deletes something, and the result. One plain line above each says what it shows, so you can catch a wrong page or field before it's done. [Show what the browser is doing](wiki/development/home.md#show-what-the-browser-is-doing) owns the how.
- **The chat doesn't flood.** No picture after every click or keystroke, and none when the page hasn't changed: the agent takes each one with `agent-browser screenshot --if-changed`.
- **App checks show theirs too.** When `/verify` checks your app before it goes live, it shows each step's picture in the chat as it grades that check, not only on GitHub afterwards. What it posts to GitHub doesn't change.
- **Nothing while you have the browser.** During a hand-over, for a login or a captcha, the agent takes no pictures until you hand it back.
- **Pictures stay out of your project.** They sit in agent-browser's temp folder, never in a repo file. The rule *Browse as the person* now names showing key moments.
- **Closing a hand-over right after opening it no longer reports an error.** `hand-over.mjs close` could stop the background watcher before it was ready, so the link closed but the result read `error`. It now records `closed`.

**Updating.** Nothing to do by hand. Pictures show in the chat in [Paseo](https://paseo.sh); a plain terminal shows a placeholder instead.

## 26.21.0 — Take over the agent's browser from your phone

- **You get a private link and take over from anywhere.** When the agent's browser needs you, for a login, a captcha, a code, or a choice it shouldn't make, the agent sends you a link. It opens the agent's browser on your phone or laptop, and you do the step there. A password goes only into the real site, never through the chat. [Hand the browser over](wiki/development/home.md#hand-the-browser-over) owns the how.
- **Ask for it any time.** Say *let me take over*, and the agent stops using the browser and sends the link. Say *done* when you're finished.
- **The agent knows when you're done.** It names the page you reach once past the step, such as your inbox, or the captcha box gone, and carries on when that happens. A second code page doesn't count.
- **The link dies fast.** Each link has a new random address and a secret key. It closes once you're past the step, when you say *done*, or after 10 minutes, even if the chat stops, and never works again. While it's open, the agent reads only the page's address or whether the box is still there.
- **At the computer, nothing leaves it.** Say you're at the computer the agent runs on, and you get a local link with no tunnel.
- **New script:** [`hand-over.mjs`](.agents/skills/verify/scripts/hand-over.mjs) in `/verify`'s scripts folder opens the link, watches for the finish, and closes everything. It uses only Node's built-in modules. The rule *Browse as the person* now names the hand-over.

**Updating.** Nothing to do by hand. The first time you take over from another device, the agent asks to install Cloudflare's free tunnel tool, `cloudflared`, which carries the private link. It adds nothing to your project.

## 26.20.0 — Pushes skip mutation testing

- **A push gets checked in a minute or two again.** `npm test` no longer ends in `stryker run`, so the Test check stops running mutation testing. In a busy repo it made each push wait 7 to 25 minutes.
- **One pull request can't turn others red.** Stryker reused saved results its own diff could not see were stale, so a weak test passed on its branch, turned the main branch red after merging, then failed pull requests that never touched that code. With no saved results, that can't happen.
- **No more nightly full run.** The Test workflow loses its daily `schedule` run, its 60-minute limit (every run gets 30), and the steps that saved and restored Stryker's results. `/ship` no longer mentions a red nightly run; it still stops on any red check on the main branch.
- **Every other check stays.** Lint, 100% test coverage, dead-code and copied-code checks, and the check that a loosened test needs a written reason all still run on every push. The loosened-checks script still knows Stryker's skip comments and config, so a repo that adds it back is still checked.
- **The scaffold drops Stryker.** `app/stryker.conf.json`, both `@stryker-mutator` packages, the `.stryker-tmp` ignore line, and the two `// Stryker disable` comments in `app/worker/access.ts` are gone.
- **Vitest 5 is no longer held back by Stryker.** The next dependency update can take it.

**Updating.** Nothing to do by hand. `/wong-sync` removes the config, the packages, and the workflow steps; Stryker's saved results in GitHub expire on their own after 7 unused days. The sync changes check files, so its plan needs a `Check:` bullet for each one CI names: `.github/workflows/test.yml`, `app/package.json`, and `app/stryker.conf.json`. Any `// Stryker disable` comments of your own now do nothing; delete them when you next touch the file.

## 26.19.0 — Saving a note copies all your notes

- **Save copies every saved note, ready to paste.** On a plan's review page, each time you save a note, the page puts all your saved notes on the clipboard, in the same message Copy notes makes. It then says *Saved and copied 3 notes. Paste them into chat to update the plan.* Drafts still stay out.
- **The page says so before you save.** The hint at the top and a line under the Save button both read *Saving a note copies all your notes.* Copy notes stays, for copying again after you delete a note.
- **A failed copy keeps the note.** The page says *Saved. Tap Copy notes to copy them.*

**Updating.** Nothing to do by hand. A plan's review page picks this up the next time it's rebuilt.

## 26.18.1 — The browser tool reads its own current guide

- **The agent loads the browser tool's guide before it drives the browser.** Before `/verify` writes a preview check's browser steps, and before a task uses your saved logins, the agent runs `agent-browser skills get core`. That guide comes with the installed tool, so it always matches its version and the steps never go stale. [The walkthrough](.agents/skills/verify/references/walkthrough.md) and [Saved browser logins](wiki/development/home.md#saved-browser-logins) each say so once.
- **The browser skill file matches agent-browser 0.38.1.** It gains the one line the latest release added, a guide for Vercel's protected previews. It stays hidden, so it never shows in your menu.

**Updating.** Nothing to do by hand.

## 26.18.0 — Installing WongStack is easy

- **The Cloudflare key is one link.** [The credentials page](wiki/stack/cloudflare-credentials.md#create-the-token) now leads with a link that opens Cloudflare's token form already filled in: the two permissions, all accounts, and the name `WongStack`. You check the two rows, press Create, and copy the key. The four-menu route stays below it, in case the link ever fails. Setup asks for the key with the link first.
- **Paseo is where you chat.** The README's first step gets you Claude Code or Codex and the free [Paseo](https://paseo.sh) app, and no longer points to the Claude desktop app. Setup checks for Paseo: when it's missing, setup says what it's for and where to get it, then carries on. It never installs it. When Paseo is there, setup's closing report says how to connect your phone: *Settings → your host → Pair Device*.
- **One short line to paste.** The README's prompt is now `Install WongStack in this folder from github.com/matthewwong525/WongStack`. A line under it gives the agent the setup steps' address.
- **The steps live in one place.** The README keeps the three steps. [Getting started](wiki/stack/getting-started.md) stops repeating them and keeps what they don't cover: what it costs, what you do by hand, what to do when something goes wrong, and how to remove it all. Its *Teardown* heading is unchanged, so links to it keep working.
- **Source repo only: a test holds the link to the table.** `scripts/tests/provision.test.mjs` decodes the link on the credentials page and fails unless it asks for exactly the two keys in [the permission table](.agents/skills/wong-setup/references/permission-groups.md#what-the-user-grants), which gains a *Key* column.

**Updating.** Nothing to do by hand. `/wong-sync` brings the new wiki pages and setup text.

## 26.17.0 — Planning checks for other work first

- **Planning looks around first.** When `/explore` or `/plan` starts on work that changes the repo, it lists this repo's other work: the other workspaces on this computer, the plans in them (saved or not), and open pull requests, which show teammates' work too. The new [`other-work.mjs`](.agents/skills/explore/scripts/other-work.mjs) gathers the list; the agent judges what overlaps. [Check for other work](.agents/skills/explore/SKILL.md#check-for-other-work) owns the step.
- **You hear about an overlap only when there is one.** It names the other work and why it overlaps, then asks: keep going here, work there instead, or narrow this one. When nothing overlaps, it says nothing.
- **It stays in its lane.** It reads only this repo, never your other projects. It skips pull requests from bots, such as dependency updates, and workspaces with nothing left to publish. Without GitHub, it checks this computer and says so in one line; without Paseo, it works from git alone. It runs once per piece of work, so a plan right after an exploration doesn't repeat it.

**Updating.** Nothing to do by hand.

## 26.16.1 — The cloud can run WongStack's server installer

- **A new token gets a minute to start working.** Right after the installer widens a Cloudflare token, Cloudflare can refuse it for a few seconds with `401` as well as `403`. [The provisioning script](.agents/skills/wong-setup/scripts/provision.mjs) now waits out either answer, so `/wong-setup` and `server/install-wongstack.mjs` both stop failing on a token that was about to work.
- **A failed install names the Cloudflare step.** When Cloudflare refuses a call, the installer prints that call, its status, and Cloudflare's error codes on the line before the reason word, such as `Cloudflare PUT /user/tokens/abc: HTTP 403 9109`. It never holds a token or a query.
- **A host can drop its own copy of the installer.** The installer exports `CLOUDFLARE_CALL`, the pattern that line matches, beside `run`, `jobFolder`, and `repoFolder`. [`server/README.md`](server/README.md#what-a-host-may-import) lists the names a host may import.

**Updating.** Nothing reaches an installed repo: `server/` and `/wong-setup` stay in the source. A host that runs its own copy of the installer can switch: pin the WongStack commit that ships this, and import from `server/install-wongstack.mjs` in that clone instead.

## 26.16.0 — Updates catch up old, heavily edited installs

- **Old installs update in place.** A repo from before 19.0.0 no longer needs a fresh setup. Its update plan also makes the moves it missed: the shared agent folder, the rules file both agents read, wiki pages kept in another folder, leftover OpenSpec skills, and the CI deploy token. Every local edit stays. [Catching up an older install](.agents/skills/wong-sync/references/catch-up.md) owns the steps; the preflight's new `catchUp` field lists which apply, from the repo's layout and install record alone.
- **The oldest installs can be checked.** A repo from before WongStack kept a file list got an error. It now compares against an empty list: every WongStack file it has counts as possibly edited, so nothing is overwritten.
- **Hand steps from every skipped release reach the plan.** The preflight's new `updating` field carries each newer release's by-hand note, such as running the memory upgrade after publishing, and the plan turns each one that applies into a task.
- **A merge never drops new text silently.** The new `wong-sync/scripts/merge-check.mjs` runs after the plan merges new WongStack text into files you edited. It lists any upstream section missing from the result, and the plan takes it or says why not before the install record advances.
- **Update plans read plainly.** A sync plan's summary says what you get, what changes in how you work, what of yours stays, what is left out and why, and what you do yourself. The review page builder warns when a plan's Why and What Changes name more than 12 files or commands.

**Updating.** Nothing to do by hand. `/wong-sync` always runs the source's preflight, so the next sync of any install already uses the new fields and the catch-up page.

## 26.15.0 — Paseo starts with your settings

- **Every install's new workspaces open ready to work.** `paseo.json` joins the payload. Its worktree setup copies your secrets files into each new Paseo workspace, as only this repo did before. A repo with its own `paseo.json` gets WongStack's entries merged in, keeping its own steps; [the payload manifest](.agents/skills/wong-sync/references/payload-manifest.md#the-paseo-project-file) owns the rule.
- **Paseo names things the way WongStack does.** `paseo.json` tells Paseo's generator how to write workspace titles (a few plain words), branch names (short topic names), commit messages, and pull requests (the form `/save` and `/ship` use, with no version and with the Claude sign-off).
- **Setup adds your agent presets to Paseo.** The new [`presets.mjs`](.agents/skills/routine/scripts/presets.mjs) `add` gives this computer's Paseo four presets from `paseo-presets.json`: *Explore / Plan* and *Apply / Ship*, for Claude and for Codex. It adds only the missing ones, by id or name, never changes one you have, skips an agent that is not installed, and reloads Paseo. With no Paseo or no Paseo config, it changes nothing and says so. `/wong-setup` runs it after the payload lands, and so does `server/install-wongstack.mjs`, where a failure never changes the last line.
- **The wiki says what WongStack sets in Paseo and what it leaves alone.** [Required tools](wiki/development/required-tools.md) now covers the project file, the presets, and the settings that stay yours: the starting branch, the new-worktree choice, closing after a merge, and the agent browser.

**Updating.** `/wong-sync` brings `paseo.json` and the preset script. Then run `node .claude/skills/routine/scripts/presets.mjs add` once on each computer that uses Paseo.

## 26.14.0 — Shorter instructions, the same rules

- **Every chat starts lighter.** What an agent reads before your first message — the `WONG-STACK` block and the rest of `AGENTS.md`, [the wiki style](wiki/wiki-style.md) and [voice](wiki/voice.md) pages, and every skill description — drops from 3,601 to 2,199 words (−39%). The style and voice pages still load in every chat. Rules every reply needs stay in the `WONG-STACK` block, which Codex reads too, and the voice page no longer repeats them.
- **Each step reads less.** [The change loop](wiki/development/the-change-loop.md) drops from 3,447 to 2,537 words (−26%); its step list now says what each stage is for and links the skill that owns the procedure. Every skill's `SKILL.md` and `references/*.md` together drop from 27,385 to 24,844 words (−9%). Repeats are merged into the page that owns them, and the rest links there.
- **No rule is dropped.** Only wording changes. Every command, flag, path, code block, and linked heading stays, so links from your own pages keep working. `stack-pack-fragments.md` lists six `wrangler.jsonc` rules, not seven: two overlapping staging rules became one.
- **Source repo only: the saving is measured, and it stays.** `scripts/measure-context.mjs --write-baseline` records a change's own starting point, and `--check` now fails when the start-up load passes `startupCeiling` (2,200 words) in `scripts/fixtures/context-baseline.json`. The count covers every WongStack-authored skill, not just seven.
- **Source repo only: the link check reads heading anchors in shipped pages.** `scripts/check-payload-links.mjs` fails when a shipped page links a `#anchor` its target page has no heading for, so a renamed heading fails here, not in your install.

**Updating.** `/wong-sync` brings every skill file, `AGENTS.md`'s block, and the three wiki pages. A file you adapted locally shows as a conflict; keep your adaptation and take the new wording around it.

## 26.13.0 — The starter app is built to grow

- **Pages go through a router.** The starter app uses [React Router](https://reactrouter.com/) with one route list, `app/src/router.tsx`. The home page is its only page, and `Layout.tsx` is the frame around every page. A new page is a folder in `app/src/pages/` and one line in the list.
- **An unknown address says so.** Any address the list does not name shows *Page not found* with a *Go home* link, not the home page.
- **Each page keeps its parts beside it.** `app/src/pages/home/` holds `Home.tsx`, the tutorial, and the app list, each with its CSS and tests. `apps.ts` moves to `app/src/lib/`. `App.tsx`, `App.css`, and `index.css` are gone.
- **One shared look, in one file.** `app/public/style.css`, served at `/style.css`, holds the device's font, light or dark to match the device, and a narrow column. The home page and every mini app link it. It is the only file that styles whole elements; a part's own styles use class names named for it, so one page's styles never land on another. The look is unchanged.
- **The API goes through a route list too.** `app/worker/api/router.ts` holds the routes, one handler file each, starting with `GET /api/health`, which answers `{ "ok": true }`. An unknown API route answers 404. The Vite template's `{ "name": "Cloudflare" }` placeholder is gone.
- **The example mini app grows the same way.** `hello/api.mjs` dispatches through a route list, its page script moves to `app.js`, and its page links `/style.css`. A new test checks both.
- **The code rule says where things go.** `.agents/rules/code.md` gains *Where things go* and now loads for `mini-apps/` too. [Mini apps](wiki/stack/mini-apps.md) and [UX principles](wiki/ux-principles.md) link it.

**Updating.** `/wong-sync` plans the move. A repo whose starter app is still the one WongStack gave it takes the whole move together: the new files, `react-router` in `app/package.json`, the deleted flat files, and the removed API placeholder. A repo that rebuilt its app keeps its own layout; the plan offers only the code rule and the shared stylesheet. Existing mini apps keep working unchanged, and can adopt `/style.css` and an `app.js` page script when next touched.

## 26.12.1 — The README leads with how Matt uses AI

- **The README opens with whose way this is.** Its first screen says WongStack is Matt's opinionated way of using AI, for Matt's business, Claymoo, and for everything else. The example asks come mostly from that business: timing packed orders, profit by sales channel, a brief page for designers, a 9am list of unshipped orders, and a fact the whole team remembers, plus one for planning the week. "What you get" now speaks of tools that fit your business and one memory for the whole team. The setup steps and "For developers" are unchanged.
- **A company name can appear in public files.** The private-name check in `scripts/tests/private-names.test.mjs` now blocks `ClaymooApp`, `WongOS`, and `wongstack-cloud`, not the bare word "Claymoo", so the README can name the company while private repositories stay out.
- **Source repo only.** `AGENTS.md`'s "What this is" line now describes an assistant a business owner and their team run their business on. The `WONG-STACK` block is unchanged.

**Updating.** Nothing changes in installed repos.

## 26.12.0 — The plan's link says what to do next

- **A waiting plan tells you how to build it.** When a plan stops for your review, the line right under its link says *When you're ready, type `/apply` to build it.* It shows after a plan made on its own, a bare `/wong-sync`, notes pasted from the plan's page, and the reply to *Review the plan*.
- **It stays out when the build goes on.** When `/apply`, `/continue`, or `/ship` builds the plan in the same run, or the plan has shipped, the link shows alone.
- **One wording everywhere.** `build-review.mjs` prints the line third, after the link line, from its exported `NEXT_STEP`; [print the plan's link](.agents/skills/explore/references/asking-the-user.md#print-the-plans-link) says when to copy it, and the `WONG-STACK` block states it.

## 26.11.0 — Memory keys come only through GitHub

- **Notes show who wrote them in full.** Each fact in the start-up digest, `search`, `show`, and `live` names its writer's whole email, so `ana@example.com` and `ana@example.org` never look like one person.
- **Admin is a GitHub account, not an email.** The store links the admin's GitHub account, and a join gives an admin key only to that account. Another account with the admin's verified email joins as a member. Joining now asks GitHub three things: the repository, the verified emails, and the account's id.
- **No key is made by hand, and every key ends.** `member add` is gone; it answers that teammates join through GitHub. The admin's own key comes from `member admin`, which links the GitHub account `gh` is signed in as and writes a 30-day key to `.env` that renews itself, never printed. Setup runs it. `member remove` also unlinks the admin, and `member list` shows each key's GitHub account and the linked admin.
- **At most 10 keys per person.** A join from an 11th machine works at once, and the key of the machine that joined longest ago stops; that machine rejoins on its own at its next start.
- **Saved chats cap at 50 MB.** A bigger session's facts are still captured, but its full transcript is not kept, and `source` says why. The memory route refuses a bigger upload from any key.

**Updating.** After the update merges and production deploys, run `node .claude/skills/memory/scripts/memory.mjs migrate` once, with `gh` signed in: it links your GitHub account as admin and stops every key that had no end date. Without `gh`, it says to run `member admin`. Every machine rejoins through GitHub at its next session start, so fresh memory skips one session while the cached digest still shows. A teammate who got a key by hand needs access to the repo on GitHub, then joins on their own.

## 26.10.1 — Memory reports what it really saved

- **The background memory report counts what was stored.** While a background run works, the memory script tallies what each `put-facts` and `strip` stored, in `run-tally.json` in the clone's memory state folder. `finish-run` records that tally, not the model's own `--counts`. When the model's counts differ, the run's record says `model reported other counts: <keys>`, and the next digest adds *(the run's own report differed)*. A hand-run `finish-run`, or a run an older `run.mjs` started, records `--counts` as before.
- **Publishing finds a chat's notes after a branch rename.** `memory.mjs search` takes `--change <slug>`: facts from every session that wrote a fact on that change. With `--branch` too, it returns facts from either set. `/ship`'s distill step runs `search --branch "$BRANCH" --change "$CHANGE_NAME"` on a feature branch and `search --change "$CHANGE_NAME"` on `main`, so a chat whose branch was renamed loses none.
- **Source repo only: the link check covers source-only skills.** `scripts/check-payload-links.mjs` resolves every link in a skill no manifest category lists (today `wong-setup` and `update-dependencies`) against this repo, and checks a `#anchor` against the target page's headings as GitHub slugs them. A missing path or renamed heading fails with `file:line -> target`.
- **Source repo only: the add-a-skill guide covers WongStack-only skills.** Such a skill does step 1 only: no manifest entry, no setup surface, and no changelog entry of its own.

**Updating.** Nothing to do by hand. `/wong-sync` brings the memory scripts and the `memory` and `ship` skills.

## 26.10.0 — Codex reads the WongStack rules in every install

- **One rules file serves both agents.** Codex reads only `AGENTS.md`, and chat setup wrote the rules to `CLAUDE.md`, so Codex in those repos never saw them. `/wong-setup` now writes the rules to a real `AGENTS.md` and makes `CLAUDE.md` a link to it (`ln -s AGENTS.md CLAUDE.md`, with `MSYS=winsymlinks:nativestrict` on Windows). One copy, so the two can not drift. It is the layout this repo and server installs already use.
- **Updates read the rules through the link.** The update check still finds changes to the `WONG-STACK` block and still leaves your own text alone when `CLAUDE.md` is a link.
- **Shipped pages link `AGENTS.md`.** The link check no longer lets a shipped page link `CLAUDE.md`; GitHub's web view can not follow the link.

**Updating.** The next `/wong-sync` plans the move: a repo with only a real `CLAUDE.md` renames it to `AGENTS.md` and links `CLAUDE.md` to it, with every line kept. A repo that already has its own `AGENTS.md` gets a reviewed task that merges both into `AGENTS.md`, then links. A repo whose `CLAUDE.md` already links to `AGENTS.md` needs nothing. [The agent folder](.agents/skills/wong-sync/references/payload-manifest.md#the-agent-folder) owns the steps.

## 26.9.0 — Pushes stay fast when mutation testing would start over

- **Updates keep earlier mutation results.** The Test workflow's saved Stryker file no longer has a key that hashes `package-lock.json` and the Stryker and Vitest configs. The key is now `stryker-<os>-` plus the run, so a dependency update, a WongStack update, or a test-settings change reuses what mutation testing already knows. A push re-tests only what it changed, in minutes, not 15 to 20. Old saved files match the new key, so the first push after the update starts warm.
- **A full check runs every night, and nobody waits on it.** `test.yml` gains a `schedule` trigger (`17 6 * * *`) on the default branch. That run skips the restore, so Stryker tests every mutant from scratch, then saves the fresh file for later pushes. Running daily also keeps GitHub from evicting the cache after 7 quiet days.
- **A red nightly check stops publishing.** When the nightly run finds a weak test, its check on the main branch turns red, and `/ship` stops and says so in plain words until a test is fixed. The next push that reuses its file fails the same way.
- **Every mutant is tested again.** `app/stryker.conf.json` drops `ignoreStatic`. It saved no time in one repo's full runs and left those mutants untested. The first push after the update tests only the formerly skipped mutants.
- **A push that starts cold finishes.** The Test job's limit rises from 15 to 30 minutes on a push, so a new repo's first run, or one after a lost cache, is not cut off. The nightly run gets 60.

**Updating.** `/wong-sync` brings `.github/workflows/test.yml` and `app/stryker.conf.json`; each needs a `Check:` bullet in the sync plan's Decision log. A repo that raised its own `timeout-minutes` takes the new expression. To skip the nightly run, for example to save Actions minutes in a private repo (about 20 a day), remove the `schedule` lines from `test.yml`; pushes still work, only the daily full check stops. GitHub pauses a schedule after 60 days without activity in a public repo; turn the workflow back on from the Actions tab.

## 26.8.0 — Server installs come from WongStack

- **The server installer lives here now.** `server/install-wongstack.mjs` sits beside `server/setup.sh`. A host clones WongStack, or your fork, at a pinned commit into `~/.cache/wong-stack/WongStack`, then runs the installer from there as the workspace user, with `{token, accountId, repo}` on stdin. It installs that clone's payload, `VERSION`, and commit into the person's empty repo, commits on `main`, and pushes. Fork WongStack, and your servers install your fork.
- **A server install gets today's memory.** The app's production Worker serves the memory store, the admin memory key for the person's git email goes to `.env`, and a bucket keeps full transcripts when R2 is on. No memory Cloudflare token is minted. The repo's `.env.example` is the source's own, and `app/wrangler.jsonc` comes from the stack pack's fragment.
- **Setup and servers share one provisioning script.** `.agents/skills/wong-setup/scripts/provision.mjs` runs `widen`, `accounts`, `names`, and `provision`; each prints one JSON report and never a token. `/wong-setup`'s runbook calls it in Steps 2–4 and still asks which account, asks once before anything billable, and offers a suffix for a taken name. The installer takes the first free suffix itself. The widen now always grants `Workers R2 Storage Write`, and a rerun that finds R2 on adds the bucket, its binding, and the deploy token's R2 row.
- **[`server/README.md`](server/README.md) holds the installer's host contract:** how to run it, the job, what it needs, the one-word last line (`done`, `token`, `repo`, `cloudflare`, or `push`), and what it never does.
- **Source repo only.** New tests install this checkout into a practice repo against a pretend Cloudflare, so a payload file the installer misses fails before release. Another holds the script's permission groups to `permission-groups.md`. Lint and coverage now reach `server/`.

**Updating.** Installed repos get nothing new: `server/` and `wong-setup` never reach them. A host with its own installer moves to `server/install-wongstack.mjs`, run from its pinned WongStack commit.

## 26.7.0 — WongStack cleans up after itself

- **After you publish, you can close the workspace.** The closing question after a publish from a Paseo workspace offers *Close this workspace*, recommended when no more work is waiting. The chat finishes its reply, then the chat and workspace close, anything left running from them stops, and a branch that merged is deleted. The chat stays readable in Paseo's archived list. Unsaved work blocks the close, and the agent names the files.
- **Each session tidies up in the background.** Session start never waits for it, and it runs at most every 6 hours. It closes this repo's workspaces idle 3+ days whose work is all saved, stops servers whose workspace is gone, and deletes WongStack's own temp folders (named `wong-…`) and main-checkout scratch files older than a day. It never touches another project's files, and never closes a chat with unsaved work.
- **You hear what it did, once.** The next session opens with one line, such as *closed 2 workspaces; left "Weekly plan" open: it has unsaved work.* Nothing is said when nothing happened.
- **Scratch files live in the workspace.** Agents put throwaway files in a git-ignored `.scratch/` folder at the checkout root, not the temp folder, which on some machines is memory. `node .claude/skills/routine/scripts/tidy.mjs scratch` makes it; the brief for a new workspace goes there.
- **Source repo only.** Test temp folders now start with `wong-test-`, so the tidy-up can claim what a crashed run leaves behind.

**Updating.** `/wong-sync` brings `tidy.mjs`, the session-start hook, and the skill and wiki edits, and re-offers the `.gitignore` fragment, now with `.scratch/`. The first session after the update tidies up once, so a machine full of old chats may see several closed at once. Set `WONG_TIDY=0` in the environment to turn the background tidy-up off.

## 26.6.0 — Memory keys stay home, and read-only teammates keep their notes to themselves

- **Your memory key goes only to the address on your main checkout.** Memory read the memory Worker's address from the branch you had open, so a branch that changed one line got your key, or your GitHub token on a first join, at session start. Now the address comes from the main checkout, the one that holds `.env`. A branch that names another address is ignored, and the session start says so.
- **Mini apps lose the side door to memory.** A handler got only `DB`, but it could still `import { env } from "cloudflare:workers"` and reach `MEMORY_DB`. The app's `wrangler.jsonc` and the stack-pack fragment now set `disallow_importable_env`, and `app/worker-configuration.d.ts` is regenerated. The wiki no longer promises a wall the runtime can not keep: a handler shares the Worker with memory, so review its code before it publishes.
- **Transcripts lose token-shaped text before upload.** Besides `.env` values, anything shaped like a GitHub, `sk-`, AWS, JWT, Bearer, or memory key is replaced with `[redacted:token]`, in the stored transcript and in what capture reads. A fact holding a memory key is rejected too.
- **Only you, or the admin, replace your notes.** A teammate's supersede now marks only facts under their own email. One aimed at someone else's fact leaves it live, and `put-facts` names who wrote it. A teammate's tidy merges only their own facts.
- **Read-only collaborators join as readers.** On a private repo, someone with read access but not push gets a reader key. The route stores every fact a reader writes as unshared, and teammates' digests, searches, and write gates skip it; `search --everyone` still shows it. A public repo still needs push access. `member list` and `join` show `reader`. New migration `0004_readers.sql` adds `memory_keys.reader` and `facts.shared`.

**Updating.** Add `"disallow_importable_env"` to `compatibility_flags` in your own `app/wrangler.jsonc`, which is never synced; `/wong-sync` plans it. After the update, the admin runs `node .claude/skills/memory/scripts/memory.mjs migrate` once; until then, read-only people can not join, and nothing else changes. A read-only teammate's current key keeps sharing until its next renewal makes it a reader key.

## 26.5.0 — Clean up what recent releases left stale

- **Pages tell the truth again.** The stack pages drop Tailwind, which left in v18, and say the agent hands you a preview link as soon as a build finishes. *Getting started* says setup needs an empty folder, and describes the starter page as it is: your apps under a *Learn the development loop* box. The contributing page stops saying an update wipes the cached copy; it never does.
- **Links that pointed at nothing now point somewhere.** The pipeline page lists `scripts/cf-preview.sh` and `scripts/mini-dashboard.mjs`. The `/verify` walkthrough uses a real `wrangler d1 execute` command, not a made-up one. The secrets rule links `/save`'s named secrets. The tools page stops citing a "Step 0", and the UX page drops its "Part 1 —" headings.
- **Agents write to the wiki when they learn something.** The OpenSpec rule now follows the wiki's own repeatable-knowledge rule, not only "when wiki work is in scope".
- **"Review page" means one thing: the plan's page.** In chat, the pull request is now *the change on GitHub*.
- **The wiki-folder setting is gone.** `/wong-sync` no longer reads `components.docsPath` from `.claude/.wong-stack.json`; WongStack's pages always sync to `wiki/`. Two skills renamed to one local name still fail with `path-collision`.
- **The switched-off-check guard watches every workflow file,** not only `test.yml`. Editing `deploy.yml` or any other workflow now needs a `Check:` line in the change's Decision log.
- **Source repo only.** Lint and coverage now include the memory service, the check scripts, and the mini-app router. A memory test that failed at random now waits properly. `/update-dependencies` covers the test tools, and a test fails when the four places that name the OpenSpec version disagree.

**Updating.** `/wong-sync` brings the page, skill, and guard edits. From now on, a branch that changes any workflow file, `deploy.yml` included, needs a `Check:` bullet naming it. A record's `components.docsPath` is ignored: move any relocated pages back under `wiki/` before you sync.

## 26.4.0 — Smoother publishing, with no dead ends

- **Publishing from `main` saves once.** `/ship` on a default branch with uncommitted work goes straight to the archive; Step 3's one save cuts the branch. Before, it saved and ran CI, then did both again.
- **`/ship` writes a missing plan for code.** Where no change selects and the work is code, it authors one by `/save`'s new-plan fallback and carries on, instead of stopping.
- **Every edit asks *publish it?*.** A plain request that edited a repo file, such as a wiki note, and a change that leaves the app untouched both end with that question. The `WONG-STACK` block's plain-request rule says so.
- **A typed `/explore` ends with a question.** When the thinking is done, it asks *Plan it* (recommended), *Keep thinking*, or *Stop*. Bounded mode still returns to `/plan`. Notes pasted from a review page skip exploring.
- **`/continue` never builds on the wrong branch.** When it can't check out the change here, it recaps and asks what next, with nothing built.
- **One plan link, only when the plan changed.** `/save` prints it when it changed the plan's sections or `tasks.md`, not for Status, Branch, Open questions, or Decision-log lines. The plan's link no longer counts against a report's one link.
- **New work in a busy workspace gets its own choice:** open it in a new workspace (recommended), or publish the work here first.
- **Smaller fixes.** The build helper carries a `store <id>` line and passes `--store`. `/ship`'s distillation skips its branch search on `main`. `asking-the-user.md` allows the *Review the plan* reply with no question, and says `/apply` saves only for a task that needs the gate.

**Updating.** `/wong-sync` brings the skill, wiki, and `WONG-STACK` block edits. Nothing to do by hand.

## 26.3.0 — New workspaces are named after their part

- **A new workspace shows its part's name.** When a request splits into parts, each workspace the agent opens now takes the same short name its agent got, so Paseo's list reads *Release collisions*, not *nifty-leopard*. A workspace opened to pick up saved work takes the change's name. The folder and branch keep Paseo's names.
- **A refused name still opens the workspace.** If Paseo won't take the name, the workspace and its agent still run, and the agent tells you it kept Paseo's name.
- **`workspace.mjs` renames the workspace after `paseo run`,** with `paseo workspace rename`, because `paseo run --title` names only the agent. `workspaceName` now reports the new name. A failed rename adds a `warning` and still exits 0, and a fetch warning and a rename warning join into one. `--dry-run` also lists the rename command.

**Updating.** `/wong-sync` brings the script and the `new-workspace.md` edit. Workspaces you already opened keep their old names; rename one with `paseo workspace rename <workspace-id> <title>`.

## 26.2.0 — Releases are numbered when they publish

- **A change no longer picks its own version.** Write its notes under `## Next (patch|minor|major) — <Title>` at the top of `CHANGELOG.md`, and leave `VERSION` alone. `/ship` numbers it from `main`'s version right before it merges, so two changes in flight never take the same number.
- **`/ship` runs `number-release.mjs` before its checkpoint.** The new script in the `ship` skill writes `VERSION` and the `## X.Y.Z — <Title>` heading, keeps the entry on top, and restores one blank line before every heading. A repo with no `CHANGELOG.md` gets `release=none` and sees no change.
- **A stale number stops the merge.** When another release lands while yours waits on its checks, `merge.sh` prints `stale_version=<version>` and merges nothing; `/ship` numbers it again, saves, and merges.
- **The merge title names the version that shipped.** `merge.sh` passes `--subject` built from the pull request's title, ` (v<VERSION>)` for a release, and ` (#<number>)`.
- **Release labels no longer fail on a race.** `tag-releases.mjs` counts an HTTP 422 *already exists* as done, and fails when a `## Next` heading reaches `main` unnumbered.
- **The release steps live in one place.** The meta-only payload rule owns them, and now loads for every shipped path; a new test keeps its paths in step with `payload-files.json`. `wiki/contributing.md` drops the hand-tagging step.

**Updating.** `/wong-sync` brings the `ship` skill's new script and steps, and the `wiki/contributing.md` and `wiki/stack/cloudflare-credentials.md` edits. Nothing to do by hand: a repo with no `CHANGELOG.md` ships exactly as before.

## 26.1.0 — A "Review the plan" choice that prints the plan's link

- **The plan's closing question offers *Review the plan*.** After a plan, the choices are *Build it now* (recommended), *Review the plan*, and *Stop here*. To change the plan, you still type or paste notes.
- **Picking it prints the link and waits.** The next reply ends with *Click here to see the plan:* and the link, as plain text with no question after it. Nothing is built until you say so.
- **Every closing question after a plan change offers it,** such as after a save or a preview, as a fourth choice when needed. Only this choice may make a fourth.
- **No path inside the question.** 26.0.0 ended the question's text with the plan's path; it showed, but you could not tap it. The link line still goes above the question too.
- **The page builder prints the finished link line.** `build-review.mjs`'s second line is now `Click here to see the plan: [review.html](<path>)`, ready to copy, with the path wrapped in `<…>` when it holds a space or parenthesis.

**Updating.** `/wong-sync` brings the skill, script, and `WONG-STACK` block edits. Nothing to do by hand.

## 26.0.0 — Wiki saves go through review, like code

- **One way to save.** A save that changes only the wiki no longer goes straight to `main`. Every save that changes a file gets a branch and a pull request, then goes live when you run `/ship`. A plan (an OpenSpec change) is still needed for code only; any other edit gets a pull request whose body says what changed.
- **`/ship` publishes work that needed no plan.** When no change is selected, it applies `/save`'s test: code, or a plan for code, still stops; anything else skips the archive and merges on the gate.
- **Facts-only saves are unchanged.** They go to the memory store with no commit. `save/references/prose-save.md` is now `save/references/facts-save.md` and holds only that route.
- **The change loop loses *The prose allowlist*.** *The gate* now says every file edit takes it. The `WONG-STACK` block drops its prose line, and `wiki/README.md` and `wiki/wiki-style.md` follow.
- **`app-untouched.sh` prints a fifth line, `docs_only`,** true only when every changed path is under `wiki/` or `openspec/`. The source repo's Payload checks use it to skip lint, shell checks, and the script suite (the private-names test still runs).
- **The plan's link shows after a save and a publish.** `/save` prints it whenever the save changed a plan, apart from its one link, and `/ship` prints the archived plan's. The closing question's own text also ends with the plan's path, because some hosts hide chat text above a question card.

**Updating.** Major: installed repos lose the direct-to-`main` wiki route their agents used. `/wong-sync` removes the block's prose line and brings the skill, script, and page edits. If your default branch's ruleset lets the owner bypass it for wiki saves, you can drop that bypass.

## 25.17.0 — Shorter skill instructions

- **The same rules in fewer words.** Every skill's `SKILL.md` and `references/*.md` is rewritten in [our voice](wiki/voice.md): 13,476 → 10,202 words across the `SKILL.md` files (−24%) and 18,286 → 15,693 across references (−14%). A rule another page owns is now a link to it, reasons the wiki gives are cut, and one example stands where there were several. No rule, command, flag, path, heading, or code block changed. The vendored `agent-browser` skill is untouched.
- **`stack-pack-fragments.md` lists seven `wrangler.jsonc` rules, not eight.** The eighth repeated the first (`migrations_dir`); its one extra point now sits in the first.

**Updating.** `/wong-sync` brings every skill file. A skill you adapted locally shows as a conflict; keep your adaptation and take the new wording around it.

## 25.16.0 — Thinner specs: keep the promises, cut the how

- **A spec states a promise, not a procedure.** `.claude/rules/openspec.md` gains the spec bar. A requirement stays when a person or an installed repo relies on it: what they see or get, what must never happen, and what an update delivers or keeps. The steps, script and file names, and exact wording stay in the skill. Each requirement gets one or two scenarios. The rule loads whenever anyone edits `openspec/`, so new specs stay short in every installed repo.
- **WongStack's own specs follow it** (meta-only). `openspec/specs/` drops from 49 capabilities and about 84,000 words to 26 and about 26,500. Overlapping specs merge — the three about updates become `wong-sync`, the three about memory become `memory`, and so on. `/verify` walks fewer, sharper scenarios. The old wording stays in the archive.

**Updating.** `/wong-sync` brings the rule. Nothing to do by hand, and your own specs are not rewritten.

## 25.15.0 — Each part of a request gets its own workspace

- **Several parts, one question.** When a request holds parts that could each be published alone, the assistant lists them and asks once: do the first here and open a new [Paseo](https://paseo.sh) workspace for each other part *(Recommended)*, do them here one at a time, or keep one change. The question rides in `/explore`'s exit round. [Several parts, several workspaces](wiki/development/the-change-loop.md#several-parts-several-workspaces) owns the rule; `.agents/skills/plan/references/new-workspace.md` is the runbook.
- **Each new workspace plans its part and waits for you.** Its agent starts with `/plan` and a brief: the part in your words, the answers already settled, the other parts and where they are, and any part it builds on. A part that builds on another opens at once and is told the other part is being built or about to publish.
- **The next work is one choice away.** `/ship`'s closing question offers the next part you asked for in a new workspace. `/continue` offers a new workspace instead of switching branches when this one still holds unpublished work.
- **`workspace.mjs` opens the workspace.** The new script in `.agents/skills/routine/scripts/` fetches the default branch and starts the workspace from it. The new agent gets the calling chat's model, thinking, and permission mode, and no parent, so it lives on after the chat. It shares a new `lib/paseo.mjs` with `routine.mjs`, and uses the same exit codes.
- **Without Paseo, or with nobody to answer, nothing changes.** The parts are done one at a time, and an unattended run never opens a workspace.

**Updating.** `/wong-sync` brings the script, the runbook, and the skill and page edits. New workspaces need [Paseo](https://paseo.sh); without it, nothing else to do.

## 25.14.0 — Plain words for everyone

- **Plain words for everyone; details when asked.** Plans, questions, and reports no longer depend on a `**Technical level:**` line on the person's page. Everyone gets plain words — the outcome and one link in a report — and anyone can ask for more, for one reply or from now on, kept as a preference on their page. A verb running inside another still prints what its caller reads. *Write at the reader's level* in `explore/references/asking-the-user.md` is now [*Write in plain words*](.agents/skills/explore/references/asking-the-user.md#write-in-plain-words); `/plan`, `/apply`, `/save`, `/continue`, `/ship`, setup, and the People rules link it with no technical branch.

**Updating.** `/wong-sync` brings the skill and page edits. A `**Technical level:**` line on a person page is now ignored; delete it, or replace it with a stated preference such as *show me branch and commit details*.

## 25.13.0 — Plain reports, and continue drawn as the way back in

- **Reports give the outcome and one link.** For a non-technical reader who ran the verb, `/save`, `/continue`, and `/ship` leave out branch names, commit ids, the `SAVE_GATE_RESULT` line, `merge.sh`'s lines, and fact counts unless asked. A verb running inside another still prints what its caller reads. The rule lives in *Write at the reader's level* in `explore/references/asking-the-user.md`.
- **`/continue` recaps read as progress** — *3 of 9 steps left, 2 comments from reviewers* — for a non-technical reader.
- **The loop is `/explore → /plan → /apply → /save → /ship`,** with `/continue` as the way back in, in the `WONG-STACK` block, the README, and the change-loop page.
- **The source wiki's word list** gains review page, preview link, mini app, routine, save, and publish.

**Updating.** `/wong-sync` brings the block line and the skill and page edits. Nothing else to do.

## 25.12.0 — Builds run in a fresh helper

- **`/apply` builds in a fresh helper agent.** Once the plan is ready, `/apply` hands the change's name to a new helper that reads the plan files and works the tasks. The conversation gets back a short report instead of every file the build opened, so it does not grow through the build. The helper's brief is `.agents/skills/apply/references/build-helper.md`: what to read, when to stop, what it must never do, and the report's shape. [Build in a helper](.agents/skills/apply/SKILL.md#build-in-a-helper) owns the loop.
- **Questions and saves still come from your conversation.** A helper can't ask you anything. On an unclear task, a blocker, or a task that needs a save, it stops and hands back. The conversation asks, reports, or runs `/save`, then starts a new helper for the tasks left. The preview, the loosened-checks list, and *publish it?* stay in the conversation, and so do small tweaks after the preview.
- **No helper, no change.** An AI tool that can't start a helper agent, or an `/apply` already inside one, builds inline as before.
- **The usage report shows context by skill.** `scripts/measure-usage.mjs` (meta-only) now prints each skill's main-thread context at its first turn and at its peak. Before this release, `/apply` started at 119k tokens and peaked at 149k (median over 128 sessions).

**Updating.** `/wong-sync` brings the new `/apply` section, the helper's brief, and the change-loop line. Nothing else to do.

## 25.11.0 — Every plan prints its link, and "What next?" is tap-to-answer

- **Every plan prints its link.** Whenever a reply makes or changes a plan, it prints *Click here to see the plan:* and a link to the change's `review.html`, on its own line above the closing question. This holds whichever verb made the plan — `/plan`, `/apply` planning first, `/continue`, `/ship`, `/wong-sync`, or review notes — and even when the build goes on. A new [*Print the plan's link*](.agents/skills/explore/references/asking-the-user.md#print-the-plans-link) section owns the rule, the `WONG-STACK` block states it, and `/plan`'s *Finish* links it instead of keeping its own wording.
- **"What next?" uses the question tool.** [*End every reply with the next step*](.agents/skills/explore/references/asking-the-user.md#end-every-reply-with-the-next-step) now says the closing question goes through the same tool as every other ask (`AskUserQuestion`, `request_user_input`, or an equivalent), with the report and link written as chat text first. Before, agents asked clarification questions with the tool but typed the closing menu as a numbered list. Sessions with no question tool still get the numbered list.

**Updating.** `/wong-sync` brings the block line and the two skill edits. Nothing to migrate.

## 25.10.1 — Fixes from a repo check

- **Teammates can't change or hide each other's memory.** The memory route now refuses three writes it let through. A fact tag or supersede without the member's own new fact before it in the same batch is refused, so a replacement is always visible and credited. So is a session upsert onto a row another author holds, or one written before keys. The read check now looks at the whole SQL text, so a quoted name like `[']` can't hide a `DELETE`. A malformed `%` in an object path is a 400, not a crash. The statements are unchanged, so member checkouts need no update.
- **`.env` values are read correctly.** `parseEnv` drops the quotes from a quoted value followed by spaces or a `# comment`. Before, it kept them, so a memory key failed and the transcript redactor looked for the wrong text. `writeEnvKey` replaces every `CLOUDFLARE_MEMORY_TOKEN=` line, so a stale duplicate can't win.
- **The check wait needs a settled pass.** `wait-for-checks.sh` reports `SUCCESS` only when two polls agree. A list of only skipped checks keeps it waiting until the grace period ends, so the instant pull-request copies no longer pass a save before the tests are registered. `FAILURE` stays immediate.
- **`merge.sh` fails closed.** A failed `gh pr list` keeps the branch instead of deleting it and closing stacked PRs. A delete that loses the race to GitHub's own delete at merge reports `deleted-at-merge`, not an error.
- **Smaller fixes.**
  - `search --state` filters before `--limit`.
  - Preview discovery's PR-comment method takes the newest comment naming the head commit.
  - The test, payload, and deploy workflows run on branch pushes only, so a release tag no longer redeploys staging. The mini-app tests run after a red suite.
  - A preview alias starts with a letter and fits beside the staging Worker's name.
  - `npm run deploy` in `app/` runs `scripts/cf-deploy.sh`, which deploys nothing outside CI.
  - `/verify`'s request probes time out after 30 seconds (`VERIFY_REQUEST_TIMEOUT`), and `HEAD` uses `curl -I`.
  - `server/setup.sh` pins OpenSpec 1.13.2.
  - The background run's instructions allow `finish-run --counts`.
  - The `/improve` survey skips `CHANGELOG.md`.
  - The memory scripts `run.mjs` and `session-start.mjs` answer `--help`.

**Updating.** `/wong-sync` brings the fixes. The memory route's fix takes effect on the next production deploy from `main`.

## 25.10.0 — Setup gets your computer ready first

- **Setup installs the tools it needs, after asking.** Before it writes anything, setup checks for `git`, `gh`, Node.js, and OpenSpec, and asks once to install the missing ones. It uses Homebrew (when already there), `winget`, or `apt` only when no password is needed; otherwise it installs into `~/.local`. A no, or a failed install, stops setup with nothing written. The new `wong-setup/references/tools.md` owns the steps.
- **One GitHub sign-in, with every scope.** Setup shows a code and a link, and one approval grants `workflow` and `user:email`. Nobody types `gh auth login`, and the first push no longer fails for a missing scope.
- **Git name and email come from GitHub** when they are unset, so memory's admin key no longer stops on a new computer.
- **Windows folder links are tested.** Setup walks the person through Developer Mode when links are refused, and makes its links so a refusal fails out loud instead of becoming a copy.
- **Memory is reported honestly.** The closing report says memory is on only when it answered; otherwise it starts once the site first goes live.
- **The pages match.** `README.md`, `wiki/stack/getting-started.md`, `wiki/stack/cloudflare-credentials.md`, and `wiki/development/required-tools.md` say setup may install free tools, name the GitHub account, and describe the token as two permission rows.

**Updating.** Nothing to do in an installed repo: `/wong-sync` brings the page edits, and the setup changes reach new installs.

## 25.9.0 — Newest building blocks, except Vitest 5

- **The app's building blocks are current.** React and React DOM 19.3, Vite 8.3.1, the React plugin 6.1.1, jsdom 30.1.1, knip 6.38.0, oxlint 1.85.0, and jscpd 5.3.2, in `app/package.json` and its lockfile. `@types/node` stays on 22 to match `.nvmrc`. Nothing in the app changes.
- **Vitest stays on 4.** Stryker's Vitest runner does not work with Vitest 5 yet ([stryker-js #6210](https://github.com/stryker-mutator/stryker-js/issues/6210)): each mutant runs no tests, so the mutation score falls to near zero and the Test check fails. Move `vitest` and `@vitest/coverage-v8` together once Stryker ships the fix.
- **The workflows run on the newest GitHub setup steps.** `actions/checkout` v7.0.1 and `actions/setup-node` v7.0.0, pinned by SHA, in `test.yml` and `deploy.yml` (and the meta-only `payload.yml` and `release.yml`). No setting changes: every step already sets `cache: npm`.
- **One change instead of eight.** This replaces eight separate Dependabot pull requests.

**Updating.** `/wong-sync` brings the new versions and pins. If Dependabot offers Vitest 5 in your repo, leave it until Stryker fixes #6210. The sync changes `test.yml`, so its change needs a `Check:` bullet for it; CI names the file.

## 25.8.0 — Offers to make a task easier next time

- **A task that will come back ends with one offer.** When the agent finishes a task it did by hand and there is a clear sign it recurs, its closing next-step question adds one option: run it on a schedule through `/routine`, or build a mini app for it. A clear sign is the person saying it recurs, or a memory fact showing they asked before; never a guess. Judgment on each run means a routine; fixed steps mean a mini app. [Offer a routine or an app](wiki/development/the-change-loop.md#offer-a-routine-or-an-app) owns the rule, the `WONG-STACK` block states it, and [the ask convention](.agents/skills/explore/references/asking-the-user.md#end-every-reply-with-the-next-step) links it.
- **A no is final.** The agent records a decline as a `feedback` memory fact and never offers again for that task. No offer comes after a code change, in an unattended run, or for a routine where `paseo` is not installed.

**Updating.** `/wong-sync` brings the block rule and the two page edits. Nothing else to do.

## 25.7.0 — Labelled releases, and a plain guide to API keys

- **Every version gets a GitHub Release.** `.github/workflows/release.yml` runs `scripts/tag-releases.mjs` on each push to `main`. It gives every `CHANGELOG.md` version with no Release a `v<version>` tag and a Release whose notes are its entry. The tag goes on the first commit that set `VERSION` to that version, not the one a commit title names. Its first run fills in 19.0.1 through 25.6.0. Both files are meta-only.
- **A plain guide to API keys.** [API keys](wiki/stack/api-keys.md) tells a non-developer how to get a key, paste it into the chat with what it's for, and replace one that leaked. It explains how keys differ from website logins. [Getting started](wiki/stack/getting-started.md), the [stack hub](wiki/stack/README.md), and [the secrets convention](wiki/development/secrets.md) link it.
- **One lookup finds the primary worktree.** `.agents/skills/memory/scripts/lib/primary-root.mjs` replaces five separate lookups in `store.mjs`, `worktree-secrets.mjs`, `routine.mjs`, `cf-secrets.mjs`, and `verify-staging.sh`, and the copies in setup's runbook and `named-secrets.md`. Git must confirm the answer. In a bare repository's worktree it fails instead of guessing: saving a secret stops there, while reading one falls back to the current checkout as before. `routine.mjs` no longer reads `git worktree list`.
- **A steadier test.** `wait-for-checks.test.mjs` gives its grace-period test 3 seconds instead of 1. The script's whole-second deadline could leave it less than a second on a busy machine.

**Updating.** `/wong-sync` brings the new page and the shared lookup. `routine.mjs`, `worktree-secrets.mjs`, `verify-staging.sh`, and `cf-secrets.mjs` now load it from `.claude/skills/memory/`. If you renamed the memory skill, those scripts fail on load until the path matches.

## 25.6.0 — Checks the AI loosens are caught

- **A loosened check fails the Test check unless a reason is written.** `.github/scripts/loosened-checks.mjs` compares the branch with the base `app-untouched.sh` finds. It flags a file when the change adds a skip comment (Stryker, coverage, lint, or TypeScript), adds a skipped, focused, or to-do test, deletes a test file, or changes a check's settings: a test, coverage, mutation, lint, type, duplicate-code, or unused-code config, a `package.json` `test` script or a script it runs, `test.yml`, or a script under `.github/scripts/`. A flagged file passes when a proposal the branch adds or edits names it in a Decision-log bullet that starts with `Check:`. [A loosened check needs a reason](wiki/development/the-change-loop.md#a-loosened-check-needs-a-reason) owns the rule.
- **The Test workflow runs it on every push**, after the suite and on docs-only branches too, so one run reports a red suite and a missing reason together. The job summary lists each flagged file as explained or not, and the failure says exactly which bullet to add.
- **`app-untouched.sh` prints a fourth line, `base`**: the commit the change is compared with, or empty when there is none.
- **You see each loosened check before publishing.** `/apply` runs the check on the working tree, fixes what it flags without asking, and lists every `Check:` bullet in plain words above *publish it?*. `/ship`'s report carries the same list, and the review page tags those decisions `check`.
- **The code rule says it once.** `.claude/rules/code.md` links the new gate section.

**Updating.** `/wong-sync` brings the script, the workflow step, and the skill edits. The sync itself changes `test.yml` and `.github/scripts/`, so its change needs `Check:` bullets for them; CI's failure names each file, and the agent adds them. After that, only a branch that loosens a check needs one.

## 25.5.0 — Memory access comes from GitHub

- **A teammate joins memory on their own.** `memory.mjs join` sends the person's `gh` token to the production Worker's new `/_memory/join` route. The route asks GitHub about the repository CI deployed it from, never one the request names. A private repo lets in anyone who can read it, a public one anyone who can push, and the key's email is one GitHub has verified. The session-start hook runs `join` in the background when there is no key, and memory loads from the next session: [joining through GitHub](wiki/development/memory.md#joining-through-github). No key goes in the repo.
- **One key per machine, expiring.** A joined key lasts 30 days, and the hook renews it when 7 or fewer are left. A second laptop no longer replaces the first. `member list` shows each machine and expiry; `member remove` revokes every key of an email; `member add` replaces only the key it made. The admin's key from setup, and every key made before this release, never expire.
- **A member key adds facts under its own name.** The route runs only the memory script's own writes for a member, with the key's email as the author, plus plain reads. A member can no longer change, delete, or hide a fact, or drop the store's guards. The script writes facts under the key's email.
- **Team mode comes from the store.** The route says on every answer whether more than one email holds a key, and the script remembers it, so the owner's digest filters personal facts once a teammate joins.
- **Production knows its repository.** `cf-deploy.sh` passes `--var GITHUB_REPOSITORY:<owner/repo>` on the production deploy, from `GITHUB_REPOSITORY` or the `origin` remote.
- **Teammates need one more `gh` scope.** `user:email`, to read verified emails: [required tools](wiki/development/required-tools.md#gh-needs-the-useremail-scope-for-memory).

**Updating.** `/wong-sync` brings the route, the script, the deploy change, and migration `0003_key_machines.sql`. After the update merges and production deploys, the admin runs `node .claude/skills/memory/scripts/memory.mjs migrate` once. Until then, old keys keep working and `join` is refused.

## 25.4.1 — Installs skip npm's audit

- **No install waits on npm's audit.** `test.yml`'s and `deploy.yml`'s `Install` step and `scripts/cf-preview.sh`'s first-run install now run `npm ci --no-audit --no-fund`. npm is retiring the audit endpoint `npm ci` calls, and on one CI run it held the install for 5 minutes instead of the usual 8 seconds. Nothing read the audit summary or the funding notice.

WongStack's own checks now fail on any `npm ci` in a workflow or `scripts/` file that drops either flag.

**Updating.** `/wong-sync` brings the new lines. If you changed your own `Install` step, add `--no-audit --no-fund` to it. Installs you run by hand keep npm's defaults.

## 25.4.0 — Review notes update the plan and stop

- **Copy notes is a plain request.** `review.html` copies `Update the plan <name> with these notes from the review page. Don't build yet.`, then one bullet per note: `- Change #2 ("<quote>"): <note>`, with `Why, paragraph <n>`, `Change #<n>, drawing line <k>`, or `Decision #<n>` for the other spots. It no longer starts with `/continue`. The toast says *Paste them into chat to update the plan.* Saved notes and their labels are unchanged.
- **Pasted notes stop at the plan.** [`/plan`'s review-notes step](.agents/skills/plan/SKILL.md#review-notes) recognizes the new header with no verb, skips the explore round, goes by the quote when a number moved, rebuilds the page, and ends with the review link and *build it now?* It never builds from the notes. The skill's description names pasted notes, so it loads without `/plan`. `/continue` drops its review-block bullet.
- **The old marker is retired.** `Review notes from review.html` joins `scripts/retired-names.json`.

**Updating.** An active change's page picks up the new copy on its next build. A page built before 25.4.0 still copies `/continue`; rebuild it (`/plan` rebuilds on any edit) before copying notes from it.

## 25.3.0 — Tests that guard AI-written code

- **The app carries no browser.** The review page's browser test moves from `app/review/` to WongStack's own checks (`scripts/tests/review-browser.test.mjs`), on `playwright-core` and the CI runner's Google Chrome. The scaffold drops `playwright`, `review/*.test.mjs` leaves its `test` script and `knip.jsonc`, and `test.yml` no longer installs Chromium, about 19 seconds per run.
- **Mutation testing skips static mutants.** `app/stryker.conf.json` sets `ignoreStatic`. A static mutant changes code that runs once when a module loads, so testing it reruns every test; in one repo they were 17% of the mutants and 81% of the time. The 100% break threshold stays for every other mutant.
- **The login check is tested with a real signature.** `app/worker/access.test.ts` signs tokens with a key generated in the test instead of mocking `crypto.subtle`, and a token signed by another key is refused. `access.ts` drops its base64 padding code, which `atob` never needed, and marks two mutants that change nothing observable with a `Stryker disable` comment and its reason.
- **The walkthrough cleanup deletes only its own temp folders.** `verify-staging.sh cleanup` resolves the path and accepts only a `wong-verify-*` or `wong-walk-*` directory directly inside the system temp directory.
- **Memory reports real supersedes.** `memory.mjs put-facts` counts a supersede only when the store marked the old fact; one that names a missing or already-superseded fact counts as added.
- **Scripts pass shellcheck.** `scripts/lib-wrangler-config.sh` declares that its callers read the variables it sets; two small lint fixes in the memory and routine scripts. No behavior changes.

WongStack's own checks, which no repo receives, now test each guard script's refusal path, lint the scripts, run shellcheck, and hold script coverage to a floor that only rises.

**Updating.** `/wong-sync` removes `app/review/` and `playwright` from `app/package.json` and the browser step from `test.yml`, and adds `ignoreStatic`. The first CI run after it tests every mutant once, because the Stryker config changed. If you added your own browser tests to the app, keep `playwright` and add your own install step.

## 25.2.1 — Each rule written once, and old names caught

- **Each rule has one owner.** Skills, references, and wiki pages that restated a rule now link its owner: the git boundary, the gate, the ask format, credential exclusion, the widen, the Access service token, the walk mechanics, and the mini-app flow. `save/references/archived-save.md` folds into `save/SKILL.md` ([the archived handoff](.agents/skills/save/SKILL.md#the-archived-handoff)), and `save/references/spec-sync.md` into [the CLI contract](.agents/skills/plan/references/openspec-cli.md#reconcile-deltas). Pasted review notes move from `/continue` to [`/plan`](.agents/skills/plan/SKILL.md#review-notes). No step, command, or behavior changes.
- **The wiki says each thing once.** [The staging walkthrough](wiki/development/staging-walkthrough.md) keeps only its reasons. [Cloudflare Access](wiki/stack/cloudflare-access.md) owns the service token, and [the D1 pipeline](wiki/stack/d1-pipeline.md) owns `.dev.vars` and secret parity. The memory page's "The memory token" heading is now [The memory key](wiki/development/memory.md#the-memory-key).
- **Specs match what ships.** `memory-worker` folds into `memory-store`, and `session-notes` into `memory-capture` and `delivery-gate`, word for word; archive retires both. Stale names are fixed: `openspec-archive-change`, `/opsx:apply`, the `walk` skill, and the memory token.
- **A retired-names check.** `scripts/check-retired-names.mjs` fails CI when a live file names something in `scripts/retired-names.json`, and says what replaced it. It is meta-repo only. [The payload rule](.agents/rules/payload.md) adds the old name to the list whenever a change removes or renames something.
- **Deploy scripts share their helpers.** `scripts/lib-wrangler-config.sh` gains `wong_preview_alias`, `wong_preview_url`, and `wong_ci_branch`, used by `cf-deploy.sh`, `cf-preview.sh`, and `cf-build.sh`. Exit codes and messages are unchanged.
- **Entries before 19.0.0 are in git history.** This file drops from about 31,600 words to 4,200.

**Updating.** `/wong-sync` brings the edited skills, references, wiki pages, and scripts. A link in your own pages to `memory.md#the-memory-token`, `save/references/archived-save.md`, or `save/references/spec-sync.md` needs the new target above.

## 25.2.0 — The review page works on a phone

- **One tap to comment.** Every Why paragraph, item, and decision on `review.html` shows a **+ Note** button that opens the note box. A saved note's pin takes its place. A mouse click on the text still offers "Add note"; a touch tap on text does nothing, so a stray tap while scrolling opens nothing.
- **Drawings fold and use the full width.** `build-review.mjs` writes each drawing as a `<details class="drawing">` after the item's text column, so it starts folded and spans the whole card when opened. The fold row counts the notes on the drawing's lines. The page fits a drawing by font size and has no zoom buttons; a drag scrolls the page.
- **A full-screen view zooms and moves the drawing.** A tap on a drawing, or **Full screen**, opens it bigger. −, Fit, +, a pinch, and a Ctrl or Cmd wheel zoom it; the browser's own scrolling moves it, so a host app such as Paseo should no longer take the drag for a sidebar swipe. Tap a line to note it. Escape or Close returns to the page.
- **The phone note box stays on screen.** It is placed from the top of the visible screen and capped at its height, so a keyboard never pushes its top out of view. Its location line is one line, and "Discard draft" is now "Discard".

Note ids, labels, storage, and the copy format do not change, so saved notes stay attached. An active change picks up the new kit on its next page build; archived pages are not rebuilt.

## 25.1.0 — Learn the development loop by chatting

- **A new tutorial.** The starter landing page opens with *Learn the development loop*: one plain message and a **Copy** button. The message asks the agent to remove the tutorial and explain each step, so the first change teaches the plan, the preview, and publishing in the chat. When the browser blocks copying, the button says to copy the message by hand. The tutorial's test moves to `app/src/Tutorial.test.tsx`, so removing the tutorial takes its test with it.
- **One home page.** The build no longer writes the `/apps/` list page; `mini-apps/router.mjs` redirects `/apps/` to `/`, and the home page is the list. The example app's back link reads *Home* and points at `/`. When the list does not load, the home page says to reload instead of linking to `/apps/`.
- **The home page looks like the mini apps.** `app/src/index.css` and `App.css` drop the Vite template's purple theme for the mini apps' plain style: `system-ui`, `color-scheme: light dark`, system colors, and 1px outlines.
- **Setup points to it.** The closing report of [setup's provisioning runbook](.agents/skills/wong-setup/references/cloudflare.md#step-5--the-closing-report) ends on the site's address and the message to copy.

**Updating.** `/wong-sync` replaces the old tutorial message only when your landing page still shows it. If you removed it, it stays removed. If your own landing page does not list the mini apps, the plan adds the list, because `/apps/` now opens your home page. Your own mini apps keep their *All mini apps* link; it still works, and lands on the home page.

## 25.0.0 — One route for every change, with a preview right after building

**Breaking.** A mini app no longer has its own route, and `/apply` no longer saves when it finishes.

- **`/apply` ends with a preview from this machine.** When every task is done, it asks `.github/scripts/app-untouched.sh --worktree` whether the app changed. If it did, it runs `scripts/cf-preview.sh --alias <change-name>` and reports the link. Then it asks *publish it?*, *change it more*, or *save it*. It never invokes `/save` on completion. A change that leaves the app untouched gets no upload: the agent does the task and reports. Inside `/ship`, `/apply` still returns with no upload, and task-driven saves still run mid-list.
- **Only `/save` and `/ship` push.** `/save` opens the pull request when you want a checkpoint. `/ship` saves once, waits for CI, walks the preview, and merges, as before.
- **A mini app takes the same loop.** "Make me a …" gets a plan with a review link and *build it now?*, then the host preview at `/apps/<name>/`, then *publish it?*. It goes live only through `/ship`, and CI still runs only the changed app's tests.
- **`app-untouched.sh` gains `--worktree`.** It answers for the uncommitted work, untracked files included, against the merge base with `origin/<default>`. The CI mode does not change.
- **Removed:** `save/references/mini-app-save.md`, `save/scripts/mini-app-push.sh`, the `mini-app` mode of `save/scripts/render-pr-body.mjs`, `/apply`'s mini-app path, and `/ship`'s mini-app merge. The `WONG-STACK` block's mini-app rule no longer mentions a direct save.

**Updating.** Finish or save a half-built mini app before you sync: a save after the update opens a pull request instead of pushing to `main`. `/wong-sync` deletes the removed files. Apps you already saved stay live and unchanged.

## 24.0.2 — OpenSpec 1.13.2

- **OpenSpec 1.13.2 replaces 1.8.0.** The install command in `save/references/preconditions.md`, the CI install, and the docs name 1.13.2. The commands WongStack uses (`init --tools none`, `context`, `list`, `status`, `instructions`, `validate`, `archive`) keep their JSON shape; `instructions apply` adds `taskTrackingConfigured`.
- **CI validates every spec strictly.** The `payload` check runs `openspec validate --specs --strict`, which since 1.11.0 fails a Purpose still left as the archive's `TBD` placeholder. `delivery-gate` and `secrets-convention` get a real Purpose.

**Updating.** Run `npm install -g @fission-ai/openspec@1.13.2`. In your own repo, `openspec validate --specs --strict` names any spec whose Purpose still says `TBD`; write what it is for.

## 24.0.1 — The Worker runs first for all its routes

- **Memory and the API work again in production.** 24.0.0 set `run_worker_first` to `["/apps/*"]`. With a list, every path not in it gets the single-page fallback, so `POST /_memory/*` and `POST /api/*` answered 405. The `wrangler.jsonc` fragment and the app config now list `["/api/*", "/_memory/*", "/apps/*"]`, and a script test holds that list. An install on 24.0.0: add the two missing entries to `run_worker_first` in `app/wrangler.jsonc`; `/wong-sync` plans it.

## 24.0.0 — Your app serves the mini apps

**Breaking.** There is no separate mini-app Worker any more. Your app's Worker serves every mini app at `/apps/<name>/`, and the old `<repo>-mini` address stops working.

- **One Worker per repo.** `app/worker/index.ts` sends `/apps/*` to the new `mini-apps/router.mjs`, the same way it sends `/_memory/*` to memory. `mini-apps/routes.mjs` finds each app's `api.mjs` with a Vite glob, so a new app needs no edit. A handler gets only `DB`, never the memory bindings. The `wrangler.jsonc` fragment gains `assets.binding: "ASSETS"` and `run_worker_first: ["/apps/*"]`, so an app's API wins over the single-page fallback.
- **The build copies the apps in.** After `build:app`, `cf-build.sh` runs `mini-dashboard.mjs --into <assets>`. It copies each app's pages, never `api.mjs`, tests, or TypeScript, to `/apps/<name>/`, and writes the list page `/apps/` and its data `/apps/apps.json`. The assets folder comes from the new `assets-dir` read in `lib-wrangler-config`.
- **A preview builds the whole app.** `scripts/cf-preview.sh --alias mini-<name>` replaces `cf-mini.sh preview`. It installs `app/` when it has no `node_modules`, migrates staging, builds for staging, and uploads a preview version of the staging Worker. It is slower than before, and previews no longer expire.
- **A mini-app save deploys your app.** The direct save to `main` does not change. CI still runs only the changed app's tests, but it now builds and deploys the main Worker. `app-untouched.sh` counts only `mini-apps/apps/*` as untouched, so a change to the router runs the main suite. The mini-app deploy block and its `staging-mini` preview are gone from `deploy.yml`.
- **A new landing page.** The starter app's Vite template page becomes a tutorial message and a list of your mini apps. The tutorial's one task is to remove itself: say `remove the tutorial message`, and the agent walks you through the plan, the preview, and publishing.
- **Removed:** `mini-apps/wrangler.jsonc` and its fragment, `mini-apps/worker.ts`, `mini-apps/tsconfig.json`, `mini-apps/.gitignore`, `mini-apps/apps/.assetsignore`, `scripts/cf-mini.sh`, and the seven-day preview expiry.

**Updating.** `/wong-sync` plans the move through [setup's provisioning runbook](.agents/skills/wong-setup/references/cloudflare.md#4c-the-two-app-databases-and-the-config):
1. The sync change adds the `/apps/` route to `app/worker/index.ts` and the two `assets` keys to `app/wrangler.jsonc`, and deletes the mini Worker's files. Your landing page stays as it is; `/apps/` lists the apps.
2. After it merges and production deploys, open `/apps/` and each saved app.
3. Only then, delete the `<repo>-mini` and `<repo>-mini-staging` Workers.

## 23.2.0 — The assistant comes first, in short plain messages

- **Short, plain messages replace STE100.** The `WONG-STACK` block no longer asks for ASD-STE100 Simplified Technical English. One rule, *keep messages short and plain*, replaces it and "Answer in a few lines": the point first, a few lines, everyday words. The agent names git, OpenSpec, or CI only when the person asks or must act. Code, commands, identifiers, and quotations stay exact. [`wiki/voice.md`](wiki/voice.md) owns the rule and gains an everyday-words line. `asking-the-user.md` points to it.
- **Plain requests come first.** "Do a plain request directly" is now the first rule in the block, before the change loop.
- **The README and wiki welcome a newcomer.** The README opens with what the assistant does, example requests, three setup steps, and where to chat, with no developer terms. The commands, comparison, requirements, and layout sit under "For developers". [`wiki/README.md`](wiki/README.md) opens with the assistant and links [getting started](wiki/stack/getting-started.md), which now shows asking for anything before the change loop.

**Updating.** `/wong-sync` brings the new rule, `voice.md`, and the reference line. Nothing else to do. Your own wiki pages keep their prose until you next edit them.

## 23.1.0 — Plans a non-technical person can read

- **Plans are written for the person who asked.** A person page in `wiki/people/` can hold one line, `**Technical level:** technical` or `non-technical`. With no line, the agent assumes non-technical. A plan's Why and What Changes then say what the person will see, get, or be able to do, and file names, code, and commands move into the design, specs, and tasks. [The ask convention](.agents/skills/explore/references/asking-the-user.md#write-at-the-readers-level) owns the rule, and `openspec/config.yaml` gives it to every draft. A technical reader's plan does not change.
- **Questions and reports name outcomes.** Every ask, blocker report, and next-step question uses the reader's level. A skill tries the fixes its rules allow before it asks, and `/ship`'s failed-walk question becomes *fix it first, or publish anyway?* for a non-technical reader. `/apply` and `/ship` start their reports with the outcome.
- **You just ask.** A code change asked for with no command stops twice: at the plan (*build it now?*) and after the preview (*publish it?*). `/ship` and `/apply` keep their reach when you type them. [The change loop](wiki/development/the-change-loop.md#just-ask) owns the rule, and the `WONG-STACK` block states it.
- **Every plan ends with a link to its review page.** `build-review.mjs` prints the page's absolute path after its status line, and a standalone `/plan` ends with *Click here to see the plan:* and that link, just above the next-step question.

**Updating.** `/wong-sync` takes the new text and script. Nothing to migrate: with no level line, plans become plain. An engineer says once that they are technical, and the agent records it on their page.

## 23.0.1 — A mini-app save retries once when main moved

- **A moved `main` gets one rebase, not a pull request.** A mini-app save now pushes through the new `save/scripts/mini-app-push.sh`. It runs the app's tests and pushes. When the push is rejected only because `main` moved, it rebases once, runs the tests again, and pushes again. It never forces a push. It falls back to a pull request when the rebase conflicts, the tests fail on the new `main`, the second push is rejected, or the push is refused for another reason, such as branch rules. It prints `pushed`, `rebased`, and `reason`, and a real-git test covers each path. Before this, any rejected push fell back to a pull request, as the first saved mini app did when another release landed during its save.

## 23.0.0 — Memory lives in your app's production Worker

**Breaking.** There is no separate memory Worker any more. Your app's production Worker serves session memory, and CI deploys it with the app.

- **One Worker per repo.** `app/worker/index.ts` sends `/_memory/*` to the memory skill's route module, on the production Worker's `MEMORY_DB` and `MEMORY_BUCKET` bindings. The staging Worker and previews bind neither and answer 404. The route keeps the same requests, keys, roles, and transcript rules as 21.0.0. The shared `wong-memory` Worker and its `wong-memory-keys` database are gone.
- **`memory.mjs worker deploy` is removed.** A merge to `main` deploys a memory change. `member add`, `member remove`, and `member list` stay, with `CLOUDFLARE_API_TOKEN`.
- **Keys live in the memory database.** Migration `0002` adds a `memory_keys` table. The route refuses every statement that names it, so no key can read or change keys.
- **The token picks the route.** A memory key (`wongm_...`) goes to `components.memory.worker`, now `https://<worker>.<subdomain>.workers.dev/_memory`. Any other token goes to the Cloudflare API, as before. Before production first deploys the route, a key's facts wait in the spool.
- **The pipeline knows the memory bindings.** `secrets:check` does not ask staging to twin a `MEMORY_*` binding, and `cf-build.sh` never reads `MEMORY_DB` as the app's database. The [`wrangler.jsonc` fragment](.agents/skills/wong-sync/references/stack-pack-fragments.md#wranglerjsonc--the-worker-entry-bindings-and-envstaging) gains both bindings at the top level only.
- **Access.** Keep `workers.dev` on for the production Worker, or bypass `/_memory/*`: [the Access page](wiki/stack/cloudflare-access.md#4-bypass-the-public-surface).

**Updating.** `/wong-sync` plans the move through [setup's provisioning runbook](.agents/skills/wong-setup/references/cloudflare.md#4b-the-memory-store):
1. The sync change adds the route to `app/worker/index.ts`, the memory bindings to `app/wrangler.jsonc`, and `worker` to the install record. It runs `memory.mjs migrate`, and gives `<repo>-deploy` R2 access when the store has a bucket.
2. After it merges and production deploys, run `memory.mjs member add <your git email> --admin --env`, then `memory.mjs digest`.
3. Only then, delete the old `<repo>-memory` Cloudflare token.

Until step 2, the store keeps working with the old token. Teammates who held that token need a member key from the admin.

## 22.0.1 — Only the mini-app scaffold ships, not every mini app

- **The scaffold lists what ships.** `payload-files.json` named the whole `mini-apps/` folder, so an app made in the WongStack source repo would have reached every repo that installs or syncs WongStack. It now lists the mini Worker (`worker.ts`, its editor config, and its ignore files) and the example app `mini-apps/apps/hello/`, and nothing else. `mini-apps/wrangler.jsonc` stays out, as before. A sync test with the real manifest checks that a second app folder is never selected. A repo on 22.0.0 already has these files, so its next `/wong-sync` changes nothing.

## 22.0.0 — A lighter loop, mini apps, and verbs for any work

**Breaking.** `/plan`'s review page, `/ship`'s checkpoints, and `/apply`'s completion inside `/ship` change their contracts.

- **The review page is one scrolling document with text drawings.** `/plan` draws each visual as a fenced `text` block inside its What Changes bullet, top to bottom and about 40 columns wide, with no design subagent and no browser check. The page shows Why, the items with their drawings, and the Decision log labeled *asked*, *assumed*, or *log*. A drawing opens fitted to the screen; pinch or press + to zoom, and drag to pan. Tap an item to add a note: there is no annotate mode, and a drag still scrolls. Removed: `plan/references/review-author.md`, `plan/references/review-examples.html`, `plan/scripts/check-review.js`, and the per-change `review-visuals.html`. An active change planned in the old format keeps its page with a proposal-only refresh; archived pages are not rebuilt. Each Decision-log bullet now holds one decision and starts with *Asked* or *Assumed*.
- **A one-go `/ship` runs CI once.** When `/ship` pulls in `/apply`, `/apply` returns without `/save`; `/ship` archives, saves once, walks the preview with `/verify`, and merges. The new `ship/scripts/merge.sh` does the merge, the retarget, the branch delete, and the checkout sync. A standalone `/apply` still saves when it completes.
- **Mini apps.** "Make me a …" builds `mini-apps/apps/<name>/` on a small Worker beside the main app, with no build step, a plain-JavaScript handler, and its own `node --test` tests, so a preview never builds `app/`. `scripts/cf-mini.sh preview` uploads a preview from the agent host in seconds, on staging data, and the preview expires after seven days. `/save` then takes a second direct route beside the prose route: it runs the app's tests on the host and pushes straight to `main`, where CI runs them again and deploys only the production mini Worker. A diff outside the app's folder, such as a migration, or a rejected push falls back to a pull request, which `/ship` merges with no change record and no walk. `scripts/mini-dashboard.mjs` lists every saved app. New: the `mini-apps/` scaffold, [mini apps](wiki/stack/mini-apps.md), `save/references/mini-app-save.md`, and a `mini-app` mode in the PR body renderer. Setup creates `mini-apps/wrangler.jsonc` from a new fragment; an existing repo adds it through `/wong-sync`. The pack's config resolver now skips `mini-apps/`.
- **A verb you invoke serves any work.** Work that changes no repo file gets a to-do from `/plan`, a confirm before each outward action in `/apply`, a memory thread from `/save`, and a resume from `/continue`. `/ship` stays for repo changes. A plain request still needs no verb.
- **CI skips the main app when a branch leaves it untouched.** The new core `.github/scripts/app-untouched.sh` compares the whole branch with the default branch. On a docs-only branch (`wiki/`, `openspec/`, or `.md` files) or a mini-apps-only branch, `test.yml` and `deploy.yml` skip the main app's steps inside the job, so a required check still reports. A mini-app branch runs only the changed apps' tests.

## 21.0.0 — Team memory: every memory call goes through one memory Worker per account

**Breaking.** Every install changes how it reaches its memory store. No person holds a Cloudflare token for memory any more, because D1 permissions reach every database in the account, the app's production database included.

- **One memory Worker per Cloudflare account.** `wong-memory` serves every repo's memory store in the account, home included. It is separate from every app Worker, and it can reach only the memory databases and buckets. `memory.mjs worker deploy` deploys it, attaches this repo, keeps every other repo's attachment, drops attachments to deleted stores, and records the URL as `components.memory.worker`.
- **Memory keys, not tokens.** `CLOUDFLARE_MEMORY_TOKEN` now holds a memory key (`wongm_...`). Each key opens one repo's store, as admin or member. The `wong-memory-keys` database holds only key hashes, and no key can reach it. `member add <email> [--admin] [--env]`, `member remove`, and `member list` manage keys with `CLOUDFLARE_API_TOKEN`. `migrate` also runs with that token.
- **Transcripts are private to their author.** New uploads go to `sessions/<author email>/<agent>/<session-id>.jsonl`. A member reads only their own; the admin reads all, including older transcripts.
- **Personal facts in a team.** Once a repo has a member (`components.memory.team`), the digest and search show only your own `user` and `feedback` facts, matched on every email on your people page. `project` and `thread` facts come from everyone. `search --everyone` shows all. A solo repo does not change.

**Moving an existing install.** `/wong-sync` plans it through [setup's provisioning runbook](.agents/skills/wong-setup/references/cloudflare.md#4b-the-memory-store):
1. Run `memory.mjs worker deploy`.
2. Run `memory.mjs member add <your git email> --admin --env`.
3. Check `memory.mjs digest`.
4. Only then, delete the old `<repo>-memory` Cloudflare token.

Until you move, the store keeps working with the old token. Teammates who held that token need a member key from the admin.

## 20.2.0 — A server setup script you can fork

- **`server/setup.sh` turns a fresh Ubuntu 24.04 server into a workspace for agents.** Run it as root: it makes the workspace user (`WORKSPACE_USER`, default `wong`), installs Node.js 24, `git`, `gh`, OpenSpec, Paseo, Claude Code, Codex, OpenCode, and agent-browser with its Chrome, and runs Paseo as a service for that user. It checks its own result last and prints `missing: <name>` on a gap. It is safe to run again.
- **[`server/README.md`](server/README.md) is the contract a host relies on:** the command, the input, the end state, the paths it never touches, and a 12 KiB size budget, so a host can embed the script in first-boot data. A new test holds the script to the budget, checks its syntax, and checks that the final check covers every promised tool.
- **Your fork is your template.** Edit the script in your fork to change what every server gets; a host that runs a pinned commit of your fork builds your servers, and you own the template.
- **Source-only.** `server/` is not payload, so `/wong-sync` adds nothing to installed repos. [Required tools](wiki/development/required-tools.md) now names the script as the one place WongStack installs Paseo.

## 20.1.1 — Override the vulnerable qs in the app scaffold

- **`qs` resolves to 6.16.0.** `app/package.json` gets `"overrides": { "qs": "^6.16.0" }`. Stryker 10.0.0 pins `typed-rest-client ~2.3.0`, which pins the vulnerable `qs` 6.15.1, so no normal update could fix it. Only Stryker's dashboard reporter uses `qs`; the app's runtime does not change. Remove the override when Stryker moves to `typed-rest-client` 3.

## 20.1.0 — Mutation testing re-tests only what changed

- **Stryker is incremental.** The scaffold's `app/stryker.conf.json` sets `"incremental": true`. Stryker keeps each mutant's result in `app/reports/stryker-incremental.json` (git-ignored) and reuses it when the mutant's code and the test that killed it did not change; it tests every other mutant. The 100% break threshold and the one `npm test` command stay. `npx stryker run --force` tests every mutant.
- **The Test workflow keeps the result file between runs.** [`test.yml`](.github/workflows/test.yml) restores the file before "Test" and saves it after, also after a red run. A branch starts from its own newest file, else the default branch's. The key hashes the suite's lockfile, Stryker config, and Vitest config, so a dependency or config change tests every mutant. A suite with no Stryker config runs no cache step.
- **Why:** a full mutation run grows with the app. In one downstream repo it took 14 of the Test check's 15 minutes, on every push. The first run after this update has no file and tests every mutant; later pushes re-test only what changed. If you edited your own `stryker.conf.json`, `/wong-sync` adapts the one-line change.

## 20.0.0 — An assistant in every repo: direct requests, a wiki that grows from use, and home

**Breaking.** Every install changes how it handles requests and what it writes to the wiki. There is no mode: every repo follows the same rules.

- **Plain requests are done directly.** The `WONG-STACK` block now says: do research, errands, reminders, and questions with no verb and no question round; build or change code through the verbs. `/explore` still runs before every plan.
- **The wiki holds repeatable knowledge and grows from use.** Its scope widens from "general, reusable processes" to process, people, the company, and the project. The test: will this help with a future task that is not this one? The agent writes such knowledge when it learns it, including "read this and remember it" and answers worth keeping, citing sources by URL. The block's "Don't edit `wiki/` mid-task" rule is replaced. [Wiki style](wiki/wiki-style.md#repeatable-knowledge) owns the rules: `wiki/people/<name>.md` pages matched by git email and created on first use, four writing rules, and no seeded sections.
- **`/ship` is the catch-up.** Its distill step reads every live fact from the sessions on the change's branch (`search --branch`), not only the change's slug, and places repeatable facts by progressive disclosure, people pages included.
- **Home.** A person can record one repo per machine as their home in `~/.wong-stack/machine.json`; `/wong-setup` asks. Every other repo then loads the person's `people/` page and live `user` and `feedback` facts from home at session start, in a capped **From home** part of the digest. Facts about private life go to home's store through the new `memory.mjs --home` option (on `search`, `show`, `gate`, `put-facts`), wait in home's spool when home is offline, and are dropped when no home is recorded. No new database or token. [Home](wiki/development/home.md) owns the details.
- **Saved browser logins.** The first login points agent-browser at one persistent profile in `~/.agent-browser/config.json`; the person logs in once, and later tasks reuse the session. Personal browsing runs one task at a time. `/verify` now runs each browser journey in its own temporary profile, so a walk never carries personal logins.
- **Short chat replies.** The block tells the agent to answer in a few lines and give more detail when asked.
- **Tests:** the memory harness keys its fake databases by id; new tests cover `--home`, the home spool, the From-home part, and the `/verify` profile. The garbled 19.0.2 entry below is repaired.

## 19.1.0 — one file per secrets role, and branch copies in worktrees

- Two live secrets files, one role and one place each. The root `.env` holds what you and the scripts use to reach Cloudflare, and never reaches a Worker. `app/.dev.vars` holds the secrets the Worker reads at runtime. [Which file holds what](wiki/stack/d1-pipeline.md#env-and-devvars-are-not-interchangeable).
- `.dev.vars.example` moves from the repo root to `app/.dev.vars.example`, beside `app/wrangler.jsonc`. `secrets:push` and `secrets:check` always read that folder, so the root copy was never read. **If your repo has a root `.dev.vars`, move it to `app/.dev.vars`** (beside your wrangler config) by hand, and move the example with it.
- A linked worktree works on its own branch copy of each live file. The new [`worktree-secrets.mjs`](.agents/skills/ship/scripts/worktree-secrets.mjs) `seed` copies the primary's files into a new worktree and records a baseline of key-name hashes in the worktree's Git directory. Wire it into your worktree tool's setup; this repo's `paseo.json` does. [The secrets convention](wiki/development/secrets.md#worktrees-and-branch-copies) owns the lifecycle.
- A branch writes an add or a rotation to both copies now, and keeps a deletion or a branch-only value in its own copy. [`/ship`](.agents/skills/ship/SKILL.md) runs `worktree-secrets.mjs promote` after the merge. It applies only what the branch changed, skips and names a key both sides changed, and prints key names, never values. Like the post-merge sync, it cannot fail a merged ship.
- The [secrets rule](.agents/rules/secrets.md) now loads for `.dev.vars*` too. It says which file holds what and how each kind of edit reaches the primary. `/save`'s named-secret step writes an add or a rotation to the seeded branch copy as well as the primary.
- `secrets:push` in a linked worktree that has no `app/.dev.vars` reads the primary checkout's copy, and says so. A local copy still wins, and the `.env` refusal is unchanged.
- [The agent knowledge center](wiki/agent-knowledge-center.md#what-each-surface-owns) lists path-scoped rules as a surface, and says to prefer a rule to a hook for an edit-time convention.

## 19.0.2 — Background capture works in don't-ask mode

- **Memory:** background capture no longer fails under `dontAsk`. Claude Code denied the 19.0.0 heredoc when a fact held characters such as `<`, `>`, `|`, or `$`. Each run now makes one temp folder outside the repo, grants writes to it alone (`Edit(...)` and `--add-dir`), and passes `--file <path>` to `memory.mjs`. The folder is deleted when the run ends. Codex gets the same folder as a writable root. Interactive sessions keep the stdin heredoc.
- **`/ship`** no longer prints a delete error when GitHub already deleted the branch at merge. It checks `git ls-remote --heads` first, and the report says "deleted at merge".
- This source repo's Dependabot ignores `@types/node` major versions, which follow `.nvmrc`. Not shipped to installs.

## 19.0.1 — Records from the old notes migration stay readable

- The memory-store spec states that records from an earlier notes migration stay readable: `migration:<slug>` sessions, facts with source `migration`, and `migration/<slug>.md` objects in R2. `memory.mjs source <fact-id>` prints the note text behind a migrated fact. A new test guards this, and a second test checks that no command imports `notes/`.
- The write-gate requirement no longer names the migration as a writer. No shipped behavior changes.

## 19.0.0 — A fresh start: safer edge cases, no legacy paths, an open-source surface

**Breaking.** Installs from before 19.0.0 are not supported. `/wong-sync` no longer migrates `notes/`, the `.claude/` folder layout, the CI secret, the generated `openspec-*` layer, the `.wong-framework.json` record, or the `components.stackPack`, `appScaffold`, and `ui` flags. Set such a repo up again in an empty folder with [`/wong-setup`](.agents/skills/wong-setup/SKILL.md).

- **Safer failure paths:**
  - `/ship` merges with `--match-head-commit` and deletes the branch only after the PR state is `MERGED`. It retargets stacked PRs to the real default branch.
  - The CI gate waits for the pushed commit's checks. `NONE` means that the repo has no workflow files. A failed `gh` call is `UNKNOWN`, and `UNKNOWN` never merges.
  - `/save`, `/continue`, and `/ship` check [shared preconditions](.agents/skills/save/references/preconditions.md) first. A dirty default branch goes to `/save`.
  - Setup creates the GitHub repository and `origin`.
- **Pack scripts read the wrangler config with one JSONC parser** in `scripts/lib-wrangler-config.mjs`. The production guard in `cf-deploy.sh` can no longer be passed by a `database_name` key or by a comment. A Worker with no D1 builds and deploys. The staging reset refuses the production database. TOML config is refused with a clear message. New pack file: `scripts/lib-cli.mjs`.
- **Memory:**
  - The session-start hook exits within its 5 s timeout when the store cannot be reached.
  - Background capture passes JSON on stdin, so it no longer fails in don't-ask mode.
  - `migrate` applies each migration once. The digest is capped at 40 lines and 6 KB, with open threads first, and it loads only on startup and resume.
- **Less to read:**
  - Each rule has one owner. The change-selection order has named rungs in [the evidence contract](.agents/skills/save/references/checkpoint-evidence.md#selection-rungs).
  - `/ship` and `/verify` are about half their size, and skill instructions are about 3,200 words shorter.
  - The vendored `agent-browser` skill no longer triggers on its own.
- **Open-source surface:**
  - Markdown links name the real `.agents/` paths, so they open on github.com, and the link checker fails on a link through a symlink.
  - The README states the problem first, and it has a layout table and correct requirements.
  - New files: `CODE_OF_CONDUCT.md`, `.github/CONTRIBUTING.md`, issue and PR templates, `CODEOWNERS`, `.gitattributes`, `.editorconfig`, and `.nvmrc` (Node 22).
  - Workflow actions are pinned by SHA and have job timeouts. Production deploys run in a `production` environment.
  - This source repo also gets Dependabot, which is not shipped to installs.
- Each release is now tagged `v<VERSION>` and published as a GitHub Release, starting with this one.

## Before 19.0.0

Entries for 18.1.0 and earlier are in git history: `git show 47385c9:CHANGELOG.md`. Installs from before 19.0.0 now update in place through [catching up an older install](.agents/skills/wong-sync/references/catch-up.md), which carries the moves those entries asked for.
