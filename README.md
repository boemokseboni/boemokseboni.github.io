# Boemo Seboni | Data Analytics Portfolio

**Live site: [boemokseboni.github.io](https://boemokseboni.github.io/)**

Source code for my portfolio site, built with Jekyll and GitHub Pages. The site's pages:

- **Home** – about me, core tools, featured work
- **Projects** – analytics projects with write-ups, code, and reports
- **Dashboards** – interactive Tableau Public work
- **Skills** – full list of tools and methods
- **Resume** – web version plus PDF

## Repository layout

```
boemokseboni.github.io/
├── index.md, projects.md, dashboards.md,    site pages (Home, Projects, Dashboards,
│   skills.md, resume.md                     Skills, Resume)
├── _config.yml                              Jekyll settings and the dashboards collection
├── _data/navigation.yml                     navigation bar links
├── _layouts/                                page templates (default, dashboard)
├── _includes/                               shared pieces (head, header, dashboard card)
├── _dashboards/                             one file per Tableau dashboard page
├── assets/
│   ├── css/style.scss                       site styles
│   ├── images/                              project and About images
│   └── favicon/                             browser and phone icons
├── botswana-export-diversification/         paper, slides and notebooks
├── crossword/                               playable crossword game (Shinylive)
├── diamond-pricing-analysis/                report and data-collection notebook
├── kohls-strategic-analysis/                report (code lives in its own repo)
├── r-quantmod-presentation/                 slides, R code and demo video
├── vocabulary-crossword/                    report (code lives in its own repo)
├── white-cat-eating-detector/               report (code lives in its own repo)
├── portfolio-dashboard-demo.html            Portfolio Automation live demo
├── portfolio-reports.html                   OAuth app home page (Portfolio Automation)
├── portfolio-reports-privacy.html           OAuth app privacy page (Portfolio Automation)
└── Boemo_Seboni_Resume.pdf                  downloadable resume
```

## Projects in this repository

| Project | Tools | Folder |
|---|---|---|
| Kohl's Corporation: Stabilization, Not Yet Recovery (report) | Python, SEC EDGAR / XBRL | [`kohls-strategic-analysis/`](kohls-strategic-analysis/) |
| White Cat Eating Detection: Comparing Image Classifiers (report) | Python, scikit-learn, TensorFlow | [`white-cat-eating-detector/`](white-cat-eating-detector/) |
| Vocabulary Crossword Game in R (report) | R, Shiny | [`vocabulary-crossword/`](vocabulary-crossword/) |
| Beyond Diamonds: Forecasting Botswana's Export Opportunities | Python, SAS Viya, UN Comtrade API | [`botswana-export-diversification/`](botswana-export-diversification/) |
| Stock & Economic Data Analysis with quantmod | R, quantmod, Yahoo Finance, FRED | [`r-quantmod-presentation/`](r-quantmod-presentation/) |
| The Price of Provenance: Origin, Production Method & Diamond Value | Python, JMP | [`diamond-pricing-analysis/`](diamond-pricing-analysis/) |
| Portfolio Automation live demo (redacted dashboard) | PowerShell, HTML/CSS | [`portfolio-dashboard-demo.html`](portfolio-dashboard-demo.html) |

## Projects with their own repositories

- [kohls-strategic-analysis](https://github.com/boemokseboni/kohls-strategic-analysis): Kohl's strategic research report, data pipeline and results workbook
- [portfolio-automation](https://github.com/boemokseboni/portfolio-automation): automated portfolio reports in PowerShell, built with IAM practices
- [white-cat-eating-detector](https://github.com/boemokseboni/white-cat-eating-detector): image classification code and results
- [vocabulary-crossword](https://github.com/boemokseboni/vocabulary-crossword): crossword game, word bank and analysis code in R
- [rolls-royce-investigation](https://github.com/boemokseboni/rolls-royce-investigation): OSINT investigation of Rolls-Royce Motor Cars, with notebooks, source filings and datasets (its project page also uses `_includes/rolls-royce-showcase.html` and `assets/data/rolls-royce-source-values.json`)

`portfolio-reports.html` and `portfolio-reports-privacy.html` are the public home and privacy pages for the Portfolio Automation project's Google OAuth app.

## Contact

[LinkedIn](https://www.linkedin.com/in/boemoseboni/) · [Portfolio](https://boemokseboni.github.io/) · [Tableau Public](https://public.tableau.com/app/profile/boemo.seboni/vizzes)
