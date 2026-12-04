---
layout: default
title: Projects
description: "Hover or tap a skill to see what it means. Click a chart to enlarge it."
permalink: /projects/
---

<!-- ============ ACADEMIC ============ -->
## Academic

<article class="proj" id="botswana-exports">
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
      <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis.">Python</li>
      <li tabindex="0" data-tip="Python library for loading, cleaning and reshaping tables of data.">pandas</li>
      <li tabindex="0" data-tip="Python library for pulling text and tables out of PDF files; used here to read official Statistics Botswana reports.">pdfplumber</li>
      <li tabindex="0" data-tip="Requesting data directly from an online service. Here: the United Nations' global trade database (UN Comtrade).">API data collection</li>
      <li tabindex="0" data-tip="SAS's cloud analytics platform, used here to train and compare the eight models.">SAS Viya</li>
      <li tabindex="0" data-tip="Predicting future values from past data, here export values by product category.">Forecasting</li>
      <li tabindex="0" data-tip="Regression that shrinks weak predictors to zero, keeping only the ones that matter. It was the most accurate model on real 2024–2025 data.">LASSO</li>
      <li tabindex="0" data-tip="Checking predictions against data the model never saw during training, to test how it performs in the real world.">Out-of-sample validation</li>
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

<article class="proj" id="quantmod">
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
      <li tabindex="0" data-tip="Programming language built for statistics and data visualization.">R</li>
      <li tabindex="0" data-tip="R package for downloading, charting and analyzing financial market data.">quantmod</li>
      <li tabindex="0" data-tip="Source of historical stock prices, pulled here for Microsoft (MSFT).">Yahoo Finance</li>
      <li tabindex="0" data-tip="The Federal Reserve Bank of St. Louis's economic database, the source of the U.S. unemployment rate used here.">FRED</li>
      <li tabindex="0" data-tip="Data recorded over time, analyzed for trends and changes.">Time series</li>
      <li tabindex="0" data-tip="Averages of the last 20 and 50 trading days, used to smooth out daily noise and show the trend.">Moving averages</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/r-quantmod-presentation/Quantmod_Presentation_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Presentation (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/r-quantmod-presentation/Quantmod_Presentation_Code_Seboni.R" target="_blank" rel="noopener">💻 R Code</a>
      <a class="project-link" href="{{ '/r-quantmod-presentation/Quantmod_Demo_Seboni.mp4' | relative_url }}" target="_blank" rel="noopener">🎥 Demo Video</a>
      <a class="project-link" href="{{ '/r-quantmod-presentation/Quantmod_Presentation_Seboni.pptx' | relative_url }}">📊 Slides (PowerPoint)</a>
    </div>
  </div>
</article>

<article class="proj" id="diamond-pricing">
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
      <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis.">Python</li>
      <li tabindex="0" data-tip="Collecting data automatically from public websites with code, here 187,579 diamond listings.">Web scraping</li>
      <li tabindex="0" data-tip="Python library for loading, cleaning and reshaping tables of data.">pandas</li>
      <li tabindex="0" data-tip="SAS's point-and-click statistics software, used here for all the modeling.">JMP</li>
      <li tabindex="0" data-tip="Analysis of variance: tests whether the average differs across groups, such as country of origin.">ANOVA</li>
      <li tabindex="0" data-tip="Models how several factors together drive an outcome, here a diamond's price.">Regression</li>
      <li tabindex="0" data-tip="Principal components analysis: condenses many related variables into a few summary dimensions.">PCA</li>
      <li tabindex="0" data-tip="Tableau dashboard built from this project's data. See the Dashboards page.">Tableau</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/diamond-pricing-analysis/Diamond_Pricing_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/diamond-pricing-analysis/Diamond_Data_Collection_Seboni.ipynb" target="_blank" rel="noopener">💻 Data Collection Notebook</a>
      <a class="project-link" href="{{ '/dashboards/#diamonds-dashboard' | relative_url }}">📈 Tableau Dashboard</a>
    </div>

    <p class="proj-note">Code developed with AI assistance.</p>
  </div>
</article>
