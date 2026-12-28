# BidWise

BidWise helps a bid team review its paperwork before submitting a government tender. The team can see which requirements its documents support, which ones the evidence contradicts, and which ones need a closer look. This Patram Innovision Track 1 submission uses a real FSSAI tender and runs entirely in BharatGen Playground.

## The FSSAI tender

Food Safety and Standards Authority of India bid `GEM/2026/B/7592509` covers annual maintenance of the firefighting system at FDA Bhawan in New Delhi. The original credentials clause asks for at least three similar contracts. The corrigendum corrects that clause and points bidders to three qualifying routes. A bidder can show three similar works at 40% each, two at 60% each, or one at 80% of the estimated cost. The work still has to meet the scope, customer and completion requirements. [FSSAI notice and corrigendum](https://www.fssai.gov.in/docs/tender/CorrgATC_4352743.pdf)

That amendment changes what a bid reviewer should do. A contractor with one eligible project at the 80% threshold could be sent back for two more certificates if someone used the old clause. The same contractor could still have a late inspection receipt or a licence from the wrong jurisdiction. These are separate questions with separate evidence. A useful preflight needs to show which finding belongs to which requirement so the team can act on it before the tender closes.

## How a bid team would use it

Run the check once the bid packet is assembled and while there is still time to replace documents or escalate questions. The person preparing the bid uploads the notice, corrigendum, work and turnover register, inspection packet, technical evidence and declarations. Patram reads the documents. The checks tie evidence to the bid and bidder, then apply the relevant rules. The final decision comes with individual checks that the reviewer can inspect.

| Decision | What the bid team can do with it |
|---|---|
| Passes every check | Continue to the final manual review with the covered evidence already reconciled. |
| Does not pass | Investigate the failed checks. A licence issued outside Delhi and a late receipt require different follow-up. |
| Marked for human review | Open the source document, locate a missing page or request a clearer copy before treating the requirement as satisfied. |

This is particularly useful when several people assemble the same packet. Finance can resolve a turnover discrepancy, the site team can check the inspection acknowledgement, and the bid owner can trace each issue back to its own document. The workflow gives them a shared list of findings without requiring each person to reread the whole packet.

## How the workflow works

The final Playground configuration has six document inputs, 13 extraction blocks and 15 check blocks. Patram reads fields and evidence from the supplied pages. The checks use those readings to evaluate the tender requirements and consolidate the decision.

| Stage | Why it matters |
|---|---|
| Resolve the governing clause | The bid reference and corrigendum determine which experience rule applies. An unrelated amendment sends the packet to review. |
| Reconcile work evidence | A project must be supported by the work and completion evidence. The qualification checks test the three permitted routes, and the final workflow flags repeated supported contract references. |
| Verify finance and inspection | The workflow checks the three-year turnover average against ₹84 lakh and separately compares the inspection meeting and receipt dates against the two-day window. |
| Review technical and submission evidence | The checks tie the documents to the bidder and look for the required registrations, paid challans, electrical licence, certificates and declarations. Multiple issues can surface in one run. |

[Case 14](cases/14) shows why those branches matter. The inspection receipt was four days after the meeting and the electrical licence came from Haryana. BidWise reported both failures in the same decision. In [Case 15](cases/15), the receipt page was absent, so the workflow asked for review. That distinction tells the bid team whether it has evidence of a missed requirement or still needs to obtain the evidence.

## Results

| Workflow run | Decisions matching the expected outcome | Cases |
|---|---:|---|
| Development workflow | 3/5 | 01–05 |
| Revised workflow, targeted retests | 2/2 | 03 and 04 |
| Revised workflow, fresh cases | 9/10 | 06–15 |
| Final workflow, targeted retests | 2/2 | 04 and 11 |

The expected decisions were recorded before the benchmark runs. The [results index](outputs/results.csv) links each run to its raw Playground export, including the unexpected outcomes. The final workflow was live-tested on two targeted cases. The 9/10 fresh-case score belongs to the revised workflow.

Three misses shaped the changes:

- **Blurred receipt.** Patram supplied a date from a severely blurred page and the first workflow passed the packet. A separate read of the receipt left the date blank on retest. The revised workflow asked for review.
- **A valid two-project bid.** Patram read both qualifying projects correctly, but the blank third slot caused a review flag. The revised extraction asks Patram to mark an unused slot explicitly. The two-project packet passed on retest and again with the final workflow.
- **Duplicate contract.** Patram read the same ₹60 lakh contract reference twice. The revised workflow asked for review because it couldn't establish that the register was complete. The final workflow added a direct duplicate-reference check. [Case 11](cases/11) then rejected, with two experience warnings still shown.

## Applying it to another tender

The reusable part is the sequence. First identify the governing documents, then link the bidder's evidence to the right requirements, and finally route each finding to the person who can resolve it. A procurement team could use that sequence for other maintenance tenders with amended experience criteria or mandatory site visits.

For each new tender, start by listing the clauses and amendments that govern the bid. Update the document slots, evidence fields, thresholds and decision rules to match those clauses. Build fresh examples of eligible submissions, actual contradictions and missing evidence, and run those cases before using the workflow on live bidder paperwork. Dates, cutoffs and what qualifies as similar work deserve particular attention because they vary by tender.

## Reproduce a run

1. Import [BidWise.json](BidWise.json) into BharatGen Playground for the final workflow.
2. Pick a numbered [case folder](cases/) and upload the six files in slot order.
3. Run the workflow and compare the decision with the [expected outcomes](cases/Run-sheet.csv). Open the case's `result.json` for the latest recorded run.
4. For an earlier result, use the workflow mapped to that run in the [validation notes](docs/validation.md).

The issuer material comes from the public FSSAI notice and corrigendum. Case 12 uses a public GeM corrigendum excerpt as a wrong-document test. Bidder records are synthetic, and the test estimate and cutoff are illustrative. The workflow cannot authenticate documents or determine complete legal eligibility. The evaluation covers one procurement and has no separate comparative baseline. Reliability on real bidder submissions remains unmeasured.
