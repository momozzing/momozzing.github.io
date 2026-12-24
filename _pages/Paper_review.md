---
title: "📄 논문리뷰"
permalink: /categories/Paper_review/
layout: archive
author_profile: true
---

{% include paper-posts.html %}
{% assign keys = site.data.paper_fields | map: "key" %}
{% assign others = "" | split: "," %}
{% for paper in papers %}
  {% unless keys contains paper.field %}
    {% assign others = others | push: paper %}
  {% endunless %}
{% endfor %}
<div class="paper-fields">
  {% for field in site.data.paper_fields %}
    {% assign group = papers | where: "field", field.key %}
    {% include paper-group.html posts=group title=field.title key=field.key %}
  {% endfor %}
  {% if others.size > 0 %}
    {% include paper-group.html posts=others title="기타" %}
  {% endif %}
  <details name="paper-view">
    <summary>최신순 논문리뷰 <small>{{ papers.size }}편</small></summary>
    {% include topic-list.html category="Paper review" %}
  </details>
</div>
