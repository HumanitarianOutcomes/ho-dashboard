# HO Dissemination Dashboard

Metrics and dissemination of Humanitarian Outcomes publications and pages: PDF/XLS downloads, Core Charts, HO and AWSD landing pages, GDHO, GPR8 (HPN and microsite), ReliefWeb, HDX and YouTube.

**Live dashboard:** https://humanitarianoutcomes.github.io/ho-dashboard/

## How it works

- Single-file dashboard: everything lives in `index.html` (no build step).
- Data loads live in the browser from 18 Google Sheets tabs, each published to the web as CSV (File → Share → Publish to web). The links are listed in the `DATA_URLS` block near the top of the `<script>` section.
- The master sheets are held in Humanitarian Outcomes' Google Drive. Updating a sheet updates the dashboard on next page load; no change to this repository is needed.

## Maintenance notes

- Each CSV link must stay published. If a sheet is unpublished, moved to a new file, or a tab is deleted, that section of the dashboard will show an error until its link in `DATA_URLS` is updated.
- The dashboard reads columns by their exact header names. Renaming a column header in a source sheet will break the matching section.
- To update the dashboard, upload a new `index.html` to this repository (Add file → Upload files). GitHub Pages republishes automatically within a few minutes.
