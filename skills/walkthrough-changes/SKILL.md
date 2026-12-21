---
name: walkthrough-changes
description: "Create an interactive visual walkthrough of a plan or completed change. Explain what changes, why it matters and how it fits into the code. Let the reader explore the architecture and source at their own pace."
---

# Walkthrough changes

## 1. Purpose and principles

Explain the work as you would to a colleague at a whiteboard. The reader should be able to explain the change, the reasoning behind it and its consequences without reading the plan first.

Use this skill directly, from `plan-changes` before approval or from `execute-changes` after handoff. Keep the Markdown plan as the source of truth. Create a separate walkthrough and leave the plan and application code untouched.

## 2. Understand the change

Read the full plan or diff, relevant implementation and verification evidence. For completed work, compare the old and new revisions. Trace the path from the entry point to the result the reader cares about.

Identify where the current behavior falls short, why the chosen approach addresses it, what stays the same and how to check the result. Distinguish observed facts, proposals, assumptions and open decisions.

**Completion criteria:** You can state the change in one sentence and support each claim with evidence.

## 3. Design the visual narrative

Start with the question the reader needs answered. Decide what they need to see to understand it. Choose the visual approach, order and number of steps that best explain this particular change.

Give each step one idea. Carry familiar elements forward so the reader can see what changed and why. Show the reasoning behind important decisions, including trade-offs that affected the choice. Cover material risks, boundaries, open questions and how success will be verified.

Use the plan to check coverage. Let the explanation follow the reader’s train of thought.

**Completion criteria:** The main walkthrough explains the whole decision even if the reader never opens the technical details.

## 4. Visual design and interaction

Prefer interactive HTML. Deliver it as a single self-contained file. Put CSS in `<style>` and JavaScript in `<script>`. Inline SVG and embed any other required assets so the walkthrough works without sibling files, a build step or network requests.

Give the visual most of the space. Use a short heading and a sentence or two to direct attention to what matters. Animate transitions when motion makes cause and effect clearer.

Design for a phone first. Keep navigation stable, show progress and let the reader go back, advance and replay. Label actions by what they do. Support touch, keyboard navigation and reduced motion. Use labels alongside color.

**Completion criteria:** The reader can follow the change at their own pace and revisit any step without losing context.

## 5. Architecture and source code exploration

Offer a collapsed **Where this happens in code** section at each relevant step. Start with a small, consistent map showing the entry point, affected component, dependencies and downstream result. Highlight where the current step fits.

Let the reader select a component to see its responsibility and the code behind it. Explain how the highlighted lines produce the behavior above. Show the existing and proposed paths together when the difference matters.

Use short, syntax-highlighted excerpts with paths, methods, line numbers and revisions where available. Preserve indentation and wrap long lines cleanly. Label proposed code, pseudocode and simulations. For unwritten code, show the planned location and contract.

**Completion criteria:** The reader can trace a visible change to the responsible code and return to the same step.

## 6. Quality and verification

Check the walkthrough against the plan, source and evidence. Verify the architecture, values, examples and highlighted lines. Make clear what was tested, what was simulated and what remains unknown.

For HTML, open the file on its own with network access disabled and check that the visuals and controls work. Render at phone and desktop widths. Inspect screenshots and exercise navigation, architecture exploration and expanded code. Check readability, clipping, touch targets, keyboard access, reduced motion and script errors. Fix issues and repeat. Disclose any checks you could not perform.

**Completion criteria:** The explanation is accurate, the visuals carry the reasoning and the controls work on the intended client.

## 7. Delivery across clients

Check what the current client can display. Prefer an inline interactive render. Otherwise use a browser preview or a verified private link the reader can reach. Use an authorized connection, serve only the intended artifact and state when access expires. Never publish private source or open a public tunnel.

If interaction is unavailable, deliver the full sequence of annotated visuals in one response, with architecture and source details below. Use compact text diagrams if needed.

Share the complete walkthrough once, with a short takeaway and the plan path or commit. Never ask for confirmation between steps.

**Completion criteria:** The reader can access the entire walkthrough from their device.

## 8. Feedback and iteration

Address feedback at the relevant step. If the explanation missed the point, reconsider what the reader needs to see. Preserve the parts that worked. When the source changes, update affected visuals, excerpts and claims, then repeat the relevant checks.

When working through another agent, return the artifact and feedback through that agent. Return to the invoking workflow when finished. A walkthrough never grants approval to implement a plan.

**Completion criteria:** The walkthrough reflects the latest source and feedback. Approval remains an explicit decision for the user.
