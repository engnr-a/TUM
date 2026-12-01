---
name: brm-review-exercises
description: Handle BRM homework and coding exercises by verifying prompts, giving hints, reviewing learner attempts or developing requested solutions.
---

# Review a BRM exercise

Use when the learner asks to transcribe a question, get help with it, review an attempt or obtain a solution. Identify the exact assignment and subpart, the current help mode, any attempt supplied, and relevant dataset or code. Use the [map](../../../docs/course-map.md) to verify homework numbering and precedence between class and upstream versions.

1. Confirm the wording, any diagram, and the constraints of the exact source. If asked to transcribe it, follow [BRM transcription](../brm-transcribe/SKILL.md); if wording is incomplete in slides, identify missing subparts before using upstream text.
2. Work at the requested level. For a hint, point to the next concept, path or calculation and give space to try it. For feedback, preserve the learner’s attempt, identify correct reasoning, pinpoint the first consequential mistake, and explain how to repair it. For a full solution, show the setup and reasoning, units or assumptions, and result.
3. On MCQs, tie the judgment to the wording and explain why plausible alternatives do not apply. If the choice depends on an assumption the prompt leaves unclear, state it and explain the resulting ambiguity. In open diagram questions, evaluate whether each edge has a rationale and distinguish alternative valid diagrams.
4. For code, confirm the official notebook name, cell or step, CSV version, observation unit, expected variables, sample and relevant imports. Work in a copy. Execute only the needed analysis using the supplied data when feasible and label unexecuted code. Record dropped observations, diagnostics, estimand and relevant package versions when reporting a result. Official “Stuck?” cells are supplied examples for particular steps.
5. Use [exercise notes](../../../templates/exercise-notes.md). Give parts stable labels and keep original question, learner attempt, feedback, official answer or hint, and assistant solution in their own sections. Include available official answers only when appropriate to the requested mode and cite their locator. If no source answer is supplied, use “Assistant solution” for your reasoning.

For example, a hint for a conditional-probability question can ask “Who belongs in the denominator after conditioning?” without giving the fraction. Finish by checking direction and units, matching the relevant subparts and documenting any unresolved input or learner-reported next action.
