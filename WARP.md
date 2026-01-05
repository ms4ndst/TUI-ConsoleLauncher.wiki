# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## What this repo is
This is the GitHub Wiki repository for `ms4ndst/TUI-ConsoleLauncher` (remote: `https://github.com/ms4ndst/TUI-ConsoleLauncher.wiki.git`).
It contains documentation pages as top-level Markdown files (e.g. `Home.md`, `Apps.md`). There is no application source code here.

If a task needs the actual launcher code (build/test/lint, implementation details), it likely belongs in the main repo `TUI-ConsoleLauncher`, not this `.wiki` repo.

## Common commands (docs repo)
There are no repo-defined build/lint/test commands here.

Typical workflow is “edit Markdown → commit → push”:

- Check status / changes
  - `git status -sb`
  - `git --no-pager diff`
  - `git --no-pager diff --name-only`

- Commit and publish wiki updates
  - `git add -A`
  - `git commit -m "docs: <short summary>"`
  - `git push`

- Sync with remote
  - `git pull --ff-only`

## Content architecture (big picture)
### Page model
- Each top-level `*.md` file corresponds to a Wiki page with the same name.
- `Home.md` is the primary entry point and index; it categorizes links into:
  - Features
  - Customization
  - How-To
  - FAQ
- `_Footer.md` is a global footer snippet shown across wiki pages.

### Topic structure
Most pages document T-UI features and the end-user command surface.
A few “hub” pages provide structure across multiple topics:

- Customization and configuration
  - `Customize-T_UI.md`: overview of config files and how to edit via `config -set` / `config -open`.
  - `T_UI-Folder.md`: describes the `t-ui` folder on-device and which runtime config files exist (e.g. `apps.xml`, `behavior.xml`, `theme.xml`, etc.).
  - `UI-Format.md`: explains the placeholder-based formatting system (e.g. `%t`, `%n`, `%u`, etc.) used by multiple settings.
  - `Defining-Colors.md`: canonical description of supported color formats.

- Feature pages (examples)
  - `Apps.md`: documents the `apps` command and related options (including app groups).
  - `Root-commands.md`: a collection of root-only Android shell commands intended to be used via T-UI (often as aliases).

### Linking conventions in this repo
- Pages typically link using fully-qualified GitHub URLs to wiki pages (see `Home.md`).
- Some pages link out to the main repository (e.g. bug report formatting section in `TUI-ConsoleLauncher`’s README).
- Inline HTML (notably `<br>`) is used in several pages; preserve it when editing.

## Adding or restructuring wiki content
- New page: add a new top-level `Some-Page.md` and link it from `Home.md` (and anywhere else appropriate).
- When moving/renaming pages, update links in `Home.md` and any other pages that referenced the old URL/name.

## Where to look first (by question type)
- “Where is this setting / what are the available options?” → `Customize-T_UI.md`
- “What files exist in the t-ui folder?” → `T_UI-Folder.md`
- “What does this `%...` placeholder mean?” → `UI-Format.md`
- “How do I specify colors?” → `Defining-Colors.md`
- “How does the `apps` command / app groups work?” → `Apps.md`
- “FAQ / common troubleshooting commands” → `FAQ.md`
