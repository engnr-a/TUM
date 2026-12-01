---
name: brm-transcribe
description: Turn requested BRM textbook or exercise passages into faithful Markdown with verified wording, numbering, notation and separate editorial notes.
---

# Transcribe a BRM passage

Use this when the learner asks for exact text or asks to reproduce an exercise. Inputs are the requested source and bounds, such as a section, paragraph, question ID, or supplied excerpt. Load [source verification](../brm-verify-sources/SKILL.md) when the PDF, equation, figure or version needs checking.

1. Identify the exact source and read through both boundaries. Prefer the actual local PDF, sheet, or notebook for wording. When multiple plausible versions differ, use the requested version, or surface the difference and resolve the target if it materially changes the extract.
2. Compare the extraction with the page or notebook cell. Preserve the wording, punctuation, ordering, section numbering, subparts, option letters and labels. Normalize page wrapping, accidental duplication and obvious layout artifacts only when verified. Retain real repetitions and meaningful indentation.
3. Use Markdown headings, ordered lists or explicit question/option labels, `$...$` for inline math and `$$...$$` for display math. For a table, verify values cell by cell against the source. When a figure is needed, link to it or provide a separately labeled faithful redraw with all arrow directions and conditioning marks.
4. Place exact text under “Verbatim extract” or the sourced “Original question” heading. Put verified website math recovery, annotations, explanation, paraphrase or correction in separate headed sections. At a damaged position use a clearly editorial marker such as `[math omitted in supplied PDF]` and explain the recovery separately. Record unresolved words or symbols without filling them by inference.
5. Cite filename, verified viewer page and source section, exercise or figure number. Include a separate printed label if it differs and a direct website section link for recovered content. Use applicable source quotation limits for web material.

Use the [extract template](../../../templates/verbatim-extract.md) or [exercise template](../../../templates/exercise-notes.md). For example, transcribe “HW 4 Q3” with option order and table headings intact, then add a separate “Remarks” block if asked. Before saving, compare from top to bottom with the original and confirm no editorial content is attributed to the source.
