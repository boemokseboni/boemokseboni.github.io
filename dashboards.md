---
layout: default
title: Dashboards
description: "My Tableau work, live and interactive, right here on the site."
permalink: /dashboards/
---
{% assign all = site.dashboards | sort: "order" %}
{% assign featured = all | where: "group", "featured" %}
{% assign main = all | where: "group", "dashboards" %}

<p class="dash-intro">Pick any dashboard to open it live on its own page. You can hover, click and filter just as you would on Tableau Public, without leaving this site.</p>

<h2 id="featured">Featured</h2>
<div class="dash-grid dash-grid-featured">
  {% for d in featured %}{% include dashboard-card.html d=d summary=true %}{% endfor %}
</div>

<h2 id="dashboards">Dashboards</h2>
<div class="dash-grid">
  {% for d in main %}{% include dashboard-card.html d=d summary=true %}{% endfor %}
</div>

<h2 id="exercises">Earlier work & class exercises</h2>
<p class="dash-intro">Smaller builds from my undergraduate Tableau courses. These open on Tableau Public.</p>

<ul class="exercise-list">
  <li><a href="https://public.tableau.com/app/profile/boemo.seboni/viz/AppleMusic24Replay/Final" target="_blank" rel="noopener">Apple Music '24 Replay ↗</a></li>
  <li><a href="https://public.tableau.com/app/profile/boemo.seboni/viz/Mastercard2023SDGProgress/Dashboard1" target="_blank" rel="noopener">Mastercard 2023: Progress on UN Sustainable Development Goals ↗</a></li>
  <li><a href="https://public.tableau.com/app/profile/boemo.seboni/viz/WOW2021W24-DSS416-BoemoSeboni/Dashboard1" target="_blank" rel="noopener">Workout Wednesday 2021, Week 24: 1854 Cholera Outbreak ↗</a></li>
  <li><a href="https://public.tableau.com/app/profile/boemo.seboni/viz/DSS416Midterm-WOW2020W51/WOW2020W51" target="_blank" rel="noopener">Workout Wednesday 2021, Week 51: Average Life Expectancy by Gender ↗</a></li>
  <li><a href="https://public.tableau.com/app/profile/boemo.seboni/viz/DSS416Hexmap/Dashboard1" target="_blank" rel="noopener">College Enrollment by State (2013–14) ↗</a></li>
  <li><a href="https://public.tableau.com/app/profile/boemo.seboni/viz/DSS416-MLBLollipopChart/Sheet1" target="_blank" rel="noopener">MLB Ballpark Beer Prices by Team ↗</a></li>
</ul>

<a class="more-link" href="https://public.tableau.com/app/profile/boemo.seboni/vizzes" target="_blank" rel="noopener">Full Tableau Public profile ↗</a>

<script>
  /* Old links like /dashboards/#sound-and-capital now go to the dashboard's own page */
  (function () {
    var moved = {
      '#diamonds-dashboard': 'natural-vs-lab-grown-diamonds/',
      '#sound-and-capital': 'sound-and-capital/'
    };
    if (moved[location.hash]) location.replace('{{ "/dashboards/" | relative_url }}' + moved[location.hash]);
  })();
</script>
