# The Effect · textbook review checkpoint

The [local textbook export](../Official/Textbook/The%20Effect%20-%20Complete%20Book.pdf) has 427 viewer pages and a matching `N/427` footer. Use its one-based page number and the section label. The web edition and published editions have their own locators.

Reviewed the local export from front matter through Chapter 23 and the References heading. The review included prose, tables, visible notation and code, and a rendered-page pass for figures and layouts. The verification log below records examples where the web edition supplies missing notation.

| Section or chapter | PDF pages by chapter start |
| --- | --- |
| Front matter, Introduction, Finding Stuff, Part I opener | 1–11 |
| 1 Designing Research | 12–14 |
| 2 Research Questions | 15–21 |
| 3 Describing Variables | 22–40 |
| 4 Describing Relationships | 41–56 |
| 5 Identification | 57–70 |
| 6 Causal Diagrams | 71–81 |
| 7 Drawing Causal Diagrams | 82–91 |
| 8 Causal Paths and Closing Back Doors | 92–103 |
| 9 Finding Front Doors | 104–112 |
| 10 Treatment Effects | 113–123 |
| 11 Causality with Less Modeling | 124–131 |
| Part II opener | 132 |
| 12 Opening the Toolbox | 133–135 |
| 13 Regression | 136–194 |
| 14 Matching | 195–232 |
| 15 Simulation | 233–265 |
| 16 Fixed Effects | 266–283 |
| 17 Event Studies | 284–301 |
| 18 Difference-in-Differences | 302–325 |
| 19 Instrumental Variables | 326–348 |
| 20 Regression Discontinuity | 349–382 |
| 21 Partial Identification | 383–396 |
| 22 A Gallery of Rogues: Other Methods | 397–412 |
| 23 Under the Rug | 413–426 |
| References heading | 427 |

## Reading checkpoints

| Date | Pages | Reviewed material and landmarks |
| --- | --- | --- |
| 2026-12-01 | 1–21 | Read local front matter and Ch. 1–2. Checked page renderings and the omitted Ch. 1 example. Main landmarks are the highway counterfactual, the difference between theory and hypothesis, prediction under stability, and evaluating feasibility and design. |
| 2026-12-01 | 22–40 | Read Ch. 3 prose and tables and reviewed distribution figures. Visually confirmed omissions in the sample variance and standard deviation example. Recorded the percentile labeling discrepancy. |
| 2026-12-01 | 41–70 | Read Ch. 4–5 prose, tables and the visible Mroz R example. Inspected selected figures and confirmed omitted slope notation on p. 49. Themes are conditional distributions, smoothing and residualization, DGP knowledge and identification, including the hair-color simulation, avocado prices and an observational diagnostic. |
| 2026-12-01 | 71–91 | Read Ch. 6–7 main text, including probabilistic causation, omissions, direct and indirect effects, moderation and DAG simplification. Checked Figure 7.1 at p. 86. Some PDF arrows and interaction expressions need verification before transcription. |
| 2026-12-01 | 92–123 | Read Ch. 8–10 prose, path lists and tables. Landmarks are the wine example, exogenous variation, front-door method, heterogeneous effects and weighting. Recovered the ATE example from the web edition. |
| 2026-12-01 | 124–135 | Read Ch. 11–12 and Part II opener. Landmarks are designs with unmeasured confounding, observable implications, placebo tests, bounds, and the role of a template design before choosing an estimator. |
| 2026-12-01 | 136–194 | Read Ch. 13 prose, regression tables and displayed R examples. Sections cover OLS/exogeneity and sampling, reference groups and transformations, interactions, nonlinear models, uncertainty under heteroskedasticity and dependence, weights, collinearity, measurement error and penalization. |
| 2026-12-01 | 195–232 | Read Ch. 14 prose, tables and displayed R examples. Sections cover distance and propensity score matching, overlap and balance, the Broockman applications, uncertainty, double robustness and weighting to target ATE, ATT or ATUT. |
| 2026-12-01 | 233–265 | Read Ch. 15, with its Monte Carlo examples, power tables, code and bootstrap variants. Page 256 is blank apart from browser headers and footers. |
| 2026-12-01 | 266–283 | Read Ch. 16, including within and between variation plots, Gapminder regressions, two-way fixed effects, clustering and correlated random effects. |
| 2026-12-01 | 284–301 | Read Ch. 17, including the finance example plots, regression and level or slope changes, multiple affected groups, time-series prediction and placebo tests. |
| 2026-12-01 | 302–325 | Read Ch. 18, including the water supplier example, parallel and converging trend plots, organ donation models, staggered adoption and triple differences. |
| 2026-12-01 | 326–348 | Read Ch. 19, including the IV variation panels, DAG, first stage and 2SLS code and tables, local effects, diagnostics, weak instruments and relaxed validity. |
| 2026-12-01 | 349–382 | Read Ch. 20, including bandwidth and sharp-to-fuzzy plots, the transfer and veteran examples, placebo and density checks, kinks, heaping and bias correction. |
| 2026-12-01 | 383–396 | Read Ch. 21, including the selection DAG, bounds arithmetic, sensitivity contours, Rosenbaum bounds code and design-specific bounds. |
| 2026-12-01 | 397–412 | Read Ch. 22, including synthetic control, matrix completion tables, causal discovery diagrams, double machine learning, trees and heterogeneous effects, and structural estimation. |
| 2026-12-01 | 413–427 | Read Ch. 23 and checked the final page. Topics include model uncertainty, construct validity, missing data tables, SUTVA, the Pareto plot and the treatment mystery. |

