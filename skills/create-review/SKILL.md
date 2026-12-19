---
name: create-review
description: "Prepare, submit and follow through on a change using the project's native review workflow. Use when creating or updating a review. Covers commits, review descriptions, visual evidence, upstream checks, draft submission and automated checks and feedback."
---

# Create review

For any change we submit for review, we want someone who was not part of the original discussion to understand why we made the change, how it works and what evidence we have that it works as intended.

Think of the review description as a briefing for the person reviewing the change. They should be able to understand it in under a minute without having to reconstruct the intent from the diff.

**Terminology**: The **caller** is the party invoking this skill. The caller may be the human user or another agent acting on their behalf. A **review** is the mechanism the project uses to propose a change for review.

## Workflow

**Asking the user**: When you need input or approval, use the harness's question tool if available. Ask in plain text if the tool is unavailable or cannot deliver the question. If working for another agent, return questions through the caller so only the main agent prompts the user.

Run these steps in order. When working as the orchestrator for an approved plan, keep delegating implementation fixes and pass questions and results back through the main agent.

### Step 1: Understand how changes are reviewed

Familiarize yourself with how changes are submitted for review in the project you are working in.

* Read the project's contribution guidelines, instructions and review templates.
* Inspect the workspace configuration and available tooling. Check that you have access to the intended destination.
* Look at a few recent reviews where available. Pay attention to how they are titled, structured and submitted.
* Identify the intended base using the approved plan and established workspace where available. Check whether the change already has a review.

Use the project's native tooling and terminology. Do not assume a particular review platform, version control system, remote naming convention or submission process.

Finding facts is your job, not the user's. Only ask the caller to choose a destination when you cannot establish it or there are multiple reasonable options.

**Completion Criteria**: You understand where the change belongs, how to submit it and whether you are creating or updating a review.

### Step 2: Understand the change

Read the approved plan and verification report where available. Inspect the commits, pending work and full diff against the intended base. Do not limit yourself to the most recent commit or rely on another agent's summary.

If you are updating an existing review, read its description and relevant discussion. Understand what has changed since it was submitted.

Identify the motivation, the difference in behavior, any decisions or risks worth explaining and the evidence available to demonstrate the change.

**Completion Criteria**: You can explain why the change was made, how it works and what evidence supports it.

### Step 3: Prepare the change

Prepare the change using the conventions and tooling identified in Step 1.

* Confirm that the change contains only the work we intend to submit. Keep unrelated work, disposable prototypes, local verification reports, planning artifacts and secrets out of the submission.
* Where commits are required, prepare them in the form the project expects. Preserve existing commits where possible.
* Do not overwrite another contributor's work or silently rewrite shared history. If you cannot safely prepare the change, stop and explain why.

#### Writing the commit

Follow the project's existing commit conventions. If there are none, use:

```text
<type>(<scope>): <summary>

<body>
```

* **Type**: The nature of the change, e.g. `feat`, `fix`, `refactor`, `test`, `docs` or `chore`.
* **Scope**: The part of the codebase the change applies to.
* **Summary**: A short, imperative description of what the change does. Aim to keep the subject line under 72 characters.

Use the body to explain why the change was necessary and any important decisions which would not be obvious from the diff. A self-explanatory change does not need a body.

```text
fix(editor): preserve unsaved drafts when switching documents

Switching between documents discarded unsaved changes.
Keep draft state associated with each document so users
can return to it without losing their work.
```

Describe the resulting change. Leave out planning steps, review rounds, agents and intermediate fixes. The message should make sense to someone reading the history months later.

**Completion Criteria**: The intended change is prepared for submission with no unrelated work included.

### Step 4: Write the review

Write for someone who understands the project but has not been following the conversation. Describe the resulting change as a whole. Leave out the sequence of attempts and revisions that got you there.

#### Title

Follow the project's conventions. Where there is no established convention, use `<type>(<scope>): <summary>`.

