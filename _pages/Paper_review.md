---
title: 논문리뷰
permalink: /categories/Paper_review/
layout: archive
author_profile: true
paper_index: true
---

{% include paper-posts.html %}
{% assign keys = site.data.paper_fields | map: "key" %}
{% assign others = "" | split: "," %}
{% for paper in papers %}
  {% unless keys contains paper.field %}
    {% assign others = others | push: paper %}
  {% endunless %}
{% endfor %}
<section class="reviews" aria-label="논문리뷰 목록">
  <div class="reviews-nav" role="group" aria-label="분야 선택" hidden>
    {% include paper-group.html posts=papers title="전체" key="all" %}
    {% for field in site.data.paper_fields %}
      {% assign group = papers | where: "field", field.key %}
      {% assign label = field.title | split: " (" | first %}
      {% include paper-group.html posts=group title=label key=field.key %}
    {% endfor %}
    {% if others.size > 0 %}
      {% include paper-group.html posts=others title="기타" key="other" %}
    {% endif %}
  </div>
  <div class="reviews-info">
    <span aria-live="polite">전체 {{ papers.size }}편 · 최근 {{ papers.first.date | date: "%Y.%m.%d" }}</span>
    <a hidden>읽기 순서와 해설</a>
    <button hidden type="button" aria-controls="reviews-list" aria-expanded="true">접기</button>
  </div>
  <noscript>
    {% for field in site.data.paper_fields %}
      <a href="{{ '/paper-review/' | append: field.key | append: '/' | relative_url }}">{{ field.title }}</a>
    {% endfor %}
  </noscript>
  <div id="reviews-list">
    {% for paper in papers %}
      {% assign picture = paper.header.teaser | default: paper.header.image %}
      {% assign title = paper.title | strip %}
      {% assign suffix = title | slice: -13, 13 | downcase %}
      {% if suffix == " paper review" %}
        {% assign length = title.size | minus: 13 %}
        {% assign title = title | slice: 0, length %}
      {% endif %}
      <article data-topic="{% if keys contains paper.field %}{{ paper.field }}{% else %}other{% endif %}">
        <h2><a href="{{ paper.url | relative_url }}">{{ title | escape }}</a></h2>
        {% if picture %}
          <a class="reviews-image" href="{{ paper.url | relative_url }}" tabindex="-1" aria-hidden="true">
            <img loading="lazy" width="168" height="108" src="{{ picture | relative_url }}" alt="">
          </a>
        {% endif %}
        <time datetime="{{ paper.date | date_to_xmlschema }}">{{ paper.date | date: "%Y.%m.%d" }}</time>
        <p>{{ paper.excerpt | markdownify | strip_html | normalize_whitespace | truncate: 180 | escape }}</p>
      </article>
    {% endfor %}
  </div>
</section>
{% include paper-filter.html %}
