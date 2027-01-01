# CMDS Bookshelf

🇬🇧 English | [🇰🇷 한국어](README.ko.md)

> [!IMPORTANT]
> **CMDS Bookshelf is now [CMDS Bases](https://github.com/johnfkoo951/cmds-bases).** The plugin has more than one view now, so it has a wider name. Install CMDS Bases from the [community directory](https://community.obsidian.md/plugins/cmds-bases): it takes over the settings on its first run, and Bases you already made keep working. This repository gets no more updates.

Your Obsidian book notes as a shelf of real spines, each drawn to its actual size in millimetres, in the app and on the web.

![Book notes shown as spines on a shelf in Obsidian](docs/obsidian-shelf.jpg)

## What is in here

| Part | Folder | What it does |
|---|---|---|
| Clipper templates | `templates/` | Obsidian Web Clipper templates that read a Yes24 book page into properties: size, pages, binding, cover and spine photo. A Kyobo template is included for reference |
| Obsidian plugin | `src/` | A **Bookshelf** view for Bases, and a command that publishes the shelf |
| Website | `web/` | The published shelf: filter by topic, keyword, recommender, rating and more, pull a book out, leave a comment |
| Shared code | `core/` | Reading notes, sizes, colours, filters and the spine styles both sides use |
| Database | `supabase/` | One SQL migration: shelves, comments, reports, publishing keys |

## The shelf

- A spine photo is used when the note has one (`spine_url`). Without it the title is lettered on a colour taken from the cover.
- Width, height and thickness come from `bookWidth`, `bookHeight` and `bookThickness` in millimetres. When there is a spine photo, the spine is drawn in the photo's own proportions, because bookstores often round the thickness they list. With neither, thickness is estimated from the page count and marked as a guess.
- Click a book to pull it out: it turns from spine to cover, with its sizes drawn beside it. Drag to turn it.
- Sorting, grouping and filtering are the Base's own. Without a sort, books stand by topic, then author, then height.

## Install the plugin

Open its page in the [community directory](https://community.obsidian.md/plugins/cmds-bookshelf) and press **Add to Obsidian**, or search for "CMDS Bookshelf" in Settings → Community plugins → Browse. By hand: download `main.js`, `manifest.json` and `styles.css` from a release into `.obsidian/plugins/cmds-bookshelf/`, then press the reload button beside **Installed plugins** and turn it on. Until it is on, a Base with this view says `Unknown view type: cmds-bookshelf`. Obsidian 1.11.4 or newer.

## What leaves your vault

Nothing, until you run **Publish this shelf**. Then: title, authors, publisher, size, pages, category, keywords, tags, reading status, rating, the `myComment` property, picture addresses, and the summary lines if you leave that on. The note body, the publisher's description, the table of contents and excerpts are never sent. Notes with `private: true` are skipped. Names of people who recommended books are left out unless you turn them on. The publishing key is kept in Obsidian's secret storage.

## Network use and accounts

- **Pictures.** The shelf view loads covers and spines from the addresses in your notes (`cover_url`, `spine_url`), usually a bookstore such as `image.yes24.com`. The first time it sees a picture it also reads its colour and proportions, and keeps the result in the plugin's own data file.
- **Publishing, optional.** Only the command **Publish this shelf** sends anything, and only to the website in the settings, `https://books.cmdspace.work` unless you change it. Publishing needs a free account there (Google sign-in) and a key you make on its My page. The shelf view itself needs no account. What the website keeps, and for how long, is in its [privacy notice](https://books.cmdspace.work/privacy).
- No telemetry, no ads, no payment. The plugin reads only notes in your vault.

## Develop

```bash
npm install
npm test
npm run build
```

The database part is made to share a Supabase project with other services: its tables sit in their own schema, its functions are all named `bookshelf_*`, and nothing is attached to `auth.users`. The website runs against a local stand-in for Supabase that executes the real migration on an in-process Postgres:

```bash
cd web
npm install
node dev/supabase-local.mjs 54399
```

```bash
cd web
cp .env.example .env.local
npm run build
npm start
node dev/check.cjs
```

For the local stand-in set `NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54399` and `NEXT_PUBLIC_LOGIN=google,email` in `.env.local`.

## Licence

Code: [MIT](LICENSE). Book covers and spine photos belong to their publishers. They appear here only in the screenshots; the plugin and the website load them from the bookstore.

By Yohan Koo (CMDSPACE), https://cmdspace.work
