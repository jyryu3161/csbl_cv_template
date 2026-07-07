---
layout: default
title: Home
---

<div class="profile">
  <img class="avatar" src="{{ '/assets/images/profile.png' | relative_url }}" alt="{{ site.title }}">
  <div class="profile-info">
    <h1>{{ site.title }}</h1>
    <p class="tagline">{{ site.tagline }}</p>
    {% include contact-icons.html %}
    <p><a href="{{ '/assets/cv.pdf' | relative_url }}">Download CV (PDF)</a></p>
  </div>
</div>

## About

<!-- 100~150단어, 3~5줄 자기소개를 작성하세요. -->
I am a graduate student in the Computational Systems Biology Lab, working on
computational methods for drug discovery and systems biology. I am interested
in building data-driven models that bridge machine learning and biological
discovery, and I enjoy developing open, reproducible research software.

## Research Interests

<!-- 최대 5개까지 작성하세요. -->
<ul class="tag-list">
  {% for topic in site.research_interests %}
  <li>{{ topic }}</li>
  {% endfor %}
</ul>
