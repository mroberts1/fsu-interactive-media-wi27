## History of Interactive Media & Games

[![Lain at her computer, from Serial Experiments Lain](content/img/serial-experiments-lain-terminal.png)](https://mroberts1.github.io/fsu-interactive-media-wi27/)

Course site for COMM 2003, History of Interactive Media & Games, Fitchburg State
University, Winter 2027 (22 December 2026 to 12 January 2027). An Obsidian vault
published as a static site with Quartz 5.

Live at https://mroberts1.github.io/fsu-interactive-media-wi27/

```text
./           Obsidian vault root, which is what Obsidian opens
  content/   what the site is built from. Notes and their assets go here
  .quartz/   the Quartz 5 install, hidden from Obsidian
  public/    build output, gitignored
```

Notes at the vault root are drafts. Only what is under `content/` is published.

## Working on it

```sh
./dev.sh
```

Then open http://localhost:8080. If the port is taken:
`PORT=8081 WS_PORT=3004 ./dev.sh`.

After changing `content/index.md`, run `script/pdf` to regenerate the printable
syllabus. Pushing to `main` deploys the site.

Run `script/lint` before committing. `script/lint --fix` fixes what it can.

The content comes from the Winter 2026 Quarto site and the design from
`fsu-interactive-media-fa26`. Technical notes are in [AGENTS.md](AGENTS.md).
