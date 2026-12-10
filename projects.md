---
layout: default
title: Projects
description: "Hover or tap a skill to see what it means. Click a chart to enlarge it."
permalink: /projects/
---

<!-- Filter bar: buttons are built automatically from each card's data-tools list -->
<div class="proj-filter" role="group" aria-label="Filter projects by tool"><span class="filter-label">Filter by tool</span></div>

<!-- ============ PROJECTS IN PROGRESS ============ -->
<section class="proj-group">

<h2 id="in-progress">Projects in progress</h2>

<article class="proj" id="portfolio-automation" data-tools="PowerShell">
  <a class="proj-img lightbox-link" href="{{ '/assets/images/portfolio_dashboard_preview.png' | relative_url }}">
    <span class="img-wrap">
      <img src="{{ '/assets/images/portfolio_dashboard_preview.png' | relative_url }}" alt="Top of the weekly portfolio dashboard: a public-preview banner, the weekly change with dollar amounts blurred, comparison with VTI, gain versus deposits and an action items panel showing nothing to do this week.">
      <span class="hint">Click to enlarge</span>
    </span>
  </a>
  <div class="proj-body">
    <p class="proj-meta">PowerShell · In progress: Phase 1 of 6 complete · Dec 2026</p>
    <h3 class="proj-title">Portfolio Automation: Scheduled Investment Reports Built with IAM Practices</h3>

    <p>Scheduled daily, weekly and monthly dashboards of my personal investment portfolio, built in PowerShell and delivered by email, PDF and phone push. Each report separates what needs action from what is just good to know, judged against my own allocation rules. The project doubles as hands-on Identity &amp; Access Management practice.</p>

    <ul>
      <li>Rebuilds positions, cash and deposits from the brokerage transaction history, validated against my existing R model (both produce identical results)</li>
      <li>Checks weight bands, near-the-edge warnings, big moves, idle cash and stale data, and compares a look-through sector split with the world market</li>
      <li>Sends email through the Gmail API with a send-only OAuth scope, stores the token encrypted with Windows DPAPI, and logs every run for auditing</li>
      <li>A redact mode replaces every dollar amount before the public copy is written, so the real values never exist in the shared file</li>
    </ul>

    <ul class="tags">
      <li tabindex="0" data-tip="Microsoft's scripting language for automating tasks on Windows. In this project, it reads the brokerage data, runs the rules, builds the dashboard and sends it.">PowerShell</li>
      <li tabindex="0" data-tip="An industry standard that lets an app act on your behalf without your password, limited to specific permissions. In this project, the script can only send email, not read it.">OAuth 2.0</li>
      <li tabindex="0" data-tip="Google's interface for sending and managing email from code. In this project, it delivers each report to my inbox with a PDF attached.">Gmail API</li>
      <li tabindex="0" data-tip="Managing who and what can access systems and data, with only the access they need. In this project, it shapes least-privilege email, encrypted secrets, audit logging and folder access reviews.">IAM</li>
      <li tabindex="0" data-tip="Windows' built-in scheduler for running programs automatically. In this project, it runs the daily, weekly and monthly reports.">Task Scheduler</li>
      <li tabindex="0" data-tip="The languages that structure and style web pages. In this project, they build the phone-friendly dashboard that is emailed and saved as a PDF.">HTML/CSS</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/portfolio-dashboard-demo.html' | relative_url }}" target="_blank" rel="noopener">📈 Live Demo Dashboard</a>
      <a class="project-link" href="https://github.com/boemokseboni/portfolio-automation" target="_blank" rel="noopener">💻 Code &amp; Security Design (GitHub)</a>
    </div>

    <p class="proj-note">Demo dollar amounts are placeholders. Code developed with AI assistance.</p>
  </div>
</article>

<article class="proj" id="kohls-strategy" data-tools="Python">
  <a class="proj-img lightbox-link" href="{{ '/assets/images/kohls_forecast_vs_actual.png' | relative_url }}">
    <span class="img-wrap">
      <img src="{{ '/assets/images/kohls_forecast_vs_actual.png' | relative_url }}" alt="Chart comparing the model's forecasts of Kohl's quarterly revenue with the reported results: Q2 FY2026 forecast $3.36 billion, actual $3.52 billion; Q3 FY2026 forecast $3.45 billion, actual $3.64 billion; both actuals fall inside the 80% forecast ranges.">
      <span class="hint">Click to enlarge</span>
    </span>
  </a>
  <div class="proj-body">
    <p class="proj-meta">Python · In progress: version 1 published · Dec 2026</p>
    <h3 class="proj-title">Kohl's Corporation: Stabilization, Not Yet Recovery</h3>

    <p>Is Kohl's "back-to-basics" reset under a new CEO a real recovery, or a pause inside a longer decline? A strategic research report benchmarking Kohl's against Target, Macy's, TJX and Ross, built on financial data pulled directly from SEC filings.</p>

    <ul>
      <li>Built a Python pipeline that pulls quarterly financials for five retailers (fiscal 2009 to 2026) from SEC XBRL filings, cross-checked against 10-K and 10-Q text, which surfaced a 2020 category reclassification in Kohl's own reporting</li>
      <li>Scored all five retailers on eight dimensions: Kohl's ranked last (1.88 out of 5) under every weighting tested, including 25,000 random weightings, with debt and comparable sales as the two weakest areas</li>
      <li>Compared seasonal-baseline, regression, Holt-Winters and neural-network revenue forecasts with walk-forward validation; the two quarters Kohl's reported after the analysis both landed inside the model's 80% ranges</li>
      <li>Tested the recommendations with a three-year financial model, a 25,000-run simulation and stress scenarios, then ranked four priorities and documented the ideas the evidence does not support</li>
    </ul>

    <ul class="tags">
      <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis, automation and machine learning. In this project, it pulled the SEC data, built every table and ran all the models.">Python</li>
      <li tabindex="0" data-tip="The SEC's public database of company filings, including machine-readable XBRL financial data. In this project, it supplied 17 years of quarterly financials for all five retailers.">SEC EDGAR / XBRL</li>
      <li tabindex="0" data-tip="Predicting future values from past data that follows a pattern over time. In this project, four forecasting methods were tested on quarters they had not seen, then checked against Kohl's actual results.">Time Series Forecasting</li>
      <li tabindex="0" data-tip="Running a model thousands of times with randomly varied inputs to see the range of likely outcomes. In this project, 25,000 runs tested whether Kohl's can afford its turnaround.">Monte Carlo Simulation</li>
      <li tabindex="0" data-tip="Projecting a company's revenue, profit, cash flow and debt under different scenarios. In this project, a three-year model and stress tests measured Kohl's financial capacity.">Financial Modeling</li>
      <li tabindex="0" data-tip="Comparing a company&#x27;s performance against its competitors on the same measures. In this project, Kohl&#x27;s was scored against Target, Macy&#x27;s, TJX and Ross on eight dimensions.">Competitive Benchmarking</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/kohls-strategic-analysis/Kohls_Strategic_Research_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/kohls-strategic-analysis" target="_blank" rel="noopener">💻 Code &amp; Data (GitHub)</a>
    </div>

    <p class="proj-note">Version 1: strategic validation and implementation sections in progress. Code and report developed with AI assistance.</p>
  </div>
