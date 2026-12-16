---
title: 'Rolls-Royce OSINT: Rebuilding a Private Carmaker from Public Records'
description: 'An open-source investigation that rebuilds Rolls-Royce volumes, factory prices and US prices from public filings and web pages.'
date: 2026-12-16
type: personal
status: complete
status_note: 'Phase 1 complete: data collection'
meta: Python · Data collected Nov 2026
tools:
- Python
topics:
- Data Collection & OSINT
- Business & Economics
image: /assets/images/rolls_royce_price_per_car.png
image_alt: 'Stacked bar chart of Rolls-Royce factory revenue per car built, 2003–2025: from £184k in 2003 it falls to £92k in 2015, then rises to £168k plus a £17.5k brand royalty, £186k in total, in 2025.'
summary: 'An open-source investigation that rebuilds Rolls-Royce volumes, factory prices and US prices from public filings and web pages.'
old_id: rolls-royce-osint
showcase: rolls-royce-showcase.html
card_tags:
- OSINT
- OCR
- Data Verification
---

<p>Rolls-Royce Motor Cars publishes almost nothing about itself: no sales by model and no prices. This project rebuilds the picture from open sources only (BMW Group annual reports, the Goodwood factory's scanned accounts at Companies House, and Kelley Blue Book's research and for-sale pages) and proves every number before it is used.</p>

<ul>
  <li>Found and parsed 22 BMW Group reports (2006–2025) for every Rolls-Royce delivery and production figure; every table was checked against its own printed total</li>
  <li>Downloaded 28 annual accounts through the Companies House API and OCR'd 855 scanned pages, then found the OCR errors with accounting identities and the next year's comparative figures and fixed 24 values by hand, each with its reason</li>
  <li>Rebuilt the US list price of all 148 trims (model years 2005–2027) from the data embedded in Kelley Blue Book's pages, and took a one-day snapshot of 1,040 cars for sale, splitting each search into smaller ones so every result set stayed under the site's 300-car limit</li>
  <li>Published 12 datasets and an audit trail of 1,513 values, each tied to the document and page it came from, without republishing anything the sources' terms or privacy rule out</li>
</ul>

<ul class="tags">
  <li tabindex="0" data-tip="Open-source intelligence: answering a question from publicly available information. In this project, it rebuilt the finances and prices of a company that publishes almost nothing about itself.">OSINT</li>
  <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis, automation and machine learning. In this project, five notebooks collect, extract and check all of the data.">Python</li>
  <li tabindex="0" data-tip="Optical character recognition: turning images of text into text. In this project, Tesseract read 855 scanned pages of company accounts, keeping each word's position and confidence.">OCR</li>
  <li tabindex="0" data-tip="Reading text and tables out of PDF files with code. In this project, pdfplumber and PyMuPDF pulled the Rolls-Royce tables out of 22 BMW reports.">PDF Parsing</li>
  <li tabindex="0" data-tip="Requesting data directly from an online service with code. In this project, the Companies House API listed and downloaded every annual accounts filing.">REST API</li>
  <li tabindex="0" data-tip="Pulling structured data out of web pages. In this project, prices and listings were decoded from the Next.js and Apollo data inside saved Kelley Blue Book pages.">Web Data Extraction</li>
  <li tabindex="0" data-tip="Python library for loading, cleaning and reshaping tables of data. In this project, it built every table, check and published dataset.">pandas</li>
  <li tabindex="0" data-tip="Proving that collected numbers are right. In this project, accounting identities, cross-report comparisons and a visual check of every value against its page.">Data Verification</li>
  <li tabindex="0" data-tip="Keeping personal data out of what is collected or published. In this project, every location, session and IP field in the saved web pages was dropped before anything was saved.">Data Privacy</li>
</ul>

<div class="proj-links">
  <a class="project-link" href="#inside-the-investigation">🔎 Inside the Investigation</a>
  <a class="project-link" href="https://github.com/boemokseboni/rolls-royce-investigation" target="_blank" rel="noopener">💻 Notebooks &amp; Data (GitHub)</a>
  <a class="project-link" href="https://github.com/boemokseboni/rolls-royce-investigation/raw/main/data/processed/Rolls-Royce_OSINT_dataset.xlsx">📊 Dataset (Excel)</a>
</div>

<p class="proj-note">The analysis of the collected data is the next phase. Code developed with AI assistance.</p>
