---
name: harness-retrospective
description: Review recent agent sessions for repeated friction, stale context, weak instructions, unused or misfiring skills, and high-leverage harness improvements. Use this skill for weekly or periodic maintenance, after repeated user corrections, when long tasks keep stalling, or when the agent setup feels noisy or ineffective. It proposes changes but does not apply them without approval.
compatibility: Works best with read access to recent handoffs, feedback, memory indexes, session summaries, and skill usage evidence.
---

# Harness Retrospective

Turn repeated friction into a small number of evidence-backed improvements to the agent setup.

## Set the review window

Use the period requested by the user. Otherwise review the most recent seven days.

Identify available evidence:

- explicit user corrections;
- session summaries and handoffs;
- repeated blockers or forced continuations;
- failed or redundant tool use;
- stale or contradictory memory;
- skills that triggered incorrectly or were repeatedly bypassed;
- instructions that prevented errors;
- proposed improvements from earlier reviews.

Do not read unrelated personal or sensitive material merely because it exists.

## Find patterns, not anecdotes

A pattern should have at least one of:

- repeated occurrences;
- one occurrence with unusually high cost or risk;
- a clear mismatch between instructions and actual workflow;
- a stale rule that now directs the agent incorrectly.

Distinguish:

- missing instruction;
- instruction that is hard to retrieve;
- skill trigger problem;
- tool or environment problem;
- task-planning problem;
- unavoidable external blocker.

Do not propose a new rule for every isolated annoyance.

## Evaluate the current harness

Review:

- global and repository instructions;
- active skills and their descriptions;
- memory indexing and freshness;
- handoff quality;
- verification and delivery habits;
- hooks or automation;
- obsolete or duplicate components.

Low usage alone is not enough reason to delete a high-value safety mechanism.

## Propose at most three changes

Rank proposals by expected recurrence reduction, risk reduction, and maintenance cost.

Each proposal should state:

- evidence;
- root cause;
- exact file or component to change;
- smallest useful change;
- expected benefit;
- downside or risk;
- how to verify the improvement.

Use `assets/RETROSPECTIVE.md` for the report.

## Preserve the approval boundary

The retrospective is read-only. Do not edit instructions, memory, skills, hooks, schedules, or external trackers until the user approves a specific proposal.

If the review period is clean, say so. A retrospective does not need to manufacture work.

## Close with a decision-ready summary

Report:

- the strongest repeated pattern;
- up to three recommended changes;
- components that should remain unchanged;
- evidence gaps;
- the single best next action.

A good retrospective reduces future correction without making the harness larger by default.
