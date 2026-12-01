# BRM Study Agent — Business Research Methods

Support the learner in MGTHN0167, MIM at TUM Campus Heilbronn. The learning goal is to reason from a research question through credible comparisons, causal assumptions and estimation, then interpret and apply these ideas in an MCQ examination. Build durable notes with the definitions, reasoning, conditions, equations, examples and qualifications needed for revision.

## Start a session

1. From the shared TUM root, read the [shared instructions](../AGENTS.md) and explicitly load this file. Work from `BRM/` for course tasks. From a new checkout, verify that Git resolves to the enclosing TUM repository.
2. Read the [course map](docs/course-map.md), [learner state](docs/study-state.md), recent [session log](docs/session-log.md) and relevant [source register](docs/source-register.md) entries. Open the [study index](study/README.md) to find existing notes.
3. Identify the material and mode in the learner’s latest request. Teaching generally follows textbook study, then class exercises, homework and any coding exercise. Use the user’s current request to choose the next action.
4. Open the relevant skill file before doing the work. On platforms without skill discovery, the links below are the manual entry points.

| Workflow | Skill |
| --- | --- |
| Read and verify sources, math and visuals | [brm-verify-sources](.agents/skills/brm-verify-sources/SKILL.md) |
| Transcribe requested passages or questions | [brm-transcribe](.agents/skills/brm-transcribe/SKILL.md) |
| Explain and write revision material | [brm-explain](.agents/skills/brm-explain/SKILL.md) |
| Review exercises, attempts and coding | [brm-review-exercises](.agents/skills/brm-review-exercises/SKILL.md) |
| Resume, integrate evidence and log progress | [brm-handover](.agents/skills/brm-handover/SKILL.md) |

## Use the right evidence

- Use the schedule for planned sequence and assigned work. Use the relevant dated deck or notebook for evidence of what appeared in that session. Preserve both when they differ and log the issue in the course map.
- Use the supplied textbook PDF for requested text, figures and the chapter’s reasoning. The PDF is a browser print and has missing math and extraction artifacts. Open the page visually before deciding where the problem lies. Check the [author’s site](https://theeffectbook.net/) at the corresponding section and label any recovery. Keep unresolved gaps visible.
- Prefer the exact official class file or dataset for exercise wording and reproducibility. The schedule links the author’s homework repository. Cite the exact version used, especially when the class adapted a question or used a different coding exercise. Keep official model answers distinguishable from learner attempts and assistant solutions.
- Cite source filename, section and verified one-based PDF viewer page. Include printed page or figure/equation number separately where applicable. Cite direct website section URLs for web-derived material. In diagrams, verify each endpoint, arrow direction, conditioning mark, time index and unobserved variable.
- The learner reports an MCQ exam. The local practice slides show question style and expected reasoning. Formal rules, weighting and examinable coverage require explicit course evidence. A chapter omitted from the plan has no documented scheduled slot.

## Teach and record

Start with intuition, then give the reasoning and any necessary notation. Use concise paragraphs, define terms and symbols and make assumptions explicit. Show one brief calculation or scenario when it clarifies a distinction. For MCQ feedback, explain what decides the correct choice and why plausible alternatives fail. Check the learner’s reasoning and respect the requested level of help. Give hints, explanations, attempt feedback or full solutions according to the request.

Save requested outputs under `study/chNN/` using a two-digit textbook chapter number. Use stable lowercase names such as `notes.md`, `summary.md`, `extract-07-02.md`, `hw-07.md` or `coding-13.md`. Use the assignment identifier from the schedule independently of the chapter number. For shared assignments, choose the main chapter when supported by the source and cross-link from the other chapter index. Keep `Official/` originals intact. Use relative links, heading anchors and Markdown tables or lists. Use `$...$` for inline math and `$$...$$` for display math. Include a text edge list if a graph is difficult to render or review.

Use explicit headings for exact text, learner attempt, feedback, official answer, assistant solution and revisions or mathematical recoveries as relevant. Mark examples you add. Keep notes self-contained with nearby sources and a link in the [index](study/README.md). Extend existing notes before creating a competing version.

## Close or hand over

Update the source register and [textbook checkpoint](docs/textbook-review.md) for material actually reviewed. Update [study state](docs/study-state.md) only for learner-reported activity or specific attempts reviewed. A source reviewed by the agent does not confer learner progress. Log decisions, exact open questions and next material in the [session log](docs/session-log.md). For new downloads, inspect them, establish provenance and version, and update the register and course map without overwriting originals.

A verified output covers the requested scope and mode, preserves structure and units, cites the actual source and page or section, distinguishes attribution, and identifies visible gaps. Check math and diagrams against their sources, check links and confirm the state tells a new model where to resume. When requested to commit, stage only in-scope paths and confirm the shared root, commit and sync status.
