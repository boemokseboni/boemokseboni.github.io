---
title: 'Portfolio Automation: Scheduled Investment Reports Built with IAM Practices'
description: Scheduled dashboards of my investment portfolio, built in PowerShell and delivered by email, PDF and phone, with Identity & Access Management practices built in.
order: 1
type: personal
status: in-progress
status_note: Phase 1 of 6 complete
meta: PowerShell · Dec 2026
tools:
- PowerShell
topics:
- Finance & Investing
- Automation
image: /assets/images/portfolio_dashboard_preview.png
image_alt: 'Top of the weekly portfolio dashboard: a public-preview banner, the weekly change with dollar amounts blurred, comparison with VTI, gain versus deposits and an action items panel showing nothing to do this week.'
summary: Scheduled dashboards of my investment portfolio, built in PowerShell and delivered by email, PDF and phone, with Identity & Access Management practices built in.
old_id: portfolio-automation
---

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
