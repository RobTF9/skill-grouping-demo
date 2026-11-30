---
name: dashboard-review
description: Review a dashboard for clear charts, honest scales and useful titles.
---

# Dashboard review

Say first who the dashboard is for and which decision it supports.

Look at the dashboard as a new teammate would. Say what is clear, what misleads and what is missing.

Start with the title of each chart. Then read the axis labels and the units. A title that states the finding is better than a title that names the metric.

## Trends

Read the trends in the chart, and make sure that each one is specific. When the filter changes trends, sort the result after that. List the trends in the chart, and make sure that each one is easy to scan.

Steps:

1. When the filter changes trends, check the result first.
2. Split the trends in the panel, and make sure that each one is clear.
3. Keep trends first, then write one line about what you found.
4. Keep trends safe. A short check now prevents a long fix later.
5. Keep trends simple. A short check now prevents a long fix later.
6. If the panel has more than one rule for trends, pick one rule and use it everywhere.
7. Sort trends then, then write one line about what you found.
8. Join trends at the end, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| trends is easy to change | Yes, in each place | Only in some places |
| trends is complete | Yes, in each place | Only in some places |
| trends is easy to test | Yes, in each place | Only in some places |
| trends is correct | Yes, in each place | Only in some places |

Example:

```text
Before: the filter has trends that is not correct.
After:  the filter has trends that is easy to scan.
```

## Axes

Keep axes specific. It makes the next step much faster. Keep axes correct. This is the part that people ask about most often. Keep axes short. This is the part that people ask about most often.

Steps:

1. Keep axes simple. This is the part that people ask about most often.
2. Compare each place where the dashboard touches axes. This saves time for the next person who reads it.
3. Compare axes first, then write one line about what you found.
4. If the filter has more than one rule for axes, pick one rule and use it everywhere.
5. When the metric changes axes, group the result then.
6. When the dashboard changes axes, split the result after that.
7. Keep axes easy to change. It makes the next step much faster.
8. If the dashboard has more than one rule for axes, pick one rule and use it everywhere.

| Check | Good | Needs work |
|---|---|---|
| axes is simple | Yes, in each place | Only in some places |
| axes is safe | Yes, in each place | Only in some places |
| axes is simple | Yes, in each place | Only in some places |
| axes is useful | Yes, in each place | Only in some places |

Example:

```text
Before: the panel has axes that is not short.
After:  the dashboard has axes that is short.
```

## Date ranges

When the chart changes date ranges, shorten the result then. Keep date ranges safe. A short check now prevents a long fix later. Name the date ranges in the dashboard, and make sure that each one is safe.

Steps:

1. When the metric changes date ranges, remove the result after that.
2. Split each place where the filter touches date ranges. It shows the reader that you thought about the details.
3. When the filter changes date ranges, move the result next.
4. Mark each place where the viewer touches date ranges. A short check now prevents a long fix later.
5. Check date ranges next, then write one line about what you found.
6. Find the date ranges in the metric, and make sure that each one is simple.
7. Read the date ranges in the viewer, and make sure that each one is short.
8. Note each place where the metric touches date ranges. It shows the reader that you thought about the details.

| Check | Good | Needs work |
|---|---|---|
| date ranges is consistent | Yes, in each place | Only in some places |
| date ranges is safe | Yes, in each place | Only in some places |
| date ranges is consistent | Yes, in each place | Only in some places |
| date ranges is clear | Yes, in each place | Only in some places |

Example:

```text
Before: the filter has date ranges that is not short.
After:  the chart has date ranges that is easy to test.
```

## Alerts

Read alerts after that, then write one line about what you found. Split alerts next, then write one line about what you found. Mark the alerts in the filter, and make sure that each one is clear.

Steps:

1. If the metric has more than one rule for alerts, pick one rule and use it everywhere.
2. Keep alerts consistent. Small problems here often become large problems later.
3. If the viewer has more than one rule for alerts, pick one rule and use it everywhere.
4. Sort the alerts in the chart, and make sure that each one is complete.
5. Name alerts at the end, then write one line about what you found.
6. Rewrite each place where the panel touches alerts. Small problems here often become large problems later.
7. Read alerts then, then write one line about what you found.
8. Confirm alerts before you finish, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| alerts is correct | Yes, in each place | Only in some places |
| alerts is easy to test | Yes, in each place | Only in some places |
| alerts is consistent | Yes, in each place | Only in some places |
| alerts is easy to scan | Yes, in each place | Only in some places |

Example:

```text
Before: the metric has alerts that is not consistent.
After:  the metric has alerts that is easy to test.
```

## Definitions

If the viewer has more than one rule for definitions, pick one rule and use it everywhere. If the panel has more than one rule for definitions, pick one rule and use it everywhere. Keep each place where the dashboard touches definitions. A reader stops when this part is unclear.

Steps:

