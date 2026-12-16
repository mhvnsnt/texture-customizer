# HANDOFF — texture-customizer

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/texture-customizer` (PUBLIC), default branch `master` (NOT `main`).
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

The texture customizer — a browser PWA for customizing textures. The repo carries no description, so what follows is only what the tree shows: `index.html` + `app.js` + `styles.css` (the app), `manifest.json` + `sw.js` + `icon-192.png` + `icon-512.png` (the PWA shell — installable, works offline), `docs/`, `AGENTS.md`, `WORKING-METHOD.md`. Created 2026-10-05. Public. Default branch is `master`, not `main`.

**Plainly:** the repo does not say in its own words what it customizes textures for (which game, which models). Whoever picks this up should read `docs/` and `app.js` first and write the purpose down here before building more.

## 2. Where we're at

### DONE
- **Anti-clobber laws (2026-10-17, PR #3 merged):** the owner's anti-clobber laws landed after the DXMMII 54k-file wipe.
- **Working method statement (2026-10-27):** `WORKING-METHOD.md` landed.

### IN PROGRESS
- Nothing is actively in progress in this repo that the repo itself records. Last push was the 2026-10-27 sweep commit. No open PRs, no releases.

### BLOCKED
- Nothing recorded as blocked. The gap is a documentation gap, not a code block: the purpose is unstated (see §1).

## 3. What we're working toward

First: establish what it customizes textures for, from `docs/` and `app.js`, and write it into this file and the README. Then: the customizer works as a PWA — open it, customize a texture, and the result is usable in the game or model it is for. The bar: the purpose is written down in the repo's own words before more features land, and textures ship baked in, judged against the original model.

## 4. Standing rules that apply here

- **Branch → PR → merge, always — base is `master`.** Never push to master directly. Add-only, zero-conflict PRs, no force pushes.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever.
- **Real-source-only:** build from the real sources, wired up fully — no hand-tooled lookalikes.
- **Never kill in-progress work.**

## 5. Key files and paths

| What | Where |
|---|---|
| App | `index.html`, `app.js`, `styles.css` |
| PWA shell | `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` |
| Docs | `docs/` |
| Agent rules | `AGENTS.md` |
| Method doc | `WORKING-METHOD.md` |

## 6. Open decisions needing the owner

- **What it customizes textures for:** the repo does not state it. Once a pickup lane reads the docs and the app, the purpose still needs his confirmation before it is written in as fact.
- No other decisions are recorded in this repo.

## 7. How to pick up

1. Read this HANDOFF.md first, then `docs/`, `app.js`, and `README.md`.
2. Write down what it customizes textures for (from those sources, not from guessing) and get the owner's confirmation before treating it as fact.
3. Check what other agents are already doing before starting anything.
4. Resume from the stated next step — never restart, never re-derive finished work.
5. Land work branch → PR → merge (base `master`), add-only. Stage finished work to the repo as it lands.
6. Update this HANDOFF.md in the same PR when the state changes. Verify with your own eyes before claiming anything done.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
