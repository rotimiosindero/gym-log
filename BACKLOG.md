# Backlog

Work deferred on purpose, with enough context to pick each one up cold.
None of it is a bug. Started 16 Sep 2026.

---

## 1. Make it usable by other people

**Status:** scoped 16 Sep 2026, not started. Roughly a day.

Several people can already use the app in parallel today with no work at all:
it is a static page, every device keeps its own `localStorage`, and there is
no server or account to collide over. Two people sharing one phone is the only
case that breaks, since there is a single storage key and no profiles.

What stops it being pleasant for someone who is not me:

1. **Session rename, add and remove.** The big piece. `SESSIONS` is a `const`
   of five and every exercise points at one by `s: "lowerA"`. Needs the same
   overlay pattern already used for exercises: `state.plan.sessions` holding
   renames, an off map and an order, plus a `rebuildSessions()` mirroring
   `rebuildProgramme()`. The ripple is the cost, not the overlay: the "what's
   next" logic works by position in a rotation that could now change length,
   and removing a session with logged history needs the bench-don't-delete
   treatment or the history orphans. Decision still open, and the simpler
   answer is probably yes: make every removal a bench, never a delete.
2. **First-run setup.** Detect a genuinely fresh device (no log, no bodyweight,
   no loads) and ask three questions: sex, bodyweight, dumbbell convention.
   Needs a `settings.setupDone` flag, and a "restore a backup instead" escape
   on the same screen so returning to a new phone does not mean being marched
   through setup before your own file can be loaded.
3. **Start from an empty programme.** Nearly free, since `plan.off` already
   exists: a switch that flips all the shipped ids off at once. Worth knowing
   before building it that the published tables are attached to the shipped
   lifts, so a blank start gives a working Progress number and an empty
   Strength panel until the user adds lifts the app has a table for. Correct
   behaviour, but it makes "start empty" a poorer first run than "start from
   mine and switch things off". The fix, if it matters, is the same one
   section 6 needs: let the Add-exercise form offer a known table by name
   instead of only a hand-typed ratio.
4. **Home-screen nudge and an icon.** A dismissible note on iOS Safari when
   `navigator.standalone` is false, explaining that installing it is what stops
   Safari clearing the data after seven days of not visiting. Plus an
   `apple-touch-icon`, since the home screen currently gets a screenshot.
5. **A real privacy policy.** Whoop requires a privacy policy URL to register
   an app, and the gym log's own address was used as a placeholder on 23 Sep
   2026. Fine while the only user is me; not fine the moment anyone else
   connects their Whoop. A short honest page: tokens and cached numbers in
   Cloudflare, everything else in the person's own browser, shared with no
   one. Publishing it is a change to a public repo, so it needs a go-ahead.

**This does not give cross-device sync**, for me or anyone. Without a server
there is no channel between two devices, so hand export and import remains the
only route. Obsidian syncs across devices but the app only writes to it and
there is no importer, which was judged a bigger job than it is worth.

---

## 2. Offline

**Status:** known gap since 8 Sep 2026, prerequisite already done.

The app will not load offline at all. Dropping Google Fonts and embedding
Archivo as base64 removed the only external request, which was the
prerequisite, but no service worker exists yet.

Half an hour to write, and one permanent piece of discipline. It has to be a
separate same-origin file, so the app stops being a single file, which is the
real cost. The trap is the cache version string: forget to bump it on a deploy
and every installed phone freezes on an old version with no way to tell.
Cache-then-revalidate with a small "new version available, reload" nudge is the
safest shape, because a stale device then corrects itself.

---

## 3. Whoop

**Status: BUILT 23 Sep 2026.** The feed runs and fills the five Recovery
fields. Listed here for what it deliberately does not do yet.

The Worker lives OUTSIDE this repo, in `../gym-log-whoop/worker.js`, because
this repo is public and the endpoint is better not advertised. The app holds
only the Worker's address and a key, typed into Setup, never in source.

The design changed from the September plan in one important way. WHOOP
rotates refresh tokens, and of two concurrent refreshes only the first
succeeds. Workers KV has no compare-and-swap, so if ordinary requests could
refresh, two overlapping ones could kill the stored credential. So the cron
run every thirty minutes is the ONLY thing that touches a token: it refreshes,
pulls, and caches. The app just reads the cache. Do not add a refresh to the
Worker's request handler.

