---
title: 'Kohl''s Corporation: Stabilization, Not Yet Recovery'
description: 'A strategic research report on Kohl''s turnaround, benchmarked against four retail rivals.'
date: 2026-12-10
type: personal
status: in-progress
status_note: Version 1 published
meta: Python · Dec 2026
tools:
- Python
topics:
- Finance & Investing
- Business & Economics
- Statistics & Forecasting
- Data Collection & OSINT
image: /assets/images/kohls_forecast_vs_actual.png
image_alt: 'Chart comparing the model''s forecasts of Kohl''s quarterly revenue with the reported results: Q2 FY2026 forecast $3.36 billion, actual $3.52 billion; Q3 FY2026 forecast $3.45 billion, actual $3.64 billion; both actuals fall inside the 80% forecast ranges.'
summary: 'A strategic research report on Kohl''s turnaround, benchmarked against four retail rivals.'
old_id: kohls-strategy
card_tags:
- SEC EDGAR / XBRL
- Forecasting
- Monte Carlo
---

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
