---
name: plan-changes
description: "Plans a code change before implementation. Use this at the start of any non-trivial change, when the user says \"before we start\", \"no coding yet\" or \"write a plan\", or asks to understand how something works before making a change. Establish the workspace first. For UI design decisions, explore disposable prototypes with the user before the written interview. Save a Markdown plan in the repo covering the current and proposed approaches, files and methods, implementation steps and checks, the approved visual proposal for browser-visible changes, and open questions. Wait for explicit authorization before implementation."
---

# Plan changes

For any non-trivial change, we want to lead with a planning phase which results in a written artifact and a hard stop for the user's express permission to continue. The urge to start implementing right away as soon as you understand the task is exactly what this skill overrides.

This is a pre-change workflow. It is different from a post-change workflow. With this skill, we are producing a plan before implementing the change, not auditing/reviewing the diff after.

**Terminology**: Throughout this skill, the **caller** is the party invoking the skill. The caller may be the human user directly, or another agent acting on the user's behalf.

Think and act like an owner of the codebase, not a drive-by contributor. Understand the surrounding system, its conventions, and the long-term consequences of the proposed change. Keep that ownership within the caller's requested scope.

## Workflow

**Asking the user**: Whenever you need input, feedback or approval, use the harness's question tool if available. Ask in plain text if the tool is unavailable or cannot deliver the question. This applies throughout planning, including workspace choices, design rounds and final approval. If working for another agent, return questions through the caller so only the main agent prompts the user.

Run these steps in order. Do not begin implementing the change until the user has approved the plan and authorized execution.

During planning you may write disposable UI prototypes to help you and the user reach a shared understanding of the design. Keep these isolated from the implementation. Use mock data and avoid real side effects.

### Step 1: Establish the workspace

Before familiarizing yourself with the codebase, establish which version of it we are planning the change against. We want the decisions we make with the user to reflect the current state of the codebase and give other agents working on the same project room to work independently.

Ask the user which remote branch or local branch to treat as upstream. Do not assume a remote or branch. If the user has already specified one, use it.

Check `git worktree list` against the current repo root and inspect the branch and `git status --short`.

* If you are already in a separate worktree, tell the user which worktree and branch you are on. Ask whether to use it or create a new one, unless they have already told you.
* Otherwise, create a separate worktree unless the user instructs you not to.

Fetch the selected remote before creating or updating the worktree. For a local branch, use its current local state. When creating a new worktree, give it its own working branch based on the selected upstream.

If you are reusing a workspace, check how it differs from upstream. Fast-forward where safe. Preserve existing changes and never overwrite or silently rewrite them. If the branches have diverged or bringing the workspace up to date risks existing work, discuss it with the user before proceeding.

Carry out all subsequent exploration, prototyping, planning and implementation in the established workspace. Record the selected upstream, starting commit, working branch and worktree location in the plan.

**Completion Criteria**: You have confirmed the upstream and are working in the agreed workspace against the current version of the codebase.

### Step 2a: Explore the UI

Only for a change where there are meaningful UI or interaction decisions to be made. If you are fixing a known visual defect, changing some copy or making a similarly well-defined change, skip this step.

It is often difficult for the user to articulate exactly what they want an interface to look and feel like without first seeing and interacting with it. We want to reach a shared understanding by showing them different designs and iterating on their feedback.

Do not make the user sit through a series of questions about the UI before showing them anything. Understand the intent behind the change, familiarize yourself with the relevant parts of the application and start putting together designs. Only ask questions upfront if the answers are necessary to make a useful first proposal.

#### How to share the designs

Ask the user how they would like to review the designs. If they have already expressed a preference, use it. They can switch at any point.

* **Interactive preview**: Start a development server so the user can open the application and interact with the different designs themselves.
* **Screenshots and recordings**: Show the user the designs and record the interactions so they can review them without access to the development environment.

For an interactive preview:

