---
name: clozett-organize
description: Tidy up the user's CloZett. Use when the user wants to rename or edit a saved item, move items to another drawer, set up new shelves or drawers for a topic, or asks how their saved information is organised.
---

# Organise CloZett

1. **Look at what exists.** Call `search_shelves_drawers` (empty `query` lists them) and, for items, `search_saved_items`.
2. **Propose the change in plain words** — for example "Move 3 recipe links from *Inbox* to *Food / Weeknight dinners*" — and wait for the user's go-ahead. Change only what the user asked for.
3. **Apply it.**
   - Rename or edit an item: `update_item` with `item_id` and the new `title`, `text` or `summary`.
   - Move an item: `update_item` with `item_id` and the target `drawer_id`.
   - New shelf: `create_shelf` (only when the user asks for one). New drawer: `create_drawer` with the `shelf_id`.
   For `update_item` only, `confirmed: true` may be included after the user agrees. Do not pass `confirmed` to `create_shelf` or `create_drawer`. Use only `name` for a new shelf, and `shelf_id` plus `name` for a new drawer.
4. **Report** only successful changes in one or two lines; identify failed operations separately. Offer `open_clozett_page` to view the result.

Deleting, sharing, publishing, selling and lock settings are done by the user on the CloZett website. If the user asks for one of these, explain where to do it and open the page with `open_clozett_page`.