The local continuous page review is complete. Omitted symbols and equations outside the examples logged below still need section-level verification when used. Web-only margin notes and alternate code tabs are supplementary. The PDF generally displays R, so use the web tab for Python or Stata when needed.

## Formula and figure verification

The PDF has rendering omissions as well as duplicate text in extraction. Verify notation on the rendered page, then use the corresponding official book section. Record web recoveries with their URL. See [source verification](../.agents/skills/brm-verify-sources/SKILL.md).
| PDF locator | Reading or verification issue |
| --- | --- |
| p. 14, §1.3 | The three missing math strings in the nutrition analogy are $2+2$, $2+2$, and $2+2=-52$ in order. Checked the render and the [web section](https://theeffectbook.net/ch-TheDesignofResearch.html#why-research-needs-a-design). |
| pp. 30–32, §3.4 | The variance example on p. 30 omits the mean $4.5$, squared-deviation sum $9$, sample variance $9/(4-1)=3$, and cohort standard deviation $\sqrt{153{,}287{,}962}=12{,}380.95$. Figure 3.8 and the calculation give $P_{25}=24{,}700$ and $P_{75}=39{,}800$, while the preceding sentence swaps their labels in both sources. [Web section](https://theeffectbook.net/ch-DescribingVariables.html#summarizing-the-distribution). |
| p. 49, §4.4 | The render omits variables and the simple OLS slope expression $\operatorname{cov}(X,Y)/\operatorname{var}(X)$. Checked the surrounding covariance discussion and the [web section](https://theeffectbook.net/ch-DescribingRelationships.html#line-fitting). |
| p. 86, §7.2, Figure 7.1 | Visually confirmed the original online-class DAG and its gray latent causes. Use the actual figure for edge-level transcription. [Web chapter](https://theeffectbook.net/ch-DrawingCausalDiagrams.html). |
| p. 115, §10.2, Table 10.1 | The PDF omits the displayed arithmetic. The web edition gives $(1+4+3+2)/4=2.5$. [Web section](https://theeffectbook.net/ch-TreatmentEffects.html#different-averages). |
| p. 139, Figures 13.1–13.2 | Checked the two rendered figures. Figure 13.1 draws the residual to the OLS line and the error to the true line. Figure 13.2 has $A$, $B$ and $Z$ as causes of both $X$ and $Y$, and $C$ causes $Y$. The surrounding notation is incomplete in the export. [Web chapter](https://theeffectbook.net/ch-StatisticalAdjustment.html). |
| p. 200, §14.3 | The missing distances in the weighted-match illustration are $21$ and $34$. The illustrative weights are $1/21$ and $1/34$. [Web section](https://theeffectbook.net/ch-Matching.html#matching-in-concept-a-single-matching-variable). |
| pp. 385–386, §21.1.2 | The export drops equations (21.3)–(21.5). The web example gives treated bounds $[0.72,0.82]$ and effect bounds $[0.04,0.34]$. [Web section](https://theeffectbook.net/ch-PartialIdentification.html#establishing-clear-boundaries). |
| p. 427 | The rendered page contains the References heading and build footer. The web References page is also a heading page. Consult the citations in the relevant chapter for bibliography details. [Web References](https://theeffectbook.net/references.html). |
