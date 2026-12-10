---
title: Stock & Economic Data Analysis with quantmod
description: 'A walkthrough of R''s quantmod package: pulling live stock and economic data, then charting prices, moving averages and returns.'
order: 5
type: academic
status: complete
meta: R · Oct 2026
tools:
- R
topics:
- Finance & Investing
image: /assets/images/quantmod_msft_2020.png
image_alt: Microsoft's 2020 stock price chart with 20- and 50-day moving averages and trading volume.
summary: 'A walkthrough of R''s quantmod package: pulling live stock and economic data, then charting prices, moving averages and returns.'
old_id: quantmod
---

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
