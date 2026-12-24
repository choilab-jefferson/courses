# courses

Meta-repository grouping the open, copyright-clean Computer Science course repositories from **CHOI Lab** (Wookjin Choi, Ph.D.).

> **Web Portal:** [https://qradiomics.com/courses/](https://qradiomics.com/courses/)  
> **Copyright & Open License:** All text, code, exercises, and generated figures are **newly authored original works** — **MIT** (code) / **CC BY 4.0** (narrative & diagrams).

## Submodules

| Course | Repository | Chapters | Historical Reference |
|---|---|---|---|
| [Discrete Structures](discrete-structures/) | [`choilab-jefferson/discrete-structures`](https://github.com/choilab-jefferson/discrete-structures) | 6 | VSU CSCI 281 — Spring 2020, Spring 2021 |
| [Algorithms & Advanced Data Structures](algorithms/) | [`choilab-jefferson/algorithms`](https://github.com/choilab-jefferson/algorithms) | 7 | VSU CSCI 392 / 592 — Fall 2019, Spring 2020, Spring 2021 |
| [Parallel & Distributed Programming](parallel-programming/) | [`choilab-jefferson/parallel-programming`](https://github.com/choilab-jefferson/parallel-programming) | 6 | VSU CSCI 471 — Fall 2021 |
| [Introduction to Machine Learning](intro-machine-learning/) | [`choilab-jefferson/intro-machine-learning`](https://github.com/choilab-jefferson/intro-machine-learning) | 6 | VSU CSCI 643 — Spring 2021 |
| [Introduction to Deep Learning](intro-deep-learning/) | [`choilab-jefferson/intro-deep-learning`](https://github.com/choilab-jefferson/intro-deep-learning) | 6 | VSU CSCI 640 — Fall 2021 |

## Clone Everything

```bash
git clone --recurse-submodules https://github.com/choilab-jefferson/courses.git
```

To pull updates across all course submodules:

```bash
git submodule update --remote --merge
```

*(Note: Individual course repositories also work standalone and support one-click **Open in Colab** directly from each repository and from [qradiomics.com/courses/](https://qradiomics.com/courses/).)*
