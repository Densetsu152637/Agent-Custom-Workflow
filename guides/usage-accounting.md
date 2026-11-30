# Usage accounting

Load for requested metrics, aggregation, or numeric budget enforcement, and for the [root timing and token report](#root-timing-and-token-report) on substantial tasks.

- Use actual exposed telemetry; state scope (prompt, goal, session or leaf), source and checkpoint. Never label goal usage as session usage.
- Include tool/wait time without summing concurrent durations. Aggregate each leaf's record once; do not add cumulative snapshots or recount cached/reasoning tokens.
- Quotas, context capacity, word counts and estimates are not token usage. If telemetry is absent, say so once. Only the root reports overall totals; children give local metrics only when requested.

## Root timing and token report

For substantial tasks or an explicit accounting request, report readily available measured elapsed time/token/subagent usage with scope. Routine responses need no metrics footer. Apply the rules above when collecting/aggregating metrics or enforcing a numeric budget.
