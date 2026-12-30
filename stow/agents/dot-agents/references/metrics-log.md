# Metrics log

Record changes that ship to production with a measurable effect (latency, query count, cost, error rate) in the metrics doc: https://claude.ai/artifact/1zSV8op2zUWQxFfYk1nTta

## Baseline

- Production numbers are the reference. Dev numbers only confirm the direction.
- The production baseline is lost after the deploy. Before the deploy, ask the user for it, or read it from a read-only source they point to.
- You MUST NOT query production on your own initiative to get a baseline.

## Entry

Each entry has:

1. The problem.
2. The change.
3. Production before and after.
4. How to validate it in production.
5. How the dev test was run.

Record only technical facts and numbers.

## Recording

- With the Claude Docs connector: add the entry as a suggestion (`"suggest": true` inside the `update` payload, beside `ops`). You MUST NOT edit the doc directly. Say so in one line of the final report.
- Without the connector: the entry is not recorded. The final report MUST open with this block, before anything else, and carry the full entry so the user can paste it:

  ```markdown
  > [!WARNING]
  > **⚠️ METRICS LOG NOT RECORDED.** The Claude Docs connector is not available here.
  > Add this entry to https://claude.ai/artifact/1zSV8op2zUWQxFfYk1nTta:
  >
  > - **Problem:** …
  > - **Change:** …
  > - **Production before → after:** …
  > - **Validate in production:** …
  > - **Dev test:** …
  ```

- A missing production baseline MUST be stated in the final report, in that block when it is there, so the gap is visible.
