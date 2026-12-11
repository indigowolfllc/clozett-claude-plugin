---
name: clozett-save
description: Save something to the user's CloZett. Use when the user says "save this", "keep this for later", "put this in my drawer", "remember this link", or wants to keep a URL, a video, an answer from this conversation, a prompt, notes or a conversation summary somewhere they can find it again.
---

# Save to CloZett

CloZett keeps the user's information in **shelves** (big topics) and **drawers** (smaller groups inside a shelf).

1. **Work out what to save.** Decide the `kind`:
   - `url` for a web page or video link (put it in `url`)
   - `text` for notes, an answer from this conversation, or an exact non-secret string (put it in `text`; preserve characters and casing)
   - `prompt` for a reusable prompt (put it in `text`)
   - `conversation` for a summary of this conversation (put the summary in `summary`, and set `source_ai` to the name of the assistant, for example `Claude`)
   Write a short, specific `title` the user would recognise later. Use the content fields below; do not add unused fields.
2. **Find the destination drawer.** If the user named one, call `search_shelves_drawers` with that name. Otherwise search with a word from the topic and propose the best match.
   - If nothing fits, offer a new drawer. Create a shelf with `create_shelf` or a drawer with `create_drawer` only after the user agrees.
3. **Confirm before writing.** Tell the user the destination (shelf / drawer), the title and what content will be stored, in one or two lines. When the user has already said exactly where and what, that counts as the confirmation.
4. **Save.** After the user agrees, call `save_item` with only the fields appropriate to the kind:
   - URL: `kind`, `drawer_id`, `title`, `url` only.
   - Text or prompt: `kind`, `drawer_id`, `title`, `text`.
   - Conversation summary: `kind`, `drawer_id`, `title`, `summary`, `source_ai`.
   - Do not pass `confirmed` for URL saves or add unused fields. Do not save full transcripts.
5. **Reply briefly** with where it went only after a successful response. If the tool reports an error, say that the item was not saved. Offer `open_clozett_page` with `page: "closet"` and the `drawer_id` if the user wants to see it.

Never put passwords, PINs, API keys or other secrets into a saved item, and never ask the user for them. Locked drawers are managed on the CloZett website, not through Claude.
