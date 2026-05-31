---
name: slide-generator
description: "Plan, structure, and create presentation slides or decks from a brief, notes, screenshots, reports, rough ideas, or existing materials. Use when Codex needs to generate a slide outline, storyboard, PPTX/PowerPoint deck, Google Slides-ready content, executive deck, localized business presentation, or choose slide composition, charts, diagrams, icons, illustrations, images, templates, or visual sources when slide work is blocked."
---

# Slide Generator

## Core Rule

Treat slide work as information design before decoration: decide what each slide must communicate, then choose the layout, chart, diagram, or visual asset that makes that message obvious.

Use the bundled resource map when the user is blocked on structure, data visualization, diagrams, or visual materials:

- Read `references/slide-resource-map.md` for a standalone, privacy-safe site-selection map.
- Read `references/deck-patterns.md` when choosing the narrative structure for a specific deck type.
- Read `references/examples.md` when the user wants example prompts, sample outputs, or a quick starting pattern.
- Read `references/quality-checklist.md` before delivering a final outline, deck copy, or generated slide file.
- Do not rely on local user paths, personal memory, private examples, or screenshot metadata when applying this skill.

## Workflow

1. Define the job.
   Capture purpose, audience, language, tone, output format, slide count, deadline, source materials, and any brand constraints. If the user did not specify details and the request is not risky, assume a 16:9 business deck with concise titles and a polished but restrained style. Match the language and regional context to the user's request or source materials; use Korean business defaults only when the request or materials are Korean.

2. Build the storyline first.
   Turn the input into a short narrative before making slides. Use one main message per slide. A reliable default flow is: title/context -> problem or question -> evidence -> insight -> recommendation -> next action.

3. Produce a slide plan.
   For each slide, specify the title, core message, visual form, content blocks, source notes, and speaker notes when useful. Keep body text scannable; avoid turning paragraphs into slides.

4. Choose visual forms intentionally.
   Match the content to the visual:
   - Comparison: table, bars, ranked list, before/after.
   - Trend: line chart, timeline, slope chart.
   - Composition: stacked bar, treemap, limited pie/donut only when the parts are few.
   - Distribution: histogram, box plot, dot plot.
   - Relationship: scatter, matrix, network, Sankey only when it clarifies flow.
   - Process or sequence: step diagram, swimlane, cycle, roadmap.
   - Hierarchy or strategy: pyramid, tree, layered model, decision framework.

5. Select resources when stuck.
   Use the reference map:
   - Structure/layout examples: SlideModel, Speaker Deck, Deck Gallery, SlideShare.
   - Chart choice and data visualization: Data to Viz, Data Viz Project.
   - Diagram templates and exploratory visuals: PresentationGO, RAWGraphs.
   - Icons and illustration systems: The Noun Project, Flaticon, Storyset, unDraw.
   - Korean-context templates, public data, and shareable assets: 미리캔버스, 공공데이터포털, 공유마당.
   Verify live links, licensing, or current site behavior with browsing when exact availability matters.

6. Build the deliverable.
   If the user asks for PPTX, PowerPoint, or a rendered deck, use the Presentations capability when available and create the actual file. If the user only asks for content, return a structured outline or slide-by-slide copy that can be pasted into a deck.

7. Verify before delivery.
   For generated slide files, render or inspect the output when possible. Check for clipped text, overlap, unreadable Korean fonts, inconsistent alignment, low-resolution images, missing citations, and mismatched icon or illustration styles. State clearly if rendering or validation could not be performed.

## Style Guidance

- Prefer message titles over vague topic labels.
- Keep each slide visually decisive: one chart, one diagram, one comparison table, or one main image unless the slide is a deliberate summary.
- Use a consistent visual system. Do not mix unrelated icon packs, illustration styles, or stock photo tones in the same deck.
- For Korean business slides, keep them dense enough to be useful, but maintain clear hierarchy, spacing, and alignment.
- Do not embed watermarked or premium third-party assets unless the user provides them or confirms authorization.
- Preserve source attribution for public facts, charts, quoted material, and third-party visual assets.
