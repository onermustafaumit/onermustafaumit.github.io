---
title: "Work: player modeling and personalization"
permalink: /work/
description: Player segmentation and personalized level generation at Peak Games, and how methods from medical AI carry over to player modeling.
redirect_from:
  - /portfolio/
---

# Work

What I work on now, and the research behind how I approach it.

## Player behavior and game personalization {#personalization}

<p class="kicker">Now</p>

At Peak Games my focus is game AI, especially **player segmentation** and **personalized level generation**. The broad questions are:

- How do players actually experience a game, and how does that differ from player to player?
- Which groups of players have meaningfully different needs, and how do we find them from play data?
- How can game content, such as levels, adapt to the person playing it while staying fair and understandable?
- How do we test these ideas carefully in a live game, so decisions rest on evidence?

The methods carry over from my research: learning from aggregate labels, evaluating per individual, and keeping models interpretable enough for designers to question.

This work sits between data science and game design. It depends on data pipelines and experimentation that run in live games, and on close collaboration with product and engineering teams. I keep the specifics of internal work confidential.

## Patient modeling → player modeling {#patient-to-player}

<p class="kicker">The bridge</p>

In computational pathology you almost never get the labels you want. A pathologist reports a diagnosis for a slide or a patient, but a model sees thousands of small image regions. My doctoral work focused on that gap. I built models that learn from coarse, group-level labels and still say something useful about the parts and the individual. With colleagues, I also showed that evaluation has to respect the individual. If data from the same patient appears in both training and test sets, results can look better than they really are ([medRxiv, 2020](https://doi.org/10.1101/2020.04.23.20076406)).

Player data poses many of the same questions in a different setting:

- **Signals are indirect.** We observe actions and outcomes, not intentions or enjoyment.
- **Labels are aggregate.** Many useful outcomes are defined over sessions, cohorts or time windows, not single events.
- **The individual is the unit.** Splitting, validating and interpreting models per player matters, just as it does per patient.

The parallel is in method, not stakes. A misjudged game experience is nothing like a misdiagnosis. But the habits carry over directly: careful problem framing, honest evaluation, and models whose outputs a domain expert can question.

## Medical AI and computational pathology {#pathology}

<p class="kicker">Research</p>

Before games, my research was on machine learning for digital histopathology, mostly **multiple instance learning**: learning from a single diagnostic label for a gigapixel slide while working out which of its thousands of patches matter. That work produced models for weakly supervised clustering (ICLR 2020), tumor purity maps across cancer types, prostate cancer diagnosis, and distribution-based pooling. The papers, each with a plain-language summary, are under [Research](/research/).
