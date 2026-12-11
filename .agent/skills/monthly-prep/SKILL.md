---
name: monthly-prep
description: Monthly planning, cultural preview, and preparation report generator. Use only when the user asks for monthly prep or a monthly preview (typically at the start of a month). Scans calendars, courses (HCP & Glassell), Houston art/photo exhibits (Glasstire), city events/festivals (Visit Houston), and upcoming movie releases, saving a structured monthly note to AI Tasks/Monthly Prep.
---

# Monthly Prep Skill

This skill generates a comprehensive, curated monthly preview and planning report for the user. It is typically run on the 1st of every month (or whenever requested for an upcoming/current month).

## Environment Resolution

Resolve these before doing any work, and say in chat which ones you used:
- **AI Tasks root**: use `$AI_TASKS_DIR` if set; otherwise `/var/minis/mounts/AI Tasks` if it exists; otherwise ask the user where to save. Never create the root directory silently. Paths below are written relative to this root as `<AI_TASKS>`.
- **Calendar & reminders**: use the `apple-calendar` / `apple-reminders` CLIs if installed; otherwise a calendar or reminders connector/MCP tool if one is available; otherwise skip pillar 1, and say so in the report instead of guessing.

## Target Storage Layout

- Destination directory: `<AI_TASKS>/Monthly Prep/`
- Monthly note format: `YYYY-MM.md` (e.g. `2026-11.md`, `2026-12.md`)
- Index / Directory README: `<AI_TASKS>/Monthly Prep/README.md`

Each execution generates or updates the specific month's note (`YYYY-MM.md`) and updates the `README.md` index linking to all monthly reports.

---

## Core Information Sources & Workflow

For the targeted month, systematically collect data across the 5 core pillars:

### 1. Calendar & Reminders (Personal Schedule)
- Run `apple-calendar list --start YYYY-MM-01T00:00:00 --end YYYY-MM-<lastday>T23:59:59` to inspect scheduled events.
- Filter out routine recurring work blocks (e.g. Start Work, Lunch, End Work).
- Highlight:
  - Personal milestones, social events, trips, sports, medical appointments.
  - Birthdays & anniversaries.
  - Civic events (e.g., voting locations/times) and holidays.
- Check open/upcoming reminders with `apple-reminders list --incomplete` for high-priority bills, medication/pet deadlines, and monthly setup tasks.

### 2. Continuing Education & Art Courses
- **Houston Center for Photography (HCP)**:
  - URL: `https://www.edu.hcponline.org`
  - Fetch offerings via the Squarespace API endpoints:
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
- **Glasstire (Houston Region)**:
  - URL: `https://glasstire.com/event-regions/houston/`
  - Direct individual event links are structured as `https://glasstire.com/events/YYYY/MM/DD/<slug>/`.
  - Extract:
    - Direct Glasstire link for every show.
    - Exhibition title and featured artist(s).
    - Exact venue, address, and neighborhood (e.g., The Silos at Sawyer Yards, Silver Street Studios, Redbud Arts Center, Inman Gallery, Sabine Street Studios).
    - Exhibition run dates and opening/closing reception dates & times.
    - Summary of the photographic/curatorial concept.

### 4. Houston Events, Festivals, Exhibits & Music (Visit Houston)
- **Visit Houston Texas**:
  - URL: `https://www.visithoustontexas.com/events/` and monthly guide `https://www.visithoustontexas.com/blog/post/your-guide-to-<month>/`
  - Identify major cultural events, food/street festivals, museum exhibitions, outdoor events (Discovery Green), performing arts, and concerts.
  - Include direct event links, dates, and locations.

### 5. Movies Coming to Theaters
- Check theatrical release calendars for the month (wide studio releases, prestige indie/A24/Neon titles, and local specialty screenings).
- Include release dates, directors, starring cast, and brief loglines.

---

## Standard Report Format (`YYYY-MM.md`)

When generating a monthly note, use this clean, structured format:

```markdown
# Monthly Prep — [Month YYYY]

> Generated on: YYYY-MM-DD HH:MM
> Status: Active / In Progress

---

## 1. 📅 Calendar & Key Dates
*Personal milestones, birthdays, holidays, sports, and commitments.*

| Date | Event / Occasion | Category | Notes / Location |
| :--- | :--- | :--- | :--- |
| YYYY-MM-DD | Event Title | Birthday / Personal / Holiday | Description / Times / Venue |

### Key Bills & Monthly Deadlines (Reminders)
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
| :--- | :--- | :--- | :--- |

---

## 6. 📝 Personal Scratchpad & Monthly Goals
*Personal goals, selections, and scratchpad for the month.*
- [ ] Goal / action item 1
```

---

## Execution Guidelines

1. **Precision & Direct Links**:
   - Always include direct URLs for HCP class registrations and Glasstire exhibition pages.
   - For web queries to HCP, use the Squarespace JSON endpoints (`?format=json`) to get real-time schedules, pricing, and instructors.
   - For Glasstire, inspect `https://glasstire.com/event-regions/houston/` and parse individual event pages for venues, addresses, and reception times.
2. **Updating Index**:
   - Every execution updates both `YYYY-MM.md` and the archive table in `<AI_TASKS>/Monthly Prep/README.md`.
