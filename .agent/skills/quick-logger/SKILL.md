---
name: quick-logger
description: Quick-capture logging, bookmarking, Reminders inbox ingestion, and queue management system for AI Tasks/Logs. Supports past logs (Movies, Reading, Ideas, Purchases, Bookmarks), web bookmarking with auto-categorization and page extraction, Apple Reminders ingestion from "Minis Queue" / "Minis Inbox", forward-looking queues (Watchlist, Reading-List) with timestamps, Option B markdown blocks, verified artifacts, and automatic queue-to-log graduation.
---

# Quick Logger Skill

Use this skill whenever the user:
1. Logs something they experienced (watched a movie, read a book/article, had an idea, bought something).
2. Shares a bookmark URL or link to save.
3. Asks to ingest or process items from Apple Reminders (`Minis Queue` by default, or `Minis Inbox`).
4. Adds an item to a queue/wishlist ("I want to watch X", "Add Y to my reading list").
5. Completes an item that was in a wishlist (crosses it off the list and migrates it to the log).

## Environment Resolution

Resolve these before doing any work, and say in chat which ones you used:
- **AI Tasks root**: use `$AI_TASKS_DIR` if set; otherwise `/var/minis/mounts/AI Tasks` if it exists; otherwise ask the user where to save. Never create the root directory silently. Paths below are written relative to this root as `<AI_TASKS>`.
- **Reminders**: use the `apple-reminders` CLI if installed, otherwise a reminders connector/MCP tool if available. If neither exists, tell the user Reminders ingestion is unavailable here; logging and bookmarking still work.

## Storage Layout

Target directory: `<AI_TASKS>/Logs/`

### 1. Queues / Backlogs (Things to do)
- `Watchlist.md` — Movies & shows queued to watch.
- `Reading-List.md` — Books, articles, essays queued to read.
- Dynamic queue files if requested (e.g. `Wishlist.md` for products).

### 2. Logs & Bookmarks (Things experienced / captured)
- `Movies.md` — Movies & shows already watched.
- `Reading.md` — Books, articles, essays already read.
- `Ideas.md` — Concepts, creative thoughts, project hypotheses.
- `Purchases.md` — Completed purchases and gear.
- `Bookmarks.md` — Saved web links, tools, references, essays, classified by topic.
- Dynamic category files for novel domains (e.g. `Restaurants.md`, `Events.md`).

---

## Apple Reminders Ingestion Workflow

