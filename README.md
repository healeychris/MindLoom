<img src="icons/mindloom-128.png" width="96" alt="MindLoom icon">

# MINDLOOM FEATURES (v1.84.1)

Use MindLoom online:  https://mindloom.fun
User Guide:           https://mindloom.fun/guide/
MindLoom for teams:   https://mindloom.fun/team/

MindLoom is one file. Download MindLoom.html from this repo and open it in any browser, or use it at mindloom.fun. It works without an internet connection and keeps your maps on your computer.

USER GUIDE: see mindloom.fun/guide (the docs/guide folder in this repo, published with GitHub Pages). It covers every feature with screenshots,
step-by-step recipes, example maps (docs/guide/examples) and a technical reference.


LICENCE
MindLoom is free to use, at work or at home, under the PolyForm Internal Use License 1.0.0 (see LICENSE). You may use it and change it for your own use, but you may not resell it or redistribute it. Copyright (c) 2026 Chris Healey.


WHAT'S NEW IN 1.84.1
MindLoom on GitHub: a button on the About screen and a box on File > About open this project page, with every release to download. Nothing else in the app has changed.

EARLIER IN 1.84.0
Right-click an empty part of the map for a fuller menu. Add a node, add several nodes, paste or add a zone exactly where you clicked, or tidy the whole map, Fit All, Expand All and Collapse All. On the Date Axis the menu has Fit All, Expand All and Collapse All.

EARLIER IN 1.83.4
Date Axis with several roots: a branch detached as a root keeps its compact swimlane and its heading stays in line with the others. Items placed directly under a root share one swimlane instead of taking a row each, so some maps get shorter the next time they are tidied. Selecting a root now shows its links and fades the rest, as it does for a branch.

