---
layout: default
title: Awards
---

## Awards

<!-- _data/awards.yml 파일을 수정하세요. 최근 것부터 위에 작성합니다. -->
<ul class="entry-list">
  {% for a in site.data.awards %}
  <li class="entry">
    <div class="entry-year">{{ a.year }}</div>
    <div class="entry-body">
      <strong>{{ a.title }}</strong>
      <div class="meta">{{ a.meta }}</div>
    </div>
  </li>
  {% endfor %}
</ul>
