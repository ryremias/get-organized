# Get Organized: Design Doc

**Status:** Draft v1 · December 9, 2026
**What it is:** A calendar and ranked to-do list in one Claude artifact. You type or say what's coming up, and Claude adds it to your day, including travel time between places, and helps you decide what to do next. Completing anything gets a satisfying strike-through and celebration.

---

## 1. Goals

1. **One place for time and tasks.** Hour-by-hour calendar events and a ranked to-do list live together, and to-dos can be dropped into open hours.
2. **Type it, don't fill in forms.** A Claude chat turns messages like "dentist Thursday 2–3 at Smile Dental, then groceries" into events, tasks and travel blocks. You confirm before anything is saved.
3. **Smart ranking.** Every to-do has **importance**, **effort** (how much work it is) and a **due date**, which combine into a rank you can override.
4. **Travel built in.** When you move between places, travel blocks are added for you, based on saved places and times Claude learns.
5. **Overlap is normal.** Therapy during work hours and an audiobook during yard work are expected, not flagged as conflicts.
6. **A coach for the day.** A recommendation guide suggests what to do and when, and it adapts when you say you're overwhelmed or energized. It proposes changes and you approve them.
7. **Completion feels good.** A strike-through plus a random celebration (confetti, ink stamp, or sparkle), bigger for bigger tasks.
8. **Works with Cavalier.** Workouts and creatine show up as planner items and get checked off when you log them in Cavalier.

### Non-goals (v1)
- Syncing with Google Calendar or other calendars. The app stands on its own; sync can come later.
- Sharing or collaborating with other people.
- Live traffic and maps APIs.

---

## 2. Devices and layout

Both devices have every feature. Each one opens to the view that suits it best.

| | Phone (opens to **Today**) | Desktop (opens to **Week**) |
|---|---|---|
| Main view | Hour-by-hour Today timeline, with overlapping items in side-by-side lanes | 7-day week grid by the hour, with the ranked to-do list in a side panel |
| Input | Always-visible **quick-add bar** at the bottom: type or speak | Chat panel docked on the right |
| Navigation | Bottom tabs: **Today · Week · To-dos · Coach · More** | Top tabs with the same sections; Today/Week toggle |
| Drag & drop | Long-press to move; tap a to-do, then "Schedule" | Drag to-dos from the list onto the grid; drag edges to resize |

**Snapping:** you book by the hour, so blocks snap to **:00 by default**. A setting allows 30 or 15 minutes. Travel blocks are the exception: they keep exact lengths such as 22 min, so the next event still starts on the hour.

**Everything goes on the calendar, even 5-minute tasks.** Tasks under about 30 minutes are **stacked inside an hour block** as a checklist, e.g. *7–8 PM · Quick stuff: cut nails · take out trash · text Mom*. Each line can be checked off with its own mini strike-through, and the hour block gets the full celebration when its last line is done. Claude fills these "stack hours" automatically and labels them by theme when it can ("Home quick stuff", "Errands run").

---

## 3. Core concepts and data model

Everything on the calendar or the list is an **Item**.

```text
Item {
  id, kind: "event" | "task" | "travel" | "habit"
  title, notes, category        // Work, Personal, Health, Fitness, Errands, Home, Social…
  // time (events, scheduled tasks, travel)
  date, start, end              // "2026-12-10", "14:00", "15:00"
  allDay?: bool
  // to-do fields (tasks)
  importance: 1–5               // 1 = nice to have, 5 = critical
  effort: "XS"|"S"|"M"|"L"|"XL" // ~15m, ~1h, ~2–3h, ~half day, multi-day
  effortHours?: number          // optional exact estimate; overrides the size bucket
  due?: date (+ time)
  pinnedRank?: number           // set when you drag to override the auto rank
  // overlap
  attention: "focus" | "background" | "passive"
  // place & travel
  placeId?: string              // where it happens
  travel?: { fromPlaceId, toPlaceId, minutes, source: "saved"|"claude"|"manual", forItemId }
  // recurrence & integration
  repeat?: RRULE-lite           // daily, weekdays, weekly on Mon/Wed…
  source?: "user" | "claude" | "cavalier"
  cavalierLink?: { type: "workout"|"creatine"|"cardio"|"sauna", workoutType?: "push"|"pull"|"legs" }
  // completion
  status: "open" | "done" | "skipped"
  doneAt?, celebration?          // which animation played
  updatedAt, deleted?
}

Place   { id, name, address?, emoji, isHome? }
Route   { fromPlaceId, toPlaceId, minutes, samples: [minutes…], source }   // learned travel times
CheckIn { at, level: 1–5 (1 = overwhelmed, 3 = steady, 5 = energized), note, proposalId? }
Proposal{ id, from: "chat"|"coach"|"checkin", changes: [Change…], status }  // what Claude suggested
Prefs   { dayStart, dayEnd, snapMinutes, workHours, travelBuffer, sound, reducedCelebrations, … }
```