```text
feat(search): support filtering results by date
fix(editor): preserve unsaved drafts when switching documents
refactor(cache): consolidate expiration handling
```

Be specific. Avoid titles such as "update implementation", "address feedback" or "various fixes".

#### Description

Follow the project's review template where one exists. Otherwise, use the following structure as a guide. Include only the sections which help someone understand or review the change. A small change may only warrant a paragraph.

```markdown
## Why

## What changed

## Evidence

## Tradeoffs

## Risk and rollout
```

#### Why

Explain the problem we are solving and why it is worth solving. Where applicable, describe the current behavior and its effect on the user.

#### What changed

Explain the resulting behavior and the decisions a reviewer would otherwise have to piece together from several files. Choose the smallest representation that communicates the point in a format the review platform supports.

* A before/after comparison or diff sketch for a change in behavior.
* A directory or component tree for a structural change.
* A sequence or flow diagram for interactions between components or services.
* Pseudocode for an algorithm or business rule.

For example:

```diff
on(save)
+ if content is unchanged
+   return cached result
  write new content
  invalidate cache
```

#### Evidence

Show the reviewer that the change works. Use the evidence collected during verification.

* For a bug fix, show how the issue manifested before the change and what happens now.
* For a UI change, include the visual evidence from Step 5.
* For a behavioral or public contract change, show a representative input and the observed output before and after.
* For a performance improvement, show the measured difference and how it was measured.

Include relevant failures, verification gaps and inconclusive results. Do not present an unverified claim as a verified outcome. Link to accessible supporting evidence rather than reproducing the verification report.

#### Tradeoffs

Explain meaningful alternatives a reviewer might reasonably ask about and why we chose the current approach. Do not invent alternatives to populate this section.

#### Risk and rollout

Explain what could be affected if something goes wrong and how difficult the change would be to reverse. Consider existing consumers, stored data and public contracts. Include migrations, configuration, deployment order and recovery steps where relevant.

**Completion Criteria**: Someone unfamiliar with the discussion can understand the motivation, behavior, evidence and relevant risks without reading the entire diff.

### Step 5: Include visual evidence

Only for changes where the user would see a difference in the application.

Capture the actual application running before and after the change. Planning prototypes are design references, not evidence of the completed implementation. Reuse verification evidence where it meets these requirements.

* Use the same viewport, representative data and application state for each comparison. Include enough surrounding context to identify the screen.
* Cover the relevant desktop and mobile layouts. Record interactions where a screenshot would not adequately communicate the behavior.
* Group comparisons by screen or interaction. Show screenshots side by side where practical. If there is no before state, show the new experience on its own.

Attach screenshots and recordings directly to the review description wherever possible. Prefer embedding them inline alongside the explanation of the change they demonstrate.

Never commit screenshots or recordings to the repository for the purpose of presenting review evidence. If direct attachments are unavailable, link to an approved existing artifact host. If neither is available, explain the limitation to the caller. Do not publish private project artifacts to an external service without the caller's permission.

**Completion Criteria**: The reviewer can see the resulting change without running the application themselves, or the limitation has been identified.

### Step 6: Check upstream and submit the review

Immediately before submission, fetch the latest upstream changes where applicable. Compare the current upstream with the revision the change was last verified against.

* If upstream has moved, integrate the latest changes using the project's established workflow. Prefer rebasing unpublished work where appropriate. Do not silently rewrite shared history.
* Resolve conflicts where the intended behavior is clear. If resolution requires a design decision or a change in scope, discuss it with the caller.
* Rerun the agreed checks affected by the upstream changes or conflict resolution. If the impact or previous baseline is unclear, rerun the full agreed suite.
* Inspect the resulting diff against the agreed scope. Refresh affected descriptions and evidence. Record the verified upstream revision in the verification report where available.

If you cannot establish that the change is current or complete the required verification, explain the gap before proceeding.

Submit a draft by default. Where drafts are unavailable, establish what submission would do. Ask the caller before any step that would instead publish a new review for active review or notify reviewers.

