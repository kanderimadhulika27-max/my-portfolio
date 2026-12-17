# Agent log

A record of AI help used to build this site.

## 2026-12-17: first build

**Tool:** Claude Code (cloud session), model Claude Opus 5.5.

**Drafting help:** I used a Claude chat to draft the project text and the prompts for this site.

### Request

> Build my portfolio website using the portfolio-content. Use plain HTML, CSS and JavaScript with no build step, for GitHub Pages from the main branch root. Use relative links so it works under /my-portfolio/.
>
> Make a home page with an About section, contact links and a grid of work items, plus a separate page for each item. Style: warm off-white background, dark text, one deep green accent, a serif for headings and a clean sans-serif for body text. Make it calm and editorial, not a template. Include a small-screen menu and visible keyboard focus.
>
> In this session build only the home page, the shared styles, and the pages for Ekin and "Joining data that doesn't match". Ask me for anything missing before you build. Do not commit portfolio-content.md itself. Start AGENT_LOG.md with the date, the model, my request and what changed. Also record that I used a Claude chat to draft project text and prompts. Make small commits with clear messages.

Follow-up answers: work on a separate branch (I merge it myself); program is Business Analytics, University of Illinois Urbana-Champaign; Ekin role is the one in the content file, plus that I helped with every other part. I also sent an updated content file, two Ekin sketches and two CSV files.

### What changed

- `css/style.css`: shared styles. Warm off-white background, dark text, deep green accent, serif headings, sans-serif body, visible focus rings, a skip link and a responsive layout.
- `js/main.js`: small-screen menu toggle. It closes with Escape or after choosing a link. Without JavaScript the menu stays visible.
- `index.html`: home page with intro, About, a Work grid and Contact links.
- `work/missing-row.html`: "The missing row: checking data before trusting it". In the updated content file this item replaces "Joining data that doesn't match". The page has a join diagram, a counts table, the SQL excerpt and a bar chart of the five busiest interstates per lane-mile. The chart values were checked against `interstate_demand_capacity_2022_2024.csv`.
- `work/ekin.html`: Ekin page with a four-step flow diagram, device and website concepts, the two sketches, credits and a status note saying it is a student design concept.
- `images/ekin-device-sketch.png`, `images/ekin-website-sketch.png`: the sketches I supplied.
- `.gitignore`: keeps `portfolio-content.md` out of the repository.

Not in this session: the other work pages and the CSV files. The home grid lists only the two pages built so far.

## 2026-12-17: three more work pages

**Tool:** Claude Code (cloud session), model Claude Opus 5.5.

### Request

> Read AGENT_LOG.md and match the existing design. Using the attached portfolio-content.md, add item 1 (Where should the next interstate go?), item 3 (Four datasets, one warehouse) and item 6 (When counting goes wrong), each with its own page and a card on the home page. Make one commit per item. Draw charts from the attached CSVs with titles, units and a source line, readable on a phone. Show Indiana and Florida tied for fifth, and Tennessee 2024 as missing, not zero. Put item 1 first in the Work grid. Do not commit portfolio-content.md. Update AGENT_LOG.md with this request and what changed.

Attached: the content file, `top10_states_combined_score.csv` and `interstate_demand_capacity_2022_2024.csv`.

### What changed

- `work/next-interstate.html`: "Where should the next interstate go?". A bar chart of the top-10 combined scores, with Indiana and Florida both shown at fifth (0.76) and the next rank shown as seventh; a table of the scores and inputs; and a chart of traffic per lane-mile for North Carolina, Tennessee and South Carolina, 2022-2024, with a dashed line at the 3.37 median. Tennessee 2024 is drawn as an empty, hatched slot labelled "Missing", not as a zero bar. Also the recommendation, the limits and the team credits. Chart values are copied from the two CSV files and rounded to two decimals.
- `work/four-datasets.html`: "Four datasets, one warehouse". A diagram of the four handoffs (highway 156, population 156, transit 168, finance 150 rows) flowing into one state-year table of 156 rows, a row-count table, and the four checks, each at 0.
- `work/counting.html`: "When counting goes wrong: 1,000 films, 2,367 rows". A diagram of Blanket Beverly becoming three rows, a chart of 1,000 distinct films against the 2,367 summed category counts, and a chart of the five largest categories.
- `index.html`: three new cards. The Work grid now runs: next interstate, missing row, four datasets, Ekin, counting.
- `css/style.css`: shared chart styles (title, units line, source line, reference line, missing-value slot, narrow and wide label columns), the merge and fan-out diagrams, and the checklist.

