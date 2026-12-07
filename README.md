# RT Floor Tracker
Room-by-room finishes tracker for Riviera Tower (3 floors).
Single file: index.html. Data: Firebase Firestore. Hosting: GitHub Pages.

## Navigation
4 tabs: **📊 Cockpit** (live KPIs, progress by floor, "Where are the rooms waiting?" bottleneck chart, ALL open
blocking points, progress curve, latest updates, activity × floor table; switch to **📈 Weekly report**) ·
**🏠 Rooms** (switch **Tiles / Matrix / Plans**; search + floor always visible, other filters under **⚙ Filters**) ·
**⚠ Blocking points** · **⚙ Setup** (admins, one section at a time from its menu: Team & access, Project & floors, Subcontractors,
Activity library, Room types, Add rooms (paste from Excel, or one line), Data & backup). Two floating buttons, bottom right, for editors: **✓ Update a room**
(type a code → room panel) and **＋ Blocking point**. Plan sheet admin actions are under **⚙ Sheet tools**.
On a plan, **＋ New room** (admin) creates a room missed by the detection: click where it is, give code / name /
type (Enter = create); several rooms can be added in a row. **Tags S / M / L** sets the size of the room labels (S default). Tags of rooms that don't match the active filters
are greyed out, with a "Show all rooms normally" button.
**Back:** each screen (tab, Tiles/Matrix/Plans, room panel, setup section…) is a browser history entry — the browser /
phone Back button and the **← Back** button (left of the tabs) return to the previous screen.
**Blocking point on several rooms:** in the form, "Applies to: Several rooms" → tick floor(s) and/or room type(s) (none =
all), optionally an activity (rooms without it are left out), then untick exceptions. One blocking point per room is
saved with the same number and a group id (`grp`); the Cockpit and counters show it once ("12 rooms", "Resolve all"),
editing it can apply to all its rooms.
**Follow-up of a blocking point:** priority (High / Medium / Low), status Open → **In progress** → Resolved (stored as
`status:'open'` + `stage:'wip'`), dated and signed notes (`cmts`, saved at once on all rooms of the point; status,
priority, responsible, target date and photo changes are logged automatically), photos taken on site (resized to
1280 px JPEG, one document each in `ft_blkphotos`, ids in `photos`; not included in the JSON backup). The Blocking
points tab shows **Who has to act** (open points per responsible: in progress, high priority, overdue, oldest; click a
row to filter); the Cockpit list is sorted overdue first, then priority, then age.