**Habits** are repeating to-dos with a streak, e.g. "Creatine 5 g daily" or "Push day". Fitness habits carry a `cavalierLink`.

---

## 4. Overlap: attention levels

You can do more than one thing at once if they don't need the same attention. Every item has one of three **attention levels**. Claude sets them when it creates an item, and you can change them.

| Level | Meaning | Examples |
|---|---|---|
| **Focus** | Needs your full attention | Therapy session, meeting, deep work, workout |
| **Background** | You're "on" but can step away | Work hours block, waiting at the DMV, laundry cycle |
| **Passive** | Needs only your ears or very little attention | Audiobook, podcast, phone call while walking, music |

**Rules:**
- Focus + Focus at the same time → **conflict** (red edge, and Claude offers to move one).
- Focus + Background → fine. E.g. virtual therapy 1–2 PM inside a 9–5 Work block. The Work block shows a cut-out.
- Anything + Passive → fine. E.g. audiobook during yard work, or a podcast during a travel block.
- Overlapping items show in side-by-side **lanes**. Background blocks show as a wide tinted band behind other items.

Claude also **suggests pairings**: "You have 40 min of driving Saturday. Want to put your audiobook there?"

---

## 5. Ranking: importance × urgency × effort

Every open task gets a **score from 0 to 100**. The list sorts by score, and each task shows a small "why" chip, e.g. *Due tomorrow · High importance · Quick win*.

```text
importance  I ∈ 1..5
effort      E = hours (XS .25, S 1, M 2.5, L 4, XL 8, or effortHours)
slack       = (free hours on your calendar before due) − E      // how much room you really have
urgency     U = 1.0 if overdue or slack ≤ 0
               = clamp(1 − slack / 40, 0, 1) otherwise          // shrinks as slack grows; 40h+ slack ≈ not urgent
               = 0.15 if no due date                            // small baseline so it never goes stale

score = 45·(I/5) + 40·U + 15·Q
  where Q (quick-win bonus) = 1 if E ≤ 1h and I ≥ 3, 0.5 if E ≤ 1h, else 0
```

Why it works this way:
- **Effort counts twice**, in two different directions. Big tasks become urgent *earlier*, because slack subtracts effort ("4 hours of work due Friday, but you only have 5 free hours before then"). Small important tasks get a **quick-win bonus**, so they float up and you get easy check-offs.
- **Slack uses your real calendar**, not just days left. A packed week makes things urgent sooner.
- **Manual override:** drag a task to a new position to set `pinnedRank`. Pinned tasks stay where you put them until you unpin them or they become overdue. A small 📌 marks them.
- **Views:** *Ranked* (default), *By due date*, *Eisenhower-style grid* (importance × urgency, for a quick visual), and *Quick wins* (≤ 1h).

---

## 6. Travel time

**Saved places.** Home, Work, Gym, Parents', and so on, each with an optional address. You can add them from chat ("save Golds Gym on Main St as Gym").

**Routes.** The app learns travel times between pairs of places.
1. The first time a pair is needed, Claude estimates the time from the names and addresses and marks it *estimated* (dotted border).
2. You can tap a travel block to fix the time, and the correction is saved to that Route.
3. After a trip you can tap "took 25 min" to log the real time. The Route uses the median of the recorded samples.

