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

Before building anything, step back from the source material and think about how you would teach this change to another engineer.

Imagine you have a whiteboard, a pen and the ability to animate anything you draw. What would you draw? What would you demonstrate? What would you want the reader to discover as they progress?

Identify:

- The central concept the reader needs to understand.
- The objects, relationships and interactions that make it understandable.
- What happens today and where the problem occurs.
- What changes and why those changes solve the problem.
- What the reader should see happening at each stage.

Consider multiple visual approaches before choosing the one that communicates the change most clearly. Make this decision independently without requesting approval.

Design the explanation from first principles. The structure of the source document should not dictate the structure of the walkthrough.

Where appropriate, maintain a continuous visual scene across steps. Introduce, transform, move or remove elements as the explanation progresses. Preserve the reader's spatial understanding and let them observe the consequences of each change.

Give each step one idea. Cover the reasoning behind important decisions, material trade-offs, risks, boundaries, open questions and verification.

**Completion criteria:** You have a coherent visual narrative that communicates the entire change, with a clear purpose for every step.

## 4. Visual design and interaction

Create a thoughtfully designed, interactive visual explanation specific to the subject.

The visualization should carry the explanation. Use concise language to provide context, clarification and technical precision.

### T3 Code

When working in T3 Code, check how the current client renders HTML before designing the walkthrough. Read the agent instructions and design system guidance supplied by T3 Code, including the descriptions and input schemas for `html_preview` and `html_render` when available. Follow the active renderer’s rules for layout, sizing, theme variables, assets and sandbox behavior. If anything is unclear, consult the [visual replies documentation](https://t3.codes/docs/html-renders) and the renderer source for the installed version when available.

Use `html_preview` when available to check the walkthrough at phone and conversation widths in light and dark modes. Inspect the screenshots, measured height, console messages and missing assets. Fix issues and preview again before publishing with `html_render`. If inline rendering is unavailable, follow section 7.

### Illustration and animation

Draw the system and demonstrate how it behaves. Show relationships, interactions, decisions, transformations and changes in state.

Use the full capabilities of HTML, CSS, SVG, Canvas and JavaScript where appropriate. Exercise creative judgment when choosing how to represent the subject.

Use motion deliberately. Animate meaningful transitions so the reader can observe what happens, understand why it happens and follow the consequences.

### Visual craftsmanship

Establish a coherent visual language appropriate to the subject. Give careful consideration to composition, typography, spacing, scale, color, contrast and visual hierarchy.

Choose typefaces that suit the subject. Use complementary styles to distinguish headings, explanations and code. Avoid repeating the same font pairing across walkthroughs.

Make it immediately apparent where the reader should look and what has changed. Give the primary illustration sufficient space and adapt the composition to the available screen.

Avoid:

- Generic dashboards and collections of text cards.
- Excessive containers, badges, pills and decorative elements.
- Statistics presented as decoration.
- Repetitive slide layouts that ignore the subject.
- Walls of text or styled reproductions of the source document.
- Animation that serves no explanatory purpose.
- Unnecessary visual complexity.

Every element should contribute to understanding.

### Interaction

Allow the reader to progress at their own pace. Provide clear navigation, progress, Back and Replay controls. Introduce additional interactions when experimenting, exploring or manipulating the visualization helps explain an idea.

Keep the experience intuitive. The reader should never need to learn how to operate the walkthrough before understanding its content.

### Implementation

Deliver a single HTML file that opens without sibling files or a build step. Put custom CSS in `<style>` and vanilla JavaScript in `<script>`. Use inline SVG for icons and embed other artwork.

Allow only these two external dependencies, loaded over HTTPS from `cdn.jsdelivr.net/npm/` with exact package versions:

- **Tailwind CSS:** Use `@tailwindcss/browser` for layout, spacing and responsive styling.
- **Typography:** Load stylesheets and font files from `@fontsource` or `@fontsource-variable`. Verify each font is licensed under SIL OFL 1.1, MIT or Apache 2.0. Choose freely within those licenses.

Retain required license notices. Do not load Google Fonts, other scripts, icon libraries or remote assets. Make no other network requests. Keep the explanation readable and navigation usable if the CDN is unavailable.

Design for mobile and desktop. Adapt the composition to make effective use of each screen size. Support touch, keyboard navigation and reduced motion.

**Completion criteria:** The walkthrough feels purposefully illustrated, visually coherent and easy to explore. The reader can understand the central concept primarily through the visuals.

## 5. Architecture and source code exploration

Offer a collapsed **Where this happens in code** section at each relevant step.

The reader should be able to move naturally from a high-level conceptual understanding to the lowest relevant implementation detail.

### Architecture

Construct an interactive architectural drawing grounded in the actual codebase.

Show:

- Where execution begins.
- The relevant components and their responsibilities.
- How those components communicate.
- Where information originates, travels and changes.
- Which components are being introduced, modified or removed.
- How the current step fits into the wider system.

Highlight the relevant execution path and preserve architectural orientation between steps.

A collection of selectable filenames, buttons or code excerpts alone does not constitute an architecture visualization.

### Exploring the implementation

Allow the reader to select individual components and inspect their responsibilities, relationships and relevant implementation.

Connect the visual explanation directly to the code. Explain what each significant change accomplishes, why it is necessary and how it contributes to the overall solution.

Where useful, demonstrate execution, changing values, function calls and before-and-after behavior alongside the source.

### Source presentation

Use short, accurately formatted code excerpts with:

- Repository paths and method names.
- Line numbers and revisions where available.
- Language-appropriate syntax highlighting.
- Emphasis on the relevant expressions.
- Clear distinctions between existing, proposed and removed code.

Preserve indentation and wrap long lines cleanly. Label simulations, pseudocode and proposed implementations explicitly.

**Completion criteria:** The reader can understand the overall architecture, locate the proposed changes within it and trace each important behavior to its implementation.

## 6. Quality and verification

Review the completed walkthrough from the perspective of someone unfamiliar with the change.

Inspect the rendered result rather than relying on the generated source alone.

### Visual review

Critically evaluate the walkthrough against the following questions:

- **Visual communication:** If the explanatory paragraphs were hidden, would the visuals still communicate the central idea?
- **Originality:** Does the visualization feel designed specifically for this problem?
- **Clarity:** Is it immediately obvious where to look and what is happening?
- **Continuity:** Can the reader follow the subject as it changes?
- **Motion:** Does each animation improve understanding?
- **Architecture:** Can the reader see how the relevant components relate to one another?
- **Technical depth:** Can the reader connect the explanation to the implementation?
- **Restraint:** Can anything be removed without losing understanding?
- **Craftsmanship:** Does the result demonstrate deliberate visual design?
- **Completeness:** Will the reader understand what is changing, why and how?

If the walkthrough falls short, reconsider the visual approach, redesign the affected sections and inspect the result again.

### Technical accuracy

Check the walkthrough against the plan, source code and verification evidence. Verify architectural relationships, examples, values, filenames and highlighted expressions.

Clearly distinguish observed behavior, proposed behavior, simulations and unverified outcomes.

### Runtime verification

Open the HTML independently at mobile and desktop widths. Check that the intended styles and fonts render and that every network request matches the package and version rules above. Reload with the CDN blocked and the cache disabled to check readability and navigation.

Exercise all navigation, animations, interactive elements, architecture exploration and expanded source code.

Check readability, clipping, visual hierarchy, touch targets, keyboard accessibility, reduced motion and script errors.

Correct issues and repeat the checks. Disclose anything you could not verify.

**Completion criteria:** The walkthrough meets the visual and technical quality requirements, accurately communicates the change and works on the intended client.

## 7. Delivery across clients

Check what the current client can display. Prefer an inline interactive render. Otherwise use a browser preview or a verified private link the reader can reach. Use an authorized connection, serve only the intended artifact and state when access expires. Never publish private source or open a public tunnel.

If interaction is unavailable, deliver the full sequence of annotated visuals in one response, with architecture and source details below. Use compact text diagrams if needed.

Share the complete walkthrough once, with a short takeaway and the plan path or commit. Never ask for confirmation between steps.

**Completion criteria:** The reader can access the entire walkthrough from their device.

## 8. Feedback and iteration

Address feedback at the relevant step. If the explanation missed the point, reconsider what the reader needs to see. Preserve the parts that worked. When the source changes, update affected visuals, excerpts and claims, then repeat the relevant checks.

When working through another agent, return the artifact and feedback through that agent. Return to the invoking workflow when finished. A walkthrough never grants approval to implement a plan.

**Completion criteria:** The walkthrough reflects the latest source and feedback. Approval remains an explicit decision for the user.
