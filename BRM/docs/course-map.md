# BRM course map

The [Lecture Plan](../Official/BRM%20Schedule%20Plan.pdf), PDF p. 1, governs the schedule column. Existing teaching evidence is listed separately. Calendar weeks in October–December align with the dated 2026 class materials. January–February follow in 2027. HW means Homework and CE means Coding Exercise. L1–L7 are the numbered Paul Hünermund lectures identified in the [source register](source-register.md).

| Scheduled week | Textbook topic | Planned exercise | Local evidence and data |
| --- | --- | --- | --- |
| Oct 12–16 | 1 Designing Research and 2 Research Questions | HW 2 + Getting started with Python | L1 pp. 5–21. Week 2 pp. 3, 17–21 recaps the Week 1 `mtcars` activity. Dated CSV available. |
| Oct 19–23 | 3 Describing Variables and 4 Describing Relationships | HW 3 + HW 4 | L2 pp. 2–21. Week 2 deck pp. 4–9 and 10–21, with salary and financial aid tables, plots and `mtcars` regression/LOESS activity. |
| Oct 26–30 | 5 Identification and 6 Causal Diagrams | HW 5 + HW 6 | L3 pp. 2–22, including NumPy hair-color simulation on p. 6. Week 3 deck pp. 5–18 and 19–36, with applied DAGs and `mtcars` recap. |
| Nov 2–6 | 7 Drawing Causal Diagrams, within the exercise slot | Ch. 7 + HW 7 | Week 4 deck pp. 5–17 and 18–30, covering the online-classes DAG, doctors’ shifts, school funding and time-indexed feedback. The lecture-plan cell is blank apart from the HDSC event. |
| Nov 9–13 | 8 Causal Paths and Closing Back Doors and 9 Finding Front Doors | HW 8 + HW 9 | L4 pp. 2–22. Week 4 p. 31 tells learners to look at both homeworks. Week 6 pp. 3–11 and 35–42 contain review and practice. No dedicated Week 5 deck locally. |
| Nov 16–20 | 10 Treatment Effects | HW 10 | L5 pp. 2–21. Week 6 pp. 12–34 and 43–49, with assignments versus receipt, the therapy table, the cookie experiment and estimand choices. |
| Nov 23–27 | 13 Regression | HW 13 + CE 13 | L6 pp. 2–21. Ch. 13 student v2 slides pp. 1–21 (HW) and 22–36 (CE). Local Python notebook, survival guide and dengue CSV in the Ch. 13 ZIP. |
| Nov 30–Dec 4 | 14 Matching | HW 14 + CE 14 | L7 pp. 2–19. Ch. 13 deck p. 36 previews both items. Local Python matching notebook and NSW CSV in Ch. 14 ZIP. |
| Dec 7–11 | 15 Simulation | HW 15 + CE 15 | Plan and textbook. The book’s bootstrap example uses R’s built-in `mtcars` on PDF pp. 261–262. The class coding materials for CE 15 are absent locally. |
| Dec 14–18 | 16 Fixed Effects | HW 16 + CE 16 | Plan and textbook. |
| Dec 21–25 | Self-study | — | Plan. |
| Dec 28–Jan 10 | Winter break | — | Plan. |
| Jan 11–15 | 17 Event Studies | HW 17 + CE 17 | Plan and textbook. |
| Jan 18–22 | 18 Difference-in-Differences | HW 18 + CE 18 | Plan and textbook. |
| Jan 25–29 | 19 Instrumental Variables and 20 Regression Discontinuity | **HW 19 + CE 19** | Plan and textbook. |
| Feb 1–5 | 21 Partial Identification and 22 Other Methods | **HW 20 + CE 20** | Plan and textbook. |

Chapters 11, 12 and 23 have no named slot on this plan. No HW 1 appears in the Week 1 row. The [author’s assignment repository](https://github.com/NickCH-K/TheEffectAssignments) is listed in the plan and has separate upstream Chapter 19, 20, 21 and 22 homework files. Use the actual course identifiers in the last two rows. Full assignment wording and scope require the course’s exact instructions where the local adaptation or pairing is unclear.

## Source differences and teaching evidence

- The Week 4 deck includes a Tuesday Chapter 7 lecture and HW 7. The schedule places both in the exercise column because of the HDSC event. The numbered Hünermund series moves from Ch. 5–6 (L3) to Ch. 8–9 (L4).
- The Ch. 13 slide and archive filenames start with `11-19-26`, while the deck and notebook identify the session as Tuesday 24 November 2026. Preserve the filenames and session date separately.
- The textbook’s Chapter 8 glossary (PDF p. 102) calls a path with at least one arrow pointing toward treatment a backdoor path. Lecture 4 pp. 4, 11 and Week 6 p. 3 use the standard starting-arrow definition and give separate attention to noncausal paths that start outward. For local practice, use the course definition and check all paths for collider bias.
- “Front door” can mean any directed causal path in class review. The formal front-door adjustment method in L4 pp. 20–21 and the book is a distinct identification procedure. Week 6’s Ch. 9 recap emphasizes exogenous variation and natural experiments. Preserve each meaning in context.
- The Week 3 hair-color exercise describes rounded percentage changes. Lecture 3 pp. 4–6 explicitly uses log points and gives both textbook-style comparison means and a separate simulated sample. Preserve the units and source of each number. For exact log-scale conversion, verify the specific claim and use the relevant exponential transformation.
- Weeks 2–6 and Ch. 13 slides draw on author exercises and include class prompts, abbreviated questions, worked answers and added exam-style items. Ch. 13 and 14 course Python notebooks have their own filenames, steps, and supplied datasets. The public upstream coding sheets are distinct sources. For example, the Ch. 13 deck p. 16 points to the HW 13 sheet for full Q7(a)–(f).

## MCQ study emphasis

The learner reports an MCQ examination. The downloaded slides contain four-option examples and a few classroom votes with other formats. Use these as practice evidence, and verify any formal rules or coverage with an explicit course announcement.

| Practice evidence | What to be able to do |
| --- | --- |
| Week 2 PDF pp. 9, 20 | Choose a variable type or robust summary, read IQR, choose the correct denominator, interpret residual patterns and distinguish slopes from correlation. |
| Week 3 PDF pp. 11, 18, 36 | Recognize the variation that identifies an effect and identify competing explanations, causal paths and graph vocabulary. |
| Week 4 PDF pp. 19, 30 | Decide which variables belong in the diagram, preserve arrow direction and introduce time to represent feedback. |
| Week 6 PDF pp. 9–10, 26, 35–49 | Trace open and blocked paths, distinguish assignment from receipt, choose estimands and perform simple averages. Worked keys appear on pp. 10, 39, 42, 45 and 48 for their corresponding blocks. Page 35 is repeated on p. 37. |
| Ch. 13 student v2 PDF pp. 8, 19–21, 33–35 | Read a regression table and formula, distinguish error and residual, use the correct units, interpret logs and recognize extrapolation, heteroskedasticity and interval uncertainty. |

For revision, give the decisive assumption or distinction, a short calculation or path trace when needed, and a reason each plausible distractor fails.