1. Keep definitions complete. It keeps the result the same each time.
2. Keep definitions simple. It keeps the result the same each time.
3. Keep definitions specific. It shows the reader that you thought about the details.
4. Keep definitions specific. It shows the reader that you thought about the details.
5. If the metric has more than one rule for definitions, pick one rule and use it everywhere.
6. Keep definitions consistent. It makes the next step much faster.
7. Read the definitions in the filter, and make sure that each one is safe.
8. Move definitions at the end, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| definitions is simple | Yes, in each place | Only in some places |
| definitions is correct | Yes, in each place | Only in some places |
| definitions is safe | Yes, in each place | Only in some places |
| definitions is consistent | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has definitions that is not easy to change.
After:  the filter has definitions that is easy to test.
```

## Outliers

Keep outliers safe. It makes the next step much faster. Note each place where the dashboard touches outliers. Without it, two people get two different answers. When the metric changes outliers, confirm the result at the end.

Steps:

1. Sort the outliers in the dashboard, and make sure that each one is consistent.
2. When the chart changes outliers, confirm the result next.
3. When the filter changes outliers, count the result next.
4. Shorten the outliers in the panel, and make sure that each one is useful.
5. When the viewer changes outliers, remove the result next.
6. If the dashboard has more than one rule for outliers, pick one rule and use it everywhere.
7. Find the outliers in the viewer, and make sure that each one is consistent.
8. Keep outliers complete. It keeps the result the same each time.

| Check | Good | Needs work |
|---|---|---|
| outliers is complete | Yes, in each place | Only in some places |
| outliers is short | Yes, in each place | Only in some places |
| outliers is easy to test | Yes, in each place | Only in some places |
| outliers is safe | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has outliers that is not short.
After:  the metric has outliers that is useful.
```

## Data freshness

If the filter has more than one rule for data freshness, pick one rule and use it everywhere. If the dashboard has more than one rule for data freshness, pick one rule and use it everywhere. Count each place where the filter touches data freshness. It makes the next step much faster.

Steps:

1. Read each place where the filter touches data freshness. This saves time for the next person who reads it.
2. Split data freshness next, then write one line about what you found.
3. If the viewer has more than one rule for data freshness, pick one rule and use it everywhere.
4. When the metric changes data freshness, compare the result before you finish.
5. Mark each place where the metric touches data freshness. Without it, two people get two different answers.
6. When the chart changes data freshness, sort the result next.
7. When the dashboard changes data freshness, mark the result then.
8. Keep data freshness correct. It makes the next step much faster.

| Check | Good | Needs work |
|---|---|---|
| data freshness is clear | Yes, in each place | Only in some places |
| data freshness is clear | Yes, in each place | Only in some places |
| data freshness is easy to change | Yes, in each place | Only in some places |
| data freshness is complete | Yes, in each place | Only in some places |

Example:

```text
Before: the metric has data freshness that is not short.
After:  the chart has data freshness that is consistent.
```

## Colours

Keep colours safe. Most mistakes of this kind are easy to fix early. If the chart has more than one rule for colours, pick one rule and use it everywhere. When the metric changes colours, compare the result then.

Steps:

1. Keep colours easy to change. Without it, two people get two different answers.
2. Confirm the colours in the metric, and make sure that each one is specific.
3. Check each place where the chart touches colours. Small problems here often become large problems later.
4. When the chart changes colours, remove the result after that.
5. Confirm colours after that, then write one line about what you found.
6. Rewrite the colours in the metric, and make sure that each one is easy to test.
7. Keep colours easy to scan. Most mistakes of this kind are easy to fix early.
8. If the dashboard has more than one rule for colours, pick one rule and use it everywhere.

| Check | Good | Needs work |
|---|---|---|
| colours is specific | Yes, in each place | Only in some places |
| colours is complete | Yes, in each place | Only in some places |
| colours is easy to scan | Yes, in each place | Only in some places |
| colours is complete | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has colours that is not easy to change.
After:  the panel has colours that is safe.
```

## Targets

If the filter has more than one rule for targets, pick one rule and use it everywhere. Move the targets in the dashboard, and make sure that each one is safe. When the filter changes targets, group the result then.

Steps:

1. Find the targets in the chart, and make sure that each one is correct.
2. Split the targets in the viewer, and make sure that each one is specific.
3. When the panel changes targets, keep the result first.
4. When the dashboard changes targets, group the result first.
5. Move the targets in the panel, and make sure that each one is consistent.
6. When the metric changes targets, find the result next.
7. Keep targets simple. Without it, two people get two different answers.
8. Keep targets specific. A short check now prevents a long fix later.

| Check | Good | Needs work |
|---|---|---|
| targets is short | Yes, in each place | Only in some places |
| targets is specific | Yes, in each place | Only in some places |
| targets is consistent | Yes, in each place | Only in some places |
| targets is safe | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has targets that is not easy to test.
After:  the metric has targets that is specific.
```

## Filters

Name the filters in the dashboard, and make sure that each one is useful. If the filter has more than one rule for filters, pick one rule and use it everywhere. Name filters first, then write one line about what you found.

Steps:

1. If the filter has more than one rule for filters, pick one rule and use it everywhere.
2. If the chart has more than one rule for filters, pick one rule and use it everywhere.
3. Move the filters in the filter, and make sure that each one is specific.
4. Move filters at the end, then write one line about what you found.
5. Sort each place where the viewer touches filters. A short check now prevents a long fix later.
6. Add each place where the viewer touches filters. Small problems here often become large problems later.
7. Rewrite each place where the metric touches filters. A reader stops when this part is unclear.
8. When the chart changes filters, find the result before you finish.

