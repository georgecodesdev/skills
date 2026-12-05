---
name: council
description: "Ask a configured group of models for independent feedback on work you are driving. Use interrogate to challenge a change, review for completed work, or advise for a proposed direction, plan, or UI mock. Council reports findings and evidence. The driving agent decides what to do with them."
---

# Council

Council is a way to get input from other models while you work. Bring the council a change, an idea, a plan, or a UI mock, along with the context needed to give useful feedback.

Treat the counselors like colleagues: listen to their perspectives, check their reasoning, and push back when you have a good reason. You remain responsible for the work and decide what to do next. The **caller** is the person or agent asking council for feedback.

## Workflow

Run these steps in order. Council does not edit the reviewed work or decide which findings to act on.

### Step 1: Confirm the request and roster

The caller supplies the mode and its inputs. State the mode, exact scope, and intent. If an input is missing, resolve it with the caller rather than guessing a default scope. See **Modes** below for what each mode needs.

Read the `council.members` array from `~/.agent-workflow.json`, with a `model` and `reasoning` string for each counselor. The model identifies the provider and model. The reasoning value is the level that counselor must use.

Confirm the roster is valid and each configured model and reasoning level can be selected in the current harness. Use the harness's own mechanism to select them. A model listing alone does not prove that a counselor can run.

If the roster is missing or malformed, a level cannot be applied, or a counselor cannot start or complete, stop and report the affected counselor and reason. Do not substitute a model, change its reasoning level, or report a partial panel as a completed round.

**Completion Criteria**: The mode, scope, and intent are clear, and every configured counselor and reasoning level can be selected. Any counselor that cannot run is reported as a blocker.

### Step 2: Prepare the work and the brief

For completed work, handle known issues and outstanding comments within the approved scope and run relevant checks before asking the council for feedback. If the user has decided to replace the current implementation, do not fix issues in the parts being discarded just to prepare for council feedback. Continue to record any known issues that affect the proposed replacement. Record checks that could not run and known issues that remain, with reasons. Decide whether the council can still give useful feedback. A missing check is not a pass.

Call the Skill tool with `verification-contract` for the baseline header, report, evidence location, and inconclusive checks. Record the contents of the reviewed scope before the round, including staged, unstaged, and selected untracked files. Preserve paths and file types. `git status` alone cannot show whether an already-modified file changed again.

Use the `verification-contract` skill for the shared format and rules. Fill in the setup for this council round:

```text
Council verification setup
  Scope:       files and artifacts being reviewed
  Baseline:    branch, starting commit, status, and scoped file contents
  Copies:      where each counselor can run the work
  Evidence:    where reports, logs, and screenshots go
  Stop:        how to stop services started for the round
```

Call the Skill tool with `delegate-work` for the subagent brief and handoff. Give every counselor the same task, scope, intent, and applicable checks. For a follow-up, also give each counselor its own history as described in **Following up**.

**Completion Criteria**: The scope and its contents are recorded, known gaps are named, and every counselor has a brief for the same work.

### Step 3: Ask the council for feedback

Ask each configured counselor for feedback on the same work. Give them the context and tools they need to explore it, test it, and form their own opinion. Use the harness's subagent tools to start them in parallel when possible. Each counselor performs its work directly. Tell it not to delegate, invoke council again, or spawn further subagents, even when a referenced skill normally delegates.

Give counselors the access and tools they need to explore the work, consult relevant documentation, run the changes, and test or verify their findings. They may start the application or services and use the interfaces needed to exercise the work, within the caller's instructions and the harness's permissions. Use harness restrictions when available without preventing that work. Counselors must not edit the original reviewed work or stage or commit changes. Do not edit the reviewed scope while counselors are working.

Run the changes, probes, and tests in separate isolated copies of the same scoped state, including relevant uncommitted work. Do not copy unrelated files or secrets. Give each counselor a separate place for temporary output. Reports and evidence belong outside the reviewed scope. Stop any services started for the review when they are no longer needed.

**Completion Criteria**: Every configured counselor has shared its feedback, or the round has stopped with the affected counselor and reason reported.

### Step 4: Check and record the findings

Check the counselors' findings against the work and evidence. After the round, compare the actual contents and file types in the reviewed scope against the baseline, including selected untracked files. Exclude council's own `.verification/<scope>/` artifacts from that comparison. If the scope changed or the comparison cannot be completed, record the gap and do not claim an uncontaminated result. Do not discard or revert changes you did not make.

