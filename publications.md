---
title: Publications
permalink: /research/publications/
description: Full list of publications by Mustafa Ümit Öner.
redirect_from:
  - /publications/
  - /publication/weakly_supervised_clustering
  - /publication/distribution_pooling
---

# Publications

{% assign groups = "journal|Journal and conference papers (peer reviewed);preprint|Preprints;abstract|Conference abstracts (peer reviewed);interview|Interviews" | split: ";" %}
{% for g in groups %}
{% assign key = g | split: "|" | first %}
{% assign heading = g | split: "|" | last %}
{% assign items = site.data.publications | where: "group", key %}
{% if items.size > 0 %}
<h2>{{ heading }}</h2>
<ol class="pubs">
{%- for p in items %}{% include pub.html pub=p %}{% endfor %}
</ol>
{% endif %}
{% endfor %}
