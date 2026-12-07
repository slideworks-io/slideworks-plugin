# Charts: which chart shows which comparison

Read in full at step 3, when any slide has figures to plot. The steps themselves are in `SKILL.md`; where this file and a step differ, the step wins.

## Choosing the chart

Zelazny's rule: the message picks the chart, not the data. Three steps, in this order, for every chart.

**1. Message.** Write the title first. The same data can carry several messages, and each calls for a different chart.

**2. Comparison.** Name the one comparison the title makes, from its words:

| Comparison | The title claims | Signal words |
|---|---|---|
| Component | how one total splits into parts | share, % of, accounts for, mix, makes up |
| Item | how items rank against each other | leads, trails, ranks, largest, more/less than |
| Deviation | how items differ from a reference | above/below plan, gap to target, vs. budget, vs. peers |
| Time series | how a measure changed over periods | grew, fell, rose, since, trend, doubled, flat |
| Bridge | how a start value became an end value | from X to Y, drivers of the change, walk, offset |
| Frequency distribution | how many fall into each range | range, most fall between, concentrated in, spread |
| Correlation | whether one measure moves with another | rises with, varies with, tracks, related to |

A title that fits no row is a topic label: fix the title, not the chart. A title that fits two rows carries two claims: split the slide, use two charts side by side, or move one claim into the interpretation. Read what varies along the axis, not just the verb: "leads" across years is a time series, and "share" across years is composition over time.

**3. Form.** Choose by the comparison and the counts (connector chart type names in code):

- **Component.** One whole at one point in time with up to 6 parts: `pie` or `doughnut`, the largest or most important part starting at 12 o'clock, small parts grouped as "Other". More parts: a sorted `bar`. Several wholes (segments, players, periods): `bar_stacked_100` or `column_stacked_100`, never several pies. Total and parts both matter: `column_stacked`. More than 12 periods: stacked area from the reference slides.
- **Item.** `bar`, sorted by the value the title ranks on (descending to stress leaders, ascending to stress laggards), protagonist highlighted. Up to 12 bars beside a side panel; up to 30 on the full-width chart. Two to four measures: grouped `bar`, or two bar charts side by side when units differ. More measures: a table with Harvey balls or small multiples.
- **Deviation.** `bar` against a dashed `line` annotation at the target or benchmark; or `bar` of the differences either side of zero. A variance to plan broken into causes: `waterfall`. The reference is always on the chart.
- **Time series.** Up to about 8 periods where each period's level is the point (revenue, sales in a period): `column`. More periods, a trend or turning point, or levels carried over (headcount, prices, share): `line`. Two to four series over time: `line`, not grouped columns. More than 4 series: keep the protagonist and the few that matter, or use small multiples. A long series (monthly or weekly data) is one `line` with every point, up to 400: don't aggregate or thin it to fit. Cyclical data (months, seasons) is still a line. A level and a rate together: `combo` (columns, with the rate as a line on a second axis fixed at 0–20%) when the rate stays in that range; otherwise two charts. Time always runs left to right.
- **Bridge.** `waterfall`, start total, changes, end total (see Exhibit integrity).
- **Frequency distribution.** A histogram: `column` with 5 to 7 ordered, equal-width value bands as categories, labelled with their ranges; more bands: `line` across the bands. Spread per item (min, average, max): range plot from the reference slides.
- **Correlation.** `scatter` (up to 60 labelled points), with the expected pattern drawn as a line so outliers stand out where the layout allows; a third measure as `bubble` size. Few items, or an audience not used to scatters: paired bars, two `bar` charts side by side with the items in the same order, sorted on the first measure. The title says "rises with", not "is driven by", unless the source proves the cause (see Inference).

Never: 3-D charts, circular or radar charts for cyclical data, variable-width columns, several pies compared (a row of single-value progress rings is fine), a pie over time, overlapping bars, or one chart making two comparisons. Bars and columns are the workhorses of a consulting deck; a pie is rarely the best answer.
