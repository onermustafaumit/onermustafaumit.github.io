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

At Peak Games I work on player behavior, game systems and personalization. Broadly, the questions are:

- How do players actually experience a game, and how does that differ from player to player?
- Which parts of a game's systems shape that experience, and how can we measure their effect reliably?
- How can a game adapt to the person playing it without becoming opaque or unfair?

This work sits between data science and game design. Its value depends on close collaboration with the people who build the game, and on being clear about what the data does and does not show. I keep the specifics of internal work confidential.

## Medical AI and computational pathology {#pathology}

<p class="kicker">Research</p>

Before games, I worked on machine learning for digital histopathology, mainly **multiple instance learning**: training on whole-slide labels while reasoning about individual tissue regions. Selected contributions:

- **Weakly supervised clustering by exploiting unique class count**, ICLR 2020. Recovers class structure when the only supervision is how many distinct classes a bag of examples contains. [Paper](https://openreview.net/forum?id=B1xIj3VYvr)
- **Spatially resolved tumor purity maps**, *Patterns* 2022. Predicts tumor purity from routine slides and maps how it varies within a tissue sample, across several cancer types. [Paper](https://doi.org/10.1016/j.patter.2021.100399)
- **An AI-assisted tool for prostate cancer diagnosis**, *Patterns* 2022. Built for low-grade and low-volume cases, with open code and data. [Paper](https://doi.org/10.1016/j.patter.2022.100642)
- **Distribution-based MIL pooling filters**, *Medical Image Analysis* 2023. Compares how patch-level evidence is combined into slide-level decisions. [Paper](https://doi.org/10.1016/j.media.2023.102813)

Full list: [Research](/research/).
