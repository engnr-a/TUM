# Business Research Methods · MGTHN0167

This workspace supports MIM study at TUM Campus Heilbronn with Nick Huntington-Klein’s *The Effect*. Use the course plan and local class materials for the teaching sequence, and the book for the underlying reasoning. Study the chapter first, then move to its exercises and code when ready. Revision notes emphasize assumptions, interpretation, and the distinctions tested by classroom MCQs.

| Location | Use |
| --- | --- |
| [AGENTS.md](AGENTS.md) | BRM Study Agent instructions and workflow links |
| [Textbook/](Textbook/) | Original textbook export |
| [Official/](Official/) | Course PDFs, CSV and student archives |
| [Course map](docs/course-map.md) | Schedule, exercise numbers, teaching evidence and question style |
| [Source register](docs/source-register.md) | Source inventory, provenance, datasets and source-quality issues |
| [Textbook review](docs/textbook-review.md) | PDF chapter ranges and review checkpoints |
| [Study state](docs/study-state.md) | Learner progress and next actions |
| [Session log](docs/session-log.md) | Work completed and decisions |
| [Study index](study/README.md) | Chapter folders and study outputs |
| [Templates](templates/) | Notes, summaries, extracts and exercises |

## Resume on another computer

1. Transfer or check out the **whole TUM repository** through a private channel. Open `BRM/` inside it. From `BRM/`, `git rev-parse --show-toplevel` should return the enclosing TUM checkout. A standalone checkout includes the book in `Textbook/` and the course PDFs, data and coding ZIPs in `Official/`.
2. Read the [shared instructions](../AGENTS.md), then start with the prompt below. If the editor opened at the TUM root, explicitly direct the model to work in `BRM/`.
3. If an official source needs restoring or updating, retrieve the corresponding download from the [TUM Moodle course](https://www.moodle.tum.de/course/view.php?id=123158) using your TUM login. The [online textbook](https://theeffectbook.net/) and the [author’s assignments](https://github.com/NickCH-K/TheEffectAssignments) also work independently of Moodle. For the exact local book export, copy the version identified in the [source register](docs/source-register.md) from your existing checkout or backup.

If you have the local Git commit but lack a remote, make a private transfer bundle from the TUM root. Copy it privately to the second computer and clone the whole repository from it.

```bash
git bundle create ../TUM.bundle --all
# On the second computer, in the directory containing the copied bundle:
git clone TUM.bundle TUM
cd TUM/BRM
git rev-parse --show-toplevel
```

## Tools

For reading, use a Markdown viewer with LaTeX support, a PDF viewer and a ZIP utility. For text and image inspection, MuPDF can extract a page with `mutool draw -F txt "path/to/source.pdf" 12` and render it with `mutool draw -r 144 -o /tmp/brm-page-%d.png "path/to/source.pdf" 12`. Poppler’s `pdftotext` and `pdftoppm` are equivalent options. Store generated review files outside version control.

For coding, use Git and Python 3. From `BRM/` on Linux or macOS:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install notebook pandas numpy matplotlib statsmodels scipy seaborn
python -m notebook
```

On Windows use `py -m venv .venv` and `.\.venv\Scripts\python.exe -m pip install notebook pandas numpy matplotlib statsmodels scipy seaborn`, then launch Jupyter with the same Python executable and `-m notebook`. Extract each ZIP into its own working directory and keep the notebook and its CSV together. Use a working copy for answers. Run cells from the top and use the exact bundled CSV. For textbook-only code, check the selected chunk’s imports and install `causaldata` separately if needed.

## Startup prompt

> Work as the BRM Study Agent for MGTHN0167 in `BRM/` of the shared TUM checkout. Read the shared and BRM `AGENTS.md` files, then `BRM/docs/course-map.md`, `BRM/docs/study-state.md`, and recent entries in `BRM/docs/session-log.md`. Consult `BRM/docs/source-register.md` and the relevant `BRM/.agents/skills/*/SKILL.md` before using sources or editing notes. Continue from my current request and keep my learning progress separate from the source review.

For an agent without skill discovery, open the relevant linked `SKILL.md` as a normal Markdown file and follow its procedure. There is no global installation step.
