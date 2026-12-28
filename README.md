# BidWise

BidWise checks the documents a bidder prepares for FSSAI procurement 7592509. The original tender asks for at least three similar contracts. The corrigendum allows one, two, or three qualifying contracts, with a different value threshold for each route. A bidder with one completed project worth 80% of the estimate can meet the amended experience rule.

The workflow reads the notice, the corrigendum and the bidder's evidence in BharatGen Playground. It checks whether the evidence supports the bid, flags contradictions and sends cases with unreadable or missing evidence to a person. This is a Track 1 submission for Patram Innovision.

## Results

| Run | Expected decisions matched | Cases |
|---|---:|---|
| Development workflow | 3/5 | 01–05 |
| Revised workflow, targeted retests | 2/2 | 03 and 04 |
| Revised workflow, fresh cases | 9/10 | 06–15 |
| Final workflow, targeted retests | 2/2 | 04 and 11 |

A match means the Playground decision agreed with the expected decision set before the run. The [results index](outputs/results.csv) gives the workflow version and the path to each raw export. Each [case folder](cases/) includes the input documents and its latest `result.json`. Earlier exports sit next to it.

On the first run, Patram supplied a date for a blurred receipt and the workflow approved the packet. A separate read of the receipt left the date blank on retest, so the workflow sent the case to review. The first two-project packet also went to review when Patram left the unused third slot blank. An explicit instruction for unused slots cleared that case on retest.

The revised workflow's one fresh-case miss was [Case 11](cases/11). Patram correctly read the same contract ID twice, but the experience check went to review because it couldn't establish that the register was complete. The final workflow added a check for repeated supported contract references. It rejected Case 11 and still passed [Case 04](cases/04), where the two ₹60 lakh projects had distinct references. Those two runs are the live evidence for the final workflow.

## What the workflow checks

| Evidence | Check |
|---|---|
| Tender notice and corrigendum | Match the bid reference and identify the amended experience clause. |
| Work orders and completion records | Count distinct supported projects and check the 3 × 40%, 2 × 60%, and 1 × 80% routes. |
| Financial records | Compare the average across three years with the ₹84 lakh minimum. |
| Inspection certificate and receipt | Check bidder identity, date legibility and the two-day submission window. |
| Licences, certificates and declarations | Check bidder identity and the required supporting evidence, including the issuing jurisdiction of the electrical licence. |

[Case 14](cases/14) is a good example of a rejection. The certificate arrived four days after the meeting and the electrical licence came from Haryana. Both checks failed. [Case 15](cases/15) went to review when the receipt page was missing.

## Run a case

1. Import [BidWise.json](BidWise.json) into BharatGen Playground.
2. Pick a numbered folder under [cases](cases/). Upload the six numbered files in order.
3. Run the workflow and compare the decision with the [expected outcomes](cases/Run-sheet.csv).
4. To reproduce an earlier result, use the workflow listed in the [validation notes](docs/validation.md).

## Data and scope

The issuer documents come from the public [FSSAI notice and corrigendum](https://www.fssai.gov.in/docs/tender/CorrgATC_4352743.pdf) and a GeM corrigendum excerpt used as an unrelated document in Case 12. Bidder records are synthetic. The test estimate and reference date are illustrative.

BidWise applies the checks implemented for this tender. It cannot authenticate certificates or determine complete legal eligibility. The evaluation covers 15 distinct cases, with two live targeted retests on the final workflow. It includes no separate baseline or measured reliability on real bidder submissions.
