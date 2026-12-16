---
title: 'The Price of Provenance: Origin, Production Method & Diamond Value'
description: 'A statistical study of how origin and production method affect diamond prices.'
date: 2026-07-01
type: academic
status: complete
meta: Python & JMP · Jul 2026
tools:
- Python
- JMP
topics:
- Business & Economics
- Statistics & Forecasting
- Data Collection & OSINT
image: /assets/images/diamond_price_gap.png
image_alt: 'Median listing price by carat band, natural vs. lab-grown diamonds: the natural premium grows from 1.9 times to 8.1 times as carat size increases.'
summary: 'A statistical study of how origin and production method affect diamond prices.'
old_id: diamond-pricing
card_tags:
- Web Scraping
- Regression
- PCA
---

<p>Is a diamond's price really just carat, cut, color, and clarity? This project tests whether a diamond's country of origin and production method (natural vs. lab-grown) still affect price once its physical quality is accounted for, a question with real consequences for diamond-dependent economies like Botswana.</p>

<ul>
  <li>Collected 187,579 diamond listings (94,448 natural, 93,131 lab-grown) across 26 variables using Python</li>
  <li>Applied ANOVA, multiple linear regression, stepwise regression, principal components analysis, and logistic regression in JMP</li>
  <li>Final pricing model explained 90% of price variation (R² = 0.90)</li>
  <li>Found that natural and lab-grown diamonds are effectively two different markets: natural prices lean on color and cut precision, while lab-grown prices lean on clarity</li>
</ul>

<ul class="tags">
  <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis, automation and machine learning. In this project, it collected and cleaned the diamond listings.">Python</li>
  <li tabindex="0" data-tip="Collecting data automatically from public websites with code. In this project, it gathered 187,579 diamond listings across 26 variables.">Web Scraping</li>
  <li tabindex="0" data-tip="Python library for loading, cleaning and reshaping tables of data. In this project, it cleaned and organized the listings before modeling.">pandas</li>
  <li tabindex="0" data-tip="SAS&#x27;s point-and-click statistics software for exploring data and building models. In this project, all of the statistical modeling was done in JMP.">JMP</li>
  <li tabindex="0" data-tip="Analysis of variance: tests whether the average differs across several groups. In this project, it tested whether prices differ by country of origin and production method.">ANOVA</li>
  <li tabindex="0" data-tip="Models how several factors together drive an outcome. In this project, the final pricing model explained 90% of price variation (R² = 0.90).">Regression</li>
  <li tabindex="0" data-tip="Principal components analysis: condenses many related variables into a few summary dimensions. In this project, it was one of five statistical methods applied in JMP.">PCA</li>
</ul>

<div class="proj-links">
  <a class="project-link" href="{{ '/diamond-pricing-analysis/Diamond_Pricing_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
  <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/diamond-pricing-analysis/Diamond_Data_Collection_Seboni.ipynb" target="_blank" rel="noopener">💻 Data Collection Notebook</a>
  <a class="project-link" href="{{ '/dashboards/natural-vs-lab-grown-diamonds/' | relative_url }}">📈 Related Dashboard (separate dataset)</a>
</div>

<p class="proj-note">Code developed with AI assistance.</p>
