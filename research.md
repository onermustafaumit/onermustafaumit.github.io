---
title: Research
permalink: /research/
description: Selected research by Mustafa Ümit Öner on machine learning for digital histopathology, with plain-language summaries.
---

# Research

Most of my research is on machine learning for **digital histopathology**, and especially on **weak supervision**: learning from labels that describe a whole slide or patient rather than each region a model sees. Below are a few representative papers, each with a short plain-language note.

<ol class="pubs">
{%- for p in site.data.publications -%}
  {%- if p.featured %}{% include pub.html pub=p summary=true %}{% endif -%}
{%- endfor %}
</ol>

[All publications →](/research/publications/)

You can also find my work on [Google Scholar](https://scholar.google.com/citations?user=ELQAk70AAAAJ) and [ORCID](https://orcid.org/0000-0003-4252-9167). Older talks and teaching material are in the [archive](/archive/).
