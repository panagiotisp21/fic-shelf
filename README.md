# Fic Shelf

A bookshelf-style website for keeping and reading AI-generated fan fiction.

- Each story is a spine on the shelf. Its colour comes from the fandom, and longer stories get thicker spines.
- The catalogue can be searched and filtered by fandom, rating, status and favourites, and sorted by date, title or length.
- The reader view has chapter navigation, adjustable text size, a progress bar and remembered reading position.
- Story fields: title, fandom, characters or pairing, rating, status, tags, summary, the AI used, and the prompt.
- Stories can be pasted in or imported from `.txt` or `.md` files.
- **Import AI chats**: load a ChatGPT or Claude data export (the `.zip`, or the `conversations.json` inside it), pick the chats that hold stories, and each one becomes a story. Its first message becomes the prompt, and the AI's replies become the text, either all of them as parts or only the longest or last one. Chat filler such as "Sure! Here's your story:" and "Let me know if…" is removed, and chats already on the shelf are marked.

## Formatting story text

| Write | Result |
| --- | --- |
| `# Chapter One` | Chapter heading (lines starting with "Chapter", "Part", "Prologue" or "Epilogue" also count) |
| `***` or `---` | Scene break |
| `*italics*` / `_italics_` | *italics* |
| `**bold**` | **bold** |

## Storage

The whole site is one file, `index.html`, with no build step.

- **As a Claude artifact**, stories are saved in the artifact's database, so they are there on every device.
- **Anywhere else** (opened locally or on GitHub Pages, for example), it falls back to the browser's `localStorage`. Stories then stay only in that browser.

## Running it

Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).
