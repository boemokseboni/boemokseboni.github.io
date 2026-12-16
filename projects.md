---
layout: default
title: Projects
description: "Personal and academic analytics work. Pick any project to read the full write-up."
permalink: /projects/
---
{%- comment -%}
  Every project is one file in _projects/. To add one, copy an existing file,
  change the front matter and write-up, and it appears here automatically.
  type: personal or academic · status: in-progress or complete · topics feed the filter.
  date: YYYY-MM-DD sets the order (newest first) · card_tags: the three tags on the card.
{%- endcomment -%}
{% assign all = site.projects | sort: "date" | reverse %}
{% assign personal = all | where: "type", "personal" %}
{% assign academic = all | where: "type", "academic" %}

<!-- Filter bar: the Topic buttons are built automatically from each project's topics -->
<div class="proj-filter" role="group" aria-label="Filter projects">
  <div class="filter-row" data-filter="show"><span class="filter-label">Show</span></div>
  <div class="filter-row" data-filter="topic"><span class="filter-label">Topic</span></div>
</div>

<section class="proj-group">
<h2 id="personal">Personal</h2>
<div class="pgrid">
  {% for p in personal %}{% include project-card.html p=p %}{% endfor %}
</div>
</section>

<section class="proj-group">
<h2 id="academic">Academic</h2>
<div class="pgrid">
  {% for p in academic %}{% include project-card.html p=p %}{% endfor %}
</div>
</section>

<p class="filter-empty" hidden>No projects match those filters.</p>

<script>
  /* Old links like /projects/#kohls-strategy now go to the project's own page */
  (function () {
    var moved = { {% for p in all %}'#{{ p.old_id }}': '{{ p.url | relative_url }}'{% unless forloop.last %}, {% endunless %}{% endfor %} };
    if (moved[location.hash]) location.replace(moved[location.hash]);
  })();
</script>