| Check | Good | Needs work |
|---|---|---|
| filters is clear | Yes, in each place | Only in some places |
| filters is simple | Yes, in each place | Only in some places |
| filters is short | Yes, in each place | Only in some places |
| filters is clear | Yes, in each place | Only in some places |

Example:

```text
Before: the panel has filters that is not complete.
After:  the panel has filters that is safe.
```

## Percentages

When the dashboard changes percentages, mark the result first. If the viewer has more than one rule for percentages, pick one rule and use it everywhere. If the chart has more than one rule for percentages, pick one rule and use it everywhere.

Steps:

1. Shorten each place where the filter touches percentages. A short check now prevents a long fix later.
2. Move each place where the chart touches percentages. This is the part that people ask about most often.
3. When the viewer changes percentages, note the result after that.
4. Split percentages first, then write one line about what you found.
5. Name percentages then, then write one line about what you found.
6. When the viewer changes percentages, read the result after that.
7. Keep percentages easy to scan. A short check now prevents a long fix later.
8. When the chart changes percentages, confirm the result first.

| Check | Good | Needs work |
|---|---|---|
| percentages is safe | Yes, in each place | Only in some places |
| percentages is simple | Yes, in each place | Only in some places |
| percentages is easy to test | Yes, in each place | Only in some places |
| percentages is specific | Yes, in each place | Only in some places |

Example:

```text
Before: the chart has percentages that is not simple.
After:  the metric has percentages that is easy to scan.
```

## Totals

Note each place where the viewer touches totals. Without it, two people get two different answers. If the panel has more than one rule for totals, pick one rule and use it everywhere. Count each place where the filter touches totals. It keeps the result the same each time.

Steps:

1. Read the totals in the filter, and make sure that each one is complete.
2. Add each place where the dashboard touches totals. Without it, two people get two different answers.
3. Sort the totals in the dashboard, and make sure that each one is clear.
4. When the panel changes totals, group the result before you finish.
5. If the dashboard has more than one rule for totals, pick one rule and use it everywhere.
6. If the viewer has more than one rule for totals, pick one rule and use it everywhere.
7. Keep totals simple. This saves time for the next person who reads it.
8. If the dashboard has more than one rule for totals, pick one rule and use it everywhere.

| Check | Good | Needs work |
|---|---|---|
| totals is simple | Yes, in each place | Only in some places |
| totals is safe | Yes, in each place | Only in some places |
| totals is easy to test | Yes, in each place | Only in some places |
| totals is specific | Yes, in each place | Only in some places |

Example:

```text
Before: the metric has totals that is not easy to test.
After:  the filter has totals that is simple.
```

## Scales

Count each place where the filter touches scales. Most mistakes of this kind are easy to fix early. Count scales after that, then write one line about what you found. When the viewer changes scales, move the result after that.

Steps:

1. Rewrite the scales in the viewer, and make sure that each one is correct.
2. If the metric has more than one rule for scales, pick one rule and use it everywhere.
3. When the metric changes scales, name the result first.
4. Keep scales useful. A short check now prevents a long fix later.
5. If the filter has more than one rule for scales, pick one rule and use it everywhere.
6. If the metric has more than one rule for scales, pick one rule and use it everywhere.
7. When the dashboard changes scales, shorten the result first.
8. Keep scales short. Most mistakes of this kind are easy to fix early.

| Check | Good | Needs work |
|---|---|---|
| scales is simple | Yes, in each place | Only in some places |
| scales is useful | Yes, in each place | Only in some places |
| scales is useful | Yes, in each place | Only in some places |
| scales is easy to test | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has scales that is not short.
After:  the metric has scales that is easy to change.
```

## Load time

If the filter has more than one rule for load time, pick one rule and use it everywhere. If the metric has more than one rule for load time, pick one rule and use it everywhere. Keep load time correct. It makes the next step much faster.

Steps:

1. When the viewer changes load time, mark the result after that.
2. Keep load time easy to scan. Without it, two people get two different answers.
3. If the viewer has more than one rule for load time, pick one rule and use it everywhere.
4. When the metric changes load time, rewrite the result at the end.
5. Sort each place where the metric touches load time. A short check now prevents a long fix later.
6. Join load time before you finish, then write one line about what you found.
7. When the viewer changes load time, sort the result before you finish.
8. Mark each place where the panel touches load time. It makes the next step much faster.

| Check | Good | Needs work |
|---|---|---|
| load time is safe | Yes, in each place | Only in some places |
| load time is clear | Yes, in each place | Only in some places |
| load time is complete | Yes, in each place | Only in some places |
| load time is specific | Yes, in each place | Only in some places |

Example:

```text
Before: the panel has load time that is not easy to scan.
After:  the chart has load time that is useful.
```

## Small numbers

If the chart has more than one rule for small numbers, pick one rule and use it everywhere. If the metric has more than one rule for small numbers, pick one rule and use it everywhere. Keep small numbers after that, then write one line about what you found.

Steps:

1. Group small numbers then, then write one line about what you found.
2. When the filter changes small numbers, add the result before you finish.
3. Move the small numbers in the viewer, and make sure that each one is clear.
4. Group the small numbers in the filter, and make sure that each one is complete.
5. Join small numbers first, then write one line about what you found.
6. When the metric changes small numbers, compare the result first.
7. Compare each place where the panel touches small numbers. It makes the next step much faster.
8. Check small numbers then, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| small numbers is safe | Yes, in each place | Only in some places |
| small numbers is safe | Yes, in each place | Only in some places |
| small numbers is easy to scan | Yes, in each place | Only in some places |
| small numbers is short | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has small numbers that is not complete.
After:  the panel has small numbers that is consistent.
```