Record the scope comparison using the `verification-contract` check format:

```text
Check
  Expected:  the reviewed work is unchanged after the round
  Command:   how to compare the current scope with the baseline
  Setup:     the baseline and the scope to compare
  Failure:   a changed, added, or missing file in the reviewed scope
```

If the comparison cannot be completed, mark the check inconclusive.

Follow `verification-contract` for `.verification/<scope>/report.md`, its baseline header, and `evidence/`. Do not replace an existing verification report. Record council's work under `.verification/<scope>/council/round-<n>/`, with one self-contained report per counselor and a synthesis for the round. Keep evidence under the contract's evidence directory, separated by round and counselor.

Identify each counselor by its exact provider and model ID. If the same model is used for more than one counselor, add an ordinal. Keep each counselor's finding IDs, claims, evidence, conclusions, and brief reasons. The synthesis can combine related findings, but must cite every counselor and finding ID that contributed. Record incomplete checks and unresolved disagreements rather than calling them passes.

Use the mode's output below for the panel instead of requiring the generic `delegate-work` outcomes from every counselor.

**Completion Criteria**: Each counselor's findings are attributed and recorded, the scope comparison is recorded, and any gaps or disagreements are named.

### Step 5: Decide what to do next

Consider each finding against the user's request, the agreed scope, and the evidence. Check the work yourself before acting. Accept a finding when it addresses a real concern within scope. If you disagree, explain why. If it is outside the scope or cannot be resolved now, record it as deferred.

You can push back just as you would with a colleague. Give your reasoning and evidence, and be open to changing your mind. Do not make a change just to satisfy a counselor or get everyone to agree. If a finding would change a direction agreed with the user, discuss it with the user before proceeding.

You may address a possible issue even when it cannot be reproduced, if the change is justified and within scope. Do not claim the issue was proven or the fix verified unless the evidence supports that. If a finding or fix cannot be checked, record what could not be checked and why. Mark affected checks inconclusive under `verification-contract` and follow the workflow you are driving.

Decide whether another round would help. Follow up with the council to check meaningful changes, answer an open question, or challenge your reasoning for pushing back. Do not repeat rounds just to get a clean report.

**Completion Criteria**: You have recorded what you will do with each finding and its reason, and decided whether another round would help.

## Modes

### Interrogate

**Input**: The explicit scope and what the change or design is supposed to do.

Ask each counselor to try to break the work. For a claimed failure, request the reproduction, observed result, expected result, and how it conflicts with the intent. Check the evidence yourself. Report reproduced failures as verified, possible issues that cannot be checked as inconclusive, and claims that the evidence disproves as refuted. A round with no verified findings is a valid result.

### Review

**Input**: The explicit scope and the relevant specification or standards.

Ask each counselor to follow `review-changes` directly, without delegating, and return its findings and assessment. Keep each counselor's assessment and findings attributed. Report disagreements instead of deciding by majority.

### Advise

**Input**: The proposal, plan, mock, or design, and the decision it should inform.

Ask each counselor for concerns, alternatives, and open questions, with references to the artifact and reasons. Check the proposal in a way that fits the question. For example, read the relevant documentation or run a small check to test an assumption. For a UI mock, open it and look at the rendered state when possible. Distinguish what you observed from a judgment or risk you could not verify.

## Following up

Start fresh subagents for another round. Give each counselor its own previous report, the previous synthesis, your responses, the changed artifact or diff, and the questions for this round. Do not send another counselor's raw report as its history. If a model changes, keep the old attribution and label any findings given to the new seat as inherited.

Ask counselors to check claimed fixes with fresh evidence where possible and to flag new issues introduced by the changes. Record what is resolved, still disputed, or inconclusive. Council's response informs your decision but does not replace it.

## Things to keep in mind

* **Keep the reviewed work unchanged**: Compare it against the baseline after the round. Isolate probes and tests from the original work.
* **Use the shared skills**: `delegate-work` owns the subagent handoff, `verification-contract` owns checks and evidence, and `review-changes` owns the review passes.
* **Keep counselors focused**: Each counselor performs its work without delegating further or starting another council.
* **You own the work**: Council advises. You decide how to proceed within the user's agreed scope.
