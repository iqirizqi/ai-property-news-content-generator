# Observed testing results

Development observations on 6 December 2026, from user-provided n8n outputs. The JSON files in this directory and `../outputs/sample-output.json` preserve actual outputs. Tests are manual execution observations, not a statistical evaluation.

| Stage | Result | Evidence |
|---|---|---|
| RSS and preprocessing | 69 received, 62 cleaned, 15 selected | Observed node output |
| AI selection | 3 selected; model reported 6 duplicates and 1 irrelevant article | Observed model response; duplicate count not independently verified |
| Weighted score validation | 2 scores corrected: 9.15 to 9.05 and 8.10 to 8.00 | Observed validation output |
| Initial caption validation | 1/3 passed; two failed emoji count | [Raw output](initial-validation.json) |
| First AI revision | 3/3 passed | [Raw output](first-revision-validation.json) |
| Second execution | 3/3 passed | [Raw output](second-execution-output.json) |
| Storage integration | 3 stored, 2 technically passed; `single-image` was not accepted by the initial format list | Observed Data Table response |
| Final manual run | 3/3 technically passed, no warnings; records 7, 8, 9 stored | [Validation output](../outputs/sample-output.json); observed Data Table response |

Final run timestamp: 2026-12-06T08:49:46.805Z. Captions contained 140, 122 and 127 words respectively, each with five emojis and five hashtags. All remain pending editorial review.

The first revision improved technical compliance from 33.3% to 100% in one batch (+66.7 percentage points). Later runs varied. The final run preceded the last cleanup that made both validators identical. The v1.0.1 export was inspected, not rerun here.

## Future tests (not performed)

- Explicitly exercise all format aliases, especially `single-image`, in both validators.
- Test malformed JSON, missing posts, no eligible articles, RSS outage, API quota exhaustion and Data Table failures.
- Test weekly trigger and fresh-workspace import after binding credentials and table.
- Compare claims against full articles and measure actual engagement only after editorial approval and authorized publication.
