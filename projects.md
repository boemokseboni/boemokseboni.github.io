---
layout: default
title: Projects
description: "Hover or tap a skill to see what it means. Click a chart to enlarge it."
permalink: /projects/
---

<!-- Filter bar: buttons are built automatically from each card's data-tools list -->
<div class="proj-filter" role="group" aria-label="Filter projects by tool"><span class="filter-label">Filter by tool</span></div>

<!-- ============ ACADEMIC ============ -->
<section class="proj-group">

<h2 id="academic">Academic</h2>

<article class="proj" id="botswana-exports" data-tools="Python, SAS">
  <a class="proj-img lightbox-link" href="{{ '/assets/images/botswana_export_mix.png' | relative_url }}">
    <span class="img-wrap">
      <img src="{{ '/assets/images/botswana_export_mix.png' | relative_url }}" alt="Stacked bar chart of Botswana's annual exports, 2000–2023: diamonds and precious stones made up 64–91% of the total every year.">
      <span class="hint">Click to enlarge</span>
    </span>
  </a>
  <div class="proj-body">
    <p class="proj-meta">Python & SAS Viya · Aug 2026</p>
    <h3 class="proj-title">Forecasting Botswana's Export Diversification Opportunities</h3>

    <p>Diamonds make up roughly 80% of Botswana's export earnings, and a weakening diamond market has exposed how little the economy is diversified. This project asks which non-diamond export categories show the strongest potential for growth, and how reliably predictive models can identify them.</p>

    <ul>
      <li>Collected 24 years (2000–2023) of Botswana trade data from the UN Comtrade API using Python: 98 product categories, 2,352 product-year observations</li>
      <li>Engineered lag, growth, trend, volatility, and trade-position features, with a chronological train/validation split to prevent data leakage</li>
      <li>Trained and compared eight models in SAS Viya: linear, stepwise, and LASSO regression, decision tree, random forest, gradient boosting, neural network, and SVM (best validation R² = 0.81)</li>
      <li>Tested the forecasts against official Statistics Botswana 2024–2025 figures that the models never saw</li>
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
  </div>
</article>

<article class="proj" id="quantmod" data-tools="R">
  <a class="proj-img lightbox-link" href="{{ '/assets/images/quantmod_msft_2020.png' | relative_url }}">
    <span class="img-wrap">
      <img src="{{ '/assets/images/quantmod_msft_2020.png' | relative_url }}" alt="Microsoft's 2020 stock price chart with 20- and 50-day moving averages and trading volume.">
      <span class="hint">Click to enlarge</span>
    </span>
  </a>
  <div class="proj-body">
    <p class="proj-meta">R · Oct 2026</p>
    <h3 class="proj-title">Stock & Economic Data Analysis with quantmod</h3>

    <p>A walkthrough of the <strong>quantmod</strong> package, a financial modeling tool for R. The project pulls live data from Yahoo Finance and the Federal Reserve (FRED), then explores and visualizes it:</p>

    <ul>
      <li>Retrieved Microsoft (MSFT) stock prices and the U.S. unemployment rate (2016–2026) using <code>getSymbols()</code></li>
      <li>Explored closing and adjusted prices with summary statistics</li>
      <li>Built candlestick and line charts, adding 20- and 50-day simple moving averages as technical indicators</li>
      <li>Calculated yearly and monthly returns, including a month-by-month breakdown of 2020</li>
    </ul>

    <ul class="tags">
      <li tabindex="0" data-tip="Programming language built for statistics and data visualization. In this project, all data retrieval, analysis and charts were done in R.">R</li>
      <li tabindex="0" data-tip="R package for downloading, charting and analyzing financial market data. In this project, it pulled stock and economic data with getSymbols() and drew the charts.">quantmod</li>
      <li tabindex="0" data-tip="Free source of historical stock prices. In this project, it supplied Microsoft (MSFT) prices from 2016 to 2026.">Yahoo Finance</li>
      <li tabindex="0" data-tip="The Federal Reserve Bank of St. Louis&#x27;s economic database. In this project, it supplied the U.S. unemployment rate.">FRED</li>
      <li tabindex="0" data-tip="Data recorded over time, analyzed for trends and changes. In this project, daily prices were summarized into yearly and monthly returns.">Time Series</li>
      <li tabindex="0" data-tip="The average of the last N days&#x27; prices, used to smooth out daily noise and show the trend. In this project, 20- and 50-day averages were added to the price chart.">Moving Averages</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/r-quantmod-presentation/Quantmod_Presentation_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Presentation (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/r-quantmod-presentation/Quantmod_Presentation_Code_Seboni.R" target="_blank" rel="noopener">💻 R Code</a>
      <a class="project-link" href="{{ '/r-quantmod-presentation/Quantmod_Demo_Seboni.mp4' | relative_url }}" target="_blank" rel="noopener">🎥 Demo Video</a>
      <a class="project-link" href="{{ '/r-quantmod-presentation/Quantmod_Presentation_Seboni.pptx' | relative_url }}">📊 Slides (PowerPoint)</a>
    </div>
  </div>
</article>

<article class="proj" id="diamond-pricing" data-tools="Python, JMP, Tableau">
  <a class="proj-img lightbox-link" href="{{ '/assets/images/diamond_price_gap.png' | relative_url }}">
    <span class="img-wrap">
      <img src="{{ '/assets/images/diamond_price_gap.png' | relative_url }}" alt="Median listing price by carat band, natural vs. lab-grown diamonds: the natural premium grows from 1.9 times to 8.1 times as carat size increases.">
      <span class="hint">Click to enlarge</span>
    </span>
  </a>
  <div class="proj-body">
    <p class="proj-meta">Python & JMP · Jul 2026</p>
    <h3 class="proj-title">Beyond the 4Cs: Provenance, Production Method & Diamond Pricing</h3>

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
      <li tabindex="0" data-tip="Software for building interactive dashboards and data visualizations. In this project, the companion dashboard is on the Dashboards page.">Tableau</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/diamond-pricing-analysis/Diamond_Pricing_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/diamond-pricing-analysis/Diamond_Data_Collection_Seboni.ipynb" target="_blank" rel="noopener">💻 Data Collection Notebook</a>
      <a class="project-link" href="{{ '/dashboards/#diamonds-dashboard' | relative_url }}">📈 Tableau Dashboard</a>
    </div>

    <p class="proj-note">Code developed with AI assistance.</p>
  </div>
</article>

</section>
