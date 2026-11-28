# Changelog

All notable changes to CalSync. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Sync rules for each direction between two calendars (What goes where, on the Sync tab). Each can be on or off, copy
  the title or a text of your choice, and copy the description, place, video call link, guest list (as text), reminders
  and privacy. Copies can carry a tag in front of the title, with a live preview, and a colour of their own or the
  original's.
- Filters per direction: free events, Maybe and unanswered invites, all-day events, birthdays, out of office, title
  words, colours or categories, days of the week and a time of day. Each can leave out or keep only.
- A sync window: how many days back and ahead, in Settings (default 0 and 120, as before).
- The Preview says why each event is or isn't copied, and which rule decided.
- Turning a direction off, or stopping a calendar, asks whether to remove or keep the copies it made.
- An Activity page with every run, a status for each direction (Synced, Syncing, Error, Off) and Resync.
- Faster sync: a one-minute check asks Google and Microsoft calendars whether anything changed. With a public https
  address (`CALSYNC_PUBLIC_URL`), Google push channels and Microsoft Graph subscriptions trigger a sync within seconds.
- The Calendar tab is a full calendar: day, week and month, a time grid, keyboard keys, new events (repeat, guests,
  Meet or Teams, place, busy or free, private, colour), changing, dragging and resizing with repeat scope (this one,
  this and following, every one), Undo for 10 seconds, a choice to email guests, RSVP and Join, copies that open their
  original, per-calendar colours, Hide copies, Hide weekends, week numbers, a second time zone, search with `cal:`,
  `from:`, `before:` and `after:`, and print.
- Agent tools: `calsync_sync_rules`, `calsync_why`, `calsync_activity`, and `calsync_resync` with `--allow-write`.
- `calsync.set_home(path)` and `calsync_web.serve(host, port, home, block)` for running the engine and page from code.

- One-click sign-in: Sign in with Google and Sign in with Microsoft use CalSync's own apps with PKCE and a loopback
  redirect, in the web page, the desktop app (which opens the system browser) and `calsync auth`. A work or school
  account that needs an administrator's approval gets a plain message and the .ics route. Your own apps still work,
  under Advanced. Until Google verifies CalSync's app, Google shows an "unverified app" screen first (CalSync says
  how to go on) and at most 100 people can sign in with it.

### Changed
- Sync page: each account and calendar shows its provider's mark (Google, Microsoft, iCloud, Fastmail, Yahoo, AOL,
  Zoho, Nextcloud, other CalDAV, .ics link, booking apps), drawn in the page with no outside requests. Signed-in
  accounts show their address. Google's comes from its primary calendar, on the scopes it already has, and accounts
  signed in earlier get it on their next sync. Microsoft's comes from the sign-in itself (`openid email`, asked only
  when signing in), so an account signed in earlier shows it after its next sign-in.
- The Calendar tab's quick-add routes (`/quick`, `/quick/add`) are gone with the box; `calsync new` is quick add.
- Calendar tab header: one row with Search, Day/Week/Month, ‹ Today ›, a Filter menu (calendars, Hide copies, Hide
  weekends, Week numbers, Print, with a count when something is hidden) and a + button for a new event. Search lights
  up matching events in view as you type; Enter still searches everything. The quick-add box is gone from the page;
  `calsync new` still takes plain words. The page asks for its stylesheet and script by hash, so a change shows
  without a hard refresh.
- No page password. CalSync opens straight to the app: no first-run password, sign-in page, recovery code or
  `calsync reset-password`. It stays yours by being local: it listens on 127.0.0.1, answers only to localhost or
  127.0.0.1 with its own port (against DNS rebinding), takes a change only with this page's Origin or Referer and a form
  token tied to the browser, and sends no CORS headers. Listening on any other address needs `CALSYNC_ALLOW_REMOTE=1`
  and prints a warning; `compose.yaml` sets it and still publishes the port on 127.0.0.1 only. An older install's
  `secrets/web.json` is left alone and no longer read. One-click Google and Microsoft sign-in, for connecting
  calendars, is unchanged.
- The CalDAV app-password field has a show/hide button.
- Pages load one same-origin script (`/app.js`) for keys, dragging and the Undo countdown. The content policy
  still allows no inline script or style, and every page works without it.
