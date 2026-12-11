---
name: "monthly-prep"
description: "Monthly planning and Houston cultural preview saved to Craft. Use only when the user asks for monthly prep or a monthly preview, usually at the start of a month."
---

# Monthly Prep Skill

This skill generates a curated monthly preview and planning report and saves it to Craft. It is typically run on the 1st of every month, or whenever the user asks for an upcoming or current month. It scans Google Calendar, courses (HCP & Glassell), Houston art/photo exhibits (Glasstire), city events/festivals (Visit Houston), and upcoming movie releases.

## Sources & Storage

Resolve these before doing any work, and say in chat which ones you used:
- **Google Calendar**: read events with the Google Calendar connector's tools (list or search events). Read every calendar the user has, not only the primary one: list the calendars first, then list events on each. If the connector is not available or not signed in, skip the calendar part of pillar 1, say so in the report, and tell the user to reconnect Google Calendar in their connector settings. Never guess events.
- **Tasks & deadlines**: read open Craft tasks with `tasks list --scope upcoming` and `tasks list --scope active`. If running on the user's Mac with the `apple-reminders` CLI, also check `apple-reminders list --incomplete`.
- **Craft**: all output goes to Craft through the Craft MCP tools (`craft_read` for reading, `craft_write` for changes). Never write local files. If the Craft tools are not available, stop and tell the user that Craft must be connected.
- **AI Tasks folder**: find it with `folders list --filter "^AI Tasks$"`. If it does not exist, create it with `folders create --name "AI Tasks"` and tell the user.
- **Monthly Prep folder**: the `Monthly Prep` subfolder of AI Tasks. If it does not exist, create it with `folders create --name "Monthly Prep" --parent <aiTasksFolderId>`.

### Layout in Craft

- Folder: `AI Tasks / Monthly Prep`
- One document per month, titled `YYYY-MM` (e.g. `2026-12`).
- One index document titled `Monthly Prep Index`, holding a table that links to every monthly report.

### Creating or updating the monthly document

1. Run `documents list --folder <monthlyPrepFolderId>` and look for a document titled `YYYY-MM`.
2. If it does not exist, create it with `documents create --title "YYYY-MM" --folder <monthlyPrepFolderId>`. Keep the returned `rootBlockId`.
3. If it exists, read it with `blocks get <rootBlockId> --format markdown`. Keep the user's content in section 6 (Personal Scratchpad). Update the other sections in place with `blocks update` / `blocks add` / `blocks delete`; do not create a duplicate document.
4. Add content with `blocks add --id <rootBlockId> --markdown "..."`. Use real newline characters, not the two characters `\n`. Do not repeat the document title as body text. Batch several commands with `;` when the IDs are known.
5. Optionally set a Houston cover photo: `blocks search-unsplash houston skyline`, then `blocks update --id <rootBlockId> --cover-url "<url>" --cover-attribution "<attribution>"`.
6. Use real Craft tasks (`- [ ] ...`) for bills, deadlines, and goals, so they show up in the user's Craft task lists.

### Updating the index

1. Find or create the `Monthly Prep Index` document in the Monthly Prep folder.
2. Keep one table with columns `Month | Highlights | Generated`. Add or update the row for this month. Link the month to its Craft document with the link from the write result.

---

## Core Information Sources & Workflow

For the targeted month, systematically collect data across the 5 core pillars. Use the web search and web fetch tools for all web sources.

### 1. Google Calendar & Deadlines (Personal Schedule)
- List the month's events from Google Calendar, from the first day 00:00 to the last day 23:59 in the user's time zone (America/Chicago). Expand recurring events into their individual dates.
- Filter out routine recurring work blocks (e.g. Start Work, Lunch, End Work, standing meetings) and declined events.
- Highlight:
  - Personal milestones, social events, trips, sports, medical appointments.
  - Birthdays & anniversaries (including the Birthdays calendar, if present).
  - Civic events (e.g., voting locations/times) and holidays (including the Holidays calendar, if present).
- For each event, keep the date, time, title, and location. Add the event's Google Calendar link when the connector returns one.
- Check open Craft tasks (and Apple Reminders, if available) for high-priority bills, medication/pet deadlines, and monthly setup tasks.

### 2. Continuing Education & Art Courses
- **Houston Center for Photography (HCP)**:
  - URL: `https://www.edu.hcponline.org`
  - Fetch offerings via the Squarespace JSON endpoints:
    - `https://www.edu.hcponline.org/courses-workshops/all?format=json`
    - `https://www.edu.hcponline.org/courses-workshops/workshops?format=json`
    - `https://www.edu.hcponline.org/courses-workshops/courses?format=json`
  - Detail specific upcoming classes starting that month:
    - Direct class URL, exact start dates/session count, meeting times (CST), in-person vs. Zoom, instructor, price/materials, skill level, and core curriculum.
  - Also note critique groups (`/critique-groups`) and lab access (`/digital-lab`).