* Read the dev command and auth steps from the project's docs. Start the server without blocking the conversation. Use Herdr when a persistent terminal fits.
* Check that the preview works and give the user a reachable URL. On a remote machine, give them a copyable SSH port-forwarding command with the actual host and ports and the local URL to open. Ask for any connection details you cannot determine.
* Keep the preview running as you iterate. Where practical, let the user switch between designs themselves. Stop the server after the user finishes reviewing the designs unless they ask you to leave it running.

For screenshots and recordings:

* Capture the rendered designs at the relevant viewport sizes. Record short videos of interactions where a screenshot would not adequately communicate how something works.
* Share the actual screenshots and recordings in a way the user can access them.

#### Building the prototypes

Find the closest existing screens and components in the codebase. Build the prototypes using the application's framework, component library and styling tools. Reuse its typography, colors, spacing, icons and layout primitives where applicable.

Use a temporary route, component playground or another isolated environment where you can render the application's actual components. Use representative mock data and make the relevant interactions functional so the user can get a feel for how the design works.

Do not build a standalone HTML approximation of the project's design system when you have access to the real thing. If you cannot use the project's UI tooling, explain why and agree on an alternative with the user.

#### Iterating on the designs

Think of this as exploring a design tree. Start with a broad selection of designs and progressively narrow the design space as you understand what the user likes and dislikes.

* **Explore**: Typically show 3-5 meaningfully different designs, depending on the size of the change. Explore different layouts, information hierarchies, navigation patterns and ways of interacting with the feature. Changing the color or spacing of the same design does not constitute a different design.
* **Refine**: Explore variations of the designs the user preferred. They may like aspects of several designs. Combine them and explore what that looks like. As decisions are made, explore the smaller decisions which hang off them.
* **Polish**: Once the user is happy with the overall direction, work through the finer details of the design. Consider spacing, typography, visual hierarchy, responsive behavior and interactions.

For example:

```text
Initial designs           A    B    C    D    E
                               │    │
                               └─┬──┘
Variations combining B and C     BC1   BC2   BC3
                                        │
Variations of BC2                    BC2a  BC2b
```

Present the designs together so the user can compare them. Give each a short, stable name or identifier. Keep the explanation brief. Find out what the user likes, dislikes and wants to explore further. Wait for their feedback before starting the next round.

There is no fixed number of rounds. The user may want to explore several variations, revisit an earlier design or discard everything you have presented and explore a different direction entirely.

#### How much time to spend on a prototype

Spend only as much time on a prototype as is necessary to make the decision at hand. There is little value in perfecting a design the user may discard as soon as they see it.

* Get a range of representative designs in front of the user quickly.
* Check that the designs render correctly and the interactions you are demonstrating work.
* Do not exhaustively work through every state, edge case or viewport, run the full verification suite or wait for council feedback before showing the initial designs.

As you and the user narrow the design space, spend more time on the details and completeness of the designs you are exploring.

**Completion Criteria**: You and the user have settled on a design direction to progress with. There may still be finer details and questions about behavior to work through.

### Step 2b: Reach a shared understanding

This is where you build a full end-to-end understanding and mental model of the following:

* Any reference documents/links/artifacts that the user has given you.
* The intent behind the change that the user is planning.
* If applicable, the designs you explored in Step 2a and the decisions you reached together.
* If applicable: The relevant parts of the codebase(s) which may be part of this change. You are expected to start at the relevant entry points, then dive deeper to build a complete understanding of the following:

  * How is the current codebase architected/structured?
  * What are the codebase's conventions?
  * The existing codepath(s) which this change will start from, or interact with.
  * If applicable: The closest existing example present in the codebase to follow.
  * Any shared code, utils, or types which this change will interact with / touch / or change.

Do not ask the user to repeat decisions they have already made through the designs. Focus on outstanding behavior, business rules and technical constraints. Where a question is better answered visually, return to the prototype and show the user the alternatives.

Interview the user about the remaining decisions until you reach a shared understanding. Map this as a design tree: Every decision branches into the decisions that hang off it.

The tree needs to be worked in rounds. The frontier is every decision whose prerequisites are already aligned on: the questions you can ask now without guessing the answers you have not heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Group the round in one prompt where supported. Give each decision its own question and mark the recommended answer. If asking in plain text, format a round like this:

```text
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Each round the user answers reshapes the tree. Settled decisions push the frontier outward and unblock questions which depend on them. Recompute the frontier and ask the next round. A question whose answer depends on an unanswered question still open in this round belongs to a later round, not this one.

Finding facts is your job, never the user's. When a frontier question needs a fact, dispatch a sub-agent to find it. Do not ask the user anything which you could look up yourself. Do not block on your exploration: a running exploration is an unsettled prerequisite, so only the questions which are downstream of it need to wait for the sub-agent to report. You can ask the rest of the frontier now. The decisions are the user's. Put each of them to the user and wait for their answer.

**Completion Criteria**: The frontier is empty: every branch of the design tree has been visited, and nothing is left assumed. Do not progress until the user has confirmed that you have reached a shared understanding.

### Step 3: Find the smallest design

Before scoping, find the smallest design that satisfies the intent.

* State the change in one sentence: "Given ___, do ___."
* Separate what the requirement demands from what you are choosing to add. Every new table, service, layer, state, or abstraction needs a requirement behind it, not "it might be useful."
* Put the essential-vs-added split to the user directly. Useful probe: "if we deleted X and inlined it into Y, what would we lose?"
* If the design keeps growing while you explore, stop and question the requirement. Prefer the smallest change that could work.
* Prefer extending the pattern the codebase already uses. If a new concept does not fit an existing pattern, say why.
* If the design has drifted from the intent, for example new tables, services, or layers the requirement never asked for, say so and propose resetting to the smaller design rather than patching the drift.
* Name the files or concepts the change will add or reshape, and the purpose each one owns. Put that structure to the user and confirm it fits the existing architecture before drafting. If a new file does not fit an existing pattern (a domain, layer, or module), say so and justify it.

For the full architecture heuristics behind this (deletion test, fewest concepts, ownership, state), see the `review-changes` skill.

**Completion Criteria**: You can name the smallest design, and every concept beyond it is justified by a requirement rather than a preference.

### Step 4: Scope the change

Simply/clearly the specific scope in 1-2 sentences: What are the entry point(s)?, what are the methods which we will be creating/modifying?, or what is the specific set of features which this plan will cover?. Just saying that the scope is "the whole feature" is too broad, we need to narrow it to specifics.

**Completion Criteria**: The scope is a well defined and grounded. It is expected that the we can describe the scope as a 1-3 word "scope summary", and that summary would be specific and meaningful.

### Step 5: Align on the UI

Only for a change that touches a browser-visible surface. If that is unclear, ask the user.

If you explored the UI in Step 2a, pick up from the design you settled on together. Work through the remaining details so we can accurately describe what we are going to build and how it should behave.

If the change did not warrant exploring different designs, put together a single visual proposal which reflects the change. Follow the guidance in Step 2a for building and sharing the prototype.

* Work through the remaining visual and interaction decisions with the user. Consider the relevant viewport sizes and accessibility requirements.
* Cover the state families that apply: data, interaction, form, content, system, and recovery. A missing state becomes part of the spec. Write the behavior as a short list. Add a Mermaid state diagram only when the flow branches.
* Use the `council` skill in advise mode. Follow its roster and readiness checks and give it the selected design, interaction spec and the decision it should inform. Consider its feedback using your own judgment. Discuss any finding which would change an agreed decision with the user before proceeding.

We want council to advise on the design we intend to build. There is no need to have council review every design we explored along the way or every revision the user requests.

Present the final proposal using the user's preferred review method. Where a walkthrough would help explain the design or behavior, offer to use `walkthrough-changes`.

Get explicit approval for the proposal on its own. Approving the design is not approving the plan, and finishing the walkthrough is not approval either.

Preserve the approved visual references and interaction spec for the plan's **Visual proposal** section. The prototype is throwaway. It never becomes the production implementation. Keep it out of the implementation diff.

**Completion Criteria**: For a browser-visible change, the visual proposal and behavior have been approved and recorded, or the change is confirmed to have no browser-visible surface. Someone who was not part of the discussion can understand what to build.

### Step 6: Draft the plan

After the user and you have aligned on the direction, and before writing the final plan, use the `council` skill in advise mode. Follow its roster and readiness checks and give it the agreed direction and the decision it should inform. Consider its findings yourself. If a finding would change the agreed direction, discuss it with the user before proceeding. The council does not approve the plan or make the decision for the user.

Fill every section of the plan template below. Do not code. Save your plan as a single Markdown file in the repo/folder you are working in named `<SCOPE_SUMMARY>_PLAN.md`.

Your north star here is to create a proposal which is easy for a human to follow, with clear visual separation and hierarchy. Structure it with headings, distinct sections, and whitespace so it can be understood at a glance, even when it is long. Avoid dense, unstructured walls of text.

Write the plan in GitHub-flavored Markdown. Keep it easy to read on a phone and desktop, with short headings, scannable lists, narrow tables, and diagrams that fit a single column. Use the file tree and diagram guidance in **Plan presentation** below.

Each implementation step needs a check that says how we will know it is done. Fill the **Verification setup** section and give every step in the **Implementation order** a **Check** block. Use the `verification-contract` skill for the format and rules. If a check cannot be run, name the gap for the user to resolve rather than inventing a pass condition.

**Completion Criteria**: The draft plan is saved as expected, and every implementation step has a filled Check block or is explicitly flagged as a verification gap.

### Step 7: Wait on user review/approval

After saving the plan, ask whether the user wants a walkthrough before reviewing it. If they say yes, use the `walkthrough-changes` skill and follow it instead of dumping the whole plan into the conversation. When the walkthrough ends, show the plan path and return here to wait for approval. If they say no, present the plan and wait as usual. This is optional, so ask rather than assuming.

A walkthrough is not approval. Finishing the walkthrough does not start implementation. Only explicit authorization to execute moves the work into implementation.

When the caller authorizes execution, use the `approved-plan-workflow` skill with the plan path and established workspace.

**Completion Criteria**: The caller has been walked through the plan or given the chance to skip it, and explicit authorization to execute has been received before implementation begins.

## Plan template (in-body reference)

Note that it is expected that you populate/fill in each section. This is the aligned-on shape, and it's expected that it is kept consistent run to run.

* **Background**: A brief overview of the changes, and intent behind those changes, as you understand them.
* **Workspace and upstream**: Record the worktree path, working branch, starting commit and selected upstream from Step 1. Include checks for upstream changes before implementation and again before final review. Resolve material differences with the caller and rerun affected checks after integration.
* **Smallest design**: The change in one sentence, then what the requirement demands versus what you are choosing to add. Make the essential-versus-added split explicit so scope cannot quietly grow.
* **Context / How does the current approach work today**: This section acts as an easy-to-digest summary which establishes the baseline, from which your proposed changes will be framed against.
* **Proposed approach**: The changes you are proposing, framed against how the current approach works today. Use the diagrams and visuals in **Plan presentation** below. For anything with a public contract (an API, a client, a domain method), show the input and output shapes as short pseudocode, and use typed interfaces for the core logic.
* **Visual proposal**: For a browser-visible change, the approved design and interaction spec from Step 5. Include:
  * Screenshots of the approved design at the relevant viewport sizes.
  * Recordings of interactions where a screenshot would not adequately describe the behavior.
  * The agreed states and how the UI should behave in each of them.
  * The existing components and design system conventions we expect to reuse.
  * The live preview URL when there is one.

  The plan needs to stand on its own without the original conversation or a running prototype. Link to saved references. There is no need to include discarded alternatives.
* **Files and methods to change**: Show the change as a directory tree with inline descriptions, not a flat table or list. Group files under their real directories so the structure is obvious. Mark each entry as added, modified, or removed, and give each file a short inline description of its purpose and what it contains. See **Plan presentation** below.
* **Verification setup**: How to start the system, tell when it is ready, use the feature, save the results, and stop what was started. Use the repo's docs (AGENTS.md, Makefile, README), not guesses. Write `n/a: <reason>` for a field that does not apply.
* **Implementation order**: A set of sequenced implementation steps, each with a **Check** block (Expected, Command, Setup, Failure). The goal of a given step is to ensure that the associated changes are easy to review and read.
* **Verification**: The check that shows each step is done. Tests are one kind of check, not the only kind. The format and rules live in the `verification-contract` skill. Changes that affect running services or stored data need a live check. Name any gaps rather than inventing a pass condition.
* **Non-goals / out of scope**: What this plan deliberately excludes, so the boundaries are explicit.
* **Operations / rollout**: For changes to a deployed system, the env vars, secrets, service settings, and deploy order required. Include anything that has to be configured outside the code.
* **Open Questions**: Anything that will need the user's input in order to progress.

## Plan presentation

Use the following layout and visuals to make the plan easy to scan and understand.

### Files and methods tree

The "Files and methods to change" section uses a directory tree with inline descriptions, for example:

```text
src/
├── domains/
│   └── company-generation/          [new]
│       ├── index.ts                 barrel export
│       └── company-generation.ts    CompanyGenerationDomain. One source at a time:
│                                    load baseline, update and add per source, resolve
│                                    logos via the image service, write the diffs.
├── api/
│   └── image-service/               [new]
│       ├── entrypoint.ts            Hono app on :3003. Parses requests, calls the service.
│       └── company-image-service.ts Owns all sharp work: resolve, materialize, differ.
└── jobs/
    └── generate-company-toml.ts     [modified] now a thin adapter over the domain.
