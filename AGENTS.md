# AGENTS.md

Technical notes for agents working on this Obsidian vault, which is published as
a static site with Quartz 5. Human-facing orientation lives in `README.md`.

The design (Quartz install, theme, scripts, workflow) was copied from
`~/Obsidian/fsu-interactive-media-fa26`. The content was converted from the
Quarto project `/Volumes/Projects/Quarto/fsu-interactive-media-wi26`. Sections
below that describe the template carry over from fa26 and were not all re-tested.

## Layout

```text
./              Obsidian vault root (this is what Obsidian actually opens)
  content/      what Quartz builds from. Notes and their assets go here
  .quartz/      the Quartz 5 install, hidden from Obsidian
  public/       build output, gitignored, safe to delete
```

| Page               | What it is                                       |
| ------------------ | ------------------------------------------------ |
| `index.md`         | the whole syllabus                               |
| `agendas/*.md`     | agenda pages, one per topic, added as they go up |
| `assignments/*.md` | assignment pages                                 |
| `video-library.md` | the YouTube videos from `index.md`, by topic     |

`index.md` is the whole syllabus on one page. Weeks are `###` headings under
`## Schedule`, section dates and topics are `####`. The pages converted from
Winter 2026 are in `old-class-pages/` and `yt-library.md` at the vault root, not
published.

Agendas are named by week and unit, three units a week: `w1a-intro.md`, titled
"W1a Introduction", then `w1b-`, `w1c-`, `w2a-` and so on. When renaming a
published one, add its old path to `aliases` so the old address redirects, and
retitle both the page and the document inside it on Blackboard before pushing.
`script/blackboard` matches by title, so otherwise it creates a duplicate.

`video-library.md` is a hand-kept copy: when a video on `index.md` is added,
removed or moved, change it there too. It is on the site only, not on Blackboard.

Quarto margin columns became inline images, `[!note] Aside` callouts or
footnotes. The Discord widget and invite from Winter 2026 were left out on
purpose: the instructor will supply a new server. Response posts are still
described as due on Discord.

The index cover is an inline script copied from fa26. It redraws
`img/serial-experiments-lain-terminal.png` as text with
`content/lib/chafa-wasm/`, in a random style per load (`?style=<n>` forces one).
If the render fails the plain PNG stays, which is what `script/pdf` prints,
because it loads the page over `file://`.

## Session dates

Tue 22 Dec 2026 to Tue 12 Jan 2027, online accelerated, three weeks. Each week
starts on a Tuesday, with sections on Tuesday, Thursday and Saturday. This
avoids Fri 25 Dec and Fri 1 Jan (no class). Dates appear in `index.md` (callout,
Class Format, Deadlines, Schedule) and `assignments/w1-commentary.md`.

## Reading links

Third-party PDFs are gitignored, and Quartz skips gitignored files, so a
relative link to one 404s even on the dev server. Put the file in
`content/pdf/`, link it as `pdf/<file>.pdf`, then run `script/blackboard files`,
which uploads it to the Readings folder and rewrites the link to the
login-gated Blackboard URL.

`comm2003-wi27-readings.zip` in the Readings folder (`_3900391_1`) holds the PDFs
linked from `index.md`, linked from the callout and Reading Assignments. It was
built and uploaded by hand, so it does not follow changes to the readings. Never
put the zip in the repo: `*.zip` is not gitignored.

## Running it

Use the scripts, never `npx quartz`. The repo's own bin is not linked into
`node_modules/.bin`, so npx falls through to an unrelated `quartz` package on
the registry (v0.0.1, a transmission-daemon client).

| Task            | Command                           |
| --------------- | --------------------------------- |
| Serve with HMR  | `./dev.sh` (8080, ws 3003)        |
| Build to public | `./build.sh`                      |
| Override ports  | `PORT=8081 WS_PORT=3004 ./dev.sh` |

Both scripts work from any directory.