When the user asks to process their reminders or check for items:
1. **Find Target List**:
   - By default, read from the list named **`Minis Queue`**, unless the user explicitly asks for `Minis Inbox` or another list.
   - Look the list up by name (list the available Reminders lists, then use the matching list's ID). If no list matches exactly, stop and ask; do not guess.
2. **Fetch Incomplete Reminders**:
   - Run `apple-reminders list --list-id <list-id> --incomplete`.
3. **Inspect Reminder Fields (Title, Notes, Tags, URL)**:
   - **Notes Field**: Always extract the reminder's `notes` content. If present, preserve it directly in the entry's `- **Notes**:` or `- **User Notes**:` field.
   - **Tags (#tag)**: Extract any hashtag labels found in the title or notes (e.g. `#favorite`, `#urgent`, `#week`, `#tech`). Append them to the entry's `- **Category**:` or add a `- **Tags**:` line.
   - **URL Field / Embedded Links**: Always check the reminder's `url` property as well as any links pasted inside `notes` or `title`. Strip tracking parameters (`utm_*`, etc.).
     - **MANDATORY**: If the reminder contains a URL (in the `url` field, `notes`, or `title`), **always explicitly include that URL** in the generated log entry under `- **Artifact**: [<Label>](<URL>)` or as an explicit link field. Never omit or drop the reminder's source URL.
4. **Parse & Route Each Item**:
   - **Bookmarks / URLs** (`Bookmark: https://...` or raw URL in title/notes/url field):
     - Extract URL and strip tracking parameters.
     - Inspect page title and meta description.
     - Carry over the reminder's `notes` into `- **User Notes**:` and any `#tags` into `- **Category**:`.
     - Auto-categorize and append to `Bookmarks.md`.
   - **Movies / Shows** ("Watch X" / "Movie: X" / "Watched X"):
     - If queued to watch ➔ append to `Watchlist.md` (put reminder notes into `- **Reason / Source**:` or `- **Notes**:`).
     - If already watched ➔ resolve canonical IMDb link and append to `Movies.md` with the reminder notes in `- **Notes**:`.
   - **Books / Reading** ("Read X" / "Book: X"):
     - If queued ➔ append to `Reading-List.md` (preserving notes & tags).
     - If read ➔ append to `Reading.md`.
   - **Ideas / Thoughts**:
     - Append to `Ideas.md`, using title as summary and reminder notes as the detailed thought.
   - **Events / Tasks / Other**:
     - Route to `Events.md` or a matching `<Category>.md`, keeping all note text.
5. **Mark Reminders Complete**:
   - Only after its entry has been written to the target file, mark each processed reminder complete with `apple-reminders complete --id <id>`. Completing keeps the original recoverable if an item was misrouted.
   - Delete (`apple-reminders delete --id <id>`) only when the user explicitly asks for deletion in this request.
   - Leave any reminder you could not confidently route untouched, and list it in the summary.
6. **Summarize in Chat**:
   - Report which items were processed, their notes/tags captured, target file, and confirmation that the reminder was completed (or deleted, if asked).

---

## Bookmark System & Auto-Categorization

When the user provides a URL or bookmark:
1. **Fetch Page Metadata**: Use `curl` or browser tools to inspect the `<title>`, meta description, domain, and main topic. Clean tracking parameters (`utm_*`, etc.).
2. **Determine Subcategory / Section**: Auto-categorize into a section within `Bookmarks.md`:
   - `## Dev & Tools` (software libraries, GitHub repos, dev tools, CLI utilities, APIs)
   - `## AI & Machine Learning` (models, papers, prompts, AI demos, frameworks)
   - `## Design & Creative` (typography, UI/UX, photography, visual art, inspiration)
   - `## Articles & Longform` (deep-dive essays, journalism, blog posts, think pieces)
   - `## Media & Entertainment` (video channels, music, podcasts, interactive web)
   - `## Reference & Docs` (cheatsheets, specs, reference guides, databases)
   - *(If a bookmark fits an entirely new distinct domain, add a sensible new section header).*
3. **Format (Option B)**:
   ```markdown
   ### YYYY-MM-DD HH:MM — [<Page Title>](<URL>)
   - **Status**: [ ] Unprocessed
   - **Category**: #<subcategory>
   - **Domain**: `<domain.com>`
   - **Summary**: <1-2 sentence extraction of what the page/tool is>
   - **User Notes**: <User context or thoughts if provided, else omit or "Saved for reference">
   - **Next Action**: <Actionable follow-up, e.g. "Test CLI tool", "Read full article">

   ---
   ```

---

## Artifact & Link Discovery & Auto-Correction

Always normalize and auto-correct:
- If the user provides a misspelled title, incorrect director/author, misattributed creator, or fuzzy product name, resolve and record the canonical, correct name in the log.
- Never correct silently: when the recorded name differs from what the user wrote, add `- **As Entered**: <original text>` to the entry and mention the correction in chat.
- If more than one plausible match exists (e.g. remakes, same-titled books), ask instead of choosing.
- Always search and include verified artifact links:
  - **Movies / Shows**: IMDb link (`https://www.imdb.com/title/tt.../`), release year, correct director.
  - **Reading**: Correct title, author, Goodreads link, publisher/author page, or paper DOI / arXiv link.
  - **Purchases / Products**: Exact canonical product/brand name, product page, manufacturer, or store URL.
  - **Bookmarks / Links**: Canonical page title, domain, meta description, and primary tags.
  - **Ideas / Projects**: GitHub repos, reference sites, or prior art.

Search methods:
- Shell search via Wikipedia API (`curl -s "https://en.wikipedia.org/w/api.php?action=query&prop=extlinks&titles=<title>&elquery=imdb.com&format=json"`) or web lookup to resolve the canonical IMDb `tt...` ID.

---

## Entry Formats (Option B)

### Queue Format (e.g., in `Watchlist.md` or `Reading-List.md`)

```markdown
### YYYY-MM-DD HH:MM — <Title> (<Year/Author>)
- **Status**: [ ] Queued
- **Artifact**: [<Label>](<Verified URL>)
- **Key Details**: <Director / Author / Platform>
- **Reason / Source**: <Why added, recommendation source>

---
```

### Completed Log Format (e.g., in `Movies.md` or `Reading.md`)

```markdown
### YYYY-MM-DD HH:MM — <Title> (<Year/Author>)
- **Status**: [ ] Unprocessed
- **Artifact**: [<Label>](<Verified URL>)
- **Key Details**: <Director / Author / Cast / Platform>
- **Notes**: <User's thoughts, reactions, quotes, or details>
- **Next Action**: <Processing step when revisited>

---
```

---

## Graduation Workflow (Queue → Log)

When the user logs an item that exists in a queue (e.g. watches a movie on `Watchlist.md`):
1. **In the queue file** (e.g. `Watchlist.md`):
   - Update `- **Status**: [ ] Queued` to `- **Status**: [x] Completed (YYYY-MM-DD)`.
   - Add a note pointer: `*Moved to Movies.md*`.
2. **In the log file** (e.g. `Movies.md`):
   - Append the new completed entry with the current timestamp, artifact URL, user notes/review, and `Next Action`.
