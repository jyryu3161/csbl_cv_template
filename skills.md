---
layout: default
title: Skills
---

## Skills

<!-- _data/skills.yml 파일을 수정하세요. -->
{% for group in site.data.skills %}
<div class="skill-group">
  <h3>{{ group[0] }}</h3>
  <ul class="tag-list">
    {% for skill in group[1] %}
    <li>{{ skill }}</li>
    {% endfor %}
  </ul>
</div>
{% endfor %}