* Publish a working branch only where required by the project's workflow.
* Create a review against the agreed base or update the existing review in place. Preserve its review status.
* Preserve relevant information, attachments and notes added by other contributors. Refresh the title, description and evidence when the change materially affects them.
* Confirm the destination, submitted revision and review status. Check that the description renders correctly and linked evidence is accessible.

Do not explicitly request reviewers, mark a draft ready, enable automatic merging, merge or land the change unless instructed by the caller.

**Completion Criteria**: The submitted review reflects the verified change against the latest available upstream. If submission is blocked, tell the caller what is needed and stop.

### Step 7: Monitor the review

Submission may trigger automated builds, tests, approval checks and reviewers. Follow the checks and feedback for the latest submitted revision before handing the work back.

#### Automated checks

* Identify the expected checks and outcomes. Allow time for delayed checks and automated feedback to appear. Use the native monitoring mechanism where available.
* Follow each check until it finishes. Distinguish checks that passed from those that failed, were skipped, never started or require human intervention.
* Investigate failures. Determine whether the change introduced them, they were pre-existing, the infrastructure failed or the outcome was expected. Confirm and record the evidence for an expected failure. It is still a failed check.
* Address implementation failures and verify the fixes. Do not wait indefinitely for stalled checks or human approvals. Report outstanding checks and any action the caller needs to take.

#### Automated reviewers

Treat automated feedback as suggestions. Read the relevant implementation and decide whether each finding is correct, applicable and consistent with the intent of the change.

* **Agree**: Address the finding, verify the change and explain how it was resolved.
* **Partially agree**: Address the underlying concern where appropriate and explain why you took a different approach.
* **Disagree**: Explain why the suggestion is incorrect or inappropriate. Support your reasoning with the implementation, project conventions or verification results.
* **Out of scope**: Explain why the suggestion falls outside the change and whether it warrants separate consideration.

Challenge suggestions that introduce unnecessary complexity, duplicate functionality or contradict project conventions. Do not dismiss a valid finding because the implementation passed internal review.

Respond directly in the relevant thread where supported. Keep replies concise, professional and grounded in the facts.

#### Comment attribution

You are publishing through the user's account. Append this footer to every comment and reply you publish, including follow-ups and explanations of fixes:

```markdown
---

*Posted by <model> via <harness>.*
```

Replace both placeholders with the actual authoring model and harness. If you cannot identify either, do not guess or post an unattributed reply. Tell the caller what is missing. Do not add this footer to commit messages or the review description.

#### Updating the review

Keep fixes within the approved scope. Verify affected behavior, repeat Step 6 for the revision and monitor the new checks and feedback. If a finding repeatedly resurfaces, investigate why rather than making speculative changes or repeating replies.

Do not bypass approval requirements, dismiss required checks or approve your own changes.

**Completion Criteria**: Expected checks have passed or the failures and outstanding checks have been investigated and accounted for. Automated findings have been addressed or answered with a reasoned explanation. Identify anything still blocked.

### Step 8: Hand back the result

Give the caller the review link and status. Briefly explain the outcome, material failures or outstanding checks, unresolved findings and any action the caller needs to take. Do not reproduce the review description, discussion or verification report in the conversation.

**Completion Criteria**: The caller can open the review and understands where the work was left.

## Things to keep in mind

* **Write for the reviewer**: Aim for a one-minute read. A large diff does not necessarily require a long description.
* **Show the change**: Use screenshots, diagrams or short examples where they communicate the point more clearly than prose.
* **Own the change**: Accept good suggestions and push back on poor ones. The objective is to produce the right implementation, not to make every reviewer agree with you.
* **Be honest about gaps**: A failed or inconclusive check is not a pass.
* **Keep it current**: Make sure the review still describes what someone would be merging.
* **Writing style**: Write the way a person would normally speak. Avoid em dashes, semicolons, filler and repetitive summaries.