Every chart has a title, a units line and a source line, and was checked in a phone-sized and a desktop browser for overflow and overlapping labels.

The content file gives no "What I learned" text for items 1 and 3. Those sections were drafted from the facts in the file (the Tennessee gap, the equal weighting, the key and the checks) and should be rewritten in my own words. `portfolio-content.md` and the CSV files were not committed.

## 2026-12-17: Kellton, EcoLens and the projects list

**Tool:** Claude Code (cloud session), model Claude Opus 5.5.

### Request

> Read AGENT_LOG.md and match the existing design. Using content.md, add the Kellton experience entry, the Mahindra University projects list, and work pages and home cards for EcoLens and Kellton. Make one commit for each part. For EcoLens, my teammates were [names, or "none"] and my part was [what you did]. Also fix the top-10 table on next-interstate.html: on a phone its columns and caption are cut off, so show each state as a stacked card on small screens. Don't commit content.md. Test every page at 375 and 1440 pixels, then update AGENT_LOG.md.

Attached: the content file and four EcoLens screenshots.

Follow-up answers: the EcoLens placeholders were still in the request, so I was asked. Answers: leave the team credit off; my part was all of it (design, front end, API integration and scoring). The Kellton "Ageing pop-up feature" had no "what it lets people do" text, so that row is left out.

### What changed

- `index.html`: Kellton Tech Solutions internship (Intern, Delivery, February-August 2026) added above the 2024 internship. A "Projects at Mahindra University" list after Leadership: EcoLens (linked to its page), the carbon footprint calculator and the biker-safety interface study. Two new Work cards at the end of the grid: EcoLens, then Kellton.
- `work/ecolens.html`: "EcoLens: know what's behind the label". The question, what I built and my role, a link to the live app, a four-step walkthrough of the Del Monte Tomato Ketchup scan with the four screenshots, a bar chart of the four scores out of 100 (title, units and source line), a table comparing it with the suggested Heinz alternative (53, D against 65, C), and the limits. A status note says the scores are AI-generated estimates, not verified ratings or health advice. No team credit, as asked.
- `images/ecolens-home.jpg`, `ecolens-dashboard.jpg`, `ecolens-product.jpg`, `ecolens-score.jpg`: the screenshots I supplied.
- `work/kellton.html`: "Building features for an enterprise project management tool". A "What I built / What it lets people do" table of five features, the Jira migration and quality work, a four-step diagram (understand the request, build, test with QA, prepare for release), what I learned and the credit. The note says it is in my own words and that no screenshots or code are shown because the product belongs to the company.
- `work/next-interstate.html` and `css/style.css`: below 44rem the top-10 table becomes one card per state, with the state as the heading and each value under its column name in two columns. The caption now wraps above the cards instead of being cut off. ARIA roles keep it read as a table. Wider screens keep the normal table.
- `css/style.css`: also styles for the screenshot walkthrough, the two-column feature table and the projects list.
- `.gitignore`: also keeps `content.md` out of the repository.

### Testing

Every page (home and all eight work pages) was loaded in Chromium at 375 and 1440 pixels wide. No page scrolls sideways, no image fails to load and no element runs off the screen. The stacked table was also checked at 320 and 700 pixels. The only thing wider than the phone screen is the SQL code block on the missing-row page, which scrolls inside its own box as before.

`content.md` was not committed.

