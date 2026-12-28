# BidWise

BidWise preflights bidder evidence for FSSAI procurement 7592509 in BharatGen Playground. It reconciles the notice and corrigendum with work experience, turnover, inspection records, licences and declarations. Patram extracts evidence from the documents. Rules return approval, rejection or human review within the scope of the tender checks.

## Reproduce the runs

Each numbered folder under `cases/` contains six numbered inputs and a `result.json` with the latest Playground result for that case. Import the workflow, then upload the six inputs in order. `../cases/Run-sheet.csv` records the expected outcomes and `results.csv` links each observed outcome to its original export.

| Workflow file | Scored coverage |
|---|---|
| BidWise.json | Final targeted retests on 04 and 11 |
| workflows/BidWise-v1.6.json | Cases 06–15 and targeted retests on 03 and 04 |
| workflows/BidWise-v1.5.json | Development cases 01–05 |

The final import file has a simplified display name. The raw exports retain the original Playground metadata. The 15 cases use public issuer excerpts and synthetic bidder documents across three register layouts. See `../cases/Start.txt` for sources and scope.

## Results and limitations

- The initial workflow matched 3/5 expected outcomes. It approved a blurred receipt and sent a qualifying two-project bidder to human review.
- The revised receipt and work-slot checks matched both targeted retests. v1.6 also matched 9/10 fresh cases. It sent a register with a repeated contract to review when the expected outcome was rejection.
- The final workflow added an explicit duplicate-reference check. Case 11 rejected with that failure and two remaining experience warnings. Case 04 passed all 41 checks with two distinct contracts. The final workflow was live-tested on those two cases. A full final-version score remains unmeasured.
- Independent receipt reads can make correlated errors. Further validation needs unseen tenders and safe, representative bidder documents. The evaluation used no separate baseline.
Earlier runs sit beside the latest result as `result-earlier-*.json` or `result-unexpected-*.json`.
