---
layout: default
title: Education
---

## Education

<!-- _data/education.yml 파일을 수정하세요. 최근 것부터 위에 작성합니다. -->
<ul class="entry-list">
  {% for e in site.data.education %}
  <li class="entry">
    <div class="entry-year">{{ e.year }}</div>
    <div class="entry-body">
      <strong>{{ e.degree }}, {{ e.field }}</strong>
      <div class="meta">{{ e.school }}</div>
    </div>
  </li>
  {% endfor %}
</ul>
