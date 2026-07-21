---
name: handoff
description: >-
  Generate a copy-paste continuation prompt so a fresh session can pick up
  exactly where this one left off — distilled context inline plus a pointer to
  the history unit. Run after /wrap-up, right before /clear. Trigger:
  "handoff", "hand off", "핸드오프", "인계", "인수인계", "이어가기",
  "다음 세션", "이어서 작업".
---

# Handoff — Continuation Prompt for the Next Session

Produce a single, copy-paste-ready prompt that lets a **fresh session** (after
`/clear`) continue this work with all the context this session accumulated.

This skill does **not** clear the context itself — that is a user action. It
hands you the perfect prompt to paste into the next session. The flow is:

```
/handoff  →  copy the printed block  →  /clear  →  paste
```

## When to Use

- User types `/handoff`
- User says "핸드오프", "인계 프롬프트", "다음 세션 이어가게 프롬프트 줘", "hand off"
- Context window is filling up, or Claude suggested starting a fresh session,
  and the user wants to continue the *same* work without losing state.

Golden path: run `/wrap-up` first (so a durable history unit exists to point
to), then `/handoff`.

## Instructions

### Step 1: Identify the work in focus

Establish what the next session should continue:

1. Run `git diff --name-only` and `git diff --cached --name-only` to see what
   this session touched.
2. Review the conversation for the active task — what was being built, what was
   just finished, what is still open.

### Step 2: Locate the backing history unit

Read `.omniscitus/history/_index.yaml`.

- Find the `status: open` unit(s) whose `last_updated` is **today** — that is
  the record for this session's work. Note its `file:` path; it becomes the
  "full context" pointer inside the handoff prompt.
- If **no** open unit was updated today, this session likely isn't recorded
  yet. Do not block — generate the handoff anyway, but:
  - In the output, replace the file pointer with a note:
    `⚠️ Not yet recorded — run /wrap-up first so the next session has a durable record to read.`
  - Add a one-line suggestion after the block recommending `/wrap-up` before
    `/clear`.

If multiple open units were updated today, use the one matching the active
task; list the others' paths as secondary pointers.

### Step 3: Distill the carry-over context

Pull from the unit's `## Context`, `## Pending`, and latest `## Timeline`
entry, plus the live conversation. Compress into:

- **What this is** — 1–2 lines naming the task/initiative.
- **Where things stand** — what is done / working now.
- **Key decisions already made** — choices + *why*, so the next session does
  not re-litigate them.
- **Constraints** — blockers, technical limits, deadlines, dependencies.
- **Remaining tasks** — the open `- [ ]` items, in priority order.
- **Start here** — the single most important next action, as an imperative.
- **Relevant files** — the files the next session will need, each with a
  one-phrase reason.
- **How to verify** — the test/run command to confirm progress, or "none".

Keep every section tight. The goal is a prompt that fits in ~1–2 screenfuls,
not a transcript. Detail lives in the history unit; the prompt distills.

### Step 4: Emit the handoff-ready prompt

Write the prompt in the **project's convention language** (Korean if the
history units are Korean, otherwise English) — it is addressed to the *next
session's Claude* in the user's voice.

Print it inside a fenced block so it copies cleanly, under this exact header:

```
✅ Handoff-ready prompt 👇  (copy this → /clear → paste into the next session)
```

Then the fenced block, using this template:

````
```
You're continuing in-progress work from a previous session. Read the full
record first, then pick up where it left off.

📄 Full context (read this first): {path to history unit, or the ⚠️ note}

**What this is:** {1–2 lines}

**Where things stand:**
- {done / working 1}
- {done / working 2}

**Key decisions already made (don't re-litigate):**
- {decision} — {why}

**Constraints:**
- {constraint}

**Remaining tasks (priority order):**
1. {task}
2. {task}

**Start here:** {the single immediate next action, as an imperative}

**Relevant files:**
- {path} — {why it matters}

**How to verify:** {test/run command, or "none"}
```
````

### Step 5: Close-out line

After the block, print the flow reminder:

```
Copy the block above, then /clear and paste it to continue.
```

If Step 2 found no recorded unit, additionally suggest running `/wrap-up`
before `/clear` so the next session has a durable record to read.

## Rules

- **Never invent tasks or decisions** — everything in the prompt must come from
  the conversation, the history unit, or the code. If a section has nothing,
  omit it rather than pad it.
- **Imperative voice** for the next session — "Read X", "Start with Y" — not
  "the user wanted".
- **Distill, don't dump** — the prompt points to the unit for full detail; keep
  it to ~1–2 screenfuls.
- **One fenced block** — the pasteable prompt is a single copy target. Do not
  split it.
- **Match project language** — Korean history → Korean prompt.
- **Non-blocking** — a missing wrap-up produces a warning, never a hard stop.
