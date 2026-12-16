---
title: 'Beyond Diamonds: Forecasting Botswana''s Export Opportunities'
description: 'Forecasting which non-diamond exports could diversify Botswana''s economy.'
date: 2026-08-01
type: academic
status: complete
meta: Python & SAS Viya · Aug 2026
tools:
- Python
- SAS
topics:
- Business & Economics
- Machine Learning
- Statistics & Forecasting
- Data Collection & OSINT
image: /assets/images/botswana_export_mix.png
image_alt: 'Stacked bar chart of Botswana''s annual exports, 2000–2023: diamonds and precious stones made up 64–91% of the total every year.'
summary: 'Forecasting which non-diamond exports could diversify Botswana''s economy.'
old_id: botswana-exports
card_tags:
- API Data Collection
- LASSO
- Out-of-Sample Validation
---

<p>Diamonds make up roughly 80% of Botswana's export earnings, and a weakening diamond market has exposed how little the economy is diversified. This project asks which non-diamond export categories show the strongest potential for growth, and how reliably predictive models can identify them.</p>

<ul>
  <li>Collected 24 years (2000–2023) of Botswana trade data from the UN Comtrade API using Python: 98 product categories, 2,352 product-year observations</li>
  <li>Engineered lag, growth, trend, volatility, and trade-position features, with a chronological train/validation split to prevent data leakage</li>
  <li>Trained and compared eight models in SAS Viya: linear, stepwise, and LASSO regression, decision tree, random forest, gradient boosting, neural network, and SVM (SVM had the best validation R² = 0.81)</li>
  <li>Tested the forecasts against official Statistics Botswana 2024–2025 figures that the models never saw: LASSO was far more accurate in the real world (2.97% error on total exports vs. SVM's 37.69%), and the results identified two investable diversification clusters for Botswana</li>
</ul>

<ul class="tags">
  <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis, automation and machine learning. In this project, it pulled 24 years of trade data from the UN and prepared it for modeling.">Python</li>
  <li tabindex="0" data-tip="Python library for loading, cleaning and reshaping tables of data. In this project, it built the 2,352-row product-by-year dataset and its lag, growth and volatility features.">pandas</li>
  <li tabindex="0" data-tip="Python library for pulling text and tables out of PDF files. In this project, it read official Statistics Botswana reports to get the 2024–2025 figures.">pdfplumber</li>
  <li tabindex="0" data-tip="Requesting data directly from an online service with code. In this project, the source was the United Nations&#x27; global trade database (UN Comtrade).">API Data Collection</li>
  <li tabindex="0" data-tip="SAS&#x27;s cloud analytics platform for building and comparing models. In this project, all eight models were trained and compared in it.">SAS Viya</li>
  <li tabindex="0" data-tip="Predicting future values from past data. In this project, it predicted export values for each of 98 product categories.">Forecasting</li>
  <li tabindex="0" data-tip="Regression that shrinks weak predictors to zero, keeping only the ones that matter. In this project, it was the most accurate model on real 2024–2025 data (2.97% error on total exports).">LASSO</li>
  <li tabindex="0" data-tip="Checking predictions against data the model never saw during training. In this project, forecasts were checked against official 2024–2025 figures released after the models were built.">Out-of-Sample Validation</li>
</ul>

<div class="proj-links">
  <a class="project-link" href="{{ '/botswana-export-diversification/Export_Diversification_Paper_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Paper (PDF)</a>
  <a class="project-link" href="{{ '/botswana-export-diversification/Export_Diversification_Presentation_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📊 Presentation (PDF)</a>
  <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/botswana-export-diversification/Export_Diversification_Pipeline_Seboni.ipynb" target="_blank" rel="noopener">💻 Data & Modeling Pipeline</a>
  <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/botswana-export-diversification/Statistics_Botswana_Validation_Seboni.ipynb" target="_blank" rel="noopener">💻 Forecast Validation</a>
  <a class="project-link" href="{{ '/botswana-export-diversification/Export_Diversification_Presentation_Seboni.pptx' | relative_url }}">📊 Slides (PowerPoint)</a>
</div>

<p class="proj-note">Code developed with AI assistance.</p>
