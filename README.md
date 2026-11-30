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

## Run locally

Open `index.html` in a browser. All calculations run on the device.