**Auto-built into your day.** Whenever two consecutive located items are at different places, a **travel block** is placed between them.
- The first item of the day assumes you start at Home, unless you change it.
- A travel block ends exactly when the next event starts, plus an optional buffer (default 5 min).
- If the travel block would overlap a Focus item, it shows a **can't make it** warning: "You need 25 min to get from Work to the Dentist, but therapy ends at 2:00 and the appointment is at 2:15."
- Travel blocks are **Passive-friendly**, so they suggest audiobooks, podcasts or calls.
- In chat, "go from the gym to my parents' at 6" creates the travel block directly.

---

## 7. Claude chat (quick add)

The chat is the main way to add things. It uses the artifact's `sample` capability (Claude) and `dictation` (speak instead of type).

**Flow:**
1. You type something casual: *"Therapy Thursday 1–2 virtual. Need to finish the budget spreadsheet by Friday, it's a big one. Yard work Saturday morning with my audiobook. Leg day tomorrow."*
2. Claude returns a structured **proposal**: a list of items with title, time, place, importance, effort, attention level, and any travel blocks.
3. You see **preview cards**, each with ✓ / ✎ / ✕. Then you tap **Add all** or adjust individual cards.
4. **Clarify before scheduling.** When an item is missing a time, importance, effort or due date, Claude shows **one clarification card per item, all at once**, with tap chips: importance 1–5, effort XS–XL, due date, preferred day or time ("Tomorrow AM", "This weekend", "Pick…"). You fill in what you care about and tap **Done**. Claude then ranks the items and proposes a slot for each, and you approve the placements. Nothing is placed silently.

**Claude also understands edits and questions:**
- "Move the dentist to 3" · "Mark creatine done" · "I'm running 20 min late"
- "What should I do next?" · "What's left this week?" · "Do I have time for a 2-hour task tomorrow?"

**Context sent to Claude:** today plus the next 7 days of items, open tasks with their scores, saved places and routes, prefs, and recent check-ins. No other personal data.

---

## 8. Recommendation guide (Coach tab)

The Coach tab is a short daily plan and a set of rules of thumb. It isn't a lecture.

**Morning summary card (top of Today each morning, or on demand).** This is the main daily planning moment, all on one card with quick taps. Chat is there if you want it.
- **Yesterday's leftovers:** every item scheduled yesterday that wasn't checked off. Each one has **✓ Actually did it** (it strikes through with its celebration) / **↻ Re-plan** / **✎ Why not?** The last opens a short text box ("got pulled into a work call", "too tired") that the coach uses to learn your patterns and adjust future plans.
- **Energy tap:** a one-tap energy check-in (section 9).
- **Re-plan:** leftovers marked ↻ plus the energy level go to Claude, which proposes where they fit today or later. Tap **Approve** or adjust.

Then the rest of the card shows:
- **Top 3** must-dos for today (highest scores that fit your free time).
- **Fit-ins:** suggested slots for tasks in free hours, e.g. "10–11 AM is open: *Call insurance* (S, importance 4)". Tap a suggestion to schedule it.
- **Pairings:** passive items that fit inside travel or background time.
- **Heads-up:** conflicts, can't-make-it travel, and overdue tasks.

**Built-in scheduling rules** (each can be adjusted in Prefs):
1. **Eat the frog:** large, important tasks go into your best-focus hours (morning by default; it learns from when you actually complete things).
2. **Batch small stuff:** XS/S tasks are grouped into one "quick-wins hour".
3. **Protect buffers:** never fill more than ~80% of free time. Leave breathing room.
4. **Respect effort:** an L or XL task is never scheduled in a gap shorter than ~60% of its effort. It can be split into hourly sessions.
5. **Fitness anchors:** workouts and creatine are fixed habits. The plan builds around them.

---

## 9. Energy check-ins: "I'm overwhelmed" / "I'm energized"

A **check-in button** sits on Today, and you can also just say it in chat. You pick from a 5-step scale: 😵 Overwhelmed · 😩 Stretched · 🙂 Steady · 💪 Good · ⚡ Energized. A note is optional.