The September plan also left the data route and `/callback` unprotected. Both
now need the key (the callback via a single-use state that only a keyed
`/auth` can issue), which stops a stranger reading the data or overwriting
the stored token with their own WHOOP account.

**Next, in order of value:**
1. **A deload flag.** Several days of falling recovery and HRV, read
   against what the lifts themselves show: reps falling, or lifts landing
   on "Hold the weight, don't chase reps". Surfaced before the hole is dug.
   Actionable, needs only weeks of data. **Do not use strain as the load
   side on gym days.** Tested 27 Oct 2026: relabelling one session from a
   cardio activity to a strength one, with the same heart rate data, lifted
   its strain by about half, because Whoop adds a muscular-load estimate
   from activity type and duration. So lifting strain rises with session
   length, not effort. Strain may count only on days with no gym session.
   One session, so the size of the uplift is that session's, not a
   constant; the mechanism is the reliable part.
2. **Chart HRV and resting heart rate.** They appear only in averages today,
   because typed data was too sparse to draw. HRV drift below baseline is the
   useful early warning.
3. **The strength versus sleep / recovery analysis** discussed 17 Sep. Needs
   months of paired data, converted into same-session questions, with the
   questions fixed in advance rather than discovered.

---

## 4. InBody import

**Status: DONE.** Shipped in commit `2d358f5`, written against the real export
rather than from guesswork. Listed here only so it is not mistaken for
outstanding work.

The parser reads the unit out of each header and converts only when needed,
matches headers on a normalised form so the misspelled "Left leg Lean Mass"
column still lands, and treats "-" as absent rather than zero, which is why
lean mass is derived as weight minus fat instead of read from the column that
arrived empty. Paste the CSV on Body > Composition, it shows what it found,
nothing is written until it is confirmed.

Nothing is left to build. The one thing still ahead is simply time: the BW
versus lean chart needs a second scan before it has anything to compare.

---

## 5. Small open questions

- **Trap bar deadlift is filed under legs, not back.** A deliberate call, never
  confirmed. Worth a decision rather than leaving it implicit.
- **The add-on plate has never been weighed.** Some pin loads are written as
  "13+", meaning the stack at pin 13 plus the small loose plate that rests on
  top of it. That plate is not half a step down the stack, it is its own
  object, so the app holds its weight separately in `settings.addOnKg` and adds
  it whenever a load carries the "+". The figure currently sitting there,
  1.125kg, is a guess nobody has checked, and every "+" load inherits it. Put
  the plate on a scale and correct it under Setup > Cable stacks, and every
  affected load becomes right at once.
- **The `STD` conversion ratios.** RESOLVED 17 Sep 2026. Every lift in the
  programme turned out to have a published table of its own, so the ratios
  were deleted rather than improved. See section 6.

---

## 6. Anchor lifts, and the ratio learning that is parked behind them

**Status:** decided 17 Sep 2026. Nothing to build yet, deliberately.

Since every lift now scores against a table about that lift, there is no
conversion ratio left anywhere in the programme, and so nothing for a
personal-ratio learning mechanism to learn. It was designed in some detail
and then not built, on purpose. It would apply only to a custom exercise
whose owner typed a ratio, or a lift added later that no published table
covers, and putting it back would place a second kind of number on a
breakdown page that just became uniform, with its own provisional and
confirmed states, for a case that does not currently exist. Revisit only if
custom exercises with typed ratios actually start appearing.

**What did survive is better.** Back squat, bench press and overhead press
are the three Kilgore/ExRx tables, which are competition classification
data going back decades and the best-sourced numbers in the file. None of
them is performed in this programme, so that data currently sits unused.
Rotimi said on 17 Sep 2026 that he intends to add all three occasionally
for benchmarking, which would move legs, chest and shoulders off
self-reported crowdsourced tables and onto the strongest evidence available.

**The gap in the way of that is CLOSED (23 Oct 2026, v2.10.2).** An added
weighted lift now scores against a published table about itself, found from
its name ("Back squat", "Bench press", "Overhead press", "DB hammer curl" and
so on) when it is filed under that table's own group, or chosen by hand in
Edit exercises, where it can also be switched off. Matching is deliberately
narrow: it never offers a neighbouring lift's table, since a near miss is
the invented-ratio problem by another route. A DB hammer curl table
(Strength Level, 198,427 qualifying results) was added for the first lift
that needed it.
