# ISYE 671: Linear Programming and Network Flows

**Website:** https://zworie.github.io/ISYE671-Sp26/

Open course materials from ISYE 671 as taught in Spring 2026 by Dr. Ziteng Wang, Department of Industrial and Systems Engineering, Northern Illinois University.

ISYE 671 is a graduate course in optimization modeling. It covers the formulation and solution of linear, integer and network flow models, followed by advanced routing models, optimization in machine learning, optimization under uncertainty, large-scale methods and bilevel optimization. Models are implemented in the AMPL modeling language from Python in Google Colab, and generative AI is used as a technical co-pilot whose output students must verify.

## Contents

| Folder | What it holds |
|---|---|
| [`syllabus/`](syllabus/) | The Spring 2026 syllabus (public edition) |
| [`lectures/`](lectures/) | One folder per week: lecture notes, lab notebooks, a study guide and slides where available |
| [`homework/`](homework/) | Homework sets 2, 3, 5, 6 and 7 |
| [`handouts/`](handouts/) | AMPL quick reference guide and two ungraded in-class exercises |
| [`project/`](project/) | Course project requirements and six case studies |
| [`REFERENCES.md`](REFERENCES.md) | Every textbook, paper and tool cited in the materials |

Every document is provided as Markdown (`.md`, for reading on GitHub) and as PDF (for download). Notebooks (`.ipynb`) open in Google Colab.

## Schedule

| Week | Topic | Materials | Homework |
|---|---|---|---|
| 1 | Course overview; introduction to optimization | In-class exercise | |
| 3 | Basic linear optimization models | "What if?" study guide | |
| 4 | Solving linear optimization models in AMPL | Slides, AMPL tutorial lab, AMPL example lab, AMPL quick reference | HW2 |
| 5 | Basic integer optimization models | Notes, in-class exercise | HW3 (Weeks 5–6) |
| 6 | Solving integer optimization models | Notes, lab, modeling exercises | |
| 7–8 | Network flow models | Notes, lab | HW5 |
| 10 | Midterm exam | | |
| 11 | Advanced routing models | Notes, lab | HW6 |
| 12 | Machine learning and optimization | Notes, lab | |
| 13 | Optimization under uncertainty | Two notes, lab | HW7 |
| 14 | Large-scale methods | Notes, lab | |
| 15 | Bilevel optimization; what now? | Two notes, slides | |
| 16–17 | Project presentations; final exam | Project requirements and case studies | |

Weeks 2 and 9 had no class (Martin Luther King Jr. Day and spring recess).

## For students and self-learners

1. Start with the syllabus.
2. Each week, read the notes, then work the lab notebook. Open a notebook in Colab from the **Colab** links on the website, or through `https://colab.research.google.com/github/zworie/ISYE671-Sp26/blob/main/<path>.ipynb`.
3. The homework sets refer to exercises in the lecture notes, the lab notebooks and the course textbook. Solutions are not published.

**AMPL license.** The notebooks use AMPL with the HiGHS or Gurobi solver. The class license used in Spring 2026 is not distributed here. Obtain your own license, for example a free AMPL Community Edition license from <https://ampl.com/ce> (academic options: <https://ampl.com/courses>), and replace `YOUR-AMPL-LICENSE-UUID` in each setup cell with its UUID. Community Edition terms, including any size limits on commercial solvers, are set by AMPL.

## For instructors

- The lecture notes are self-contained and end with their references. Each lab pairs with a lecture note and ends with student exercises left blank.
- AI use is permitted and integrated. The syllabus states the disclosure policy, including shared chat histories.
- Instructor keys, solutions and exams are withheld to protect assessment integrity. Instructors who wish to adopt the course may contact the author.

## What this public edition omits

Homework solutions and keys, the midterm and final exams, homework sets 1 and 4, a worked supplement to the Week 5 Swedish Steel exercise, the Week 3 "Basic LP Models" slide deck (it contains textbook pages), license credentials and student information. Course logistics (dates and deadlines) are kept as an archive of how the course ran; references to the course LMS are generic.

## AI assistance

These materials were prepared by the instructor with the assistance of Claude (Anthropic). Each document carries a disclosure statement. The instructor is responsible for all content and any errors.

## Sources and citation

The course textbook is Rardin, *Optimization in Operations Research* (2nd ed., Pearson, 2016). Several lecture notes reproduce data and models from textbook applications and examples for teaching purposes; each is labeled with its Rardin number. Each lecture note ends with its references; the full list is in [REFERENCES.md](REFERENCES.md).

To cite these materials: Wang, Z. (2026). *ISYE 671: Linear Programming and Network Flows, Spring 2026 course materials.* Northern Illinois University.

## License

Course content (text, figures, PDFs) is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE-CONTENT.md). Code in the notebooks is licensed under the [MIT License](LICENSE). The Northern Illinois University name and logo are trademarks of Northern Illinois University and are not covered by either license. AMPL, Gurobi, INFORMS and Google Colab are the marks of their respective owners. Third-party images in the slides are credited where they appear and are not covered by these licenses.

## Contact

Dr. Ziteng Wang · zwang3@niu.edu · Northern Illinois University

## Updating the website (maintainer notes)

The site is plain HTML generated from the Markdown files and served by GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root). `publish-material/` holds the
assembled public edition; the materials at the repository root are a copy of it.

```bash
pip install pypandoc_binary pyyaml   # once; provides pandoc and a YAML reader
python3 tools/build.py                # regenerates index.html and every *.html page
```

- Everything specific to this course (title, home-page text, weeks, homework, resources) is in
  `course.yml`. To add material, put the file in the right folder and add an entry there.
- `tools/build.py` and `assets/` are the shared site engine from
  [zworie/course-site-template](https://github.com/zworie/course-site-template); avoid course-specific edits there.
- Keep `YOUR-AMPL-LICENSE-UUID` in every notebook; never commit a real license UUID.
- `.gitignore` and `tools/build.py` both block files whose names look like solutions, keys or exams.
