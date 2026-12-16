---
title: Vocabulary Crossword Game in R
description: An interactive crossword game built entirely in R, with a word bank pulled from two web APIs, statistical analysis of word difficulty and 500 generated puzzles.
order: 2.5
type: academic
status: complete
meta: R & Shiny · Dec 2026
tools:
- R
- Shiny
topics:
- Statistics
- Text Mining
image: /assets/images/vocab_crossword_solved.png
image_alt: A solved Medium-level crossword in the Shiny app, with the solving time and the Learn the words panel showing each answer's meaning, example and origin.
summary: An interactive crossword game built entirely in R, with a word bank pulled from two web APIs, statistical analysis of word difficulty and 500 generated puzzles.
old_id: vocabulary-crossword
---

<p>A vocabulary-building crossword game built entirely in R, from collecting the data to the finished app. Easy, Medium and Hard puzzles share the same clues but use progressively rarer answers: "a residence, dwelling or habitation" is HOME on Easy, ABODE on Medium and DOMICILE on Hard. Every solved puzzle ends with a panel that teaches each answer's meaning, an example, its origin and its first known use.</p>

<ul>
  <li>Built a word bank of 374 clues from the Datamuse and Merriam-Webster APIs, using text mining to pick each clue and keep only answers that share its meaning, plus a manual review of 612 groups</li>
  <li>Ranked answers into difficulty levels by how often they appear in Google Books, and tested what makes a word harder with regression, ANOVA, logistic regression and k-means clustering</li>
  <li>Wrote a crossword generator that places words under five crossword rules, verified every grid with an independent checker (1,000 test grids, all valid), and prebuilt 500 puzzles</li>
  <li>Built the game in Shiny with answer checking, hints, a word bank, a pausable timer and the learn-the-words panel</li>
</ul>

<ul class="tags">
  <li tabindex="0" data-tip="Programming language built for statistics and data visualization. In this project, everything from data collection to the game was built in R.">R</li>
  <li tabindex="0" data-tip="R package for building interactive web apps. In this project, it runs the crossword game.">Shiny</li>
  <li tabindex="0" data-tip="Interfaces that let one program request data from another over the internet. In this project, Datamuse and Merriam-Webster supplied the words, definitions and word details.">Web APIs</li>
  <li tabindex="0" data-tip="Extracting meaning from text with code. In this project, word definitions were compared to choose clues and remove answers with a different meaning.">Text Mining</li>
  <li tabindex="0" data-tip="Statistical methods for explaining or predicting an outcome. In this project, linear and logistic regression tested how word length and part of speech relate to difficulty.">Regression</li>
  <li tabindex="0" data-tip="Grouping similar items without predefined labels. In this project, k-means found three natural groups of clues.">Clustering</li>
</ul>

<div class="proj-links">
  <a class="project-link" href="{{ '/crossword/' | relative_url }}" target="_blank" rel="noopener">🎮 Play the Game</a>
  <a class="project-link" href="https://github.com/boemokseboni/vocabulary-crossword/blob/main/DSS%20665%20Final%20Project%20Report%20-%20Seboni.pdf" target="_blank" rel="noopener">📄 Report (PDF)</a>
  <a class="project-link" href="https://github.com/boemokseboni/vocabulary-crossword" target="_blank" rel="noopener">💻 R Code (GitHub)</a>
</div>

<p class="proj-note">The game runs entirely in your browser with Shinylive; the first load takes about 20 to 40 seconds. Word details from Merriam-Webster's Collegiate Dictionary. Code developed with AI assistance.</p>
