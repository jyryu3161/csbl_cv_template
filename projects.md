---
layout: default
title: Projects
---

## Projects

<!-- _data/projects.yml 파일을 수정하세요. 최근 것부터 위에 작성합니다. -->
<ul class="entry-list">
  {% for p in site.data.projects %}
  <li class="entry">
    <div class="entry-year">{{ p.year }}</div>
    <div class="entry-body">
      <strong>{{ p.title }}</strong>
      <div class="meta">{{ p.description }}</div>
    </div>
  </li>
  {% endfor %}
</ul>