## 2026-12-17: one work item per project, and phone fixes

**Tool:** Claude Code (cloud session), model Claude Opus 5.5.

### Request

> Read AGENT_LOG.md. I want one work item per project. "The missing row" and "Four datasets, one warehouse" belong to the same project as "Where should the next interstate go?", so merge them into next-interstate.html.
>
> Keep the stakeholder question, ranking and recommendation first. After them, add a short section called "How I built the data" with the four-source diagram and row counts, and one called "The missing row" with the join diagram, the short SQL excerpt and the Tennessee 2024 finding. Remove repeated text, and keep every number, limit, source and teammate credit, including the notes on ChatGPT use. Then delete missing-row.html and four-datasets.html, and remove their home page cards and any links to them.
>
> In separate commits, make the diagram labels readable on a phone, stop the menu making the page jump, and stop the SQL block being cut off. Check for broken links, test every page at 375, 768 and 1440 pixels, update AGENT_LOG.md and push the branch.

The previous pull request had been merged, so the branch was restarted from the latest main.

### What changed

- `work/next-interstate.html`: now the single page for the interstate project. Order: the question, what I did, "The ranking" (both charts, the top-10 table, the recommendation and the limits), then two new sections.
  - "How I built the data": the four-source diagram (highway 156, population 156, transit 168, finance 150 rows, into one 156-row state-year table), the row-count table and the four checks, each at 0.
  - "The missing row": the full outer join (155 matched, 0 only in VM-2, 1 only in HM-60: Tennessee 2024), the join diagram, the counts table, the SQL excerpt, and the per-lane-mile comparison from the same tables (District of Columbia 6.80 down to Delaware 5.60; 34 of 52 entries above 3 million; California, Texas and Florida lead on total traffic). That chart now has a title, units and a source line like the others.
  - "What I learned" from the three pages is combined into four paragraphs without repeats.
  - Credits keep every teammate and their part (Nathaniel Asugi: transit data and the data contract; Duyen Nguyen: finance data and the BigQuery deployment; Sandra (Peihan): population data and the README), both ChatGPT notes (the team used it to organize notes and compare design options; for the individual missing-row work I used it for setup help and checked the results myself), and all sources. The header adds Tools: DuckDB, BigQuery.
- `work/missing-row.html`, `work/four-datasets.html`: deleted. Their home page cards are removed. No other page linked to them except four-datasets' link to next-interstate, which went with it.
- Diagram labels: the join diagram's labels were about 8px on a 375px screen. Below 36rem a stacked version of the diagram is shown, with labels beside each region at about 14-15px. The other diagrams (four sources, Ekin flow, counting fan-out, Kellton flow) are HTML text and were already at full size.
- Menu: the menu was visible until `js/main.js` ran and then collapsed (a layout shift of 0.19 when the script was slowed down), and opening it pushed the page down 160px. It is now hidden by CSS until opened and drops over the page. Both shifts measure 0. Escape and choosing a link still close it. One trade-off: if `main.js` failed to load, the menu could not be opened on a phone.
- SQL block: at 375px it was 64px wider than its box. The query is now split onto shorter lines (the same query) and, below 36rem, code uses smaller type and wraps instead of scrolling sideways. It fits at 375px without wrapping; at 320px two lines wrap.

### Testing

Every page (home and the five work pages) was loaded in Chromium at 375, 768 and 1440 pixels: no sideways scrolling, no broken images and nothing running off the screen. All 71 links and image paths were checked: every internal page, image and `#anchor` target exists, and every `aria-labelledby` points to an element on the page. External links: the EcoLens app and the Ekin team site answered normally (200). LinkedIn answered 999, its usual reply to automated requests, and the FHWA site closed the connection, so those two could not be checked from here and should be opened in a browser.

The "What I learned" text on the interstate page still includes paragraphs drafted in an earlier session from the facts in the content file; those should be rewritten in my own words.

## 2026-12-17: taxi trips, pipeline, this website, and card previews