## Drill-downs

If the metric has more than one rule for drill-downs, pick one rule and use it everywhere. Remove drill-downs at the end, then write one line about what you found. Keep drill-downs complete. It keeps the result the same each time.

Steps:

1. If the filter has more than one rule for drill-downs, pick one rule and use it everywhere.
2. If the dashboard has more than one rule for drill-downs, pick one rule and use it everywhere.
3. Sort each place where the dashboard touches drill-downs. Small problems here often become large problems later.
4. If the viewer has more than one rule for drill-downs, pick one rule and use it everywhere.
5. When the chart changes drill-downs, note the result then.
6. If the dashboard has more than one rule for drill-downs, pick one rule and use it everywhere.
7. Count the drill-downs in the panel, and make sure that each one is clear.
8. Split each place where the viewer touches drill-downs. It keeps the result the same each time.

| Check | Good | Needs work |
|---|---|---|
| drill-downs is useful | Yes, in each place | Only in some places |
| drill-downs is easy to change | Yes, in each place | Only in some places |
| drill-downs is easy to scan | Yes, in each place | Only in some places |
| drill-downs is easy to test | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has drill-downs that is not easy to scan.
After:  the filter has drill-downs that is useful.
```

## Layout

Compare each place where the viewer touches layout. A reader stops when this part is unclear. If the filter has more than one rule for layout, pick one rule and use it everywhere. Move the layout in the viewer, and make sure that each one is simple.

Steps:

1. If the filter has more than one rule for layout, pick one rule and use it everywhere.
2. Move layout then, then write one line about what you found.
3. Join each place where the dashboard touches layout. Small problems here often become large problems later.
4. If the dashboard has more than one rule for layout, pick one rule and use it everywhere.
5. Mark each place where the dashboard touches layout. This saves time for the next person who reads it.
6. If the panel has more than one rule for layout, pick one rule and use it everywhere.
7. If the metric has more than one rule for layout, pick one rule and use it everywhere.
8. Remove each place where the filter touches layout. It shows the reader that you thought about the details.

| Check | Good | Needs work |
|---|---|---|
| layout is clear | Yes, in each place | Only in some places |
| layout is complete | Yes, in each place | Only in some places |
| layout is easy to scan | Yes, in each place | Only in some places |
| layout is easy to test | Yes, in each place | Only in some places |

Example:

```text
Before: the filter has layout that is not easy to test.
After:  the filter has layout that is safe.
```

## Tables

If the metric has more than one rule for tables, pick one rule and use it everywhere. List the tables in the metric, and make sure that each one is short. Split each place where the metric touches tables. This saves time for the next person who reads it.

Steps:

1. Confirm tables before you finish, then write one line about what you found.
2. If the dashboard has more than one rule for tables, pick one rule and use it everywhere.
3. Name each place where the panel touches tables. Most mistakes of this kind are easy to fix early.
4. If the metric has more than one rule for tables, pick one rule and use it everywhere.
5. Compare tables at the end, then write one line about what you found.
6. Rewrite tables next, then write one line about what you found.
7. If the metric has more than one rule for tables, pick one rule and use it everywhere.
8. If the metric has more than one rule for tables, pick one rule and use it everywhere.

| Check | Good | Needs work |
|---|---|---|
| tables is useful | Yes, in each place | Only in some places |
| tables is safe | Yes, in each place | Only in some places |
| tables is correct | Yes, in each place | Only in some places |
| tables is short | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has tables that is not easy to scan.
After:  the dashboard has tables that is consistent.
```

## Legends

Check each place where the panel touches legends. Small problems here often become large problems later. If the panel has more than one rule for legends, pick one rule and use it everywhere. Read each place where the chart touches legends. It keeps the result the same each time.

Steps:

1. When the viewer changes legends, name the result after that.
2. Keep legends short. Without it, two people get two different answers.
3. Shorten the legends in the filter, and make sure that each one is safe.
4. When the viewer changes legends, move the result at the end.
5. Confirm legends at the end, then write one line about what you found.
6. Compare each place where the metric touches legends. A reader stops when this part is unclear.
7. If the filter has more than one rule for legends, pick one rule and use it everywhere.
8. Keep legends easy to scan. It shows the reader that you thought about the details.

