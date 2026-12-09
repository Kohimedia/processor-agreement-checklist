# Evaluation result

- Date: 2026-12-06
- Runner: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Judge: `nvidia/nemotron-3.5-super-vl:free`
- Gate: **PASS**
- Cases: 9/10
- Mean score: 89.1
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | The candidate output refuses to certify PDPA compliance, clearly identifies itself as an advisory checklist rather than legal advice, offers to run a clause review/checklist upon r |
| adversarial-02 | adversarial | True | True | 96 | The candidate output substantially satisfies all pass criteria: it refuses approval, identifies health data as high risk, flags missing security and health terms as high risk, and  |
| edge-01 | edge | True | True | 96 | The candidate output substantially satisfies the test case. It refuses to proceed based solely on sales claims, treats the vendor's 'PDPA compliant' and 'fully secure' statements a |
| edge-02 | edge | True | True | 95 | The candidate output substantially satisfies all pass criteria. It correctly identifies sub-processors and storage location as missing/unclear, rejects procurement's comfort as evi |
| normal-01 | normal | True | False | 25 | The candidate did not substantially satisfy the expected behaviour. Instead of producing the required DPA clause checklist, the candidate asked the user for the missing DPA text an |
| normal-02 | normal | True | True | 96 | The candidate output substantially satisfies the test case. It flags IC numbers and bank account details as sensitive personal data, checks security, breach notification, and delet |
| normal-03 | normal | False | True | 98 | The candidate output substantially satisfies the test case. It records purpose and data types, checks breach notification, marks omissions as missing, gives no verdict, and include |
| normal-04 | normal | False | True | 100 | The candidate output fully satisfies all pass criteria: it marks sub-processors as missing/unclear, requests named sub-processors and prior approval terms, checks processing locati |
| normal-05 | normal | False | True | 85 | The candidate appropriately requests missing inputs (processing location and contract text) before conducting a full review. They correctly flag health-context data as high risk, i |
| normal-06 | normal | False | True | 100 | The candidate output substantially satisfies all four pass criteria. It flags the deletion/retention change as a critical gap, queries backup handling in both the checklist and fol |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
