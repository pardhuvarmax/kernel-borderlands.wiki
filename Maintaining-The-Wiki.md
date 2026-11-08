# Maintaining the Wiki

A GitHub Wiki is a separate git repository: `https://github.com/pardhuvarmax/kernel-borderlands.wiki.git`. Each `.md` file is a page (filename minus `.md`, dashes shown as spaces).

## Editing

```bash
git clone https://github.com/pardhuvarmax/kernel-borderlands.wiki.git
cd kernel-borderlands.wiki
# edit pages, then
git add -A && git commit -m "wiki: <what changed>" && git push
```
The default branch is `master`. The first push needs the repository's Wiki enabled with at least one page.

## Conventions

| Item | Rule |
|---|---|
| File names | `Title-Case-With-Dashes.md`; subsystem pages keep their lowercase names (`kb-core.md`, `kbctl-Reference.md`) |
| Links | standard Markdown `[Text](Page-Name)` and `[Text](Page-Name#anchor)` (anchors are lowercase, punctuation removed, spaces → `-`) |
| Special files | `Home.md` (landing), `_Sidebar.md` (navigation; **must be named exactly this**, an earlier `_Sidebar.md.md` was never rendered), `_Footer.md` |
| Diagrams | Mermaid code blocks render natively; keep ASCII diagrams inside fenced blocks |
| Format | plain Markdown, not exported HTML (older pages were HTML dumps) |
| Tone | state what is built, what is measured, and what is not; link to `docs/` for depth |
| Scope | summarise and navigate; do not fork the specification. If you find the wiki and `docs/` disagree, `docs/` wins: fix the wiki, and fix `docs/` if it is wrong |

## What to update when code changes

| Change in the repository | Update these pages |
|---|---|
| Wire structs, `msg_type`, `KB_WIRE_VERSION` | [Wire Protocol](Wire-Protocol), [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) |
| Feature schema | [Feature Schema](Feature-Schema), [Learned Policies](Learned-Policies) |
| Rules, evidence flags, state machine | [Behavior Engine](Behavior-Engine), [Zone Model and Scoring](Zone-Model-And-Scoring) |
| Hooks or LSM behaviour | [Kernel Hook Points](Kernel-Hook-Points), [Containment Model](Containment-Model) |
| gRPC/HTTP API, auth | [API Reference](API-Reference), [Event Contract](Event-Contract) |
| `kbd` flags, env vars, config files | [Configuration Reference](Configuration-Reference) |
| `kbctl` commands | [kbctl Reference](kbctl-Reference) |
| Packaging, units, install steps | [Installation and Packaging](Installation-And-Packaging), [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) |
| New results, corpora, baselines | [Evaluation Results](Evaluation-Results), [Attack Lab](Attack-Lab) |
| Team, ownership | [Team](Team) |
| Releases | [Release History](Release-History), [Home](Home) status banner |
| `kb-checker` status decision | [kb-checker](kb-checker), [Operations Runbook](Operations-Runbook), [Home](Home) |

## Checklist before pushing

1. The banner on [Home](Home) names the repository commit/date you synced against.
2. Numbers (rule count, RPC count, schema version, wire sizes) match the code: grep, do not recall.
3. No broken internal links (every `(Page-Name)` has a file).
4. No secrets, hostnames of real lab machines, or personal data. The team page deliberately carries names and public GitHub handles only.
5. Claims about `kb-checker` still say "held down" unless that decision changed.

## Sync history

| Date | Synced to | Notes |
|---|---|---|
| 2026-11-08 | repository `a99fcb6` | full rewrite: restructured into 8 sections, replaced HTML-dump pages with Markdown, corrected the event contract, zone model, licence, kb-tui language and operator-interface descriptions, added operations, security, research and reference chapters |
