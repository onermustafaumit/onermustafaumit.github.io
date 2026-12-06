---
title: Selected work
permalink: /work/
description: Three themes from Mustafa Ümit Öner's work. Patient modeling and player modeling, game personalization, and computational pathology.
redirect_from:
  - /portfolio/
---

# Selected work

Three themes rather than a full catalogue.

## Patient modeling → player modeling {#patient-to-player}

<p class="kicker">The bridge</p>

In computational pathology you almost never get the labels you want. A pathologist reports a diagnosis for a slide or a patient, but a model sees thousands of small image regions. My doctoral work focused on that gap. I built models that learn from coarse, group-level labels and still say something useful about the parts and the individual. With colleagues, I also showed that evaluation has to respect the individual. If data from the same patient appears in both training and test sets, results can look better than they really are ([medRxiv, 2020](https://doi.org/10.1101/2020.04.23.20076406)).

Player data poses many of the same questions in a different setting:

- **Signals are indirect.** We observe actions and outcomes, not intentions or enjoyment.
- **Labels are aggregate.** Many useful outcomes are defined over sessions, cohorts or time windows, not single events.
- **The individual is the unit.** Splitting, validating and interpreting models per player matters, just as it does per patient.

The parallel is in method, not stakes. A misjudged game experience is nothing like a misdiagnosis. But the habits carry over directly: careful problem framing, honest evaluation, and models whose outputs a domain expert can question.

## Player behavior and game personalization {#personalization}

<p class="kicker">Current focus</p>

At Peak Games my focus is game AI, especially **player segmentation** and **personalized level generation**. The broad questions are:

- How do players actually experience a game, and how does that differ from player to player?
- Which groups of players have meaningfully different needs, and how do we find them from play data?
- How can game content, such as levels, adapt to the person playing it while staying fair and understandable?
- How do we test these ideas carefully in a live game, so decisions rest on evidence?

This work sits between data science and game design. It depends on data pipelines and experimentation that run in live games, and on close collaboration with product and engineering teams. I keep the specifics of internal work confidential.

## Medical AI and computational pathology {#pathology}

<p class="kicker">Research</p>

Before games, I worked on machine learning for digital histopathology. Most of it used **multiple instance learning**: a gigapixel slide is treated as a bag of thousands of image patches that shares one diagnostic label, and the model has to learn which patches matter. Selected contributions:

- **Weakly supervised clustering by exploiting unique class count**, ICLR 2020. We showed that the number of distinct classes in a group of examples is enough supervision to cluster the individual examples. In practice the approach came close to fully supervised models, including for segmenting breast-cancer metastases. [Paper](https://openreview.net/forum?id=B1xIj3VYvr)
- **Spatially resolved tumor purity maps**, *Patterns* 2022. We predicted the share of cancer cells in a sample from routine H&E slides, agreeing closely with genomic measurements across eight TCGA cohorts and a Singapore cohort. The model also maps how purity varies within the tissue. [Paper](https://doi.org/10.1016/j.patter.2021.100399)
- **AI-assisted prostate cancer diagnosis**, *Patterns* 2022. A multi-resolution model helps pathologists find the few malignant glands in low-grade, low-volume biopsies, and it held up in external validation. We released the first public histopathology dataset of prostate cancer patients of Asian ancestry. [Paper](https://doi.org/10.1016/j.patter.2022.100642)
- **Distribution-based MIL pooling filters**, *Medical Image Analysis* 2023. These filters summarize patch features as distributions rather than a mean or maximum. We proved they are more expressive, and they performed as well or better on lymph-node metastasis tasks. [Paper](https://doi.org/10.1016/j.media.2023.102813)
- **Patient-level data segregation**, medRxiv 2020. We showed that splitting slides rather than patients between training and test sets leaks information and inflates results. Models should be judged on patients they have never seen. [Preprint](https://doi.org/10.1101/2020.04.23.20076406)

Full list: [Research](/research/).
