---
codex: 1
project: Mods.RogueTrader.Shared
code: RTS
layer: stories
status: living
updated: 2026-10-26
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Mods.RogueTrader.Shared — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| RTS-T1 | 2026-10-26 | docs | closed | Start the permanent ticket log in the ticket database | — |
| RTS-T2 | 2026-10-26 | feature | closed | Create RogueTrader.Shared: source-shared build setup and helpers for Rogue Trader mods (Brevity, Overwatch, future ones) | 311f523 |
| RTS-T3 | 2026-10-26 | fix | closed | Release zips drop empty folders an Owlcat mod needs (Bundles), and mods built from a worktree can't find RogueTrader.Shared | bf259fb |
| RTS-T4 | 2026-10-26 | fix | closed | Guard Owlcat-format mods against the two startup traps (missing Bundles folder, missing bundle sections in OwlcatModificationSettings.json): README note plus a build check | 0bdd788 |
| RTS-T5 | 2026-10-26 | fix | closed | Guard against a third Owlcat-mod trap: component patches are read strictly, so a numeric enum like "m_Flags": 0 stops the game on save load | a2be2d7 |
| RTS-T6 | 2026-11-01 | chore | closed | Rename repo to Mods.RogueTrader.Shared for mod organization (GitHub + folder + refs) | ebe636c806791171800170c0a713beb08f16a358 |
| RTS-T7 | 2026-11-02 | docs | closed | Adopt MindAttic.Agency docs-site pipeline, publish README to GitHub Pages (HOUSE-LAW-14) | — |
| RTS-T8 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| RTS-T9 | 2026-11-04 | fix | closed | Owlcat-format mods: guarantee a non-empty Bundles folder centrally so Vortex can't drop it (regression class behind RTO-T104) | 227f58d |
| RTS-T10 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and docs/USER_STORIES.md regen left uncommitted by the session crash | — |
| RTS-T11 | 2026-11-10 | chore | closed | Crash recovery / fleet sync: commit the regenerated docs/USER_STORIES.md left uncommitted after other tickets closed elsewhere | — |
| RTS-T12 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| RTS-T13 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| RTS-T14 | 2026-11-18 | chore | closed | Add logs | — |
| RTS-T15 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: open-ended bughunt loop; library is functionally done |
| RTS-T16 | 2026-11-27 | feature | closed | Both consumer mods verified on main, README current, v1.0.0 tagged | children done |
| RTS-T17 | 2026-11-27 | feature | closed | Overwatch and Brevity build clean against Shared main, then v1.0.0 is tagged | children done |
| RTS-T18 | 2026-11-27 | feature | closed | The overview and AGENTS.md name and link the renamed Mods.RogueTrader.* repos | children done |
| RTS-T19 | 2026-11-27 | chore | closed | Build Mods.RogueTrader.Overwatch src/RogueTrader.Overwatch and Mods.RogueTrader.Brevity src/BrevityMod and tools/DialogueExport (-c Release) against Shared main, fix any break here, then tag and push v1.0.0 | v1.0.0 at 3327d07; consumers built clean -c Release (Overwatch, BrevityMod, DialogueExport) |
| RTS-T20 | 2026-11-27 | docs | closed | Update docs/overview.md and AGENTS.md links and names from RogueTrader.Brevity/RogueTrader.Overwatch to the renamed Mods.RogueTrader.* GitHub repos and checkout folders | 3327d07 |
| RTS-T21 | 2026-11-27 | feature | wont-do | MS-81 check #2 (exists) fails: v1.0.0 tag on mindattic/Mods.RogueTrader.Shared | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| RTS-T22 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | 421718f |
| RTS-T23 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| RTS-T24 | 2026-11-30 | feature | closed | Game paths, references, packaging, Owlcat-mod build checks and shared runtime and tool helpers | built: MAT-T360 consolidation; *.props, *.targets, src/ |
| RTS-T25 | 2026-11-30 | feature | closed | One props import gives a mod its game references, install and dist zip, empty folders kept | built: MAT-T360 consolidation; RogueTrader.Game.props, RogueTrader.Package.targets |
| RTS-T26 | 2026-11-30 | feature | closed | The build fails on a missing Bundles folder, missing bundle sections, or numeric enums in patches | built: MAT-T360 consolidation; RogueTrader.OwlcatMod.targets |
| RTS-T27 | 2026-11-30 | feature | closed | ModLog, Sprites.FromPng, LocalizationOverlay and BlueprintArchive compiled into each consumer | built: MAT-T360 consolidation; src/Runtime, src/Tools |
| RTS-T28 | 2026-11-30 | feature | closed | A command-line tool imports RogueTrader.Tools.props and gets the game paths and the shared tool sources (BlueprintArchive) | built: 311f523 (RogueTrader.Tools.props); ledger 60c72b7 |
| RTS-T29 | 2026-11-30 | feature | closed | Shared 1.0.0 works as one: the v1.0.0 tag (F2.1) is cut on a main that already carries the renamed-repo docs (F2.2, so RTS-T19 requires RTS-T20); prove it by checking the tag's tree holds the corrected overview and AGENTS.md and is the commit both consumers built clean against, and that RELEASE.md's MS-81 checks all pass | ba39222; tag v1.0.0 = 3327d07 holds the docs fix |
| RTS-T30 | 2026-11-30 | feature | closed | Membrane of E1: RogueTrader.Mod.props is the one import that joins game references (F1.1), the runtime helpers (F1.3), packaging and the Owlcat-mod checks (F1.2) into a mod's build | built: 311f523 (RogueTrader.Mod.props) |
