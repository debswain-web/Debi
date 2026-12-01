# SEO Ops — Simple Ticket Dashboard

A static, single-page executive view of the uploaded Jira export.

## Publish to GitHub Pages
1. Create or use an internal GitHub repository.
2. Add `index.html` to the repository root.
3. Enable GitHub Pages for the main branch/root folder using your organization's internal GitHub Pages settings.
4. Open the published URL.

No build step or dependencies are required. All ticket data is embedded in `index.html`, so **publish only to an access-controlled internal repository and internal Pages site**. Ticket details include employee names and internal Jira summaries.

## Data notes
- 317 Jira tickets in the uploaded CSV; 140 FTE, 176 agency, 1 unassigned.
- The supplied screenshots show 357 tickets, which is a different dataset/snapshot. Do not mix the two totals.
- Nine named FTEs were used for classification; other named assignees default to agency. Validate exceptions, especially Debi Prasad Swain (2 tickets).
- Work categories are rule-based estimates inferred from summaries, not verified classifications.
- `tickets.json` is included for audit/reference but is not required for the webpage.
- To update, replace the embedded `DATA` array in index.html with a freshly classified Jira export.
