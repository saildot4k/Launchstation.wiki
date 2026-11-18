<!-- LAUNCHSTATION-WIKI-SYNC source=docs/wiki/Home.md sha256=8ae1c04a61685541f8ffb2fd7a6974f99a8ad11d03d0ed5bde022b90abcc02bd -->

# LAUNCHSTATION wiki home

[Browsable GitHub Pages guide index](https://nathanneurotic.github.io/Launchstation/wiki.html) · [Current releases](https://github.com/NathanNeurotic/Launchstation/releases/tag/latest) · [Repository](https://github.com/NathanNeurotic/Launchstation)

This is the maintained Markdown guide collection stored in the repository. An automated sync publishes these guides and the authored website reference pages to the standalone GitHub Wiki when the Wiki repository is initialized and the publish workflow succeeds. GitHub Pages continues to build from `docs-site/content/` independently.

## Read by task

1. [Current interface and features](Current-Features) — four-tab dashboard, Home/Applications, Files, Tools, device discovery and core handoffs.
2. [Releases, updates and rollback](Releases-and-Recovery) — standard vs DS34, package sidecars, staging files and preserved baseline.
3. [Themes and wallpaper example](Theme-and-Wallpaper-Guide) — 4:3 dimensions, PNG sample, safe-area tips and import instructions.
4. [Third-party credits, origin and licenses](Third-Party-Credits) — all referenced upstream projects, bundled code and external integration roles.
5. [USB stability audit](https://github.com/saildot4k/Launchstation/blob/a3ceaea9f4ac57c3e400560bbc4b2184ab5eac2c/USB-STABILITY-AUDIT-2026-10-08.md) — known risk areas and preserved hardware-tested baseline.

## Source-of-truth policy

- Website text: `docs-site/content/*.html`, `docs-site/manifest.json`.
- Wiki-style explanations: `docs/wiki/*.md`.
- Package and feature behavior: actual `src/`, `include/`, `iop/` and verified Git history.
- Generated `gh-pages` output: **do not edit manually**.
- Hardware reports: identify exact build commit, console model, media transport and whether a behavior was hardware-tested. Passing CI alone does not prove compatibility.

- [Building with TechWritesCode's PS2BUILD SDK](Building-and-Validation) - supported local/CI toolchain and validation boundaries.