- Google birthdays are read (and left out of syncs by default) so they show on the Calendar tab.
- Configs from before rules keep their behaviour: Busy only and Don't copy X here map onto the new rules, and copies
  made before are not rewritten.
- A desktop app for Windows (`desktop/`, Tauri 2). It runs the engine and the setup page on 127.0.0.1 in an app window,
  with a tray icon: Open CalSync, Sync now, Pause, the last sync and its problems, Keep syncing in the background,
  Start on login, and Quit. `desktop\build.ps1` makes the installer; it isn't signed or released yet.

### Fixed
- On Windows, CalSync run from source or with pip showed and wrote times in UTC: Windows Python has no time zone data,
  and zones the built-in table didn't know (like "US Eastern Standard Time", Indiana) fell back to UTC. `tzdata` is
  now listed in the install docs (the package already required it), the engine asks Windows' own ICU for any zone its
  table doesn't know (the desktop app did this alone before), and when no zone can be found, Settings and the
  Calendar tab say so and ask you to choose one instead of quietly using UTC.
- On Windows, a second CalSync (or `calsync mcp --http`) could start on a port that was already in use, and the two
  then answered at random. It now takes its port for itself there (SO_EXCLUSIVEADDRUSE), and when the port is taken it
  stops with "Port 8484 is already in use, probably by another CalSync" and how to reach that one or pick another.

## [0.1.0] - 2026-11-27 (beta)

The first beta. Highlights:

- Two-way sync between Google Calendar, Outlook and Microsoft 365, and CalDAV calendars (iCloud, Fastmail, Yahoo, AOL,
  Zoho, Nextcloud and others), with published `.ics` links read only.
- A web page with three tabs: Sync, Calendar and Settings.
- Quick add from plain words, with an overlap warning (Book anyway), Google invites after you confirm, and reminders.
- Skip this one: a single occurrence, such as a cancelled class, stops being copied; the source is left alone.
- A forgotten password is reset locally: `calsync reset-password`, or the recovery code. Neither works remotely.
- Tools for AI agents: `calsync mcp`, read only unless you add `--allow-write`.

Known limits (beta): Google and Microsoft each need your own sign-in app; school and work Microsoft accounts are often
blocked, so use a published `.ics` link read only; repeating events are copied as single occurrences; it looks 120 days
ahead; tested on Linux, WSL and Docker, with Windows and macOS lightly tested so far.

The details:

### Added
- Quick add on the Calendar tab: plain words like "breakfast with friends tomorrow 9am for 2 hours" show a one-line
  preview, then the event goes on the calendar you pick and calsync syncs at once, so a booking page reading any synced
  calendar sees the time as busy within seconds. Email addresses in the words become guests who get a normal Google
  invite, only after you tick "Send the invites"; "remind me 1h before" sets a reminder.