`script/lint` runs markdownlint-cli2 (pinned, via npx) on `content/`, `README.md`
and `AGENTS.md`. Rules are in `.markdownlint-cli2.jsonc`. It does not check
frontmatter YAML or wikilinks. CI does not run it.

`script/pdf` prints the built `index` page to `content/pdf/syllabus.pdf`, which
is tracked and linked from the index callout. There is no separate syllabus
page. Embedded videos print as links. CI does not regenerate the PDF, so rerun it and commit the result after
any change to `index.md`. Page 1 is the title, image and course callout; the
`@media print` block in `custom.scss` breaks before `## Overview`, and its
selectors are keyed to `body[data-slug="index"]`.

`.quartz/.node-version` pins `22.23.2`, the same value as every sibling vault,
so all five sites build on one Node. If nodenv here lacks it, `./dev.sh` dies
with `nodenv: version '22.23.2' is not installed` before reaching Quartz; either
`nodenv install 22.23.2` or override per-run with `NODENV_VERSION=<installed>
./dev.sh`. Quartz itself only requires node >= 22.

## Gotchas that cost real time

Check these before diagnosing anything else. Each records the symptom as well
as the cause, because most of them presented as a different problem.

Everything the site serves must live under `content/`. Quartz only globs the
directory passed via `-d`. A file above it is never copied to `public/`, and a
`../` path does not escape: Quartz normalises it away, so `../img/x.jpg` emits
as `src="././img/x.jpg"` and 404s. Subdirectories at any depth are fine, and
the folder name does not matter. `content/img/` is the convention here.

Adding a new asset file needs a server restart. The incremental rebuild picks
up markdown edits but does not copy newly added non-markdown files. The symptom
is an `<img>` that renders while the file itself 404s. Restart `./dev.sh` and
it is copied. Editing markdown afterwards hot reloads normally.

A YAML frontmatter error kills the whole dev server, not just the page. It
prints `Failed to process markdown` and the process exits, so the port goes
dead. Body-text errors do not do this, only frontmatter. Before investigating
hot reload, check the server is still alive:
`lsof -nP -iTCP:8080 -sTCP:LISTEN`. The recurring trigger is an unquoted colon
in a title, which YAML reads as a nested mapping. Quote it:
`title: "History of Interactive Media & Games"`.

The hot-reload client never reconnects. Quartz emits
`new WebSocket("ws://localhost:3003").addEventListener("message", () => location.reload(true))`
with no `onclose` handler. Any tab open across a server restart or crash holds a
dead socket forever, rebuilds correctly server-side, and never refreshes. Always
hard-reload the page after restarting the server.

Deleting a file while the server runs can poison the rebuild. The pending delete
is retried on every subsequent rebuild and fails with
`ENOENT: no such file or directory, unlink '../public/...'`, which blocks all
further rebuilds. Restart to clear it. Relevant when cleaning up scratch files.

Never run `build.sh` while `dev.sh` is running. Both write to `public/` and
`build.sh` cleans it first, which deletes the files the dev server is serving
and poisons its rebuild loop. The symptom is a server that still answers 200
with stale content but silently stops picking up edits. Restart to clear it.

Open Obsidian on the project root, not on `content/`, matching the sibling
vaults. Consequence: in the sidebar `content` is just one folder among others,
and anything created at the top level lands beside it rather than inside it,
where Quartz cannot see it.

## Authoring

Images. Standard markdown works but has no width control. Use the wikilink form
to size, where the number is pixels and height stays auto:

```markdown
![[img/photo.jpg|500]]
![[img/photo.jpg|500x300]]
```

Callouts. All 13 Obsidian types render, plus a 14th `custom` defined by this
theme in `custom.scss`. A blank line ends a callout, there is no closing marker;
use a bare `>` for a blank line inside one. Append `-` to start collapsed, `+`
for expanded but foldable.

```markdown
> [!custom] An explicit title
> Body.
>
> Second paragraph, same box.
```