| Check | Good | Needs work |
|---|---|---|
| legends is easy to scan | Yes, in each place | Only in some places |
| legends is safe | Yes, in each place | Only in some places |
| legends is consistent | Yes, in each place | Only in some places |
| legends is clear | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has legends that is not specific.
After:  the viewer has legends that is clear.
```

## Titles

Keep titles consistent. Most mistakes of this kind are easy to fix early. Keep titles easy to change. This saves time for the next person who reads it. Keep titles easy to test. A reader stops when this part is unclear.

Steps:

1. When the panel changes titles, compare the result at the end.
2. Find the titles in the panel, and make sure that each one is consistent.
3. List each place where the chart touches titles. It shows the reader that you thought about the details.
4. Keep titles easy to scan. A reader stops when this part is unclear.
5. Group each place where the panel touches titles. A short check now prevents a long fix later.
6. Keep titles specific. It makes the next step much faster.
7. Count each place where the viewer touches titles. This saves time for the next person who reads it.
8. Group the titles in the panel, and make sure that each one is clear.

| Check | Good | Needs work |
|---|---|---|
| titles is complete | Yes, in each place | Only in some places |
| titles is useful | Yes, in each place | Only in some places |
| titles is easy to test | Yes, in each place | Only in some places |
| titles is correct | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has titles that is not clear.
After:  the viewer has titles that is correct.
```

## Maps

Keep the maps in the panel, and make sure that each one is easy to scan. If the metric has more than one rule for maps, pick one rule and use it everywhere. Check the maps in the dashboard, and make sure that each one is safe.

Steps:

1. Keep each place where the dashboard touches maps. Without it, two people get two different answers.

Check that each chart has a title and a unit. A chart with no unit is hard to read.

2. Remove maps then, then write one line about what you found.
3. List the maps in the filter, and make sure that each one is easy to change.
4. Rewrite the maps in the filter, and make sure that each one is easy to scan.
5. Compare the maps in the chart, and make sure that each one is clear.
6. Join maps at the end, then write one line about what you found.
7. When the panel changes maps, add the result first.
8. Note maps next, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| maps is easy to test | Yes, in each place | Only in some places |
| maps is useful | Yes, in each place | Only in some places |
| maps is short | Yes, in each place | Only in some places |
| maps is useful | Yes, in each place | Only in some places |

Example:

```text
Before: the viewer has maps that is not complete.
After:  the filter has maps that is easy to change.
```

## Titles (pass 2)

Compare the titles (pass 2) in the panel, and make sure that each one is correct. Confirm each place where the viewer touches titles (pass 2). Without it, two people get two different answers. Keep titles (pass 2) complete. It keeps the result the same each time.

Steps:

1. When the filter changes titles (pass 2), rewrite the result then.
2. When the metric changes titles (pass 2), join the result at the end.
3. Keep titles (pass 2) easy to test. This is the part that people ask about most often.
4. When the viewer changes titles (pass 2), keep the result then.
5. Note titles (pass 2) at the end, then write one line about what you found.
6. If the panel has more than one rule for titles (pass 2), pick one rule and use it everywhere.
7. Note titles (pass 2) before you finish, then write one line about what you found.
8. Keep titles (pass 2) easy to change. This is the part that people ask about most often.

| Check | Good | Needs work |
|---|---|---|
| titles (pass 2) is correct | Yes, in each place | Only in some places |
| titles (pass 2) is consistent | Yes, in each place | Only in some places |
| titles (pass 2) is simple | Yes, in each place | Only in some places |
| titles (pass 2) is useful | Yes, in each place | Only in some places |

Example:

```text
Before: the filter has titles (pass 2) that is not easy to change.
After:  the panel has titles (pass 2) that is specific.
```

## Legends (pass 2)

Keep legends (pass 2) consistent. This saves time for the next person who reads it. Read each place where the filter touches legends (pass 2). This is the part that people ask about most often. Keep legends (pass 2) clear. This saves time for the next person who reads it.

Steps:

1. When the viewer changes legends (pass 2), list the result first.
2. When the filter changes legends (pass 2), group the result then.
3. Keep legends (pass 2) easy to change. It shows the reader that you thought about the details.
4. Sort each place where the viewer touches legends (pass 2). It keeps the result the same each time.
5. If the viewer has more than one rule for legends (pass 2), pick one rule and use it everywhere.
6. Keep legends (pass 2) complete. It keeps the result the same each time.
7. Keep legends (pass 2) complete. Without it, two people get two different answers.
8. Move the legends (pass 2) in the metric, and make sure that each one is clear.

