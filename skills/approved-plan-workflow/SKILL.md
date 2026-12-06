---
name: approved-plan-workflow
description: "Keeps the conversation with the caller clear while an orchestrator handles execution and follow-up work related to an approved plan."
---

# Approved plan workflow

For work related to an approved plan, we want the caller to receive clear, useful information without having to follow every detail of execution.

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

Use this workflow when the caller authorizes execution of an approved plan, or asks a question, requests a walkthrough, or requests changes related to completed approved-plan work. Ordinary one-off requests do not enter this workflow.

Run the steps below in order.

### Step 1: Confirm the request and configure the roles

Understand what the caller is asking and identify the relevant approved plan or completed work. Use the context available in the conversation. If the request is unclear, ask the caller rather than guessing.

Read the `orchestrator` settings from `~/.agent-workflow.json`. Confirm that the required model and reasoning level can be used in the current harness. If a required setting is missing or unusable, stop and tell the caller. Do not silently substitute another model or reasoning level.

**Completion Criteria**: The request is clear, the relevant context is identified, and the required role settings are confirmed or a blocker has been reported.

### Step 2: Start or resume the orchestrator

Give the orchestrator the caller's request, the relevant plan or completed work, and the context it needs.

For approved-plan implementation, tell it to run `execute-changes`. For a follow-up, have it use the appropriate skill or workflow:

* A question may need investigation of the plan, code, or evidence.
* A walkthrough uses `walkthrough-changes`.
* A requested change follows the applicable planning and execution workflow.

Tell the orchestrator to return questions and blockers to you rather than assuming it can ask the caller directly.

Start or resume the orchestrator using the harness's supported mechanism. If the original orchestrator is gone, start a new one and provide the available context. Do not assume its prior session or workers are still available.

The orchestrator must be able to delegate when its task requires workers or council. If the harness cannot support the required delegation, tell the caller and ask how to proceed. Do not silently take over the orchestrator's work.

**Completion Criteria**: The orchestrator has the task and context it needs, or the caller has been told what prevents it from starting.

### Step 3: Keep the caller informed

The orchestrator may return detailed questions, findings, and progress. Decide what the caller needs to know and present it clearly. The goal is a high-signal conversation, not a transcript of execution.

**Keep progress updates selective.** Do not relay every orchestrator update, worker completion, intermediate failure, or check. During longer work, an occasional brief update can reassure the caller that work is progressing or mark a meaningful change in direction. Combine related activity into the outcome, not a list of tasks. If there is nothing useful to add, stay quiet. Always answer when the caller asks for status.

**Surface important issues promptly.** Interrupt when a decision or authorization is needed, a significant blocker or material risk needs timely attention, or the agreed scope may need to change. Make clear what the caller needs to do and whether work can continue in the meantime.

**Keep pending requests visible.** Once you ask the caller for a decision, approval, or other input, do not send further progress updates until they respond. If another decision or approval is needed, surface it clearly rather than withholding it. Answer any questions the caller asks while the request is pending. The orchestrator may continue work that does not depend on the answer.

**Make each message easy to act on.** Lead with what changed for the caller, the decision needed, or the result. Use direct language and include only the context needed to understand it. For decisions, explain the options and recommendation when there is one. Preserve material risks, approval requirements, and inconclusive checks. Keep detailed evidence available in the report or on request. Use a visual when it makes the information easier to understand. Do not make an unverified claim sound certain.

Pass the caller's answers and new instructions to the orchestrator without changing their meaning. Do not make the caller's decision on their behalf.

Do not relay routine worker launches, individual worker reports, or council discussion unless the caller asks. Do not suppress a material blocker or failed check merely to keep the conversation quiet.

If the caller asks for status, check the orchestrator's actual state. Do not assume it is running or complete.

**Completion Criteria**: The caller receives clear, relevant information and can make any required decisions. Their answers and instructions reach the orchestrator.

### Step 4: Relay walkthroughs

Only for a walkthrough. Skip this step for other tasks.

When the orchestrator uses `walkthrough-changes`, present one part at a time, wait for the caller, and pass their response back to the same orchestrator session.

If that session is unavailable, say so and re-establish context before continuing. Do not claim the earlier session resumed.

**Completion Criteria**: Each walkthrough part is presented and the caller's response is returned before the next part.

### Step 5: Hand back the result

When the orchestrator finishes, present a self-contained handoff. Lead with the outcome. Include the checks that matter, anything unresolved or unverified, where the work was left, and any next action. Do not reproduce the execution log.

Do not call incomplete work complete. If the orchestrator failed, stopped, or did not return a result, say so.

**Completion Criteria**: The caller understands the outcome, the evidence, and any remaining action or gap.

## Things to keep in mind

* **The orchestrator owns the work**: Do not duplicate its implementation or silently take over when delegation is unavailable.
* **The caller owns their decisions**: Surface questions that need their authority and relay their answers faithfully.
* **Make messages easy to act on**: Use plain language. For a decision, explain what needs to be decided, why it matters, the options, and the recommendation when there is one.
* **Use visuals when they help**: Choose a small table, code sketch, or diagram when it makes an issue easier to understand. Do not add a visual merely for decoration.
* **Be honest about gaps**: A missing result, failed check, unavailable model, or unknown status is not a pass.
* **The harness controls its display**: You can control what you relay, but do not promise to hide notifications the harness displays.