Always give `[!custom]` a title. With none, Quartz falls back to the capitalised
type name and the header reads "Custom". An empty title and `&nbsp;` both fall
back too; only a literal zero-width space renders blank, which is not worth the
invisible character. To drop the header entirely, hide
`.callout[data-callout="custom"] > .callout-title` in `custom.scss`, accepting
that it removes the icon and titles from every custom callout.

YouTube. An image embed pointed at a watch URL becomes an iframe:

```markdown
![](https://www.youtube.com/watch?v=VIDEO_ID)
```

The iframe is a fixed `width="600px"` with no aspect-ratio rule, so it does not
scale on narrow screens. No responsive CSS exists for it yet in any vault here.

## Configuration

Prefer `.quartz/quartz.config.yaml` over patching vendored Quartz source, since
config survives an upgrade. Sidebar component labels take a `title` option:

```yaml
  - source: "@quartz-community/explorer"
    enabled: true
    options:
      title: Pages
```

Note that the explorer's mobile toggle `aria-label` is hardcoded in the compiled
plugin under `node_modules` and is not reachable from config or from the i18n
strings in `.quartz/quartz/i18n/locales/en-US.ts`.

Everything the YAML cannot express lives in `.quartz/quartz/styles/custom.scss`:
the self-hosted font, a tighter heading scale, wrapped code blocks, a card grid
for folder listings, and the `[!custom]` callout.

Swiss design. IBM Plex Sans is the header and body face and IBM Plex Mono the code face, self-hosted as `quartz/static/fonts/IBMPlexSans.woff2`, `IBMPlexSans-Italic.woff2` and `IBMPlexMono.woff2` (OFL, latin subset, variable weight). The families are set in two places in `quartz.config.yaml`: `theme.typography` and the quartz-fonts plugin options. The palette is stone with one accent, Swiss red `#C8102E`, and text hierarchy comes from opacity, not extra hues. Headings are weight 300 with tight tracking and body text is capped at 60ch. The `@font-face` rules for earlier faces (VG5000, Spline Sans Mono, Paper Mono, Neue Haas Unica) are kept but unreferenced. The styling is the swiss-design skill (`~/.agents/skills/swiss-design`) ported from Tailwind to SCSS in `custom.scss`.

Neue Haas Unica (Adobe Fonts kit `ejl5bmc`) was the header, body and code face,
after e-flux.com, with a white and `#101010` light palette and a type scale at
75% of e-flux's. The family is `neue-haas-unica`, set in `quartz.config.yaml`
with `fontOrigin: local` because it is not a Google font. Its `@font-face` rules
are copied into `custom.scss` from `https://use.typekit.net/ejl5bmc.css`: a CSS
`@import` of the kit fails the build ("@import rules must precede all rules"),
because Quartz concatenates `custom.scss` after other CSS. Re-copy them if the
kit's font list changes, and keep the site's domains on the Adobe Fonts web
project. The fallback stack (Helvetica Neue, Helvetica, Arial) lives in
`custom.scss`, which is
unlayered and so outranks the bare family the quartz-fonts plugin emits. That
plugin also hard-sets `h1..h6` unlayered, from a stylesheet loaded after
`custom.scss`, so the heading override there is prefixed with `body` to win on
specificity rather than source order.

`og-image` is disabled as a consequence: it fetches the `theme.typography`
families from Google Fonts to draw social cards and aborts the build with "No
fonts are loaded" when it cannot find them. Re-enabling it means going back to a
Google-served family.

Link previews (phones, chat apps) therefore use one static picture for every page,
`.quartz/quartz/static/og-image.png`: the Lain cover at 1200x675, replacing the
stock Quartz card. `index.md` sets `socialDescription`, because without it the
preview text is the CSS from the inline style block.

The Departure Mono `@font-face` and its font files are kept but unreferenced, so
switching back is a config change alone. Its paths are relative, not
root-absolute, and must stay that way if it is ever re-enabled.

`baseUrl` is `mroberts1.github.io/fsu-interactive-media-wi27`, including the subpath,
because Pages serves this repo under a path rather than at a domain root.
Dropping the subpath breaks every generated link.