</article>

</section>

<!-- ============ ACADEMIC ============ -->
<section class="proj-group">

<h2 id="academic">Academic</h2>

<article class="proj" id="white-cat-detector" data-tools="Python">
  <a class="proj-img lightbox-link" href="{{ '/assets/images/white_cat_auc_gap.png' | relative_url }}">
    <span class="img-wrap">
      <img src="{{ '/assets/images/white_cat_auc_gap.png' | relative_url }}" alt="Dot chart of eight image classifiers: every model separates eating from not eating better on familiar scenes (ROC-AUC 0.75–0.90) than on unseen scenes (0.56–0.77), with transfer learning highest in both.">
      <span class="hint">Click to enlarge</span>
    </span>
  </a>
  <div class="proj-body">
    <p class="proj-meta">Python · Dec 2026</p>
    <h3 class="proj-title">White Cat Eating Image Detection: A Comparison of Machine Learning Approaches for Camera Images</h3>

    <p>A household has a white cat, a black cat and a camera on their food bowl. Can a model tell from a single frame when the white cat is eating, without being fooled by the white cat sitting beside the bowl, the black cat eating from it, or an empty scene? And does it still work in a scene it has never seen?</p>

    <ul>
      <li>Assembled and audited an 871-image dataset from five public sources, with labeling rules, duplicate removal and session grouping</li>
      <li>Compared k-nearest neighbors, SVM, neural network and random forest models on raw pixels and color histograms against transfer learning with MobileNetV2, and tested automatic cropping to the cat with a YOLOv8 detector</li>
      <li>Evaluated every model with nested cross-validation, once with random folds and once with related images kept together, to measure how well each generalizes</li>
      <li>Transfer learning performed best (F1 = 0.87, ROC-AUC = 0.90) and caught 98% of the main cat's meals, but on unseen scenes no model beat a simple baseline on F1, showing that the system needs training images from the camera it will run on</li>
    </ul>

    <ul class="tags">
      <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis, automation and machine learning. In this project, it ran every step, from sorting images to training and evaluating the models.">Python</li>
      <li tabindex="0" data-tip="Python library for machine learning: building, training and testing predictive models. In this project, it trained the k-nearest neighbors, SVM, neural network and random forest models and ran the cross-validation.">scikit-learn</li>
      <li tabindex="0" data-tip="Python libraries for building and training neural networks (deep learning). In this project, a pretrained MobileNetV2 network turned each image into 1,280 features for transfer learning.">TensorFlow/Keras</li>
      <li tabindex="0" data-tip="Reusing a model already trained on millions of general images as a starting point for a new task. In this project, it was the most accurate approach under both validation procedures.">Transfer Learning</li>
      <li tabindex="0" data-tip="Teaching a model to sort images into categories. In this project, each camera frame was classified as the white cat eating or not.">Image Classification</li>
      <li tabindex="0" data-tip="A pretrained object detector that finds and boxes objects in an image. In this project, it cropped each image to the cat and its bowl.">YOLOv8</li>
      <li tabindex="0" data-tip="Testing a model on several different splits of the data so the result does not depend on one lucky split. In this project, a nested four-fold design tuned and tested every model, with related images kept together to test generalization.">Cross-Validation</li>
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/white-cat-eating-detector/White_Cat_Eating_Detector_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/white-cat-eating-detector" target="_blank" rel="noopener">💻 Code &amp; Results (GitHub)</a>
    </div>

    <p class="proj-note">Code and report developed with AI assistance.</p>
  </div>
</article>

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

<article class="proj" id="diamond-pricing" data-tools="Python, JMP">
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
    </ul>

    <div class="proj-links">
      <a class="project-link" href="{{ '/diamond-pricing-analysis/Diamond_Pricing_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
      <a class="project-link" href="https://github.com/boemokseboni/boemokseboni.github.io/blob/main/diamond-pricing-analysis/Diamond_Data_Collection_Seboni.ipynb" target="_blank" rel="noopener">💻 Data Collection Notebook</a>
      <a class="project-link" href="{{ '/dashboards/natural-vs-lab-grown-diamonds/' | relative_url }}">📈 Related Tableau Dashboard</a>
    </div>

    <p class="proj-note">Code developed with AI assistance.</p>
  </div>
</article>

</section>
