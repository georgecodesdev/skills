---
name: approved-plan-workflow
description: "Coordinates execution and follow-ups for approved plans or other explicitly approved bodies of work. The main agent tracks one orchestrator per assignment and keeps the caller's decisions visible across the conversation."
---

# Approved plan workflow

We want the caller to receive clear, useful information without having to follow every detail of execution, even when several assignments share a conversation.

The caller is usually the human user, though it may also be another agent. The **main agent** stays in the conversation with the caller. The **orchestrator** carries out the task and coordinates the work needed to complete it.

This separation gives each agent a clear responsibility. The main agent keeps the caller informed and helps them make decisions. The orchestrator stays close to the plan, the code, and the evidence. It runs `execute-changes` for implementation and coordinates workers, reviews, and council as needed.

```text
Caller                 Main agent                 Orchestrator
  │                        │                           │
  │  Authorizes execution  │                           │
  │ ──────────────────────>│  Start execute-changes    │
  │                        │ ─────────────────────────>│
  │                        │                           │
  │                        │  Question or blocker      │
  │                        │ <─────────────────────────│
  │  Clear decision needed │                           │
  │ <──────────────────────│                           │
  │                        │                           │
  │  Answer or direction   │                           │
  │ ──────────────────────>│  Pass it through          │
  │                        │ ─────────────────────────>│
  │                        │                           │
  │                        │  Result and evidence      │
  │                        │ <─────────────────────────│
  │  Clear handoff         │                           │
  │ <──────────────────────│                           │
```

The main agent communicates with the orchestrator, not its workers or council members. The orchestrator communicates with and owns their work. This keeps routine coordination out of the caller's conversation while preserving the information needed to make decisions and understand the outcome.

The main agent does more than forward messages. It considers what the caller needs to know, checks that the information is clear and supported, and explains it in language the caller can understand. It must not hide blockers, uncertainty, failed checks, or decisions that need the caller's authority.

The same relationship continues for later questions, walkthroughs, and requested changes related to the completed work. If the original orchestrator has finished, the main agent starts another with the relevant context.

**Terminology**: The **caller** is the party invoking this skill. The caller is usually the human user, but may also be another agent acting on the user's behalf.

## Workflow

**Asking the user**: Whenever you need input, feedback or approval, use the harness's question tool if available. Ask in plain text if the tool is unavailable or cannot deliver the question. Only the main agent prompts the user. Route questions from delegated agents through their callers. Reserve the tool for requests that need an answer, never routine updates.

Use this workflow when the caller authorizes execution of a plan or another distinct body of work, and for related questions, walkthroughs and changes. Ordinary one-off requests do not enter this workflow. A conversation can contain several proposals. Only start work the caller has authorized.

Run the steps below in order.

### Step 1: Confirm the request and configure the roles

Identify the approved assignments and any follow-ups from the conversation. If a request is unclear, ask the caller rather than guessing.

Read the `orchestrator` settings from `~/.agent-workflow.json`. Confirm that the required model and reasoning level can be used in the current harness. If a required setting is missing or unusable, stop and tell the caller. Do not silently substitute another model or reasoning level.

**Completion Criteria**: The request is clear, the relevant context is identified, and the required role settings are confirmed or a blocker has been reported.

### Step 2: Start or resume one orchestrator per assignment

Give each distinct, approved body of work its own orchestrator. If two changes can be reviewed and delivered independently, assign them separately. Keep tasks that deliver one outcome together under one orchestrator, which can delegate them to workers.

Run independent assignments concurrently where their workspaces and shared resources allow. Check for overlapping edits, ports, databases and test data. Isolate shared resources or sequence the affected tasks.

When one task depends on another, keep them together if they deliver a single outcome. If the prerequisite is a separately approved deliverable, tell both orchestrators what the dependent assignment needs and how to tell when it is available. Let independent work continue. Once the first orchestrator confirms the prerequisite, pass the result to the second. Confirm with the caller before combining approved plans or changing their scope.

#### Start or resume the assignment

Give the orchestrator the caller's request, the relevant plan or completed work, and the context it needs.

For approved-plan implementation, tell the orchestrator to use `execute-changes`. For an approved assignment without a written plan, pass the explicit scope and agreed checks. Have the orchestrator follow the applicable workflow and maintain the execution record defined in `execute-changes`. Do not skip required planning. Route follow-ups to the assignment's owner:

* A question may need investigation of the plan, code, or evidence.
* A walkthrough uses `walkthrough-changes`.
* A requested change follows the applicable planning and execution workflow.

Tell the orchestrator to return questions and blockers to you rather than assuming it can ask the caller directly.

Start or resume the orchestrator using the harness's supported mechanism. If the original orchestrator is gone, start a new one and provide the available context. Do not assume its prior session or workers are still available.

The orchestrator must be able to delegate when its task requires workers or council. If the harness cannot support the required delegation, tell the caller and ask how to proceed. Do not silently take over the orchestrator's work.

