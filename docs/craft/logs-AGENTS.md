<!--
Reference copy of the "AGENTS.md" document in Craft (AI Tasks folder).
Craft is the source of truth. This copy can be out of date. Agents must not follow it.
Real IDs are replaced with placeholders such as <MOVIES_FOLDER_ID>. Find the real IDs in Craft.
Copied: 2026-12-09. Section 1 synced with Craft on 2026-12-09.
-->

# AGENTS.md

Instructions for any AI agent that reads or changes the logs in this space. Read this page before you add, move, or edit an item.

## 1. Core rules

- Craft is the only place for logs. Do not write local files or markdown copies of log items. This rule does not apply to backups of this page.
- One item = one document. Every item also gets one row in its category's index table.
- Check for duplicates before you add anything. Read the index table first. If the item exists, update its doc and row. Do not make a second copy.
- Keep the doc and the row in step. If you change the Status in one, change it in the other.
- Never delete a doc or row unless the user asks for that deletion in the current request.
- Say in chat what you did: which items went where, what you skipped, and why.

## 2. Map

All logs live in **AI Tasks → Logs**. Each category is a folder. Each folder has one doc called *Category Index*, which holds a table (Craft collection) with one row per item.

These IDs were correct on 2026-12-05. If a call fails, look them up again with `folders list` and `collections list`.

- **Movies** (things watched) — folder `<MOVIES_FOLDER_ID>` — table `<MOVIES_TABLE_ID>`
- **Watchlist** (to watch) — folder `<WATCHLIST_FOLDER_ID>` — table `<WATCHLIST_TABLE_ID>`
- **Bookmarks** (saved links) — folder `<BOOKMARKS_FOLDER_ID>` — table `<BOOKMARKS_TABLE_ID>`
- **Purchases** (things bought) — folder `<PURCHASES_FOLDER_ID>` — table `<PURCHASES_TABLE_ID>`
- **Wishlist** (things to buy) — folder `<WISHLIST_FOLDER_ID>` — table `<WISHLIST_TABLE_ID>`
- **Travel** (places to go) — folder `<TRAVEL_FOLDER_ID>` — table `<TRAVEL_TABLE_ID>`
- **Ideas** (thoughts and projects) — folder `<IDEAS_FOLDER_ID>` — table `<IDEAS_TABLE_ID>`
- **Events** (local happenings) — folder `<EVENTS_FOLDER_ID>` — table `<EVENTS_TABLE_ID>`

Other folders in AI Tasks:

- **Movie Profiles** — full movie breakdowns (plot, poster, stills). Made with the movie-profile skill. Not a log.
- **Monthly Prep** — monthly plans. Made with the monthly-prep skill. Not a log.

Not created yet: **Reading** (things read) and **Reading List** (to read). Create them the first time a book or article comes in (see section 7).

## 3. Where an item goes

- Watched a movie or show → **Movies**
- Wants to watch → **Watchlist**
- Bought it, or the note says I have it → **Purchases**
- Wants to buy a product → **Wishlist**
- A website, tool, article, or shop (not one product) → **Bookmarks**
- A place, trip, hotel, or course → **Travel**
- A thought, concept, or thing to build → **Ideas**
- A dated or seasonal happening → **Events**
- Read it → **Reading**; wants to read → **Reading List**

If an item fits two places, pick one and link the other in the notes. Example: a gift shop can be a bookmark, and one product from it can be a Wishlist item. If you cannot tell where it goes, ask. Do not guess.

TV shows go in Movies and Watchlist for now. The Director column holds the creators, marked (creators).

## 4. Status

The table option and the doc's checkbox line must match.

- **Queued** — in a to-do list (Watchlist, Wishlist, Reading List). Not done yet.
- **Unprocessed** — logged, but the user has not reviewed it. Every new log item starts here.
- **Processed** — the user has reviewed it. Only set this when the user says so.
- **Moved** — a queue item that graduated to a log (see section 6). The row stays for history.

## 5. How to add an item

1. Read the index table: `collections items-get --collection ID`. Check for the item.
2. Create the doc: `documents create --title Name --folder FOLDER_ID`. Note the rootBlockId and the documentId from the app link.
3. Fill the doc: `blocks add --id ROOT_BLOCK_ID --markdown ...`. Do not repeat the title in the body.
4. Build the doc link: `https://docs.craft.do/editor/d/<SPACE_ID>/DOCUMENT_ID`
5. Add the row with `collections items-add`. Use the --items JSON form for many rows at once. Add `--allow-new-options` if you use a new Section value.

Doc title: the clean name of the item, with no date. Movies and shows: Title (Year). Bookmarks: Name — short description.

## 6. Queue to log (graduation)

When the user finishes a queued item (watches a Watchlist show, buys a Wishlist item):

1. Find its row in the queue table.
2. Move the doc to the log folder (check `documents move --help`). The link stays the same.
3. In the doc, set Status to Unprocessed, add the date finished, and add the user's notes.
4. Queue row: Status = Moved, MovedTo = Log name (YYYY-MM-DD).
5. Add a row to the log table with the same doc link and Status Unprocessed.

## 7. Doc formats

Every doc starts with:

- `- [ ] **Status**: Queued or Unprocessed`
- `- **Logged**: YYYY-MM-DD`
- `- **Artifact**: [Label](verified URL)`

Then add these lines for each category:

- **Movies**: Key Details (director, cast, platform) · Notes · Next Action
- **Watchlist**: Key Details · Reason / Source · Tags (optional)
- **Bookmarks**: Section · Category (#tags) · Domain · Summary (1–2 sentences) · User Notes · Next Action
- **Purchases**: Key Details · Notes · Tags (optional) · Next Action
- **Wishlist**: Key Details · Reason / Source · Tags (optional)
- **Travel**: Location · Key Details · Tags · Notes · Next Action
- **Ideas**: Thought · Prior Art · Next Action
- **Events**: Key Details (place, date, type) · Notes · Next Action

Table columns: Movies and Watchlist use Title, Doc, Year, Director, Logged, Status (Watchlist also has MovedTo). Bookmarks use Item, Doc, Section, Domain, Logged, Status. Travel uses Place, Doc, Location, Type, Logged, Status. Ideas uses Idea, Doc, Logged, Status. Purchases, Wishlist, and Events use Item, Doc, Logged, Category, Status (Wishlist also has MovedTo).

To create a missing category (for example Reading): make the folder under Logs, make *Category Index* inside it, then create its table with Status options Queued, Unprocessed, Processed, Moved. Copy the columns of the closest category above.

Table create commands (run with `--document INDEX_ROOT_ID`; every Status is `select:Queued,Unprocessed,Processed,Moved`):

- Reading: `collections create --name Reading --title Title --Doc url --Author text --Logged date --Status select:...`
- Reading List: same as Reading, plus `--MovedTo text`
- Any other new category: `--title Item --Doc url --Logged date --Category text --Status select:...`. A to-do style category also gets `--MovedTo text`.

Bookmark sections. Reuse one before you add a new one (new ones need `--allow-new-options`):

- **Dev & Tools** — software, GitHub repos, dev tools, CLI apps, APIs, hackable hardware
- **AI & Machine Learning** — models, papers, prompts, AI demos, frameworks
- **Design & Creative** — type, UI/UX, photography, visual art, inspiration
- **Articles & Longform** — essays, journalism, blog posts
- **Media & Entertainment** — video channels, podcasts, interactive web
- **Music & Audio** — music sites, playlists, listening tools
- **Learning & Education** — courses, lectures, tutorials
- **Local & Events** — Houston events, travel booking tools
- **Reference & Docs** — cheat sheets, specs, guides, databases
- **Gaming & Esports** — games and game tools
- **Shopping & Gifts** — shops and gift sites (not single products)

## 8. Accuracy

- Check names and links with a web search. Use IMDb for movies and shows (TMDb if IMDb has none), the official site for products and places, and Goodreads or the publisher for books.
- Use the correct name. If it differs from what the user wrote, add `- **As Entered**: original text` and tell the user.
- Keep the user's own notes word for word. Fix facts in the other lines, not in their notes.
- Always keep the source URL. Remove tracking parts such as utm_ parameters.
- Do not write claims you have not checked. If a note says a profile or file exists, check that it does.
- If there is more than one possible match (remakes, product models), ask.
- For a bookmark, fetch the page to get its real title, description, domain, and topic.
- To find an IMDb ID, the Wikipedia API works: `https://en.wikipedia.org/w/api.php?action=query&prop=extlinks&titles=TITLE&elquery=imdb.com&format=json`

## 9. Reminders inbox

- Default list: **Quick Log Queue** in Apple Reminders. Use **Minis Inbox** or another list only if the user names it. Find the list by name; if no list matches exactly, ask.
- For each open reminder, read the title, notes, tags, and URL. Keep the notes word for word (Notes or User Notes line). Put #tags in the Tags or Category line, and in the Category column if the table has one.
- If a reminder has a URL (in its URL field, title, or notes), always put it in the Artifact line. Never drop the source URL.
- Route each item with section 3. Watched a movie: find its IMDb link. Wants to watch: notes go in Reason / Source.
- Mark a reminder complete only after its doc and row are written, so a wrongly placed item can still be found. Reminders tags cannot be set; if the user asks to tag items as processed, mark them complete and say so. Do not delete reminders unless asked in the current request.
- Leave items you cannot place, and ask about them.
- Craft task inbox: if the user asks for it, use `tasks list --scope inbox`. Treat each open task like a reminder, then close it with `tasks update --task TASK_ID --state done`.
- Finish with a summary: what went where, notes and tags kept, what was completed, and what was left and why.

## 10. Craft tool tips

- Write real line breaks in markdown, not the two characters backslash-n.
- Put many commands in one call, split by semicolons, when you already know the IDs.
- For `--items`, pass the JSON with no quotes around it. Single quotes around the JSON fail.
- Inside the JSON, write apostrophes as ’ (curly), not ' (straight).
- In doc markdown sent inside double quotes, escape backticks with a backslash.
- Do not set task dates on Status checkboxes. Log items must stay out of the Today list.

## 11. Open questions for the user

- Old movie notes said full profiles exist at AI Tasks/Movies/…. They do not exist in Craft. Ask before you build them.
- TV shows may get their own category later.
- Bookmark sections may be cut down to fewer, broader ones.