EARLIER IN 1.83.3
MindLoom for teams has its own box on File > About and a button on the Help tab. Both open the MindLoom Team pages (https://mindloom.fun/team/). It is also in the classic File menu and Ctrl+K. Nothing else in the app has changed.

EARLIER IN 1.83.2
MindLoom for teams: links on the Welcome and About screens to the new MindLoom Team pages (https://mindloom.fun/team/). MindLoom Team is a paid edition that runs on your own server, with a shared map library, sign-in and version history. Nothing else in the app has changed.

EARLIER IN 1.83.1

In a Shared map, edits made in the new Side panel are now shared even if you leave the cursor in one of its fields. Pressing Esc in a Side panel field takes you back to the map.

EARLIER IN 1.83.0

Two new layouts for the details panel. At a glance shows only the fields an item uses, with the rest one click away under Add. Side panel sits on the right, stays open and follows the item you select. Both have one-click status buttons and a bar comparing progress with the time gone. Choose one from the Details layout list on the Home or Settings tab. Classic is still the default. The Sections and Property List layouts have been removed, and maps that used them open as Classic.

EARLIER IN 1.82.0

The ribbon now starts closed, so MindLoom opens with only the tab titles showing and more room for your map. Click a tab to open it; it folds away again after you use it. To keep it open, choose Full ribbon at the far right, double-click a tab or press Ctrl+F1, and MindLoom remembers. The one-line ribbon has been removed. In a Shared map, zones and the line routes after Flow by branch now reach everyone who has the map open.

EARLIER IN 1.81.1

Flow by branch, a new Tidy layout for maps with many dependencies or cross-links. Each branch keeps its own rows, columns run left to right so whatever leads to a node sits to its left, and links go round the nodes instead of behind them. Use it on the whole map, a selected branch or a zone: Design tab > By branch, or right-click a node > Tidy branch. Tidy also keeps nodes in their own zone when a neighbouring zone grows. This release includes the ribbon and Date Axis changes below, which are new to the public version.

EARLIER IN 1.80.1

Date Axis and views. Agenda, Timeline, Board and Date Axis have their own buttons in the top row, on every tab. Date Axis tools open with the Date Axis button and stay open until you close it, even when the ribbon shows tabs only. Lines has a new Connections choice that shows every cross-link, Depends on and Needed by at once.

EARLIER IN 1.79.0

Ribbon menus, now the default. Commands sit on tabs across the top (Home, Insert, Design, View, Plan, Share, Settings and Help), with a full File page for opening, saving and exporting. Show the full ribbon, or tabs only. Prefer the old menus? Settings > Menus switches back to the classic menu bar. Phones keep the classic bar.

EARLIER IN 1.78.0

Search by tag value. If your tags carry numbers, such as Value:£200k, Risk:4 or Wave 3, Search (/) can compare them: type Value >= 200k to show every node whose Value is 200k or more, largest first, with a count and total. Also Value < 50k, Value = 250k and ranges such as Value: 100k-500k. Currency symbols, commas and k, m and bn are understood. Other nodes are dimmed.

EARLIER IN 1.77.2

Contact email: the About screen now shows mindloom.fun@gmail.com as a clickable email link, next to Privacy. The About and Privacy pages at mindloom.fun and the User Guide footer mention it too.

EARLIER IN 1.77.1

Slimmer Date Axis links: dependency and critical-path lines on the Date Axis, including What if it slips?, are thinner with smaller arrowheads in the line's own colour, so the bars stay the focus. The critical path is still thicker and yellow. Exports match.

EARLIER IN 1.77.0

Tidy Links for busy maps (Settings > Tidy Links, off by default, saved with each map). Cross-links and dependencies take right-angled routes round the boxes, and links heading the same way share one track instead of each cutting across the map. They stay thin and faint until you select or hover over one of their nodes (or the line itself), and their labels show only then. Where several links arrive at the same point they share one arrowhead with a small number, instead of a pile of arrowheads. Highlight Selection still works on top. The Date Axis is unchanged, and PNG and SVG exports use the same tidy routes with every label shown.

EARLIER IN 1.76.0

Refreshed demo maps (About, click the version number five times). The Product Launch, Customer Portal and To-Do demos are now grouped into Zones, with squared lines so every cross-link's arrow and label is easy to see. Team Away Day opens as a balanced mind map. The Annual Roadmap is roomier: four quarters from the current one, fewer items per lane, dependencies across lanes, a baseline and a critical path. A new Website Relaunch demo is made for What if it slips?: open What if… on the Date Axis, click Visual design and drag the slider to watch the build, testing and go-live move. The guide's example maps are refreshed to match, with a new Website relaunch example.

EARLIER IN 1.75.1

What if it slips? fixes: a slipped bar no longer lands on top of its neighbours (it drops a row while you preview), the item's current plan always shows as a dashed outline, and an item that nothing depends on now says so, with a pointer to Link > Depends on.

EARLIER IN 1.75.0

What if it slips? On the Date Axis, press What if… and click any bar or milestone, then slip it by a number of days with the slider, the +1 week / +2 weeks / +1 month buttons, or by dragging the bar. Everything that depends on it moves as far as it has to (float soaks up the slip first, and weekends are not spare time), dashed outlines show the current plan, and a banner says whether the finish date moves or holds. The critical path is worked out from the dates and dependencies and glows yellow, so you can see items join it. Nothing changes until you press Apply, which can be undone. Find it under View > What if it slips… too.

EARLIER IN 1.74.0

Smooth motion. When you tidy the map, change layout, unfold a branch, undo or switch the Date Axis on or off, nodes glide to their new place instead of jumping, and newly shown items grow out of their parent. Dragging is unchanged and exports always show the final layout. It is off when your computer is set to reduce motion, and you can switch it off with Settings > Smooth Motion.

EARLIER IN 1.73.1

New About and Privacy pages at mindloom.fun/about.html and mindloom.fun/privacy.html: what MindLoom is, and confirmation that it has no accounts, no tracking and keeps your maps on your own device. Linked from the User Guide and from About in the app.

EARLIER IN 1.73.0

Another little hidden surprise. The Theme item in the Settings menu works as it used to (it cycles Dark, Light and Auto and closes the menu).

EARLIER IN 1.72.0

A little hidden surprise for keen clickers. No change to how maps work, save or export.

EARLIER IN 1.71.0

Safer saving in the browser. If browser storage is full, MindLoom now removes the oldest backups so your latest changes are kept, and the save badge warns you ("Not kept in browser") if the map still cannot be stored. Save a file copy when you see it.
Keyboard: Tab adds a child node only while a node is selected, otherwise it moves focus on as normal. F6 (Shift+F6) jumps between the toolbar and the map.
Theme: the Theme button now cycles Dark, Light and Auto (follows your system). Dark is still the default, and Auto is a setting of your browser, not of the map.
Better search listing for mindloom.fun: a proper description, plus robots.txt and a sitemap.

EARLIER IN 1.70.1

MindLoom has an icon. It shows in the browser tab for the app, the User Guide and the cheat sheet, and the icon files are in the icons folder

EARLIER IN 1.70.0

A guided tour for sharing a map with your team. File > How to share a map walks you through it on the map you have open: save it in a shared folder (OneDrive, SharePoint, Teams), turn on Shared map, enter your name, see who is here, and invite the others
  Also on the Welcome screen ("How to share a map") and in the Shared map window ("New to this? Show me step by step")
The Welcome screen no longer shows Continue last session (it is still in the template gallery), and the template gallery no longer shows the tour row

EARLIER IN 1.69.2

File > Load is now called File > Open

EARLIER IN 1.69.1

The Welcome screen now shows every time MindLoom opens, not just the first time. Continue last session is offered at the top when you have one
  Tick "Don't show this again" and MindLoom opens on the template gallery instead. The Welcome screen is always under File > Welcome screen

EARLIER IN 1.69.0

A Welcome screen for first-time users. It says what MindLoom is, then offers three ways in: take the 1-minute tour, start with a blank map, or choose a template
  Links underneath open a saved map or the User Guide
  Returning users still open on the template gallery. The Welcome screen is always under File > Welcome screen

EARLIER IN 1.68.0

A guided 1-minute tour for new users. A ring and a card point at each control in turn: add a child and a sibling, move around the map, colours, the details panel, connectors, map type, saving, and Esc and undo
  Start it from "New here? Take the 1-minute tour" on the start screen, or File > Take the 1-minute tour at any time
  Where a card asks you to try something, it moves on by itself when you have done it. Next and Skip tour are always there
  It runs on a blank practice map. If you have a map open, MindLoom asks first and backs it up

EARLIER IN 1.67.1

The Shared team map template is redone as a step-by-step flow: open the shared file, choose Shared map, enter your name, work in your own branch, and see who has the map open and who is editing. Notes on each box say what to do

EARLIER IN 1.67.0

New template: Shared team map (File > New from template). A starting map for a team working on one map together. It explains Shared map and Merge from file, lists who is on it, sets ground rules and gives each person a branch

EARLIER IN 1.66.0

Shared map now asks for your name when you switch it on, the same name that signs your changes and comments
A new people button in the toolbar shows who else has the shared map open and who is editing. Click it for the list
  It works through the shared file, so it is close to live (15 to 60 seconds), not instant

EARLIER IN 1.65.2

The New map from template window keeps its buttons (Use template, Cancel, Open existing map) in view at any window height. Only the template cards scroll. It is also tidier on a phone

EARLIER IN 1.65.1

MindLoom now has its own address: https://mindloom.fun opens the app, and the User Guide is at https://mindloom.fun/guide/
  About > User Guide and Cheat sheet link to the new addresses. The guide has an Open MindLoom link at the top
  The cheat sheet is now at mindloom.fun/guide/cheatsheet.html (the old address redirects). Nothing changes in how the app works


EARLIER IN 1.65.0

Control and risk map: a new template (File > New from template > Governance and compliance)
  Risks, the controls that reduce them and the evidence that proves each control, in three lanes. Two gaps are left in the sample on purpose
  View > Control and risk gap check lists risks with no control, controls with no evidence, controls with no risk, controls with no owner and evidence not linked to a control
  Red nodes are risks, green nodes are controls and teal nodes are evidence. A link of any type, in either direction, joins them. Click a row to go to that node
  Two new link types for Application Mapping Structures: mitigated by and evidenced by


EARLIER IN 1.64.0

Two-way cross-links: tick Arrows both ways in the link dialog (Application Mapping Structures) to draw an arrowhead at each end
  Each item then relies on the other, so Show impact follows the link both ways. Untick it to go back to one arrow
  Kept when you save, copy and paste, duplicate and merge. Maps that use no two-way links are saved exactly as before


EARLIER IN 1.63.0

Node shapes: a node can be a pill, square, ellipse, database (cylinder), hexagon, diamond or document
  Right-click a node, choose Node shape and pick one (the current one is ticked). Select several nodes first to change them all
  A shape belongs to that one node: its children do not follow it. Rounded puts it back to the usual box
  The Date Axis keeps its own markers. Shapes are drawn in PNG and SVG exports and are saved in the map file
  Hidden by Simple Menus. A map that uses no shapes is saved exactly as before


EARLIER IN 1.62.1

Licence added (PolyForm Internal Use 1.0.0). It is shown in About and in the LICENSE file. No change to how the app works.


EARLIER IN 1.62.0

Zones: labelled, coloured boxes behind the nodes, for layers or groups such as a Windows CA or Security controls
  Add one from Tidy > Zones > Add zone, or right-click empty canvas, or select nodes and choose Zone around selection
  Drag the title bar to move the zone with the nodes inside it. Drag the corner to resize. Double-click the title to rename
  Right-click the title for Fit to contents, Tidy contents, colour and Delete zone. The nodes are never deleted with a zone
  Tidy (whole map) arranges each zone's nodes inside that zone and the rest of the map as usual
  Zones appear in PNG and SVG exports. A map with no zones is saved exactly as before. See "Zones" in the User Guide

EARLIER IN 1.61.2

Two new Tidy layouts, for the whole map or the selected branch (Tidy menu, and the right-click Tidy branch menu):
  Radial (fan out): the top node in the middle, branches fanning out around it like a classic mind map. Good for presenting a topic
  Layered flow: columns from left to right, so whatever leads to a node (its parent, dependencies and cross-links) sits to its left. Good for processes
Right-click menu is more compact on a mouse, and has a Tidy branch menu in the Branch section
Map files made by other tools can ask to be tidied when opened ("tidyOnOpen"). Your own maps are never rearranged on open

EARLIER IN 1.61

When done (right-click a top-level node): choose what happens to the completed items in that list only. Click again for the next choice
  Keep: they stay where they are (as before)
  Move to Done: they move, with anything beneath them, into a folded Done node under the list. Nothing is lost. Set an item's status back and it returns
  Fade: they stay in place, dimmed and struck through
  Hide: they are hidden, for this list only
  Handy for a to-do list next to a plan on the same map. Hidden by Simple Menus. See "When done" in the User Guide

EARLIER IN 1.60

Continue last session reconnects your file (Edge and Chrome): Ctrl+S, auto-save and Shared map carry on writing to the file you last saved.
  The start screen card says which file. If the file changed after your last edit here, MindLoom opens the file instead and tells you
Drag a file onto the window to open it: a .json map opens, a .csv or .md file is imported into the open map
Deleting several nodes no longer asks first. A message says what was deleted, with an Undo button
The save badge reads "Not saved to a file" with a Save button until the map is in a file
The Date Axis shows a hint when nothing on the map has a date yet
A tidier About box: core features, shortcuts and tips on three tabs
One-page cheat sheet to print: docs/guide/cheatsheet.html (or docs/guide/MindLoom-cheatsheet.pdf), online at mindloom.fun/guide/cheatsheet.html, also linked from About and the User Guide
Behind the scenes: every undoable edit now goes through one route, and the app has a 650 KB size budget

EARLIER IN 1.58

Start screen: MindLoom opens on a gallery of ready-made maps. Pick one, choose Continue last session, or Open existing map. Untick Show on startup to skip it
Templates (File > New from template): Blank, Mind map, Programme roadmap, Risk and issue tree, Stakeholders and RACI, Workshop, Requirements trace and
  Application landscape. Save your own with File > Save as template. Each one opens laid out so you can see what the map is for
Map types: a chip beside the views sets the kind of map (Plan, Mind map, Workshop, Stakeholders, Application landscape). It tidies the toolbar to the
  views that suit that kind of map. Nothing is switched off: everything is still in the View menu and Ctrl+K
Workshop mode (Settings): capture a meeting live into an Inbox of sticky notes, then drag each one onto a theme
Coverage (View > Coverage): a docked panel that checks the map is connected the way you expect, for example every requirement has a test. Gaps are ringed on the map
Stakeholders and RACI: people as pills with initials and role, R, A, C and I links with letter badges, a key, a warning for a deliverable with no Accountable,
  and View > RACI matrix. Press R, A, C or I while drawing a link to set its type
Application landscape turns Application Mapping Structures on while you use it
Auto-save to file switches on by itself the first time you Save. Switching on Shared map now explains first that the file must be in a synced folder
Saved Views have moved off the toolbar (still in the View menu, and V). Presentation mode has been removed
All of the above is hidden by Simple Menus where it is a specialist feature, and off until you use it. See the User Guide

EARLIER IN 1.42

Shared map (File > Shared map, Edge and Chrome, off by default): people who keep one map file in a synced folder (OneDrive, for example)
  get each other's changes merged in automatically, about every 15 seconds and when they save
  Everyone opens the shared file, then switches Shared map on. The same field-by-field rules as Merge from file apply
  It waits while you type or drag, never adds Undo steps for others' changes, and leaves an unreadable file alone
  See "Shared map" in the User Guide

EARLIER IN 1.41

Merge from file (File > Import > Merge from file): combine another copy of a map, from a colleague or a OneDrive duplicate, into yours.
  A preview shows what will be added, updated or deleted before anything changes, and the merge is one undo step
  Item by item, field by field: if one person changes an owner and the other a due date, both changes are kept
  The same result whichever of you does the merge. Needs files saved by 1.40 or later for the best result
  Not merged: saved views, baselines, bookmarks, colour names and settings. Yours stay as they are
  See "Merging two copies of a map" in the User Guide

EARLIER IN 1.40

Nothing changes in how MindLoom looks or works. This release rebuilds the inside of the app so future updates are quicker and safer
Undo uses far less memory on large maps
File format 6: each node now carries an id, a last-changed time and (if you set your name) who changed it, and the map keeps a list
  of recently deleted nodes. This is groundwork for merging two people's copies of a map in a later release.
  Files from earlier versions open normally. MindLoom 1.38 and earlier open a format 6 file with a notice
Development (source files, build tool and tests) now lives in a separate repository; this one holds the app you download

EARLIER IN 1.38

Simple Menus (Settings): hides the specialist items from the menus and toolbar, off by default. Ctrl+K still finds every command
User Guide link: File > User Guide and the About screen open the online guide (only when clicked; MindLoom never goes online by itself)

EARLIER IN 1.37

Quick capture (key Q, or Edit > Quick capture): a one-line box that adds a task under an Inbox node without choosing where.
  Add #tags, an @owner and a trailing date (today, tomorrow, fri, +2w, 27/11) in the same line; a live preview shows
  what it understood and each capture is one undo step
Renamable colour categories: double-click a colour on the colour bar, or use View > Panels > Legend / Rename Colours.
  Pick a ready-made label set (Task status, RAG, Workstream) or Reset to the original names. Names are saved with the map
Export SVG (vector image, editable in PowerPoint or Inkscape) and Export presets (File > Export > Export Presets)
Details Layout (Home or Settings tab): Classic, At a glance or Side panel for the details panel

APPLICATION MAPPING STRUCTURES (OPTIONAL, OFF BY DEFAULT)

Settings > Application Mapping Structures turns it on for the current map (saved in the file). While it is off
nothing changes on screen. When on:
  Link types on cross-links (builds from, deploys to, authenticates via, ...) with colours and a note
  Migration wave per node (Wave 1 to 8, stored as a tag)
  Impact view: right-click > Show impact, or View > Dependencies. Highlights everything that relies on a
    node (direct and indirect), what it relies on, and checks owners and wave order
  Dependency check: nodes with no links, no owner or no wave, and waves that look out of order
A relation reads "A relies on B": a dependency (A waits for B) or a cross-link drawn from A to B.

MAPPING AND EDITING

Mind map canvas with unlimited nodes, add child (Tab) and add sibling (Enter)
Edit in place (F2), delete, duplicate subtree, detach a branch as its own root
Add several nodes at once (Edit menu or right-click): paste or type a list, one node per line,
  indent to nest, then add as separate roots or under the selected node
Copy, cut and paste whole branches (Ctrl+C, Ctrl+X, Ctrl+V), including between maps
Undo and redo
Collapse and expand branches, collapse all, expand all
Cross-links between any two nodes, with labels
Dependencies: "Depends on" and "Needed by", with cycle protection, arrows, and "Waiting on" badges
Multi-select
Snap to grid and lane bands
Curved or straight connectors

NODE DETAILS

Status: To do, Ongoing, Completed, Blocked, Awaiting and others. The date an item was completed is recorded, so reports show when work finished
Due dates and start dates, with quick buttons (Today, Tomorrow, +1 week, +2 weeks, +1 month) that work on whichever date field you click
Owner and tags
Notes and a movable details panel (drag its title bar, double-click to reset)
Optional sections, opened with buttons in the details panel (open by default when the node has content):
  Tags
  Checklist: tick-off items inside a node, with a count shown on the node
  Progress: % complete, shown as a bar on the node
  Repeat: recurring tasks (every n days, weeks, months or years). Completing one rolls its dates forward, ticks the checklist off and resets progress
Bookmarks, with quick jump
Activity and comments (optional, off by default; Settings > Editing > Advanced Activity & Comments, saved per map). When on, each item keeps a history of changes to status, start date, due date and owner, plus typed comments. Moving a single due date asks for a reason (Dependency, Scope change, Resourcing, Client request, or your own). Open it with the speech-bubble button next to Dependencies in the details panel, or the comment chip on a node. Quick repeat edits merge into one entry, the newest 50 are kept per node, and the status report shows the reason for a moved date and the latest note. Settings > Editing > Your name signs entries (kept in the browser). Turning it off hides the history but keeps it in the file

LAYOUT AND VIEWS

Horizontal tree and vertical tree, for the whole map or a single branch
Balanced tree (both sides), with the root in the middle and branches split left and right, for large maps
Tidy layout
Fit All, Centre, zoom, and a minimap
Focus Roots, to show only the roots you choose
Outline view (indented list)
Timeline (Gantt style)
Date Axis (next to Agenda and Timeline on the toolbar), which lays the map out along a calendar with months and quarters (Q1 to Q4). See DATE AXIS below.
Agenda (key A): a side panel grouping your tasks into Overdue, Due today, Next 7 days and Under way, with an owner filter. Tick a task to complete it, and tick checklist items inline
Board (kanban), with columns by status
Status report (key R): a ready-to-send summary, printable, with:
  A Red, Amber or Green health line that says what drove it
  An optional headline you type, which goes into the copy, download and print
  Changes since the last report: newly completed, newly overdue, newly blocked, date changes, new and removed items. Copy, Download and Print each save a snapshot for next time
  Against baseline: what has slipped, what is earlier, and what is on plan (see DATE AXIS)
  Sections for Overdue, Blocked, Awaiting, Waiting on prerequisites, Critical path, Due soon and Completed, with days overdue and checklist or progress on each line, and items that fit several sections written out once
  Filters by owner and project, for the whole map or a selected branch (root trees hidden with Focus are left out)
  Completion counted on tasks, not group headings, with a second figure that allows for checklists and progress
  Workload by owner
  Copy formatted (pastes as real headings and bullets into Outlook, Teams, Gmail or Word), Copy Markdown, Download .md and Print
Statistics and legend
Presentation mode

DATE AXIS

Critical path view: show only critical items with their context, with critical links highlighted
Slide view: a clean, labelled-lane layout for PowerPoint, with non-critical items dimmed, a legend, and high-resolution PNG export
Bars for items with a start and due date, markers for items with one date, grouped in swimlanes by workstream
Quarter and month headings, month gridlines, alternate quarter shading, and a Today line
Zoom buttons for Q1, Q2, Q3, Q4 and the whole Year, plus a Today button
Fold or unfold lanes, one at a time (the - and + button on a lane bar) or all at once (Fold lanes)
Lines setting: Off, Selected (only the selected node's links) or All
Bars coloured by workstream, with a status stripe on the left of each bar (Settings: Date Axis Bar Colours)
Nodes with no date are hidden, unless something dated sits beneath them. A button shows how many are hidden and brings them back
Lane names pinned to the left edge, and bar names that stay readable when the start of a bar is off-screen
Drag a bar to change its dates, or drag its ends to change the start or due date
Baselines (Baseline button, or Settings > Baselines): save every start and due date as a named plan, up to five. A dashed ghost then shows where each moved bar was planned, with the slip in days (+12d, -5d). The ghosts appear in PNG export and print, and the report lists what slipped
Automatic tidy so that nodes never overlap, and switching the axis off puts every node back where it was

FINDING THINGS

Search (/)
Filter bar (Ctrl+F)
Hide Completed
Saved Views (toolbar button), which store a named combination of filters, layout and view, and can be recalled at any time
Command palette (Ctrl+K), with recent commands, searches every action

DATES

Shift dates for a node, or for a branch plus its linked nodes, by a number of days

FILES AND SAVING

Saved automatically in the browser (localStorage), with rolling backups and a Restore backup option
The app always opens on a fresh map; your previous map is kept under File > Restore backup ("last session")
Save, Save As and Load as a JSON file. The file records its format and version (currently 5), and keeps baselines, the report snapshot and the activity history. Older files open normally; older versions of MindLoom ignore the new parts and would drop them if they saved the file
Auto-save to your file, using the File System Access API, with the save status shown
Export to CSV, Markdown and PNG
Import from CSV and Markdown
Print (Ctrl+P)

SETTINGS AND INTERFACE

Light and dark theme
Hover popups on or off (off by default)
Highlight Selection: fade everything unrelated to the selected node and show only its own links and dependencies
Grouped toolbar with menus: File, Edit, View, Link, Tidy, Settings (grouped into Appearance, Editing and Planning, with the Date Axis options in their own submenu)
Close (×) buttons on every panel
Phone layout: quick-action bar at the bottom (add, child, sibling, link, views)
Works fully offline as a single HTML file with no dependencies

DEMO DATA

Five built-in demos, including the Annual Roadmap, which uses the Date Axis. Open About, click the version number 5 times, then choose Demo data.

UPDATES
About > "Check for updates" looks up the latest version on GitHub (reads version.json in this repo). It runs only when you click it; the app never checks by itself, so it stays fully offline otherwise. Maintainers: bump version.json when publishing a release.

RIGHT-CLICK MENU
Grouped as Edit details / Rename / Bookmark, then Add, Connect, Branch (collapse, copy, cut, paste, duplicate, shift dates, detach) and Delete.
