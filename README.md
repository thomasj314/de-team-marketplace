# Data Engineering Team — Plugin Marketplace

This repository is a **Claude Cowork / Code plugin marketplace** that hosts the
`data-engineering-team` plugin. Connecting Cowork to this repo means updates
sync automatically — edit a skill, push, and pull the update in Cowork. No more
manual `.plugin` uploads.

## Repository layout

```
.claude-plugin/
  marketplace.json              # marketplace catalog (lists the plugin)
plugins/
  data-engineering-team/        # the plugin itself
    .claude-plugin/plugin.json  # plugin manifest
    skills/                     # 12 skills (11 roles + de-foundation)
    README.md
    CONNECTORS.md
```

## One-time setup (connect Cowork to this repo)

1. Push this repository to GitHub (see "First push" below).
2. In Cowork: open **Customize → Plugins**.
3. Select **Add marketplace** and enter the repo as `owner/repo`
   (e.g., `your-org/de-team-marketplace`) or the full GitHub URL.
4. The `data-engineering-team` plugin appears in the list. Install it.

For organization-wide distribution: **Organization settings → Plugins →
Add plugin → GitHub**, then enter `owner/repo`. An initial sync runs
automatically and the whole team shares the same version.

## Updating later (the automatic part)

1. Edit any skill under `plugins/data-engineering-team/skills/`.
2. Bump the relevant `version` (in the skill frontmatter and/or `plugin.json`).
3. Commit and push to GitHub.
4. In Cowork's Plugins page, click **Update** on this marketplace to pull the
   latest. (Org-managed installs refresh on each member's next session.)

## First push (example)

```bash
cd de-team-marketplace
git init
git add .
git commit -m "Initial: data-engineering-team plugin marketplace"
git branch -M main
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

## What's in the plugin

11 data engineering roles organized into four axes (Guide / Build / Run /
Govern), plus a shared `de-foundation` skill defining seven Golden Rules
(Idempotent, Incremental, Data Quality, SCD Type 2, Cumulative Aggregation,
Compaction, Medallion Architecture) and an always-on Education Mode. See
`plugins/data-engineering-team/README.md` for the full role list.