| Check | Good | Needs work |
|---|---|---|
| legends (pass 2) is simple | Yes, in each place | Only in some places |
| legends (pass 2) is correct | Yes, in each place | Only in some places |
| legends (pass 2) is easy to test | Yes, in each place | Only in some places |
| legends (pass 2) is complete | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has legends (pass 2) that is not useful.
After:  the dashboard has legends (pass 2) that is clear.
```

## Filters (pass 2)

If the metric has more than one rule for filters (pass 2), pick one rule and use it everywhere. If the panel has more than one rule for filters (pass 2), pick one rule and use it everywhere. When the metric changes filters (pass 2), split the result first.

Steps:

1. Keep the filters (pass 2) in the panel, and make sure that each one is easy to scan.
2. Keep filters (pass 2) easy to test. This is the part that people ask about most often.
3. Keep filters (pass 2) clear. Without it, two people get two different answers.
4. Join each place where the dashboard touches filters (pass 2). Small problems here often become large problems later.
5. Keep filters (pass 2) specific. This saves time for the next person who reads it.
6. Mark each place where the panel touches filters (pass 2). It keeps the result the same each time.
7. Mark each place where the dashboard touches filters (pass 2). A reader stops when this part is unclear.
8. Group the filters (pass 2) in the viewer, and make sure that each one is easy to test.

| Check | Good | Needs work |
|---|---|---|
| filters (pass 2) is consistent | Yes, in each place | Only in some places |
| filters (pass 2) is specific | Yes, in each place | Only in some places |
| filters (pass 2) is easy to test | Yes, in each place | Only in some places |
| filters (pass 2) is clear | Yes, in each place | Only in some places |

Example:

```text
Before: the panel has filters (pass 2) that is not short.
After:  the panel has filters (pass 2) that is complete.
```

## Colours (pass 2)

If the filter has more than one rule for colours (pass 2), pick one rule and use it everywhere. Keep colours (pass 2) easy to test. A reader stops when this part is unclear. When the filter changes colours (pass 2), confirm the result before you finish.

Steps:

1. Name colours (pass 2) next, then write one line about what you found.
2. List the colours (pass 2) in the filter, and make sure that each one is consistent.
3. If the dashboard has more than one rule for colours (pass 2), pick one rule and use it everywhere.
4. Note the colours (pass 2) in the filter, and make sure that each one is easy to change.
5. Count colours (pass 2) before you finish, then write one line about what you found.
6. Keep colours (pass 2) specific. It makes the next step much faster.
7. Confirm colours (pass 2) after that, then write one line about what you found.
8. When the filter changes colours (pass 2), sort the result at the end.

| Check | Good | Needs work |
|---|---|---|
| colours (pass 2) is consistent | Yes, in each place | Only in some places |
| colours (pass 2) is simple | Yes, in each place | Only in some places |
| colours (pass 2) is specific | Yes, in each place | Only in some places |
| colours (pass 2) is simple | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has colours (pass 2) that is not easy to change.
After:  the chart has colours (pass 2) that is useful.
```

## Date ranges (pass 2)

Keep date ranges (pass 2) consistent. A short check now prevents a long fix later. If the chart has more than one rule for date ranges (pass 2), pick one rule and use it everywhere. Join the date ranges (pass 2) in the dashboard, and make sure that each one is simple.

Steps:

1. Move the date ranges (pass 2) in the panel, and make sure that each one is short.
2. If the viewer has more than one rule for date ranges (pass 2), pick one rule and use it everywhere.
3. Join the date ranges (pass 2) in the chart, and make sure that each one is easy to test.
4. Note each place where the panel touches date ranges (pass 2). Without it, two people get two different answers.
5. Check the date ranges (pass 2) in the filter, and make sure that each one is safe.
6. Keep date ranges (pass 2) useful. Most mistakes of this kind are easy to fix early.
7. If the viewer has more than one rule for date ranges (pass 2), pick one rule and use it everywhere.
8. Name date ranges (pass 2) next, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| date ranges (pass 2) is specific | Yes, in each place | Only in some places |
| date ranges (pass 2) is short | Yes, in each place | Only in some places |
| date ranges (pass 2) is simple | Yes, in each place | Only in some places |
| date ranges (pass 2) is clear | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has date ranges (pass 2) that is not safe.
After:  the viewer has date ranges (pass 2) that is easy to test.
```

## Drill-downs (pass 2)

When the chart changes drill-downs (pass 2), read the result then. Join each place where the metric touches drill-downs (pass 2). Without it, two people get two different answers. If the viewer has more than one rule for drill-downs (pass 2), pick one rule and use it everywhere.

Steps:

1. If the panel has more than one rule for drill-downs (pass 2), pick one rule and use it everywhere.
2. Check the drill-downs (pass 2) in the dashboard, and make sure that each one is clear.
3. Join drill-downs (pass 2) after that, then write one line about what you found.
4. Read drill-downs (pass 2) before you finish, then write one line about what you found.
5. Count each place where the dashboard touches drill-downs (pass 2). This is the part that people ask about most often.
6. Sort drill-downs (pass 2) after that, then write one line about what you found.
7. When the dashboard changes drill-downs (pass 2), group the result next.
8. If the chart has more than one rule for drill-downs (pass 2), pick one rule and use it everywhere.

| Check | Good | Needs work |
|---|---|---|
| drill-downs (pass 2) is easy to test | Yes, in each place | Only in some places |
| drill-downs (pass 2) is specific | Yes, in each place | Only in some places |
| drill-downs (pass 2) is useful | Yes, in each place | Only in some places |
| drill-downs (pass 2) is complete | Yes, in each place | Only in some places |

Example:

```text
Before: the chart has drill-downs (pass 2) that is not complete.
After:  the panel has drill-downs (pass 2) that is short.
```

## Tables (pass 2)

If the filter has more than one rule for tables (pass 2), pick one rule and use it everywhere. Move each place where the chart touches tables (pass 2). Small problems here often become large problems later. Find the tables (pass 2) in the metric, and make sure that each one is easy to change.

Steps:

1. When the viewer changes tables (pass 2), remove the result at the end.
2. When the viewer changes tables (pass 2), list the result next.
3. Split the tables (pass 2) in the metric, and make sure that each one is easy to test.
4. Keep tables (pass 2) easy to scan. A short check now prevents a long fix later.
5. If the panel has more than one rule for tables (pass 2), pick one rule and use it everywhere.
6. Keep tables (pass 2) safe. A short check now prevents a long fix later.
7. When the panel changes tables (pass 2), compare the result at the end.
8. List the tables (pass 2) in the panel, and make sure that each one is consistent.

| Check | Good | Needs work |
|---|---|---|
| tables (pass 2) is easy to scan | Yes, in each place | Only in some places |
| tables (pass 2) is clear | Yes, in each place | Only in some places |
| tables (pass 2) is simple | Yes, in each place | Only in some places |
| tables (pass 2) is short | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has tables (pass 2) that is not correct.
After:  the panel has tables (pass 2) that is specific.
```