**Claude proposes, you approve** (nothing changes without your OK):
- **Overwhelmed / Stretched:** it finds low-score, flexible items and proposes moving them to lighter days, shrinking blocks, or dropping optional items. It never touches Focus events with other people, or due-today items, without asking separately. It might say: "Here's a lighter version of today: 3 changes, frees up 2.5 hours." Each change can be approved on its own, or you tap **Apply all**.
- **Steady:** no changes. It tells you the next best thing to do.
- **Good / Energized:** it pulls in the next highest-scoring tasks that fit your free time, starting with quick wins, and can suggest a bonus workout if Cavalier says it's a rest day.
- **Learning:** check-ins are logged next to how full that day was (planned hours, completions). Over time the coach learns your comfortable load, e.g. "You tend to feel stretched above ~9 planned hours", and warns you *before* you overbook.

---

## 10. Completion and celebrations

Tap the circle on an item, or swipe right on the phone, to complete it.

1. **Strike-through:** a line draws across the title from left to right (~350 ms), and the item fades to a "done" style while staying visible, so you can enjoy your crossed-off day.
2. **Celebration** (one picked at random from those you enabled):
   - **Confetti burst:** colorful confetti bursts from the checkbox.
   - **Ink strike + stamp:** the line is drawn in hand-drawn pen ink, then a tilted **DONE** rubber stamp lands with a little thud and shake.
   - **Sparkle & glow:** the item glows, sparkles trail behind the strike line, and a soft chime plays (if sound is on).
3. **Size scales with the task:** XS tasks get a small celebration, and important or large tasks (or the last item of the day) get the full version. Clearing every item in a day plays a **"Day cleared"** finale that combines all three.
4. **Undo:** a toast with *Undo* for 5 seconds.
5. **Past events:** events that have ended show a gentle "Done?" check, so you can cross them off too.
6. **Accessibility:** if your device asks for reduced motion, celebrations become a short fade and color change. Sound is off by default.

---

## 11. Cavalier integration

**Constraint:** Cavalier and Get Organized are separate artifacts (your choice), and each artifact's storage is private to that artifact. The planner page can't read Cavalier's data directly.

**What Cavalier already records** (read from its storage at `data/users/<you>/app/…`):
- `days/<date>.checks.creatine` (and `.sauna`): the creatine and sauna check-ins
- `workouts/<id>`: `date`, `type` (push/pull/legs/other), `startedAt`, `endedAt`
- `days/<date>.cardio[]`: type and minutes
- `days/<date>.weight`: daily weigh-ins, used for weight Targets in Projects (section 17)

