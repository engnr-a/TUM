# BRM source register

Review status as of 1 December 2026. Page numbers here are one-based PDF viewer pages. Local class files are Moodle downloads supplied for this workspace. The [Moodle course](https://www.moodle.tum.de/course/view.php?id=123158) redirected to its login page when checked. The downloads were read directly.

## Textbook and upstream sources

| Source | Provenance, contents and review |
| --- | --- |
| [The Effect - Complete Book.pdf](../Official/Textbook/The%20Effect%20-%20Complete%20Book.pdf) | Nick Huntington-Klein’s web book in a 427-page Chrome print, created 2 Nov 2026. The export shows site build 2025-10-17. Located in Downloads and copied byte-for-byte into `Official/Textbook/`. SHA-256 `e4b57b71bc227e7ce7f0feb2220194827d35ae663a09150b15b560ad7461c421`. Reviewed the full local export. See [textbook review](textbook-review.md) for reading coverage, page ranges and verified recoveries. |
| [The Effect website](https://theeffectbook.net/) | Author-hosted Bookdown edition. Use the section corresponding to the local PDF when verifying math and figures. The website and PDF print have the same visible build date. Treat edition and page references as source-specific. |
| [TheEffectAssignments](https://github.com/NickCH-K/TheEffectAssignments) | The author’s repository linked by the schedule. The index and README were reviewed. It has DOCX homework, HTML and Rmd coding sheets, and supporting datasets. The README says public answer keys are unavailable. Individual upstream assignments are external and have not undergone full review. |
| [textbook-extract-C1.md](../textbook-extract-C1.md) | Existing zero-byte Chapter 1 extract file. There was no text to review and no learner progress associated with it. |

## Local course PDFs

Each range below was read as text and checked with rendered slides. The week decks contain selected questions, abbreviated prompts and some class answers. Retrieve full homework questions from the [upstream repository](https://github.com/NickCH-K/TheEffectAssignments) or the exact local variant on [Moodle](https://www.moodle.tum.de/course/view.php?id=123158) when needed.

| File | Purpose and review coverage |
| --- | --- |
| [BRM Schedule Plan.pdf](../Official/BRM%20Schedule%20Plan.pdf) | p. 1. Sequence, textbook and assignment sources, recess and unusual HW/CE mappings. |
| [Huenermund_BRM_Lecture-1.pdf](../Official/Huenermund_BRM_Lecture-1.pdf) | pp. 1–22. Course format, research design and research questions. Slide 4 includes embedded AI-use figures. |
| [Huenermund_BRM_Lecture-2.pdf](../Official/Huenermund_BRM_Lecture-2.pdf) | pp. 1–22. Variable types, sampling and uncertainty, distributions, conditional means, LOESS, OLS and controls. |
| [Huenermund_BRM_Lecture-3.pdf](../Official/Huenermund_BRM_Lecture-3.pdf) | pp. 1–23. DGP, identification, hair-color simulation, alcohol diagnostic and DAGs with direct, indirect and moderated effects. |
| [Huenermund_BRM_Lecture-4.pdf](../Official/Huenermund_BRM_Lecture-4.pdf) | pp. 1–23. Path rules, collider selection, wine DAG, lotteries and the front-door method. |
| [Huenermund_BRM_Lecture-5.pdf](../Official/Huenermund_BRM_Lecture-5.pdf) | pp. 1–22. Potential outcomes, treatment-effect averages, residual variation weights, ITT and LATE. |
| [Huenermund_BRM_Lecture-6.pdf](../Official/Huenermund_BRM_Lecture-6.pdf) | pp. 1–22. OLS and restaurant table, logs, interactions, uncertainty, sampling weights and measurement error. |
| [Huenermund_BRM_Lecture-7.pdf](../Official/Huenermund_BRM_Lecture-7.pdf) | pp. 1–20. Matching, overlap, propensity weights, balance and uncertainty. |
| [Business Research Methods, Week 2 - Homework 3 + 4.pdf](../Official/Business%20Research%20Methods%2C%20Week%202%20-%20Homework%203%20%2B%204.pdf) | pp. 1–22. 20 Oct 2026. Variable and spread choices, conditional probability, residuals, `mtcars`, and classroom MCQs. |
| [Business Research Methods, Week 3 - Chapters 5 + 6.pdf](../Official/Business%20Research%20Methods%2C%20Week%203%20-%20Chapters%205%20%2B%206.pdf) | pp. 1–37. 27 Oct 2026. HW 5–6, headline explanations, caviar, shoe performance, forest fires, free shipping, MCQs. Page 33 is an image-only Simpson’s paradox meme and p. 35 is an image-only illustration associated with the previous discussion about cutting a diagram. |
| [Business Research Methods, Week 4 - Chapter 7_Lecture_HW7_Slides.pdf](../Official/Business%20Research%20Methods%2C%20Week%204%20-%20Chapter%207_Lecture_HW7_Slides.pdf) | pp. 1–32. 3 Nov 2026. Ch. 7 lecture, HW 7, graph simplifications, time indexing and MCQs. |
| [11-04-26_BRM_Week4_Ch7_Lecture_HW7_Slides.pdf](../Official/11-04-26_BRM_Week4_Ch7_Lecture_HW7_Slides.pdf) | Duplicate Week 4 download. Same bytes and page coverage as the preceding file. Both filenames are preserved. SHA-256 for both `f79e94cdcd8e3fd7b8e4c68e89c1bfa28171c5d25d2e2f1c145e2dca44fe0e9a`. |
| [Business Research Methods, Week 6 - Chapter 10, Homework 10.pdf](../Official/Business%20Research%20Methods%2C%20Week%206%20-%20Chapter%2010%2C%20Homework%2010.pdf) | pp. 1–49. 17 Nov 2026. Ch. 8–9 recap, all named HW 10 items in class form, model answers, and three chapters of exam practice. |
| [11-19-26_BRM_Ch13_Regression_Slides_STUDENT_v2.pdf](../Official/11-19-26_BRM_Ch13_Regression_Slides_STUDENT_v2.pdf) | pp. 1–36. Student v2, session dated 24 Nov 2026. OLS fit visuals, HW 13 prompts and regression tables, CE 13 steps, MCQs and exit ticket. |

## Archives and datasets

- [11-19-26_BRM_Ch13_Student_Files.zip](../Official/11-19-26_BRM_Ch13_Student_Files.zip), verified contents:
  - `11-19-26_BRM_Ch13_Coding_Exercise.ipynb` (63 cells). Read all cell sources. Steps 0–1 check setup, 2–8 cover OLS for a binary outcome, controls, logit, residual spread, HC3 uncertainty, and log humidity. Step 9 and its extension are optional. The notebook has official help/check cells and was reviewed without execution.
  - `11-19-26_BRM_Ch13_dengue.csv` (2,000 areas, 14 columns). `NoYes` has 831 ones and 1,169 zeros. `humid` is average vapour density and `temp` is average temperature in °C. Both have two missing values in the same rows, yielding 1,998 complete rows for the core formulas. Other columns are `rownames`, `humid90`, `temp90`, `h10pix`, `h10pix90`, `trees`, `trees90`, `Xmin`, `Xmax`, `Ymin`, `Ymax`. The two trees columns each have 12 missing values. Class notes cite Hales et al. (2002) and the DAAG dataset. The notebook points to an Rdatasets fallback.
  - `11-19-26_BRM_Ch13_Python_Survival_Guide.pdf`, p. 1. Reviewed text and layout. Quick reference for starting Jupyter, formula direction, coefficients, confidence intervals, HC3, geometric-mean log interpretation, logit marginal effects and troubleshooting.
- [12-01-26_BRM_Ch14_Coding_Exercise.zip](../Official/12-01-26_BRM_Ch14_Coding_Exercise.zip), verified contents:
  - `12-01-26_BRM_Ch14_Coding_Exercise.ipynb` (54 cells). Read all cell sources. Steps 0–1 set up the data and helper functions, 2–8 cover raw weighted regression, balance, three-neighbour Mahalanobis matching with replacement, logit propensity scores, ATE inverse-probability weights and overlap. Step 9 and extensions compare estimates, vary neighbour count and diagnose swapped weights. Official help cells are present. Reviewed without execution.
  - `12-01-26_BRM_Ch14_nsw.csv` (445 people, 10 columns and no missing values). 185 assigned to the program and 260 controls in a randomized job-training experiment. `treat` indicates group, `re78` is 1978 earnings in USD, and `age`, `educ`, `black`, `hisp`, `marr`, `nodegree`, `re74` and `re75` are pre-program characteristics. The class copy is the input for matching and weighting. The notebook points to an Rdatasets mirror of `causaldata/nsw_mixtape` as fallback.
- [10-07-26_mtcars.csv](../Official/10-07-26_mtcars.csv) (32 car models, 12 columns, no missing values). Recovered byte-for-byte from Downloads. The class uses `mpg` (miles per US gallon), `am` (0 automatic, 1 manual) and `wt` (thousand pounds). There are 19 automatic and 13 manual cars. Other columns are `rownames`, `cyl`, `disp`, `hp`, `drat`, `qsec`, `vs`, `gear`, and `carb`. The Week 2 and 3 decks use it to study raw versus weight-adjusted comparison, confounding, overlap and LOESS. The Week 2 demo uses the generic filename `mtcars.csv`. Use the dated local CSV with a matching read path.

## Issues and missing local downloads

- Math is visibly missing in the textbook export even when surrounding text extracts. Repeated links and heading fragments also occur in extraction. Course-slide text extraction can scramble hats, fractions or sums, although the originals render them. Use the [source verification skill](../.agents/skills/brm-verify-sources/SKILL.md) before citing notation.
- No separate Week 1 Python handout, dedicated Week 5 HW 8/9 deck, standalone local original homework questions/keys, Ch. 14 student slide deck beyond Lecture 7, or later class materials were found. Early and dated local slides provide some overlapping material. See the [course map](course-map.md) for exact evidence and the links above for retrieval routes.
- No formal exam rules, coverage statement or assessment instructions were available in the local files. Course plan and practice evidence are tracked in the map.
- Windows `Zone.Identifier` download metadata was excluded from substantive review and Git. Original PDFs, ZIPs, CSV and the empty study file remain available.