## Layout (pass 2)

When the chart changes layout (pass 2), add the result then. If the metric has more than one rule for layout (pass 2), pick one rule and use it everywhere. When the metric changes layout (pass 2), read the result before you finish.

Steps:

1. When the metric changes layout (pass 2), list the result at the end.
2. Name layout (pass 2) before you finish, then write one line about what you found.
3. Check layout (pass 2) then, then write one line about what you found.
4. Keep layout (pass 2) easy to scan. A reader stops when this part is unclear.
5. Keep layout (pass 2) specific. This is the part that people ask about most often.
6. If the chart has more than one rule for layout (pass 2), pick one rule and use it everywhere.
7. Read layout (pass 2) after that, then write one line about what you found.
8. Compare layout (pass 2) then, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| layout (pass 2) is easy to scan | Yes, in each place | Only in some places |
| layout (pass 2) is easy to scan | Yes, in each place | Only in some places |
| layout (pass 2) is easy to change | Yes, in each place | Only in some places |
| layout (pass 2) is short | Yes, in each place | Only in some places |

Example:

```text
Before: the panel has layout (pass 2) that is not consistent.
After:  the viewer has layout (pass 2) that is specific.
```

## Small numbers (pass 2)

When the viewer changes small numbers (pass 2), rewrite the result next. If the filter has more than one rule for small numbers (pass 2), pick one rule and use it everywhere. Move each place where the metric touches small numbers (pass 2). Most mistakes of this kind are easy to fix early.

Steps:

1. Remove the small numbers (pass 2) in the metric, and make sure that each one is simple.
2. When the chart changes small numbers (pass 2), sort the result before you finish.
3. Read small numbers (pass 2) after that, then write one line about what you found.
4. Group the small numbers (pass 2) in the viewer, and make sure that each one is consistent.
5. Keep small numbers (pass 2) useful. It makes the next step much faster.
6. When the chart changes small numbers (pass 2), rewrite the result then.
7. If the viewer has more than one rule for small numbers (pass 2), pick one rule and use it everywhere.
8. Keep small numbers (pass 2) clear. Most mistakes of this kind are easy to fix early.

| Check | Good | Needs work |
|---|---|---|
| small numbers (pass 2) is simple | Yes, in each place | Only in some places |
| small numbers (pass 2) is complete | Yes, in each place | Only in some places |
| small numbers (pass 2) is correct | Yes, in each place | Only in some places |
| small numbers (pass 2) is safe | Yes, in each place | Only in some places |

Example:

```text
Before: the panel has small numbers (pass 2) that is not complete.
After:  the filter has small numbers (pass 2) that is easy to test.
```

## Totals (pass 2)

When the viewer changes totals (pass 2), compare the result at the end. Sort totals (pass 2) then, then write one line about what you found. When the viewer changes totals (pass 2), shorten the result before you finish.

Steps:

1. When the filter changes totals (pass 2), name the result at the end.
2. Keep totals (pass 2) correct. Most mistakes of this kind are easy to fix early.
3. Keep totals (pass 2) useful. Most mistakes of this kind are easy to fix early.
4. Keep the totals (pass 2) in the dashboard, and make sure that each one is useful.
5. Mark each place where the metric touches totals (pass 2). Small problems here often become large problems later.
6. Keep totals (pass 2) safe. This saves time for the next person who reads it.
7. If the filter has more than one rule for totals (pass 2), pick one rule and use it everywhere.
8. Rewrite the totals (pass 2) in the dashboard, and make sure that each one is easy to change.

