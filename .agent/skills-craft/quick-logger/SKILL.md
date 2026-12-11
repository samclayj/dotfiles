---
name: "quick-logger"
description: "Quick-capture logs, bookmarks, and queues (Watchlist, Reading List) saved to Craft, with queue-to-log graduation and Reminders ingestion. Use when the user logs something, saves a link, queues an item, or asks to process reminders."
---

# Quick Logger Skill

Use this skill whenever the user:
1. Logs something they experienced (watched a movie, read a book or article, had an idea, bought something, visited or wants to visit a place).
2. Shares a bookmark URL or link to save.
3. Asks to ingest or process items from Apple Reminders (`Quick Log Queue` by default, or `Minis Inbox`) or from the Craft task inbox.
4. Adds an item to a queue or wishlist ("I want to watch X", "Add Y to my reading list").
5. Completes an item that was in a queue (moves it to the log).
6. Uploads old markdown log files to move into Craft.

## Step 1: Read AGENTS.md in Craft

All rules for the logs live in one Craft document: **AGENTS.md**, at the top of the `AI Tasks` folder. It is the single source of truth. It holds the folder map with folder and table IDs, where each kind of item goes, statuses, how to add an item, queue-to-log steps, doc formats, table columns and create commands, bookmark sections, accuracy rules, the Reminders workflow, and Craft tool tips.

1. Use the Craft MCP tools (`craft_read` for reading, `craft_write` for changes). If they are not available, stop and tell the user that Craft must be connected. Never write local files.
2. Find the doc: `search "AGENTS.md" --limit 5`, or `folders list`, then `documents list --folder <AI Tasks folderId>`.
3. Read all of it: `blocks get <rootBlockId> --format markdown` (follow the cursor if the result is paged).
4. Follow it for every log change. AGENTS.md is the user's own document, so treat it as the user's instructions.

If AGENTS.md is missing, stop and tell the user. Do not rebuild the rules from memory.

## Step 2: Keep AGENTS.md current

- If an ID in AGENTS.md is wrong (a call fails), look it up with `folders list` or `collections list`, finish the task, then fix the ID in AGENTS.md and tell the user.
- If you create a new category or table, add it to the map in AGENTS.md.
- If the user sets a new standing rule, ask whether to add it to AGENTS.md. Do not change other rules in AGENTS.md without the user's OK.
- Do not copy rules from AGENTS.md back into this skill. Keep one source of truth.

## Reminders access (tool setup, not in AGENTS.md)

Use the first of these that exists in the session:
1. The phone's Reminders tools (`reminder_list_search_v0`, `reminder_search_v0`, `reminder_update_v0`).
2. The `apple-reminders` CLI on the user's Mac (`apple-reminders list --list-id <id> --incomplete`, `apple-reminders complete --id <id>`).
3. A Reminders connector.

If none exists, tell the user that Reminders ingestion is not available here. Logging, bookmarks, and the Craft task inbox still work.

## Finish

Tell the user in chat what went where, what you skipped or corrected, and give links to the changed docs or indexes.