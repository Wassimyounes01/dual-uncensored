# Dual Uncensored

**Project status · Concept only**

This **concept page** explains how a team could divide independent requests between two approved model services. No software or model files have been published here.

## What does a 70/30 split mean in practice?

Plan ten requests with a target split of 70% for service A and 30% for service B. If the first six went to A, then three to B and one to A would finish at seven and three. This is a paper exercise you can check by counting.

- **Plan a trial** — Send a small set of comparable, nonprivate tasks through two approved options and record the results. Compare quality before shifting more work.
- **Review usage** — Compare request counts with actual token totals. One long request can use more than several short ones, so the share of calls alone cannot tell you the cost.

> [!TIP]
> Sketch a ten-row table with one service per row. For working code, search GitHub for **LLM Split** (`llm-split`) and look for its 200-request example.

The proposed workflow is illustrative. This page does not run models, route traffic or manage subscriptions.
