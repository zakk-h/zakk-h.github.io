---
permalink: /
title: "Zakk Heile"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

Hi — I’m **Zakk Heile**. I am a researcher in Professor [Cynthia Rudin’s](https://users.cs.duke.edu/~cynthia/) **Interpretable Machine Learning Lab** at **Duke University**. I have been at Duke since 2023 as a **Computer Science and Mathematics** undergraduate, supported by the **Benjamin N. Duke Merit Scholarship**.

My current research focuses on **optimization problems for interpretable machine learning**, and I am also more broadly interested in **discrete optimization**. In many high-stakes settings, **optimal sparse models** can be competitive with black-box models while remaining interpretable, which is critical for responsible decision-making and useful for machine learning practitioners as a way to understand model behavior and motivate hypotheses and future experiments.

I am particularly interested in **Rashomon sets**, which are the sets of all optimal and near-optimal models within a given model class. Rashomon sets are useful for **characterizing variable importance across all near-optimal models**, for **making predictions without imputing missing values**, and for **analyzing disagreements between equally good models**, providing a more complete picture of uncertainty and structure than any single model. PRAXIS (ICML 2026) can exactly or approximately enumerate decision-tree Rashomon sets over binary features, using ideas from rollout and recursive pilot algorithms together with efficient AND/OR graph search, caching, and bitvector operations. ArborEnum (AAAI 2027), the current state-of-the-art algorithm for decision-tree Rashomon sets, builds on this work to handle continuous features directly and adds an anytime version.

I am also interested in **hybrid interpretable models** that can adaptively allocate complexity across a dataset. My work on **Multistage Defer Trees** (NeurIPS 2026) introduces a model class that routes samples through a sequence of sparse decision trees before falling back to a black-box model only when needed.

Previously, I have worked on **geometric data analysis** problems, including **rigid-invariant distances** for comparing distributions, point clouds, and shapes; on **interpretable natural language processing methods** for healthcare applications in traumatic brain injury; and on **real-time particle collision filtering** for deployment on **custom FPGA-based hardware** at CERN’s Large Hadron Collider.

---
