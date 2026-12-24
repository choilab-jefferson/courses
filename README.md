# courses

Meta-repository grouping **8 open, copyright-clean Computer Science courses (56 runnable Google Colab notebooks)** from **CHOI Lab** (Wookjin Choi, Ph.D.).

> **Web Portal:** [https://qradiomics.com/courses/](https://qradiomics.com/courses/)  
> **Copyright & Open License:** All text, code, exercises, and generated figures are **newly authored original works** — **MIT** (code) / **CC BY 4.0** (narrative & diagrams).

## Submodules

| Course | Repository | Chapters | Historical Reference |
|---|---|---|---|
| [Introduction to Programming](intro-programming/) | [`choilab-jefferson/intro-programming`](https://github.com/choilab-jefferson/intro-programming) | 7 | VSU CSCI 150 — Fall 2020 |
| [Discrete Structures](discrete-structures/) | [`choilab-jefferson/discrete-structures`](https://github.com/choilab-jefferson/discrete-structures) | 7 | VSU CSCI 281 — Spring 2020, Spring 2021 |
| [Data Structures](data-structures/) | [`choilab-jefferson/data-structures`](https://github.com/choilab-jefferson/data-structures) | 7 | VSU CSCI 287 — Fall 2019, Fall 2020 |
| [Algorithms & Advanced Data Structures](algorithms/) | [`choilab-jefferson/algorithms`](https://github.com/choilab-jefferson/algorithms) | 7 | VSU CSCI 392 / 592 — Fall 2019, Spring 2020, Spring 2021 |
| [Computer Networks](computer-networks/) | [`choilab-jefferson/computer-networks`](https://github.com/choilab-jefferson/computer-networks) | 7 | VSU CSCI 445 / 545 — Fall 2020 |
| [Parallel & Distributed Programming](parallel-programming/) | [`choilab-jefferson/parallel-programming`](https://github.com/choilab-jefferson/parallel-programming) | 7 | VSU CSCI 471 — Fall 2021 |
| [Introduction to Machine Learning](intro-machine-learning/) | [`choilab-jefferson/intro-machine-learning`](https://github.com/choilab-jefferson/intro-machine-learning) | 7 | VSU CSCI 643 — Spring 2021 |
| [Introduction to Deep Learning](intro-deep-learning/) | [`choilab-jefferson/intro-deep-learning`](https://github.com/choilab-jefferson/intro-deep-learning) | 7 | VSU CSCI 640 — Fall 2021 |

## Clone Everything

```bash
git clone --recurse-submodules https://github.com/choilab-jefferson/courses.git
```

To pull updates across all course submodules:

```bash
git submodule update --remote --merge
```

*(Individual course repositories also work standalone and support one-click **Open in Colab** directly from each repository and from [qradiomics.com/courses/](https://qradiomics.com/courses/).)*