- Overlap warning: when a new event sits on top of something busy, the preview says so plainly ("This overlaps
  CSCI-C 455, 12:00-1:15 PM") and the button becomes Book anyway. The agent tools do the same: `calsync_add_event`
  returns needs_confirm until the person says book_anyway or send_invites.
- Skip this one: open an event in the week view and skip a single occurrence, such as a cancelled class. Its copies go
  at once, so the time opens on your other calendars; the source calendar is left alone. Skips are listed with Undo
  and drop off after their day.
- Settings: "Quick add puts events on", to point quick add at the calendar your booking page reads.
- A forgotten page password has two ways back, both only on the computer calsync runs on: the recovery code shown
  once when the password is chosen (a "Forgot password?" link on the sign-in page), and `calsync reset-password`.
  Either one signs everyone out and gives a new recovery code. Settings can make a new code.
- A Calendar tab: a week or month of what calsync sees, one colour per calendar. "Everything" shows your own events
  from every calendar; pick one calendar to see what is on it now, with calsync's copies striped in their source's colour.
- Two-way CalDAV calendars: Apple iCloud, Fastmail, Yahoo, AOL, Zoho, Nextcloud and any other CalDAV server, signed in
  with an app password. Basic and Digest sign-in, server discovery, event calendars only (Reminders lists are skipped).
- `.ics` sources now honour RDATE, and keep calsync's own tag so a published copy is never copied again.
- Windows: the engine no longer needs `fcntl`, reads the time zone from the system, and prints any event title.
- The connect page explains how booking apps such as Calendly and Cal.com work with calsync.
- `calsync add --free` stops a feed's items marking you busy, and `--only TEXT` keeps only items whose UID holds that
  text. Both are for due-date feeds such as school assignments. A due time with no length now shows as 30 minutes.
- `calsync mcp`: tools for AI agents over MCP, on stdin and stdout or over HTTP with a bearer token. Read only unless you
  add `--allow-write`; `--busy-only` hides titles and places. No tool can sign in, purge, remove a calendar, start syncing or force a mass delete.
- A skill for Hermes that installs and sets up calsync with you, connects these tools and uses them, at `docs-site/hermes/SKILL.md`.

### Changed
- The tabs are Sync, Calendar and Settings. Adding a calendar is part of the Sync page.
- A new icon in the LocalHub family: a calendar with the sync arrows on a dark slate tile, in every size the setup
  page, the site and the docs use, all drawn by `tools/build_icons.py`. The old "31" marks are gone.
- The setup page and getcalsync.app are plain white in the LocalHub family: Apple's light system colours, the system
  font, blue as the one accent, soft grey cards, a segmented header, and on the site the wordmark with the tile in it.
  The docs use LocalHub's dark palette.
- The site and docs deploy as Cloudflare Workers with static assets (`wrangler.jsonc`, `wrangler.docs.jsonc`), like
  trylocalhub.com.
- The setup page has the look of getcalsync.app: the calendar mark in a proper header with the current page marked, each
  calendar as a row with its flags as chips, the preview's counts as tiles, light and dark themes, and a layout that fits
  a phone. Still no scripts, no inline styles and no outside files; every form, field and link is unchanged.

### Fixed
- The delete page says "1 copy" instead of "1 copies".
- A calendar read through a published `.ics` link no longer has calsync's old copies copied a second time. A feed such as
  Google's secret address drops the tag, so a copy is now also known by the note it carries.
- The setup page's forms work in a browser again. The page sent `Referrer-Policy: no-referrer`, which makes a browser
  send `Origin: null` with the page's own forms, so each one was refused as coming from another site. It now sends
  `same-origin`. The origin check is unchanged.

### Security
- A CalDAV password follows only the host it was typed for, a host under it, or a built-in provider's own hosts.
  Before, any host sharing the last two parts of the name counted, such as another name on `co.uk`.
- A hostile invite or feed can't hang or stop a run: rules repeating every minute or second are left out, an event
  that can't be read is skipped, and a calendar that's too slow or over 50 MB is reported with its copies left alone.
- A calendar link with a space is refused, so its secret part can't land in an error message.
- Busy and private copies no longer name the calendar they came from.
- The web page drops connections that go quiet for 30 seconds, allows 64 at once, and caps guesses at the current
  password in Settings.
- CI actions are pinned to exact commits.

## Before the beta (2026-11-03, not tagged)

The first working version, built before the repository was public.

### Added
- Two-way sync between Google Calendar and Outlook / Microsoft 365 calendars. Each writable calendar gets one
  tagged copy of every real event from the others; published `.ics` links work as read-only sources.
- Web setup page (`calsync web`, port 8484): first-run password, sign-in guides for Google and Microsoft,
  Preview changes before anything is written, background sync every 2 to 60 minutes, Pause, Purge.
- Busy-only calendars, skip lists, no double invites, no reminders on copies, private events copied as Busy.
- Safety stops: a calendar that fails to load is never deleted from; a run that would remove more than half of a
  calendar's copies stops and waits.
- Command line: `setup`, `auth`, `calendars`, `add`, `remove`, `run`, `purge`, `status`, `new` (quick add).
- Optional Markdown features: quick-add note, agenda note and daily-note Calendar sections, `.ics` export.
- Docker image (non-root, read-only root filesystem) and `compose.yaml` publishing the page on this machine only.

### Security
- The first visit needs a setup code from the logs unless it comes from this machine directly; a proxy, a public
  address, another host name or the Docker image always need it.
- Wrong passwords and setup codes are capped per address and across all addresses.
- Sign out on every device. Strict content policy: the page has no JavaScript and no outside files.

[Unreleased]: https://github.com/jakescalesAI/calsync/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/jakescalesAI/calsync/releases/tag/v0.1.0
