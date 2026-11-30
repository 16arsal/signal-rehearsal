# Signal Rehearsal

An analytics case study about one decision: when should a dashboard metric interrupt someone?

An operations lead wants to hear when orders are piling up. “Alert me above 20” sounds precise until a single late shipment, a delayed data feed, and a sustained backlog all show up in the same week. The broader analytics project lets an analyst define a metric rule, replay it across past checks, and inspect the evidence behind an alert before activating it.

[Try the interactive replay](https://16arsal.github.io/signal-rehearsal/)

## One week on the dispatch desk

The demo uses a fictional dispatch queue. Each reading counts orders waiting more than a day. Start with the default rule, which opens an alert after two consecutive readings above 20. Tuesday's spike clears by Wednesday. Thursday and Friday both breach the limit, so Friday opens the alert. Saturday's feed is missing. Sunday is the first reading that confirms recovery.

Change the opening delay to one check. Tuesday now creates a separate interruption. The rule catches trouble earlier, at the cost of waking someone for a problem that cleared on its own.

## Product decisions

- Show every scheduled check. A missing reading is visible and breaks a streak. An open alert stays open until the data supports closing it.
- Count alert openings. Three bad readings during one incident should give the operator one ongoing problem to investigate.
- Let the author vary the rule against the same history. Holding the data fixed makes the consequence of a threshold change easy to see.

This standalone example uses seven synthetic observations. The original exploration also covered grouped rules, source readiness and historical replay. The example illustrates alert behavior. Measuring alert fatigue would require observing operators using the rules over time.

## What a usability test changed

A usability test on the broader analytics product surfaced a small detail with a big consequence. When someone set up a money column, the empty currency field showed a gray `USD`. It looked as though dollars had already been selected. The form still needed a currency, and its column count could change while that detail was missing.

I kept the currency an explicit choice. A column called *invoice total*, for example, could hold dollars or euros. I replaced the placeholder with an instruction beside the field, kept the selected column in the count, and made the form name the column that needed attention. Someone setting up a table could now see what was missing and where to fix it.

The change was merged. Six focused tests passed when I rechecked the mapping behavior, including that a blank currency stays unresolved and that an incomplete column leaves the completed columns intact. Whether people finished setup faster is still an open question.

## When a chart put the months out of order

In the wider analytics project, a user could sort a breakdown by value and accidentally scramble the months on a chart. Imagine January had 18 orders, February 42 and March 27. Ranking the rows by orders gives February, March, January. Draw a line through those rows and it looks like demand fell throughout the quarter.

I first tried changing the query sort. That left old dashboard cards with the original problem and took away a useful table behavior. The fix belonged in the chart renderer. It orders points on a time axis chronologically, keeps the chosen ranking for the categories in a breakdown, and lets a table display the rows in the order the user requested. Saved charts can use the corrected behavior with their existing queries.

The example numbers above are illustrative. The alert replay demonstrates a separate part of the same analytics work.

## Run locally

Open `index.html` in a browser. All calculations run on the device.
