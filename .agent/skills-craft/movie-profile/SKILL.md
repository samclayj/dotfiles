---
name: "movie-profile"
description: "Builds a movie profile in Craft with metadata, a 100-word full-spoiler plot summary, the poster, and curated screen grabs. Use when the user asks for a movie breakdown, summary, or visual profile, or asks to update a profile's stills."
---

# Movie Profile Generator

Follow this repeatable workflow to research a film, verify all web and image URLs, and save a formatted profile as a Craft document. Craft stores its own copy of each image, so the profile keeps working even if a source link breaks later. Never write local files or download images to the workspace.

## Craft Storage

Use the Craft MCP tools (`craft_read` for reading, `craft_write` for changes). If they are not available, stop and tell the user that Craft must be connected.

- Folder: `AI Tasks / Movie Profiles`. Find `AI Tasks` with `folders list --filter "^AI Tasks$"`, then its `Movie Profiles` subfolder. Create either one if missing with `folders create --name <name> [--parent <folderId>]`, and tell the user.
- One document per film, titled `<Title> (<Year>)`.
- Before creating, run `search "<Title>" --limit 5`. If a profile for the same film exists, update it instead of creating a duplicate.

## Document Template

The title is set by `documents create`, so the body starts with the metadata.

```markdown
**Movie Title:** <title>
**Movie Director:** <director>
**Year Produced:** <year>
**Genre(s):** <genre 1>, <genre 2>
**Cover Image:** [Poster source](<verified URL to cover image>)
**Screen Grabs:** [<Source Name>](<verified URL to a page of curated screen grabs>)
**Stills Type:** <Screen grabs | Press stills (no screen-grab page yet)>

## Summary

<100-word summary of the film that explains the complete plot and story progression, including the ending and all major spoilers>.

---

## Cover Image

![<Movie Title> (<Year>) Official Poster](<COVER_IMAGE_URL>)

---

## Curated Screen Grabs

Curated screen grabs from [<Source Name>](<Screen Grabs URL>):

![<Scene/Character Description> - Screen Grab 1](<SCREENGRAB_1_URL>)

![<Scene/Character Description> - Screen Grab 2](<SCREENGRAB_2_URL>)
```

## Step-by-Step Procedure

### 1. Research Film Metadata & Full Plot (With Spoilers)
- Search authoritative sources (Wikipedia, distributor pages like A24, IMDb, TMDb, and film reviews) to confirm:
  - **Movie Title**, **Director**, **Year Produced**, and **Genre(s)**.
  - **Complete Plot Progression**: include the setup, rising conflict, climax, and exact ending (do not avoid spoilers).
- If more than one film matches the title (remakes, same-titled films), ask the user which one.

### 2. Write & Verify the 100-Word Spoiler Summary
- Draft a single-paragraph summary explaining the plot from beginning to end, including all major twists and the resolution.
- Target **100 words**. Count the words with code (`len(summary.split())`) and adjust.
- Write the summary in your own words. Do not copy sentences from Wikipedia or reviews.

### 3. Locate & Verify Working Links
- Find a direct image URL for the official theatrical poster (e.g., Wikipedia/Wikimedia, distributor CDN assets, or TMDb).
- Find a curated screen grabs / cinematography stills page (e.g., Film-Grab, distributor press pages, or cinematographer portfolios) and extract direct URLs for 5–7 representative screen grabs.
- Prefer real frames (Film-Grab, cinematographer portfolios) over press stills. If no screen-grab page exists yet (common for recent films before home release), use official press stills, set `**Stills Type:** Press stills (no screen-grab page yet)`, write the section intro as "Curated press stills from ...", and tell the user in chat that they can ask to "update <Title> stills" later. Label any behind-the-scenes photo as such.
- **Verify every link** with the web fetch tool before including it. A page link must load the expected page. An image link must point directly at an image file, not at an HTML page that contains it. Drop any link that fails, and say so in chat.

### 4. Create the Craft Document
1. `documents create --title "<Title> (<Year>)" --folder <movieProfilesFolderId>`. Keep the returned `rootBlockId`.
2. Add the body with `blocks add --id <rootBlockId> --markdown "..."`, following the template. Use real newline characters, not the two characters `\n`. Put each image on its own paragraph (blank line before and after).
3. Set the poster or the best screen grab as the page cover: `blocks update --id <rootBlockId> --cover-url "<url>" --cover-attribution "<source>"`.

### 5. Verify the Images
- Run `blocks get <rootBlockId> --format json`. Each image must have `"type":"image"` and `"uploaded":true`. Craft then serves its own copy from an `r.craft.do` URL.
- If an image saved as a text block instead, delete that block and add it again with correct `![alt](url)` syntax, or replace it with another verified image.
- If Craft cannot upload an image (for example, the host blocks it), keep the source link in the header fields and tell the user which image is missing.

### 6. Finish in Chat
- Give the film title, year, director, and the link to the Craft document from the write result. Do not repeat the full summary in chat.

## Updating Stills on an Existing Profile

Use when the user asks to "update <Title> stills", or when a requested profile already exists with `**Stills Type:** Press stills`.

1. **Find the profile**: `search "<Title>" --limit 5`, then `blocks get <rootBlockId> --format json`. If more than one profile matches, ask which one.
2. **Check the current state**: read the `Stills Type` line. If it already says `Screen grabs` and the user did not ask for new images, say so and stop.
3. **Look for real frames**: search Film-Grab (`film-grab.com`), cinematographer portfolios, and similar sources. Pick 5–7 frames that cover the film's range (characters, key locations, the look of the climax) and verify each URL as in Step 3. If no real-frame page exists yet, change nothing and tell the user.
4. **Replace the stills**, keeping everything else (metadata, summary, poster) unchanged:
   - Delete each image block in the `## Curated Screen Grabs` section: `blocks delete --id <imageBlockId>`.
   - Update the section intro block to `Curated screen grabs from [<Source Name>](<URL>):`.
   - Add the new images after the intro block: `blocks add --siblingId <introBlockId> --position after --markdown "..."`, each image on its own paragraph.
   - Update the header block so `**Screen Grabs:**` links to the new source and `**Stills Type:** Screen grabs`. Rewrite the whole header block with `blocks update --id <headerBlockId> --markdown "..."`, keeping the other lines exactly.
   - If the page cover is a press still, set the best new frame as the cover with `blocks update --id <rootBlockId> --cover-url "<url>" --cover-attribution "<source>"`.
5. **Verify** as in Step 5: every new image has `"type":"image"` and `"uploaded":true`.
6. **Finish in chat**: say how many stills were replaced, the new source, and give the document link.