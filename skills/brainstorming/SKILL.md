---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

# Brainstorming Ideas Into Designs

Help turn ideas into fully formed designs and specs through natural collaborative dialogue.

Start by understanding the current project context, then ask questions one at a time to refine the idea. Once you understand what you're building, present the design and get user approval.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Design"

Every project goes through this process. A todo list, a single-function utility, a config change — all of them. "Simple" projects are where unexamined assumptions cause the most wasted work. The design can be short (a few sentences for truly simple projects), but you MUST present it and get approval.

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Explore project context** — check files, docs, recent commits
2. **Offer the visual companion just-in-time** — NOT upfront. The first time a question would genuinely be clearer shown than described, offer it then (its own message); on approval its browser tab opens for you. If no visual question ever arises, never offer it. See the Visual Companion section below.
3. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
4. **Propose 2-3 approaches** — with trade-offs and your recommendation
5. **Present design** — in sections scaled to their complexity, get user approval after each section
6. **Write design doc** — save as a self-contained HTML file to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.html`, open it in the browser, and commit
7. **Spec self-review** — quick inline check for placeholders, contradictions, ambiguity, scope (see below)
8. **User reviews written spec** — ask user to review the spec file before proceeding
9. **Transition to implementation** — invoke writing-plans skill to create implementation plan

## Process Flow

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Spec self-review\n(fix inline)" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Spec self-review\n(fix inline)";
    "Spec self-review\n(fix inline)" -> "User reviews spec?";
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.

## The Process

**Understanding the idea:**

- Check out the current project state first (files, docs, recent commits)
- Before asking detailed questions, assess scope: if the request describes multiple independent subsystems (e.g., "build a platform with chat, file storage, billing, and analytics"), flag this immediately. Don't spend questions refining details of a project that needs to be decomposed first.
- If the project is too large for a single spec, help the user decompose into sub-projects: what are the independent pieces, how do they relate, what order should they be built? Then brainstorm the first sub-project through the normal design flow. Each sub-project gets its own spec → plan → implementation cycle.
- For appropriately-scoped projects, ask questions one at a time to refine the idea
- Prefer multiple choice questions when possible, but open-ended is fine too
- Only one question per message - if a topic needs more exploration, break it into multiple questions
- Focus on understanding: purpose, constraints, success criteria

**Exploring approaches:**

- Propose 2-3 different approaches with trade-offs
- Present options conversationally with your recommendation and reasoning
- Lead with your recommended option and explain why

**Presenting the design:**

- Once you believe you understand what you're building, present the design
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover the spec content, scaled to the task's complexity. Do not compress this into a thin summary; the written spec is the durable contract that later planning, implementation, and review will use.
  - **Background** — why this change exists and what current behavior, gap, user pain, or system limitation it addresses. Keep it factual: what is true today, what is missing, and why the change matters now.
  - **Requirements** — what must be true when the work is done. Group requirements into clear subsections. Each requirement must include the user-observable or system-observable **Behavior**: step-by-step what the user, client, daemon, API consumer, or downstream system experiences. Include edge cases only when they are real; omit an edge-case block instead of inventing placeholders. When edge cases matter, tag them briefly so planning and review can refer to them later (for example, *empty-title*, *network-fail*, *missing-token*).
  - **Out of scope** — a separate section between Requirements and Design Architecture. State what this explicitly does not change, including tempting adjacent fixes or later phases. Do not hide scope boundaries inside individual requirements.
  - **Design Architecture** — required for non-trivial changes: anything touching multiple components, introducing new boundaries, changing data flow, changing async/timing behavior, or creating a non-obvious dependency. Show the architecture visually using HTML: inline SVG, boxes-and-arrows, sequence diagrams, styled tables, or another single-file visual. The diagram must make clear which existing parts change, which parts are new, and which parts stay unchanged when that context matters. Use a sequence diagram when timing, request/response order, streaming, queueing, retries, or async handoff is essential; do not force one otherwise. Put detailed bullets behind `<details><summary>...</summary>...</details>` toggles so the top-level design stays scannable.
  - **Schema / Contracts** — required whenever a schema, interface, or external contract moves. Cover DB schema, API request/response shapes and status codes, result JSON, config/env vars, CLI flags, file formats, event payloads, queue records, or data processing input/output. Show before→after when useful. If there is no contract change and that fact matters, say it briefly.
  - **Testing** — what must be verified: user-visible behavior, system behavior, important edge cases, regression risk, and any manual/runtime checks. Write the WHAT, not a step-by-step HOW, unless an exact verification condition is part of the requirement.
  - **Tail sections only when they fit** — add prerequisites, deployment prep, rollout/operational checks, migration notes, changed-file summary, or manual follow-up only when the issue actually needs them. Do not add generic "supporting work" or speculative follow-up sections.
- **Low-confidence content uses yellow highlight.** Anything the user explicitly stated, the issue/ticket specified, or the existing code/data directly proves is high-confidence and should render normally. Anything you inferred, assumed, chose as a default, or filled in because the user/spec/code did not pin it down is low-confidence. Wrap low-confidence text in `<span style="background:#FCE8A6; color:#5A4A00;">...</span>` so the reviewer can check it first. Apply yellow from the first shared spec. Re-evaluate on every revision: once the user confirms it or a later source pins it down, remove the yellow highlight. If unsure whether something was agreed, treat it as low-confidence and highlight it.
  - Concrete low-confidence examples:
    - The user says "export annual totals", but not the filename: `<span style="background:#FCE8A6; color:#5A4A00;">Use annual-summary.csv as the downloaded filename.</span>`
    - The issue asks for retries, but not retry count or delay: `<span style="background:#FCE8A6; color:#5A4A00;">Retry failed sync jobs three times with a 30-second delay.</span>`
    - Existing code has admin and finance roles, but the ticket does not say who can use the new action: `<span style="background:#FCE8A6; color:#5A4A00;">Allow both admins and finance managers to trigger the export.</span>`
    - The API needs a status field, but the allowed values are not specified: `<span style="background:#FCE8A6; color:#5A4A00;">Use pending, processing, completed, and failed as status values.</span>`
    - A UI error state is needed, but the copy is not provided: `<span style="background:#FCE8A6; color:#5A4A00;">Show "We couldn't save your changes" when the save request fails.</span>`
  - Highlight only the uncertain part, not the whole section, when the rest is confirmed. If one requirement is confirmed but one default inside it is inferred, highlight only that default. Do not use yellow for implementation details that are directly dictated by existing code, a cited schema, a ticket acceptance criterion, or a user confirmation.
- **Revision delta uses red highlight.** The first shared spec has no red revision highlights. On every later update to an already-shared spec, first remove the previous round's red highlights, then wrap only the text changed or added relative to the last shared version in `<span style="background:#F7C1C1; color:#501313;">...</span>`. Red is the previous-version delta only; it is not cumulative. Yellow and red are independent confidence/revision axes: if content is both changed this round and low-confidence, use red for this round, then let it fall back to yellow on the next revision if it remains unresolved.
- No strict visual template — fit the markup to the spec content. The required sections and highlighting rules above are mandatory where their conditions apply; the exact HTML structure is flexible.
- Be ready to go back and clarify if something doesn't make sense

**Design for isolation and clarity:**

- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently
- For each unit, you should be able to answer: what does it do, how do you use it, and what does it depend on?
- Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work.
- Smaller, well-bounded units are also easier for you to work with - you reason better about code you can hold in context at once, and your edits are more reliable when files are focused. When a file grows large, that's often a signal that it's doing too much.

**Working in existing codebases:**

- Explore the current structure before proposing changes. Follow existing patterns.
- Where existing code has problems that affect the work (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves code they're working in.
- Don't propose unrelated refactoring. Stay focused on what serves the current goal.

## After the Design

**Documentation:**

- Write the validated design (spec) as a single self-contained HTML file at `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.html`
  - (User preferences for spec location override this default)
  - Use semantic HTML with minimal inline CSS for readability: sectioned headings, lists, tables, diagrams, and collapsible detail blocks where they improve scanning.
  - Do not depend on external files, CDNs, or a build step. JS-based diagrams are allowed only if the artifact remains a single standalone HTML file.
  - If revising a previously shared spec, compare against that last shared version and apply red highlights only to this revision's delta.
  - After writing, open the file in the user's default browser (`open <path>` on macOS, `xdg-open <path>` on Linux) so the user can review it visually.
- Use elements-of-style:writing-clearly-and-concisely skill if available
- Commit the design document to git

**Spec Self-Review:**
After writing the spec document, look at it with fresh eyes:

1. **Placeholder scan:** Any "TBD", "TODO", incomplete sections, or vague requirements? Fix them.
2. **Internal consistency:** Do any sections contradict each other? Does the architecture match the feature descriptions?
3. **Scope check:** Is this focused enough for a single implementation plan, or does it need decomposition?
4. **Ambiguity check:** Could any requirement be interpreted two different ways? If so, pick one and make it explicit.
5. **HTML structure check:** Does the document include the applicable Background, Requirements with Behavior, Out of scope, Design Architecture, Schema / Contracts, Testing, and issue-specific tail sections?
6. **Confidence highlight check:** Are all inferred or user-unconfirmed assumptions yellow? Did resolved assumptions have yellow removed?
7. **Revision highlight check:** On a revised spec, is red used only for the delta from the last shared version, with all older red highlights removed?

Fix any issues inline. No need to re-review — just fix and move on.

**User Review Gate:**
After the spec review loop passes, ask the user to review the written spec before proceeding:

> "Spec written and committed to `<path>`, and opened in your browser. Please review it and let me know if you want to make any changes before we start writing out the implementation plan."

Wait for the user's response. If they request changes, make them and re-run the spec review loop. Only proceed once the user approves.

**Implementation:**

- Invoke the writing-plans skill to create a detailed implementation plan
- Do NOT invoke any other skill. writing-plans is the next step.

## Key Principles

- **One question at a time** - Don't overwhelm with multiple questions
- **Multiple choice preferred** - Easier to answer than open-ended when possible
- **YAGNI ruthlessly** - Remove unnecessary features from all designs
- **Explore alternatives** - Always propose 2-3 approaches before settling
- **Incremental validation** - Present design, get approval before moving on
- **Be flexible** - Go back and clarify when something doesn't make sense

## Visual Companion

A browser-based companion for showing mockups, diagrams, and visual options during brainstorming. Available as a tool — not a mode. Accepting the companion means it's available for questions that benefit from visual treatment; it does NOT mean every question goes through the browser.

**Offering the companion (just-in-time):** Do NOT offer it upfront. Wait until a question would genuinely be clearer shown than told — a real mockup / layout / diagram question, not merely a UI *topic*. The first time that happens, offer it then, as its own message:
> "This next part might be easier if I show you — I can put together mockups, diagrams, and comparisons in a browser tab as we go. It's still new and can be token-intensive. Want me to? I'll open it for you."

**This offer MUST be its own message.** Only the offer — no clarifying question, summary, or other content. Wait for the user's response. If they accept, start the server with `--open` so their browser opens to the first screen automatically. If they decline, continue text-only and don't offer again unless they raise it.

**Per-question decision:** Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal. The test: **would the user understand this better by seeing it than reading it?**

- **Use the browser** for content that IS visual — mockups, wireframes, layout comparisons, architecture diagrams, side-by-side visual designs
- **Use the terminal** for content that is text — requirements questions, conceptual choices, tradeoff lists, A/B/C/D text options, scope decisions

A question about a UI topic is not automatically a visual question. "What does personality mean in this context?" is a conceptual question — use the terminal. "Which wizard layout works better?" is a visual question — use the browser.

If they agree to the companion, read the detailed guide before proceeding:
`skills/brainstorming/visual-companion.md`
