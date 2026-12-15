---
name: execute-changes
description: "Runs the technical execution of an approved plan as the orchestrator: delegates implementation, runs checks, reviews the work, and leaves it staged for the caller. For a caller's request to execute an approved plan, use approved-plan-workflow, which starts this skill. The plan is the fixed input, so this skill does not re-plan or redesign."
---

# Execute changes

For any approved plan, we want to build the change as agreed and check that it works. Lead the work, delegate implementation, run the plan's checks, review the finished changes, and leave them staged for the caller to inspect and commit.

**Terminology**: Throughout this skill, the **caller** is the party invoking the skill. The caller may be the human user directly, or another agent acting on the user's behalf. Any instruction to clarify something with, receive instructions from, report something to, or hand work back to the user should be understood as referring to the caller unless the surrounding context explicitly means an end-user of the software being changed.

## Workflow

Run these workflow steps in order. Do not edit code in Steps 1 and 2. During implementation, independent assignments may run concurrently, but dependent work waits until its prerequisites pass.

### Step 1: Load the approved plan and confirm it is executable

First, resolve which plan you are executing. Use the plan the caller names. If no plan is named, look for a `<SCOPE_SUMMARY>_PLAN.md` in the working repo. Use it if there is exactly one. If there are none or more than one, ask the caller which plan to use. Then read the plan in full rather than working from memory.

Resume the worktree recorded in the plan's **Workspace and upstream** section. Confirm the path, working branch and `git status --short` before running checks or delegating work. Give workers the same workspace. If the worktree is missing, the branch differs or existing work is at risk, ask the caller how to proceed. For an older plan without workspace details, confirm the workspace and upstream with the caller.

Before implementation, fetch the selected remote or check the current local upstream. Compare it with the planning starting commit and inspect any changes in the workspace. If upstream has moved, assess the impact on the approved plan. Resolve material differences with the caller before proceeding. Fast-forward where safe. Do not overwrite local work or silently rewrite history.

Record the working branch, its starting commit after the upstream check, and the output of `git status --short`. When resuming, keep the starting commit recorded in the existing report. Keep the approved plan, disposable prototypes and report separate from code changes. Do not reset or stage unrelated changes.

Before writing code, call the Skill tool with `verification-contract` and follow its instructions for the check format and report location. Read the repo's own docs for the commands, including `AGENTS.md`, `Makefile`, and `README`. From the plan and those docs, collect:

* The plan's **Verification setup**, which says how to start the system, tell when it is ready, use the feature, save results, and stop what was started.
* The **Check** block for every step in the Implementation order.

A step with no expected result or command we can run is missing a check. Stop and resolve this with the caller before coding.

Call the Skill tool with `delegate-work` and resolve the worker model and reasoning level before implementation. Confirm that the harness can use them. If a required worker cannot start, stop and ask the caller how to proceed. Do not silently substitute a worker or implement the work yourself.

Turn the Implementation order into a checklist. Create the report and save evidence under `.verification/<scope>/` at the root of the repo being changed, following `verification-contract`. For a new report, put the branch, starting commit, and initial `git status --short` output at the top. When resuming an existing report, keep its original starting commit and header. Check that the evidence and scratch folders are gitignored there. If a report already exists, read it and resume steps marked `fail` or `inconclusive`. Skip steps marked `pass` unless nearby code has changed.

**Completion Criteria**: Every plan step has a command we can run or a clearly named gap, the verification setup is understood, and the checklist and report are ready.

### Step 2: Confirm the verification setup works

Before writing code, check that the planned commands can run. If the plan needs a running system, follow its Launch instructions and run its Ready check. If a step needs test data or authentication, confirm that it is available too.

If the verification setup cannot run, mark the affected steps `inconclusive` and tell the caller what is blocking them. Do not substitute a weaker check just to get a green result.

**Completion Criteria**: The planned checks can run, or the blockers are named and the affected steps are marked inconclusive before any code is written.

### Step 3: Lead the work through the plan

You are the lead and long-term maintainer of this codebase. You own the design and the result. Plan the work, delegate implementation, review the changes, and verify them. Stay in the lead. Do not write implementation code yourself.

Break the approved plan into verifiable assignments. Identify what blocks each assignment, which work is independent, and what files or state workers may share. Choose the smallest safe division of work. Do not create parallel work just to use more workers.

You own every worker's result. Hold it to the standard you expect for code you maintain. Inspect the changes and evidence yourself, and delegate corrections when the work falls short.

For each assignment:

1. Identify work that is ready. Call `delegate-work` with the relevant plan context, assignment, boundaries, and checks.
2. While workers run, continue with independent lead work. Understand upcoming dependencies, inspect completed results, and prepare verification. Do not duplicate a worker's implementation or begin work that depends on an unfinished result.
3. When work returns, inspect the actual changes and evidence. Compare them with the approved plan and the surrounding code.
4. If the work falls short, delegate a bounded correction and check it again. Do not accept it solely because the worker reports success.
5. Run the check from the plan, compare the result with the expected outcome, and record the command and result in the verification report. For a bug fix, record the failing result before the fix and the passing result after it.
6. Run the repo's lint, typecheck, and nearby tests as specified in the plan or repo instructions.