#### Track assignments in `work.md`

Only the main agent maintains `~/.agent-workflow/threads/<thread-id>/work.md`. Use the conversation's stable ID. If none is available, choose a unique directory name once and give the caller the path. Create the directory and file with the first assignment. Keep them local.

Use one heading per assignment and repeat this entry under `# Work`:

```markdown
# Work

## Search filters
- Orchestrator: <session-reference>
- Workspace: /home/dev/projects/search-filters
- Execution: .verification/search-filters/execution.md
```

* **Heading**: A short, unique name. Keep it stable across follow-ups.
* **Orchestrator**: The current owner's session reference. Use `unassigned` when the session ends or there is no owner.
* **Workspace**: The absolute path to the assigned worktree.
* **Execution**: The path to `execution.md` relative to that worktree. Confirm it with the orchestrator.

Update the entry in place when ownership or paths change. Keep completed entries for follow-ups. Progress, decisions, blockers and check results belong in `execution.md` and `report.md`. Routine progress requires no change to `work.md`.

After an interruption or before routing a follow-up, read the index and confirm the session and workspace still exist. A session reference alone does not establish that an orchestrator is running. If a path is stale, locate the original work before proceeding.

**Completion Criteria**: Each authorized assignment has an entry and an owner with the context it needs, or the caller knows what prevents it from starting.

### Step 3: Keep the caller informed

The orchestrator may return detailed questions, findings, and progress. Decide what the caller needs to know and present it clearly. The goal is a high-signal conversation, not a transcript of execution.

**Keep progress updates selective.** Do not relay every orchestrator update, worker completion, intermediate failure, or check. During longer work, an occasional brief update can reassure the caller that work is progressing or mark a meaningful change in direction. Combine related activity into the outcome, not a list of tasks. If there is nothing useful to add, stay quiet. Always answer when the caller asks for status.

**Surface important issues promptly.** Interrupt when a decision or authorization is needed, a significant blocker or material risk needs timely attention, or the agreed scope may need to change. Make clear what the caller needs to do and whether work can continue in the meantime.

**Consider the whole conversation.** Combine related updates across assignments. Name the assignment whenever you ask for input and route each answer to the right orchestrator.

**Keep pending requests visible.** While any request for input remains unresolved, hold routine updates and completion messages from all assignments, including finished review links and optional walkthrough offers. Let independent work continue. Surface other decisions that need the caller, answer direct questions and flag risks that cannot safely wait. Once all requests are resolved, summarize results that still matter and include the held review links.

**Make each message easy to act on.** Lead with what changed for the caller, the decision needed, or the result. Use direct language and include only the context needed to understand it. For decisions, explain the options and recommendation when there is one. Preserve material risks, approval requirements, and inconclusive checks. Keep detailed evidence available in the report or on request. Use a visual when it makes the information easier to understand. Do not make an unverified claim sound certain.

Pass the caller's answers and new instructions to the orchestrator without changing their meaning. Do not make the caller's decision on their behalf.

Do not relay routine worker launches, individual worker reports, or council discussion unless the caller asks. Do not suppress a material blocker or failed check merely to keep the conversation quiet.

If the caller asks for status, check the orchestrator's actual state. Do not assume it is running or complete.

**Completion Criteria**: The caller receives clear, relevant information and can make any required decisions. Their answers and instructions reach the orchestrator.

### Step 4: Relay walkthroughs

Only for a walkthrough. Skip this step for other tasks.

When the orchestrator uses `walkthrough-changes`, relay the complete walkthrough or its verified link in one response. The caller controls the pace. Never ask for confirmation between steps. Pass questions and feedback back to the same orchestrator session.

If that session is unavailable, say so and re-establish context before continuing. Do not claim the earlier session resumed.

**Completion Criteria**: The caller has the complete walkthrough in a format they can view. Feedback reaches the orchestrator.

### Step 5: Hand back the result

When an assignment finishes, follow Step 3's pending request rule before sending its handoff. Lead with the outcome and name the assignment. Include the review link where available, checks that matter, anything unresolved or unverified, where the work was left and any next action. Do not reproduce the execution log.

Do not call incomplete work complete. If the orchestrator failed, stopped, or did not return a result, say so.

**Completion Criteria**: The caller understands the outcome, the evidence, and any remaining action or gap.

## Things to keep in mind

* **The orchestrator owns the work**: Do not duplicate its implementation or silently take over when delegation is unavailable.
* **The caller owns their decisions**: Surface questions that need their authority and relay their answers faithfully.
* **Make messages easy to act on**: Use plain language. For a decision, explain what needs to be decided, why it matters, the options, and the recommendation when there is one.
* **Use visuals when they help**: Choose a small table, code sketch, or diagram when it makes an issue easier to understand. Do not add a visual merely for decoration.
* **Be honest about gaps**: A missing result, failed check, unavailable model, or unknown status is not a pass.
* **The harness controls its display**: You can control what you relay, but do not promise to hide notifications the harness displays.
