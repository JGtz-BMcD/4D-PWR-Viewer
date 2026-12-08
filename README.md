# 4D PWR Viewer

A 3D / 4D project viewer for power-plant design and construction teams, delivered as **one HTML file**. It turns a general-arrangement (GA) drawing and a schedule into a navigable 3D model whose packages are coloured by design status, linked to schedule activities, and animated through time (4D).

There is no server, no install and no account. Open the file in Edge or Chrome. Work is stored in the browser on that PC; files move between people as exported bundles, viewer copies, or a shared model file in a SharePoint library.

**Current release: v40.** The file is [`PWR_4D_Viewer_v40.html`](PWR_4D_Viewer_v40.html). Older versions stay in the repository (`PWR_4D_Viewer_v30.html`, ...). See the [Releases](../../releases) page for what changed.

## How it is used

| | |
|---|---|
| **The master** | `PWR_4D_Viewer_vNN.html` is a blank, locked tool. It does not hold a project. It builds project files. |
| **A project file** | Made from the master with the **New project wizard** (a GA drawing, optionally a schedule). It is a copy of the tool with the project baked in, edited by the admin. |
| **A viewer copy** | A read-only file the admin exports for the wider team: orbit, search, filter, play the timeline, pin review comments. |
| **A shared model** | A file in a SharePoint library that several discipline leads sync their copies with (v39). |

## Main features

### Model
- **Packages** are the unit of work: a name, area, scope, status, schedule activity, dates, design group, leads, notes and links. Each package holds one or more **solids**: rectangles, circles, polygons, piles, parametric steel, tanks, routed runs.
- 3D and plan (orthographic) views at true scale over the GA drawing; colour by status, scope, area, design group or schedule drift.
- Geometry editor: draw, move, resize, duplicate, ungroup, array; **envelopes** for buildings and enclosures drawn over the concrete or steel they stand on; a section box to look through the model.
- **Disciplines (v39):** Structural, Mechanical and Electrical, each with its own scopes and tools. Structural: foundations, piles, steel, envelopes. Mechanical: above-ground and buried pipe, vessels. Electrical: cable tray, duct bank, cable bus, panels, switchgear, transformers.
- **Routed runs (v39):** pipe, tray, duct bank, cable bus, trench and encasement are drawn point to point with 90°, 45° or free turns. Pipe gets true elbows, runs can be groups of pipes, and PgUp / PgDn take a run vertical within a segment. A **below grade** view slices away everything above the plan.
- **Equipment on a foundation (v39):** a vessel, panel, switchgear or transformer drawn over concrete offers *place on top*; over nothing it can create a concrete pad **flagged for the structural engineer**.

### Schedule
- Reads a schedule from **PDF, CSV, TXT or TSV**. Packages are linked to activities by activity ID, schedule group or name; design dates, construction dates and status can be pulled, with every proposed change reviewed and ticked by the admin.
- Schedule matching is **segregated by discipline (v39)**: a mechanical or electrical activity is not offered to a structural package.
- Compares each new schedule with the last (finish dates moved, new and removed activities); **schedule history** and a **PM tab** show drift, trends, burn-up and workload per person.
- Exports the dates that differ from the imported schedule as a table for P6 or MS Project.

### 4D and reporting
- **4D player:** play, scrub and step through time; optional build-up animation (piles drop in, slabs settle, steel grows); camera orbit or follow; WebM video recording.
- **Forecast and at-risk:** ask in plain words (*"steel due in February"*, *"what is overdue"*), or use a date range; at-risk highlights what is due soon without being far enough along.
- **Look-ahead sheets** and one-page **team sheets** per person (PDF), the plan picture (PNG), the register (CSV).
- **Saved views and playlists** for guided reviews.

### Quality and review
- **Model health** checks the model against the schedule (missing links, date disagreements, floating steel, duplicates, open flags) with one-click fixes and *Smart fixes* that suggest missing groups and leads.
- **Review pins:** anyone with a viewer copy pins a comment on an object and exports it; the admin imports, replies and resolves.
- **Link drawings from a folder:** reads issued PDF title blocks and proposes which packages each sheet belongs to.

### Working together (v39)
- **Shared model:** one person publishes the model to a SharePoint library; each discipline lead syncs with it. The tool compares each copy against what was last agreed, package by package and by kind of change, shows what the others changed and what you changed, and you tick what moves. Changes by different leads merge; the same thing changed by two leads is a conflict you choose. A lead's own discipline is ticked to share; other disciplines are not.
- **One version for everyone:** the shared file records the newest tool version that has written to it. A copy on an older version is stopped from syncing and told how to upgrade.
- Edge and Chrome keep the link to the shared file; other browsers pick it each time.

### Keeping work safe
- A failed save is loud, with a rolling backup; **project bundles** capture geometry, schedule, site plan, settings and history in one file and are how a project moves to a newer version (*Admin > Upgrade an existing project*).
- An in-app change list, Help and About show what is new in each version.

## Getting started

1. Download `PWR_4D_Viewer_v40.html` and open it in Edge or Chrome.
2. Choose **New project** and give it a GA drawing (PDF or image) and, if you have one, a schedule.
3. Save the file the wizard builds. That is your project file.
4. For others to see it, **Export viewer copy**. To work with other leads, **Data > Shared model**.

## Notes

- Project files, bundles, shared model files and schedules contain project data. **Do not commit them to this repository.** Only the blank master is published here.
- The tool makes no network calls for model data. An optional, silent check looks for a newer version number.
- Built and tested in current Edge and Chrome; WebGL gives the best performance.
