---
name: clozett-find
description: Find and bring back something the user saved in CloZett. Use when the user asks "where did I put…", "find the link I saved about…", "find my saved model number", "bring back that conversation/prompt", or refers to their shelves, drawers or saved items.
---

# Find in CloZett

1. **Search.** Call `search_saved_items` with a short `query` taken from the user's words (topic, site name, title words). Narrow with `kind` (`url`, `text`, `prompt`, `conversation`), `source_ai`, or a `drawer_id` when the user mentions one. To find the drawer first, call `search_shelves_drawers`. No date-range filter is available; do not promise exhaustive results for a date range.
2. **Show the matches.** Search results contain short excerpts only. List the best few with title and drawer so the user can choose. If there are many, ask one narrowing question instead of listing everything; use `cursor` to page only when the user wants more.
3. **Open the one they want.** Call `get_item` with its `item_id` to read the full content, then answer from it: summarise it, continue the saved conversation, reuse the saved prompt, or give the link. When reusing a non-secret identifier or template, preserve its exact characters and casing; use it only in the task the user requests.
4. **If nothing is found,** try one or two other wordings (synonyms, the other language the user writes in) before saying so.

Locked items are never returned through Claude. If the user needs one, open it on the website with `open_clozett_page`. Do not try to work around a lock.