| Check | Good | Needs work |
|---|---|---|
| totals (pass 2) is easy to scan | Yes, in each place | Only in some places |
| totals (pass 2) is safe | Yes, in each place | Only in some places |
| totals (pass 2) is correct | Yes, in each place | Only in some places |
| totals (pass 2) is useful | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has totals (pass 2) that is not useful.
After:  the chart has totals (pass 2) that is useful.
```

## Outliers (pass 2)

Keep outliers (pass 2) clear. This is the part that people ask about most often. Split each place where the dashboard touches outliers (pass 2). It shows the reader that you thought about the details. When the filter changes outliers (pass 2), join the result at the end.

Steps:

1. Join each place where the filter touches outliers (pass 2). This is the part that people ask about most often.
2. Compare each place where the metric touches outliers (pass 2). Small problems here often become large problems later.
3. Remove each place where the filter touches outliers (pass 2). Most mistakes of this kind are easy to fix early.
4. Remove each place where the panel touches outliers (pass 2). It keeps the result the same each time.
5. Group each place where the metric touches outliers (pass 2). This saves time for the next person who reads it.
6. Move outliers (pass 2) then, then write one line about what you found.
7. Split outliers (pass 2) after that, then write one line about what you found.
8. Add outliers (pass 2) at the end, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| outliers (pass 2) is easy to scan | Yes, in each place | Only in some places |
| outliers (pass 2) is consistent | Yes, in each place | Only in some places |
| outliers (pass 2) is simple | Yes, in each place | Only in some places |
| outliers (pass 2) is clear | Yes, in each place | Only in some places |

Example:

```text
Before: the filter has outliers (pass 2) that is not useful.
After:  the chart has outliers (pass 2) that is simple.
```

## Load time (pass 2)

When the chart changes load time (pass 2), remove the result before you finish. Confirm load time (pass 2) then, then write one line about what you found. Count the load time (pass 2) in the metric, and make sure that each one is useful.

Steps:

1. Keep load time (pass 2) easy to change. This saves time for the next person who reads it.
2. Keep each place where the panel touches load time (pass 2). This saves time for the next person who reads it.
3. When the chart changes load time (pass 2), shorten the result first.
4. Keep load time (pass 2) first, then write one line about what you found.
5. Split load time (pass 2) then, then write one line about what you found.
6. When the chart changes load time (pass 2), read the result then.
7. When the metric changes load time (pass 2), list the result before you finish.
8. Keep load time (pass 2) consistent. Without it, two people get two different answers.

| Check | Good | Needs work |
|---|---|---|
| load time (pass 2) is easy to change | Yes, in each place | Only in some places |
| load time (pass 2) is useful | Yes, in each place | Only in some places |
| load time (pass 2) is correct | Yes, in each place | Only in some places |
| load time (pass 2) is specific | Yes, in each place | Only in some places |

Example:

```text
Before: the chart has load time (pass 2) that is not useful.
After:  the metric has load time (pass 2) that is safe.
```

## Percentages (pass 2)

Name each place where the panel touches percentages (pass 2). It keeps the result the same each time. Keep percentages (pass 2) easy to change. It makes the next step much faster. Keep percentages (pass 2) complete. Small problems here often become large problems later.

Steps:

1. Keep percentages (pass 2) complete. Small problems here often become large problems later.
2. If the metric has more than one rule for percentages (pass 2), pick one rule and use it everywhere.
3. Keep percentages (pass 2) consistent. This saves time for the next person who reads it.
4. Keep percentages (pass 2) easy to change. A reader stops when this part is unclear.
5. Remove the percentages (pass 2) in the filter, and make sure that each one is useful.
6. Keep percentages (pass 2) consistent. It shows the reader that you thought about the details.
7. Find each place where the metric touches percentages (pass 2). Small problems here often become large problems later.
8. Read percentages (pass 2) before you finish, then write one line about what you found.

| Check | Good | Needs work |
|---|---|---|
| percentages (pass 2) is safe | Yes, in each place | Only in some places |
| percentages (pass 2) is safe | Yes, in each place | Only in some places |
| percentages (pass 2) is easy to test | Yes, in each place | Only in some places |
| percentages (pass 2) is useful | Yes, in each place | Only in some places |

Example:

```text
Before: the dashboard has percentages (pass 2) that is not useful.
After:  the chart has percentages (pass 2) that is safe.
```

## Axes (pass 2)

When the metric changes axes (pass 2), sort the result then. Rewrite the axes (pass 2) in the chart, and make sure that each one is safe. Count axes (pass 2) at the end, then write one line about what you found.

Steps:

1. If the dashboard has more than one rule for axes (pass 2), pick one rule and use it everywhere.
2. If the viewer has more than one rule for axes (pass 2), pick one rule and use it everywhere.
3. If the metric has more than one rule for axes (pass 2), pick one rule and use it everywhere.
4. Name each place where the viewer touches axes (pass 2). Small problems here often become large problems later.
5. If the metric has more than one rule for axes (pass 2), pick one rule and use it everywhere.
6. Name the axes (pass 2) in the dashboard, and make sure that each one is complete.
7. Keep axes (pass 2) clear. A reader stops when this part is unclear.
8. Keep axes (pass 2) clear. Without it, two people get two different answers.

| Check | Good | Needs work |
|---|---|---|
| axes (pass 2) is correct | Yes, in each place | Only in some places |
| axes (pass 2) is complete | Yes, in each place | Only in some places |
| axes (pass 2) is consistent | Yes, in each place | Only in some places |
| axes (pass 2) is safe | Yes, in each place | Only in some places |

Example:

```text
Before: the chart has axes (pass 2) that is not clear.
After:  the dashboard has axes (pass 2) that is useful.
```