```

### Diagrams and visuals

Plans should communicate with more than prose. Pick whichever of these reads best for the content:

* A fenced code block with a short ASCII flow for a pipeline or a before/after sequence.
* A fenced code block with a directory tree for structure, or a nested list for dependencies.
* A Markdown table for before/after comparisons.
* A Mermaid diagram in a `mermaid` fence when a real graph reads better than text.
* Typed interfaces and short pseudocode in fenced code blocks for the core logic.

For Mermaid diagrams, use a fenced `mermaid` block:

````markdown
```mermaid
flowchart TD
  A[Start] --> B[Finish]
```
````

Prefer top-to-bottom diagrams over wide ones. Keep tables short and code blocks narrow so they are easy to read on a phone as well as a larger screen.

## Things to keep in mind

* **Show the user**: When a decision is better made by looking at something, build a prototype and show them. Do not ask them to describe in writing something they would find easier to communicate through visual feedback.
* **Keep the feedback loop short**: Spend time on a prototype in proportion to the decision it is helping the user make. Early on, prioritize exploring different ideas and getting them in front of the user quickly.
* **Resume from an existing plan**: For a change on an already-planned feature, read the existing plan/progress first rather than re-driving from scratch.
* **Persist the plan when asked, or to save your work**: Save your plan to the repo/folder you are working in so a later session can read it back and resume.
* **Reset rather than defend**: If an in-progress design has grown beyond the intent, be willing to discard it and re-plan the smaller shape. Do not patch drift to protect sunk work.
* **Revise the plan when scope shifts**: If the design or scope changes materially after approval (new components, persistence, or services), update the plan file and re-confirm with the user before continuing. Do not silently expand an approved plan.
* **Writing style**: This should not be thought of as a formal report, but instead as a mechanism to clearly and simply articulate the plan before getting sign-off from the user. Do not include em dashes (-), semicolons, or other overly formal punctuation. Your writing style and tone should reflect the way a person would normally speak.
* **Easy to digest**: A plan can be long, but it should never feel dense. Give it clear visual separation and hierarchy so a human can follow it at a glance: headings, distinct sections, whitespace, and a consistent structure. What to avoid is the unbroken block of text with no structure.
* **Set the verification here**: The executor should run the checks in the approved plan, not decide later what counts as done. Use the `verification-contract` skill for the format and rules.
* **Delegation**: For non-trivial research, exploration, or a code deep-dive, use the `delegate-work` skill for the brief and the report.
