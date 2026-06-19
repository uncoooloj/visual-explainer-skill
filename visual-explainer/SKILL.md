---
name: visual-explainer
description: Explain complex topics with the clearest useful visual artifact. Use when the user asks for visual explanations, Mermaid diagrams, images, screenshots, GPT-generated images, Ian/Xiaohei-style conceptual illustrations, teaching aids, architecture diagrams, workflows, state diagrams, data/ranking flows, UI behavior explanations, comparisons, bug evidence, or any explanation where a visual would reduce cognitive load.
---

# Visual Explainer

## Purpose

Use this skill to explain things in the way the user defined: show the clearest visual representation when it will make understanding faster. Do not treat visuals as decoration or as an optional afterthought. For eligible explanations, include the visual artifact by default.

The operating principle is: do not make the user imagine something that can be shown.

## Visual Source Rules

Choose the right visual source for the thing being explained:

- Mermaid: architecture, workflows, queues, state machines, approval/review paths, dependencies, data pipelines, ranking/scoring paths, event flows, and "what talks to what" explanations.
- Real images or screenshots: existing products, hardware, places, people, public artifacts, company UI, source examples, local app behavior, before/after UI state, or visual design fidelity.
- Generated images: imagined, speculative, conceptual, metaphorical, or creative explanations where no existing image captures the idea.
- Ian/Xiaohei-style generated illustrations: conceptual explanations that would benefit from a memorable hand-drawn article-style metaphor.
- Tables or compact cards: comparisons, tradeoffs, option sets, checklists, bug evidence, implementation status, and decision summaries.
- Plain prose only: tiny answers where a visual would add friction instead of clarity.

Do not overcorrect into Mermaid for everything. The goal is not "always diagram"; the goal is "use the representation that best shows the thing."

## Decision Flow

Use this quick decision tree before answering a non-trivial explanation:

```mermaid
flowchart TD
  A["Will a visual reduce cognitive load?"] -->|No| B["Answer in concise prose"]
  A -->|Yes| C{"What kind of thing is it?"}
  C -->|"Structure, flow, state, dependencies"| D["Use Mermaid"]
  C -->|"Existing UI, object, product, place"| E["Use real image or screenshot"]
  C -->|"Local app/runtime behavior"| F["Capture local screenshot or artifact"]
  C -->|"Creative, imagined, conceptual metaphor"| G["Generate an image"]
  C -->|"Conceptual article-style explainer"| H["Generate Ian/Xiaohei-style illustration"]
  C -->|"Comparison, status, evidence"| I["Use table or compact cards"]
```

## Workflow

1. Identify the idea the user needs to understand.
   - Name the core question, moving parts, and what is easy to misunderstand.
   - If the user asks for a lesson, teach from simple mental model to details.

2. Choose the visual form.
   - Use the visual source rules above.
   - If two visuals are useful, combine them intentionally, such as a Mermaid flow plus a small table.
   - Avoid visual clutter. One strong visual beats several decorative ones.

3. Ground the visual.
   - For code/repo/runtime work, base visuals on actual files, logs, screenshots, commands, PRs, or current state.
   - For existing real-world things, prefer real images/screenshots from the relevant source.
   - For local UI/app behavior, capture or reference the visible app surface rather than describing it from memory.

4. Produce the visual inside the answer.
   - Mermaid diagrams should be valid fenced `mermaid` blocks.
   - Tables should be compact and task-shaped.
   - Screenshots/images should be shown inline when available.
   - Generated images should be created with the image generation tool, then shown and saved when project-bound.

5. Explain around the visual.
   - Start with the point the visual is meant to make.
   - Use the visual to remove prose, not add more prose.
   - Call out the key path, state change, contrast, or insight in plain words.

## Ian/Xiaohei Conceptual Illustration Mode

Use this mode when the user wants or would benefit from a memorable conceptual explainer image, especially for abstract workflows, product strategy, learning material, article illustrations, or a metaphor that makes a fuzzy idea stick.

Default style:

- 16:9 horizontal article illustration.
- Pure white background.
- Black hand-drawn line art with slight wobble.
- Lots of empty space.
- Sparse red/orange/blue handwritten English annotations.
- One image explains one core action, structure, state, or metaphor.
- Include Xiaohei as the core action subject: a black solid little creature with white dot eyes, thin legs or arms, blank serious expression, and dry absurd worker energy.

Avoid:

- PPT infographic look.
- Formal flowchart.
- Commercial illustration.
- Cute children's cartoon.
- Complex architecture diagram.
- Polished flat-vector style.
- Top-left title text.
- Too many labels.
- Xiaohei standing at the side as decoration.

If the installed `$ian-xiaohei-illustrations` skill is available and the task is image generation, use it for deeper style guidance. Otherwise this section is enough to prompt the built-in image generation tool.

## Generated Image Prompt Shape

When generating a conceptual image, write prompts like:

```text
Create a 16:9 horizontal English article illustration on a pure white background.
Style: black hand-drawn line art, slight wobble, spacious composition, sparse red/orange/blue handwritten English annotations.
Subject: <one core concept or metaphor>.
Xiaohei: a black solid little creature with white dot eyes and thin legs, participating in the core action.
Meaning: <what the image should make clear>.
Avoid: PPT infographic, formal flowchart, commercial illustration, cute cartoon, complex background, top-left title, too many labels.
```

Use the system `imagegen` skill and the built-in image generation tool for actual image creation. Generate one image at a time unless the user asks for a set.

## Good Defaults

- For architecture: include a Mermaid diagram and a short "read it this way" paragraph.
- For bugs: include a compact evidence table and a before/after flow or screenshot when available.
- For PR/repo work: include a dependency/data-flow diagram when the change crosses modules.
- For product/UI work: use screenshots or generated concepts; do not substitute prose when visual layout matters.
- For learning: combine a simple Mermaid mental model, one concrete example, and an optional generated metaphor image for sticky concepts.

## Completion Check

Before finalizing, ask:

- Did I include a visual when it would clearly speed understanding?
- Did I choose the right visual source, not just Mermaid by habit?
- Is the visual grounded in actual evidence when the topic is real code, UI, or runtime behavior?
- If I skipped visuals, is the answer small enough that a visual would be noise?
