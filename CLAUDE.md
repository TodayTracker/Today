# Today (formerly Life OS) — Project Memory

## What this is
A personal productivity mobile web app consolidating habit tracking, goals,
vision board, and app blocker. Deployed at todaytracker.github.io/Today
(GitHub user TodayTracker, repo Today — renamed in 4.3 from
king83853/LifeOS; the old address is gone, GitHub Pages doesn't redirect).

## Stack (keep this accurate — update when it changes)
- Single-file HTML/JS/CSS app (no build step, no bundler)
- Persistence: browser localStorage (no backend yet)
- Deployment: GitHub Pages, static hosting
- Target: mobile web (primary interaction is touch/swipe, not mouse)

## Working agreement for this file
- Update the "Known gotchas" and "Decisions" sections whenever something is
  learned the hard way — a bug that wasted time, an approach that seemed
  right but broke things, a UI change that cascaded into other breakage.
- Before starting a new feature, re-read this file. Don't re-litigate
  decisions already made below.

## Decisions made (don't redo these debates)
- RELEASES GO THROUGH THE DEVELOPER BETA (asked 2026-10-30: "stack changes
  and release them as one update… every update first gets released on beta
  mode that only devs can try… in dev mode switch between versions… then
  I'll tell you to push it fully"). Don't push app changes one by one: stack
  them in the working copy. VERSION NAMES: everything up to Beta 4.67 was
  "Beta x.y"; 1.0 is the first official version; from then on the CHANGELOG
  key is the plain number ('1.0', '1.1') and the beta build SHOWS it as
  "Beta 1.1" (`verName(v)`, only for the running version). 'Beta 1.0' is
  ALSO the name of the app's very first version in CHANGELOG — never reuse
  a "Beta x" key. FILES: beta.html is a byte-identical copy of the next
  index.html; it knows it's the beta by its address (`IS_BETA` = path ends
  in /beta.html). A head script in index.html (after the CSS) sends a
  device with localStorage 'lifeos-channel'='beta' on to beta.html and
  swallows the rest of the page with document.write('<plaintext>') so the
  released code never starts on the way (tested: later scripts don't run).
  sw.js serves /beta.html network-first (4s timeout → cached beta → shell);
  every other navigation is still the shell. `Channel.go(beta)` sets/clears
  the key and navigates (picking Beta again = loads the newest beta);
  Menu → Developer → Version (Released / Beta, `#dev-channel`). The beta
  keeps its own What's New "seen" ('lifeos-beta-seen', `Channel.seen/
  markSeen`) so settings.lastSeenVersion stays the released app's. Leaving
  developer mode (switch, Reset settings, or the beta starting without it)
  goes back to released. Both share ALL data — a beta migration is
  permanent for the released app too; keep data changes backward-safe.
  SMALL UPDATES ("mini updates… so I know when it has updated", then: "we
  were at 1.2 and wanted to push 1.3: small updates 1.2.1, 1.2.2… until I
  have enough, then 1.3 beta and then 1.3 main"): `BETA_BUILD` next to
  APP_VERSION. While it's > 0 the beta's Version rows (Menu → App, Menu's
  App row — `buildName()`) say <released version>.<BETA_BUILD>, the
  released version being the CHANGELOG entry before APP_VERSION ("Beta
  4.67" → "4.67.2"). BETA_BUILD 0 = the bundle's own beta, "Beta 1.3".
  History and What's New keep the version's own name (verName: "Beta
  1.3" in the beta). The released app shows just APP_VERSION. +1 on every
  small beta push; 0 for the bundle's beta; after the full release, the
  next version starts again at 1 (base = the version just released).
  Before this: Beta 1.0 ×3 (unnumbered), then "Beta 1.0.1" (build 1, the
  first scheme), then 4.67.2.
  FLOW: (1) beta release = bump BETA_BUILD (0 for the bundle's own
  beta), copy index.html → beta.html,
  commit ONLY beta.html (no sw.js bump, so nobody else gets an update),
  push; the developer taps Developer → Version → Beta. (2) Full release (only when
  the user says) = bump CACHE_NAME, commit index.html (+ beta.html still
  identical) + sw.js + CLAUDE.md, push. A beta needs no CACHE_NAME bump;
  the full release always does. Checklists below still apply to both.
  The very first time (the phone had 4.66, without the switch) needed a
  normal release, Beta 4.67 = only the switch, before Beta 1.0 could be
  tried.
  1.0 RELEASED 2026-11-16 (CACHE_NAME v426), straight after the user had
  checked the last small beta (1.0.61) — no separate "Beta 1.0" step: "the
  whole point is that its not beta. Its just 1.0". 1.1 (CACHE_NAME v427)
  went out the same day straight to everyone, only the Export fix above
  ("you can push this straight away"; USER_LOG 'design', so no What's New
  pop-up). The next version (1.2) starts at BETA_BUILD 1 (shown "1.1.1").
  1.1.1 (beta, 2026-11-25): tracker charts follow the goal history ("A").
  1.1.2 (beta, 2026-11-26): the goal line is thin and black.
  1.1.3 (beta, 2026-11-26): no "Goal N" label on the goal line.
  1.1.4 (beta, 2026-11-26): grid lines thinner/darker, goal line dark grey, all one thickness.
  1.1.5 (beta, 2026-11-27): dragging + scrolling fixed (keepStill, top edge zone).
  1.1.6 (beta, 2026-11-30): habit days history (5 → 7 days no longer lowers the past).
  1.1.7 (beta, 2026-12-14): iOS text autosizing off (section titles came out huge once).
  1.1.8 (beta, 2026-12-14): update screen can't loop (hard update once per version, sw.js refreshed).
  1.1.9 (beta, 2026-12-14): turned-off tabs hidden from the tab bar's first frame.
  1.1.10 (beta, 2026-12-14): version history folded to the latest 3, Show full history.
  1.1.11 (beta, 2026-12-14): version history starts at 1.0 (old Beta versions not listed).
  1.1.12 (beta, 2026-12-14): version history folds with a fade + arrow (like the day bar).
  1.1.13 (beta, 2026-12-14): the beta's version history leaves out the unreleased version.
  1.1.14 (beta, 2026-12-14): Statistics' Habits / Deleted lists fold like Overview's categories.
  1.1.15 (beta, 2026-12-19): yearly habits (birthdays) — a date instead of weekdays.
  1.1.16 (beta, 2026-12-19): yearly habits pick a month and a day, no year.
- NAME (4.3): the app is called "Today" on screen (manifest name/short_name,
  <title>, apple-mobile-web-app-title — the home-screen label is fixed when
  an icon is ADDED, so rename before people add it). Internal names keep
  "lifeos" ON PURPOSE: the localStorage key 'lifeos' (changing it = every
  user's data looks gone), 'lifeos-*' side keys, the 'lifeos-cache-v…'
  CACHE_NAME prefix, the export tags LOS1/2/3. Texts that named the app
  were reworded to "this app"/"The app". Moving users to the new address =
  Export in the OLD icon → Add to Home Screen from the new link → Import in
  the NEW icon (each icon has its own storage). The old icon keeps opening
  from its cache after the old address 404s: its update check fails
  quietly (reg.update() rejects → catch → silent) and never reaches
  _hardUpdate, so nothing destructive happens — checked for 4.3.
- `Nav.sd` (Daily tab's selected-day state) is an absolute day OFFSET from
  today (0 = today, negative = past, positive = future) — NOT a weekday
  index 0-6. It used to be a weekday index back when the day strip only
  ever showed the current week (index doubled as both "which pill" and
  "which weekday, for recurring-schedule matching"). ENDLESS STRIP (1.0,
  "scroll as long as someone wants in both directions… loads as it's close
  to being scrolled into visibility… a button to get back to today"):
  `DayStrip` — `.wdays-track` is as wide as lo..hi (DAY_SPAN 3650 days each
  way, `grow()` adds another span when an end comes within BUF; growing the
  left end shifts scrollLeft), pills are absolutely placed at
  (pi-lo)*STEP (52) and only the visible ones ± BUF (30) exist (`draw` on
  scroll, rAF), so adding/removing pills never moves the scroll. buildPanels
  builds ONLY Nav.sd's panel; `DayStrip.pick(pi)` rebuilds it (it used to
  build all 59 days and toggle `.on`). A picked day glides to the middle
  ("if I click on a day that day moves to the middle"; `pick` → `center(pi,
  true)`, from far away it jumps to 20 days off first). BACK TO TODAY = "F3"
  from https://claude.ai/artifact/XQiZwqGsFoCuuLS7MzbVia (the user wanted
  "blurring both ends… an arrow button" and to see options first; a blue
  "Today" chip by the date was built before asking and replaced): both
  ends of `.wdays` fade (mask on the scroller, `--dfl/--dfr` 36px, inside
  `.wdays-wrap`); while today's middle is within 30px of an edge or past
  it, `#day-jump` (a bare 20px chevron in ink on a 30x44 tap area, no
  button; its own press, NOT in SQ_BTNS — their transform rule would
  override its show/hide transform) shows on today's side and that end
  fades to 76px (@property transition) — `syncJump`; tap = `toToday()` =
  pick(0). OPENING a Habits project resets to today (4.67.17, "when I open a
  habit project it should automatically have the current day open"):
  `Nav.go` sets `sd=0` for any Habits project (incl. switching projects
  while on the page); navBack (e.g. from a habit page) doesn't go through
  Nav.go, so the day you were on stays. Before, the picked day survived
  between visits. The user said "f1 or f3", tried both in Beta 1.0 (F1 = the same
  chevron in a 34px round white button with a shadow) and picked F3: "just
  the arrow without a button looks cleaner". The Developer switch used to
  compare them is gone (a stray 'lifeos-dayarrow' key may remain on the
  user's phone; nothing reads it). Tested: 20 years each way, grow at
  both ends, finger taps on pills and the arrow, ticking a past day. Testing
  note: a fresh preview tab opens the Welcome screen over everything — finger
  taps hit it (elementsFromPoint shows .wel); close it first. Before 1.0:
  DAILY_RANGE_BACK/DAILY_RANGE_FWD (28 back since
  4.64 — "go back 4 weeks, rn it's only 1 week" — and 30 forward). Extending the strip split those
  two meanings apart: the offset drives `pDate(pi)` — now literally
  `T + pi days`, nothing more — while a separate `wIdx(dateObj)` call
  gives the real weekday for matching `item.days`. `pDate` used to be
  `T.getDate()-TI+pi` (this week's Monday + pi) from when pi was a
  weekday index; that formula only gives the right date when pi equals
  TI, i.e. it silently only looked correct on the exact day it was
  tested. Shipped this way once, only caught it from a real bug report
  ("today" pill landing on Monday's date on any non-Monday) — verify
  `pDate(0)` against the actual wall-clock date directly next time, not
  just relative differences between two pDate() calls (which stay
  linear-correct either way and don't catch an anchor-point bug at all).
  If you touch this area
  again: recurring items are scheduled by weekday and apply every week —
  don't reintroduce a index-is-both-things assumption.
  There was a SECOND leftover call site of the same bug, found later:
  Today's own habit checkboxes (`renderToday()`, via `ci(it.id,it.text,TI)`)
  were still passing the weekday index `TI` as if it were a day-offset
  into `pDate`/`toggleDailyItemFor`, so ticking a habit in Today wrote the
  checkmark under `pDate(TI)` (today + TI days — some other date) while
  the read path correctly used `pDate(0)` (today) — checkbox looked
  checked until the next re-render, then reverted. Fixed by passing `0`.
  Lesson: when a function's parameter meaning changes (weekday index →
  day offset), grep every call site, not just the ones in the feature you
  were actively changing at the time — this one shipped for a whole
  session before a bug report caught it.

- SEVERAL Habits projects (3.77, "create 2 different habit projects without
  them interfering"): every habit (dailyItems entry) has `pid` = the Habits
  project it belongs to; `DB._migrate` gives old habits `habitsProjectId`.
  Read it through `habitPid(it)` (a missing project falls back to the first
  one, `mainHabitsPid()`), test projects with `isHabitsProject(pid)` (type
  'daily' or the old habitsProjectId), list them with `habitsProjects()`
  (Overview order). There is still ONE Daily page (#p-habits): Nav.go on any
  Habits project sets `Habits.pid` and opens it; `curHabitsPid()` is what it
  shows (title, title-button editor, buildPanels' filter, where new habits
  and tracker links go). Calendar tasks (dailyOnce) belong to no project
  and, since 4.6 ("detach calendar tasks from habit projects, that makes no
  sense"), are NOT on Habits pages at all: not in the day panels, not in
  the Habits "+" (Repeating task / Track a project only), not in a Habits
  card's count on Overview. They're added from Overview's "+" (Category /
  Project / Calendar -> OnceAddSheet) and show only in Today (overdue ones
  roll into today) and Tasks > Calendar. Before 4.6 they showed on every
  Habits page and counted on every Habits card. Today has
  one card per Habits project, titled with its name. `habitsProjectId`
  stays as the FIRST/main one: creating another Habits project no longer
  takes it over (it did — every habit was global, so a second one showed
  the same habits). Since 4.45 EVERY project's edit window has Delete
  ("make sure the delete project button is in every project"), the main
  Habits project too (Edit layout could already delete it): DB.deleteProject
  sets its type to 'daily' before the snapshot (old data can have the main
  one typed 'todo'; from the Trash it must come back as Habits) and hands
  habitsProjectId to the next Habits project if there is one (none left =
  no Habits pages, like a fresh install). SheetEditor.remove goes back
  first when you're on that project's Habits page (`Nav.cur==='habits'`
  and curHabitsPid()). The confirm text is `projDeleteText(pid)`: tasks /
  habits / entries. Habits projects
  can be deleted: their habits go to the Trash one by one (DB.deleteProject);
  "Reset a project" on one trashes only its habits (categories stay). A
  restored habit whose project is gone shows under the first one, and moves
  back if that project is restored. Anything new that lists or counts habits
  must filter by habitPid — don't treat dailyItems as one global list.
  4.48 ("change the habit project that it's in… very simple in the edit
  tab"): the habit window (DailyItemSheet, EDIT only, any habit incl.
  tracker habits) has a Project row (`#daily-item-proj-card`, customSelect
  of habitsProjects(), `showProj(pid)` → `movePid`), shown only with 2+
  Habits projects; Save sets `it.pid`. Nothing else moves: ticks are keyed
  by habit id, the array order is universal, dailyCats are global.
- CATEGORIES ARE OPTIONAL (4.14, "strictly a visual feature… projects
  don't need one; the ones without a category go on top"): a project with
  no category lives in `projectOrder[NO_CAT]` (NO_CAT = '_none'), never in
  `categories`/`categoryOrder`; `p.categoryId` is '_none'. Everything that
  works per category key (addProject, deleteProject, moveProject,
  reorderProjects, restore) just works with it; restoreTrash's ensureCat
  only recreates the '_none' array (never a "Restored" category). Lists
  in Overview order use `projectGroups()` = [NO_CAT, ...categoryOrder]
  (habitsProjects, Menu > Overview > Reset a project). Overview draws them
  first as `.nocat-block` (no title, NOT a `.cat-block`, so a dragged
  category can't be dropped above it);
  `projCard(pid)` builds one card for both. Edit layout lists them first
  under "No category" (`elProjRow`). New project: Category row defaults
  to None (`SheetEditor.catOpts()`), and A.newProject no longer forces a
  category first. Deleting a CATEGORY still sends its projects to the
  Trash (unchanged — not asked). Editing a project still can't change
  its category (the Category row is new-project only). Export keeps the
  '_none' key as is (`_shortIds` doesn't touch it). Spacing: the loose
  grid sits 20px under a visible War Room (`#war-box:not([style*=
  "none"])+#overview-grid>.nocat-block:first-child>.agrid` -2px).
- The Daily project is a real entry in `DB.data.projects` (with its own
  name/icon/color/desc, editable through the normal SheetEditor sheet)
  but it never lives at its own page id — `Nav.go` redirects
  `habitsProjectId` to the static `#p-habits` page, so `#p-<pid>` for
  the Daily project's id is dead markup that's built but never shown.
  Two consequences worth remembering if this area changes again: (1)
  don't check `p.type==='daily'` alone to detect "is this the Daily
  project" — real data can have that project's `type` left as something
  else (e.g. `'todo'`) with only `habitsProjectId` actually pointing at
  it, so check `pid===DB.data.habitsProjectId` too (bit the Overview
  card count for exactly this reason). (2) Any code that updates a
  project's header after an edit by querying `#p-<pid> ...` (SheetEditor
  .save()) silently no-ops for the Daily project — it needs an explicit
  extra branch to update `#habits-dtitle` instead.

- A `dailyItems` entry now has two distinct shapes, both handled through
  the same array/schedule machinery (`days`, category, buildPanels' day
  panels, Today's list) but rendered and "is it done" differently: a
  normal habit has its own `text` and is a boolean check-off
  (`dailyChecks`), rendered via `ci()`/`ciEdit()`; a tracker-linked item
  (`addTrackerDailyItem`) has `trackerPid` instead of `text` and no
  boolean state of its own at all — its day value is whatever
  `trackerDayValue(it, ds)` finds in that project's OWN `trackerEntries`
  (and "done" is `habitDayVal`, below), rendered via `ciTracker()` (a
  number box in the tick zone since 2.92; the bar opens the tracker's
  own project page). Its name/icon
  are read from `DB.data.projects[trackerPid]` live on every render,
  never copied into the dailyItems entry, so renaming the tracker can't
  leave a stale label sitting in Daily.
  Since 2.92 there is ONE answer to "is this habit done on day ds":
  `habitDayVal(it,ds)` (falsy / true / 'skip'). A normal habit is its
  check-off (`dcv`); a tracker habit is done when that day's value
  reaches `it.goal` (optional number on the dailyItems entry, set in the
  habit sheet), or with no goal when anything was logged that day, and
  otherwise can be 'skip' (swipe on Today, stored in dailyChecks like any
  habit; saving a value clears it). EVERY score/streak/bar/count/
  disappear check goes through it — use it for any new one; don't
  re-branch on `it.trackerPid`. That's the history of this area: first
  Overview's count missed trackers (only checked `isDailyChecked`), then
  Statistics excluded trackers entirely ("a logged number isn't a
  check-off") — reversed in 2.92 at the user's request: tracker habits
  now count in Stats, best/worst use `habitName(it)` (a tracker entry has
  no `text`).
  Statistics reset (`DB.resetHabitStats`) covers tracker habits too since
  2.94 (it used to skip them, so their history kept counting): like any
  habit, `created`=today (since 3.74 a reset habit simply isn't shown on
  Daily's earlier days, like a new habit — "gone in the past, showing in the
  present"; before that it showed there dimmed with a lock, and `wasReset`
  flagged it — that flag, LOCK_SVG, the `locked` params of ciEdit/ciTracker
  and `.cali.locked` are gone; a category left empty that day says "No
  habits"), and additionally
  `it.statsFrom`=now, because the tracker's entries are KEPT (they're the
  tracker's own data) and some may be from earlier today. The habit reads
  its day value only through `trackerDayValue(it,ds)` (latest entry that
  day with ts >= statsFrom) — `trackerEntryForDate` is gone — and
  `setTrackerDayValue(pid,ds,val,from)` never edits a pre-reset entry, it
  adds a new one instead. The tracker page's own chart/entries list still
  shows every entry.
  Tracker habit rows (`ciTracker`, Today and Daily) are split rows like
  habits. Since 3.13 the tick zone holds the SAME checkbox as a habit
  (checked = `habitDayVal` done, row `.skipped` when skipped, label struck
  through/dimmed like `paintCheck` — rendered inline, the checkbox has no
  `data-id` so restoreChecks/Today's painter, which read dailyChecks, leave
  it alone; its click is preventDefault()ed so it never toggles), and the
  day's value + unit sits in front of the arrow as `.cali-val` (Settings'
  row-value style, part of the bar). 2.92–3.12 showed the value INSIDE a
  number box (`.trk-box`) instead — replaced by request. A tap on the box
  (a hold, in hold-to-complete mode — the HOLD handler's
  `[data-tracker]` branch) opens `TrackerDaySheet`, which SETS that day's value
  (`DB.setTrackerDayValue`: changes that day's latest entry or adds one
  timestamped on that day) so adjusting through the day doesn't pile up
  entries; future days can't be logged. The bar opens the tracker page.
  A tap/hold on a SKIPPED tracker's box un-skips it (3.32,
  `TrackerDaySheet.press`) like a habit's box does, instead of opening the
  value window (which forced entering a number just to un-skip).
  The old inline trash icon on Daily's tracker rows is gone — delete is in
  the habit sheet now (openEdit shows Delete for trackers too), reached
  by tapping the days line under the tracker page's title (3.90 — it was
  a "Daily habit" card with Days/Goal rows, removed by request: the goal
  shows as the chart's goal line, and the days sit under the title like on
  a habit page; `#hsub-<pid>` in buildProjPages' header, filled/hidden by
  renderTracker). 4.50 put the habit side (days/goal/project/remove) INTO
  the tracker's project window; 4.51 replaced that by request ("2 separate
  tabs… from Overview I get the project edit, from habits the habit edit…
  buttons to change menu… if I have 2 I need 2 different ones"):
  TWO WINDOWS BY CONTEXT. `_trackerLink` (habit id) is set with
  _projFromDaily by every habit row that opens a tracker (ciTracker in
  Today/Habits, Statistics' rows) and cleared by Overview's card;
  `trackerLinkFor(pid)` = that habit or null. The page title calls
  `editProjPage(pid)`: habit context → DailyItemSheet.openEdit(link) (Days,
  Goal, Project, a "Project settings ›" row → `DailyItemSheet.toProject()`,
  red "Remove from habits" — the tracker stays); otherwise SheetEditor
  (name, icon, unit, colour, chart, Delete project) with one "Habit in <Habits
  project> ›" row per habit (`#sheet-links` → `SheetEditor.toLink(id)`).
  Switching closes one sheet and opens the other after SHEET_ANIM_MS
  (unsaved changes in the closed one are dropped). The GOAL is only in the
  habit window now (each habit has its own) — this reverses 3.92's "keep
  both places". renderTracker uses the context habit, else the first one,
  for the chart's goal line, the ring/streak and the days line (hidden when
  opened as the project with 2+ habits).
  PER-HABIT VALUES (4.51, "2 of the same tracker in 2 habit projects… I added
  one input and it ticked off both"): a tracker entry can carry `hid` (the
  habit it was logged for). `trackerDayValue(it,ds)` counts an entry for
  habit `it` when e.hid===it.id, or — no hid (logged before 4.51, or on the
  tracker page opened as the project) — when `it` is the tracker's FIRST
  habit (`trackerFirstHabit`, dailyItems order), so a one-habit tracker
  works as before. `setTrackerDayValue(pid,ds,val,from,hid)` only edits that
  habit's entries and tags new ones; TrackerDaySheet passes it.id;
  TrackerAddSheet ("+") tags with the context habit. The tracker page's
  chart and Entries list still show every entry. Export keeps hid (it's
  mapped with the ids — checked). The GOAL is also editable in the
  project's own edit window (SheetEditor, tap the name; `#sheet-goal-row`,
  shown only for a tracker added as a habit, writes the habit's `goal`) —
  3.92, after 3.90 read "remove the goal widget" as the Days/Goal card and
  the user then missed the goal setting there ("only meant to be removed
  in the project tab, not the project edit tab"). (Superseded in 4.51: the
  goal is only in the habit's window — see TWO WINDOWS BY CONTEXT below.)
  GOAL DIRECTION (4.65, "how do we know he wants to go higher or lower…
  like gaining weight or losing"): a tracker habit's goal is "higher" by
  default (done at or above it); `it.goalLow` = true makes it "lower" (done
  at or below it). ONE check, `goalMet(it,v)` — habitDayVal and nothing
  else compare against the goal; the old bar chart's colours
  (`trackerChart(...,low)`: red on the wrong side) and the notes in the
  value windows (`goalNote`: "Goal: at most 75 kg", German rule
  "höchstens" before the general "Goal:" rule) follow it. The habit window
  shows "Aim for" Higher / Lower (`#daily-item-dir`, customSelect,
  `syncDir`/`setDir`) under Goal only while a goal is typed in; saving
  without a goal drops both. New tracker habits pass it to
  `addTrackerDailyItem(...,low)`. The line chart (TrkZ) only draws the
  goal line, so it needed nothing.
  GOAL HISTORY (4.67.23, "if I put a goal at 10 push-ups, do it for a
  week, then raise it to 12, it shows the whole last week as not done…
  it must not calculate the last ones with the new goal"): a day is judged
  by the goal it had THEN. `it.goals` = [{ds,goal,low}], each the goal
  from day ds on (goal null = no goal = anything logged counts); a day
  before the first entry uses the first. `goalOn(it,ds)` → {goal,low} is
  the ONE read — habitDayVal, goalNote(it,p,ds) (the value windows show
  that day's goal), the old bar chart's colours; `goalMet(g,v)` takes that
  object now. `setHabitGoal(it,goal,low)` is the ONE write (the habit
  window's Save): the first change records the old goal from
  habitCreatedDs(it), the new one from today (pDate(0)); a second change
  the same day replaces today's entry; going back to the old one leaves no
  entry for today. it.goal/it.goalLow stay the CURRENT goal — the released
  app (same data) only reads those, so it keeps working. Goals raised
  BEFORE 4.67.23 have no history: those past days stay judged by the
  current goal (nothing to recover them from). The line chart follows the
  history too since 1.1.1 (see CHARTS NOW › LINES; before, it only knew the
  current goal, so 10s done under goal 10 were red after 10 → 12 while the
  ring said 100% — reported with a phone screenshot). Tested: a week of 10 stays done after
  10 → 12 and → 14 through the real window, today needs 12, notes "Goal:
  10" yesterday / "Goal: 12" today, no-goal → goal keeps the past done,
  Lower direction 80 → 78 keeps 79s done.
  DAYS HISTORY (1.1.6, "i just changed a habit from 5 days a week to 7 and
  my consistency % went down instantly… the change is only now"): the same
  idea for a habit's DAYS. `it.daysHist` = [{ds,days}] (first entry covers
  everything before it); `daysOn(it,ds)` / `dueOn(it,ds,wi)` is the ONE
  "is it due that day" check — habitConsistency, habitStreaks, _sumDays
  (every bar chart), perfectStreaks, trackerChartSource's grey, a Habits
  project's day panels, renderToday and Overview's Habits count all use it
  (grep `.days.indexOf` should find nothing). `setHabitDays(it,days)` is
  the ONE write (the habit window's Save), same rules as setHabitGoal;
  it.days stays the CURRENT days (the released app reads only that).
  Changes made before 1.1.6 have no history (the user's own 5 → 7 change
  that reported this included). Tested: a Mon–Fri habit with a month of
  ticks stays 100% / streak 25 after 5 → 7 through the real window, a past
  Saturday isn't due (bar column scheduled 0), next Saturday is, changing
  twice a day replaces today's entry, going back drops it.
  CURRENT VALUE (1.0, "when avg is turned on, the Overview card shows the
  avg and not the current input"): `trkNow(p,entries)` = the latest entry,
  or with the moving average on the latest 7-entry average (`trkAvgs`,
  rounded to .1) — the Overview card's count line and the line chart's end
  label both read it; use it anywhere else a tracker's "current" value shows.
  A tracker page for a Daily-linked tracker (`renderTracker` +
  `TrackerPage`): entries fold behind one "Entries N ›" row (closed by
  default, state kept per pid while the app runs), then the Consistency
  ring and Longest streak (days: under the title since 3.90). (Its done/not-done habit bar chart
  was removed in 3.89 by request — the tracker's own chart shows the
  values; see "Tracker charts".)

- Habit consistency scores (`habitConsistency`, and the Statistics tab's
  ring/best/worst built on it) count only days ON OR AFTER the habit was
  created, over at most the last 90 days: score = scheduled days
  completed / scheduled days elapsed, today counted only once checked.
  Creation date is `it.created` (new items) or, for older ones, parsed
  from the id (`'di'+Date.now()+random`, see `habitCreatedDs`) — nothing
  needed migrating. It used to divide by a fixed ~90-day target, so a
  habit added yesterday scored ~1% against months it didn't exist. Items
  with target 0 (brand-new, nothing to judge yet) are skipped by
  best/worst. The bar charts skip pre-creation days too. If you add
  another place that counts "scheduled days" for a habit, use
  `habitCreatedDs`.
  3.25 made the Statistics RING count today's scheduled habits before
  they were ticked ("0 / x" right after a statistics reset, rising as you
  tick). 4.57 REVERSED it ("when I wake up I obviously haven't done my
  evening routine, but the score shows less"): every score, the ring too,
  counts today only once a habit is done or skipped, so nothing dips in the
  morning; the `withToday` flag is gone (`habitConsistency(it,span)`).
  Trade-off: right after a reset the ring says "No data yet" until the
  first tick.
  3.54: Settings > Statistics > Time range (`settings.statsRange`: 'all' /
  '3m' / '1m' / '1w' = `STATS_RANGES` 0/90/30/7 days, default '3m' = the old
  fixed 90 days; read via `statsRange()`, which falls back to '3m') sets how
  far back the Statistics RING looks — asked for as a setting "for the pie
  chart", so only `aggHabitConsistency` passes it (`habitConsistency(it,
  span)`); best/worst and a habit's own page keep 90 days. All time
  starts at `habitCreatedDs` (so after a statistics reset, at the reset).
  3.86: Menu > Statistics > Widgets — a switch per Statistics widget
  (`STAT_WIDGETS`: score, chart, best, worst; `settings.statsHidden` lists
  the switched-off ones, default none). Each widget on #p-stats is wrapped
  in `.stat-w[data-w]`; `Stats.applyWidgets()` toggles `.off` and shows
  "All widgets are turned off" when none is left; a hidden widget isn't
  rendered (a hidden chart can't measure itself). The 20px card-after-card
  rule skips a switched-off wrapper (`:not(.off)+*`), so the widget after it
  keeps normal spacing — measured 20 / 44px gaps in every combination.
  3.87: the widgets can be REORDERED by holding one (DragReorder on #p-stats,
  wired once via dataset.dragWired, list mode; `settings.statsOrder`, default
  score/chart/best/worst, read via `Stats.order()`; Menu > Statistics lists
  the switches in that order). Because a picked-up element becomes
  position:fixed (its own formatting context), a widget whose title margin
  collapsed through its wrapper jumped when lifted — so each `.stat-w` is
  now `display:flow-root` with its own margins (0 0 22px, `.after-card`
  -2px for a card-first widget below another, set in applyWidgets), inner
  margins zeroed. Default layout measured pixel-identical to before. Careful:
  that flow-root rule outranks a plain `.stat-w.off{display:none}` — the
  hide rule must be at least as specific (it wasn't, hidden widgets kept
  their space for one build). DragReorder's placeholder now copies the
  item's vertical margins, and in 'list' mode only the finger's up/down
  position decides a swap (the middle-60% check sideways made a hold near a
  row's left edge never swap — Daily habits too).
  4.9: holding a widget on #p-stats NO LONGER moves it (by request —
  "instead add a separate page in settings like we have for overview"):
  the DragReorder on #p-stats, its `.stat-w.dragging` CSS and ZChart's
  DragReorder.active check are gone. Order is changed on Menu > Statistics
  > Edit layout (`#p-statslayout`, `renderStatsLayout`; up/down arrows
  until 4.39, a drag list with handles since 4.40 — `A.orderStatWidgets`). The flow-root `.stat-w` layout
  stays (pixel-identical, harmless). 4.11: the page lists only widgets
  that are turned on ("All widgets are turned off" when none); a move
  swaps with the next VISIBLE widget, hidden ones keep their slot in
  statsOrder.
  3.88: 5th widget "Perfect streak" (`perfect`, last by default): current
  run of days on which EVERY habit scheduled that day, across all Habits
  projects, was done (`perfectStreaks()`; skip = done; a day with nothing
  scheduled — rest day or before any habit existed — neither counts nor
  breaks it; an unfinished today doesn't break it; a tracker habit whose
  tracker project is gone is left out, since it can never be done), with
  "Longest streak: N" under it — the habit page's streak card pattern, but
  the CURRENT streak is the big number here ("the streak" was asked for).
  Adding a widget = markup `.stat-w[data-w]` + STAT_WIDGETS + render branch
  + DEFAULT_SETTINGS.statsOrder; `Stats.order()` appends it for people who
  already reordered.
  Dropdown setters must call `renderSettings()` — customSelect is static
  markup, and without a redraw the row kept showing the old value.
  Bar charts (`ZChart`, shared by Statistics and habit pages — tracker pages
  had one too until 3.89) have
  a slim left axis with ONE number — the tallest bar's value, at its
  height (by request: "don't put all the numbers"); since 4.2 that's the
  tallest bar of either colour.
  4.2 bar look: every column is a GREY bar as tall as the habits scheduled
  in it (`hd-bar-empty` class, has data-i so a tap shows the readout), the
  done part in green (skipped light green) grows up inside it from the
  bottom; a column with no habits (before any existed, or none scheduled)
  is a low 3px grey stripe (no data-i). The dashed "100%" line on top
  (1.84–4.1, `.hd-goal-line`) is gone — the grey bar replaced it. render
  now draws EVERY visible column (i1 = ceil(offset+count), no longer
  clamped to maxIdx), so days older than the first habit get the stripe
  too; scrolling still stops at the oldest data (_maxOff).
  3.72 — the charts zoom and scroll ("like TradingView"), replacing the
  Day/Week/Month buttons (and renderBarChart/habitPeriods/aggHabitPeriods):
  pinch = zoom over a span of time `D` (calendar days); columns are days up
  to ZC_DAY_MAX (45) on screen, then weeks up to ZC_WEEK_MAX (26), then
  months (≤60); min 7 columns, default 14 days; zoom-out capped a little past
  the data (always ≥ a year since 4.26). Sideways drag = scroll back in time, with a
  fling, settling on whole columns; clamped at today and the oldest data.
  The right edge stays put in time while zooming. A small grey label (Days/
  Weeks/Months) sits where the buttons were; a tap still shows the readout
  (`barReadout` uses the period's `title`). `chartSource(item|null)` gives
  one cached period at a time (`period(gran,idx)`, idx back from now);
  day columns are CALENDAR days everywhere since 4.67.24 ("when a habit is
  only once a week it only shows those days… it should show all days and
  just put a green or grey bar where I need to do the habit"): a day the
  habit isn't due has nothing scheduled and draws as the 3px stripe (a tap
  on it does nothing); `dayLen` is 1 and schedDay is gone. Before, one
  habit's day columns were its scheduled days only (dayLen = 7/k), so a
  once-a-week habit looked like a daily one. `.zchart` has
  touch-action:pan-y (vertical drags scroll the page; horizontal and pinch
  are the chart's), iOS `gesturestart` is prevented (no page zoom), and the
  swipe-back ignores touches that start on a chart. `zChart(hostId,...)`
  keeps one ZChart per host element (`host._zc`), so Statistics' persistent
  host isn't wired again on every visit (the Overview duplicate-listener
  lesson); every visit resets the view to the last 14 days. Hidden features
  has a tip for it.
  4.26 ("pinching never changes the duration of one bar… taking way too
  long, not smooth, can't get monthly bars"): (1) render() replaces the
  whole svg every frame, and a touch keeps targeting the element it STARTED
  on — on iOS, once that rect/svg is gone the rest of the gesture goes to
  the removed node and never bubbles to the host's listeners (MDN: attach
  listeners to the target, or keep it in the document). Each pinch zoomed
  about one frame, then nothing; touchend never arrived either, so mode
  stayed 3. Fix: `.zchart svg{pointer-events:none}` → the host is always
  the target; a tap finds its bar by x (`_step`, `_padL`, offset) instead
  of `rect[data-i]`. Synthetic events dispatched on the host (how 3.72 was
  tested) can't show this — dispatch on `document.elementFromPoint(x,y)`
  like a real finger. Anything that redraws its own content under a finger
  needs the same. (2) Dmax was "a little past the data, at least 12 weeks":
  with little history, months (D > 182) were unreachable; now at least
  `ZC_OUT_MIN` 366 days (12 monthly bars, empty ones as stripes). (3) pinch
  = span x (finger distance ratio)^`ZC_PINCH` 1.5 (was 1:1), so one pinch
  goes days → weeks → months. Measured in the preview with finger-targeted
  touches: one pinch 14d → 366d (Months), back in to 7d, drag + fling fine.

- Swipe-right-to-skip on Today (`Skip`, `swipeWrap`; rows are wrapped in
  `.sw` with the amber action behind `.sw-row`). Two different data
  shapes on purpose: a skipped TASK gets `t.skip = 'YYYY-MM-DD'` and is
  just filtered out of Today for that one day (nothing to clean up — it
  returns by itself tomorrow, sorted first within its priority — unless
  Settings > Today > "Reset skipped tasks every new day"
  (`settings.skipResetDaily`, 3.43, default on) is off: then any `t.skip`
  keeps it out of Today until "Reset skipped tasks" clears it); with
  "Refill automatically" on Today re-renders so the next task fills in,
  off it just removes the row (same as completing one). A skipped HABIT
  day is stored in `dailyChecks[ds][id]` as the string `'skip'` instead of
  `true` — deliberately truthy, so every existing "is it done" check
  (score, streak, remaining count, disappear-when-checked) counts it as
  done with zero changes; read it with `dcv(ds,id)==='skip'` where the
  difference matters (light-green bars in the charts (`ZChart`), `paintCheck`, the
  "· N skipped" captions). A skipped habit ROW shows it only through its tick box
  (skip style) and a dimmed name — the " · skipped" text after the name
  (`.cali.skipped label::after`) was removed in 3.26 as redundant. Since 3.35 a
  skipped row looks like a done one (name struck through at .35 opacity —
  `paintCheck` and `ciTracker`) EXCEPT its box, which keeps the skip look:
  light `--go-skip` green with the arrow ("icon" to the user means the
  box's color too — 3.35 briefly made it the done green). Charts/ring still use
  the light skip green to tell them apart. Any new code that reads dailyChecks should use
  `dcv`/`paintCheck` rather than assuming a boolean, and any wrapper
  around Today rows means `.remove()` calls must remove the `.sw`, not
  just the inner row (see `A.doneLockedIn`).
  3.81 ("skip habits inside the projects… from the past in case I was
  sick"): a Habits project's day panels (buildPanels) wrap every habit row
  in `swipeWrap('h',row,true)` — `always`, so Menu > Today > Skip habits
  (Today's switch) doesn't turn it off there. `Skip.go` skips the ROW's own
  day (`data-day` on the tracker `.cali` or the habit's checkbox → pDate),
  so any shown day works, past or future; then rebuilds the panels
  (buildPanels + restoreChecks) and Today. Un-skipping is the same as
  before: tap the box. Because rows are wrapped there now, Daily's
  DragReorder picks up `.sw.h` (itemSel), not `.cali` — DragReorder swaps
  DIRECT children of the container, so whatever wraps a row is what must
  move. No conflict with the edge swipe-back: it starts at x<=35, which is
  inside the tick zone, where a skip swipe never starts.
  4.23 ("the same animation as skipped tasks"): on Today with "Habits
  disappear when checked off" on, a skipped habit leaves through the same
  `slideOut(w,done)` as a skipped task (slide right .2s, then max-height
  fold .18s, then remove + `_dropEmptyCard` for an emptied card/title)
  instead of springing back and vanishing on renderToday. When it stays
  visible (that switch off, or a Habits project's panels) it still springs
  back — the row remains, shown as skipped.

- Today's ORDER (4.11, "an edit tab to edit the order of today: tasks,
  calendar, habits"): #p-today holds three `.today-sec[data-s]` blocks —
  tasks (the Tasks title + #today-priorities), calendar (`#today-cal`, own
  container since 4.11; it used to be the top of #today-daily) and habits
  (`#today-daily`, one card per Habits project, kept together as ONE
  section). `applyTodayOrder()` (end of renderToday, and on a move) puts
  them in `todayOrder()` order (settings.todayOrder, default tasks/
  calendar/habits) before #today-none, only touching the DOM when it
  differs. Menu > Today > Edit layout (`#p-todaylayout`,
  `renderTodayLayout`) — since 4.40 a drag list with handles,
  `orderCard(list)` + `wireOrderCard(card,A.orderTodaySections)`, shared
  with Statistics' Edit layout (it had up/down arrows before). When
  a ticked habit (vanish mode) or calendar task leaves Today,
  `_dropEmptyCard(sec)` removes an emptied card WITH its title and re-runs
  syncTodaySections (before, the title stayed, and the last habit left a
  "Nothing scheduled for today." line). Anything new that reads Today's
  calendar rows must look in #today-cal.
  4.47 ("I don't want habits as one standing for all habit projects… a bar
  I can move around for each habit project"): `#today-daily` is GONE. Each
  Habits project's card is its own section, `.today-sec.today-hab[data-s=
  "h:<pid>"]`, created by renderToday (old ones removed first) before
  #today-none; habits with no Habits project at all get 'h:none' (placed
  last). Keys in settings.todayOrder: 'tasks', 'calendar', 'h:<pid>'. The
  legacy 'habits' key (still the DEFAULT_SETTINGS value, and every order
  saved before 4.47) expands to all Habits projects at that spot, in
  Overview order; a Habits project not in the order yet goes right after
  the last 'h:' key (`todayOrder()`). Edit layout rows: `todaySecName(k)`
  (the project's name). Anything that reads Today's habit rows uses
  `#p-today .today-hab`. Measured: 22px between every section, as before.
- FILES ON TASKS (4.67.28, "add docs to tasks", "dont forget we need a
  button to attach docs and a space where they are visible"): the files live
  in IndexedDB (`FileStore`: db 'lifeos-files', store 'files', {id, name,
  type, size, data: ArrayBuffer, added}; localStorage only holds ~5 MB). A
  task keeps `files: [{id,name,type,size}]`; DB.completeTask / restoreTask /
  resetProject carry it (done tasks keep their files). Ids 'f'+time+random —
  `fileIdsIn(json)` finds them by that shape (keep it unique). Task window:
  a Files card under the notes (`#task-sheet-files`: a row per file —
  picture or its ending ("PDF"), name, size, `.sh-x` → Alert → Trash type
  'file' {pid,key,file} — then a blue "Attach a file" row → hidden
  `#task-file` multiple input). Files are stored at once; on an existing
  task its `files` saves at once too, on a NEW task they're `pending` until
  Save and deleted on close without Save. TaskSheet.loadFiles reads the open
  task's files into memory (`cache`) so a tap opens one INSIDE the tap: a
  picture full screen (`FileView`, #file-view, tap closes; since 1.0.50 also
  a white back arrow `.fv-back` exactly where a page's back arrow sits —
  "a back arrow when opening a attached pic"), anything else
  navigator.share({files}) (iPhone share sheet: open in another app, save),
  else a download. Max 50 MB a file (FILE_MAX). Trash: a "Files" kind;
  restore puts it back on its task ("Restore the task first." if gone);
  Delete forever / Delete all forever → `FileStore.dropUnused()` deletes
  every stored file no data mentions (never runs while DB.readOnly; nothing
  else deletes files). Backup: with files it's `backup:2` + `files:[{id,
  name,type,size,data:base64}]`; reading files is async and the share sheet
  needs a tap, so since 1.1 they're read IN ADVANCE when Menu → Data opens
  (`Backup.prepare` from _renderPage, `_files` cache) and Export saves at
  once without mentioning them ("the fact that it mentions it
  specifically" — 1.0 showed "Backup ready — N files are in it too." with
  Save); only when Export is tapped before that's done: a plain "Backup
  ready" with Save; Import clears the stored files and writes the
  backup's before the restart (a backup 1 file leaves none). A paperclip on
  task rows that have files was offered and DECLINED (2026-11-16, "nah keep
  it the way it is") — don't offer it again.
  ON PROJECTS TOO (1.0, "i want to be able to attach docs to projects as
  well"): `p.files` like a task's, in the project window (SheetEditor) as
  `#proj-sheet-files` — first right under the description (like the task
  window), moved in 1.0.46 to the LAST card, right above Delete project
  ("attach a file button in projects i want it right above delete
  project"), once the files showed on the page; every project type. The card is ONE shared piece now,
  `FileCard(name,cardId,inputId,hooks)` → `TaskFiles` / `ProjFiles` (the
  global name is in the rows' onclick); hooks owner/get/set/trash. `start`
  on open, `end(keep)` on Save (true) / close (false: pending files of an
  unsaved new task/project are deleted); a `tok` drops reads/adds that
  finish after the window moved on (an add for a saved owner still lands
  on it). A removed project file is Trash 'file' with NO key → restore puts
  it back on the project ("Restore the project first." if gone). Deleting
  the project keeps them in its Trash snapshot; backup and dropUnused see
  them through the data's JSON. ON THE PAGE TOO (1.0, "i like that docs get
  shown on the projects page itself"): `PageFiles` — one chip per file
  (`.ph-file`: fileThumb + name, ellipsis at 180px) in `.ph-files` under the
  description (projHeadHTML), wrapping instead of a sideways scroll (that
  would fight the swipe back from the left edge); the Habits page shows the
  current Habits project's in `#habits-files` under its title (renderHabits
  → PageFiles.habits). refreshProjHead → PageFiles.load reads their data
  into `cache` (kept while the app runs) so a tap opens one inside the tap
  — `fileOpen(f,c)` is the one "open a file" for window rows and chips.
  ProjFiles' set() redraws the page header at once. Adding/removing is only
  in the window (not asked on the page).
- TASK WINDOW NAME + NOTES (4.67.34, "the 2 text inputs in a task tab i want
  those the same than the 2 text input windows in a project edit tab"): the
  task window's hero is `.sh-hero.center` like the project window's — name
  24/700 centred, notes 15/500 centred right under it (4px), starting one
  line tall (the 120px min-height is gone) and growing as you type (unlike a
  project description, no 5-line cap); 18px from the hero to the Files card
  (its own 20px margin is gone), as from a description to the first card.
- PRIORITY COLOURS (1.0.61, picked on https://claude.ai/artifact/FjCjTYiZ63kR7TnbmGJ37q
  — "I dont like the yellow", then "it has to be yellow just give a
  different ones", "could be a complet differnet color palet" → "y4"):
  Medium (`.bp`) is "soft lemon" #fefce8 / #a16207, dark #2f2a0c / #facc15
  (was #fef9c3 / #854d0e, dark #422006 / #fcd34d) — in all four rule sets
  (plain, dark media, data-theme dark/light). War Room / High / Low
  unchanged. The page also has other yellows, whole palettes (S1–S6) and
  non-yellow ideas; keep it.
- TASK WINDOW = "P", LIKE A PROJECT'S WINDOW (1.0.59, picked on the
  priority page https://claude.ai/artifact/ECSy2yZvgPVnJVeCYtbYzc — the
  user's own idea: "a full bar above files attach for the prio and a icon
  same size as project at the top… The icon could be the one we use for
  tasks in the menu bar", then "make the icon a bit smaller so its visually
  not the same as a project", "okey i like p"; 1.0.57 had put it straight
  into the app and 1.0.58 took it out — "I always want to see it visual in
  the window you just opened": new designs go on the options page FIRST).
  The hero starts with `#task-sheet-ico` (`.sh-ico.ts-ico`, 50px r13 since
  1.0.60 — "keep the icon itself same size but the widget around just a
  touch more smaller"; was 56 — a project's is 76 — tintStyle of the task's PROJECT colour,
  the Tasks tab's outline icon via Welcome._tab('lockedin') at 30px), then
  the centred name + notes; a Menu card `#task-sheet-pri-card` with ONE row
  `.ts-pri-row` "Priority" + the badge (`#task-sheet-pri`, sideways arrow
  turning down while the DSel dropdown is open) — a dropdown row, so it's
  out of PRESS_ROWS (no grey); hidden for List projects; then the Files
  card. F's badge in the top bar is gone (`.sh-bar .ts-pri` CSS too).
  (History) TASK WINDOW PRIORITY F = (4.67.28, picked on
  https://claude.ai/artifact/ECSy2yZvgPVnJVeCYtbYzc — "i like F the most";
  keep the page): no Priority row any more; the task's badge (`.ts-pri bdg
  <pri>` + a small down arrow) sits top left in `.sh-bar` across from Save;
  a tap opens the app's usual dropdown (DSel.menu, the four names, a tick on
  the current one); the badge's arrow points sideways and turns down while
  the dropdown is open (4.67.30, "the arrow should be sideways and then
  rotate down"; DSel puts `.open` on the button) — 4.67.28 had the four badges in their own panel; 4.67.29
  "just do a normal drop down with the same style than all the others".
  Hidden for List projects. (`Pop`, the small panel that closes like DSel,
  is now only TodayCal's.)
  B on that page (the four badges in a row, the picked one coloured with a
  tick) and E (the badge in a Priority row, each tap goes to the next
  priority) are runners-up the user also liked — "keep that", "E is also
  nice": offer them again if the priority picker comes up.
- TODAY'S DATE + CALENDAR (4.67.26, the user's own idea, mocked on
  https://claude.ai/artifact/2rYagzY6pbNgNZhjTGZRhN — "the date top right
  (like it was before)… click it and it opens an overlay window with a mini
  calendar where u can see scheduled tasks with a color indicator as well as
  temporary habits… click on any day you want"; picked "the c2 calendar
  itself… the window of c1… take c2 for the name"): the two arrows by
  Today's title are GONE (TodayDay.step too); top right is `.tday-date`
  (`#today-date-t` = chDM of the day shown, written by todayHead) with an
  icon LEFT of it — "I1 left on the date grey" (4.67.27), C2's calendar
  outline; both BLACK (ink) since 4.67.31 ("make the date and calendar icon
  black since its like the other buttons on homepages"), picked on
  https://claude.ai/artifact/BEQpscM2Rn62hzLjGfLMrT (I1–I8, left/right/all
  on the left, grey/black/blue; keep the page). A tap opens `TodayCal`: a dropdown under the date,
  right-aligned (`.tcal`, 316px, z 600, the DSel card; closes like DSel: a
  tap outside does nothing else, a scroll, a resize). Month header with a
  blue "Today" (when away from today or its month) and ‹ ›; weekday letters
  from DN (German via DE); Monday first; Calendar tasks = blue dots (two for
  2+, `dailyOnce` by date); temporary habits (dailyItems with `until`,
  from habitCreatedDs) shade their days in their Habits project's colour
  (COLORS[p.color] + 2e alpha, 40 in dark; at most two per day, the second
  slightly smaller); legend under the month for what's in it; today = 1px
  ink outline, the day shown = the day bar's blue. A day = TodayDay.go(off).
  Swipe sideways between months (4.67.31, "add swiping to the calendar so i
  can swipe between months"): the days follow the finger, past 50px the
  next/previous month slides in (`.in-next/.in-prev`, also on the ‹ ›
  arrows), else they glide back; `.tcal{touch-action:none;overflow:hidden}`
  — the overflow since 4.67.32 ("it moves outside of the window, it
  shouldn't"): the moving days are cut at the window's rounded edge; a click within
  400ms of a swipe is ignored (no day picked by the swipe's end).
  The tap OUTSIDE that closes it (Pop, and every DSel dropdown) stops at the
  document's capture listener (`e.stopPropagation()` in outsideStart): before
  4.67.31 it still reached the row under it — "the getting dark animation is
  still playing if i click on a habit" (the press grey, a hold too) — although
  its click was already swallowed.
- TODAY SHOWS OTHER DAYS (1.0, after the compact day picker page
  https://claude.ai/artifact/7dLiCBpr72xYq6EqWUoAx8: "for the Today tab
  changing the name to Today and then Tomorrow and then the date… the date
  is in the title and there's only arrows or smt like that"): `TodayDay.off`
  (day offset, like Nav.sd). The title `#today-title` = `todayName(off)`:
  Today / Tomorrow / Yesterday / the date (dLoc); `todayHead()` writes it
  everywhere the old date label `#tlbl` was written (start, new day,
  language, day start hour) — #tlbl is gone. Two bare chevrons `.tday-b`
  (36px, SQ press, in TAPPABLE) step a day; a tap on the title → today; the
  Today tab (TabBar.go) always resets to today. renderToday on another day:
  that weekday's habits (`wIdx`, not TI) for that day (ci/ciTracker get the
  offset, so ticks, skips, hold and tracker values go to that day — future
  values still can't be logged), that day's Calendar items only (today:
  due + overdue), NO tasks (not tied to a day; todayTopTasks isn't called,
  so todaySet isn't touched), "Nothing on this day." when empty. No limit
  either way. Tested: tomorrow (its Calendar item, a habit not due then
  hidden), yesterday (ticking saved under yesterday), title tap, tab reset,
  German "Morgen"/"Gestern"/"Mo., 2. Nov.", header still 40px.
- Today's section headers (🎯 Tasks / 📆 Habits) are hidden when their
  section is empty (`syncTodaySections`), with one "Nothing to do today."
  line if both are. "Category with no tasks" in the user's wording meant
  THESE sections on Today, not the Daily page's per-weekday categories —
  I misread it once and changed Daily instead (reverted); when a request
  names a page ("in daily" was mistranscribed voice input), confirm which
  screen from the words around it before editing. Also: a swipe-skip must
  be saved (`DB.skipTask`) at the START of the gesture, not after the
  slide animation — leaving Today mid-animation re-rendered from
  unsaved data and the task "reappeared".

- "Refill automatically" OFF on Today means the day gets N task slots
  (`DB.data.todaySet = {ds,n,keys}`), filled once; a task that's completed
  or skipped keeps its slot used, so nothing replaces it — not even after
  leaving Today and coming back (renderToday re-runs on every visit and
  used to re-pick the top N each time, which looked like "the skipped/done
  task came back" — it was a NEW task filling the gap; it took a
  screenshot from the user's phone and their plain-words description to
  see that, after I'd chased a persistence bug that didn't exist). Refill
  ON clears the set and always shows the top N. The set resets on a new
  day or when the Tasks-shown count changes. With Refill ON (3.44), a done or
  skipped task is swapped IN PLACE (`todayRefillSwap`): its row shrinks
  while the next task's row (always at the bottom — priority order) grows,
  same duration, so the card keeps its height and nothing below it moves;
  then `renderToday` normalizes. It used to collapse first and then push
  back down ("everything below moves up and then down again"). Task picking
  and row markup live in `todayTopTasks()` / `todayTaskRow()`. When a "reappears" report
  can't be reproduced, first ask what the reappearing thing actually IS
  (same item vs a different one) before instrumenting anything.

- Keep failed-attempt history in this file, not in code comments: the
  sheet scroll-lock / overlay code had accumulated paragraphs about
  approaches that no longer existed (and a stale "safety reset" comment
  for code that was gone). Comments in index.html should describe what
  the code does now and why; the story of how we got there belongs here.
  When a fix is superseded, delete the old code AND its comment in the
  same change, and don't leave "Temporary:" entries in CHANGELOG (keep the
  version entry, reword it — WhatsNew's queue looks versions up by name).

- Trash (Settings > Trash, page id `p-archive`, `renderArchive`/`Trash`):
  nothing is deleted outright anymore. Every delete path snapshots into
  `DB.data.trash` (`{id,type,label,sub,at,data}`, types: habit, project,
  entry — a deleted category is NOT an entry: its projects/habits are
  trashed one by one, each carrying a snapshot of the category so
  restoring recreates it; old category/habitcat entries are split on load) and `DB.restoreTrash(id)` puts it back
  (recreating a missing parent category from the snapshot; an entry needs
  its project to exist, else it returns a message).
  A project can also be deleted from its own edit window (3.30:
  `SheetEditor.remove`, a red "Delete project" row shown when editing any
  existing project — since 4.45 the main Habits one too) — same `DB.deleteProject`
  as Edit layout. The confirm (a centred Alert since 3.67) opens after the
  edit sheet has closed; if you're on that project's page, it navigates
  back first and rebuilds the pages after the slide. Completed tasks are
  still `DB.data.archived` and are the first tab (labelled Tasks). A NEW delete path must
  push to trash too (use `DB._trash`, and `_takeProject`/`_putProject`
  for projects) — grep `filter(` on dailyItems/dailyCats/projects when
  adding one. Settings > Overview > "Reset a project" (`DB.resetProject`) empties one
  project into the Trash: To-do/List tasks become `archived` entries with
  `removed:true` (no `dateISO`, so they don't count as completed in the
  stats), tracker entries become `entry` trash items, Daily's habits become
  `habit` items and its categories are removed. Ticking a one-time task (`dailyOnce`) archives it
  (`section:'One-time', once:true, due`) into Trash > Tasks (2.58); `restoreTask` puts a
  `once` entry back on the calendar with its old date.
  4.42 REDESIGN ("redesign the trash, it's still from the old design"):
  `#p-archive` is a `.sp` page (no subtitle since 4.59 — "we don't need
  that text"); the kind shown (Tasks / Lists / Habits /
  Projects / Entries, NO counts) is picked from a header button at the top
  right — Tasks' view button and dropdown (`Trash.openKindMenu`, DSel.menu,
  4.58 "the selection in trash the same as in tasks"; 4.42–4.57 had a
  full-width segmented control `.seg-row`/`.seg-btn`, its CSS is gone),
  with the current kind as the `.sl` section title above the card ("like
  War Room in Tasks", 4.59; 4.58 had it as a grey label right of the
  title);
  rows in ONE `.opt-group`, newest first (by the day done/deleted,
  done tasks without `dateISO` last) — 4.42–4.58 grouped them by day under
  date titles (`trashDay`: Today / Yesterday / date / "Earlier"), removed
  in 4.59 ("not needed"),
  `.opt-row.trash-row`, ONE line, 48px like task/habit rows (4.63, "the
  same height like the tasks and habits… the project they belong to like
  in Tasks… for projects the icon of the kind"): the name, then on the
  right the project as a `.bdg` in its colour like Tasks' rows (tasks/lists
  by `pid`, else by name; habits by the habit's `pid`; entries by the
  tracker's pid; a project that's gone = grey badge with the stored name;
  Calendar tasks = grey "Calendar"); a deleted project = its own tile on the
  left (`.trash-ico`, tintStyle(col,true) + emoji/photo from the snapshot)
  and `TYPE_ICONS[type]` grey on the right (`.trash-type`). The "⋯", the
  second line (`.trash-sub`) and "N tasks" are gone (that count read
  `t.data.tasks`, which never existed — it's `t.data.snap.tasks`). Since
  4.63 `DB.completeTask` stores the task's `pid` on the archived entry and
  `restoreTask` uses it first (before, a renamed project made a done task
  unrestorable: it looked the project up by name only). A row tap opens `Trash.menu` = a DSel
  dropdown (Restore / Delete forever — DSel options can carry `cls`, here
  'danger' = red); Delete forever still confirms. A trash row does NOT
  grey (4.58, `:not(.trash-row)` in PRESS_ROWS): "a bar that opens a drop
  down instead of a window shouldn't go grey, like the language selector". The red "Empty trash"
  header button became a red `.btn-row.danger` "Delete all forever" card
  at the bottom (empties the kind shown, Alert button "Delete all"). The
  old `.archbox/.archi*/.trash-act/.trash-x/.hh-txt` CSS is gone.
  3.98: `DB.completeTask` (ticking a task off) now stores the task's `pri`
  and `desc` on the archived entry — it only kept key/text/section, and
  `restoreTask` falls back to `pri||'bs'`, so every restored task came back
  as High (a War Room task lost War Room) without its notes. resetProject
  already stored both. Entries archived before 3.98 have no pri and still
  restore as High — nothing to recover them from.

- Language (Settings > Language, `I18N` in index.html): English is the
  source text in markup and JS; German is a DOM translation layer — `DE`
  maps exact English strings to German, `RULES` (regex) handles strings
  with numbers, a TreeWalker + MutationObserver translate text nodes and
  placeholder/title attributes (original kept on the node so switching
  back restores it). So: NEW UI TEXT needs an entry in `I18N`'s `DE`
  (or a rule if it has a number/name in it) or it stays English in
  German mode; `Alert` runs its text through `t()` itself (it splits the
  TRANSLATED text into title/message, so pass English); other strings that
  never reach the DOM must go through `t()`; CSS `content:` strings need an `html[lang="de"]`
  override. Text built as one string from a label + user content
  ("Tracking: "+name) needs a rule, not a DE entry. A DE key that is an
  ordinary word can also translate a user's own item with that exact
  name — acceptable, but avoid adding very generic keys. What's new notes
  stay English. DATES (4.31, "English mode shows German"): every
  toLocaleDateString/TimeString uses `dLoc()` — 'de-CH' in German (the
  old look, "Mi., 7. Okt."), 'en-GB' in English ("Wed 7 Oct"); chart day
  labels `_dm` are "4.10." / "4/10". (The Trash showed dates until 4.59;
  it shows none now.)
  Dates are formatted when drawn, so `A.setLanguage` redraws
  (_refreshAll, pills, Daily/Today date labels, Stats, Tasks). Never write
  'de-CH' directly again. WEEKDAY LETTERS: `DN` is English (Mo Tu We Th Fr
  Sa Su) — German comes from DE keys Tu/We/Th/Su and a RULE for comma
  lists ("Mo, We, Fr" → "Mo, Mi, Fr", daysLabel). Before 4.31 DN was
  German in both languages.
  4.31 wording pass (asked: "any other terms or language that don't make
  sense"): Habits card count says habits; the ring says "done" (it counts
  habit days); General's tab switches section is "Tab bar" (was "Menu" →
  Menu > General > Menu); "Hold to complete"; Reset all statistics' text
  matches what it does; no "Daily" left in visible text (Guide, the
  tracker window = "Add a tracker", its no-tracker message); visible
  paths use → (Menu → Data). Code names unchanged. To find gaps, switch to German and walk every page/sheet
  listing text nodes that lack `__en`.

- NAMING (3.57): the Settings tab/page is called "Menu" on screen (tab
  label, page title, "Open app on" option, Guide tips and data notices say
  "Menu → Today" / "Menu > Data"; German "Menü"). Code names are unchanged —
  page `p-settings`, tab id 'settings', `renderSettings`, SETTINGS_SUBPAGES,
  `DB.data.settings` — and these notes still say "Settings > X" for its
  pages. New user-facing text must say Menu. "Reset settings" keeps its
  name (it resets settings). Overlap to know about: General has its own
  "Menu" section (which tabs show in the tab bar) — so Menu > General > Menu.
- Habit categories are hidden "for now" (3.76): Daily's day panels and
  Today show all habits in ONE card titled with the Habits project's name
  (`habitsTitle(pid)`), in the universal dailyItems order; the + menu has no
  "Manage categories" (DailyCatSheet and its markup were deleted — see git
  history before 3.76 to bring it back), adding a habit / tracking a project
  has no category step, the habit page subtitle is just the days. The data
  stays: dailyCats and each habit's catId are kept, and new habits go into
  the first category (`DB.habitCatId()`, which creates one named after the
  project if there's none) because Trash restores rely on a habit's
  category. Renaming the Habits project redraws the cards (SheetEditor.save).
- Sound and Notifications live in Menu > General (3.63; a separate Menu
  card in 3.61 and their own pages in 3.62 were both dropped by request):
  "Sounds" (3.65; was "Tick-off sound") is a switch in the Hold-to-complete card
  (the card has the section title "Completing tasks" since 1.0 — "smt in
  the direction of ticking off tasks or completing tasks", then "completing
  tasks sounds higher quality" over "Ticking off"; German "Aufgaben
  erledigen")
  (`settings.sound`, default on; off makes `playClick()` — the click when a
  hold completes something, the app's only sound — return early), and a
  "Notifications" section at the bottom is a card saying "Coming soon"
  (`.cal-none.soon-row`, static, not tappable; since 4.67.10 BELOW Developer
  — "it makes sense to move it to the bottom" — and a 46px row with its
  text centred: it was 41px, text 12 from the top and 14 from the bottom). Notifications would need a push
  server (web apps can't schedule local notifications on iOS); not built.
- Settings is a LIST of widgets that each open their own full page (no
  sheets): App (version, "Update automatically" switch = `settings.autoUpdate`,
  manual "Check for updates", version history), Appearance (theme), General
  (Open app on + Menu), then Today / Overview / Statistics / Data, plus
  Hold-to-complete / Language / Trash on the main list. Sub-pages are plain
  `.page.sp` elements listed in `SETTINGS_SUBPAGES` (back returns to
  Settings, the Settings tab stays lit; Menu's back goes to General);
  `renderSettings()` fills all their containers, so a new setting only needs
  its markup in the right container. Menu > Tasks (`#settings-tasks`, was
  an empty page until 4.8) has "Open on" (`settings.tasksView`: tasks /
  list / calendar, default tasks, read via `LockedIn.startView()`):
  `LockedIn.view` is set from it at launch, on Reset settings and when it
  changes; the header view button still switches for the rest of the
  session. Grey icon squares are ONE grey,
  #6b7280 (4.7, "tasks in settings should have the same grey as the
  others": Tasks was #8e8e93, Data/Trash #71717a, General/System #6b7280).
  Sub-pages have NO icons on their rows (only the main list does) — except Appearance, whose Light/Dark/System rows keep theirs by request, and the Guide list (Hidden features = white-filled masquerade mask, eyes cut out, centered on 12/12, on #6366f1, the Dark theme icon's violet, 3.52 — was purple sparkles in 3.51; give new Guide rows an icon too). The `.sp` class carries the slim
  no-outline settings styling (it used to be `#p-settings`). The old Version
  history / Menu bottom sheets were removed.
  Guide (3.43): the very top of Settings is its own one-row card, "Guide"
  (`#settings-guide`, orange book icon — asked for with "a fitting emoji",
  done as an icon like the other rows), opening `#p-guide`. Since 3.50
  `#p-guide` is a list of rows like Settings (with icons since 3.51), each
  opening its own page of tips. GUIDE REWORK = "M2" (1.0, picked on
  https://claude.ai/artifact/RNNus2NjGxkoTXsH8vLJnv — "work over the guide
  fully… i like the 2 icons and the inhalt but the layout and text… a third
  icon which is just a full guide to each of the 5 pages"; G1–G4, then the
  mixes M1–M3 after "a mix between g2,3,4"; "m2 looks good but the guide
  page looks horrible. i liked the way it was layout was same to the
  settings page"; "put the correct colors"; keep the page): `#p-guide`
  is (1.0.52) a `.sl` "The basics" (German "Die Grundlagen"; 1.0.51 named
  it from App tour / The basics / How it works / The tabs — "basics sound
  good") over a Menu card `#guide-tabs-list` with the tabs Today /
  Overview / Tasks / Stats / Blocker / Menu (tab bar order), drawn by
  Guide.render('guide'), in the MENU's colours (Guide.COL: #38bdf8 /
  #3b82f6 / #6b7280 / #22c55e / Blocker #ef4444, Menu grey #6b7280 since
  1.0.54 — "i want menu also grey. orange is to much color"; it was the
  Guide's #f97316). The Blocker (1.0.53, "also put the blocker there… just say
  coming soon but already put that it will have screen time and blockers,
  app limits etc.") shows "Coming soon" as its row's grey value; its page =
  the welcome Blocker picture, the lead "Coming soon: …" as the note, and a
  "What's coming" card (Screen time, Block apps and websites, Daily limits,
  Warnings) — update it when the Blocker is built. then a second card, NO title, with Hidden features
  (violet mask) and War Room (red triangle). Asked: "what we just have a
  title and then the 5 tabs in the guide not a seperate tab just to show
  them", "put hidden features and war room under the 5 and maybe as title
  Extra", then "or just a space between" — built with the space (an
  "Extra" title was in for a moment). The War Room stays its own page —
  moving it into a tab page was discussed and dropped. Before: a "Tab by tab" / "The basics" row
  (blue map) → its own list page `#p-guide-tabs` (gone). A tab row →
  `Guide.open(k)` → `#p-guide-tab` (one page, its title
  = the tab's name): the welcome page's moving picture (Welcome._pic), the
  tab's name in its colour, the welcome title, a new lead line, then cards.
  Everything is `Guide` (before MenuPage), drawn by `Guide.render(id)` from
  _renderPage on every visit (the pictures start over). LOOK = the MENU'S
  OWN PIECES (1.0.49 — "way to many unecesary icons", "the seperation
  lines are way to thic", "the whole idea is that the design aligns with
  the rest of the app design… everything from the windows to the sizes to
  the text and fonts"): a part = the usual `.sl` title + a real
  `.opt-group` card (radius 14, the page's 8/22px spacing rules), tips =
  `.gd-tip` rows with the Menu rows' divider — 0.5px var(--line) (MEASURED
  on Menu rows; the "1.5px dividers" in the design-system note is wrong
  for rows), the question `.gd-q` 15/500 ink, the answer `.gd-a` = the Data
  page's note style 13/18 500 #999, a note in blue. NO icons on cards or
  titles (1.0.47's Menu-row card heads with icon tiles, "option 1", were
  undone two builds later); the Guide list and Tab by tab list keep their
  Menu-row icons. A tab's page: the welcome picture in a plain `.opt-group`
  (`.gd-th`, 300px, no shadow/24px radius) + its lead as a `.data-note`
  under it, then the parts — no eyebrow, no big centred title. Lesson:
  "same as the app" means reuse the app's classes and MEASURE them, don't
  restyle look-alikes. Hidden features (15 tips, more than before) and War Room have a
  small moving picture per tip (`.gd-pic`, `_scene(k)`, `gd*` keyframes)
  built from the app's pieces in their real colours — the skip action is
  the app's light green #a7f3c0 (the options page had amber: wrong); the
  pictures carry their own German (`Welcome._L`, translate="no") so the
  made-up row names ("Personal"…) never become DE keys that would rename a
  user's own project. All other text is English in `Guide` with a DE entry
  each (the DOM layer translates it). A new tip: add it to Guide.HIDDEN /
  WAR / PAGES + its DE entries; a new Guide page: SETTINGS_SUBPAGES and
  `_backTarget`'s no-history fallback (every Guide page → guide). The old `.guide-item/.guide-t/.guide-p` are gone. Auto update = a silent
  `A.checkForUpdate(true)` at launch and on resume after 30 min; it only
  speaks up (progress overlay, then reload) when an update exists.

- Update detection (2.28): the service-worker events (`updatefound`,
  `controllerchange`) are not trustworthy on iOS, and worse, the page's own
  `fetch('sw.js')` used to be answered from the SW's cache-first handler
  with a STALE stored copy — so "compare with the server" was comparing the
  device with itself. sw.js now returns early for its own URL (never cached
  or intercepted), and `A._latestInstalled()` fetches `sw.js?c=<now>`,
  reads `CACHE_NAME` and checks `caches.keys()` for it: a missing cache
  means a newer release exists regardless of what the events said. If the
  normal flow reports "no update" but that check says outdated,
  `A._hardUpdate()` unregisters the worker, deletes the caches and
  `location.replace`s to `?v=<now>` (localStorage untouched). Auto updates
  (`settings.autoUpdate`) run `checkForUpdate(true)` 1.2s after launch and
  on resume after 5 min. Every release must still bump CACHE_NAME (that's what the
  comparison keys on).

- CHARTS NOW (4.67.25, from https://claude.ai/artifact/D8woa5UaWXmgWd82RDrZvK
  "Every chart in Today" — "integrate those and the charts fully into the
  app"; KEEP that page, its source is .claude/optprev/chart-studies.src.html;
  the older "D · Edge to edge" notes below are history). Every chart card
  (`.calsec.zc-card`, padding 18px 0 8px) = a readout on top (`.zc-head`:
  big number 34/700 + unit, one line under it 13/500, the column size
  Days/Weeks/Months on the right; `zcHeadHTML/zcHeadEls/zcHeadSet`) and a
  230px plot (`.zc-plot`, px-sized svg, `CH_BOX` L18 R40 T24 B26, 8px in):
  fine grid lines (`.ch-grid` in `--ch-line`, since 1.1.4 a touch darker
  than the dividers' `--ch-grid` — #e0dfdb / dark #353432 — and as thin as
  `chHair()`; ALWAYS shown — "i mean always": with a tallest
  column of 1 there were none) with round numbers on the right (`chNice`
  1/2/5 steps — 2.5 gave "77.75", cut off in the 40px; `chTick`, 10000+ as
  "10k"), dates along the bottom through ONE picker, `chLabels(lbl,L,H)`:
  month starts first (`mo`, bold `.ch-tick.mo`; the 1st of a month = its name,
  January = its year "2026"), then the others from today back, never closer
  than 32px centre / 14px edge; the leftmost label carries its month ("5 Oct",
  `ctx`, + year when not this year — "if i scroll in the past its impossible
  to know where im at") in normal weight ("why is the one from the far left
  also bold?"), dropped instead if it would crowd a month's name. Week columns
  are labelled ONLY with the month, on the week it starts in ("anything too
  much is overwhelming"). No value at a line's end ring (it's in the
  readout); no average line in bar charts. Text sizes are CSS (`.ch-*`),
  colours `--ch-grid/--ch-line/--ch-tick/--ch-ink2/--ch-track/--ch-chip`.
  BAR CHARTS (ZChart; Statistics, a habit's page, a tracker with Bar chart
  on): same gestures as before; corners min(8, 23% of the bar) ("a touch less
  round" than 28%); readouts per chart = `read(q,sel,gran,avg,tot)` →
  [number, unit, line]: Statistics `zcReadHabits` (average per day/week/
  month in view; tapped: "7 of 8 · Sun 8 Nov"), habit `zcReadHabit` (its
  score in view "79% done"; a tapped day "Done/Skipped/Not done"),
  tracker `zcReadTracker(p)`. A tap selects a column (`this.sel`), a second
  tap or any drag/pinch lets go. Sources: `zcSource(sum,e0)` makes the
  periods + labels; `chartSource(item)` (habits) and `trackerChartSource(pid,
  link)` (a column = the day's latest entry, weeks/months add up; grey =
  that day's goal on the days the linked habit is due, goalOn/habitActive;
  an "at most" goal draws no grey, a column over it is red, `miss`). A
  SKIPPED day (4.67.35, "when i skip a tracker in the bar chart it should
  fill to the goal with the light green or if there is no goal the small
  bulb at the bottom can be light green"): with a goal it counts as done up
  to that goal, all light green (`skipped`=goal); without one (or "at
  most") its 3px stripe is light green (`skipDays`). `real` = only what was
  logged: the averages and a tapped column's number use it; a tapped skipped
  day says "Skipped". The old
  per-entry `trackerChart` bars, `barReadout`, `_dm` and `.chart-hdr/
  .chart-readout` are gone.
  LINES (TrkZ, a tracker): readout = latest value in view + a change chip
  "−0.6 kg since 16 Oct" (moving average: "· 7-day average"); a tap = the
  nearest point (date, time when zoomed in or the day has 2+ entries;
  "Average 6 Jul – 12 Jul" for a group); with a goal (the linked habit's,
  `goalLow` = at most) = "A" from https://claude.ai/artifact/H4q4NUJATSr9dNe42eekTe
  (1.1.1; the user's reference: a chart with the fill between the line and a
  dotted goal line — "i dont want the red green separation to be
  horizontal"; B dotted / C even fill are on that page, keep it; source
  .claude/optprev/goal-chart-options.src.html, built by build-goal.py from
  the app's TrkZ): every point is judged by ITS day's goal
  (`trkGoalSegs(link)` → `this.segs`, `_goalAt(ts)`, goalOn's rule); the
  goal line is one piece per goal, stepping at the midnight it changed
  (whole-px x, so pieces meet without a seam); each piece clips the line
  green on its good side, red on the other (above an "at most" goal, below
  an "at least" one; a line ON the goal, ±1.5px, is green); the fill runs
  between the line and the goal (the bottom where there's no goal), faint
  at the goal (.09 green / .07 red) and stronger away from it (.32 / .28,
  userSpaceOnUse gradients per piece); between the last entry under the old
  goal and the first under the new one the line is red only where it misses
  BOTH (else a red sliver showed at the step); the goal line is DARK GREY
  `--ch-ink2` (1.1.2 "more thin but full black" → 1.1.4 "the full black
  make it dark grey"; was 1px `--ch-ref` grey, that token is gone) and
  exactly as thin as the grid lines (1.1.4 "same thickness, make them all
  same"): `chHair()` = two screen pixels on a 3x phone, one on 2x
  (round(dpr×.6) device px), laid on whole device pixels by `.at(v)`
  instead of crispEdges — used for EVERY chart's grid lines (TrkZ and
  ZChart) and the goal line; the step a square-capped vertical so the
  corners close; NO "Goal N" label since 1.1.3 ("you can remove the text
  for goal, its not nessecary"; 1.1.1–1.1.2 placed one per piece where the
  line didn't cross it; `.ch-lbl/.ch-halo` are gone); stems and the end ring follow
  the same day rule; zoomed out under 6px a
  day the line goes through 2/3/7/14/30-day averages counted from a fixed
  Monday (no shimmer while scrolling), the latest entry stays itself. Still
  3 hours … everything, 30 days to start, TRK_VIEW. The plot (not the card)
  is the touch target. Both charts redraw at their real width through a
  ResizeObserver (drawn while their page is hidden = 0 wide).
  CONSISTENCY = "N2" (Statistics, a habit's page, a tracker habit's page;
  `consistencyHTML(s,title,empty)` in `.calsec.cs-card`): the app's ring at
  140px with the % and "done" inside (`renderPieChart`), beside it the time
  span as a bold title (Statistics: `STATS_RANGE_TITLE[statsRange()]`; habit
  pages "Last 3 months") and rows Done / Skipped / Not done with the counts
  on the right, 15px weight 500 ("not that fat", "a bit smaller"). The
  card's title stays OUTSIDE (`.sl`/`.shdr`) like every Statistics widget.
  Picked after: rings removed by me by mistake ("i never said i want the
  cons changed or without a ring"), ring-free options rejected ("i want only
  pie charts"), P1 variations → P1c → placements → N2. Lesson: "better
  suggestions for X" means better X.
- CHART LOOK "D · Edge to edge" + "I5" (4.52, picked by elimination on
  https://claude.ai/artifact/1E5WuHAob9Jz6HFwuNMVTG — layouts 1/A–E, dot
  styles G1–G5/I1–I5; the user wants those options KEPT to choose again
  later, so don't delete that page): chart cards have no side padding and
  no big number. Habit/Statistics bars (`.calsec.zc-card`, ZChart): 10px
  from the card edges (`_padL`/`_padR`, used by colPx and the tap), the one
  number (tallest bar) just above its top at the left, no axis line, the
  header row (readout, Days/Weeks/Months) padded 12px, bars clipped 1px
  outside the plot (a slice of the next column showed at the edge at rest).
  4.53: the line is a window of time like the habit bars, `TrkZ(card,…)`
  (made by renderTracker in `.calsec.trk-card.zchart` › `.trk-plot`): last
  30 days to start, sideways drag scrolls (fling; clamped between "first
  entry still in view" and now), pinch zooms 7 days … all the data
  (ZC_PINCH, right edge kept), y range from what's in view; view kept per
  tracker in TRK_VIEW while the app runs (`live` = at now). The curve is
  `monotonePath` (monotone cubic in x, Fritsch–Carlson / d3 curveMonotoneX):
  4.52's Catmull-Rom LOOPED with entries at uneven times or minutes apart
  ("there are literally loops inside the chart") — never use Catmull-Rom on
  time-spaced data. Test: every C control point's x must be ≥ the previous.
  Also 4.53: the edit-window description class is `.sh-text` — it was
  `.sh-sub`, which is ALSO the Statistics habits list's one-line subtitle
  (white-space:nowrap), so long text never wrapped; my first test used
  newline-separated lines and passed. Test wrapping with one long line.
  Tracker LINE (4.52: `trackerLine`, now TrkZ; `.calsec.trk-card`; the Bar chart switch
  still uses the old `trackerChart` bars, in a padded card without the big
  number): one smooth green line (Catmull-Rom curves, 2.5px) from the
  card's left edge, a green fade to the card's bottom edge, NO dots, the
  latest value (rounded to .1, the average when the moving average is on)
  in ink next to a ring on the last point (`R` = room sized from that
  label's length — 46 cut off "kg"), one number (highest value) at its
  height top-left (left out within 14px of the goal line), a dotted
  `.trk-goal` line labelled "Goal N" on the left, dates (`_dm`) inside along
  the bottom, T=42 so the tap readout (`trkTap`, `_trkPts`: nearest entry's
  value + day in `#trk-ro-<pid>`) clears the top number. No red below the
  goal any more (option 1 is all green). Moving average on = "I5": the line
  is the 7-entry average and each entry hangs from it as a 3px round soft
  green stroke (opacity .28). The old line description below is history.
- Moving-average value lines (4.67.12, "if I zoom very far out of a tracker
  with moving average, the lines that show the actual values should become
  thinner so they don't overlap"): TrkZ draws each entry's line to the
  average at `sw` = 0.6 × the 25th-percentile gap between neighbouring
  entries in view, between 1 and 3px (was always 3). Measured on a year of
  1–2 entries a day: week 3px, month 2.4px, 4 months and more 1px.
  Confirmed on the iPhone with the goal chart fix (2026-11-01, "good").
- TRACKER CHART ZOOM (4.67.8, "if I have multiple entries in a day I can't
  zoom into that… it's fixed at daily"): TrkZ's closest zoom was 7 days
  (`Dmin`); now `TRK_DMIN` = 3 hours. At D ≤ 2 days the bottom shows round
  times (steps 1/2/3/4/6/12 h, ≤ ~4 labels, from local midnight; the date
  `_dm` at midnight) instead of dates; a tap's readout adds the time when
  D ≤ 3 or that day has 2+ entries. Tested: 1 day = "18:00 | 31/10 |
  06:00 | 12:00", 3 h = hourly, readout "77.2 kg · Sat 31 Oct · 07:10".
- Removing a day's value (4.67.9, "if I click on it from Today and delete
  the input and it's just 0 I can save it and it deletes the input; right
  now I cannot click save"): TrackerDaySheet.save with an EMPTY field calls
  `DB.clearTrackerDayValue(pid,ds,from,hid)` — every entry that counts for
  that habit that day (same match as setTrackerDayValue) goes to the Trash
  as an 'entry' (restorable); a typed "0" is still saved as 0; an empty
  Save on a day without a value just closes. Tested: today's 77.6 to the
  Trash, yesterday's kept, row shows no value, restore brings it back.
- APP ICON "B1" (4.67.10, picked on https://claude.ai/artifact/3uwE3na9Ff5eSovpJecBhX
  — "slightly 3D… a slightly lighter line around and a very slight dark
  fade from the bottom", asked with the GitHub app's icon): black #2c2b29 →
  #121110, a white rim (rounded rect rx 222 inset 7, 14 wide, opacity .32 at
  the top → .05 at the bottom), a black fade over the lower half (to .35),
  the tick shaded white → #e4e2dd with a soft drop shadow. Source
  `icon-v2.svg` (1024 box, a plain SQUARE — iOS rounds it; the rim sits
  where iOS's corner is), rendered with headless Chrome at each size (no
  rsvg/cairo on this Mac): `printf` an html with <img src=svg> at N px,
  `Google Chrome --headless=new --force-device-scale-factor=1
  --window-size=N,N --screenshot=…`. NEW FILE NAMES so the released app
  keeps its icon until the full release: apple-touch-icon-v2.png (180),
  favicon-32-v2.png, icon-192-v2.png (also the Welcome pictures),
  icon-512-v2.png; index.html points at them. Done at the 1.0 release
  (2026-11-16): manifest.json's icons and sw.js's asset list use the -v2
  files, and the four old PNGs are deleted. A Home Screen icon only changes when the app is
  added again (iOS keeps the icon from that day).
- AddChoice switches in place (4.67.8, "when I add a tracker to a habit
  project the window closes and reopens really quickly… the grey
  background disappears and reappears"): an option's onclick used to close
  the window and THEN run its fn — "Add a tracker" re-opened the same
  overlay two frames later. Now fn runs first; if it called AddChoice.show
  again (`_next`), `_swap` changes the content in place (fade out .09s,
  fill, height glides .26s on the iOS curve, fade in .16s), else the
  window closes. Checked: the overlay stays .on.show every frame.
- Tracker charts (3.89, `trackerChart(pid,p,entries,goal)`, drawn by
  renderTracker; asked for with a CoinMarketCap screenshot): ONE line style
  — 3px, round, `TRK_GREEN` #30d158 (the Statistics ring green), a dot on
  every entry (3.91: small, r 2.25, dark grey #3a3a3c / #aeaeb2 in dark
  mode — "dark grey and a bit smaller"; they were green/red by value). Moving average on = the line IS the 7-entry average and the
  dots stay unconnected (it used to be a thin faint raw line + a thick amber
  average). The average window is fixed at 7 (the Window size field is
  gone; `maWindow` is deleted on the next save and ignored). Goal = the
  linked Daily habit's `goal` (only trackers added as a habit have one):
  dotted grey goal line, the y range always includes it; line + fade are
  drawn twice, clipped above/below the goal (clipPath ids per pid, since
  every project page is in the DOM) — green above, red (#ff3b30 / #ff453a
  dark) below, the fade is a gradient from the chart edge to the goal;
  bars are coloured by their own value, reaching the goal = green (same as
  habitDayVal). Bar chart (`p.chartBars`, a switch in the edit window's
  "Chart" section): one bar per ENTRY (the values, not done/not done),
  evenly spaced, starting a little below the lowest value (lowest of
  entries/goal minus a quarter of the spread, floored to a round step, never
  below 0 for positive data — 3.91; from 0, "1 or 2 kg won't be a visible
  difference"), only the latest entries that fit at ≥ ~2.4px
  (CW/4); rounded tops. The Moving average row is hidden while Bar chart is
  on (it's line-only). The big number has its unit next to it (`.trk-u`).
- Two update logs (3.83, "no one is reading it — it's way too complicated"):
  a switch "Advanced update info" (`settings.advancedUpdates`, default OFF)
  — on Menu > App until 4.39, now on Menu → Developer ("move the advanced
  update mode to dev mode"), and it only counts while developer mode is on:
  read it through `advancedLog()` (devMode && advancedUpdates), never the
  setting alone. The App page is one card: Version, Update automatically,
  Check for updates. On = the detailed `CHANGELOG`
  as before (for the user as tester/dev). Off = `USER_LOG` (right after
  CHANGELOG), for everyone else: a version is either a real new feature,
  as an array of lines, or 'bug' / 'design' / 'both'. Feature lines are
  SUPER short (3.85, the user's own examples: "Update notes are shorter",
  "Skipping habits now possible in the project itself", "Multiple habit
  projects possible"): a few words, no details, no "Menu → X" paths, no
  full stop, usually one line per version. 3.83's first try (a casual
  sentence or two with where to find it) was still too long. Versions not listed are guessed by
  `userLogKind` (a note starting "Fixed" = bug, anything else = design) —
  the whole history up to 3.83 was backfilled by hand for features (48
  entries, a few kind overrides). `simpleHistory()` merges each run of
  fix-only versions into one entry ("Beta 3.78 – 3.80" · Design fixes,
  grey `.wn-fix`), 281 → 79 entries. What's New in simple mode shows only
  the pending versions' feature lines, and an update with nothing but
  fixes doesn't pop up at all (just marked seen) — my call, so the pop-up
  means "something new to use"; easy to undo in `WhatsNew.open`. Flipping
  the switch redraws only the history (`renderAppHistory`), not the card.
  What counts as a feature: something the user can newly DO or see (a new
  setting, gesture, page, tab); renames, restyles, moves and spacing are
  design; anything that was broken is bug. VERSION HISTORY FOLDED (1.1.10,
  "make the version history einklapp und ausklappbar, standard
  eingeklappt… not a meter long tab… click more"): Menu → App's history
  card is folded to its first `AppHist.H` (220) px — since 1.1.12 "an arrow
  and a fade like we have in habit projects" (1.1.10 had the latest 3
  entries + a blue "Show full history" row): `.hist-body` fades out at the
  bottom (mask, `--hf` 84px, an @property so it animates), and a bare 20px
  chevron `.hist-more` (the day bar arrow's look, in TAPPABLE) under it
  opens it — max-height glides (`AppHist.toggle`), the arrow turns up, tap
  again folds. `AppHist.check()` drops the fold + arrow when the history is
  only up to 40px taller than that (retries by frame while the page is
  hidden: scrollHeight 0). Folded again every time the App page opens
  (_renderPage('app')). Since 1.1.11 the list STARTS AT 1.0 ("remove the
  old beta version so we don't confuse the two… start at the first
  official release"): `historyLog()` = CHANGELOG from '1.0' on, used by
  both views; the old "Beta x.y" entries stay in CHANGELOG/USER_LOG (What's
  New looks versions up by name) but aren't listed. Since 1.1.13 a SMALL
  BETA (IS_BETA && BETA_BUILD > 0) also leaves out APP_VERSION, the version
  it's building toward ("it doesnt make sense to already have the next
  version in the list thats not even released yet" — the beta showed
  "1.1 – 1.2" next to Version 1.1.12): the list ends at the released
  version, like buildName's base. BETA_BUILD 0 (= right after a full
  release) lists it again. 1.1.11 alone showed no Show full history row (≤3 entries); the fade
  of 1.1.12 folds by height, so it shows now. NO DESIGN LINES on the list,
  not even big ones (1.0, "no we dont want any design changes on the list"
  — "New app icon", "New look for the tab bar", "New look for the charts"
  were taken off the 1.0 list; before, a big visible change could still get
  a line: 2.55 redesign, 3.76 categories gone).
- TAB BAR LINE (4.67.13, from the tab bar page's "Line on top" switch:
  "the hairline darker looks good, so that just as fixed"): `.tabbar`'s top
  border is one screen pixel in the iPhone separator grey —
  rgba(60,60,67,.5), dark rgba(140,140,148,.75) — 1px, .5px from 2dppx up
  (WebKit floors border widths to whole device pixels: .5 = 1 on 2x, 1.5
  → 1 on 3x). Was 1px #e8e5e0 / #2a2927. 4.67.13–14 had .34px at 3dppx and
  the line was GONE on the iPhone ("there's no line currently"): WebKit
  keeps lengths in 1/64 px, .34 → 21/64 = .328, ×3 = .98 device px →
  floored to 0. This 2x preview showed the .5px rule, so it looked fine.
  RULE: never aim a sub-pixel width at exactly one device pixel from
  below — go over it (.5 on 3x = 1.5 → 1). The options pages' 1/dpr+.01
  hairline had the same flaw on a 3x phone. The layout stays T0
  (T4's pill was thrown out). 4.67.14, picked on
  https://claude.ai/artifact/7SkteZjPG4jk1FmYX2Ww5P ("lets go with F1…
  also white bg"; the others: Now/I1, F2 soft fill, F3 in a tile, F4
  iPhone-style pairs, F5 calendar + ring — keep the page): the bar is
  WHITE (#fff; dark mode the card colour #1e1c1a, was #f3f4f6 / #1f2937)
  and the selected tab shows "F1 solid twins" — the outline's own shape
  filled, details cut out: every `.tab-item` holds the outline
  `svg.ti-o` FIRST and the filled `svg.ti-f` after it (`.active` swaps
  them); cut-outs are `.ct` = `stroke:var(--cut)`, `--cut` = the bar's
  colour, set with the background (an attribute `stroke="var(--cut)"`
  isn't safe in WebKit presentation attributes — use the class). The Menu
  rows (`tabIco`) and the Welcome pictures (`Welcome._tab`) copy a tab's
  FIRST svg, so a new tab icon must keep its outline first. Checked:
  light/dark bar colour = cut colour, Menu's 5 tab-icon rows still 20px
  outlines, Welcome copies the outline.
  4.67.18 ("the last 3 icons are just getting thicker, not filled"): F1's
  Tasks/Stats/Menu twins were the same lines drawn bolder (a list, bars and
  sliders have no inside to fill). Now every selected icon is the SAME solid
  rounded square as Today/Overview's (x/y 2.8, 18.4, rx 5.2) with its
  picture cut out: the list (dots `.cf` = fill:var(--cut), lines `.ct`),
  the three bars, the two sliders with ring knobs. Blocker stays the solid
  shield.
- TAB ICONS "D0 · O4 · T4 · S3 · M2" (4.67.22, picked on
  https://claude.ai/artifact/5Ft84okpSFL8SRh6BFEpd1 — "lets do this for now
  but keep those somewhere maybe i wanna go back later and change": KEEP
  that page; it has D0–D5 / O0–O5 / T0–T6 / S0–S6 / M0–M5 and a live bar).
  Why: "when i said the 3 icons look bad i meant the base version… we need
  icons that can be filled" — 4.67.18's tiles fixed only the selected
  state; a bare list/bars/sliders has no inside to fill. Now every tab icon
  is a SHAPE that fills: Today tick box (unchanged), Overview LAYERS (top
  diamond fills, the two chevrons under it stay lines), Tasks INBOX (box
  fills, the tray line is a `.ct` cut), Stats PIE (disk fills, the quarter
  lines are a `.ct` cut, butt caps reaching past the edge), Menu GEAR (8
  teeth, generated: root r 6.7 ±14°, tip r 8.6 ±8°; fills, hole = `.cf`
  r 3). Filled shapes keep their stroke so the filled edge = the plain
  one. All centred on 12,12 (getBBox, measured). The Menu rows and Welcome
  pictures copy the outline automatically.
- EMPTY MESSAGES (4.67.16, "No habits should have the same design as the
  Coming soon… look for anywhere else where two things should have the
  same design but don't"): ONE look for every "nothing here" — a `.cal-none`
  row ALONE in a card (`.opt-group`, or the card it belongs to, e.g. a
  Habits day `.calsec`): 13px/20px 500 #bbb, padding 13px 14px = 46px like a
  Menu row, text centred, more lines grow evenly. Was: `.cal-none` 12/14
  padding (41px, text 1px high) and the free-standing `.empty` (centred
  14px #ccc, 36px padding, no card) for Today's "Nothing to do today." /
  "Nothing on this day." (`#today-none` is now the card; its text goes to
  `firstElementChild`), Tasks' "No tasks yet." / "No list tasks yet." /
  "Nothing in the calendar yet." and a tracker's "No entries yet". The
  `.empty` class and `.soon-row` are gone. Charts with nothing to draw
  (tracker "No data yet", habit "No schedule set for this habit.") are
  `.chart-empty` — same type, centred, 36px padding (they were 36 vs 20).
  A NEW empty message: `<div class="opt-group"><div class="cal-none">…`.
  Same pass, measured across Today/Overview/Tasks/Stats/Menu/project/
  tracker/Habits pages: section titles (.sl/.caltitle/.shdr), card
  corners (14), row arrows (14px, 1.8, .5 opacity) and row values (#999
  15/500) already matched. Fixed: `.opt-group` kept an invisible 1.5px
  border outside Menu pages and windows (`html:not(#x) .opt-group
  {border:none}` — an empty card on Today/Tasks sat 1.5px in); the edit
  windows' row values/units/goal note (`.sh-rin .sh-unit .sh-rval
  .sh-val-u .sh-val-note`) were #8a8a8e, now Menu's #999; `.hh-sub` (days
  line under a habit/tracker title) was weight 400, now 500 like every
  13px note. Left alone on purpose: the Welcome screens' #8a8a8e (their
  own iPhone-style pictures) and the Overview tiles' invisible 1.5px
  border (every tile has it, so tiles still match each other).
- Slide-up backdrop (`.sheet-overlay` background) is rgba(0,0,0,.3) since
  1.0 ("a bit lighter, not as dark"; was .5).
- Centred pop-ups (3.67, `Alert`, `#alert-overlay`), asked for with an
  iOS screenshot: short confirmations and messages appear in the middle of
  the screen instead of a slide-up. `Alert.confirm(text, fn, label)` (Cancel
  blue + red action, default "Delete") replaced ConfirmSheet everywhere (the
  sheet and its markup are gone); `Alert.info(text)` (one OK) replaced the
  browser's own alert()/confirm() — Edit layout's delete category/project,
  update-check results, Trash "Restore the project first.", Daily's "No
  tracker projects yet" — which iOS titled with the web address. Text is
  split into bold title + smaller message after the first "? ", else at
  " — ", else after the first sentence (title's final "." dropped). Unlike
  sheets, it HAS Cancel/OK and a tap outside does nothing (iOS alerts work
  that way); swipe-back is ignored while it's open (`Alert._open`). Opens
  via `_overlayOpen` (scroll lock, touchmove block, two-frame open): fade +
  scale 1.1→1; closes with a fade only. Colours: `--blue`, new `--red`
  (#ff3b30 / #ff453a dark). Not converted (by choice, "C" in the proposal):
  one-field inputs (new/rename category, rename habit, tracker values) —
  a centred box with a field needs its own keyboard handling. Longer windows
  stay sheets.
- Export / Import as TEXT — REMOVED in 4.67.20 (replaced by the backup FILE,
  see BACKUP FILE; kept here as history). Was (4.0): `DataCodec.pack` writes "LOS3:" + plain
  base64 of the deflated `_prep(json)`: `_shortIds` (every id → prefix +
  counter; only habits ('di') keep their 13-digit time), `_noPhotos` (ALL
  data:image strings dropped, Trash too — "leave the photos out for now";
  projects fall back to their emoji), settings equal to DEFAULT_SETTINGS
  dropped (DB._migrate refills them), `_packChecks`, `_enc`. The Export
  window shows the length and a per-part breakdown (`DataCodec.sizes`) —
  that's how to see what takes the room on the user's real data. Measured:
  light user (3 projects, 12 tasks, 5 habits × 30 days, 30 entries, 20
  done) 10,117 → 1,249 chars; heavy half year 125,120 → 3,545 (one 160px
  JPEG photo alone was 7,911). What's left is real content, mostly the
  words of tasks and done tasks; "a few hundred" would mean leaving history
  out (done tasks, habit history, tracker entries, Trash) — offered, not
  built. 3.97–3.99 used CJK characters (LOS2): 2.3x fewer characters but
  10k CJK glyphs made the window lag on the iPhone and the user wanted
  "normal signs" — `_fromCjk` stays only to read those old exports. Copy/
  Share buttons are `.native-tap` (TAPPABLE bails out → the browser's own
  click, the surest user activation for clipboard/share on iOS).
  History of the format, 3.96–3.99: `DataCodec.pack` wrote "LOS2:" + CJK text. Pipeline (see the
  comment on DataCodec): shorten ids (`_shortIds`: prefix + 13-digit time
  kept, random tail → a counter, mapped identically in every key/value —
  random text is incompressible, ~25%), `_packChecks` (dailyChecks → day
  gaps + one mark row per habit), `_enc` (lists of 3+ same-shaped objects →
  columns, whole-number columns → deltas), deflate, then `_toCjk`: 14 bits
  per character from U+4E00 (2.3x fewer chars than base64; ~28% MORE bytes
  in UTF-8 — the user counts visible text, and the bytes never matter
  here). Half-year test set: plain 111,851 → LOS1 11,425 → LOS2 2,005
  chars; round trip identical (canonical compare after the same id
  mapping), incl. false/'skip'/odd check values, line breaks and extra
  words around the pasted text (`_fromCjk` skips anything off-alphabet).
  `unpack` still reads "LOS1:" (3.96, base64 deflate) and plain JSON. Ids
  change on import by design; habitCreatedDs still works (time kept). A new
  id prefix must be added to `_shortIds`' regex or its ids just stay long.
  3.99, "export and paste into Telegram, nothing happens": 3.96–3.98 copied
  from the Export tap itself via ClipboardItem with a PROMISE (to stay in
  the tap while compressing) — on the iPhone the clipboard ended up empty
  (can't be tested here). Now Export opens `ExportSheet`: the text is
  compressed first and shown (selectable: `.exp-text` re-enables
  user-select/touch-callout, which `*` turns off app-wide), then Copy does
  a plain writeText of READY text inside its own tap (fallback: select +
  execCommand('copy'), else "Tap and hold the text to copy it"), and Share
  = navigator.share({text}) → iOS share sheet (Telegram etc.; hidden where
  there's no share). Don't go back to copying async-made text from the
  opening tap. Preview can't exercise the clipboard/share: synthetic
  touches give no activation, and `.opt-row` rows open on the native click
  (TAPPABLE skips them), so use el.click() to open things in tests. With
  many project photos the export gets long (photos barely compress) and
  may exceed a chat message (Telegram: 4096 characters). Export hands the
  clipboard a ClipboardItem whose value is a PROMISE (Safari only allows
  clipboard writes inside the tap, and compressing is async), falls back
  to writeText, then to the copy-by-hand InputSheet; success shows "Data
  copied" (it was silent). Import shows an Alert on text it can't read (it
  silently ignored it). No device without CompressionStream is known in
  use; such a device exports plain JSON. The app has no hardcoded address
  (manifest/sw use relative paths), so the same data moves to a new
  address via Export → Import inside the NEW home-screen icon (each icon
  has its own storage).
- BACKUP FILE (4.67.19, "why don't we just save as a file… export pictures
  with that as well for the projects' icons"; 4.67.20 "the text ex and
  import is also no longer needed"): Menu → Data = ONE card, Export /
  Import (`Backup`), + the calendar import. No note under Export / Import
  since 1.0 ("remove the info text under export import in data"; the
  calendar import keeps its how-to); the hidden #backup-file input sits at
  the END of the page so the two cards stay neighbours (20px, not 22).
  The file is "Today backup
  YYYY-MM-DD.json" = {app:'Today',backup:1,made:ISO,data:<localStorage
  'lifeos' exactly as stored>} — ids, settings, photos (also in the Trash)
  untouched; built as a string synchronously inside the tap. Saving:
  navigator.share({files}) when canShare says yes (iPhone → share sheet:
  Save to Files / AirDrop / a chat — a home-screen app can't save a file by
  itself), else an <a download> (Android Chrome doesn't share .json;
  computers); a share error other than AbortError falls back to the
  download. Import (`#backup-file`): only a backup file (app 'Today' +
  data with a projects object), else "This file isn't a backup from this
  app". Confirm: "Replace all data with this backup? Backup from <date>.
  Your current data will be overwritten." (4.67.19 said "Everything in the
  app now is replaced by it" — read as already done: "makes no sense";
  say what WILL happen). Then `Backup.load`: the update screen with
  "Loading backup" (`UpdateOverlay.show(i,label,p0)`), the heavy part
  (setItem + DB.load) only after two frames, `UpdateOverlay.carry()` →
  sessionStorage 'lifeos-boot' (quote index/text, line, bar, shown time),
  location.reload(). Asked: "instead of just freezing then going white and
  then loading, put a loading screen there". On the next start a head
  script adds `html.booting` (body hidden, the overlay shown, html
  background --pg), a tiny script right after the overlay markup fills in
  the same quote/line/bar, and `UpdateOverlay.resume()` (startup, after the
  first render) takes over: the bar continues from where it was (the creep
  curve offset so it doesn't jump), fills by the quote's reading time
  counted from BEFORE the restart (min 1.3s), then `hide(true)` fades it
  out (.3s, `.fade`). A normal start never has the key. Tested: photo
  project round trip identical, the restart with the screen up, resume
  timing (4.6s quote → fade at 4.58s), booting look, German, wrong file.
  The text export/import, ExportSheet, DataCodec (LOS1/2/3 reading too),
  A.importData/_applyImport and their DE entries are GONE (git 36f9a7b has
  them); an old text export can't be imported any more. NEXT (asked "add
  docs to tasks"): files attached to tasks, kept in IndexedDB
  (localStorage holds ~5 MB), carried by this file as a `files` part (bump
  `backup` if the shape changes; keep reading backup:1).
- Import (4.4, after "That isn't data from this app" on a direct copy from
  the old icon into the new one — cause not visible from here, so both
  suspects fixed and the message made diagnostic): (1) importData used to
  save to localStorage and THEN redraw in place; a redraw error landed in
  the same catch and said the data was unreadable although it was saved.
  Now: unpack → JSON.parse → setItem → DB.load → location.reload(); the
  catch says which STEP failed (read/check/save), the error message, how
  many export characters arrived (compare with Export's count), or — no
  LOS tag — how many characters were pasted and how they start. (2) Text
  around the export no longer breaks it: `_fromB64` ends the base64 at its
  '=' padding / a whole 4-char group, `_unzip` reads the stream in pieces
  and keeps everything decompressed before a trailing-junk error. Cut-off
  exports still fail (half a JSON), with that message. `_packChecks` keeps
  non-YYYY-MM-DD keys raw in `w` (an old 'NaN-NaN-NaN' key used to be
  merged into the previous day — null gap = 0).
  Also 4.4: checkForUpdate never hard-updates while the page isn't
  controlled yet or a worker is installing/waiting — on a FIRST launch
  (new icon = empty storage) the 1.2s auto-check found no cache for the
  newest version, called _hardUpdate (unregister + delete caches +
  reload) and on a slow connection could loop. Found because the preview
  kept navigating after my SW/cache cleanup. Preview note: unregister()
  then register() in the same tab resurrects the OLD registration (no
  install, no cache) — not what a real first launch does.
- 4.5, the real import failure (found only via 4.4's diagnostic message,
  which showed the pasted start): the export arrived as "los3:eF61…" — the
  LABEL lowercased somewhere between the old app's Copy and the new app's
  paste (body intact; cause on the phone unknown), and unpack looked for
  exactly "LOS3:". `DataCodec.findTag` now matches /los([123])\s*:/i, and
  a text with no label at all is still decoded when it starts like zlib
  base64 ("eA"/"eF"/"eJ"/"eN"). Also learned: the iPhone's
  CompressionStream writes zlib header 78 5E ("eF…"), Chrome 78 9C
  ("eJ…") — both decode everywhere; test iPhone-style data by
  re-compressing with Python `zlib.compress(raw, 2)`. Verified with the
  REAL 4.2 export code (extracted from git) in every variant. Lesson: when
  a user-side failure can't be reproduced, ship a message that SHOWS the
  input (length + first characters) — one screenshot ended three rounds of
  guessing.
- A window's Save must never run twice (3.95, a friend on Android got TWO
  projects from one creation): SheetEditor.save kept `newCatId` and no
  `pid` after saving, and the sheet stays tappable while it slides away
  (SHEET_ANIM_MS), so a double tap / a tap during the slide / Enter + tap
  created a duplicate — same for new task, habit, calendar item, tracker
  entry and category. Every creating save/confirm now starts with
  `if(!_sheetLive('<overlay id>'))return;` — live = `.on` and not
  `ov._closing` (set at the start of _overlayClose, cleared in
  _overlayOpen). Not keyed on `.show` (added two rAFs after opening): a
  Save must never depend on a frame having painted. (A first test looked
  like `.show` was late — it wasn't: the fresh preview data had no
  category, so "new project" opened the category window instead. Seed a
  category before testing project creation.) A NEW sheet that creates
  something needs the same first line.
- Bottom sheets have NO Cancel/Close/back buttons (only real actions like
  Save/OK/Delete/Got it): they close by pulling down or tapping the dimmed
  background, and every `.sheet` gets a grey `.sheet-drag-handle` injected
  at load so that's obvious. The generic pull-down (search "Every bottom
  sheet closes by pulling it down") only takes over when the sheet is at its
  scroll top, follows the finger, and on release runs the overlay's own
  onclick (so a pull behaves exactly like a background tap, including
  cancel callbacks) with `_instantClose=true` so `_overlayClose` doesn't wait
  a second animation. A new sheet only needs `.sheet-overlay` with an onclick
  close and a `.sheet` child — no close button, and don't add one.
  PULL OR SCROLL (1.0, "the template window closes way too quick when im
  just scrolling inside the window up and down"): the pull used to start
  in the MIDDLE of a scroll — a finger moving down scrolled the content to
  its top, and from then on `dy` (counted from the touch's start, already
  100-200px) moved the sheet at once and a release closed it. Now each
  touch is decided once by its first 6px (PULL_DECIDE): a pull only if
  the scroller was at its top at touchstart (`atTop`) and the first move
  is down; anything else scrolls for the whole touch. Tested with finger-
  style touches on an overflowing sheet: scroll-to-top-then-down stays
  put, up-then-down stays put, a pull from the top closes, a 40px pull
  springs back. Same release: the template window is a fixed 88vh
  (`height`, not only max-height) — it grew/shrank as templates were
  picked ("the window also jumps up and down / getting bigger").

- Design system (2.55, the "DESIGN SYSTEM" block at the end of the CSS): the
  Settings look is the look of the whole app. (`--press`, the pressed-row
  color, is darker than the card in light mode but LIGHTER in dark mode —
  #3a3836 on the #1e1c1a card since 3.22; it was a darker #0d1219.)
  Cards are `var(--card)` on
  `var(--pg)`, radius 14, NO outlines, 1.5px `var(--line)` dividers, rows 46px.
  Ink (3.64, "all the almost black text full black, almost white full
  white"): `--ink` and every text/icon/ink-border/ink-fill colour is pure
  #000 in light mode and #fff in dark (was #1a1917 / #e8e6df — replaced
  everywhere, incl. %23-encoded SVGs). Surfaces, greys and tints (#f3f4f6,
  dark cards, --pg, the green/red tints) were left alone. New code: use
  var(--ink) (or #000/#fff), never an off-black/off-white.
  3.82 regression from that replace ("full black doesn't work"): it also
  turned the Black PROJECT colour (`COLORS['c-black']`, was '#1a1917') into
  the 3-digit '#000'. Project colours get alpha APPENDED as hex
  (`tintStyle`: col+'20' / '2e' / 'd9', the photo preview, the project
  header) and parsed by slices (`solidTintStyle`, `paleFillColor`), so
  '#000'+'20' = '#00020' was invalid CSS: Black projects lost their badge
  and tile background (the minimal tile got rgb(NaN…)) for 18 versions.
  Now '#000000'. Every value in COLORS must stay 6-digit hex, and a global
  colour replace must skip COLORS. Also since 3.82 `themeCol(col)` makes
  Black the ink colour — white in dark mode (black text on a dark card was
  unreadable, before 3.64 too); tintStyle/solidTintStyle and the two inline
  places in SheetEditor call it. The colour picker's swatch stays black.
  Card spacing on pages (3.49, "the same extra amount with and without a
  title"): 20px between two cards, 22px from a card down to a section title
  (title to its own card stays 8px) — the old 14 / 16 + 6. It's set on the
  CARDS (margin-bottom 22px, and -2px margin-top on a card right after a
  card, also when each card is wrapped in its own container, via `:has`),
  NOT by raising the titles' margin-top: a title's top margin collapses
  with the header's 20px, so the first title of a page (Today with or
  without tasks, Tasks, Statistics, Daily's first category, Overview
  without a War Room) moved down with it. Rule is scoped to `.page`, so
  sheets keep their own spacing. Verified by measuring every page's gaps
  with the rule deleted from the CSSOM vs present: every difference was
  exactly +6 and no header gap changed. Version history's title keeps its
  own inline margin (32px, was 26).
  Text roles (weights lightened in 2.56 — the "lighter weights" rule at the end of the
  block wins): page title 20/700 (26/700 on pushed pages via `.hh`), row text
  15/500, secondary 12/500 grey, paragraph 13/500 grey, uppercase label
  (`.sl`/`.shdr`/`.caltitle`/`.el-grp`/`.sheet-label`) 11/700 in `--label`
  grey (#a3a3a3 light since 3.40, was #bbb; #bbb dark), buttons 15/500,
  badges/pills 12/500. Groups of rows live in ONE card (`.card-list` for task
  rows, `.opt-group`, `.el-card`, `.calsec`), not one card per row. Header
  buttons are soft 40px squares (`.hh-btn`, and `.hdr-add/.menu-btn/.back/
  .edit-proj-btn` are restyled to match); pushed pages (project pages, Edit
  layout, Daily, habit detail, Settings sub-pages) all use the `.hh` header.
  HEADER BUTTONS NOW (4.67.21, "i ike p1" on https://claude.ai/artifact/KtbfkE2pbt3FNRQQVL885q
  — "i dont like how the buttons interact when clicked on"; Now/P1–P7:
  fade, gentle, icon only, grow, sink, halo, ripple; keep the page): on
  pages they have NO white square (the Try out "Header buttons without
  background" became permanent — "we dont have the white background
  anymore"; its switch, applyHeaderBare, 'lifeos-hbare' and body.hb-bare are
  gone; buttons inside windows keep their square), and every SQ_BTNS button
  (+ .tday-b) FADES when pressed: opacity .35 in .06s, back in .3s, nothing
  moves. The scale/spring below is history.
  PRESS of those small square buttons (4.12, `SQ_BTNS`: .hdr-add .menu-btn
  .back .edit-proj-btn .addbtn .hh-btn .el-btn): NO grey — "the grey color
  change is only for the bar buttons". They scale to .86 (.12s) and spring
  back with overshoot (.35s cubic-bezier(.34,1.56,.64,1)) — option A of a
  tappable demo; the user didn't pick, then asked again angrily after I
  shipped other things first, so I picked A. When a request needs the
  user's pick and they move on without one, pick a sensible option and
  ship it rather than leave it waiting. `.sq-press` is added on touchstart
  and held ≥ SQ_PRESS_MIN (110ms) so quick taps show it; `:active` covers
  the mouse. The old opacity:.7 :active rules were deleted. DSel.show now
  measures its anchor's RESTING box (centre of the rect ± offsetWidth/
  Height/2), since a pressed button is scaled when its dropdown opens.
  Don't add these buttons back to the "Press grey timing" lists.
  Sheets have a grey (`--pg`) background with white inputs/rows; their buttons
  (`.sheet-save`, `.danger` for red) are white rows with blue text like
  Settings' buttons, choice lists (`#cat-choices`, `#add-choice-list`,
  `#cat-btn-list`) are one white card with dividers, option buttons are
  `.type-btn` in a `.type-grid`. The new block uses `html:not(#x)` to beat the
  older theme-specific rules above it — when restyling something, put the
  change in that block rather than editing the old rules again. New inputs
  inside an `.opt-row` need the `input` bail-out in the TAPPABLE handler
  (already added). No emojis on categories, section titles, choice rows or
  type buttons (only user-chosen project icons remain).
  Icon line weight (3.45, picked "A · Refined" from a side-by-side
  comparison): outline icons use stroke-width 1.7 where they were 2.2 (tab
  bar, +, lock, type icons) and 1.8 where they were 2 (Settings icons,
  back/header buttons, chevrons…); the bolder ones shrank by the same step
  (Skip arrow 2.1). Chart strokes (1, 3, 10) and the tick/skip glyphs inside
  tick boxes (data-URI SVGs) are separate and unchanged. New icons should
  use 1.8 (1.7 at 24px in the tab bar).
  The tick/skip glyph inside a 26px tick box is drawn at 18px (3.46; was
  17px): (26-17)/2 = 4.5px put it on a half pixel, which the phone smooths
  (soft edges); an even difference keeps it on whole pixels. For
  consistency with the refined icons (3.46) the tick is stroke 2.6 (was
  3.2), the skip arrow 2.5 (was 3) and the War Room box outline 1.5px (was
  2px).
  Same half-pixel trap, found twice more in 3.53 from a zoomed phone
  screenshot: (1) Settings-page icons were 19px in the 30px `.opt-ico`
  square -> 5.5px margins, and iOS drew every icon a touch right and low;
  now 20px (`.sp .opt-ico svg`, 5px each side). Also an icon's drawing must
  be centred on 12,12 of its viewBox — the Today icon (tab bar, reused in
  Settings) was 0.75 low and `trashSvg` 0.5 low; both moved up. Check with
  getBBox() centre, not by eye. (2) The War Room box outline was an inset
  box-shadow of 1.5px = 4.5 device px on a 3x iPhone; WebKit rounds the
  shadow's inner edge the same direction on every side, so left/top drew
  5 px thick and right/bottom 4. Now a `border` (box-sizing:border-box),
  whose width WebKit floors to whole device pixels on all four sides
  (3.59: 1.67px, asked for "a tiny bit thicker" — exactly 5 device px on a
  3x iPhone, where 1.5px floored to 4 and looked thinner than the 1.5px =
  4.5 px icon strokes; 2x screens still get 3 px = 1.5px; not 1.6667, whose
  x3 can fall just under 5 and floor to 4). Don't
  draw thin outlines with fractional inset shadows; this preview is 2x
  (1.5px = 3 device px exactly), so it never shows the 3x asymmetry.
  3.55 follow-up, "still inconsistent for some squares": every Today row's
  `.sw-row` had a permanent `will-change:transform` — its own compositing
  layer, starting at a fractional pixel y that differs per row (row heights
  include fractional text line heights), so a thin line inside was smoothed
  differently row to row. Now only `.sw.on .sw-row` (the swipe adds `.on`
  when it really starts, `close()` removes it). Keep will-change off
  anything that sits still. Unverifiable here (2x preview); if it persists,
  get a zoomed phone screenshot saying WHICH squares/screen before guessing.
  3.56, "the lower stripe feels thinner on some boxes" — the real cause:
  rows were `height:48px` border-box WITH their 0.5px divider inside, so the
  centred box sat 10.75px down (10.83 on a 3x phone = half a device pixel)
  in every row except the last (no divider), and its edges were smoothed
  across two pixels. Rows (`.ti/.cali/.wri`, `.sp`/`.sheet .opt-row`) are
  now content-box: the divider is added below the 48/46px, box offset is
  exactly 11px (Settings icons 8px) in every row. `.cali.split>label`
  line-height 48px to match. DragReorder sets `boxSizing:border-box` inline
  on a picked-up row (its inline width/height are the outer size) and clears
  it on drop. Text stacked above cards got whole-pixel line heights too
  (`.dtitle` 24, `.hh-title` 30, section titles 14, `.wrt` 18, `.wrd` 16,
  `.dname` 12, `.dnum` 19) so cards start on whole pixels. RULE: anything
  with thin edges (boxes, outlines, icons) must land on a whole pixel —
  give new stacked text an integer px line-height, keep dividers outside
  fixed row heights, and check with getBoundingClientRect: in this 2x
  preview every box top should be a multiple of .5 and its offset in the
  row a whole number.
  Before chasing a "this line is thicker/darker than that one" report from
  a screenshot, check the screenshot's SCALE first: rows are 48px + a
  divider floored to 1 device px = 145 device px apart on the 3x iPhone.
  3.86 report ("the 2 middle stripes are a nuthair thicker or darker"): the
  images came through with rows 132 px apart (~91%, scaled somewhere
  between the phone and here), so every 1-px divider was resampled at a
  different sub-pixel phase — measured with PIL: each line held the same
  total grey (39–43) but split 223/247 on some and 238/229 on others.
  Layout in the app was identical for every row (same element, height,
  border, no layers). Nothing was changed; if it's reported on the LIVE
  screen, ask which screen and whether Display Zoom is on.
  Count badges: none left. The Trash count in Settings (`.ab`/`#ab2`), the
  War Room count on Overview (`.wrb`) and Tasks' per-priority counts
  (`.sl-count`) were unified in 3.17/3.18, then all removed (3.21, 3.29) as
  unnecessary — don't bring them back unasked.
  Skip swipe area (`.sw-act`, 3.42): square on the LEFT (flush with the
  row; the card's own clip rounds it on first/last rows), rounded 12px only
  on the right, toward the sliding row — it was rounded all round, leaving
  white corners on the left.
  Skip icon: ONE arrow (3.29; it was a double arrow) — in a skipped tick
  box (`.cali.skipped` checkbox background) and the swipe action
  (`SKIP_ICON`).
  A ticked TASK box (`.ti`/`.wri` :checked) is the same `--go` green with a
  white tick as a done habit (3.48; it was the ink/black box) — you only see
  it for the moment before the row fades out to the Trash, so "done" looks
  the same everywhere. (`--tick-ink` is now unused by tick boxes.)
  War Room marker (3.31, picked from five mockups): a red TICK BOX (inset
  2px `--war` outline, `--war-bg` fill; unticked only) on `.ti[data-pri=
  "bu"]` and every `.wri`. The red stripe it replaced (inset box-shadow on
  the row) followed each row's radius: one long curved line in Tasks, a
  separate curved stripe per row in Today (each row is its own `.sw`), so
  it could never look the same everywhere. Don't mark rows by their edges.

- `.cali`'s press-grey went through two rounds (2.87, then 2.88 — the
  2.87 approach is superseded, don't resurrect it). First round tried to
  keep `.cali`'s box model as-is (edge inset via a `.calsec>.cali{margin:
  0 -15.5px;padding:0 10px}` hack) and patch around `swipeWrap('h',...)`
  wrapping habit rows in `.sw.h > .sw-row > .cali` when Settings > Today
  > "Skip habits" is ON: scoped the CSS rule to `.calsec>.cali` (direct
  child only) and added a separate `.pressed-row` class on `.sw-row` for
  the wrapped case. That fixed the two reported symptoms (checkbox press
  greying the row; grey not reaching the edges) but still left `.cali`
  laid out differently from Settings' `.opt-row`, and got flagged
  immediately as still visibly misaligned ("the top is not aligning") —
  told directly to stop patching and copy `.opt-row`'s actual layout
  instead of reverse-engineering another fix. `.opt-row` never needs any
  inset hack in the first place because `.opt-group` (its card) carries
  NO padding of its own — `.opt-row` supplies its own `padding:0 14px`
  directly and that alone reaches the card's true edge. `.cali`/`.calsec`
  had the opposite arrangement (card padded, row unpadded, then a
  negative-margin hack to fix it back up) for no real reason. Fixed by
  making `.calsec` match `.opt-group`: `#today-daily .calsec,[id^="dp-"]
  .calsec` padding is now `0` (2.88 still kept a 2px top padding "for the
  gap under the category title" — but the title sits OUTSIDE the card, so
  those 2px were white inside the card above the first row, reported in
  2.89 as "a white strip at the top that isn't grey"; removed), `.cali`
  itself carries `padding:0 14px` directly, and the old `.calsec>.cali`
  margin hack plus
  the `.sw.h`/`.sw-row` margin/padding/`.sw-act` offset overrides are all
  gone outright — with the card unpadded, `.sw.h` is naturally already
  flush, so none of that compensation is needed whether a row is wrapped
  or not. This also means `.cali` is now uniformly the correctly-sized,
  full-bleed element in EVERY case (Today or Daily, Skip habits on or
  off), so the wrapped-vs-unwrapped CSS split from the 2.87 round is
  gone too: one rule, `.cali:not(.locked).pressed-row`, covers all of
  it. The checkbox-exclusion problem itself was real and stays fixed the
  same way regardless of layout — `.cali`'s checkbox is a normal,
  visibly-sized input and genuinely IS the touch target (unlike
  `.switch input`, deliberately `width:0;height:0` so it's never what
  the finger actually lands on), and `:has(input:active)` could not be
  confirmed reliable for excluding a real touch target on-device (only
  testable here via synthetic DOM events, not real `:active` state). The
  `.pressed-row` class is still JS-driven (search "Press feedback for
  habit rows"): a touchstart/touchmove/touchend IIFE that bails out on
  `closest('input')` — the same style of bail-out TAPPABLE already uses
  — and clears on >10px movement so a swipe starting doesn't leave the
  grey stuck. Verified via dispatched TouchEvents (checkbox press never
  adds the class; bar press does and now measures exactly equal to
  `.calsec`'s width in both Today and Daily) plus a visual screenshot.
  Lesson worth keeping: when two structurally-identical widgets
  (`.opt-row`/`.opt-group` vs `.cali`/`.calsec`) end up laid out
  differently for no functional reason, matching the ALREADY-WORKING
  one's actual box model is more reliable than layering CSS specificity
  tricks on top of the divergent one — asked for explicitly here after
  the narrower patch still visibly didn't match. `.sw.t` (tasks) uses
  the same `swipeWrap`/`.sw-row` structure and hasn't been reported
  broken or misaligned, so it was deliberately left as-is; if it ever
  is, this same box-model mismatch is the first thing to check.
  Removing `.calsec`'s horizontal padding in 2.88 also silently left the
  "No habits" placeholder (`.cal-none`, the only non-row child of a
  Daily card) flush against the card's left edge — it had relied on the
  card's padding. Fixed in 2.89 (`.cal-none` carries its own 14px). When
  moving padding from a container onto its rows, check every OTHER kind
  of child that container can hold, not just the rows.
  2.89 — habit rows (`ci()`/`ciEdit()`, class `cali split`) are two
  buttons that between them cover every point of the row, asked for
  explicitly ("one for the tick off where it doesn't get grey and the
  rest of the bar where it does"): `.cali-tick` (a span around the
  checkbox, padding `0 12px 0 14px`, full row height) — a tap anywhere
  in it ticks via `tickZone()` (forwards to `cb.click()` unless the tap
  landed on the checkbox itself, which toggles natively, and does
  nothing in hold-to-complete mode) and never greys; and the label,
  stretched to full height (`align-self:stretch;line-height:47px`,
  line-height rather than flex-centering so its ellipsis keeps working)
  and to the right edge (`padding-right:14px`) — opens the habit and
  greys the whole row. Before this, the 14px left padding, the 12px gap
  and the strips above/below the label text were dead zones that greyed
  the row but did nothing. The press-grey JS bails on
  `closest('input,.cali-tick')`, and Skip's swipe start check uses the
  tick zone's right edge instead of the checkbox's. One-time rows
  (`onceRow`) and tracker rows (`ciTracker`) are NOT split — a one-time
  row's label already ticks it. (Tracker rows became split rows too in
  2.92 — see the dailyItems entry above.)
  Since 2.92 every habit bar that opens a page ends in Settings' right
  arrow (`CALI_CHEV`, a `.cali-chev` span that forwards its tap to the
  label, so it's part of the bar). The
  trailing element carries the row's 14px right edge (label has no right
  padding of its own).
  Regression from the 2.89 split, found in 2.92: `paintCheck` found the
  label with `cb.nextElementSibling` — empty once the checkbox moved into
  `.cali-tick`, so ticked habits silently lost their strike-through for
  three releases. Now `row.querySelector('label')`. When wrapping an
  element in a new container, grep for sibling/parent navigation from it
  (`nextElementSibling`, `previousSibling`, `parentNode`), not just
  selectors.
  Rule since 2.90 (asked for directly): the pressed grey only shows on
  rows that OPEN something (a window/sheet or a page). Habit bars (habit
  page), tracker rows (tracker page), task rows `.ti`/`.wri` (TaskSheet)
  grey; one-time tasks have nothing to open, so neither `.cali[data-once]`
  (Today/Daily, excluded in the press-grey JS) nor `.ti[data-once]`
  (Tasks > Calendar, excluded in the `.ti:active` CSS rule) grey. A NEW
  row type with a press-grey needs the same question asked: does a tap
  open anything? If not, no grey.
  Same rule for Settings-style rows (2.93): an `.opt-row` holding a
  `.switch` does nothing itself (only the switch toggles), so the
  `.opt-row:active` grey is `:not(:has(.switch))`. (A structural `:has()`
  like this is fine; it's `:has(input:active)` — a live touch state —
  that proved unreliable on-device.)
  2.95 — task rows (`.ti`/`.wri`) work like habit rows: two zones split
  at `tickEdge(row)` (a habit's `.cali-tick` right edge, or a task's
  checkbox right edge + 6px). A delegated click on the row's own padding
  ticks (tick zone, not in hold mode) or opens the task (clicks the
  `TaskSheet.open` element) — padding used to be a dead zone. ONE press-
  grey IIFE ("Press grey for task and habit rows") drives `.pressed-row`
  for `.cali/.ti/.wri`: never in the tick zone, never on one-time tasks,
  and only after `PRESS_DELAY` (110ms) with any >10px
  movement cancelling it — so a swipe-to-skip never flashes grey (asked
  for: "a slight delay to the grey… when I start sliding it doesn't come
  but if I hold then it goes grey"); a tap shorter than the delay still
  flashes for `PRESS_TAP_MS`. Skip's swipe-start check uses `tickEdge`
  too. The old `.ti:active:not(:has(input:active))` rule is gone.
  3.30: once a row has turned grey from being HELD (the PRESS_DELAY timer
  fired — `_pressHeld`), that touch can't start a swipe-to-skip any more
  (asked for: "a higher quality feel"); and a starting swipe cancels a
  pending grey (`_pressCancel`), so no grey appears mid-swipe.
  Press-grey timing for EVERY greying element is one CSS block ("Press grey
  timing"): fade in .2s on the pressed state (`:active`/`.pressed-row`),
  and on the resting state `.4s` fade-out after a `.15s` linger — a
  transition takes the timing of the state it's going TO, which is what
  makes the linger possible even for plain `:active`. New greying
  elements need adding to both selector lists there.
  2.98 — Settings-style rows (`.opt-row`, not switch rows) moved onto the
  same JS `.pressed-row` IIFE, asked for as "the slide and grey animation
  in Today is perfect, make Settings the same". The page slide itself was
  already identical (both go through navForward, 280ms; page renders
  measured <1ms either way) — the felt difference was the grey: plain
  `:active` starts instantly and starts fading the moment the finger
  lifts, i.e. exactly when the slide begins, so a quick tap never reached
  full grey; the JS version holds a full flash for PRESS_TAP_MS into the
  slide. When two things "feel" different but share their animation
  code, compare what runs AROUND the animation before touching it.
  3.2 — "some Settings rows don't go grey": every row matched the press
  selector; the misses were rows whose tap REDRAWS their own list
  (Appearance Light/Dark/System re-render via renderAppearance, "Reset
  skipped tasks" via renderSettings) — TAPPABLE's click runs on touchend,
  the row element with `.pressed-row` is replaced by a fresh copy, and the
  grey goes with it. Fix (generic, in the press IIFE): 50ms after
  touchend, if the pressed row is detached, the row now at the touch point
  gets the grey — only if it has the same `onclick` (so a different row
  moving into the spot, e.g. after a Trash restore, doesn't flash); a row
  that was already fully grey is re-greyed instantly (`.press-now` =
  transition:none) and then fades out. Also: rows holding a dropdown
  (`.dsel-wrap`: Language, Day starts at, the Task window's Priority/
  Project…) no longer grey at all, by request — like switch rows, the
  control is the dropdown, not the row. Selector is `PRESS_ROWS`. RULE
  (4.58): a row whose tap opens a DROPDOWN (DSel) never greys — only rows
  that open a window or a page do; a new dropdown row needs excluding from
  PRESS_ROWS (then TAPPABLE clicks it on touchend, which is fine).
  To find which rows "don't do X", enumerate them all and test each
  (`.click()` with navigation/dialogs stubbed, then check
  `document.body.contains(row)`) instead of guessing from one.
  3.5 — the same thing again, on rows that NAVIGATE: opening Today/
  Overview/Statistics from Settings runs `_renderPage` -> renderSettings(),
  which rebuilt the Settings list itself too, replacing the tapped row
  while the new page slid in over the touch point (so the point-based
  carry-over couldn't find the copy). Root fix: renderSettings writes its
  three list containers through `setHTML(id,html)`, which only touches
  the DOM when the HTML changed — unchanged rows survive. The carry-over
  also now finds the copy by `onclick` anywhere (preferring the one under
  the finger, else only if it's the single match). Any render function
  that runs on navigation and rebuilds the page you're LEAVING will cause
  this; prefer setHTML-style "only if changed" writes there.
  4.43 — Overview's project cards (`.acard`) greyed through plain
  `:active`, i.e. instantly, also when a scroll started on one ("it should
  only go grey when I intend to click it… we have this already for the
  bars"). `.acard` is now in PRESS_ROWS (the JS grey: PRESS_DELAY, any
  >10px move cancels) with `.acard.pressed-row` CSS (minimal layout: the
  icon dims instead, `.acard.pressed-row .aico`); being in PRESS_ROWS with
  an onclick also means TAPPABLE leaves its tap to the native click.
  Preview note: with the Browser pane hidden, transitions don't advance —
  a computed colour reads the START value; check with transition:none.
  3.10 — "the grey in Settings still feels a touch weaker than Today's":
  color, fade timings and slide were measured identical. The real
  difference was WHO clicks: Today's rows open on the browser's own click,
  which comes a moment after touchend, so the grey gets a head start before
  the slide; Settings' `.opt-row`s were clicked by TAPPABLE synchronously
  inside touchend, so the slide started in the same frame as the grey.
  Rows that grey (`PRESS_ROWS` with an onclick) are now left to the native
  click (TAPPABLE skips them), same path as Today by construction. The
  carry-over now waits for that click (capture listener, 300ms fallback)
  instead of a fixed 50ms. When two things "feel" different but measure
  the same, compare which code path triggers them, not just the timings.

- Stats/habit-detail progress ring (`renderPieChart`): fully round ends
  (`stroke-linecap="round"`) were called cheap-looking, flat ends (2.89)
  too spiky, and a gap between done and skipped (2.90) disliked too. Now
  (2.91): segments are filled paths (`ringSegment(f0,f1,col,rs,re)`), only
  the ring's two OUTER ends are rounded by `RING_CORNER` (2.5 = a quarter
  of the ring's 10-unit thickness), and done→skipped is a flat cut with
  no gap, "like the stacked bars in the bar chart". The skipped segment is
  drawn first and reaches a hair (EPS) under the green where they meet
  (and under green's start at 100%) so two shapes sharing an edge don't
  show an anti-aliasing seam. A stroke can only do sharp or fully round
  ends, hence the path. The corner radius shrinks on very short segments
  so corners never overlap (1% still renders as a sliver); a single color
  at 100% is a plain closed ring. Side benefit over round caps: the arc
  length is exact.

- Adding things on a project page (2.91): the header "+" (`TabPlus.tap`)
  opens a slide-up window instead of revealing an inline bar under the
  list — asked for as "a full new window". Tasks: the same Task window
  used for editing, `TaskSheet.openNew(pid)` (key stays null until Save,
  which calls `DB.addTask` then `updateTask` for notes). Trackers:
  `TrackerAddSheet` (title = tracker name, unit shown inside the field).
  Enter saves in both. The old inline bars (`addwrap-`, `trk-addwrap-`,
  priority pills `.pri-row/.pri-pill`, `selPri`, `A.addTask`,
  `.trk-addinp`) were removed outright; `.addrow/.addinp/.addbtn` stay
  because Daily's category sheet still uses them. The Task window has no
  Project row since 3.73 ("I'm never gonna move a task to another project";
  TaskSheet.moveToPid/setProject and DB.moveTask were removed), so a task
  always stays in its project. It hides
  its Priority row (and the then-empty card) when the project is a List, in both add
  and edit mode — List projects don't sort by priority.
  (4.13 layout below is SUPERSEDED by the 4.44 edit windows — see EDIT
  WINDOWS: the name is a big title, Priority is a normal row in a card.)
  4.13 layout (asked for: "the title also in a white widget, the prio on
  the same level, small, on the right"): `.ts-head` = the name input as a
  white 48px widget (17/700) + `#task-sheet-rows.ts-pri`, a small white
  card holding only the priority dropdown (no "Priority" label; hidden
  for Lists, then the name is full width). Notes box min-height 26vh (was
  34vh). While typing in a notes box, the keyboard code's `reveal()` keeps
  the CARET's line (`_caretBottom(ta)`: a hidden mirror div with the same
  box + text up to selectionEnd) 16px above the keyboard; before it only
  kept the box's first 88px in view (KbFit.end), so typing ran under the
  keyboard once the box grew. The autosize's style change reaches `sync`
  through the sheet's MutationObserver, so every typed line re-checks.
  Verified with visualViewport.height overridden to 54% of the screen.
  3.9 — that change broke "+" on every project created before project
  types existed: those have NO `type` saved (everything else treats that
  as a to-do list), and TabPlus required `type==='todo'||'list'`, so they
  fell through to Overview's "Category / Project" choice. `DB._migrate`
  now sets `type:'todo'` on untyped projects (not the Daily project), and
  TabPlus opens the Task window for anything that isn't a tracker. Real
  data is older than the preview's blank data — when a new check keys on
  a field, ask whether old saves have that field at all.

- The update screen (`UpdateOverlay`) counts as an open overlay
  (`_overlayCount`, `_lockBodyScroll`) since 2.91 — it wasn't a
  `.sheet-overlay`, so the page behind it could be scrolled while it
  downloaded. Any other full-screen, non-sheet overlay needs the same.

- Overview minimal layout (3.69, Menu > Overview > "Minimal layout",
  `settings.overviewMinimal`, default off — "so I still have access to the
  old version"): renderGrids toggles `#p-overview.ov-min`; CSS drops the
  card background and the count line (`.acnt`), four columns, 60px icons,
  name under the icon — like a phone home screen. (Project emoji size, 4.9,
  "a bit bigger compared to the square": 32px in the normal 58px `.aico`,
  33px in the minimal 60px one — were 27/28px.) Tiles use
  `solidTintStyle()` (the tint blended opaque over the card colour) there,
  because the see-through tintStyle looked muddy on the grey page. Press
  dims the icon instead of greying a card; a dragged project gets its
  shadow on the icon (`.acard.dragging` box-shadow is turned off). The War
  Room card and category titles are unchanged.
  3.70: each tile has a thin outline. 0.34px (1 device px, ink) was "I
  can't see it"; 0.67px (2 device px, 3.71) looked thicker at the round
  corners than along the sides — the border IS one width all round, but
  the screen smooths a curve across neighbouring pixels, and a very thin
  dark line smoothed that way reads heavier. 3.78: 1px (3 device px on an
  iPhone, a whole CSS px) in the project's own colour at full strength
  (inline `border-color` from `solidTintStyle`; the tile is its pastel),
  which makes that effect much smaller. If corners are reported heavier
  again, that's anti-aliasing, not uneven geometry — a thicker or lighter
  line is the lever, not the radius.
  3.80: the ring is an `::after` overlay on top of the tile (inset 0, 1px,
  `--ring` from solidTintStyle, radius inherit), not the tile's border. As
  a border, a project PHOTO sat inside it (58px, `border-radius:inherit` =
  the outer 15px) — rounder than the border's 14px inner curve, so a light
  gap showed in every corner ("the ring doesn't align with the picture in
  the corner"). Now the photo fills the whole tile and the ring covers its
  edge. Any future outline over content that must meet it exactly: draw it
  on top, don't wrap the content in a border.
  `fitMinimalGrid()` (after renderGrids, and on resize) sets the four
  columns to a whole, even number of px plus a whole-px left margin, so
  tiles start on whole pixels (1fr columns were 78.25px → outline between
  pixels, soft/uneven); the minimal `.acard` has no border (the normal
  card's invisible 1.5px border offset the tile by half a pixel).
- Overview project tiles in DARK mode (4.21, "a nuthair brighter"): the
  colour at `TILE_DARK_A` 0x36 (21%) — `tintStyle(col,true)` for the
  normal tile and `solidTintStyle` for the minimal one; project badges in
  task rows keep `tintStyle(col)` at 0x2e (18%). Light mode unchanged.
- Project cards on Overview (`.acard`) don't scale down on press (removed
  `.acard:active{transform:scale(.95)}`, 2.91) — only the grey press
  color remains. Dragging still scales up via `.dragging`.

- Dates next to page titles look the same everywhere (2.91): Today's
  `#tlbl` and Daily's `#wlbl` are both `.tlbl` (13/500 grey), right of the
  title, format `toLocaleDateString('de-CH',{weekday:'short',day:
  'numeric',month:'short'})`. Daily's title row is `.hh-titlerow` (title
  button + date); its date follows the selected day (`updWL`). The two
  TITLES still differ by design system (Today is a tab page, 20px; Daily
  a pushed page, 26px).

- DAY BAR + DAY PICKER (4.66, picked on https://claude.ai/artifact/D3GZz8TpJMcksi1zJytPtx
  — "align the selected day with the other places I can select like the
  days for a habit… how today looks when another day is selected"; after
  B/B3/B4 the user said "outline a bit thinner" and rejected every today
  marker (dot, blue letters, blue outline, green), then chose "T1 but with
  a very thin black outline of today"): a Habits project's day strip
  `.dpill.sel` = `--blue-tint` fill, 1.67px `--blue` BORDER (5 device px on
  a 3x phone; 1.5 on this 2x preview), blue letters/date; `.dpill.today`
  (not picked) = white like the rest + 1px `--ink` border; picked today =
  the blue. Each state sets border + padding to the same 9px/8px (today
  1px + 8/7, picked 1.67 + 7.33/6.33), so every pill stays 46x52 —
  measured. The habit window's picked days (`.type-grid.days
  .type-btn.active`, `.sh-days-row`) = the same blue fill + 1.67px blue
  border (was full --ink since 2.89). The old green today pill and the
  theme-specific today/sel rules above the design block were deleted. Keep
  the options page for re-picks.

- Statistics (2.99) is laid out like a Settings page: `#p-stats` has the
  `.sp` class (Settings row sizing), `.sl` section labels, 14px between
  cards; best/worst are one-line `.opt-row`s in an `.opt-group` with an
  `.opt-ico` (green triangle up / red triangle down since 3.0 — trend
  lines were too busy), score and arrow
  (`Stats.habitRow`), tapping opens the habit page (`HabitDetail.open`,
  origin 'stats') or a tracked project's page (`_trackerOrigin='stats'`);
  back and swipe-back return to Statistics via `_backTarget`, and
  `TabBar.current` keeps the Stats tab lit on both (also lights Today for
  a tracker opened from Today, which used to light Overview). White cards
  (`.calsec`) have no border anywhere now — Statistics, habit pages and
  tracker pages still carried an invisible 1.5px one. Stat text uses
  `.stat-note` (paragraph role 13/500 grey) and `.stat-num` (32/700, like
  a tracker's value) on Statistics, habit pages and tracker pages alike.
  The "One-time tasks" section (average completed per day, from
  `DB.data.archived` entries' `dateISO`) was removed from Statistics in
  3.1 "for now" — markup, render code and `oneTimeTaskStats()` all went
  (see commit history to bring it back). `dateISO` is still recorded on
  every completion, so the history is intact if it returns.
  Empty states (3.24): right after a statistics reset every habit starts
  today and today only counts once ticked, so nothing is scored yet —
  that used to show "No scheduled habits yet." (ring, best, worst), which
  read as if the habits were gone. `Stats.emptyText()` says "No data yet"
  when scheduled habits exist, and keeps "No scheduled habits yet." only
  when there are none.

- Back navigation (3.7) follows real history: `Nav.go` pushes the page
  you're leaving onto `Nav.stack`; `_backTarget()` returns the last entry
  that still exists (skipping e.g. a deleted project); arriving back —
  via navBack or the swipe-back gesture — calls `_popTo(target)`;
  `TabBar.go` (switching tabs) clears it. `TabBar.current()` lights the tab
  the history started on (`Nav.stack[0]`). The older fixed rules
  (SETTINGS_SUBPAGES -> Settings, HabitDetail.origin, _projFromDaily/
  _trackerOrigin, default Overview) remain only as a fallback when there's
  no history (e.g. right after the app reopens). Asked for as "always go
  back to the page before" — e.g. Settings > Overview > Edit layout used to
  jump back to Settings. New navigation should go through `Nav.go` (not
  navForward directly) or it won't be in the history.

- The edge swipe-back (touchstart in its IIFE) does nothing while any
  slide-up or pop-up is open (`_overlayCount>0`, 3.73 — it used to slide the
  page behind an open sheet while the sheet was being pulled closed), and
  never starts on a chart (`.zchart`, which scrolls sideways itself).
- Page slides (3.6), after "holding a Settings row long then letting go
  makes the slide stutter; Today is fine": (1) nothing prevented a second
  navForward/navBack while a slide ran — two slide loops each rewrite the
  pages' transforms every frame and fight. `_slideStart()` now ignores a
  navigation while one is running (guard self-expires after 700ms so it
  can't block for good; `Nav.go` doesn't record a skipped one), and
  `_slideEnd()` releases it. (2) the status-bar blur (backdrop-filter +
  mask) re-blurs whatever moves under it every frame — heavy on iOS — and
  a long hold that drifts a few px (still a tap: TAPPABLE's threshold is
  10px) scrolls the scrollable Settings page just enough to switch it on
  as the slide starts; Today is usually too short to scroll. `body.sliding`
  now hides the blur (display:none) for the whole slide, and `_slideEnd`
  settles its `.on` state from the final scroll position before showing it
  again (no fade flash). Which of the two caused the reported stutter
  can't be told from the preview; both are fixed. The interactive
  swipe-back runs its own `_slideUnit` and isn't guarded.
  4.10 REVERSED part (2), with phone screenshots: swiping back into a
  scrolled Overview showed the cards sharp under the clock and the blur
  only popped in after the swipe ("unclean and looks cheap… it should
  always be there"). `body.sliding` and its display:none are gone;
  `_blurDuring(a,b)` turns the blur on at the START of navBack and of the
  swipe-back when either page has content under the status bar
  (scrollTop>4 — the target's restored scroll counts); every end (done,
  or a cancelled swipe snapping back) runs `_syncBlur()`. navForward needs
  nothing: the leaving page's state already holds, the new page starts at
  the top. Not "always on" at rest on purpose: over a flat page the dark
  tint rgba(26,25,23,.35) + saturate(180%) on #1f2937 would draw a visible
  band. If the 3.6 stutter comes back, the blur during slides is the
  suspect — but the user chose the blur being there.

- Page-open/close slide (`navForward`/`navBack`, via `_slideUnit`) was
  160ms forward / 180ms back — reported as feeling too quick, wanted
  slower and more graceful. Both bumped to 280ms, then 320ms in 3.8
  (`SLIDE_MS`, "a tiny bit slower") (same ease-out-cubic
  curve, untouched). Deliberately left the swipe-back gesture's own
  `_slideUnit` calls (the 120ms ones, for the interactive drag-release
  snap) alone — those are driven by the finger leaving the screen, not a
  tap, and the request was specifically about tapping into/out of a page.

- A tracker-linked Daily item (`ciTracker()`) renders on BOTH Today and
  Daily now (since 2.53), sharing one function — but `_projFromDaily`
  (set right before navigating to the tracker's project page, so back
  knows to return to Habits instead of Overview) only ever pointed at
  Habits, regardless of which page the tap actually came from. Tapping a
  tracked habit on TODAY and swiping back landed on Habits/Daily instead
  of Today. Fixed with a second variable, `_trackerOrigin` ('today' or
  'habits', derived from `ciTracker`'s existing `editable` flag — true
  only when rendered by Daily), read by `_backTarget()` instead of the
  hardcoded 'habits'. Any future page that both renders a tracker link
  AND isn't Today or Daily needs to set this explicitly too, the same
  way `HabitDetail.origin` already tracks it for the habit detail page.

- DELETED HABITS IN STATISTICS (4.29, "if it gets deleted it looks like the
  habit was never done… a setting under Statistics… a list of active and
  deleted habits included in the stats, where I can remove deleted ones"):
  Statistics used to count only `dailyItems`, so deleting a habit
  recalculated every past day without it. Now Menu > Statistics > Deleted
  habits > "Keep in statistics" (`settings.keepDeletedHabits`, default ON):
  `DB.deleteDailyItem` (every habit delete path: the habit window, deleting
  or resetting a Habits project) first calls `_endHabit` — a COPY of the
  item goes to `DB.data.endedHabits` with `ended` (first day it no longer
  counts: today, or tomorrow if it was already done today; nothing kept for
  a habit made today and not done) and `name`; the habit still goes to the
  Trash as before, and its ticks were never deleted (same id). Statistics
  reads `statsHabits()` (dailyItems + endedHabits whose tracker still
  exists) and `habitCountsOn(it,ds)` (created ≤ ds < ended): the ring
  (`aggHabitConsistency`), the chart (`chartSource(null)`/`_sumDays`) and
  the perfect streak; `habitConsistency` honours `ended`. Best/worst stay
  live habits only (my call: you can't act on a deleted one). Restoring the
  habit from the Trash drops its copy; "Reset all statistics" empties
  endedHabits; a tracker project's deletion removes its link habit without
  keeping it (its values went with the tracker). New widget `habits`
  (STAT_WIDGETS, last): live habits in Overview order (score like best/
  worst, project name under it with 2+ Habits projects, tap = page), then
  "Deleted" rows (date range, all-time score, `.sh-x` → Alert → 
  `DB.dropEndedHabit`). `.sh-x` is in TAPPABLE (else the row swallowed the
  tap — the .switch/.dsel-real lesson), and `.sh-ended` rows are out of
  PRESS_ROWS (they open nothing). Tested: past chart columns identical
  before/after a delete, finger-style tap on ×, restore, setting off,
  export keeps endedHabits.
- 4.30 defaults: Best score / Worst score start OFF (`DEFAULT_SETTINGS.
  statsHidden:['best','worst']`; new installs and Reset settings; stored
  settings untouched). Like holdToComplete in 4.15, `A.importData` sets
  statsHidden back to [] for an export older than 'Beta 4.30' that has no
  statsHidden key (exports drop defaults). A Habits project's "+" window
  is "Add habit" with "Habit" / "Add a tracker" (was "Add task":
  "Repeating task" / "Track a project" — "a repeating task is just a
  habit"). Code names (startRepeatingTask, startTrackerHabit) unchanged.
- DRAG = "C2" EVERYWHERE (4.40, picked from a tappable demo artifact —
  https://claude.ai/artifact/E5DzY4WkzQpEssycHcNeDZ, presets A–D, then C1–C4,
  then C2 + stripes; the user chose plain C2): ONE DragReorder behaviour for
  tasks (Tasks tab, project pages, List view), habits, Overview projects and
  categories, and the Edit layout pages. Hold DRAG_HOLD_MS (900) → the item
  lifts: `.dragging` = scale 1.04 + shadow 0 12px 28px, always WHITE. A
  placeholder holding a FAINT COPY of it (`.drag-ghost`, a clone with ids/
  onclick/data-key/-id/-pid/-cat/-k stripped, `inert`, opacity .28 — .4 in
  Overview's grid) moves through the list where it will land; everything
  else slides (FLIP, DRAG_ANIM .22s cubic-bezier(.2,.8,.2,1)), in its own
  group AND in every other one (opts.cross) — no more blue line
  (`lineAcross`, `_aim`, `.drop-line`, `_target` are gone: the titles below
  a group now glide with it instead of staying put, which the user accepted
  by choosing C2). `opts.cards` = groups whose height animates (Tasks tab's
  priority cards, Edit layout's cards). Lists: the lifted item only moves up
  and down, and its LEADING EDGE decides (85% of its height going down, 15%
  going up, vs the other items' middles; `_layoutRect` ignores a running
  FLIP offset); grids: the CELL nearest the finger, the faint copy's own
  cell included — the copy moves INTO it (4.49; before, "the side of the
  nearest item" with positions measured while the copy held a cell put it
  in the wrong row at the edges: before a row's first item = the end of the
  row above, and it stuck there — "far left shows it far right in the row
  above"; reproduced and checked with finger-style touches, normal and
  minimal layout); coming from another group, past the middle of its last
  item = after it. 130ms pause after each
  move (`_retry` re-checks). Letting go glides it into the copy's spot
  (`.drag-landing`, 230ms) THEN onDrop runs (it's later than before — onDrop
  used to run inside touchend). The old `_swap`/`_hitList`/`_hitCross`/
  `_lastSwapWith` code is gone.
  GREY ("the grey is only meant if I click, not hold… after holding make it
  white and go into drag mode"): the lifted item kept its press grey for the
  whole drag (the press IIFE's `.pressed-row`, `.acard:active`). Now
  DRAG_WHITE_MS (250) before the lift `_whiten` adds `.press-lift` (white,
  .2s fade) to the item (or the `.cali` inside a habit's `.sw`), `_begin`
  calls `_pressCancel()` (no flash on release), and CSS keeps anything
  `.dragging/.drag-landing/.press-lift` white with !important (the minimal
  Overview tile stays transparent and its icon undimmed). Measured with
  finger-style touches: grey at 300ms, white at 750ms, lifted white at 1s.
  Empty groups opening as slots (bodyClass) used to push the list down at
  pickup while the lifted item stayed put (very visible with the copy):
  `_keepStill(y0)` scrolls the page along for 320ms so the copy stays where
  the item was (works whenever the page can scroll; measured 0px shift).
  1.1.5 ("scrolling when dragging a project around is bugged"): it also
  followed the copy's OWN first moves — a drag started within 320ms of the
  lift scrolled the whole page so the copy stayed put (measured 400 → 135
  in 60ms); it now stops at the first move (`_lastMoveAt>=t0`). Same
  release: `_edgeScroll`'s top zone starts under the status bar
  (`KbFit.safeTop()` + 70px) — measured from the page's top (0, behind the
  clock), an iPhone left ~11px of it below the notch, so dragging up barely
  scrolled. Tested with finger-style touches and rAF forced to setTimeout
  (this preview runs no frames during a script) and safeTop faked to 59.
  A drag whose item was redrawn away resets itself on the next touch
  (`_reset`), so a re-render mid-drag can't block dragging for good.
  EDIT LAYOUT PAGES: up/down arrows replaced by a handle (`EL_GRIP`, three
  lines, `.el-grip`, touch-action:none) on the right of every row — the
  handle starts the drag at once (`opts.grip`: touchstart is non-passive and
  preventDefault()ed only on the grip), holding the row works too.
  `orderCard(list)` + `wireOrderCard(card,fn)` (Today → A.orderTodaySections,
  Statistics → A.orderStatWidgets, which keeps turned-off widgets in their
  slots). Overview's Edit layout: `.el-block[data-cat]` per category (title
  + `.el-card`, category row `.el-catrow` with delete + handle); a category
  row drags its whole block (DB.reorderCategories); a project row
  (`.el-projrow`) moves inside its card or into another, incl. an always-
  shown "No category" card (faint empty card when it has none) →
  DB.setProjectGroups. `wireEditLayoutDrag` wires #el-content once. Gone:
  A.moveCat/moveProj/moveTodaySection/moveStatWidget, DB.moveCategory/
  moveProject. A legacy 'habits' entry row has no handle/delete.
  Tested in the preview with finger-style touches (Touch on
  elementFromPoint): Tasks tab High → Medium (saved bp, right spot), habits,
  Overview Work → Personal, Edit layout project → No category and category
  reorder via handle (instant), Today/Stats layouts, project page badge
  switching to the passed task's priority. Not testable here: the real feel
  of the lift/slide on the phone. Testing note: a simulated finger parked
  near the screen edge keeps the auto-scroll going — park it mid-screen.
- DRAG ACROSS PRIORITIES (4.33 — the mechanics below were replaced by the
  C2 drag in 4.40, see above; priorities still change by dragging, "move tasks not only in the order of one
  prio but also change the prio itself… drag them wherever I want"),
  replacing 4.27's "a task can't leave its priority":
  Tasks view = ONE cross-mode DragReorder on `#lockedin-list`
  (`wireTasksDrag`, wired once — the List/Calendar views share the
  container, so handle/item = `.card-list[data-pri]>.ti`). renderLockedIn
  draws ALL four priorities; an empty one is `.sl.zone-empty` (display:none)
  + `.card-list.zone-empty` (0 height, `overflow:visible` — a clipping box
  stops margins collapsing through it: it pushed the first title down 16px)
  and opens while `body.task-drag` (48px faint slot, title shown). Measured:
  layout identical to no-slot for an empty top/middle/end priority. The drop
  card's data-pri is the new priority. Project page (one card, badges):
  no `same` constraint; DragReorder `opts.onPlace(el,ph,rowCrossed)` (new
  hook, called after every placeholder move, both modes) sets the lifted
  row's data-pri + badge to the last row it crossed — that's its new
  priority. `DB.dragTask(pid,key,pri|null,before,after,'all'|'proj')`: a
  changed priority goes through `_placeTask` (both orders, bottom/top per
  setting), then `moveTask` puts it at the drop spot in the dragged order.
  `_hitCross` in list mode: only up/down counts, a row in ANOTHER group
  counts over its whole height, above/below by vertical half (grid mode
  unchanged — Overview tested). List view keeps `same:'data-pid'`. CSS
  `.ti:has(+.ti.dragging:last-child)` drops the divider above a lifted last
  row (the floating row stays a DOM child — the row above looked unfinished).
- STABLE TITLES WHILE DRAGGING (4.34 — SUPERSEDED by C2 in 4.40: no line,
  every priority makes room and titles glide; kept for the history, "when I drag tasks across prios the
  title of the prio moves, it should be stable"): the Tasks view's
  DragReorder has `opts.lineAcross`. Inside its own card the gap moves and
  rows make room as before; over ANOTHER card `_aim(parent,before,it)` only
  sets `DragReorder._target` and shows a fixed `.drop-line` (blue, at the
  insertion point, appended to body — it draws over the lifted row, which
  always covers the drop spot); the gap stays home, so no card changes height. `_end` drops el at
  the target (or at the gap when back home). onPlace reads the target card
  for the War Room red box. Second cause of movement, also in every list
  drag before: a row's 0.5px divider sits OUTSIDE its 48px and the last row
  has none, but the gap copied the lifted row's full height — so a gap
  moved to/from the end changed the card by ±0.5px. Now a gap in a
  `.card-list` is the row's height without its divider, and CSS gives it
  the divider like a row (`.drag-placeholder` border-bottom 0.5px
  transparent, none when last or only followed by the lifted row). Measured:
  every title identical to 0.01px at every step (first/middle/last row,
  to top/bottom/another card). 4.34 also ringed the target card in blue
  (`.drop-into`) — removed in 4.35 ("the whole widget has blue lines
  everywhere"); only the drop line is left. Empty priorities still OPEN as slots when a
  drag starts (a one-time shift if one is empty) — offered alternative:
  always show empty priorities.
- 4.32: (1) edge auto-scroll for EVERY DragReorder drag ("when I move it
  to the top or bottom of the screen it should start scrolling"):
  `_move` stores `_lastT`, calls `_hit()` (cross → `_hitCross`, else the
  old list/grid test, now `_hitList`) and `_edgeScroll()`, whose rAF loop
  re-runs `_hit()` while the page moves under a still finger. Tasks tab,
  project pages, List view, Habits panels and Overview categories all get
  it (projects already had it since 4.22). Tested: 25 tasks, drag to the
  bottom edge → page scrolls to the end, task lands last; and back up.
  (2) `_sumDays` counts days AFTER today as scheduled only ("the current
  month and week bar only include the past days, not the future days in
  that period"): the current week/month's grey bar = everything due in
  it, green = done so far. Day columns never reach the future anyway.
- Chart bar corners scale with the bar (4.29, "when the bars are really
  thin the top is basically a half circle"): ZChart `rx=min(4,bw*0.28)`
  (was min(4,bw/2)) — identical at the 14-day view (bw 14.5 → 4) and wider;
  45-day bars (4.5 wide) get 1.2 instead of 2.25. Tracker bar chart
  `r=min(3,bw/6,h/2)` (a full 18-wide bar keeps 3).
- PROJECT PAGE HEADER (4.54, "B1" from https://claude.ai/artifact/X3HTEt4LwewjuQzFvXVK6t —
  D1–D3 description only, B1–B5 icon + description; the user first said B2,
  then "b1 for now", so keep that page for a later re-pick): `#ph-<pid>`
  built by `projHeadHTML(pid)` in buildProjPages = `.ph-row` (48px `.ph-ico`
  tile — the Overview tile: tintStyle(col,true) + iconOrPhoto — and the
  `.hh-title-btn`, both → editProjPage) + the tracker days line `#hsub-<pid>`
  + `.ph-desc` (grey 13/18, 3-line clamp, tap toggles `.open`, pre-wrap).
  `refreshProjHead(pid)` redraws it (only when its HTML changed; refills a
  tracker's days line via renderTracker) — called by SheetEditor.save
  (replaced the old `.dico/.dsub` inline updates; `.dico` stays display:none
  CSS for other pages) and by _renderPage on every visit, since the tile's
  tint is JS-picked for light/dark and a theme change redraws nothing.
  Habits pages (#p-habits) were NOT changed. Testing note: a "null .style"
  error in _slideUnit after hand-hiding pages in the preview is my test
  (no `.page.active` left), not the app.
- EDIT WINDOWS (4.44, style "C · Header", picked from a suggestions page
  with A/B/C mockups — https://claude.ai/artifact/GAMky7fND1HABuT7vkimBX;
  asked: "align all edit tabs design wise… compress… so it doesn't look this
  cheap… tracker and habit edit as well as every other"): every window
  that edits something is `.sheet.sh-win`: InputSheet, project (new/edit,
  every type incl. Habits and tracker projects), habit (normal, tracker,
  temporary), Calendar, task, tracker entry (TrackerAddSheet) and a day's
  value (TrackerDaySheet). Layout: `.sh-bar` = centred `.sh-bar-t` title
  (only for NEW things — "New project", "New task", "New habit",
  "Temporary habit", "Add a tracker", "Calendar" — and number windows: the
  tracker's name; empty when editing) + `.sh-save` (blue Save/OK, top
  right, in TAPPABLE like .sheet-save was). No Save row at the bottom any
  more. `.sh-hero`: the name as a big borderless title (`.sh-name`, 24/700)
  and a grey line under it (`.sh-sub`: description, or a task's notes
  `.sh-notes` min 120px; textareas grow via `_shGrow`/TaskSheet.autosize;
  since 4.52 a description — project too, it was a one-line input — shows
  up to 5 lines (`.sh-sub:not(.sh-notes)` max-height 105px, `_shGrow` turns
  on scrolling past it): "so I can actually read what I wrote").
  A project's hero is centred with a 76px icon tile (`.sh-ico`
  #sheet-ico-tile, coloured by updateColorField like the Overview card):
  the emoji input fills it; a photo (`#sheet-photo-preview`) covers it;
  the small round `.sh-ico-btn` = pick a photo, or with one a DSel menu
  Change photo / Remove photo (red, `cls:'danger'`). Then `.opt-group`
  cards of Menu rows, the same in every window: Type/Category (new
  project), Unit (`.sh-rin`, right-aligned input — editable when editing a
  tracker too, saved to p.unit, new in 4.44), Goal (+ `.sh-unit`), Color
  (row with the swatch + chevron → ColorPicker; since 4.46 the swatch is a
  20px rounded square, radius 5 = the picker's quarter corner, and the
  colour NAME is gone — "a square color icon… its round rn… and without
  the text"; the name is only its aria-label now), Bar chart / Moving
  average, Days (`.sh-days-row`, the chips inside a row), Name per day,
  Start/End, Date, Priority; a red `.btn-row.danger` Delete row last.
  A tracker habit's name line is just "📈 Name" (no "Tracking:"). Number
  windows: `.sh-val` = the value 48/700 centred, its width measured with a
  canvas (`_shFitVal`) so the unit (`.sh-val-u`) sits right after it, goal
  note under it (TrackerAddSheet shows the linked habit's goal too). A tap
  on a field row's label focuses its field (date: showPicker) — a document
  click listener, since TAPPABLE clicks the row. Field rows don't grey
  (PRESS_ROWS `:not(:has(.sh-rin))`, `:not(.sh-days-row)`). A card whose
  last row(s) are display:none drops the divider of the last shown row
  (`:has(+.opt-row[style*="none"]:last-child)` rule). A new Calendar task
  starts on today. Fixed with it: a NEW habit's description was never
  saved (only on edit). Element ids all kept, so the JS is mostly
  unchanged; gone: .ts-head/.ts-title/.ts-pri, the .color-field box,
  .trk-add-row/.trk-add-unit, sheet-photo-btn-label/-remove-row. A NEW
  edit window: same structure (sh-win, sh-bar, sh-hero, opt-group rows).
  Not converted (not edit windows): What's New, Export, calendar import,
  templates, category/colour pickers, AddChoice.
- TEMPORARY HABITS (4.43, "a third option for the + in habits… all the
  exact same function as a normal habit, but I can set a start and end
  date"): Habits "+" → Habit / Temporary habit / Add a tracker
  (`A.startTempHabit` → `DailyItemSheet.open(cat,null,null,true)`). A
  temporary habit is a normal dailyItems entry with `created` = its START
  (the existing "counts from" date — so it's hidden before it and stats
  start there for free) and `until` = its LAST day (inclusive). NOT
  `ended`: that marks deleted habits kept in Statistics (the Habits
  widget lists anything with `ended` under "Deleted"). One check for "is
  this habit on day ds": `habitActive(it,ds)` (created ≤ ds ≤ until);
  `habitCountsOn` = habitActive + ended. Used by: Today (renderToday),
  the project's day panels (buildPanels), Overview's Habits card count,
  the checkbox guard, TrackerDaySheet, habitConsistency, habitStreaks,
  chartSource's per-habit scheduled days, _sumDays/perfect streak (via
  habitCountsOn). A NEW place that shows or counts a habit on a day must
  use it. The window shows Start/End date fields (`#daily-item-dates`,
  `showDates`/`readDates`, swapped into order) for a new temporary habit
  (defaults: today → +29 days) and when editing one (`it.until` set);
  normal habits never show them. The habit page's days line is
  `habitWhen(it)` ("Every day · 9 Oct – 13 Oct"). Tested: on exactly its
  days in Today, panels, score (3 days so far), edit window round trip.
- YEARLY HABITS (1.1.15, asked how to do birthdays; own type offered, the user
  chose "habits… die einmal im jahr kommen. Und man kann das datum selber
  bestimmen"): a Habits project's "+" → Yearly habit (`A.startYearlyHabit` →
  `DailyItemSheet.open(cat,null,null,false,true)`). `it.yearly` = 'MM-DD',
  `it.days` = [] (released versions without it just don't show the habit).
  `dueOn` handles it (via `schedOn`), so Today, the day panels, scores and
  charts follow; `yearlyDs(md,y)` (29 Feb → the 28th in other years),
  `yearlyNext(md)` = the next date from today. NEVER test `it.days.length`
  for "has a schedule": use `habitHasDays(it)`. The date's history sits in
  daysHist ({ds,days:[],yearly}), written by `setHabitDays(it,days,yearly)` —
  changing the date only counts from then on. Score over all time (title
  "All time"), streak looks back 20 years; not in best/worst. Window: two
  dropdown rows, Month and Day (`showYear`/`setMd`, `this.md`), instead of the
  days card — 1.1.15 had a native date field whose year was ignored: "every
  year and i have to select a year??" (1.1.16). Never ask for a value that
  isn't used. A day the month doesn't have becomes its last one. A yearly habit is in a day's list once a year, so the Habits page
  lists them under the day (`renderYearly`, `#habits-yearly.sp`, "Every
  year", next first, tap = habit page; nothing there without any). No
  advance notice ("Anna in 5 days") and no marks in Today's calendar —
  offered as ideas, not asked for.
- NAME PER DAY (4.28, "workout is one habit but one day I can call it
  chest day, other pull day… the title stays the current name"): a habit
  (not a tracker habit — its name is the tracker's) can have
  `it.dayNames` = {weekday 0=Mon: name} and `it.perDay` (the switch). Only
  the ROWS use it, via `habitDayName(it,pi)` (pi = day offset → wIdx):
  Today (`ci`) and the Habits project's day panels (`ciEdit`). The habit
  page title, Statistics best/worst (`habitName`), Trash, templates' dedupe
  keep `it.text`. In DailyItemSheet: a "Name per day" switch under Days
  (`#daily-item-pd`, opt-group like the tracker chart switches), then one
  `.pd-card` with a `.pd-row` per SELECTED day (day + borderless input,
  placeholder = the main name, kept in sync by `syncPh`). Names typed for an
  unselected day, or with the switch off, are kept (`_applyPerDay` saves
  trimmed non-empty names; perDay only when on) — turning it back on brings
  them back. Rows are not `.opt-row` on purpose (no TAPPABLE/press grey on
  a row that holds a text field). Export round trip checked (dayNames
  survives `_prep`/unpack).
- Regular (non-tracker) habits can now have an optional `desc` on the
  `dailyItems` entry, edited in `DailyItemSheet` (hidden, like the name
  field, when `trackerPid` is set — a tracked project's own description
  covers that case) and shown under the title on the habit's own page
  (`#hd-desc`, hidden when empty). Deleting a habit moved from a
  standalone trash icon on every Daily row (`ciEdit`) into a Delete
  button inside this same edit sheet (`DailyItemSheet.remove`, editId-
  gated) — `ciEdit` no longer renders one. `ciTracker`'s row keeps its
  own inline trash icon: a tracker link has no edit sheet of its own to
  hold a Delete button, so removing its only delete path would leave it
  stuck in Daily permanently.

- TASK ORDER (4.27, "like habits, a universal order for all tasks, and one
  project-specific… new ones at the top or bottom of their priority…
  drag them around in Tasks and in the projects"): priority still comes
  first everywhere; the order only counts WITHIN a priority. Two orders:
  (1) per project = `extraTasks[pid]` array order (kept sorted by priority
  by `_sortTasks`, a stable sort); (2) across all projects =
  `DB.data.taskOrder` (every task key once) — used by the Tasks tab, Today
  (`todayTopTasks`: priority, then earlier-skipped first, then this) and
  the War Room box. `DB.syncTaskOrder()` keeps it exact (drops gone keys,
  appends unknown ones in the old for..in order — so the first load after
  the update shows the same order as before; it runs in `_migrate`),
  `DB.taskRank()` gives key → index for sorting. New task (`addTask`), a
  priority change (`updateTask`) and a Trash restore (`restoreTask`) go
  through `_placeTask`: bottom or top of the priority in BOTH orders,
  Menu > Tasks > New tasks (`settings.newTaskPos` 'bottom' default / 'top';
  the only setting, none in Overview). Dragging: `wireTaskDrag(cardList,
  same,pidOf,redraw)` → `DB.moveTask(pid|null,key,before,after)` moves only
  the dragged task (like moveDailyItem). Tasks tab: one card per priority,
  pid null = the order across projects. Project page: its own order, with
  (4.27 had DragReorder `opts.same:'data-pri'` — a task couldn't leave its
  priority; since 4.33 it can, see DRAG ACROSS PRIORITIES). Tasks > List view: `same:'data-pid'`, each list's own
  order (that view also lists NO_CAT lists now — it used categoryOrder
  only, so lists without a category were missing since 4.14). Today's
  rows are NOT draggable (not asked; they're swipe rows). DragReorder's
  tick-zone guard covers `.ti` too (holding the tick box never lifts a
  task — matters in hold-to-complete mode, where the checkbox has
  pointer-events:none and the row is the target). A lifted `.ti` gets the
  card colour (`.card-list .ti` is transparent otherwise). Tested with
  finger-style touches: drag in Tasks / project / List view, the priority
  boundary, the tick zone, migration order unchanged. Testing note: after
  an update, the What's New sheet covers the screen — close it before
  dispatching touches (elementFromPoint hit the overlay).
- FOLDING CATEGORIES (1.0, "K1 + A" from the working demo
  https://claude.ai/artifact/Jwswe6Qgw4jGNf8TJTesxy — asked: "moving whole
  categories is not looking great… einklappen a category… if I move it the
  whole category with the projects moves, but if it's ausgeklappt only the
  category bar itself moves and not the projects below it"): a tap on a
  category's title (`.shdr` onclick → `A.foldCat`) folds it — saved as
  `categories[id].folded` (old apps ignore it), the arrow (`FOLD_ICON`,
  `.fold`) turns, its grid is display:none. No count on a folded title
  (4.67.6, "the number… is not necessary"). The fold/unfold motion is
  `animFold(blk,fold)` (4.67.6 — the first version redrew Overview through
  ovFlip, so the cards popped in at once on top of the titles that were
  still sliding down: "the ausklapp animation is really fucked up"): no
  redraw, a drawer — the grid is uncovered from the top (clip-path inset
  bottom 100%→0, opacity 0→1 in 200ms) while every title and card BELOW
  slides from its old spot by FLIP, same FOLD_MS 320 + curve, so the
  reveal edge leads the next title by 8→22px; folding, the grid stays
  drawn out of the flow (`.folded.folding>.agrid` absolute at its own
  offsetTop, cat-block position:relative) and is covered from the bottom
  while the page below slides up. A tap during the motion is ignored
  (`blk._folding`). Measured frame by frame: Uni's title 243→506 in step
  with the reveal (58% / 58% at 48ms), no jump at the end, no inline
  styles left; minimal layout keeps fitMinimalGrid's columns.
  4.67.7 ("when it recalculates the position of scroll after closing… very
  unclean… smooth while closing or not at all"): folding near the end of a
  scrolled Overview made the page shorter than its scroll position, and
  the browser clamped the scroll in one jump — mostly at the END, because
  the absolute grid being covered still counts as scrollable overflow
  until it's display:none. Now animFold measures the FINAL length right
  after toggling `.folded` (before `.folding`), and if the page would be
  shorter (`over`), the page keeps its length with its own padding-bottom
  (not the grid's: a padding there stopped margins collapsing and the
  sum came out 46px wrong) and the scroll glides st→st-over. Everything —
  the slide below, clip, fade, scroll — is driven by ONE rAF loop on one
  eased time (`cssEase(.2,.8,.2,1)` = the old CSS curve, `FOLD_MS` 320):
  CSS transitions next to the JS scroll started a frame apart, and a
  title below bobbed 52px. Measured: folding a middle category at the
  bottom, the title below stays at 430–431px while the folded one glides
  138→401 with the scroll 539→276; no padding/transform/clip left; a
  setTimeout ends it in place if frames don't run (hidden page).
  4.67.8 ("the scrolling adjustment a bit more smooth still… generally good
  now"): FOLD_MS 320→420 and the curve (.2,.8,.2,1)→(.32,.72,0,1) for the
  WHOLE fold — the old one did 41% of the motion in the first 33ms (a jolt);
  now 19%, 57% at 80ms, 89% at 160ms. Scroll and slide must keep the SAME
  curve and time, or the titles below bob again.
  4.67.9 ("the categories below moving up is a bit slow and unsmooth
  still"): the per-frame JS loop (transforms + clip + padding-bottom +
  scrollTop EVERY frame = a layout per frame on the phone) is gone, and so
  are cssEase/foldEase. Now it's a FLIP of the scroll too: the final
  scrollTop is set at once (`over` measured as before), every child of
  #p-overview gets translateY(-over) so nothing seems to move, the items
  below get their own FLIP offset (measured WITH that shift applied), and
  in the next frame ALL of them plus the grid's clip-path transition to 0
  with one CSS curve (FOLD_CURVE = iOS's (.32,.72,0,1)) and FOLD_MS 340 —
  compositor-friendly, and in step because they start in the same style
  change. Measured: scroll 539→276 at the tap, the folded title glides
  138→401, the title below stays at 431 in every frame; at the top of the
  page fold/open monotonic, nothing left inline.
  4.67.10 ("moving around categories in Overview, eingeklappt or not, is
  super unsmooth"), measured, two real defects: (1) FOLDED (DragReorder on
  `.cat-block`): the title's margins (16 top / 8 bottom) and the grid's 22
  collapsed THROUGH the block, so its box was only the 14.6px title. Lifted
  (position:fixed = its own formatting context) the title dropped 16px below
  the white box, the faint copy (sized from the box, block margins 0) took
  less room than the block, and every category around it bobbed 8–16px as
  the copy moved — the 3.87 `.stat-w` lesson again. Now `.cat-block` is
  `display:flow-root` with its OWN margins (16 top; bottom 22 open with
  cards, 0 empty, 8 folded; title margins 0, grid margin-top 8 — 0 while
  folded/folding, since the folding grid is absolute with a measured
  `top`). An EMPTY grid keeps 8 under its title + 16 = 24 to the next title:
  a grid never lets margins collapse through it. Measured identical to the
  old layout in 9 setups (normal/minimal, folded first/last, empty, loose
  projects, a project dragged into an empty category: 8 / 22). A held
  folded category looks like a held open title (.cat-lift): the block goes
  transparent and an `::after` (inset -9px -12px, card colour, radius 12,
  shadow) is the bar. Measured after: pickup moves nothing (title under the
  finger to 0px), passing a category moves only it, by exactly 30px.
  (2) OPEN (CatDrag, the title-only move "A"): ovFlip started each step's
  slide from where the previous one was HEADED, so quick steps snapped —
  fixed in 4.67.10, then the whole title-only move was REMOVED in 4.67.12
  ("remove the option to move around just the category without the
  project, it makes it unsmooth; if I hold a category just einklappen it
  automatically"). Gone: CatDrag, ovFlip, renderGrids' `groups` argument,
  `.cat-ph`, `.cat-lift`/`.cat-landing` (git 5e628d3 has them).
  The tap target is the whole title row plus 10px above/below
  (`::before`), nothing moved — measured 8px title→grid, 22px grid→title as
  before. MOVING (4.67.12): a category always moves WHOLE, with its
  projects — the whole-block DragReorder (handle `.cat-block.folded>.shdr`,
  onDrop `ovCatDrop` → DB.reorderCategories). Holding an OPEN title =
  `CatHold`: after DRAG_HOLD_MS it calls A.foldCat (the drawer closes under
  the finger, animFold), and FOLD_MS+60 later lifts the now-folded block
  with `DragReorder._prime(…, now=true)` at the finger's latest spot; once
  the hold has fired its document touchmove preventDefault()s (the page
  doesn't scroll), and a release before the lift preventDefault()s the
  touchend and stamps DragReorder._endedAt, so that release doesn't open it
  again. It stays folded after the move. A >10px move before the hold
  fires cancels it (a scroll). Projects can't be dropped into a folded
  category (zoneSel `[data-cat]:not(.folded)>.agrid`; over one, they land
  in the nearest open group). Tested with finger-style touches: hold →
  folded + lifted, moved above Work → order saved, stays folded, release
  click swallowed, nothing inline left; release during the fold → folded,
  not reopened, timers cleared; a plain tap still folds. Confirmed on the
  iPhone (2026-11-01, "good").
  STATISTICS LISTS FOLD THE SAME WAY (1.1.14, "in stats make the habits and
  deleted list einklapbar exactly like categories in overview"): the drawer
  is now one function, `drawerFold(blk,grid,pg,below,fold)` (animFold =
  Overview's call of it, unchanged in behaviour — re-tested: Work folds, Uni
  16px under it, nothing left inline). The Habits widget holds two
  `.st-blk[data-f=habits|deleted]` (title `.sl.st-hd` with FOLD_ICON's arrow
  + `.st-body`), static markup filled by renderHabits (#stats-habits /
  #stats-deleted; the Deleted block hides with no deleted habits). A tap on
  a title = `Stats.fold(k)`, saved in `settings.statsFolded` (default [],
  so Reset settings opens them). Spacing as before (8 title→card, 22
  card→title), folded title→title 16 like Overview. applyWidgets' after-card
  check looks into a first `.st-blk` for its title.
- Overview projects drag ACROSS categories (4.22, "drag them anywhere you
  want into other categories"): ONE DragReorder on #overview-grid (wired
  once) with opts `{cross:true, zoneSel:'[data-cat]>.agrid', flipSel:
  '.acard,.shdr', bodyClass:'proj-drag'}` replaces the per-category .agrid
  wiring. Cross mode (`_hitCross`): over another card's middle 60% the
  placeholder goes next to it (same grid: swap like before; other grid:
  before/after by which half the finger is in); over an empty part of a
  grid it goes to that grid's end. `_flip` animates every card AND
  category title. `_edgeScroll`: a finger within 70px of the page's
  top/bottom scrolls it (rAF, up to 12px/frame) and re-hits. Every group
  ALWAYS renders its grid now; an empty one is `.agrid.zone-empty` — no
  height/margin at rest (measured: layout identical). 4.22–4.40 opened
  EVERY empty zone as a 72px faint slot while body.proj-drag; since 4.41
  ("every time I drag, the space for no category appears… only when I drag
  something there") an empty zone stays a 0-height line until the faint
  copy goes INTO it (`:has(>.drag-placeholder)` gives it its 22px margin):
  the C2 engine picks the nearest group, so dragging above the first
  category opens No category, onto an empty category's title opens that
  one. Measured: titles don't move at pickup; the zone opens (117px) over
  Work's title and closes again when the copy leaves. On drop `DB.setProjectGroups({key:[pids]})` writes every group from
  the screen and sets each project's categoryId (entries that aren't real
  projects, e.g. legacy 'habits', are kept at the end of their group),
  then renderGrids. The -2px War Room rule skips a zone-empty grid (else a
  0-height zone would pull the first category up 2px). Without opts
  (Daily habits) DragReorder runs exactly the old code path — tested.
- Drag-to-reorder (2.84, `DragReorder`): long-press (`DRAG_HOLD_MS`: 450ms, 900ms
  since 3.20 — "double the time", cancelled by
  >10px movement before then) picks an item up — `position:fixed`, a
  `.dragging` class (scale+shadow, no shiver by request), tracked to the
  finger — then swaps it past whichever sibling it overlaps on drop.
  `DragReorder.init(container, handleSel, itemSel, mode, onDrop)` is
  generic: `handleSel` is what has to be PRESSED to start a drag (a whole
  card, or just a category's title text so the title can drag the whole
  block); `itemSel` is what actually gets picked up (the nearest ancestor
  matching it from the handle). One `container` per sibling group is what
  scopes a drag — Overview wires each category's own `.agrid` separately
  for its projects (so a project can't be dragged into a different
  category this way), and the whole `#overview-grid` once for `.cat-block`
  category reordering. Daily wires every day panel's own `.calsec`
  (harmless to wire all of them — a `display:none` panel's rows never
  receive touches anyway) for habit reordering within a category.
  3.12 — ONE universal habit order, asked for as "if meditation is above
  reading it's always above reading… changing it on one day changes it
  everywhere": `dailyItems`' array order IS that order (every day panel
  and Today list habits in array order, filtered by day). The old
  `DB.reorderDailyItems` put the visible (dragged-day) habits first and
  appended every habit NOT shown that day after them, so a drag on Monday
  pushed Tuesday-only habits to the bottom of their category — the order
  shifted on other days. Replaced by `DB.moveDailyItem(id,beforeId,
  afterId)`: only the dragged habit moves, to right before the visible
  habit now below it (or right after the one above it when dropped last);
  everything else keeps its place. DragReorder's onDrop now also gets the
  dragged element (`onDrop(container,el)`). Never rebuild the whole list
  from what one day shows — that day doesn't show every habit.
  Two real bugs from writing this, worth not repeating: (1) suppressing
  the tap TAPPABLE (the generic touch-feedback IIFE) would otherwise still
  fire on release used `stopPropagation()` from a SEPARATE listener on the
  dragged element — which also silently ate the drag engine's OWN
  `touchend` listener, since that one was on `document` and never got to
  fire once propagation stopped. Fixed by binding the drag's own
  touchmove/touchend/touchcancel straight to the element instead of
  `document` (touch events always keep targeting whatever element
  touchstart actually hit, no matter where the finger goes, so this works
  and lets `_end` itself call `stopPropagation()` after doing its own job,
  with nothing downstream left to accidentally cut off). (2)
  `wireOverviewDrag()` runs at the end of every `renderGrids()` call (task
  completion, project add/edit/delete, tab switches — very frequent), and
  initially called `DragReorder.init` on `#overview-grid` itself every
  time — that container is NOT recreated by `innerHTML=h` (only its
  children are), so every call stacked another duplicate listener on the
  same persistent element, each independently firing `_begin()`/`_end()`
  for one gesture and stepping on each other's state in the shared
  `DragReorder` singleton (`_end` reading `this._el` after a previous
  duplicate call had already nulled it — `Cannot read properties of null`).
  Fixed with a `dataset.dragWired` guard so that specific container is
  only ever wired once; the per-category `.agrid`s and Daily's `.calsec`s
  genuinely ARE fresh elements every render, so they need no such guard.
  3.93: releasing a picked-up item must NEVER open it ("when I let it go
  and haven't moved it, it opens the project"). `_end` already
  preventDefault()s + stopPropagation()s the touchend, and in the preview
  (synthetic touches) nothing opened — but the iPhone still produced a
  click. Not reproducible here, so fixed by construction: `_end` stamps
  `DragReorder._endedAt`, and a document CAPTURE click listener swallows
  clicks from then until the NEXT touchstart (capture listener resets it),
  at most 1s — i.e. only clicks produced by the released finger. 3.93 used
  a flat 600ms instead and ate a real quick tap right after letting go
  ("I click right after, nothing happens"); 3.94 scoped it to the gesture.
  Covers all drag users (Overview projects/categories, Daily habits,
  Statistics widgets). Checked: release click blocked, a new tap 100ms
  later opens.
  3.23: holding a project PHOTO (an <img>, not an emoji) on Overview
  started iOS's own image drag — only the picture moved, the card didn't.
  Project photos (`iconOrPhoto`) are `.proj-photo` (pointer-events:none,
  draggable=false) so the touch lands on the card; all imgs also get
  `-webkit-user-drag:none`. Any new <img> inside something draggable or
  tappable needs the same.
  3.11: a habit row is picked up only from its BAR — a touch in the tick
  zone (`input`, or x <= `tickEdge(row)`, the same split as the press
  grey) never primes a drag (DragReorder.init's touchstart). Before, a
  hold on the tick box both ticked (hold-to-complete) and started a drag.
  Only verified via synthetic `Touch`/`TouchEvent` dispatch in this desktop
  preview (real long-press timing and drag physics need a real phone) —
  one thing that surfaced there and is worth knowing before "debugging" it
  again: this preview's `setTimeout` gets throttled to ~1s regardless of
  the requested delay whenever the tab isn't the foregrounded/focused one,
  which looked exactly like swap-oscillation until dispatching moves
  back-to-back (no artificial delay) confirmed the swap logic itself was
  already stable — a `_lastSwapWith`/`_lastSwapAt` 250ms cooldown on
  re-swapping the same pair is still in there as a real safety net against
  a swap's own reflow shifting the target enough to immediately re-trigger
  itself, just wasn't what that particular test artifact was showing.
  Follow-up (2.85), asked for explicitly ("they should move and make
  place like on Samsung/Google phones"): the swap above worked (the data
  order was correct) but nothing ever visibly SLID — because `el` is
  `position:fixed` the whole drag, which removes it from grid/list flow
  entirely; the siblings already did their one-time, unanimated reflow
  to close its gap the moment `_begin()` made it fixed, and reordering a
  fixed element's DOM position among them afterward changes nothing
  further about their layout no matter how many times it happens — so
  the FLIP diff always measured zero movement. Fixed by leaving a plain
  invisible `.drag-placeholder` (same size) in `el`'s spot instead: `el`
  still floats fixed on top same as before, but it's the PLACEHOLDER —
  a genuine flow participant — that actually gets swapped among the real
  siblings, which now truly reflows them and gives the FLIP diff real
  deltas to animate. `_end` swaps `el` back in for the placeholder at
  drop.
  This preview's `requestAnimationFrame` doesn't fire at all during
  `javascript_exec` calls (confirmed separately — a counter incremented
  in an rAF loop stayed at 0 after a real 300ms wait), on top of the
  `setTimeout` throttling already noted above — so the FLIP animation's
  before-offset was verified correct (a real `translate()` delta showed
  up immediately after a swap, proving the placeholder approach fixed
  the "nothing moves" bug) but the animation's OWN cleanup (the thing
  that's supposed to release the offset with a transition so it slides
  rather than snaps) could only be verified by manually flushing a
  monkey-patched rAF queue, not by actually watching a frame render. If
  a future report says the slide still just snaps instead of easing, get
  that confirmed on a real device before assuming this code is at fault
  — this preview cannot exercise that path at all.
  Also from this same round: don't trust `navigate`-ing this file to a
  new `?v=N` query as a clean reset between test scenarios — this file
  lives outside the configured preview root and renders as a static
  `data:` snapshot (confirmed: `localStorage` throws `SecurityError:
  Storage is disabled inside 'data:' URLs` here), and `DB.data` kept
  accumulating projects/categories added by earlier `javascript_exec`
  calls across what looked like separate navigations. `DB.data=DB._blank()`
  at the start of a test scenario is what actually gets a clean slate.
  The same goes for monkey-patches: a test that wrapped
  `A.toggleDailyItemFor` and then threw before restoring it left the
  wrapper installed across a `navigate`, and a second test's
  `var orig=...` (global scope, same name) turned the old wrapper into
  one that called itself — "Maximum call stack size exceeded" and ticks
  that never saved, which looked exactly like an app bug and wasn't.
  Wrap test code in an IIFE (no globals), restore patches in `finally`,
  and when a result looks impossible, check `fn.toString()` for a leftover
  wrapper first. Closing the tab and opening a new one (`tabs_close` +
  `preview_start`) is the only reliable full reset. Also: in "Hold to
  complete" mode a plain tap on a habit deliberately doesn't tick — check
  that setting before concluding that ticking is broken (it's OFF on a
  fresh install since 4.15, but old test data may have it on).
  `location.reload()` doesn't reload this preview's data: snapshot (a
  marker variable survives it), and a tab can't be put into the mobile
  preset before its first load — so code that decides "is this iOS" at
  load time always sees desktop here. To test such a path, eval the real
  block from `document.scripts[0].textContent` with only the flag line
  replaced (2.97 did this for the keyboard tap takeover).
  Screenshots only show what the pane last PAINTED: when the Browser pane
  is hidden (`document.visibilityState==='hidden'`) it stops repainting
  and every screenshot repeats the last frame even though the DOM has
  moved on — check `document.visibilityState` before trusting a
  screenshot that contradicts the DOM, and verify layout with
  getBoundingClientRect measurements instead.
  Two unrelated fixes landed in the same 2.85 pass while looking at this
  screen's presses: (a) the pressed-grey on a `.ti`/`.cali`/`.wri` row
  was appearing when pressing the CHECKBOX too, since CSS `:active`
  bubbles up from any pressed descendant — scoped it to the row itself
  with `:active:not(:has(input:active))`, since the checkbox already has
  its own tick animation and didn't need the row flashing on top of it.
  (b) a row with no border-radius of its own (by design — dividers run
  edge-to-edge) relies entirely on its card's `overflow:hidden` clip to
  look rounded at the top/bottom row — but that clip only ever cuts a
  sharp corner down to the curve, it was never actually PAINTING anything
  of its own into the sliver that sits outside that curve but inside the
  square. At rest that sliver just showed the card's own color (invisible
  — the row's rest background matched it exactly), but the row's own
  OPAQUE press-color filling it revealed whatever's behind the WHOLE
  card instead of the card's color, in every single first/last row
  across the app, not just Today (same root cause as the white-sliver
  fix two versions earlier, just the corners instead of the bottom edge).
  Fixed the same way: `:first-child`/`:last-child` on every row-in-card
  type get the matching corner radius directly, so their own fill
  reaches the true rounded boundary instead of depending on the parent's
  clip to fake it.
  That `:first-child`/`:last-child` fix itself turned out wrong for
  habits specifically (2.86, reported with a real screenshot: a MIDDLE
  row rounding at the bottom like it was last). Root cause: with Settings
  > Today > "Skip habits" turned ON, `swipeWrap()` wraps EVERY habit row
  in its own `.sw.h > .sw-row`, so each `.cali` becomes the ONLY child of
  its own individual wrapper — making it simultaneously `:first-child`
  AND `:last-child` of THAT wrapper, for every single row, all the time.
  Both radius rules then matched every row; whichever was declared later
  in the stylesheet (the `:last-child` one) won outright since border-
  radius is a single shorthand property, not four independent longhands,
  so EVERY row silently got bottom-only rounding regardless of position.
  This didn't reproduce with "Skip habits" off (the default, and what
  every test in the previous entry happened to use) since then `.cali` is
  a plain direct child of `.calsec` and the selector matches correctly —
  which is exactly why it shipped unnoticed and needed a real device
  screenshot to catch. Fixed by dropping the CSS pseudo-selector for
  `.cali` specifically and marking the true edges explicitly instead:
  `markEdgeRows(container, itemSel)` (in index.html, called after every
  `buildPanels()`/`renderToday()`) reads `container.querySelectorAll
  (itemSel)` — which finds `.cali` regardless of how deep it's nested —
  and toggles `.row-first`/`.row-last` on the actual first/last match;
  the CSS now keys off those classes for `.cali` instead of the pseudo-
  selector. Needs calling from BOTH render paths that build a `.calsec`
  of habits — Daily's `buildPanels()` (all day panels, plus its own
  `[data-cat]`-less One-time section, which `wireDailyDrag` deliberately
  skips since one-time tasks aren't reorderable — that skip must not
  also skip marking it) AND Today's separate `renderToday()` — missing
  either one leaves that screen's edge rows back to unrounded/square
  rather than wrong, but still not matching the card. Other row-in-card
  types (`.ti` in `.card-list`, `.opt-row` in `.opt-group`, etc.) still
  use the plain pseudo-selector — they don't have an equivalent per-row
  wrapping path today, but if one is ever added to any of them, it needs
  this same explicit-class treatment, not another one-off fix.
  A row ALONE in its card matches both first and last; the later
  bottom-only rule won, so e.g. a single War Room task's red stripe
  (inset box-shadow, follows the radius) was square at the top. Fixed in
  2.92 with an `:only-child` (and `.cali.row-first.row-last`) rule giving
  all four corners — every row type in that rule set is covered.

- Pages scroll inside their OWN frame (3.14), not the document: `.page` is
  `position:fixed; top:0; bottom:var(--tb-h)` with `overflow-y:auto`, and
  `.tabbar` has `height:var(--tb-h)` (since 3.41: 52px + `--tb-pad-b`, the
  full bottom safe area, min 12px — ~86px on an iPhone vs the original
  ~105px; tuned by feel: 62px "a bit too short", 70px/76px "a bit higher",
  then "+10px"; icons 27px since 3.66 — was 24px with 13px above them, now 10px above, so the bar height and label spot are unchanged; `.tab-item svg` stroke-width 1.5 in CSS keeps the lines ~1.7px thin at 27px; 10px labels), so the tab
  bar sits OUTSIDE every scroller, like a native app. Why: an on-device
  readout (iOS 18.1, 3.13) proved iOS delivers NO event at all (no
  touchstart/pointerdown/click) for the tap that stops a coasting scroll —
  with the document scrolling, the tab bar was part of it, so the first tap
  on the menu only ever stopped the scroll and no JS could react (3.10's
  touchstart switch couldn't help). Consequences: the document never
  scrolls; scroll position is `page.scrollTop` (`_saveScroll`,
  `_pageScrollY()`), saved per page in `_scrollPos` (a display:none page
  loses its scrollTop); `_fixPage/_unfix` only show/move/paint a page for a
  slide (pages are already fixed scrollers); navForward/navSwitch start the
  new page at scrollTop 0, navBack/swipe-back restore the saved one; the
  status-bar blur listens to scroll in CAPTURE phase and reads the active
  page (`_syncBlur()` after switches/slides); the sheet scroll lock
  (`_lockBodyScroll`) is `overflow-y:hidden` on the active page (also stops
  a coasting scroll; the old body position:fixed / html overflow:hidden
  modes and `_bodyLockY/_lockMode` are gone); the keyboard code undoes any
  visual pan with scrollTo(0,0). Page bottom padding is 24px (it was 118px
  to clear the tab bar; `.proj-page`'s own 118px was removed too). Known
  loss: tapping the iOS status bar no longer scrolls a page to the top
  (iOS only does that for the document). Anything new that reads or sets
  scroll must use the active page, never `window.scrollY`/`scrollTo`.

- Status-bar blur (`.statusbar-blur`, shown once the page scrolls): its
  mask used to end at 50% opacity, which drew a hard line where the blur
  stopped. Since 3.3 the mask fades fully to transparent with an eased
  curve over the last 44px, and the element is 28px taller so the
  full-strength part reaches as far as before (height was "perfect",
  only the edge was wrong). backdrop-filter and the mask must stay on the
  SAME element: a mask/opacity on a parent turns it into a backdrop root,
  and children's backdrop-filter would then have nothing to blur. The
  preview has no notch (safe-area 0) — to eyeball it, temporarily set its
  height to `calc(59px + 34px)` and put content under it.

- Data safety (3.4), after a friend on Android (Pixel, probably) lost all
  data twice "after updates". Nothing in the code deletes data on update
  (update code only drops caches/SW; storage key has been 'lifeos' in all
  291 versions; same origin), but two weak spots could turn a phone-side
  problem into a wipe: (1) `DB.load` silently fell back to an empty set if
  reading/parsing failed, and What's New saves ~0.4s after every update's
  first launch — writing that empty set over the real data; (2) the app
  never asked for persistent storage, so Android Chrome may evict the
  whole origin (data + cached app) when the phone runs low on space, and
  the next launch downloads the newest version fresh — indistinguishable
  from "wiped after an update". Now: `DB.load` sets `DB.readOnly` +
  `DB.loadProblem` ('unavailable' = storage threw, 'unreadable' = invalid
  data or a migration threw; migrations moved into `DB._migrate`) and
  `DB.save` does nothing while readOnly; unreadable text is also copied to
  'lifeos-unreadable'; `DataNotice` (a tap-to-dismiss card) says what
  happened; a throwing `setItem` (storage full) shows one notice per
  session instead of failing silently; startup calls
  `navigator.storage.persist()` if not yet persisted. NEVER reintroduce a
  code path that starts with blank data and saves after a failed read.
  Testing note: this preview blocks localStorage (data: URL), so every
  load here now starts readOnly with the 'unavailable' notice — expected.
  To test data paths, swap `window.localStorage` for a fake object via
  `Object.defineProperty(window,'localStorage',{value:fake,...})` and call
  `DB.load()`.

## Known gotchas
- TAB BAR FIRST FRAME (1.1.9, "in the first millisecond in the menu bar it
  shows all tabs even the one disabled like blocker… after freshly opening
  the app"): the tab bar markup sits near the top of the body, but
  TabBar.applyTabs (main script) runs only at the end of the long page — on
  a fresh start of the beta (network-first) long enough to see all six
  tabs. A tiny script right AFTER the `.tabbar` markup hides the turned-off
  tabs before the first paint, from `lifeos-tabs` (JSON list, written by
  applyTabs on every start and every Menu change); without it (first start
  after the update) it reads settings.hiddenTabs from 'lifeos', default
  ['blocker']. Tested with the page cut off after the bar (no app code ran):
  copy / first start from data / Blocker turned on. Anything else drawn
  before the main script that depends on settings needs the same treatment.
- UPDATE SCREEN LOOP (1.1.8, "once… when i clicked update the loading screen
  would continuously show up and not stop… in beta testing"; not reproduced,
  the mechanism found by reading the code): `_latestInstalled` reads the
  server's CACHE_NAME from `sw.js?c=<now>` (always fresh), but the worker the
  phone installs comes from plain `sw.js`, which the phone can keep serving
  from its HTTP cache for up to 10 minutes after a release (max-age=600;
  iOS doesn't reliably honour updateViaCache:'none'). Mismatch →
  `_hardUpdate` (unregister, delete caches, reload) → the OLD worker comes
  back → the automatic check 1.2s after start (autoUpdate is ON by default)
  finds the mismatch again → update screen again, until the stored copy
  expired. The "warm the cache" fetch before reg.update() used
  cache:'no-store', which never stores — it warmed nothing. Now: both
  fetches of plain sw.js use cache:'reload' (network, then stored), and
  `_hardUpdate` runs at most once per version within 15 minutes
  (`lifeos-hard` = {name,at} in localStorage, `_hardRecently(name)`); a
  blocked repeat says nothing when automatic and "The update is still on its
  way — close the app and open it again in a few minutes." when tapped.
  Tested with `_latestInstalled` faked to report v999: hard update once, the
  repeat blocked (auto silent, manual message), a newer version or 15
  minutes later allowed again; the normal path still says "already on the
  latest version".
- iOS TEXT AUTOSIZING (1.1.7, a phone screenshot from 27 Nov with Today's
  section titles — 11px uppercase `.caltitle`/`.sl` — drawn at about body
  size, "i've had these huge titles once"): nothing in the CSS changes their
  size; iOS enlarges small text by itself (text-size-adjust:auto, typically
  after the phone was turned sideways), and the smallest text gets the
  biggest boost. `html` now has `-webkit-text-size-adjust:100%;
  text-size-adjust:100%`. The preview (desktop Chrome) never autosizes, so
  this can't be reproduced here; if big titles come back, ask what was done
  just before (rotation, a window, a keyboard) before guessing.
- A past UI change caused cascading breakage across the app — before large
  structural changes to shared components (nav, panels, layout containers),
  flag the blast radius and confirm before proceeding rather than assuming
  it's isolated.
- Single-file architecture means CSS/JS changes can have non-obvious global
  side effects — check surrounding sections after edits, not just the
  section touched.
- iOS home-screen launches can briefly flash a "No Internet Connection"
  warning even though the app is fully cached and works fine right after.
  Tried a `start.html` bootstrap page as `start_url` (theory: a WebKit
  race lets the first navigation hit the network before the SW finishes
  activating) — confirmed on a genuinely fresh install that it did NOT
  stop the warning. Reverted. Current read: this is very likely an
  iOS/WebKit-level thing outside app control, not worth chasing further.
  3.28 — a DIFFERENT, app-caused one: in airplane mode iOS showed its
  "Airplane Mode is on" alert on every launch. That alert comes up when the
  app makes any network request in airplane mode, and the automatic update
  check (`checkForUpdate(true)`, 1.2s after launch and on resume after 5
  min) fetched sw.js every time. `checkForUpdate` now returns before any
  request when `navigator.onLine===false` (a manual check says "You're
  offline"), and a skipped automatic check runs on the `online` event
  (`A._updateWhenOnline`). The app loads nothing else from the network
  (no external fonts/scripts; icons/manifest come from the SW cache). If
  the alert still shows, what's left is the browser's own service-worker
  update check on launch, which a page can't turn off. Any new network
  request must also skip itself while offline.

- sw.js's navigate handler (fetch listener, `e.request.mode === 'navigate'`)
  must ALWAYS resolve to `SHELL_URL` (index.html) — never fetch or cache
  under the literally-requested URL. This is why: a home-screen icon's
  launch URL is baked in permanently by iOS at "Add to Home Screen" time
  and can never be changed after the fact. The `start.html` experiment
  above got deleted in the revert, and any icon added while it was live
  is now permanently pointed at a URL that no longer exists on the
  server — the old handler faithfully fetched that literal dead URL and
  rendered GitHub's raw 404 page. Fixed structurally so this can't
  recur: every navigation in scope, regardless of requested URL, always
  serves/caches index.html specifically. Verified by navigating straight
  to a URL that genuinely 404s server-side and confirming it still loads
  the real app. Don't ever go back to keying cache/fetch off `e.request`
  for navigation — same class of bug, just with a different broken URL
  next time.

- The global touch-feedback IIFE near the bottom of index.html (the one
  with the `TAPPABLE` selector list) fires a synthetic `.click()` on
  `touchend` for any element matching that selector, and calls
  `e.preventDefault()` first — meaning it suppresses whatever native
  touch-to-click the browser would otherwise have produced. `.opt-row`
  is in that list. A real `<input type=checkbox>`/`<label>` toggle
  switch placed INSIDE an `.opt-row` that has no `onclick` of its own
  (the row is just a label, not a button) gets its tap hijacked anyway,
  because `closest(TAPPABLE)` walks up to the row — so the synthetic
  click lands on the non-interactive row instead of the actual control,
  and the switch does nothing. This shipped once (the "hold to
  complete" switch was completely untappable on a real phone) and
  wasn't caught by testing with mouse clicks in the browser preview,
  which don't go through this touchstart/touchmove/touchend path at
  all — only mobile-viewport-emulated taps (or a real device) exercise
  it. Fixed generically: the touchstart handler now bails out (and
  resets `target` to null, not just returns early) whenever the touch
  started inside `.switch`, letting that control handle its own tap
  natively. Any future custom interactive control nested inside a
  TAPPABLE container needs the same explicit bail-out, and needs to be
  tested with the mobile viewport preset (or real touch events), not
  just mouse clicks, or this exact bug reappears silently.
  It reappeared anyway: `.dsel-real` (the invisible, enlarged `<select>`
  behind the Language/Day starts at/Tasks shown dropdowns, added later
  to give them a bigger tap target) sits inside a TAPPABLE `.opt-row`
  with no `onclick` of its own — same shape as the switch, same bug.
  Reported as "the dropdowns don't work at all, I can't click them."
  Added `.dsel-real` to the same bail-out list (now
  `closest('.switch,.dsel-real')`). The lesson above about testing new
  controls with real/emulated touch, not mouse clicks, is exactly what
  would have caught this before shipping — didn't happen. When adding
  ANY new interactive element inside an `.opt-row`, `.acard`, or other
  TAPPABLE container, check this bail-out list first.
  3.10: rows that grey (PRESS_ROWS with an onclick) are no longer clicked
  by TAPPABLE at all (see the press-grey entry) — so a tap on them during
  a momentum scroll only stops the scroll, which the user wants ("I don't
  want to click something when I just want to stop scrolling"). The one
  exception they asked for is the tab bar: `.tab-item` clicks on TOUCHSTART
  while the page is scrolling (`_lastScrollAt` < 150ms ago), since a tap
  that stops a scroll apparently never reached touchend-based handling on
  their phone. Not scrolling, the tab bar still acts on touchend (so a
  scroll gesture that starts on the tab bar doesn't switch tabs).
  3.13: reported that this did NOT help. A TEMPORARY readout (search
  "TEMPORARY (3.13) readout": every touch/pointer/click event the tab bar
  got within 2s of a scroll) showed on iOS 18.1 that the stopping tap is
  never delivered to the page at all. Fixed structurally in 3.14 — see
  "Pages scroll inside their OWN frame" — and confirmed on the iPhone; the
  readout was removed in 3.15. The touchstart switch above stays: now that
  the tab bar is outside the scroller, it just makes the switch happen on
  touch-down while a page is still moving.

- `checkForUpdate` (index.html, `A.checkForUpdate`) went through several
  broken iterations worth knowing about: (1) originally deleted all
  caches unconditionally before confirming a fresh copy was fetchable —
  any hiccup left a blank white screen with no recovery short of
  deleting the home-screen icon; (2) even after fixing that, it still
  did a full destructive wipe+reload even when there was NO update
  available. Current version: only touches anything if `reg.update()`
  actually finds a new service worker installing — in that case it lets
  the new worker cache its own assets and activate on its own
  (skipWaiting + clients.claim, already in sw.js's own lifecycle), waits
  for `controllerchange`, shows an "Updating…" → "✓ Updated" overlay, then
  reloads. If there's no update it's a pure no-op (message only, zero
  cache/page touch). The whole thing is wrapped in a 12s watchdog timeout
  so it can never hang. Note on iOS storage: a home-screen icon has ITS
  OWN isolated localStorage/cache/SW, separate from Safari and from any
  other icon of the same site — deleting an icon without exporting first
  loses its data permanently, and Safari "working fine" tells you nothing
  about whether a given icon's storage is broken.
  (3) A real-world report from the user's own device: "check for
  updates" mostly said "already on the latest version" even though a
  real update HAD landed (confirmed because the "what's new" sheet for
  the newer version showed up on the next cold launch) — and separately,
  the progress overlay sometimes froze partway ("Almost there…") and
  needed a manual reload to recover. Both traced to the same root cause:
  this flow trusted two browser-delivered signals — the `updatefound`
  event firing essentially synchronously with `reg.update()`'s promise
  resolving, and the `controllerchange` event firing once the new worker
  actually takes over — and neither is reliable enough to trust alone,
  particularly on iOS Safari (unconfirmed exactly which part, since this
  can only be tested in a desktop/Chromium preview here, not on the
  user's real device — sw.js's own lifecycle, self.skipWaiting() +
  clients.claim(), is unconditional and was already correct). Fixed
  defensively rather than chasing the exact engine quirk: (a) after
  reg.update() resolves, wait ~350ms before concluding "no update" —
  gives a slightly-late `updatefound` a chance to still arrive; (b) once
  `updatefound` DOES fire, also poll `navigator.serviceWorker.controller`
  every 400ms as a fallback for `controllerchange` never arriving; (c)
  if even the 12s watchdog fires while we know an update was found and
  started installing, don't report "nothing was changed" (actively
  false in that case) — reload on our own instead, since the new worker
  has very likely already activated by then. If this area breaks again,
  don't add more one-off timers — get a real device to test on, or at
  minimum get the actual browser/OS version from the report before
  guessing further.

- The global touchmove handler that blocks background/body scroll while
  a sheet is open (search "Block body scroll when any overlay is open")
  reads a counter, `_overlayCount`, that's also defensively reset to 0
  on every touchstart if a "safety check" thinks nothing is actually
  open — and that check used to be a hardcoded array of specific overlay
  ids. Every `.sheet-overlay` added after that array was written (this
  has happened repeatedly — whatsnew, verhist, daily-cat, daily-item,
  add-choice, once-add, task, color) wasn't on it, so opening any of
  those always looked like "nothing open" to the safety check, zeroed
  the counter on first touch, and silently disabled the scroll-blocker —
  which is what let scrolling inside that sheet scroll the page
  underneath instead, and could make a tall sheet's own close button
  drift out of reach with no way back except reopening the app. Fixed
  by checking `document.querySelector('.sheet-overlay.on')` instead of
  a maintained list — don't go back to a hardcoded list of ids for this,
  it will silently rot the same way again the next time a sheet is added.
  That fix alone wasn't the whole bug, though — reported as still
  happening on a real device afterward. The SAME handler's ancestor walk
  treated landing on `.sheet-overlay` itself (the dimmed backdrop, not
  just `.sheet`, the actual scrollable panel) as "inside the overlay,
  leave it alone" and skipped preventDefault there too. `.sheet` is
  `max-height:90vh`, so a sheet with enough content to need scrolling
  (Version history) never reaches the very top of the screen — there's
  always a sliver of bare, non-scrollable backdrop above it, and a
  gesture starting there (easy to do reaching for the top of a long
  list) hit that unblocked path and chained straight to the page
  underneath. Narrowed the check to `.sheet` only — the backdrop has
  nothing of its own worth allowing default touch behavior for.
  Lesson for both parts of this one: a fix that only checks the class
  it saw fail (`_overlayCount`) instead of re-reading the whole
  handler's logic can leave a second, adjacent bug in the same function
  untouched — when a bug report says a fix didn't work, re-derive the
  mechanism from scratch rather than re-checking only what was already
  changed.
  Even THAT fix wasn't enough — reported as still intermittent ("it
  worked... wait now it doesn't"), and the detail that actually
  explained it: "there's a scrollbar from the background scrolling...
  only after that one disappears can I scroll in versions". That's iOS
  momentum/inertial scrolling — if the user was scrolling with any real
  velocity right as a sheet opened, the background keeps coasting
  entirely as a browser-internal animation, with no more touch events
  left for ANY handler to call preventDefault on. No touchmove-based
  approach can stop a scroll that's already committed, no matter how
  correct its touch-target logic is — that's the ceiling this whole
  approach (both attempts above) was built against without realizing
  it. Replaced the entire touchmove-interception strategy with
  `_lockBodyScroll()`/`_unlockBodyScroll()`: set `document.body`'s
  `position` to `fixed` (saving/restoring `scrollY` via `top`) for as
  long as `_overlayCount` is above 0, in `_overlayOpen`/`_overlayClose`
  themselves rather than a separate listener. A position:fixed element
  can't be mid-scroll at all, so this stops an already-in-flight
  momentum scroll dead, not just future gesture attempts — verified via
  `window.scrollTo()` while locked having no effect at all, and the
  original scroll position being restored correctly on unlock, including
  through nested opens (two overlays open at once only unlocks when the
  second one — the one that incremented the count off zero — closes).
  If background scroll during a sheet is ever reported broken again,
  don't add a fourth touchmove special case — this class of bug is why
  the fixed-position lock exists now, and if it's not enough the
  problem is somewhere else entirely (worth checking: does anything
  else in this app set `document.body.style.position` or `.top`
  directly and clobber this while it's active?).
  Immediate follow-up once the lock landed: scrolling UP to the very
  top of a sheet (Version history specifically) could break scrolling
  entirely. `.sheet` had no `overscroll-behavior`, so hitting the top
  of its own content triggered iOS's native rubber-band/scroll-chaining
  into the now-`position:fixed` body — an ancestor that can't scroll at
  all, which is exactly the kind of edge case that class of interaction
  breaks on. Added `overscroll-behavior-y:contain` to `.sheet`, which
  keeps overscroll contained inside it instead of chaining anywhere.
  While in there, also implemented what was asked instead of the
  original close-button design: `.sheet` is 75vh (was 90vh), and
  Version history specifically has no close button at all — dismiss by
  tapping the visible backdrop (`.sheet-overlay`'s own onclick, already
  existed) or by pulling down once already scrolled to the top of the
  list (new gesture, scoped to `#verhist-overlay` only via a dedicated
  touchstart/touchmove/touchend IIFE — only engages when the drag
  starts with `sheet.scrollTop<=0` and is moving downward, otherwise it
  does nothing and normal scrolling proceeds). This pattern (no close
  button, swipe-to-dismiss, backdrop tap) is scoped to Version history
  only, not the shared `.sheet` component in general — other sheets
  (Edit project, category pickers, etc.) still have real Save/Cancel
  actions and keep their explicit buttons; don't assume this same
  swipe-dismiss treatment should extend to those without being asked.
  Follow-up: the release animation felt off ("not that smooth") on a
  short drag. Cause: the drag itself tracks the finger 1:1 in px, but
  the release animated to a flat `translateY(100%)` over a flat 200ms
  regardless of how much px distance that actually was — a drag that
  barely crossed the 80px threshold still had to cover the sheet's
  full remaining height in the same 200ms as a drag that was most of
  the way there already, so it visibly sped up right as the finger
  lifted. Fixed by computing the close/snap-back duration from the
  actual remaining distance in px (clamped between ~120-280ms) instead
  of a flat number, so the release reads as a continuation of the same
  motion instead of a different, faster one taking over.

- checkForUpdate() reliability, continued: even with the grace-period/
  polling fixes above, a real device still reported "already on the
  latest version" for an update that (per the user) only landed once
  the app was fully closed and reopened. That points at a different,
  more fundamental gap than event timing: `navigator.serviceWorker
  .register('sw.js')` was called with no `updateViaCache` option, which
  defaults to `'imports'` — meaning the browser is free to satisfy
  `reg.update()`'s fetch of sw.js from its own HTTP cache instead of the
  network, so the manual check can end up byte-comparing a stale cached
  copy against itself and correctly-but-uselessly conclude "no diff",
  while the browser's own separate automatic update timing (checked on
  relaunch, on a different schedule/cache policy) fetches a genuinely
  fresh copy later and finds the real diff. Registered with
  `{updateViaCache:'none'}` instead, which forces every update check to
  skip the HTTP cache for the SW script unconditionally. This is a
  registration-time option — it takes effect the next time `register()`
  runs (every page load already calls it), not retroactively on an
  already-active registration.
  `updateViaCache:'none'` alone still wasn't enough — confirmed on the
  user's actual iPhone (home-screen icon, standalone PWA, not Safari):
  manual check kept saying "latest", relaunching the app kept quietly
  picking up the real update anyway (no progress screen, just the
  What's New sheet on next open — confirming sw.js's own lifecycle was
  never the problem, only this page's detection of it). GitHub Pages
  serves sw.js with `Cache-Control: max-age=600` — confirmed via `curl
  -I`. Two ways to read that: either this WebKit version doesn't honor
  `updateViaCache`, or it does but `reg.update()`'s internal fetch still
  isn't guaranteed to ignore a *fresh-enough* cache entry regardless of
  that flag. Either way, stopped trying to make the SPEC-level API
  behave and instead forced it directly: `fetch('sw.js',{cache:
  'no-store'})` right before every `reg.update()` call. This doesn't
  need reg.update() to do anything differently — it just makes sure the
  browser's HTTP cache entry for sw.js is genuinely current by the time
  reg.update() reads it, network-cache policy or engine quirks aside.
  If a future report says update-checking is STILL wrong after this,
  the next thing to check is whether `fetch('sw.js',...)` itself is
  even reaching the network on that device (a browser dev-tools network
  tab on the actual device/OS in question, not another guess from here)
  — this file cannot get closer to root-causing an iOS-only bug without
  one.

- This app's own service worker is deliberately cache-first (see the
  navigate-handler gotcha above), which also means the LOCAL PREVIEW used
  to test changes during a session will keep serving an old cached copy
  of index.html after an edit — a plain reload is not enough to see the
  new file. Before checking any edit in the browser preview: unregister
  the SW and clear caches in that tab (`navigator.serviceWorker
  .getRegistrations()` → unregister each, `caches.keys()` → delete each),
  THEN reload. Confirmed once by diffing `document.styleSheets` cssText
  against the actual file on disk (via curl) — the file was already
  correct, the page just hadn't picked it up yet. Skipping this step
  reads as "my fix didn't work" when it actually did.

- Every bottom sheet's opening slide-up (`.sheet-overlay` → `.sheet`,
  shared by all ~12 sheets) used to key the transform transition off the
  SAME class the overlay's own `display:none → block` flip used
  (`.sheet-overlay.on`). Reported as "slides smoothly to one level, then
  makes a small jump" on a real iPhone. Root cause: a CSS transition
  needs a real rendered "before" frame to interpolate from, and
  `display:none → block` landing in the same style recalc as the
  transform change means there IS no such frame — different browsers
  resolve that ambiguity differently. Confirmed in this desktop preview
  by sampling the sheet's `getBoundingClientRect().top` every
  `requestAnimationFrame` right after triggering open: the very first
  sample was already at the final resting value — no interpolation ran
  at all here, the browser just skipped straight to the end state. iOS
  Safari apparently resolves the same ambiguity differently (a partial
  interpolation that then snaps the remainder) — same bug, two
  different-looking symptoms; neither is reproducible as "correct"
  behavior on any engine. Fixed by splitting the two changes across two
  guaranteed-separate paint frames: `.on` alone only flips visibility
  now (sheet stays at its resting off-screen transform); a second class,
  `.show`, is what the CSS actually keys the open transform off of
  (`.sheet-overlay.on.show .sheet`), added via a NESTED
  `requestAnimationFrame` (a single one wasn't reliably enough — its
  callback can still land before the `.on` frame has committed).
  `_overlayClose()` clears both classes together, not just `.on` — if
  `.show` were left behind, the next `_overlayOpen()` would add `.on`
  while `.show` is already present and both would flip together again,
  silently reintroducing the exact bug this works around. Verified via
  the same frame-sampling technique post-fix: one continuous monotonic
  ease from fully off-screen to rest, no stall, no jump, and repeat
  opens behave identically. If a similar "mostly smooth, then a snap"
  report ever comes up for some OTHER `display:none`-based
  show/hide-with-transition element in this app, check for this exact
  pattern first (a single class simultaneously toggling `display` and
  the transitioned property) before assuming it's a new bug.
  Follow-up once close got its own animation (see `_overlayClose`'s
  `SHEET_ANIM_MS` wait, added right after the above): `#verhist-overlay`'s
  swipe-to-dismiss gesture already animates the sheet off-screen itself
  before calling `close()`, so waiting out a SECOND, separate
  `SHEET_ANIM_MS` on top of that (the generic wait meant for the normal
  backdrop-tap/button close, where the sheet hasn't moved yet) left the
  dimmed backdrop sitting there for an extra beat after the sheet had
  already visually left — reported as "the window's gone, then a dead
  pause before you're back to the screen behind it." Fixed with an
  `instant` flag on `_overlayClose`/`VersionHistory.close` that skips
  straight to hiding when the caller already finished its own close
  animation. Any FUTURE sheet that gets its own custom pre-close
  animation (rather than just relying on `.show` removal) needs to pass
  `instant` too, for the same reason — the generic close always assumes
  it's starting the slide from scratch unless told otherwise.

- First-time users (4.16): (1) `Welcome` — full-screen `#welcome`
  (z-index 650, counts in _overlayCount like UpdateOverlay, scroll
  carve-out `.wel-body` in the sheet touchmove blocker) shown once on a
  NEW install: `DB._blank()` sets `settings.onboard:true` (existing data
  never has it; not in DEFAULT_SETTINGS, so Reset settings doesn't bring
  it back); startup opens it when set and not readOnly; "Start empty"
  (Welcome.finish) deletes it. Pages: 'install' only outside standalone
  (iOS steps if IS_IOS, else Android) → 'hello' (tabs, icons copied from
  the tab bar) → 'know' (data stays on the phone / backup; the Guide) →
  'start' (Start empty; Use a template since 4.25 — see STARTER TEMPLATES;
  AI "Coming soon", dimmed). 4.55 REDESIGN (picked on
  https://claude.ai/artifact/7zWMx9J6P1BhgWdEs53oCy — "explanation per tab…
  kinda like B… the black and grey dots… also A with the big text"):
  install (browser only) → 'hello' (app icon, "Welcome to Today", A's big
  centred title) → one page per tab ('today','overview','lockedin','stats',
  'settings' = Welcome.TABS: tab name in its colour, big centred title, one
  line; a picture of that tab on a tinted block, `_pic(tab)` — since 1.0
  "C", see TAB PICTURES below; 4.55–4.67.35 drew small `.wm-*` copies) → 'start'
  (4.62 "R3d", picked after two rounds on the welcome options page — round
  1's buttons/rows/greyed-out AI were "cheap"; lesson: mock options at real
  size with real pictures): title + "You can change everything later.",
  then three `.wel-opt` picture cards (158px, radius 22, on --wt-amber /
  --wt-sky / --wt-violet): the real picture at 80% on top (`.wel-opt-pic`,
  `.wp-*` classes: the template window with real TEMPLATES names — since
  1.0 its T2 tiles (`.wp-tg/.wp-tl`), Basics and Fitness picked — an empty
  Overview with a New project tile, an AI chat), the name and a line on the
  picture at the bottom over a fade to the card colour, a round white
  arrow. Template → Templates.open(true), scratch → Welcome.finish(), AI =
  `.wel-opt-off` with "Coming soon" in `--ai` violet. The blue button is
  visibility:hidden there (not removed) so the dots stay put. Gotcha: a
  card class `soon` collided with the Blocker page's global `.soon`
  (centred text + 64px padding) — hence `wel-opt-off`. 4.60–4.61 had the
  template picture with Start empty / Use a template as two footer buttons
  (`.wel-btns`, `#wel-alt`, `Welcome.primary` — gone). Menu's
  page (4.59, "include that you can customize and adjust everything
  there"): "Make it your own", the line starts with that, picture = Guide,
  General + Appearance, Data › Export. Blocker's page (4.61, "one page for
  the blocker, just say coming soon and then all the features"), between
  Stats and Menu like the tab bar: red label, title "Coming soon", the line
  lists the features; picture (asked for with a screenshot of another
  blocker: "a few example blocks similar to this", or a screen time chart)
  = "Daily limits": X / YouTube / Instagram / reddit.com rows with a
  plain glyph tile (no real logos), "Block after 15m" or "Blocked for
  today", today's minutes over a small bar (amber/red/green) and a mini
  switch (`.wm-blk/.wm-two/.wm-meter/.wm-sw`), on `--wt-red`. It shows although the Blocker tab is hidden by default. Bar dots
  (current = 20px black pill), filled blue `.wel-btn`, Skip top right
  (→ start; hidden on install/start), swipe left/right turns pages
  (`_wireSwipe`), a .3s slide-in per page. The pictures carry their own
  German via `Welcome._L(en,de)` inside `translate="no"` — I18N's text()
  now skips anything under `[translate="no"]` (also used for the app name
  "Today" in "Welcome to Today", which the DE layer would turn into
  "Heute"). Gotcha found while building: `.wm-ty span`/`.wel-choice span`
  greyed the `.wm-ico` icon tiles too (they're spans) — scoped with
  :not(.wm-ico). Translations land after a redraw (MutationObserver), so
  read translated text after a short wait in tests.
  4.56 install page = "I1" (same options page, "looks bad rn" about the
  4.55 one — a big blue block with only the icon and two chips): the
  phone's own menu as a picture (`.wel-sheet` in `.wel-ill-sheet`: iPhone
  = Safari's share sheet with its page preview on top, Android = Chrome's
  menu with its icon row; the entry to tap `.wel-shr.hl`, outlined blue),
  big title, one line with the Share glyph inline (`.wel-nw` keeps "Share
  ⬆," on one line — it broke before the comma). Picture and line carry
  their own German (the menus are in the phone's language), translate="no".
  "Continue in the browser" had NO German entry since 4.16 — added. 4.16 had a
  Menu > Guide > Welcome tour row to replay it; removed in 4.17 by request
  (to see it again for testing: `Welcome.open()` in the console, or clear
  the preview's storage). (2) `phoneLang()`: a new install (and
  Reset settings) starts in German when navigator.languages[0] starts with
  'de'; DEFAULT_SETTINGS.language stays 'en' (exports strip defaults —
  a device-dependent default would make that ambiguous). (3) Overview with
  NO project at all shows `.add-card` in `.add-block>.agrid.add-grid` (a
  project card's size, 104x117 measured) → A.newProject; the add grid is
  skipped by wireOverviewDrag (no data-cat, no pid — reordering it would
  write [null] into projectOrder). (4) Menu > Guide > War Room
  (`#p-guide-war`, in SETTINGS_SUBPAGES, back → guide). Its row icon is a
  warning triangle (4.19, option A of eight tappable samples): one white
  path, rounded triangle scaled .88 around 12,12 with the exclamation cut
  out (evenodd), so it works on any background. 4.17's hand-drawn chess
  knight was called ugly — don't bring it back.
- TAB PICTURES = "C" (1.0, picked on https://claude.ai/artifact/XP1qc23y8SMWXhu5yJ2Qrw
  — "i wanna improve the pics on the welcoming pages"; Now / A phone / B
  real cards / C moving phone, keep the page): `Welcome._pic(tab)` draws a
  phone (`.wv-phone`, 288 wide, 7px bezel, top 26px, cut off by the
  picture's bottom; `.wel-ill.wv-ill` = position:relative, no padding) with
  the top of that tab as the app looks now, at real size (375 wide,
  `.wv-scr` zoom .7307) with a status bar, and one thing happening on a
  loop (CSS keyframes `wv*`, restart each time the page is drawn): Today
  ticks "Plan the week" (a finger dot `.wv-fing`, green tick, row folds,
  6s); Overview lifts Personal and swaps it with Daily (3.4s, alternate);
  Tasks taps ≡, the view dropdown, List view, back (7s); Stats sweeps the
  N2 ring (a conic mask on `--wv-sweep`, @property) and grows the bars
  (6s) — the ring drawn like renderPieChart: green done + light green
  skipped (1.0.48, "should also show the skipped light green in the pie
  chart"; 113 / 9 / 48 = 72%); Blocker's YouTube limit runs out → "Blocked for today" (6s); Menu
  taps Appearance → Dark, the screen turns dark (`.wv-dk` = dark tokens,
  8s). Own `wv-*` classes, its own German via `_L` (translate="no"),
  aria-hidden; the Menu icons are the app's real ones (copied); the
  Today date and the Stats day labels are real dates (chDM). Reduced
  motion = the first frame. Finger positions are screen px — re-measure
  if a row moves (getBoundingClientRect / (width/375)). Gone: `.wm-*` CSS,
  `Welcome._ico`, the `.wp-tr/.wp-box/.wp-tt/.wp-card` rows.
  WHITE, NOT PASTELS (1.0, "K1" on https://claude.ai/artifact/EWqb8RZTv2gNMWoXndRtjx
  — "i think the colors are the problem… or the color combo", then "i
  like white"; the page also has grey, one blue, cool / warm families,
  muted, bold and black — keep it): every picture block (`.wel-ill`, the
  install page's too) and the three start cards (`.wel-opt`) are
  var(--card) with a soft shadow (0 1px 3px .06 + 0 6px 18px .05); the
  start cards' arrow circle is var(--pg) (white on white didn't show); in
  dark mode the tiles/cards inside the start pictures get a 1px var(--line)
  outline (same colour as their card, a shadow doesn't show); the install
  sheet has a 1px ring. TABS has no `bg` any more; the --wt-sky/indigo/
  amber/green/grey/red/violet tokens are gone (--wt-blue stays: the
  install picture's marked row).
- TEMPLATE WINDOW = "T2" (1.0, same page — "the template window is really
  unclean and bad design", "i like T2"): `.sheet.sh-win` with the edit
  windows' bar (centred "Templates", blue "Add N" top right, grey and
  disabled while nothing is picked — `.sh-save:disabled`), the templates as
  `.tpl-tile` buttons two per row (tinted emoji tile, name, line, a round
  tick top right; picked = blue ring + blue tick; nothing left =
  "Already added", dimmed, disabled, no tick), then "What gets added" — one
  `.opt-group` (`#tpl-sel`) with a `.tpl-r` per part of the picked
  templates: its kind's icon on its colour (`_KIND`: habit green, To-do
  blue, List amber, Tracker indigo, Scheduled red), name, "<template> ·
  detail", and the app's `.switch` (on = added). State: `_rows` (every part
  not there yet), `_on` (picked templates), `_off` (switched-off rows);
  a switch's change comes SWITCH_MS late, so `_sync()` reads the switches
  back before any redraw or Add. Picking a template again turns all its
  parts back on. The old one (4.25–4.67.35): left title, a hint, one card
  per template with a tick box that folded out ticked items, Add as a row
  at the bottom.
- STARTER TEMPLATES (4.25, `TEMPLATES` + `Templates`, `#tpl-sheet-overlay`,
  z-index 660 so it opens over the welcome screens): opened from the
  welcome start page ("Use a template", `Templates.open(true)` → Welcome.
  finish() after Add) — only there since 4.67.31 (Overview "+" > Template was
  removed: "remove the templates on + in overview"). Basics, Student,
  Fitness, Work & focus, Routines. Several can be picked (the window: see
  TEMPLATE WINDOW above). It ONLY ADDS: an item whose name already exists (project,
  habit text, calendar text — in EITHER language, `_find`) is left out;
  a template with nothing left reads "Already added" (disabled); a Habits
  project / category of the same name is reused. Names are created in the
  current language (`[en,de]` pairs) — they're user data, not I18N. One
  template → no category; 2+ templates, or a user who already has
  categories → each template's own category (`cat`). Habits projects are
  created on their first ticked habit (the first ever becomes
  habitsProjectId). No made-up history. Basics' To-do teaches the app:
  SHORT titles (Today's rows with a badge fit ~25 characters on a 375px
  phone — "Swipe me right to skip me for today" was cut off) and the
  explanation in each task's notes. A new template needs: entry in
  TEMPLATES (sub, cat, hp map, items), unique names vs the others.
  Changing a template's wording later = old installs won't match it as
  "already there" (dedupe is by name).
- QUOTES (4.36, "quotes from Luke Belmar and old stoic philosophers… for
  the loading screen", then "the loading bar at the very bottom, the text
  very big, slow enough to read the quote"): `QUOTES` = [en, de, author,
  author de] — since 1.0.55 ONE quote, the user's own ("i want all quotes
  replaces with this: Step by step, day by day in everyday way im getting
  better and better - Luke Belmar"; written as "…, in every way, I'm…",
  German "Schritt für Schritt, Tag für Tag, in jeder Hinsicht werde ich
  besser und besser."). QuoteText.pick already copes with one. Before: 38
  since 4.38: Stoics (old public-domain translations, German our own),
  Diogenes, and Luke Belmar (git before 1.0.55 has them). Add Belmar lines ONLY when
  the user gives the exact text (copyright; the funny ones like "Never do
  business with a brokie" are wanted). New entries use double-quoted JS
  strings (apostrophes). SHOWN ONLY ON THE UPDATE SCREEN. 4.36–4.37
  showed a quote screen (`QuoteSplash`, `#qsplash`) on every start (Menu →
  General → Quote at start, `settings.startQuote`, skipped on a new install
  and on the reload after an update via sessionStorage 'lifeos-noquote');
  4.38 took it off the start ("only for updating for now") and 4.39 deleted
  it entirely ("we don't need it, we will just use the update screen") —
  splash markup, CSS, show/hide, the switch, the setting, the noquote key
  and the Developer "Loading screen" button are gone; git 83e5b42 has it.
  What's left is `QuoteText` (pick: random, never the same twice in a row,
  'lifeos-quote' = last index; `readMs(text)` = 1.8s + 0.32s per word,
  3.5–7s; `fill(textId,byId,i)`), used by `UpdateOverlay.show(i)`. Menu →
  Developer has one Updates card: Advanced update info (switch) and "Update
  screen" (Quotes › — `#p-devquotes`, `renderDevQuotes`, `.qrow` — was
  removed in 1.0.56 with the one-quote change: "we no longer need quotes in
  dev mode"; so was the page's bottom note "Only you see this page…":
  "remove the text note in dev"), a blue `.btn-row` action ("blue like all the other ones" — the
  app's action rows are blue text, no arrow; rows with › open a page).
  The card is rendered by `renderDevPage()` (`#dev-updates`, from
  _renderPage('dev')). Text: ui-serif (New York on the iPhone, nothing
  downloaded — the preview shows a fallback serif) italic 34/42,
  `text-wrap:balance`; the longest quote (#23) is 6 lines at 375px. The
  update screen (opaque var(--pg)) has the quote in the middle and
  "Updating" + the bar at the very bottom (`.qs-foot`, 24px above the safe
  area, 160px track).
  THE BAR (4.38, "make the bar animation smoother"): `LoadBar(id)` moves a
  full-width fill with `transform:translateX()` every rAF frame (it was a
  `width` transition — layout every frame — and on the update screen it
  jumped in steps 35/65/85 from the worker's states, each easing to a
  stop). The track clips it (overflow:hidden + isolation:isolate), so the
  front end stays round. UpdateOverlay: from show() it creeps toward 85%,
  A·(1−e^(−t/τ)), τ = readMs/2; `done()` continues from the current spot
  at the creep's current speed along a cubic Hermite to 100% when the
  reading time is up (≥1.3s), ending at speed 0 — no kink, no stop. The
  worker states no longer drive it (`progress()` is gone). Every reload
  after done() waits `UpdateOverlay.wait(min)` so a fast update doesn't
  cut the quote off. Developer → "Update screen" = `UpdateOverlay.demo()`
  (show, done() after 1.8s, hide after wait() — no network, no reload).
  Measured in the preview at 50ms samples: never backwards, ≤2.2% per
  50ms, no jump at the hand-off. demo() ties its timers to its own run
  (`_demoRun`), so a leftover timer can't close a later demo.
- DEVELOPER MODE (4.24, "a switch… where I can test stuff… but I don't
  want everyone to see it… you need an access code"): Menu > General >
  Developer > Developer mode (`settings.devMode`, default false, in
  DEFAULT_SETTINGS). Turning it on opens InputSheet with `{secret:true}`
  (dots via -webkit-text-security, number pad; normal calls reset both)
  and compares the SHA-256 of the entry with `A._DEV_HASH` — the code
  itself is NOT in the repo (public) or this file; the user has it. Only
  a casual lock: anyone can set devMode in storage or brute-force 6
  digits offline. While on, Menu shows a Developer row (`#settings-dev`)
  → `#p-dev` (in SETTINGS_SUBPAGES): Welcome screens / Add to Home Screen
  · iPhone / · Android via `Welcome.open({install:false|'ios'|'android'})`
  (replays never touch settings.onboard), then the Updates card (see
  QUOTES). New test tools go on #p-dev.
  TRY OUT (Developer → Try out, under Version): switches for looks being
  compared on the phone, kept in localStorage on that device only (not in
  the data, not exported). Remove each one (switch, CSS, setter, key) once
  the user has picked. None at the moment (4.67.21). Was: "Header buttons without background" (4.67.3, kept in 4.67.21 —
  "test how the buttons look without the white window behind them… back,
  + and the menu button in Tasks"): 'lifeos-hbare' → `body.hb-bare`
  (`applyHeaderBare`, `A.setHeaderBare`) clears the white square of
  `.hh-btn/.hdr-add/.menu-btn/.back/.edit-proj-btn` inside `.page` (sheets
  untouched); size, tap area and the SQ press stay. Before: the day bar
  arrow F1/F3 switch (removed once F3 was picked).
  "Number keyboard" (4.67.8, "the word suggestion is still showing on the
  keyboard when I open a tracker… not flicking, just showing") — DECIDED in
  4.67.11: of three ways tried on the phone (the hidden helper as before;
  the helper carrying the field's exact attributes; no helper), the user
  reported "the field itself, window fades in — I see no word suggestion".
  So iOS showed the bar for the HELPER field (whatever its attributes), not
  for the real one. Now there is no helper: `_focusSoon(inp,onRelease)` on
  iOS adds `.kbd-in` to the window (it sits in place and fades in, opacity
  .2s, instead of sliding up — nothing off screen for iOS to scroll to) and
  focuses the real field inside the tap (or on the finger's release for a
  window opened by a hold, `_onRelease`); off iOS a plain focus after the
  slide. Gone: the helper input, the drawn caret (`.sh-val-c`,
  `.sh-val.mirror`, `_mirrorCaret`), `kbMode`/'lifeos-kbmode' (a stray key
  may stay on the phone; nothing reads it), `A.setKbMode`, the Try out rows.
  `_overlayClose` blurs a focused field inside the closing window, so its
  keyboard goes down with it. The fade really fades since 4.67.11: the
  sheet was drawn opaque while _overlayOpen measured it, so the fade began
  at 1 and reversed two frames later — `_focusSoon` sets opacity 0 with no
  transition first (fade in .2s, out .13s = SHEET_ANIM_MS). Confirmed on
  the iPhone ("good"): keyboard up, no word bar, from Overview and Today.
- Calendar import (4.16, Menu > Data > Import calendar, `IcsImport`):
  file input `#ics-file` (.ics, or Google's .zip — `_unzip` reads the
  zip's central directory, stored or deflate-raw via DecompressionStream).
  `_parse` unfolds lines, skips nested blocks (VALARM), reads SUMMARY,
  DTSTART (UTC 'Z' → local day via dStr, otherwise the date as written),
  RRULE/RECURRENCE-ID (= repeating, LEFT OUT: one-time Calendar tasks
  can't represent them, and a wrong next date is worse than none), STATUS
  CANCELLED (left out). Past and already-present (text+date) events are
  left out too; the window lists the rest with a tick each (`.ics-row`
  labels — NOT .opt-row, so TAPPABLE/press-grey/hold handlers leave them
  alone) and counts what was left out; Import N → `DB.addOnceMany` (one
  save). Tested with a real Python-built Google-style zip (2 .ics + a
  txt), escapes, folding, alarms, Z times. Loop variables must not be
  called `t` — it hides the global translate t() (caught in review).
  URL / account sync (Google OAuth, iCloud) is NOT built: a static site
  can't fetch calendar URLs (CORS) without a proxy.
- Hold to complete is OFF by default since 4.15 (`DEFAULT_SETTINGS.
  holdToComplete:false`; asked for after I flagged it as the worst
  first-day trap: a new user's tap on a tick box did nothing). Existing
  users keep their stored value. Exports drop settings equal to the
  defaults, so an export made before 4.15 by someone with it ON has no
  key — `A.importData` set it back to true when the export's
  lastSeenVersion was older than 'Beta 4.15' (gone with the text import
  in 4.67.20: a backup file keeps every setting as stored).
- Hold to complete shows NO progress while holding (3.79, by request): the
  grey bar that filled under the row (`::before` driven by `.holding`/
  `.snap`) and those classes are gone; the hold still completes after
  700ms with the click sound (Menu > General > Sounds).
- The "Hold to complete tasks" gesture (global `touchstart` handler,
  search "HOLD TO COMPLETE") has its own separate completion dispatch
  from the normal tap path (a checkbox's native `onchange`) — the two
  are NOT the same code path, and it's easy to update one without
  realizing the other needs the same fix. Bit exactly this way once
  already (`.switch` inside a TAPPABLE row) and again here: a one-time
  task's row (`data-once`, in Tasks > Calendar) completes correctly via
  its checkbox's `onchange="A.completeOnce(...)"` on a normal tap, but
  the hold-gesture branch for non-`.cali` rows only checked
  `data-li` vs "anything else" and fell through to `A.done(cb)` for a
  one-time row — which reads `data-key`/`data-text`/`data-sec`, none of
  which a `data-once` row has, so it silently called
  `DB.completeTask(null,null,null)` (touches nothing in `dailyOnce`,
  just adds a bogus null-key archived entry) while still fading out and
  removing the DOM row on its own timer. Looked completed right up
  until that view next re-rendered from data that still had the item —
  reported as "ticked it off, it just reappeared again." Fixed by
  giving that branch the same three-way `data-once`/`data-li`/else
  check the `.cali` branch above it already had. If a *different*
  completable row type gets added later, grep for
  `hasAttribute('data-` in that touchstart handler and make sure the
  new type is handled in BOTH branches (`.cali` and the `.ti`/`.wri`
  one), not just wherever its own `onchange` lives.

- ROOT CAUSE of the "dead space"/strip under every sheet AND the footer
  tab bar "jumping" on close (took five rounds; four were blind guesses
  that each got reverted): on the user's iPhone (iOS, installed
  standalone PWA, 393x852) the `position:fixed` body scroll lock shrinks
  the layout viewport from 852 to 793 — exactly the 59pt top safe area —
  for as long as it's applied. `window.innerHeight` goes 852 -> 793, every
  `position:fixed` element (sheet, backdrop, tab bar) is laid out against
  the shorter viewport and stops 59pt above the physical bottom, and the
  page cannot paint into the strip below it at all (only the html
  background color shows). The tab bar jumped because it moved up when
  the lock went on and back when it came off. Found only by adding a
  TEMPORARY on-device readout (innerHeight/screen/visualViewport/vh
  units/safe-area/rects + a lock toggle) to Version history and having
  the user screenshot it with the lock on and off: lock on -> sheet
  bottom 793 + strip; lock off -> 852, no strip. When a rendering bug is
  device-only and reproduction fails in preview, ship a diagnostic like
  that after the FIRST failed guess, not the fourth.
  Fix (superseded in 3.14 — pages now scroll in their own frames and the
  lock is overflow:hidden on the active page, see that entry):
  `_lockBodyScroll` used `overflow:hidden` on `<html>` (no viewport
  change) when `navigator.standalone===true`, and kept the original
  `position:fixed` body lock everywhere else. `_lockMode` remembers which
  was applied so unlock undoes the right one. Since 2.19 a document-level non-passive `touchmove` (search "While a
  sheet is open nothing behind it may scroll") also cancels any drag that
  would scroll the page (backdrop drags, and sheet drags at a scroll
  boundary), plus `touch-action:none` on `.sheet-overlay` / `pan-y` on
  `.sheet`, because overflow:hidden on <html> alone doesn't stop touch
  scrolling on all iOS versions. Trade-off to know about:
  the fixed lock existed because it stops an already-in-flight iOS
  momentum scroll dead; `overflow:hidden` may not, so background
  scrolling coasting behind a sheet is the thing to check first if that
  old report comes back on the installed app.
  Things that did NOT help and were removed: extending the
  sheet/backdrop past the bottom edge, recoloring `<html>` to the sheet's
  color, making Version history taller. Lesson: also read an annotated
  screenshot literally — one of those guesses came from picking the
  easiest reading of a circled region.

- Switches (3.87, "laggy… when on and turning off, right at the beginning it
  bumps"): two causes. (1) Pressed while ON the knob stretches left (width
  22→27 AND translateX 20→15); width ran .2s and transform .25s, so its
  right edge poked out ~1px and came back — now both .25s, same curve, right
  edge constant (x+w=42). OFF→pressed only widens rightward, which is why
  only turning OFF bumped. (2) Every switch's onchange saved all data
  (DB.save = JSON of everything, photos included) and redrew a page inside
  the tap, delaying the knob's first frames on the phone. A document-level
  CAPTURE 'change' listener now stops a `.switch` input's change and runs
  its inline onchange SWITCH_MS (260ms) later, after the slide; rapid
  re-taps collapse into one call with the final state. New switches need
  nothing extra. Side effect to know: for those 260ms the setting isn't
  saved yet (a re-render in that window shows the old state).
- `body.kb-open` (hides the tab bar/FAB while typing) is set on focusin
  only for fields that bring up a keyboard (`_isTypingField`: textarea,
  and inputs other than checkbox/radio/range/buttons/color/file/hidden).
  It used to match any `input`: Android focuses a switch's checkbox on tap
  (iOS doesn't), so on a Samsung flipping a Settings > Menu switch hid the
  whole tab bar until leaving the page — looked like the Menu setting
  didn't apply live, while it actually had. Anything Android-only that
  "disappears until you navigate away" is worth checking against focus.

- The footer tab bar is ALWAYS visible now (it used to hide on project
  pages / Daily and while a sheet was open, with a timed show/hide dance
  around slides — all removed in 2.23 at the user's request "for now").
  Only `body.kb-open` (keyboard) hides it. Project pages therefore have the
  normal 118px bottom padding, and `TabBar.current()` decides which tab is
  lit on pages that aren't tabs. Tabs can also be switched off in Settings
  > Menu (`settings.hiddenTabs`, `TabBar.applyTabs`). If hiding is ever
  wanted again, don't resurrect the timers blindly: hiding before a slide
  looked unfinished, so it has to be deferred until the moving page covers
  the bar and shown immediately when something slides back.

- Header-button dropdowns (3.27): Overview's "+" (Category / Project) and
  Tasks' view button (Tasks / List / Calendar, current one checked) open the
  same floating list DSel uses, right under the button — `DSel.menu(btn,
  opts,cur,pick)` (the list-building/positioning part of DSel is `show()`;
  customSelect rows still go through `toggle`). They used to open AddChoice
  bottom sheets; asked for as "a normal drop down". Daily's "+" and project
  pages' "+" were not part of the request and still use their windows.
  Tab bar icons (3.60, asked for by description): Today = the tick box
  (Tasks' old icon), Overview = one rounded square split by one horizontal
  and one vertical line (was four small squares), Tasks = a list (three dots
  + lines). Stroke 1.7, outer 3.5..20.5 like the others; the Menu rows reuse
  them via `tabIco()`. The list's getBBox centre reads 11.57 because round
  line caps aren't in the bbox — with them it spans 3.5..20.5, centred.
  Project type names (TYPE_OPTS): To-do, List, Tracker, Habits (3.75, was
  "Daily" — only the name; the stored type value stays 'daily').
  Project type icons (3.33, `TYPE_ICONS`): To-do = tick box, List =
  bulleted list, Tracker = rising chart, Daily = loop — picked from mockups
  (a scale and repeat arrows were the alternatives). Shown only in the Type
  dropdown's open list: a DSel option can carry `ico` (SVG markup), drawn
  before its name (`.dsel-ico` + `.dsel-lbl`).
  Default project emoji is 📁 (3.34, was 📋) — new projects, the icon
  field's placeholder/fallbacks and `iconOrPhoto`; `DB._migrate` turns any
  existing '📋' into '📁' (it was the default, so almost never chosen).
  Project photos (3.34): a photo with see-through pixels is SAVED as a
  transparent PNG and shown over the project's color tile (`.aico`'s
  tintStyle), so a later color change shows through. Before, it was
  flattened to JPEG onto the color picked at save time (a transparent
  `photoRaw` existed only while the sheet was open), so reopening the
  sheet and picking another color changed nothing. Opaque photos are still
  small JPEGs. Photos saved before 3.34 keep their baked-in color until
  re-picked.
  Naming: "one-time tasks" (`dailyOnce`, `onceRow`, OnceAddSheet) are
  SCHEDULED TASKS on screen since 4.67.33 ("lets rename calendar to Scheduled
  tasks"): Today's section, Today's calendar legend, the Tasks view and Menu
  → Tasks → Open on ("Scheduled tasks"), Overview "+" and the window title
  ("Scheduled task"), the Trash badge ("Scheduled"), "No scheduled tasks
  yet.", templates; German Geplante Aufgaben. "Import calendar" keeps its
  name (it imports a real calendar). Before that they were called just
  CALENDAR on screen everywhere since 3.58 (3.34 had "Calendar
  task(s)"): the window title, Daily's "+" entry, Daily's section, Today's
  section, Tasks' view, Trash; empty state "Nothing in the calendar yet."
  The stored archive tag stays `section:'One-time'`; code names unchanged.
  3.30: after a dropdown was closed by tapping elsewhere, the next tap on
  its button did nothing — DSel swallowed EVERY click for 450ms after an
  outside press. Now it swallows only the closing tap's own click (a click
  on the touched element or on a button containing it), within 700ms.
- DSel dropdowns (customSelect/DSel — Language, Day starts at, Tasks shown,
  Reset a project, and since 2.61 the Task window's Priority/Project rows)
  render their open list (`.dsel-menu`) as a floating element appended
  straight to `document.body`, not nested inside whatever row opened it.
  The global touchmove blocker that stops the page scrolling behind an open
  `.sheet-overlay` (search "While a sheet is open nothing behind it may
  scroll") only carved out `.sheet` itself as scrollable — so a DSel menu
  opened from a row THAT LIVES INSIDE an already-open sheet (exactly what
  the Task window's Priority/Project rows do) got every touchmove inside
  it treated as background scroll and blocked outright: reported as "the
  dropdown doesn't work, I can't scroll." DSel dropdowns opened from a
  Settings page never hit this, because no `.sheet-overlay` is open there
  (`_overlayCount` is 0) and the blocker returns immediately. Fixed by
  adding `.dsel-menu` to that blocker's carve-out alongside `.sheet`. If a
  future floating element (another menu/popover appended to body rather
  than nested in the sheet) needs to scroll while opened from inside a
  sheet, it needs the same carve-out, not a new one-off case.
  3.45: DSel closes on scroll (capture listener) — but only for real
  scrollers (a page/sheet). Scroll events of the document itself are
  ignored: since 3.14 the document never scrolls, so they're iOS's
  rubber-band bounce. A drag that slid off an open dropdown bounced the
  document, closed the list, and the bounce still settling closed the list
  again right after it was reopened. `html` also has overscroll-behavior:none.

- iOS: a `position:fixed` sheet is anchored to the LAYOUT viewport, which
  does NOT shrink when the on-screen keyboard opens — only the VISUAL
  viewport does. From iOS's point of view a sheet sitting at `bottom:0`
  is now BEHIND the keyboard, so it auto-scrolls the whole document to
  bring the focused input back into view — and because fixed positioning
  on iOS tracks that same scroll instead of staying put, the sheet AND
  the page behind it visibly jump together. Reported as "it's not just
  the edit window that moves, the background does too." This is the
  same root cause as the tab bar/FAB hiding while typing (see the
  comment right above this fix) — just with an interactive sheet, which
  can't simply be hidden. Fixed (2.73) by tracking `window.visualViewport`
  directly and lifting the open sheet by the keyboard's height via an
  inline `bottom` style (composes fine with the existing open/close slide,
  which only ever touches `transform`) — once the sheet already sits
  right above the keyboard, iOS has no remaining reason to auto-scroll
  the document, so the background stops moving too. Reset on `focusout`.
  Only verified with a simulated `visualViewport` resize in this desktop
  preview (there's no real virtual keyboard here) — this is the standard
  fix for this well-documented WebKit behavior, but still needs
  confirming on a real iPhone; if it's not enough there, the next thing
  to check is whether `visualViewport.offsetTop` is actually nonzero
  during the real keyboard animation (it's assumed to track any residual
  page scroll) rather than guessing at more one-off timers.
  2.96 — reported: Android pushed tall sheets (New project) past the top
  of the screen, and on iPhone the background still moved. Causes: (1)
  nothing capped the sheet to the VISIBLE height — a 75vh/88vh sheet
  (vh = the full screen) lifted above the keyboard, or placed in an
  Android layout viewport the keyboard had already shrunk, simply didn't
  fit; (2) the lift only happened after the keyboard animation, by which
  time iOS had already panned the page up to reveal the field, and
  nothing undid that pan. Now ("must track the KEYBOARD"): while a typing
  field in a sheet has focus, the sheet gets `.kb` + `--kbvh` (max-height
  = visible height - top safe area - 12px, beats per-sheet max-heights
  with !important) and the focused field is scrolled into view inside
  it; any visual-viewport pan (offsetTop>0) is scrolled back to the
  locked position; and on iOS the sheet is lifted by the last measured
  keyboard height (localStorage 'lifeos-kb', else 40% of the screen)
  BEFORE the field focuses. 2.96 did that lift on touchstart — the
  background stopped moving, but the keyboard never opened: moving the
  field out from under the finger mid-tap makes iOS drop the tap, so the
  field never got focus. 2.97 takes the tap over instead: on touchend of
  a real tap (no >10px move) on a text field in a sheet, with no field
  focused yet, it preventDefault()s the native focus, lifts the sheet,
  and calls `field.focus({preventScroll:true})` itself — still inside the
  touch gesture, which is what lets iOS open the keyboard. Text fields
  only (date/time open pickers); a tap on an already-focused field stays
  native (caret placement); undone after 600ms if no focus followed.
  General lesson: never move/restyle the element under the finger between
  touchstart and touchend on iOS if the tap itself must still work.
  The lift formula (innerHeight - vv.height - vv.offsetTop) already gives
  0 on an Android that shrinks the layout viewport itself, so Android only
  gets the height cap. Verified by overriding visualViewport.height/
  offsetTop in the preview; whether the iOS pre-lift fully stops the pan
  needs the real phone — if it doesn't, ship an on-device readout of
  innerHeight/vv.height/vv.offsetTop/scrollY during focus (see the
  "dead space" entry) before guessing again.
  3.10 — the lift itself was the problem: "it looks best if nothing moves
  and the keyboard goes over everything", plus "make all the input windows
  high enough so it doesn't cover them". The lift, the `.kb`/`--kbvh`
  height cap and the iOS pre-lift are gone. Now `KbFit.fit(sheet)` runs in
  `_overlayOpen` (before the slide-up, and again one frame later) for any
  sheet with a text field and sets its `height` so every visible text field
  (a tall notes box: its first 88px) ends 16px above the predicted keyboard
  top, including the first `.sheet-save` when that still fits; capped at
  screen - top safe area - 12px. Predicted keyboard = largest measured
  (`lifeos-kb`, only ever raised; iOS number pad is shorter than the text
  keyboard) or 46% of the screen. A MutationObserver re-fits (grow only)
  when an open sheet's content changes. While typing, the sheet gets extra
  bottom padding for the covered part so a field that still can't fit
  (New project's emoji/Window size) is scrolled up INSIDE it; on iOS that
  scroll happens in the tap takeover before focus (only for such fields —
  fields above the line get a plain native tap). Android: viewport meta
  has `interactive-widget=resizes-visual`, and if the layout viewport still
  shrinks, the sheet gets a negative `bottom` so it stays put. Verified with
  an overridden visualViewport.height in the preview; the real keyboard
  height and iOS's pan behavior need the phone.
  3.16 — reported: "when the keyboard opens the whole app bumps up and
  down". Read as: iOS slides the view (visual viewport offsetTop) to reveal
  the natively-focused field — even one already above the keyboard — and
  sync()'s scrollTo(0,0) snaps it back = up then down. 3.10 had narrowed
  the iOS tap takeover to fields the keyboard would cover; now EVERY first
  tap on a text field in a sheet is taken over again (preventDefault on
  touchend, focus({preventScroll:true}) inside the tap; covered fields are
  also scrolled up inside the sheet first), and every sheet's auto-focus
  (`setTimeout(...focus...,300)`) uses preventScroll. Unconfirmed on the
  phone, so `KbDiag` records the last keyboard opening (max offsetTop =
  "view slid", innerHeight before/after, keyboard height, 'tap' = takeover
  or 'native') in 'lifeos-kbdiag' and Settings > App shows it as a small
  "Keyboard check" line. If the bump persists, read that line off the
  phone before changing anything: slid>0 with 'tap' = preventScroll isn't
  enough on iOS; page height changing = the layout viewport resizes (then
  sync's negative `bottom` is what moves). Removed in 3.47 after the phone
  showed "view slid 0px · page 852→852 · switch · iOS 18.1" — settled.
  3.19 — confirmed on the phone: the first tap no longer bumps, but tapping
  from one field to ANOTHER still did (it was left native). The takeover now
  covers any tap on a text field that isn't the one already focused ('switch'
  in KbDiag; the "covered?" line uses the real visible bottom when the
  keyboard is up), and puts the caret at the end of the field's text
  (setSelectionRange in try/catch — number inputs throw). A tap on the
  focused field itself stays native so the caret can still be placed.
  Also by request: no word suggestions/autocorrect anywhere — `_noSuggest`
  sets autocomplete=off, autocorrect=off, spellcheck=false on every typing
  field (at load, and on touchstart/focusin for fields rendered later). iOS
  may still show an empty or AutoFill-only bar above the keyboard; pages
  can't remove that bar entirely.
  1.0 ("when creating categories the word suggestions is up in the beginning
  and vanishes as soon as i start typing… same for projects", then "it
  doesnt show anything its mostly empty. I think it showed my name once"):
  that was the AutoFill bar — "Project name" / "Category name" look like a
  name field to iOS, which ignores autocomplete="off" for AutoFill; the bar
  hid once the typed text matched no contact. `_noSuggest` now also gives
  every typing field name="search<N>" (no forms exist, nothing reads it):
  WebKit doesn't AutoFill fields with "search" in their name. Confirmed on
  the iPhone (2026-11-16, "is also fixed"). If it ever comes back, the next
  step is the placeholders and titles (avoid the word "name"/"Business"
  next to the field).
  4.42 — tracker "+" (`TrackerAddSheet.open`) focuses its field
  SYNCHRONOUSLY right after _overlayOpen, inside the tap on "+" ("it should
  open the keyboard automatically"): a focus inside the user's tap is what
  lets iOS open the keyboard (number pad); the 300ms `_autoFocus` only
  placed the caret on iOS. preventScroll:true, same as the tap takeover.
  Verified here only that focus lands synchronously; the real keyboard
  needs the phone. Other windows still use `_autoFocus` (not asked).
  1.0 REPLACED that ("from Overview the input window is so far up it's not
  visible… from Today the height is right but the keyboard doesn't open…
  should be the same everywhere"): focusing the field while the sheet is
  still off-screen made iOS pan to it, so the window landed too high; from
  Today (TrackerDaySheet, 300ms _autoFocus) there was no keyboard. Both
  tracker windows now call `_focusSoon(inp)`: on iOS it focuses a hidden
  1px helper input (same inputMode) INSIDE the tap — that opens the keyboard
  without anything to pan to — and hands focus to the real field after the
  slide (SHEET_ANIM_MS+60, preventScroll; skipped if the sheet closed);
  elsewhere a plain focus after the slide. Untestable here (no iOS
  keyboard); if it still jumps, ship a readout of vv.offsetTop/innerHeight.
  Beta 1.0 follow-up ("not clean opening… for a millisecond a word
  suggestion above the keyboard pops up and then vanishes"): that hand-over
  of the focus from the helper to the real field was it — moving focus
  between two fields by script reloads iOS's keyboard, and its suggestion
  bar flashed for a frame. Now the helper KEEPS the focus until the window
  closes: its `input` copies the text into the real field (+ _shFitVal),
  Enter is passed on as a keydown on the field, and the field shows a drawn
  blinking caret (`.sh-val-c`, `.sh-val.mirror`; before the "0" while
  empty — `.empty` — like iOS; it takes no room, the unit doesn't move).
  The helper has every no-suggestion attribute from the start and a
  transparent caret (iOS would draw its caret top left). `_overlayClose`
  blurs it (and clears the mirror without waiting for the blur event —
  the preview tab often has no window focus and then fires no blur events
  at all), so the keyboard goes down as the window closes. The tap
  takeover swallows a tap on that field while the keyboard is up (no focus
  move = no flash; the caret is always at the end anyway); with no keyboard
  (hold-to-complete opens the window from a timer, outside a tap) the tap
  focuses the real field as before. Tested in the preview with IS_IOS
  forced: typing mirrors, Enter saves 72.5 from "72,5", caret position,
  close clears. Confirmed on the iPhone ("works good now"). If a flash
  ever comes back, it's from the helper's FIRST focus, not a hand-over.
  (SUPERSEDED in 4.67.11: the helper showed a steady word bar — see TRY OUT
  "Number keyboard"; the real field now takes the tap's focus and the
  window fades in place. The caret/mirror notes below are history.)
  Then "through Today the keyboard doesn't open and the blue stripe is not
  in the middle": (1) with Hold to complete on, Today's tracker box opens
  the window from the HOLD timer (700ms, finger still down) — not a tap,
  so iOS ignored the focus. `TrackerDaySheet.press/open(…, held)` →
  `_focusSoon(inp,true)`: the window still opens at 700ms, the helper is
  focused in the finger's touchend (a capture listener; touchcancel drops
  the mirror instead). (2) An empty field's drawn caret sat before the
  grey "0"; now it's in the middle of it, where iOS draws its own caret in
  an empty centred field — `_mirrorCaret(f)` sets margins that always add
  up to the same width (left -(w/2+7), right w/2-1), so the unit never
  moves. Measured: caret centre = field centre (0px), unit gap 6px in
  every state; hold → release → focused; cancel → nothing left behind.
  Same release: the number fields (tracker value, day value, habit goal)
  are `type="text" inputmode="decimal"` read through `numIn()` (comma or
  point, else NaN) — a type=number field reports value '' for "80," mid-
  typing, so `_shFitVal` (which sizes the field to its value) shrank it and
  the number was cut off on the left.
  3.30 — still bumped when creating a category: windows that focus their
  field by themselves (InputSheet, new task/habit/one-time/tracker value)
  did so from a 300ms timer; on iOS that puts focus in the field WITHOUT
  opening the keyboard, so the user's tap was "on the focused field" and
  left native -> iOS slid the view. Now `_autoFocus` skips iOS (`IS_IOS`,
  shared with the keyboard IIFE), and the takeover also handles a focused
  field whose keyboard isn't up (`kbUp()`; it blurs and re-focuses so the
  keyboard opens).

- A single wrong CHANGELOG string (2.85) silently broke the ENTIRE app —
  worth internalizing exactly how, since nothing about it looked wrong at
  a glance and it slipped past writing the edit AND a first look at the
  diff. A changelog line was written as `'...when you\\'re pressing...'`
  — double backslash before the apostrophe. In the tool call that WROTE
  it, that was meant to produce a single escaped `\'` in the file; instead
  it put a literal `\\'` into the file — an escaped backslash (`\\`,
  a real backslash character) immediately followed by an UNescaped `'`,
  which closes the string right there. Everything after that point in the
  array literal is now bare, invalid tokens, so the whole (single, giant)
  `<script>` tag fails to parse — and since it's one classic script, not a
  module, a parse failure anywhere in it means NONE of it runs, not just
  the broken part. Every top-level `var` stays hoisted-but-`undefined`
  (`DB`, `A`, `APP_VERSION`, all of it) — so the page still LOOKS fine
  (HTML+CSS render normally, tab bar and all) but every screen is empty
  and every interaction does nothing, because there is, functionally, no
  app running at all. Console logging didn't surface this in the tool
  used to check it — `read_console_messages` came back empty even with no
  filter — so absence of a logged error is NOT proof the script loaded.
  What actually caught it: `typeof APP_VERSION` (or any top-level var)
  coming back `"undefined"` after a fresh load, and `new Function(document
  .scripts[0].textContent)` to get a real `SyntaxError` with a message to
  grep for (`grep -n "\\\\'" index.html` immediately found both broken
  lines — the actual fix search that worked). The general lesson: after
  ANY edit that adds a JS string with an apostrophe via escaping, verify
  by loading the page fresh and checking that a top-level global is
  actually defined — a page that "looks right" (renders its static shell)
  is not proof the script executed; only a defined global proves it did.

- BETA 4.0 SHIPPED BROKEN (the app didn't start at all; "the whole app is
  not loading and the menu bar is not responsive" — the user has a lot of
  data on it). Cause: a LAST-MINUTE reword of a CHANGELOG line added
  "aren't" inside a single-quoted JS string; the preview had been checked
  BEFORE that edit and not reloaded after it. Same class as the 2.85 bug
  below. Data was safe (a script that never runs writes nothing). Guards
  now, all of them required:
  1. `.git/hooks/pre-commit` (local, not in the repo — recreate it from
     this note if the clone is new): extracts every <script> block of the
     STAGED index.html AND beta.html plus sw.js and parses them with
     Safari's own engine, `/System/Library/Frameworks/JavaScriptCore.
     framework/Versions/A/Helpers/jsc -e "new Function(readFile(f))"`; any
     failure blocks the commit. Tested: it refuses the broken 4.0. Never
     bypass it (--no-verify). Until 4.67.11 it only read `:index.html` — a
     beta commit stages only beta.html, so the hook was checking the
     RELEASED copy and never the beta (my manual jsc run covered it).
     Since 4.67.11 it also blocks a HIDDEN t(): a Python scan (masks
     strings/comments/regexes, matches braces per function) refuses any
     function with its own `t` (parameter or var/let/const — `var` hoists to
     the whole function) that also calls `t(...)`; the I18N definer's
     inner `function t` is allowed. Why: Beta 4.67.10 shipped "TypeError: t
     is not a function (In 't('Goal')')" — TrkZ.render's 4.67.8 time labels
     used `var t=new Date(...)`, hoisted over the goal label's t('Goal'), so
     every tracker chart WITH A GOAL stopped drawing (and anything that
     redrew the tracker pages threw — reported on adding a task; the task
     itself was saved before the redraw). The same rule was already in the
     Calendar import note ("loop variables must not be called `t`"); now
     it's enforced. Tested: blocks the shipped 4.67.10, passes the fix.
  2. After the LAST edit of a change, fresh-load the preview and check
     `typeof APP_VERSION` / `window.APP_OK` — not after an earlier edit.
  3. Apostrophes in JS strings: write `\'` (Python: `\\'` in a normal
     string) or use double-quoted JS strings. grep new CHANGELOG/USER_LOG
     lines for a bare ' before committing.
  Self-healing added in 4.1 (tested end to end in a throwaway folder: a
  page stuck on the broken 4.0 reloaded itself into 4.1 ~2s after the
  worker update, with nothing touched):
  - sw.js `reloadStuckPages()` on activate: pings every open page; working
    pages (4.1+) answer (`lifeos-ping` responder right after 'use strict'
    in index.html), a page that doesn't answer in 2s gets
    `client.navigate()` = reloaded into the new version. iOS checks sw.js
    on every app launch, so a broken release is healed by the next fix
    without the user doing anything (worst case: close and reopen).
  - A second, tiny `<script>` at the end of the page: if `window.APP_OK`
    (set first thing in the main script) isn't set, the main script didn't
    start → shows "Updating to a working version…", runs reg.update() and
    reloads, max 6 times per launch (sessionStorage 'lifeos-heal', cleared
    by a working start), then "couldn't start, your data is safe". Keep it
    tiny and plain ES5; it must never touch localStorage.

## Definition of "done" for a change
0. If index.html (or any other cached asset) changed, bump `CACHE_NAME` in
   sw.js — EVERY time, even for changes that have nothing to do with the
   service worker. The update check only diffs sw.js's own bytes; if it's
   unchanged, "Check for updates" truthfully-but-uselessly reports
   "already on the latest version" while the actual app content served
   stays stale. Got bitten by this exact bug once already — don't skip it.
0b. Also bump `APP_VERSION` in index.html (Beta 1.0 → 1.1 → 1.2 …) and add
    a matching entry to `CHANGELOG` for any user-visible change, so the
    "What's new" sheet has something real to show after the update lands.
    AND a `USER_LOG` entry for the same version (see "Two update logs"):
    'bug' / 'design' / 'both' for fixes, or plain-language lines when it's
    a real new feature.
0c. The pre-commit hook must pass (Safari-engine parse of every script).
    Fresh-load the preview AFTER THE LAST EDIT and confirm
    `typeof APP_VERSION === 'string'` before committing.
1. No console errors on load or on interaction with the changed feature
2. Existing features still work (see smoke-test.js — run it after every change)
   NOTE (2026-11-16): smoke-test.js is still the generic template (it looks
   for a hamburger menu / swipe cards this app doesn't have) and Node isn't
   installed, so it can't run. Explained the trade-off; the user chose
   "lets leave it out for now". Keep testing in the preview by hand; don't
   offer the smoke test again unless asked.
3. Screenshot review of the changed UI state looks correct (no layout
   breakage, elements not misaligned/overlapping)
4. Only THEN report back for human review of feel/interaction quality
   (swipe smoothness, gesture responsiveness, animation timing — these
   require human judgment, don't guess)

## Handling vague "feel" feedback
When the human gives vague interaction feedback (e.g. "the swiping feels
off", "the animation feels weird", "the scroll feels wrong") — DO NOT
guess and make a change. Instead, respond with a short table of the most
likely specific causes for that feature, so the human can just point at
one instead of having to articulate it themselves. Cover the standard
categories:
- Sensitivity/threshold (triggers too easily / too hard to trigger)
- Responsiveness/latency (delay between input and visible reaction)
- Motion quality (snap-back speed, easing, momentum, abruptness)
- Visual feedback during the interaction (does it track the finger/cursor
  live, or only react at the end)
- Direction/axis sensitivity (wrong gesture triggering it)
- Timing relative to other animations (feels like it's fighting something
  else on screen)

Once the human picks one (or names it directly if they already know),
translate it into the specific parameter/code change and make it — don't
ask them to also specify the technical fix.

## When to stop and ask instead of continuing to iterate
- Same error persists after 3-4 different fix attempts
- The fix requires a product/design decision, not a technical one
- A change would touch shared/global components with unclear blast radius
- Anything involving credentials, API keys, or payment integration