**Tool:** Claude Code (cloud session), model Claude Opus 5.5.

### Request

> Read AGENT_LOG.md and match the existing design. Using the attached final-session-content.md, add the three new work pages and their home page cards, with one commit per page. Don't commit the content file.
>
> Then improve the design in separate commits: give each home page card a small preview image or simple chart from its own page, and add [one change you want].
>
> Finally, test every page at 375, 768 and 1440 pixels. Fix broken links, typos, cut-off text and placeholder text. Check every number against the content file, update AGENT_LOG.md and push the branch.

The "[one change you want]" slot was read as leaving the choice to Claude Code. It chose previous and next links between the work pages (see below); that commit can be reverted on its own.

### What changed

- `work/taxi-trips.html`: "The taxi trips that went missing". The question, the inner and left joins, a table of the five results (36,256,539 trips; 35,747,183 and 36,258,340 rows after the joins; 511,157 trips with no pickup zone, about 1.4%; $18,230,612.37 charged on them), the SQL excerpt with a plain-English note, the 1,801 extra rows caused by zone 103 (three times) and zone 56 (twice), a bar chart of the ten pickup zones with the highest total charged in millions of dollars (JFK Airport 104.6 down to Murray Hill 20.1), the limit, what I learned and the ChatGPT credit. The SQL is the same query with one line split so it fits a phone.
- `work/pipeline.html`: "The pipeline that doubled its own revenue". A bar chart and a table of the four runs (rows, distinct rentals, revenue: 67,416.51 and 134,833.02 dollars), the clue, the cause and the fix, a side-by-side diagram of the original and fixed load steps, the rebuild check (599 customers, 1,000 films, 41 dates, 16,044 rentals), what I learned and the credit. On phones the table turns into one card per run, like the top-10 table.
- `work/this-website.html`: "Building this website with a coding agent". The question, my role, a five-round timeline taken from this log and the commit history, desktop and phone screenshots of the home page (`images/home-desktop.jpg`, `images/home-phone.jpg`, taken after the other changes), what I learned and a link to the public repository. No link to the course repository.
- `index.html`: three new cards at the end of the Work grid: taxi trips, pipeline, this website.
- Card previews: each home card now shows a small preview above its title. Interstate, counting, taxi and pipeline show two or three bars from the page's main chart with a short title, units and a source line; Ekin and EcoLens show a cropped picture (`images/thumbs/ekin.jpg`, `images/thumbs/ecolens.jpg`, smaller copies of the existing images); Kellton shows its four steps and this website its five rounds. The previews come after the card text in the HTML and are hidden from screen readers, because the full version is on each page.
- Claude Code's choice: previous and next links at the foot of every work page, in the order of the Work grid, so a reader can go through all eight pages without returning to the home page.
- `work/ekin.html`: "analyser" changed to "analyzer" in the sketch caption and alt text, to match the page text.
- `css/style.css`: styles for the dollar-value chart column, the compare diagram, the timeline, the card previews, the previous/next links, the screenshot pair, and stacked tables with an odd number of values.

### Testing

Every page (home and the eight work pages) was loaded in Chromium at 375, 768 and 1440 pixels: no sideways scrolling, no broken images, no element off the screen and no text cut off. The new charts, tables and diagrams were also checked by eye at 375 pixels. All 119 links and image paths resolve, every `#anchor` and `aria-labelledby` target exists and no page has a repeated id. External links: the EcoLens app, the Ekin team site, the repository and its AGENT_LOG.md answered 200. LinkedIn (999) and the FHWA site (connection closed) block automated checks again and should be opened in a browser. A search for placeholder text (TODO, brackets, lorem) found none.

Every number on the three new pages and in the new previews was compared with the content file; all match. The only other numbers are "BADM 554" and the "top-10" table named in the timeline. The 1,801 extra rows also check out: 36,258,340 − 36,256,539 = 1,801, and 35,747,183 − (36,256,539 − 511,157) = 1,801.

The content file was not committed.