## Zones (groups of rooms)
**⚙ Setup → 🧩 Zones** (admin): create a zone (name, optional floor), **＋/− Rooms** ticks its rooms (a room is in one
zone only), rename, delete (rooms are kept). Stored in `settings.zones = [{id, name, floor, sync}]` and `r.zone` on each
room (also editable in Room details). The Rooms tab shows the zones above the tiles and has a zone filter (⚙ Filters).
**🏷 By type / 🧩 By zone** (Tiles and Matrix, shown once a zone exists, remembered): groups the rooms of each floor by
room type (default) or by zone ("No zone" last; in Tiles each zone header has "open ›"; in the Matrix's select mode the
group checkbox selects the rooms of that zone). In ▸ Planning → Gantt, **Group** also offers **🧩 Zone** and **Level › zone** (once a zone exists). **Click a zone name** (Gantt group, Tiles or Matrix header, zone chip) to plan it: the zone opens on the ▦ Post-its, every change applies to all its rooms.
**Open the zone** (zone chip, Setup, or the 🧩 link in a room's header): the room window shows the first room of the zone
with a blue zone banner. Everything changed there — sequence, statuses (To do / WIP / Done, logged per room), durations,
not before, forced start, links, parallel steps, companies / responsibles, names — is applied to **all the rooms of the
zone** (keys `acts par pred lk pdur nb fs an asg hpOff pstart` and `st`). Comments, notes, blocking points and room
details stay on the room shown. A step whose status differs between the rooms shows "🧩 2/5 done". If some rooms have
another sequence, "⇄ Give all rooms the sequence of …" copies it (statuses and comments kept). Clicking a room chip in
the banner opens that room alone.
**Zone window title:** in zone mode the window (and its 🖨 print) is titled **🧩 Zone <name>** with its rooms; the room
whose sequence is shown is named under it ("Sequence shown (applied to all the rooms): A101 …").
**⧉ Copy the planning of a zone to another zone** (zone banner, editors): pick the target zone and the start of its works;
the sequence shown (activities and order, parallel steps, predecessors and delays, durations, companies / responsibles,
names, hold points on / off) is given to every room of the target zone, its earliest start (`pstart`) is set, and the
"⏳ not before" / "⚑ start on" dates move by the same number of days. Statuses, comments, blocking points, documents and
notes of the target rooms are kept. Optional: also link the milestones linked to the source zone's tasks from the
post-its. "📅 Move together" is a setting of each zone (not copied).
**Back from a zone:** the zone banner has **← Back** (previous screen); a room opened alone from the zone chips shows
**🧩 Back to zone …** (zone mode again) and **← Back** next to ✕ Close. Any room window has ← Back when there is a
previous screen.
**📅 Move together** (checkbox per zone): in the planning the rooms of the zone that share the same sequence are planned
as one work area — each step starts the same day in all of them, once the step before is finished in every room (the
longest room sets the pace, the crews of all the rooms are counted against the crews max).
**Room that does not open:** room documents are cleaned when loaded (the id is always the document's own id, list fields
of the expected shape); if a room still cannot be displayed the window shows the error and, for an admin,
"🔧 Repair this room".

## Documents (📎)
In the room window, **📎 Documents**: **＋ Plan reference** (title, plan number / revision, optional link to SharePoint,
Drive, Aconex…) and **📎 Attach a PDF / image** (max 15 MB, opens in a new tab). Each can be tied to one activity of
the room (listed in that open post-it, 📎n on the post-it) or, for a room in a zone, to **the whole zone** (shown in all
its rooms). Tiles show 📎n. **Rooms → 📎 Docs** lists all the documents of the rooms shown (zone documents first, then by
floor), with the search, floor and zone filters — for coordination meetings.
Stored in `r.docs` / `settings.zones[].docs` (metadata); file contents in `ft_planchunks/doc_<id>_<i>` (900 kB base64
parts, same rules as the floor plans: no rules change). Files are not in the JSON backup (their list is). Removing a
file deletes its parts when done by an admin (editors only remove it from the list).

## Planning (📅 tab)
**Parameters** (admin, "⚙ Planning parameters"): start of works, working days (Mon–Fri by default), holidays ("＋ Greek public holidays" adds the national holidays of this year and the next two — fixed dates + Orthodox Easter based: Clean Monday, Good Friday, Easter Monday, Whit Monday; local holidays and a moved May 1st are added by hand), days for a hold-point
inspection, start date per floor; per activity **days per room** (decimals allowed, 0.5 = half a day) or **m² / day**
(used for rooms that have an area, read from the plans or typed in Room details), and **crews max** (how many crews
can work on that activity at the same time). Room details also take an **earliest start** per room.
**Forecast:** each room follows its own sequence; Done / In-progress steps keep their real dates, the remaining ones
start at the earliest on today / start of works / floor start / room start, the working day after the previous step.
Two plans: **⚡ As soon as possible** (no crew limit: shows the raw peaks) and **⚖ Leveled** (an activity never uses
more than its crews max per day: steps are pushed later, rooms in order of earliest start, then floor, then code).
**📊 Load & peaks:** crews needed per working day (or weekly average), stacked by activity or for one activity with
both plans and its limit; table of peaks per activity (peak, average, suggested crews = average, finish ASAP vs
leveled, delay caused) — edit "crews max" there or "Use all suggested crews"; finish per floor.
**📅 Gantt:** rooms × days (week / day zoom), Done / In progress / Planned bars, today line, baseline under the bars.
**Subcontractor crews:** each subcontractor can also have a crews max ("Peaks by subcontractor" table): all its
activities share it, on top of the activity limits; the chart can show one subcontractor's load.
**Parallel steps (temps masqué):** in a sequence editor (room type template or a room's "Customize sequence"), the
**||** button of a step makes it start together with the step above (same predecessors); the next step waits for all
steps of the group. Stored as a list of step ids: `t.par` on the room type, `r.par` on a room (absent / null = the room
type's; "use the room type's", "Apply" template and "Reset them to the template" go back to it). A hold point stays
with its activity: it only holds the steps of the following groups. The planning, the Gantt (parallel bars share the
row) and the "work past an unreleased hold point" checks follow the groups. "Next step" stays the first step not done.
**Room panel:** opens full screen: activities on the left, blocking points, documents, notes and room details on the
right (one column on narrow screens). Close with ✕, Escape, a click outside or Back.
**Two views, two jobs:** **☰ List** is the site checklist — for each step: status To do / WIP / Done (and the dates it
was done), planned dates, duration (editors), comments (💬), blocking points, company / responsible. **✎ Edit sequence**
(editors, List view) edits the sequence in the list itself: drag ⋮⋮ or ↑ ↓ to re-order, ✕ remove, || parallel, + ◆ HP,
"⏳ not before", "⚑ start on", "⛓ predecessors…", and the "Add an activity" picker under the list.
**▦ Post-its** offers the same planning on the board. "Reset sequence from template" is in Room details.
**Date constraints (procurement, delivery, handover…):** one list in ⚙ Planning → "📅 Start dates & date constraints"
(`settings.milestones`, filtered by activity, level, room type): the step is planned at the earliest on the latest
matching date and shows a ◆ tag with the reason. The old per-activity "Not before" / "Why" columns are gone: an admin's
first load converts any `a.nb` / `a.nbw` into a date constraint.
**Link a task to a milestone from its post-it:** the open post-it has a **◆ Milestones** line — the milestones it waits
for (chip: name, date, "this room" or "all <activity>", ✕ unlinks) and "＋ Link to a milestone…" (an existing one, or
"＋ New milestone…" with name + date). The pop-up asks **Only <room>** (`m.only = ["roomId|stepId"]`; in zone mode the
rooms of the zone) or **All the rooms with <activity>** (adds the activity to `m.acts`, within the milestone's levels /
room types). ✕ on an activity-wide link asks "Only for <room>" (`m.excl`) or "For all the rooms". The ▸ Planning table
shows "+ n task(s) linked from post-its" and "n room(s) left out". A one-room date stays possible in the open post-it
("⏳ not before", `r.nb[stepId]`).
**Post-its layout 📅 Calendar / ▥ Steps** (remembered): Calendar = months, ISO weeks and days (M T W T F S — **Sundays are not shown**: a step starting on a Sunday is drawn from the Monday) as columns: each post-it starts on its exact day
and covers exactly its days up to its end (post-its of 3–4 days are compact, those of 1–2 days are vertical labels; hover or click for the details), a coloured bar under it shows its real duration, today highlighted, "＋ Add a post-it" in
the toolbar; Steps = one column per step (below). Post-it text is regular weight; the dates above the columns are bold.
**LEAN post-its view:** the room window's Activities list switches between **☰ List** and **▦ Post-its** (remembered).
Post-its: one column per step of the sequence, left to right (parallel steps stacked in the same column, hold points
under them), coloured by activity, with subcontractor / responsible, planned or real dates, duration, comments count,
"not before" tag; done = crossed out with a ✓, WIP tag, red pin + outline for an open blocking point. Editors drag a
post-it (mouse, or on a tablet hold it ~0.35 s then drag): in ▥ Steps, onto another post-it = move it there in the
sequence; in 📅 Calendar, to another day = move it in time (To do → "⏳ not before" that day `r.nb` — the planning still
follows the tasks before it, date constraints and crews, and a message says so when it cannot start that early;
**Shift + drag**, or a step already forced, = "⚑ start on" `r.fs`; WIP → start date, Done → start and done dates shifted), the target date is shown while dragging. A click opens the post-it for editing in place (status and its date,
duration, not before, forced start, subcontractor / responsible, comments, blocking points, rename); ✕ or a click on the
board closes it; the board keeps its scroll position. **Lines in the 📅 Calendar:** a post-it is put on the same line as the one it follows (🔗 link, ⛓ predecessor, else the
step before it in the sequence) when that line is free, so chains read left → right; parallel branches go on other lines.
**New task pop-up (quick):** three fields — **Task** (an activity of the library, or a new name = new library
activity), **Duration** (pre-filled with the library value; only a different value is saved for the room) and
**Predecessor** (one list, pre-set to the task just before where it was added; "Several…" ticks more than one, "None" =
it can start first). A line under it says when it will start. Company is under "More". **Enter** creates it; the new
post-it flashes on the board instead of opening. The predecessor = the step that ends its group in the sequence →
simply inserted in the chain (the next steps wait for it); any other choice = a ⛓ parallel branch after it.
**Where it lands (📅 Calendar):** a **＋** on the right edge of each post-it (on hover; always shown on a tablet) creates a
task right after that one, on the same line; a dashed **＋ New task** slot sits right after the last task of the chain
(same as "＋ Add a post-it" in the toolbar). Hidden when printing.
**Click an empty day (📅 Calendar, editors):** a ＋ and the date follow the mouse over the empty days; a click opens the
same pop-up with **⏳ Not before** = that day (`r.nb`) and the predecessor = the task that ends just before that day.
"**The next tasks wait for it**" (shown when it can be put in the chain; unticked by default for a day click, ticked
for a ＋ on a post-it): ticked = inserted in the chain, the following steps move later; unticked = a ⛓ parallel branch
after its predecessor, nothing else moves.
**Add post-its** (editors): ＋ on the right of a post-it = new task right after it (▥ Steps and 📅 Calendar); "＋ Add a post-it" is in the toolbar in both layouts; the round ＋ between two columns (always shown) inserts a new step there,
"＋ parallel" under a column adds an activity in parallel with that step, "＋ Add a post-it" adds one at the end. The new
post-it lists the library activities (search; an activity already in the room is added as a new phase) — or type a new
name + Enter to create the activity in the library. Escape / ✕ cancels. The latest comment is written on the post-it (author + text, "+n" if more).
**🖨 Print** (post-its mode, paper A3 / A1 / A4 landscape): prints only the board with the room title, without edit
controls, scaled to the sheet; the columns wrap onto as many rows as give the biggest post-its.
Prints the layout shown (📅 Calendar or ▥ Steps) on one full page — the Calendar is cut into bands of whole weeks, one under the other (a post-it crossing the end of a band continues on the next, dashed edge): after the scale is chosen, the post-its are made taller (and their text bigger) until the board fills the sheet. **Parallel from a post-it:** "|| Make parallel" in the open post-it (or the small || on hover)
puts the activity in the column of the step before (temps masqué); click again to give it its own step. **Correct a name in the post-it:** in the open post-it the name is editable — Enter (or
click elsewhere) saves it for this room only (`r.an`), Escape cancels; typing the library name back removes the room
name; ✏ Rename still offers "everywhere". **Assign from a post-it:** the open post-it has 🏗 Company and 👷 Responsible lists (this room
only, `r.asg[stepId]`; "Default" = the activity library's; "＋ New subcontractor…" creates one); a hold point has
👷 Inspection by. The post-it shows the company and responsible. **Remove a post-it:** 🗑 (on hover, or "🗑 Remove" in the open
post-it, editors) removes that activity from the room's sequence, or that hold point, after a confirmation; status and
comments are kept if the activity is added back.
**Forced start:** "⚑ start on" (open post-it) — `r.fs[stepId]`: the planning
starts the step that day (not before today) whatever its predecessors, not-before dates and crew limits (hypothesis,
decision); shown "⚑ forced". The post-its toolbar shows **⚑ n forced ✕** when steps of the room (to do) are forced: a
click lists them and removes them all after a confirmation. **Blocking point → planning:** "📅 Planning: the activity waits for the target date" in the
blocking point form (`b.pw`, ticked by default for new points): while open, its activity starts at the earliest the day
after the target date (◆ "B-012 lifted …" tag); untick it to plan as if there was no blocking point.
**⛓ Predecessors (one room):** one editor, "⛓ Predecessors…" (open post-it, or the List in ✎ Edit sequence; a click on
the "⛓ after …" tag opens it too): tick the tasks it waits for — one or several — each with an optional delay in
calendar or working days (e.g. tiling 21 days after the screed). The task before it in the sequence is pre-ticked
("sequence"). Kept ticked → it stays in the chain (the next tasks wait for it) and the other ticked tasks become
links; unticked → it runs as a **parallel branch** after the ticked tasks (`r.pred[stepId]`, dashed blue outline, shown
in the column after the last of them) and the next tasks of the sequence do not wait for it. A delay, or an extra
task while in the chain, is stored as a link `r.lk = [{f, t, d, w}]` (Gantt: hatched band; a forced start overrides it).
The post-it shows one "⛓ after Screed +21 days + …" tag. (Replaces the former "⛓ Starts after…" and "🔗 + link".)
The planning takes the steps of a room in the order of their dependencies: a ⛓ branch put before its predecessor in
the sequence, or a 🔗 link from a step further down, waits for them (only a loop falls back on the sequence order).
**⚠ Steps not coherent with the step they follow** (card at the top of ▸ Planning, by cause, each line opens the
list of rooms; ⚠ tag on the post-it / List with the reason on hover; red outline on the Gantt bar):
- **Done / in progress while the step before is still to do** (or its hold point not released): update the status of
  the step before;
- **⚑ Forced start before the end of the step before**: "⚑ Remove these n forced start(s)" removes them;
- **Real dates in the wrong order**: the step started before the step before started (or before the end of its delay);
- **Loop of predecessors**.
Real work that overlaps the step before (started the day it ended, or while it was in progress) is normal and not
counted.
**Rename an activity from a room:** the ✏ next to an activity name (room list or open post-it, editors and admins)
asks: **only in this room** (default, `r.an[stepId]`, shown "✎ this room" with the library name; "↺ Use the library name
here" removes it) or **everywhere** (library name: room types, all rooms, all phases; names must stay unique). The room
name is used in the room window, post-its, matrix / plan pop-ups, Gantt tooltips and the Excel exports per room.
**Comments on a task:** in the room panel, the 💬 button of each activity (hold points included) opens its comments for
that room: dated and signed, newest first, Ctrl+Enter = add; the author or an admin can delete one. The button shows the
count and the latest comment is shown under the activity. Stored in the room: `r.tc[stepId] = [{ts, by, txt}]`.
**Duration of one room:** in the room panel, the small "d" field next to each step overrides the duration for that room
(`r.pdur[stepId]`; empty = library / area).
**Baseline** (admin): "📌 Save … as baseline" freezes the plan in `ft_baseline/main`; then the KPIs, Gantt, room
panel and Cockpit show the drift (+n days). Excel export: plan (every step with dates) + peaks.

**Hold points not respected:** setting a step to In progress / Done while an earlier hold point of the room is not
released asks for confirmation; such steps are outlined in orange in the Matrix, flagged in the room panel, and listed
in the Cockpit ("Work past an unreleased hold point").
**Offline:** the data is cached on the device (Firestore persistent cache). Without network the header shows
"🟠 Offline"; changes are kept on the device and sent automatically when the network is back. (Opening the page for the
first time with no network at all still needs a connection: the page itself is not cached yet.)

Firebase config goes at the top of index.html (FIREBASE_CONFIG).
Empty config = local mode (data in the browser only).

## Access & security
Each person picks their name and a 4-digit PIN. The PIN hash (SHA-256) is in `ft_pins/<key>`, which **nobody can read**;
signing in creates `ft_sess/<anonymous uid>` = {k: person key, h: hash}, and the Firestore rules accept it only if the
hash matches. The app takes the signed-in person from that session (not from localStorage). Roles are enforced by
`firestore.rules`, from `ft_settings/main.roles` (person key → admin / edit / view, kept up to date by the app):
- not signed in: only the team list and the "PIN set" flags (`ft_pinflag`) for the login screen;
- view: read everything, create the weekly snapshot;
- edit: + rooms (no delete), blocking points, photos, log, plans, settings except `people` / `roles`;
- admin: everything. The owner (`APP_ADMIN`, key `horn_philippe` hard-coded in the rules) is always admin.
Person key = name normalised (accents / case / punctuation dropped, words sorted): "HORN, Philippe" → `horn_philippe`.
Renaming a person changes the key: they choose a new PIN. The old PIN list `ft_auth/pins` is moved to `ft_pins`
automatically and then deleted.

**Deploying the access rules (once):**
1. Publish the new `index.html` (GitHub Pages) and **open the app once as an admin** while the old rules are still
   in place: it moves the old PINs to `ft_pins` and writes `settings.roles`.
2. Then publish `firestore.rules` (Firebase console → Firestore → Rules, or `firebase deploy --only firestore:rules`).
Everyone keeps their PIN. Tests of the rules: `cd tests && npm i && npm run test:rules` (needs Java for the emulator).
A 4-digit PIN can still be guessed by someone who tries thousands of logins: for stronger protection, switch to
Firebase Auth accounts (e-mail link) later.

## Floor plans (📐 Plans tab)
Admins upload the plan of each floor as a **vector PDF exported from AutoCAD/Revit**
(Plot → "DWG To PDF.pc3"), not a scan and not a DWG file.
A floor can have **several sheets** (e.g. level cut into North + South): select all the PDFs of the
level at once; each becomes a sheet (named from NORTH/SOUTH/… in the file name, renamable).

Room recognition: a **room tag** = a code (`P1.23`) with an area (`39.43 m²`) just below it, the
words in between being the name. Door / wall / finish tags (`IDT10.01`, `CLG-103`…) are discarded
because they don't follow the dominant code format of the floor.
**Double-height rooms:** a code of another level on the plan (`P2.06` on the P1 plan) is a room of
that level (P2) also visible on P1. It is created once, on its own level (found from the codes of
that level's rooms or from the floor name "P2" / "Level 2"), counted only there, and gets a ⇕ pin
on the P1 sheets too. If it already exists on P2 it is not created again, just pinned.
**No duplicates:** a room = one code per floor. A room in the overlap zone of two sheets (or a
zone tagged several times, like a parking) is created once and gets a pin on each sheet.
"🏷 Rooms from plans" lists the tags not yet in the tracker (name, area, sheets, guessed type)
and creates them already placed. Tags without a number (`P1.`) are reported, not imported.
Rooms not found are placed by hand (✋ Edit positions); pins can be dragged; manual positions are
never overwritten by "🔎 Detect rooms".
**✏ Draw a limit** (admin, in ✥ Move labels; opens automatically after a ✂ Split): click points on
the plan, double-click or Enter to finish, Shift = horizontal/vertical, Backspace = undo point, Esc =
cancel. Limits are pink dashed lines shown to everyone; click one in Move labels mode to delete it.
Stored per sheet in `ft_plans/<sheetId>.lines` (flat [x1,y1,x2,y2…], 0..1).
**🏷 Room types** (admin): labels coloured by type with a legend; pick a type, then click labels
to assign it, or Multi-select (click / drag a box / "select all shown") and assign at once. Option:
replace the room's sequence with the template of the new type (statuses kept).
**Matrix multi-select** ("☑ Multi-select rooms", editors and admins): tick rooms in the first column
(Shift+click = range, floor / type rows = whole group, "Select all shown" respects the filters), then set
the status (To do / WIP / Done, with a date) of one activity in all of them — rooms without that activity are
skipped — or (admin) assign a room type.
Matrix cells: the pop-up of a cell can **remove** the activity from the room's sequence; an empty (hatched) cell
offers to **add** it (placed as in the room-type template, else the library order). With multi-select on and the
room ticked, these apply to all ticked rooms.
**Plans:** clicking a room label opens a pop-up with all its activities and To do / WIP / Done buttons (read-only
accounts get the room panel).
Storage: `ft_plans/<sheetId>` (floor, sheet, positions) and `ft_planchunks/*` (PDF in 900 kB parts).
