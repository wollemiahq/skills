---
name: progress
description: Progress and status update on the overarching plan, checked against live state. Use when the user types /progress, asks where work stands or what is left, or when another skill needs to recover the conversation roadmap.
---

# Progress

Give a macro-first status update covering the overarching plan for this conversation, verified against live state.

## 1. Recover and anchor the plan

- Check for a session roadmap (`roadmap.md` or plan artifact) in the harness's out-of-repo session directory when the harness provides one. Keep scratch roadmaps outside any git working tree.
- If no session roadmap exists and the conversation was compacted or spans multiple phases, inspect the conversation transcript (when available) to recover the original overarching goals. If early history is unavailable after compaction, state that uncertainty explicitly.
- Place every new request under its matching Phase, Milestone, or Box, or under **Side tasks** when it sits outside the main plan.
- When the harness provides an out-of-repo session directory, create or merge-update `roadmap.md` there, preserving existing entries so future compactions keep the full checklist.

## 2. Check live state

Re-check every fact the update will state that can change on its own: PR state and CI, deploys, active background jobs and subagents, flags or config changed in this chat, and any production number quoted. Done when each reported fact was verified in this turn, or is explicitly labeled as a hypothesis or last seen at a given time.

## 3. Write the update

Start directly with the TLDR:

1. **TLDR** (one or two lines): overall position in the overarching plan (e.g., "Milestone 1 of 3 done; Milestone 2 next") and the single next step.
2. **Overarching plan** (strict 3-level hierarchy: Stream or Plan -> `### Milestone` (Phase, Milestone, or Box, 2-4 words) -> `- [x]` / `- [ ]` subtasks with short 2-5 word titles):
   - Use four clean states so parent and child counts never contradict each other: **done** (`- [x]`), **waiting** (`[waiting: <date or trigger>]` for shipped/soaking or externally gated work that does not block starting the next milestone), **active** (`<- we are here`), and **todo** (`- [ ]`). Tag user-owned actions `[needs you]`.
   - Tick `- [x]` only when the requested outcome is verified working where it runs (live on prod for deployed changes; merged and verified for repo or tooling changes), with its evidence (PR, commit, check, or query). Keep open PRs or running deploys `- [ ]` with their current state.
   - Never attach a whole-stream ticket count to an individual milestone: every milestone's progress is strictly its own subtasks.
3. **Side tasks** (include only if any exist): tasks raised in this chat outside the main plan, as `- [x]` / `- [ ]` checkboxes.
4. **In progress right now** (skip if none): what is running now (deploys, CI, subagents, background tasks) and what each waits on.
5. **Needs you**: each action or decision only the user can take, as the exact command or a one-line question, putting the recommended option first and why. Write "Nothing" when there is none.
6. **Parked**: real, non-blocking follow-ups that belong after the active plan, one line each (linking the repo doc or ticket where logged).

## Style

- Short over complete; one line per item, skimmable.
- Cite the source of non-obvious numbers; label anything unverified as a hypothesis.
- Use colons, parentheses, or periods instead of em dashes.

Created by the team behind [Cavuno](https://cavuno.com) and [Himalayas](https://himalayas.app).