The `@quartz-community/cname` plugin is disabled. It writes `public/CNAME` from
`baseUrl`, and any CNAME file makes Pages try to serve a custom domain, which
fails on a `github.io` subpath. Re-enable it only alongside a real domain.

Local deviations from the stock template, all in `quartz.config.yaml`:
`page-title` and `graph` are disabled, the explorer is titled `Pages`,
`table-of-contents` is capped at `maxDepth: 2` (h1 and h2 only), and
`content-meta` has `showReadingTime: false`. The site title lives in
`configuration.pageTitle`, not in the disabled `page-title` component, and it
still reaches the page through the `og:site_name` meta tag.

## Deployment

The site publishes to GitHub Pages from `main` via `.github/workflows/deploy.yml`:
`npm ci` in `.quartz/`, then the same build command as `build.sh`, then
`upload-pages-artifact` on `public/`. Pushing to `main` is the whole deploy
step; there is nothing to run locally first.

Because a push is a deploy, do not commit or push while iterating. Work
locally against `./dev.sh` and let the user decide when to publish.

Live at https://mroberts1.github.io/fsu-interactive-media-wi27/
Repo: https://github.com/mroberts1/fsu-interactive-media-wi27 (public)

## What is deliberately not published

- `*.pdf` is gitignored, except the two Montfort chapters and our own
  `syllabus.pdf`. Adding an exception means confirming the scan is ours or open
  access.
- Student rosters do not belong on the public site.
- The Zoom link is the bare meeting URL. Do not paste back a link with `?pwd=`.
- `.obsidian/` is gitignored, since plugin `data.json` files can hold credentials.

`.quartz/` is vendored, not a git clone: `jackyzha0/quartz` branch `v5`, commit
`754058ad54665fe80de8bcaaaa1626e1d0fcf118`. To upgrade, clone that repo fresh
and reapply `quartz.config.yaml`, `.node-version`, `quartz/styles/custom.scss`
and `quartz/static/fonts/`.

## Publishing to Blackboard

The Winter 2027 shell is `_112507_1`, an Ultra course (Fall 2026 was Classic).
Ultra always opens on the Course Content list and has no sidebar menu, so the
syllabus is a page at the top of that list (`folder_id` is null), followed by the
"Web syllabus" link. Folder ids for Agendas, Assignments and Readings are in
`blackboard.json`. A new class page has to be added
to the `agendas` list by hand, and a new assignment to `assignments`. With
`"ultra": true` the script wraps each document in a page and reduces the HTML to
the few tags Ultra accepts, since Ultra rejects the whole document with
"Invalid Blackboard Markup" otherwise. It also adds the `data-bbid` wrapper that
Ultra's editor writes. Without it the push succeeds but headings, lists and
tables show as plain text, so check the rendered page, not just the status. How the
script works, and its gotchas, are in the "Publishing to Blackboard" section of
`~/Obsidian/fsu-interactive-media-fa26/AGENTS.md`.

## Plugins installed from git

`quartz-image-zoom` (lightbox on click) is installed from
`github:vazome/quartz-image-zoom`, pinned in `.quartz/quartz.lock.json`.

Install with the bootstrap CLI, not npx:
`node ./quartz/bootstrap-cli.mjs plugin add github:<owner>/<repo>` from
`.quartz/`.

Git plugins install to `.quartz/.quartz/plugins/`, not `.quartz/plugins/`. The
loader joins `process.cwd()` with `.quartz/plugins` and the CLI already runs
from `.quartz/`, so the path doubles up. That directory is gitignored as a
cache, and `bootstrap-cli.mjs build` does not fetch missing plugins, so CI runs
`npm run install-plugins` before building. Dropping that step yields a green
build with the plugin silently missing.

## Keeping this file current

Update this file when a change invalidates something above, or when a new
non-obvious behaviour costs time to diagnose. Record the symptom alongside the
cause.
