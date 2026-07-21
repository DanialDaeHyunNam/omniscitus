# Handoff skill — continuation prompt for next session

**Participants**: claude, dan

## Summary
A new `/handoff` skill that generates a copy-paste continuation prompt so a
fresh session (after `/clear`) can resume work with all prior context. Becomes
the third verb alongside `/wrap-up` (save) and `/follow-up` (review):
`/handoff` = transfer state to the next context.

## Context
- **Background**: When the context window fills up or Claude suggests a fresh
  session mid-work, Dan repeatedly typed the same manual request ("what's left?
  give me a prompt to continue with everything you know"), then copied that into
  the next session after `/clear`. The skill codifies that recurring request.
- **Requirements**: One command produces a single copy-paste block distilling
  the session's context + remaining tasks, ready to paste into a fresh session.
  `/wrap-up` should also point users to it.
- **Decisions**:
  - Command is `/handoff` (verb) — NOT `/handoff-ready`; "ready" lives in the
    output block label (`✅ Handoff-ready prompt 👇`), which reads cleaner as a
    command while keeping Dan's preferred word.
  - New standalone skill, not a `/wrap-up` extension — keeps wrap-up focused;
    handoff is opt-in. Golden path: `/wrap-up` → `/handoff` → copy → `/clear`.
  - Prompt density = inline distilled summary **plus** a pointer to the history
    unit file (both), not pointer-only nor fully self-contained inline.
  - Non-blocking when no unit was recorded today: emit a ⚠️ note instead of the
    file pointer and recommend `/wrap-up` first, but still generate.
  - Prompt language matches project convention (history units here are English
    → English prompt).
- **Constraints**: Skills load from the GitHub-installed plugin cache
  (`~/.claude/plugins/cache/omniscitus/omniscitus/<version>/`), NOT the working
  repo — repo edits don't appear until shipped + plugin updated. A skill cannot
  run `/clear` itself (user action), so the deliverable is the pasteable prompt.

## Timeline

### 2026-07-21
**Focus**: Built and locally tested the `/handoff` skill; wired it into docs.
- Created `plugins/omniscitus/skills/handoff/SKILL.md` — standalone skill,
  6-step flow (identify work → locate backing unit → distill → emit block →
  close-out → rules), Korean+English triggers.
- Wired into 3 docs: `wrap-up/SKILL.md` final report (points to `/handoff`),
  `README.md` daily-workflow table, `docs/index.html` (command table +
  autocomplete node list).
- Copied to plugin cache for local testing; verified `/reload-skills` picked it
  up ("1 added") and ran `/handoff` once — confirmed the ⚠️ non-recorded path
  and block format work.

**Learned**: Editing the working repo doesn't affect the running plugin — it
loads from the versioned GitHub cache. Local skill testing needs a manual copy
into the cache dir (ephemeral, wiped on next plugin update).

## Pending
- [ ] Judge the handoff output tone/density from the test run; tweak
      `handoff/SKILL.md` template if too verbose or too thin.
- [ ] Add CHANGELOG entry + version bump 0.8.3 → 0.9.0 (new skill = minor).
- [ ] Ship: commit + push + PR (`feat(handoff): ...`), then update the plugin to
      re-cache so `/handoff` is available from the real install.

## Notes
Cross-refs: [[recent-development]] (rolling PR log — this lands there once
merged), [[0.9-release-gate]] (version bump target). Third verb complements
[[weekly-backfill-and-wrapup-rolls]] wrap-up lineage.
