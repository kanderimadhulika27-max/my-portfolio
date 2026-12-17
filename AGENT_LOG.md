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
