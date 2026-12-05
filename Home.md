# Kuraa

The details behind the [README](https://github.com/theopen-institute/kuraa/blob/main/README.md): how Kuraa is used, run and built.

Kuraa is a git-backed editor for collections of Pandoc Markdown and R Markdown files, and the source
files around them (R, Python, YAML, BibTeX, LaTeX and more), with live co-editing. PDFs in the
workspace are shown as they are.

The files in git are the source of truth. A host process holds the working tree, relays live edits
between clients (Yjs over Hocuspocus), writes them back to the files, commits them with everyone
who edited as a co-author, and merges changes made outside the app into the live session. Every
page of a workspace is told when its files change, whatever it shows, through a change feed beside
the rooms ([0204](https://github.com/theopen-institute/kuraa/blob/main/docs/decisions/0204-a-change-feed-for-every-page.md)). A workspace stays an
ordinary git repository that works with git, RStudio or any text editor. Departures from the
design doc are recorded in the [decision records](https://github.com/theopen-institute/kuraa/tree/main/docs/decisions/).

## Using it

- [Using Kuraa](Using-Kuraa): the editor, the sidebar, views, importing, settings
- [Rendering](Rendering): HTML, Word, PDF and EPUB
- [Running R chunks](Running-R-code)
- [Working together](Working-together): on several devices, owners, admins, permissions and spaces
- [A personal backup](Personal-backup) on GitHub, GitLab or any git server
- [The desktop app](Desktop-app)
- [Known limits](Known-limits)

## Running it

- [Running a host](Running-a-host): `pnpm host` and its options
- [Many workspaces: a hub](Workspaces-and-hubs)
- [Servers](Servers): one that updates itself, and one in your workspaces; looking after one is
  [Running a server](https://github.com/theopen-institute/kuraa/blob/main/docs/running-a-server.md)

## Building it

- [Developing Kuraa](Development): requirements, `pnpm dev`, checks and tests, the packages
- [Releasing](Releasing)

These pages live in the repository, in `docs/wiki/`, and are changed there with the code they
describe; `node scripts/publish-wiki.mjs` copies them to the GitHub wiki.
