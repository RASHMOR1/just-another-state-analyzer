# AI Audit Prompt Sequence

This repository contains a structured audit prompt you can paste into an LLM to review a codebase step by step.

The main file is PROMPT_SEQUENCE.md.

## What This Prompt Does


It is built to make the model inspect a system in a disciplined order:

- map where important state changes
- define what state must reconcile
- inspect lifecycle branches and special cases
- compare execution paths that should end in the same state
- test whether suspected bugs are actually reachable
- turn real issues into counterexamples, tests, and patch guidance

The goal is to push the model away from vague commentary and toward concrete audit artifacts.

## How The Prompt Works

The prompt is split into numbered stages, and each stage depends on the one before it.

Prompts 1 through 4 build the structural model of the system. The model first maps every state mutation reachable from real entrypoints, then defines reconciliation invariants, then checks lifecycle branches, and then identifies state that must be updated together.

Prompts 5 through 8 pressure the system from different angles. They ask whether user-controlled, stale, cached, or derived inputs can leak into canonical accounting, whether deferred or async paths behave differently from direct paths, and whether time-based logic can amplify stale data or hidden inconsistencies.

Prompt 9 is the reachability filter. This is where the model must stop treating every divergence as a bug by default and prove whether a user or attacker can actually drive the system into that state. At this point, each suspected issue should be classified as either `ALIVE` or `DEAD`: `ALIVE` means the path is practically reachable through a real entrypoint sequence and is not blocked by actual guards, permissions, or impossible preconditions; `DEAD` means the issue only appears theoretical because a real constraint prevents it.

Prompts 10 through 13 only escalate issues that survive that reachability check. The model should produce concrete counterexamples only for `ALIVE` issues, define regression tests for them, suggest fixes, and then re-run the invariant matrix to confirm that each previously `ALIVE` issue becomes `DEAD` after the fix.

That sequencing matters. The later prompts are much stronger when the model has already mapped critical state, identified source-of-truth relationships, traced real call paths, and filtered theoretical issues from practically reachable ones.

## Recommended Workflow

Use it as a sequential conversation with the model.

1. Paste the contents of PROMPT_SEQUENCE.md into the model.
2. Tell the model to run the sequence in order and handle one prompt at a time.

A simple instruction that works well is:

```text
Run this audit sequence in order. Do not skip prompts. 
```

## What Kinds Of Bugs It Tries To Surface

This prompt is especially useful for finding:

- accounting mismatches
- state desynchronization
- branch-specific lifecycle bugs
- stale or user-controlled input flowing into canonical accounting
- async, deferred, or callback path inconsistencies
- cleanup and finalization mistakes
- bugs caused by state that should be updated together but is not

## Why It Is Structured This Way

This prompt reduces the model’s tendency to jump to conclusions too early by forcing a more structured progression.:

- map mutations before claiming invariants are broken
- define invariants before claiming state drift
- trace real call paths before claiming reachability
- classify issues as `ALIVE` or `DEAD` before calling them real bugs
- build concrete counterexamples before calling something exploitable
- write tests before proposing a fix

That makes the output more useful for real audit work, triage, and fix verification.


