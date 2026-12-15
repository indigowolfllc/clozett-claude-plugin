# CloZett for Claude

Too many bookmarks to find what you need? Want to use an earlier AI answer again? Keep selected links, answers, summaries, notes and prompts in shelves and drawers with CloZett. Search them later and reuse saved information with compatible connected AI assistants.

## Use it

Install the plugin, connect the **CloZett** connector and sign in with your CloZett account (OAuth). Then just ask:

- "Save the key points of this answer so I can use them later."
- "Find the Kyoto hotel link I saved earlier."
- "I want to use the hotel notes I saved after researching with another AI."
- "Move my travel links into a new Trips drawer."
- "Save this non-secret product model number in my Appliances drawer."
- "Retrieve my saved template and use it in this draft."

The plugin adds three skills that teach Claude how to use CloZett well:

- **clozett-save** – picks the right drawer, confirms the destination with you and saves links, text, prompts or conversation summaries.
- **clozett-find** – searches your saved items and opens the one you want.
- **clozett-organize** – renames, edits and moves items and creates shelves and drawers when you ask.

## Data

The plugin itself contains only instructions and a connector reference; it runs no code on your machine. When you ask Claude to save or find something, Claude sends that request (titles, links, text you chose to save, search words) to your own CloZett account through the CloZett connector at `https://clozett.app/api/mcp`, after you sign in. Locked drawer contents are never returned to Claude. Do not put passwords, PINs, API keys or other secrets into requests to the connector. Search covers the saved library, not the public web; it does not provide an exact date-range filter. Sharing, publishing, selling and deleting are done by you on the CloZett website.

- Website: https://clozett.app
- User guide: https://clozett.app/usermanual
- API reference: https://clozett.app/mcp-api.html
- Privacy: https://clozett.app/privacy
