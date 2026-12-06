---
title: Archive
permalink: /archive/
description: Talks and university teaching by Mustafa Ümit Öner.
redirect_from:
  - /talks/
  - /teaching/
  - /teaching/2022-fall-ain2001
  - /teaching/2022-fall-ari5004
  - /teaching/2022-spring-ari5004
  - /teaching/2023-spring-ain2002
  - /teaching/2023-spring-ain3002
---

# Archive

Talks from my research years and courses I taught at Bahçeşehir University.

## Talks

{% for t in site.data.talks %}
### {{ t.title }}
<ul>
{%- for e in t.events %}
  <li>{{ e }}</li>
{%- endfor %}
</ul>
{% endfor %}

## Teaching

Department of Artificial Intelligence Engineering, Bahçeşehir University, Istanbul.

<ul class="entries">
{%- for c in site.data.teaching %}
  <li>
    <h3>{{ c.code }}: {{ c.title }}</h3>
    <p class="meta">{{ c.level }} · {{ c.term }} · <a href="{{ c.syllabus }}">Syllabus (PDF)</a></p>
  </li>
{%- endfor %}
</ul>
