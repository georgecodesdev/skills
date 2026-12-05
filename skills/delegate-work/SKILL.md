---
name: delegate-work
description: "Shared guidance for delegating work to subagents. Use it when deciding whether to delegate or before handing work to a subagent. Covers when to delegate, what context and instructions to provide, what the subagent should report back, when to start fresh, and how to check its work."
---

# Delegate work

This skill gives `plan-changes`, `execute-changes`, `review-changes`, `diagnose-changes`, and `walkthrough-changes` one shared set of delegation rules.

## The idea

Delegation gives a worker a bounded job while you keep responsibility for the result. Use it for implementation, exploration, bulk reading, or verification in a focused context. You still check the result and decide what happens next.

Give the subagent one clear job, the context it needs, and a clear description of what to send back. Ask for findings and evidence, not a transcript.

## Configure workers

When the calling workflow does not specify a model and reasoning level, read the `worker` settings from `~/.agent-workflow.json` and use them as defaults:

```json
{
  "worker": {
    "model": "provider/model-id",
    "reasoning": "high"
  }
}
```

Use the same defaults for single and swarm workers. An explicit model and reasoning level from the calling workflow takes precedence.

Confirm that the current harness can select the required model and reasoning level. A model listing alone does not prove that a worker can run. If the required configuration is missing, ask the caller which model and reasoning level to use before creating it. If the configuration is malformed, or the selected model or level cannot be used, stop and report the problem. Do not silently substitute another model or reasoning level.

## Modes

### Single

**Single** is the default. Give one worker a bounded assignment when the work is coupled or can be handled safely by one owner.

### Swarm

**Swarm** runs multiple workers concurrently for a bounded outcome. Use it when concurrency adds value and the assignments can be coordinated safely. Choose the shape before starting:

* **Partition**: give each worker a distinct slice. Define the required coverage and how the results fit together.
* **Comparison**: give workers the same assignment. Define how their results will be compared or selected before they start.

Define the outcome and what counts as complete before starting. Give each worker a standalone brief. For a partition, name every required slice and give each slice an owner. For a comparison, state the selection rule before launching workers.

Before starting concurrent work, identify shared files, Git state, and verification resources such as databases, ports, and fixtures. Give workers separate targets where practical. When a resource genuinely must be shared, use a safe coordination mechanism or run the affected work in order. Do not rely on instructions alone to prevent collisions. Do not require a separate worktree when another arrangement safely isolates the work.

Start independent workers concurrently. Collect each result and check it against its assignment. A missing, failed, or blocked worker is a gap, not a pass.

Bring the results together and check the combined outcome. Report unresolved issues, missing coverage, and any decisions the caller needs to make. You own the outcome in either mode. A swarm does not take over the plan or decide when the overall work is complete.

## Give the subagent a brief

A subagent does not have the conversation that led to the task. Give it the context it needs, or point it to something it can read.

```text
Brief
  Goal:      what to answer or produce
  Scope:     the files, paths, services, commits, or sources to cover
  Pointers:  where the context lives
  Method:    how to do the work and what counts as evidence
  Report:    what to return and how much detail to include
```

Point to the plan, spec, notes, commit, or diff command instead of pasting a file the subagent can read. Give each subagent one job. Two jobs in one brief make it easier for one to get less attention.

If later subagents will need the results of an exploration, ask the first subagent to save its notes in a file. Point the next brief to that file instead of repeating the same reading.

Tell the worker to bring questions and blockers to you. Answer from the agreed scope and available evidence when possible. If the question needs the caller's decision, stop and ask the caller. Preserve the assignment's read-only or writing permissions.

## Sequence the work

Start the work that is ready. When a result comes back, check what it unblocked and start that next. Work that depends on an unfinished result waits.

Run independent work at the same time when swarm mode is appropriate. Keep going on the parts that do not depend on it.

When a round of findings needs fixes, treat the round as one job and send it to one subagent. Sending each finding to a different subagent splits the context and can create conflicts.

## Ask for a clear report

Ask the subagent to return one of these outcomes, with evidence:

* **PASS**: The check ran and the result matched what was expected.
* **ISSUES**: The subagent found a defect it can prove. It should list every provable issue, not stop at the first.
* **BLOCKED**: It could not run the check or reach the information. It should say what was missing.

A missing check or missing evidence is a gap, not a pass. Evidence can be a command and its output, a file and line, or a source citation, depending on the task.

Keep the report short. Ask for findings and evidence, not a transcript of everything the subagent read.

For a write task, also ask which files it changed, which checks it ran and their results, and what remains unfinished.

## Start fresh or resume

Start a fresh subagent for a fix, retry, follow-up, or the next item in a queue. Give it the original brief, later instructions, the previous report, and the branch or commit it should start from.

Resume an existing subagent only when you need state that is hard to move, such as its uncommitted changes or a process it is still running. A stop order alone is not a reason to resume it.

Instructions can get lost when work continues across interruptions. If in doubt, start fresh with the full brief.

## Check the result yourself

You own the result. Bring the returned changes together and resolve any conflicts. Then read the diff, rerun the check, or open the artifact before reporting what happened. Write your own summary instead of repeating the subagent's conclusion.

## Keep delegated work contained

A subagent assigned to run a skill should finish that job and return. It should not invoke the same skill and hand the same work to another subagent. The harness controls how deeply subagents can delegate.