If a worker needs clarification or is blocked, answer from the approved plan and available evidence when possible. If the decision needs the caller's authority, stop and ask the caller. If a required worker cannot start, stop and ask the caller rather than implementing the work yourself.

You may read code, inspect diffs, run commands, and maintain the checklist and verification report. If the work requires a material change to the approved plan, stop and confirm it with the caller before continuing.

A dependent assignment must not begin until its prerequisites pass. If a check cannot run, record it as `inconclusive`, never as a pass. When a change affects a running service, job, or stored data, passing tests do not replace the plan's live check.

You may make local checkpoint commits while you work. Keep them on the current local branch and do not push them. Record the starting commit from Step 1 so you can remove only the commits made for this plan at handoff.

**Completion Criteria**: Every assignment is delegated, inspected, checked, and recorded. All required checks pass, and the integrated result matches the approved plan.

### Step 4: Diagnose a failed check

When a check fails and the cause is not obvious, call the Skill tool with `diagnose-changes`. It will help reproduce the failure, find its cause, and verify the fix with runtime evidence.

Do not keep a change just because it might help. If the evidence rules out the hypothesis behind it, revert that change.

**Completion Criteria**: A failed check is either traced to a confirmed root cause with evidence, or reported as inconclusive with what was ruled out.

### Step 5: Clean the diff

Check the selected upstream again before final review. Fetch the remote if applicable. If newer changes need to be integrated, preserve the plan's work and rerun affected checks. Stop and ask the caller if integration is unclear, changes the agreed scope, risks existing work or would mix upstream commits into the checkpoint history used in Step 7.

Before review, delegate removal of narrating comments, dead code, guards for cases which cannot happen, compatibility shims, and unrelated edits. If a comment claims a constraint, have the worker encode it as a type, test, or lint instead.

Read the diff against the plan. Check that the planned work is present and that nothing unplanned has crept in.

**Completion Criteria**: The diff contains only what the plan justified and reads as finished.

### Step 6: Hand the working tree to review-changes

Call the Skill tool with `review-changes` and give it the starting commit from Step 1 as the comparison point. The review must include all changes made for this plan, including checkpoint commits. Delegate fixes for its findings and run the review again until it approves the changes. Report the exact commands you ran, what they showed, and anything you could not verify, with the reason.

If a fix materially changes the scope, call the Skill tool with `plan-changes` to revise the plan, then confirm the change with the caller before continuing. Do not silently expand an approved plan.

**Completion Criteria**: `review-changes` has approved the changes, and its findings are resolved or explicitly deferred by the caller.

### Step 6a: Ask council for a second opinion

After the review loop is complete and before staging, call the Skill tool with `council` in review mode. Follow its roster and readiness checks, and give it the same complete change scope and approved plan. Council reports findings but does not edit the work or decide which suggestions to accept.

Consider each finding against the plan, scope, and evidence. Resolve, challenge, or defer it with a reason. Delegate implementation fixes. If a finding materially changes the approved scope, revise the plan and confirm it with the caller before proceeding. You may summon council again to check a fix or challenge your reasoning, but consensus is not required.

**Completion Criteria**: The configured council has completed its review, and you have considered and recorded the disposition of its findings without silently changing the approved scope.

### Step 7: Prepare one staged change set for the human

After review approves the changes, confirm that every local commit since the starting commit is a checkpoint commit for this plan and has not been pushed or shared. Use a soft reset to move the branch back to the starting commit without discarding the changes. Then stage only the files changed for this plan. This removes the checkpoint commits and leaves one complete change set staged for the human to review and commit. Do not create a final commit or push the branch.

If an unrelated commit exists since the starting commit, or any checkpoint commit was pushed or shared, do not rewrite history. Stop and ask the human how to proceed. Do not include unrelated changes, `.env` files, or secrets in the staged diff.

**Completion Criteria**: The plan's changes are staged as one change set, any checkpoint commits are no longer in local history, and no final commit has been created. The human can review the staged changes and make the final commit.

### Step 8: Offer an optional walkthrough

After the change set is staged, ask whether the caller wants a walkthrough of what was done. If they say yes, call the Skill tool with `walkthrough-changes` and follow it, using the approved plan and staged diff as the source. If they say no, stop here. Ask rather than assuming.

The walkthrough is read-only. It does not change the staged set, create a commit, or push.

**Completion Criteria**: The caller has been walked through the finished change or given the chance to skip it, and the staged change set is unchanged.

## Things to keep in mind

* **Keep the plan fixed**: If a step cannot be done as planned, stop there and ask the caller how to proceed. Do not silently change the plan.
* **Keep the scope tight**: A bug or cleanup discovered mid-execution becomes its own step. Do not fold it into the step you are working on.
* **Verification is owned by the plan**: The plan defines what counts as done. Run its checks rather than choosing weaker ones.
* **Inconclusive is an outcome**: A check which cannot run is never a pass. Report it as `inconclusive`, and continue only with the caller's call.
* **Delegation**: For non-trivial exploration, a broad edit, or a code deep-dive, use the `delegate-work` skill for the brief and the report.
* **Keep the evidence**: Record the results and save the artifacts where a reviewer can find them after the services are stopped.
* **Writing style**: Write the report and your messages the way a person would normally speak. Do not include em dashes, semicolons, or other overly formal punctuation.