**How fitness items appear in the planner:**
- Habits you create (suggested during setup, never pre-filled), e.g. *Creatine 5 g* (daily), *Workout* (following Cavalier's Push → Pull → Legs → Rest cycle, so the planner shows *Push day* or *Rest day*), and optional *Sauna* and *Cardio*.
- You choose the time for each, e.g. Workout 6–7 AM at the Gym, which also creates travel blocks.

**Sync: the ↻ Refresh button**
1. The planner shows **"↻ Sync Cavalier"** on fitness items and in the header.
2. Tapping it fires a **Claude scheduled task** ("Cavalier → Get Organized sync") through the page's `mcp` capability, using the Claude Code Remote connector's `fire_trigger`.
3. That task reads Cavalier's recent days and workouts and writes the matching completions into Get Organized's storage. The planner's live listener picks them up, and the item **strikes through with its celebration**.
4. The same task also runs **automatically every hour** from 6 AM to 10 PM, so most of the time you won't need to tap Refresh.
5. One-way: Cavalier is the source of truth for fitness. Checking off a fitness item in the planner marks it done in the planner only. It shows a hint, "Log it in Cavalier too?", with an **Open Cavalier** button.

**Expected latency:** about 1–2 minutes after tapping Refresh, because a short Claude session has to start up. A small "syncing…" indicator shows on fitness items while it runs.

**Spike before building:** check whether the page can read Cavalier's storage *directly* through a connector call. If it can, Refresh becomes instant and the scheduled task becomes a backup. If the Claude Code Remote connector isn't available to the page, fall back to the hourly schedule plus manual check-off.

---

## 12. Technical approach

- **One artifact**, a single-page app (HTML/CSS/vanilla JS, no build step), published from this repo with the claude-artifacts tools.
- **Capabilities:** `db` + `user` (cloud save, private to you), `sample` (Claude chat, coach, travel estimates), `dictation` (speak to add), `mcp` (fire the Cavalier sync task), and later `desktop` (install as a desktop app).
- **Storage layout:** `data/users/<id>/go/{items, places, routes, checkins, proposals, meta}`. One document per item, so edits from phone and desktop don't overwrite each other.
- **Offline-first:** a local cache plus an outbox that retries saves, the same pattern Cavalier uses. A small "Saved / Syncing" badge shows status.
- **Rendering:** the timeline is absolutely positioned blocks on an hour grid, with a lane-packing algorithm for overlaps. Celebrations use CSS + canvas (confetti), SVG (ink stroke and stamp), and Web Audio (chime).
- **Claude calls** always ask for strict JSON (a list of changes), which is validated before showing preview cards. Claude never writes to storage directly from chat. Every change passes through a Proposal you approve.

### Repo layout
```text
/docs/DESIGN.md        ← this doc
/app/index.html        ← the artifact page
/app/thumb.png         ← artifact thumbnail
/sync/PROMPT.md        ← instructions for the Cavalier sync scheduled task
/README.md
```

---

## 13. Build phases

| Phase | Scope | You can… |
|---|---|---|
| **1. Core planner** | Items, Today timeline (phone), Week grid (desktop), to-do list with scoring, cloud save | Add, edit and see events and tasks; see ranked to-dos |
| **2. Feel-good completion** | Strike-through + the 3 celebrations, scaling by size, "Day cleared" | Check things off and enjoy it |
| **3. Claude quick add** | Chat + dictation → clarification chips → proposals → preview cards, stack hours | Type or speak a messy list and get a planned day |
| **4. Places & travel** | Saved places, routes, auto travel blocks, can't-make-it warnings | See travel time built into your day |
| **5. Overlap & coach** | Attention levels and lanes, morning summary card (leftovers, energy, re-plan), fit-ins, pairings | Get "what should I do and when" |
| **5b. Planning & projects** | Plan button (7 days, deadlines, goals). Projects with Steps (progressive breakdown), Rotation (people cadences), Target (incl. Cavalier weight), Habits, Notes | Break down the basement, keep up with 15 people, track your 15 lb |
| **6. Energy check-ins** | Check-in scale, propose/approve changes, load learning | Say "I'm overwhelmed" and get a lighter day |
| **7. Cavalier sync** | Fitness habits, sync scheduled task, Refresh button | Log in Cavalier and watch the planner check itself off |

---

## 14. Look and feel: paper planner in liturgical colors

**Base style:** a warm paper planner. Cream paper with a faint dot grid, ink-colored text, a handwritten-style font for strike lines and stamps, and a serif for headings. Cards look like sticky tabs and planner stickers.

**The accent color follows the Catholic liturgical calendar.** The app works out the current season from the date and tints the theme: header ribbon, buttons, today marker, stamp ink, and confetti colors.

| Season / day | Color | Notes |
|---|---|---|
| **Advent** (4 Sundays before Christmas → Dec 24) | **Violet** | Current season (Advent began Nov 29, 2026) |
| Gaudete Sunday (3rd Sunday of Advent, e.g. Dec 13, 2026) | **Rose** | One-day accent |
| **Christmas** (Dec 25 → Baptism of the Lord) | **White & gold** | |
| **Ordinary Time** | **Green** | Both stretches |
| **Lent** (Ash Wednesday → Holy Thursday) | **Violet** (deeper, more muted than Advent) | |
| Laetare Sunday (4th Sunday of Lent) | **Rose** | |
| Good Friday, Palm Sunday, Pentecost | **Red** | |
| **Easter** (Easter Sunday → Pentecost) | **White & gold** | |
| Major solemnities (e.g. Immaculate Conception, All Saints, Christ the King) | **White & gold** | One-day accent |

- The Easter date is calculated, so Lent, Easter and Pentecost move correctly every year.
- A small season label in the header (e.g. "Advent · Week 2") opens a short note about the season.
- In Prefs you can **lock** a color or turn the liturgical theme off.
- Text always keeps readable contrast. Season colors are used for accents, not body text.

## 15. Decisions from round 2 (app basics)

- **Timeline window:** shows **7 AM–11 PM** by default. You can scroll to see the full 24 hours, and it opens scrolled to the current time.
- **Week starts Monday.**
- **No built-in personal data.** Work hours, places, habits and recurring items (including fitness habits) are all entered by you, through setup or chat. The app ships empty, with sensible defaults only for settings.
- **Notifications:** an in-app "Up next" banner is enough for v1.
- **Cavalier sync:** hourly automatic sync plus the ↻ Refresh button is enough.

## 16. How you plan (round 3)

| Topic | Your preference | What the app does |
|---|---|---|
| Capture | One-offs as they pop up, big brain dumps, scheduled planning sessions | The phone quick-add bar is for one-offs. The chat handles long brain dumps. A **Plan** button starts a planning session |
| When you plan | Morning of, and on the fly | The morning summary card (section 8), plus the chat anytime. No evening prompts |
| To-dos on the calendar | **Everything** gets a time, even 5 minutes | No to-do stays unscheduled for long. Small items stack inside an hour block (section 2) |
| No time given | Follow up to clarify | Clarification cards with tap chips, then proposed slots (section 7) |
| Unfinished items | Next morning: notify, mark done or re-plan, with an optional text reason | Leftovers section of the morning card (section 8) |
| Clarifying style | All at once, tap chips | One card per item, all on one screen |
| Grouping | Category stickers | You create categories, each with an icon and a soft paper color, like planner stickers. Season color stays the accent |
| Goals | Project → steps → blocks | See below |
| Editing | Chat, drag, and tap-to-edit | All three are supported everywhere |

### Planning session
Start it with the **Plan** button (or "let's plan" in chat). It walks through three things:
1. **Next 7 days:** a week overview showing hours planned vs. free per day, overloaded days flagged (using your learned comfortable load), travel checked, and any unscheduled items placed.
2. **Upcoming deadlines:** works backward from each due date and proposes **work sessions** for big tasks, e.g. an XL report due Friday becomes 3 one-hour blocks Tue–Thu.
3. **Goals and projects:** checks each active project's next steps and proposes blocks for them.
Everything comes out as one proposal you approve, change in parts, or reject.

### Goals and projects
Projects are a major feature. See **section 17**.

## 17. Projects: flexible containers

A **project** is anything bigger than a single to-do that you want to see as a whole, open up, and track over time. It might be a renovation, a weight goal, or keeping in touch with 15 people. Instead of fixed project "types", each project is assembled from **building blocks** (modules). Every project gets the same overview page, and its blocks decide what's inside.

### Building blocks

| Block | What it holds | Good for |
|---|---|---|
| **Steps** | A nested outline: **phases → steps → sub-steps**, any depth, with order and dependencies | Redo the basement, plan a trip |
| **Rotation** | A list of people or things, each with its own **cadence** (every 1–4 weeks, or any interval) | Recurring calls with friends and family, rotating chores, rotating date nights |
| **Target** | A measurable goal: start value → target value by a date, with milestones | Lose 15 lb, read 20 books, save $5k |
| **Habits** | Recurring tasks that support the project, each with a streak | Creatine daily, 3 workouts a week, 10 min daily tidy |
| **Notes & log** | Free-form notes, links, decisions, and a dated log of what happened | Contractor quotes, call notes, "why I'm doing this" |
| **Budget** *(later)* | Estimated vs. spent, per step | Basement materials and labor |

You can **mix blocks** freely, for example:
- **Redo the basement:** Steps + Notes & log (+ Budget later)
- **Lose 15 lb:** Target + Habits + Steps
- **Stay close to family & friends:** Rotation + Notes & log

You describe the project in chat ("I want to lose 15 lb by June"), and Claude proposes which blocks to use and fills them in for you to approve.

### Project page (open it to look inside)
- **Header:** title, sticker, why it matters, target date, overall progress ring.
- **Up next:** the next 3 actionable items and when they're scheduled.
- **Each block** as an expandable section (Steps tree, Rotation list, Target chart, Habit streaks, Notes & log).
- **On the calendar:** all of the project's upcoming blocks for the next 2 weeks.
- **History:** everything completed, with dates. It makes the project's progress easy to see.
- On desktop, the Projects tab shows all projects as cards on a board (Active / Someday / Done). On phone it's a list.

### Steps: break it down over time (progressive breakdown)
Big projects can't all be planned on day one. The Steps block is built for detail that **grows over time**:
- Start rough: "Basement → 1. Plan & design, 2. Demo, 3. Framing, 4. Electrical, 5. Drywall, 6. Flooring, 7. Finish."
- Any step can be **broken down later**, **one layer at a time**: only the part you're about to start gets detail, and the rest stays rough until it's close. Tap **"Break this down"** and Claude proposes sub-steps, with effort, importance and order, for you to edit and approve.
- **Automatic nudges:** a step that's too big to schedule (larger than L effort, or vague like "Electrical") gets a ✂ marker. When it's coming up soon, the morning card or planning session asks "Want to break down *Electrical* before you start?"
- **Dependencies:** "Drywall" waits for "Electrical inspection passed". Blocked steps are greyed out with a 🔒 and never scheduled early.
- **Progress** counts completed leaf steps, weighted by effort, so finishing a 2-day step counts more than a 5-minute one.
- Only steps that are **ready** (nothing they depend on is still open) enter the ranked to-do list and get scheduled.

### Rotation: recurring people (and things)
Built for "15 friends and family, each on their own 1–4 week cadence."

```text
RotationMember {
  name, relation?, cadenceDays (7–28, or any),
  callLength (default 30 min), preferredWindows? ("weekday evenings", "Sun afternoon"),
  mode: "call" | "video" | "visit" | "text",
  lastDone, nextDue (= lastDone + cadence), notes, paused?
}
```
- **Scheduling: Claude proposes, you approve.** In the morning card and in planning sessions, Claude proposes call slots for everyone due soon, matched to each person's preferred windows. Calls are spread out under a daily and weekly **cap that you enter** in the project's settings (no built-in default), so they don't pile up.
- **Pairs with travel:** a voice call counts as **Passive**, so Claude can place it during a drive or a walk ("Call Grandma during your 25-min drive home?"). Video and visits count as Focus.
- **Health at a glance:** each person shows 🟢 on track / 🟡 due this week / 🔴 overdue, plus "last talked 12 days ago".
- **Log the call:** check it off, and you can jot a quick note ("Sam starting new job Mon"). The note shows before your next call with that person, and Claude can suggest a reminder ("Ask how the new job is going").
- **They called you?** Tap "We talked" on anyone at any time. It resets their timer and removes their scheduled call.
- **Missed call:** it shows in the morning leftovers card with ↻ Re-plan as usual, and the person turns 🟡/🔴 until you talk.
- The same block works for rotating chores, date nights, or anything else "every N weeks per item".

### Target: measurable goals
- **Fields:** metric name, unit, start value, target value, target date, direction (up or down), and optional milestones (e.g. every 5 lb).
- **Data source:** manual entries (tap "Log value"), or **Cavalier** for weight. The sync task (section 11) also brings over Cavalier's daily weigh-ins and trend weight, so "Lose 15 lb" updates on its own.
- **Chart:** actual vs. a straight-line goal pace, with an "on track / behind / ahead" label and the needed rate ("−0.6 lb/week to hit June 1").
- **For a weight goal, the project does all three:** shows progress from Cavalier (weigh-ins and trend), schedules supporting habits on the calendar (workouts, meal prep, grocery runs, walks), and breaks the goal into milestone steps (e.g. *first 5 lb by Feb*). Diet and lifting details stay in Cavalier.
- Hitting a **milestone** plays a celebration, and hitting the **target** plays the full "Project complete" finale.

### Data model additions
```text
Project  { id, title, why?, sticker, category, targetDate?, status: "active"|"someday"|"done"|"paused",
           blocks: ["steps","rotation","target","habits","notes"], createdAt, doneAt? }
Step     = Item (kind "task") + { projectId, parentId?, order, dependsOn: [itemId…], needsBreakdown? }
Rotation { projectId, members: [RotationMember…], caps: { perDay, perWeek } }   // one doc per member
Target   { projectId, metric, unit, start, target, targetDate, direction, milestones[], source: "manual"|"cavalier.weight" }
Entry    { targetId, date, value, source }
LogEntry { projectId, at, text, itemId? }
```
All project items are ordinary Items underneath. They rank, schedule, stack, celebrate and show up in leftovers exactly like everything else, so no project work is tracked separately.

### Build phase
Projects get their own phase, **5b. Projects** (Steps + Notes first, then Rotation, then Target + Cavalier weight).
