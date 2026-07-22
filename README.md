# Bookmark App

A single-page bookmark manager. Add, edit, and delete bookmarks, organized by category and optional subcategory. Everything is stored in the browser's `localStorage` — no backend required.

## Setup

No build step or dependencies needed — it's a single static HTML file.

1. Clone the repo:
   ```bash
   git clone https://github.com/graciasibony-dotcom/bookmark-app.git
   cd bookmark-app
   ```
2. Open `index.html` directly in a browser:
   ```bash
   open index.html
   ```

Alternatively, serve it with any static file server, e.g.:
```bash
npx serve .
```

## Features

- Add a bookmark with a title, URL, category (Work, Personal, Learning, Entertainment, Other — with a free-text option under "Other"), and an optional subcategory to group related bookmarks under a shared topic.
- Bookmarks are grouped by category (in a fixed order) and, within each category, by subcategory when set.
- Edit or delete any bookmark in place.
- Data persists across page reloads via `localStorage`.
