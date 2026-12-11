# swiss-gdpnow

What changed on the published dashboard, and when.

There are no version numbers here. A merge to `main` deploys to
<https://philippkronenberg.github.io/swiss-gdpnow/> straight away, so what is
live is always the top of this file. Entries are dated by the day the change
reached `main`, newest first.

Two kinds of change matter to anyone citing the index, and they are marked so
they can be found quickly:

- **Data** — the published numbers themselves changed. `wai_data.csv` is
  republished in full on every update, so a change of this kind is invisible in
  the diff unless it is written down.
- **Presentation** — what the page shows or how it shows it. The page performs
  no estimation, so these never move a number.

Anything unmarked is repository infrastructure and does not affect what is
published.

## 2026-12-11

- The staleness alarm now fires after 14 days instead of 365. The pipeline
  publishes new data on the 1st, 8th, 15th and 22nd, so the data is at most 12
  days old when the Monday check runs, and a single missed run makes the check
  fail. The 365 days were for the frozen snapshot of 2026-10 (#17), which has
  been replaced by live data.

## 2026-12-07

- **Presentation** — "Data to" names the last day of the latest week. The model's
  weeks are now days 1-7, 8-14, 15-21 and 22 to the end of the month, as the paper
  describes (mfbdfm #192), and the weekly update runs the day after each ends. The
  data files label the last week of a month the 28th, so "data to" gives the
  month's last day for it. Before this change, the update of 1 December, with data
  through 30 November, read "Data to 2026-11-28". The same holds for the news chart
  and table and the input series caption. The data files and the chart axes keep
  their labels.

## 2026-11-25

- **Presentation** — A **Frequency** switch (Weekly / Monthly / Quarterly) on the
  main chart and the contributions chart. On the main chart, Monthly and
  Quarterly average the level index over each month or quarter and show the
  growth between those averages, at the view's own rate: the way GDP growth is
  defined, so the quarterly values match the quarterly line. The running month
  or quarter is drawn over the weeks observed so far and dashed to its end with
  the forecast; the 95% band is shown for weekly data only. The contributions
  are averaged over the weeks of each period, so they still add up. The
  indicator panel's period menu gains this month and quarter so far and the
  last full month and quarter. No published number changes.

## 2026-11-10

- **Presentation** — The news panel shows every quarter whose GDP SECO has not
  yet published, with a button for each: until SECO's release, the quarter just
  ended and the running one. It opens on the running quarter. The text says
  what the nowcast is: GDP growth over the whole quarter, and for the running
  quarter one that includes the weeks still to come as the model forecasts
  them. `wai_news.csv` gains a `period` column, one block per quarter; the page
  and the validator still read the older two-column file.
- **Presentation** — A View button switches the news panel between this week's
  news and **Over the quarter**: one stacked bar per weekly update, the news of
  that week's releases for the chosen quarter split by group, with the nowcast
  after each update as a line on a second axis, a key below the chart and a
  table with one row per update. It reads a new additive file,
  `wai_news_history.csv` (`date,period,nowcast_old,nowcast_new,component,impact`),
  which the update pipeline extends every week; it starts with this week's
  update, so the chart fills in from the next one on.
- **Presentation** — The nowcast diamond is labelled with what it is: the
  running quarter **to date**, "Nowcast 2026Q4 (5 of 12 weeks)", averaging the
  weeks observed so far. It stays on the latest week. The page can now show the
  model's **forecast**, from a new additive file `wai_forecast.csv`: the weekly
  index continued as a dashed line with its band to the end of the running
  quarter, where the chart ends, and a hollow diamond there for the whole
  quarter, observed and forecast weeks together. A tile, a Forecast checkbox
  and a download button come with it. All of
  it appears once the update pipeline publishes the file, and the page is
  unchanged without it. `wai_data.csv` is unchanged: it never carries forecast
  weeks.
- **Presentation** — The news panel's heading names its quarter ("What moved the
  2026Q3 nowcast this week"), and its text says it is the first quarter whose
  GDP SECO has not yet published, which is the quarter just ended rather than
  the running one until SECO's release.
- **Presentation** — The dashboard is renamed **Swiss GDPNow** and moves to
  <https://philippkronenberg.github.io/swiss-gdpnow/>; the repository is now
  `PhilippKronenberg/swiss-gdpnow`. The old address
  (`philippkronenberg.github.io/wai-website/`) no longer works. Every mention of
  the Weekly Activity Index (WAI) on the page now uses the new name, and the
  downloads are named `swiss_gdpnow_*.csv`. The data files keep their `wai_*`
  names, and the numbers did not change.
- **Presentation** — The indicator panel opens on the loadings, with the Loading
  button first and R² second. The news summary sits below its chart and is one
  sentence; the captions under the indicator charts are shorter.
- **Presentation** — Every figure on the page is shown with two decimals (the
  news panel and the indicator chart used three or four). The data files and
  downloads keep four. The captions under the contributions and indicator charts
  give the date of the latest data instead of the model's evaluation date, which
  lay a week ahead ("vintage 2026-11-14" for data to 2026-11-07). The text above
  the contributions chart is simpler.

## 2026-11-09

- **Presentation** — A "QoQ" view shows quarter-on-quarter growth not
  annualised, as SECO reports GDP: the weekly WAI, its band, the quarterly WAI,
  GDP and the nowcasts, each converted as ((1 + a/100)^(1/4) - 1) * 100 from the
  annualised figure a. The former "QoQ growth" view is now "QoQ annualised". In
  the tiles, the legend and the hover, a quarter-on-quarter figure reads not
  annualised with the annualised one in brackets, "0.76% (ann. 3.07%)", in both
  QoQ views. Each nowcast diamond has its own legend entry and hover label. The
  contributions stay annualised, since the conversion is not additive.
- **Presentation** — The range buttons 2015 and 2020 are replaced by 10y and 20y,
  on both time charts. The contributions chart opens on 5y instead of 2020.
- **Presentation** — Between the end of a quarter and SECO's GDP release, the
  dashboard shows two nowcasts: the quarter just ended (first tile) and the quarter
  running (second tile), each also as a diamond in the growth chart. Until now only
  the running quarter's was shown, although the WAI's figure for the quarter just
  ended had been in `wai_data.csv` all along. The numbers did not change.
- **Presentation** — The range buttons (1m to 5y, 2015, 2020) on the growth chart
  start at the last week of the quarter before the period, so the quarterly WAI
  and GDP of that quarter are shown and the quarterly line no longer begins in the
  middle of the chart. The chart has half a week of margin at both ends, so the
  first and last markers are not cut by the edge. The numbers did not change.

## 2026-11-08

- **Presentation** — The first tile is the nowcast: the current quarter's
  quarter-on-quarter growth, annualised, the figure that compares with GDP. It
  used to show the latest week's growth rate under the label "QoQ annualised";
  that is an instantaneous weekly rate, annualised, which swings from week to
  week, and is now the second tile, "Latest week, annualised". The numbers did
  not change.
- **Presentation** — Both time charts have a date slider (one handle for the
  first week shown, one for the last) and range buttons for 1 month, 3 months,
  6 months and 1 year next to the existing ones. The header shows the latest
  week in the data ("Data to …") and the date of the update, instead of the
  model's evaluation date, which is the end of the current week period and can
  lie days after the last observation.
- **Presentation** — The main chart marks the nowcast: the current quarter's
  growth as the model predicts it from the data so far, as a red diamond at the
  latest week, with its quarter and value in the legend. It is the latest value
  of the quarterly series (`wai_qoq_q`, or `wai_yoy_q` in the year-over-year
  view) while that quarter has no published GDP; nothing new is published.
- **Presentation** — The contributions panel stacks the bars on average growth.
  The model has no constant: every series enters it standardised, so a factor of
  zero means GDP growing at its long-run average, which the published scale adds
  back. That average was drawn as a "Trend" bar, the same height in every week,
  which read as a time trend. It is now a dashed line at 1.7% that the bars stand
  on: the axis is still the growth rate, the line is still the WAI, and the bars
  explain why growth is above or below the average. The published files are
  unchanged; `trend` is still a component of `wai_contributions.csv`.
- The site moved from the former `wai-webapp` repository to this one, keeping its
  history. The data now comes from a private pipeline repository, weekly.

## 2026-10-12

- Nothing told anyone when the numbers stopped moving. The realistic failure of
  the update pipeline is not a crash but a quiet death, after which the page
  keeps serving stale figures that look entirely correct — visible to a reader
  in the "Data as of …" line, invisible to everyone else. CI now runs weekly and
  fails when `vintage_date` falls further behind than `STALE_AFTER_DAYS`, and a
  failed scheduled run mails the repository owner. The threshold is 365 days for
  now, because the upstream input is a deliberately frozen snapshot and a tight
  limit would be red from the day it landed; it wants tightening to a few weeks
  once new vintages actually arrive (#24).

## 2026-10-10

- An `@claude` mention in an issue or pull request comment now gets an answer
  from Claude Code, and a Claude review of any pull request can be started by
  hand from the Actions tab. Both are taken from mfbdfm and authenticate
  against the subscription rather than metered API credit. The review is
  manual-only to conserve quota, and takes the PR number as an input — mfbdfm's
  copy reads it from an event that a manual run does not have (#2).

- *Presentation.* Sharing the dashboard no longer produces a blank preview
  panel. `twitter:card` asked for `summary_large_image` while no `og:image` or
  `twitter:image` was ever declared, so platforms honouring the tag laid out a
  card around a picture that did not exist — worse than declaring nothing,
  because the title and description were squeezed into the space left over. It
  is now `summary`, which is what the tags actually support. A preview image
  would let the large card be honest instead, but that is a separate decision:
  a chart render goes stale on every data update and nothing here builds
  anything, so it was left for someone to commit to deliberately (#22).

- *Presentation.* The page now says something when JavaScript is off. Every
  visible number is drawn at run time from the CSV, so a reader with JavaScript
  disabled or blocked got a header, a row of controls that did nothing, and
  blank space — with no indication that anything was wrong. A `<noscript>`
  banner explains it and links straight to `wai_data.csv`, which is a published
  file and needs no JavaScript to read. The controls, the empty stat tiles and
  the empty chart are hidden in that state rather than left inert (#23).

- *Presentation.* The chart has a text alternative. The `<canvas>` was empty:
  no fallback content, no role and no label, so for anyone not looking at it the
  figure was simply absent — and axe never flagged it, because an empty canvas
  with no role could equally well be decorative. It now carries `role="img"` and
  a label rewritten on every render, naming the series actually plotted, the
  span covered and the latest reading. The page always had a genuine
  alternative in the Data table, but it is off by default and nothing connected
  the two; both the label and the canvas fallback now point at it (#23).

- The `a11y` job now gates merges. It was advisory while the page carried a
  backlog of accessibility violations; that backlog is empty in all three
  palettes, so a red run now means a change broke something. It stays a
  separate job from `check`, so the two kinds of failure are told apart at a
  glance (#21).

- The advisory `a11y` job now audits all three palettes instead of one. It ran
  in a headless browser at its default settings, which is to say the light
  `:root` and nothing else — and both contrast bugs the page has produced lived
  in a dark block, so **CI was green through both of them**. There are three
  passes now: `light`, `dark-toggle`, which presses the theme button, and
  `dark-media`, which emulates a dark operating system. The two dark passes are
  not redundant. The worse of the two bugs existed only in
  `:root[data-theme="dark"]`, so a run that reached dark through the media
  query alone would still have reported a clean page. Replayed against both
  bugs, the new passes report them at the ratios they were measured at by hand
  — 2.74:1 and 2.49:1 — while the light pass stays green, which is exactly the
  history. Nothing was installed to do it: `@axe-core/cli` has no way to set a
  theme before it audits, so the job drives the runner's own chromedriver over
  HTTP from a Node script using built-ins only (#20).

## 2026-09-03

- *Presentation.* The four accent-backed controls — the pressed View and Range
  buttons and the two download buttons — now clear WCAG AA in dark mode. White
  on the lifted dark `--brand` measured 2.49:1; the controls take a near-black
  label instead and read 7.01:1. `--on-brand` could not simply be darkened,
  because in dark it serves two backgrounds that disagree: the header band
  stays dark enough to want white (9.35:1), while `--brand` is now light enough
  to want dark text. So the token was split — `--on-brand` keeps the header,
  a new `--on-accent` takes the controls — and `.btn:hover` moved to its own
  `--accent-hover`, which lifts rather than darkens in dark mode so a
  near-black label stays readable. **Light mode is byte-identical in output**:
  `--on-accent` is the same white as `--on-brand` and `--accent-hover` the same
  `#173f47` as `--brand-dark`, so it is a pure refactor there and a real change
  only in the two dark blocks, both of which carry the new tokens (#15).

## 2026-08-27

- *Presentation.* Muted text and links now clear WCAG AA. `--text-muted` — the
  small print under the four stat tiles, and the whole footer — went from
  `#78776f` to `#6d6c65`, darkened just far enough to pass and no further, so
  it still recedes from the body text instead of joining it. Links were painted
  with `--series-wai`, the chart's blue: at 4.08:1 that clears the 3:1 AA asks
  of a graphical object and misses the 4.5:1 it asks of text, so darkening the
  shared token would have repainted the chart line to fix the prose. They have
  their own `--link` token now and the chart is untouched (#11).

- The same work found a real bug behind that one. `:root[data-theme="dark"]`,
  the block the theme toggle switches on, was missing six brand tokens —
  `--brand`, `--brand-dark` and the four `--on-brand-*` values — so for those it
  fell back to the light `:root` and painted `#276873` onto a `#1a1a19` tile at
  2.74:1. **The page was below AA only for readers on a light operating system
  who pressed the toggle**; the same page under a dark system read the
  `prefers-color-scheme` block, which had the values, and was fine. That is why
  it survived: the palette is defined three times and only one of the three was
  wrong (#11).

## 2026-08-26

- *Presentation.* The dashboard is wrapped in a `<main>` landmark and its four
  blocks — the stat tiles, the controls, the chart card and the notes — carry
  accessible names, which is what turns a plain `<section>` into a region a
  screen reader can jump to. There was previously no skip-to-content target at
  all. Markup only: every stylesheet rule selects on class, and the rendered
  page is byte-identical (#12).

- CI gained an advisory `a11y` job: it serves the page over `http://` and runs
  axe-core against it. Served, not opened as a file, because `fetch()` is
  blocked over `file://` and an auditor pointed at the file grades the error
  banner instead of the dashboard. A step before the audit asserts the page
  actually rendered, so a silent data failure cannot pass as a clean audit
  (#9).

- The issue queue can now be worked unattended: an agent picks up one issue
  labelled `agent-ready` per run, opens a pull request, and never merges. Every
  change is still reviewed by a human before it is published (#2).

- `CLAUDE.md` records the decisions that are invisible from the code — the
  absent build step, Chart.js being vendored rather than CDN-loaded, the
  palette living in three separate blocks — so that they are defended rather
  than tidied away by whoever reads the file next (#2).

- *Presentation.* First pass over the design list: the brand green applied as
  tokens across all three palette blocks, a full-bleed header band, larger type
  throughout, the legend moved below the figure, and each figure now says what
  it refers to (#5).

- Nothing verified a change before it reached the live page. CI now runs
  `tools/validate-data.mjs`, checks the vendored assets against
  `vendor/SHA256SUMS`, and validates `index.html`, all with no dependency of
  its own. The check worth the most is on `wai_meta.json`: it restates facts
  derivable from the CSV that the page never reads, so those fields could drift
  out of agreement with the data while the dashboard still looked entirely
  correct (#3).

## 2026-08-25

- **Data.** Republished from a fresh fit on corrected `mfbdfm` code. The level
  index had been compounding the net weekly growth rate with `exp(gr)` instead
  of `(1 + gr)` — an error that could only push the index up, and that
  compounded. It was invisible in normal times and not invisible in 2020: the
  gap of the level index against published GDP opened to 0.09 index points in
  2020Q2 and went on widening to 0.17 by 2021Q2 rather than closing. It now
  holds inside ±0.02 across that transition. **Anyone holding a copy of
  `wai_index` taken before this date has values of order 0.1 index points too
  high from 2020 onward.** The fix itself touches only the level index; the
  series was regenerated from a fresh fit, so the growth columns move by
  sampling noise too. The quarterly aggregate still matches published GDP at a
  correlation of 1.0000 (mfbdfm #92).

- **Data.** *Presentation.* The synthetic sample data is gone, replaced by a
  real fit: 5000 draws after 1000 burn-in, 1741 weeks from 1990-01-07. The
  sample banner and the `"sample": true` flag went with it.

- **Data.** *Presentation.* `wai_qoq_q` and `wai_yoy_q` added — the WAI
  aggregated the way GDP is actually measured. Quarterly GDP is a flow, the
  quarter's average activity, while `wai_qoq` is an instantaneous annualised
  rate, so the weekly line and the GDP points are not point-comparable. Across
  2020Q2 activity collapsed and recovered inside the quarter, so the two
  measures answer different questions: on the last week of that quarter
  `wai_qoq` reads +45.9% as activity rebounds, while the quarter's average
  growth is -23.2% against GDP's -23.1%. Showing only the weekly line beside
  GDP invited exactly that misreading.

- **Data.** *Presentation.* Published GDP is shown on all three views rather
  than on QoQ alone: `gdp_yoy` and `gdp_index` join `gdp_qoq` in the CSV, each
  converted to the scale its WAI counterpart uses.

## 2026-08-24

- Two licences, because code and results are different things: `LICENSE` (MIT)
  covers the page and the vendored libraries, `LICENSE-DATA` (CC BY 4.0) covers
  `wai_data.csv` and `wai_meta.json`. The data licence is scoped to the derived
  aggregate index only — the third-party source series behind it are licensed
  from their providers, are not in this repository, and are not redistributable
  under those terms.

- First publication. One HTML file, one CSV, no build step and no server:
  three views (QoQ growth, YoY growth, level index), a 95% credible band,
  published GDP overlaid, range presets, a data table for the non-visual path
  and client-side CSV download. Chart.js and its date adapter are vendored
  rather than pulled from a CDN, so the page has no third-party runtime
  dependency and cannot be broken by a CDN outage. The data in this first
  commit was synthetic and labelled as such on the page.
