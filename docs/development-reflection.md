# Development reflection

This prototype was built iteratively in n8n with AI-assisted prompt and JavaScript development. The following observations describe the actual development process; the applicant should verify and personalize any first-person account before submission.

- A keyword search returned a football story containing the word “properti” and multiple headlines about the same Saudi property announcement. Exact matching alone could not handle these cases, so semantic news selection was added.
- Gemini returned JSON as text and made two weighted-score calculation errors. JavaScript parsing, source matching and deterministic score calculation addressed these issues.
- The first generation produced two captions with only three emojis. Programmatic checks and a single editorial revision improved the observed pass rate from 1/3 to 3/3 in that batch.
- A later storage run returned `single-image`, which the strict format list rejected. The prompts were updated to specify canonical labels and format normalization was added. The last export audit revealed the revised-content validator still used the old list; both validators were then synchronized in v1.0.1. The alias itself has not been retested in the final exported workflow.
- The AI sometimes overstated demand for affordable housing, popularity of co-living or the likelihood of a new mortgage product. Headline-only evidence and AI self-review cannot establish those claims. Human verification remains mandatory.

## What I would improve next

Retrieve full articles from permitted sources and capture explicit supporting evidence; add independent claim verification and an approval interface; use persistent story identifiers for cross-week deduplication; implement retry and error notifications for transient failures; and test the schedule and fresh-workspace deployment. Evaluate a larger set of articles before claiming general reliability.