- **Glassell Studio School (MFAH)**:
  - URL: `https://www.mfah.org/learn/glassell-studio-school`
  - Track current term progression and exact registration windows for upcoming terms (e.g. Spring registration opening mid/late November).
  - Note student/faculty exhibitions at Leslie and Brad Bucher Gallery.

### 3. Houston Photography & Visual Arts Shows (Glasstire)
- URL: `https://glasstire.com/event-regions/houston/`
- Individual event links are structured as `https://glasstire.com/events/YYYY/MM/DD/<slug>/`.
- Extract:
  - Direct Glasstire link for every show.
  - Exhibition title and featured artist(s).
  - Exact venue, address, and neighborhood (e.g., The Silos at Sawyer Yards, Silver Street Studios, Redbud Arts Center, Inman Gallery, Sabine Street Studios).
  - Exhibition run dates and opening/closing reception dates & times.
  - Summary of the photographic/curatorial concept.

### 4. Houston Events, Festivals, Exhibits & Music (Visit Houston)
- URL: `https://www.visithoustontexas.com/events/` and monthly guide `https://www.visithoustontexas.com/blog/post/your-guide-to-<month>/`
- Identify major cultural events, food/street festivals, museum exhibitions, outdoor events (Discovery Green), performing arts, and concerts.
- Include direct event links, dates, and locations.

### 5. Movies Coming to Theaters
- Check theatrical release calendars for the month (wide studio releases, prestige indie/A24/Neon titles, and local specialty screenings).
- Include release dates, directors, starring cast, and brief loglines.

---

## Standard Report Format (Craft document `YYYY-MM`)

The document title is set by `documents create`, so the body starts at the callout.

```markdown
<callout>Monthly Prep for [Month YYYY]. Generated YYYY-MM-DD HH:MM. Status: Active</callout>

## 1. 📅 Calendar & Key Dates
*Personal milestones, birthdays, holidays, sports, and commitments from Google Calendar.*

| Date | Event / Occasion | Category | Notes / Location |
| --- | --- | --- | --- |
| YYYY-MM-DD | Event Title | Birthday / Personal / Holiday | Description / Times / Venue |

### Key Bills & Monthly Deadlines
- [ ] Due Date: Task / Bill Name

---

## 2. 🎓 Continuing Education (HCP & Glassell)
*Specific workshops, courses, and studio registration windows available to sign up for this month.*

### Houston Center for Photography (HCP)
- **[Class Title](direct-link)**
  - **Dates**: Month DD – Month DD, YYYY (N sessions)
  - **Schedule**: Day, Time CST (Location / Online)
  - **Instructor**: Name | **Level**: Level
  - **Cost**: $X tuition (Discounts)
  - **Focus**: Syllabus summary...

### Glassell Studio School (MFAH)
- **Active Term / Workshops**: Details...
- **Registration Windows**: Key dates for next term...

---

## 3. 📷 Houston Photography Shows & Openings (Glasstire)
*Curated visual arts exhibitions, photography installations, and gallery receptions across Houston.*

- **[Exhibition Title](glasstire-url)**
  - **Venue**: *Gallery Name* (Full Address)
  - **Dates**: Run dates
  - **Opening / Reception**: Date & Time
  - **Details**: Curatorial summary...

---

## 4. 🎪 Houston Happenings: Festivals, Exhibits & Concerts (Visit Houston)
*Citywide festivals, major museum exhibitions, and live performances.*

---

## 5. 🎬 Movies Coming to Theaters
*Notable theatrical and limited/indie releases this month.*

| Release Date | Title | Director / Studio | Genre / Overview |
| --- | --- | --- | --- |

---

## 6. 📝 Personal Scratchpad & Monthly Goals
*Personal goals, selections, and scratchpad for the month.*
- [ ] Goal / action item 1
```

---

## Execution Guidelines

1. **Precision & Direct Links**:
   - Always include direct URLs for HCP class registrations and Glasstire exhibition pages.
   - For HCP, use the Squarespace JSON endpoints (`?format=json`) to get real-time schedules, pricing, and instructors.
   - For Glasstire, inspect the Houston region page and parse individual event pages for venues, addresses, and reception times.
2. **Read-only calendar**: only read Google Calendar. Never create, change, or delete calendar events in this skill. If an exhibit or class looks worth adding, list it in section 6 as a Craft task instead.
3. **Verify the write**: after adding content, run `blocks get <rootBlockId> --format markdown` and make sure that the tables and links came through. Fix any block that saved as plain text.
4. **Updating Index**: every execution updates both the `YYYY-MM` document and the table in `Monthly Prep Index`.
5. **Finish in chat**: give a short summary of the month's highlights and links to the monthly document and the index.