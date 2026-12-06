# Architecture

See the Mermaid diagram in the [README](../README.md). The workflow contains 16 nodes, including three Gemini model subnodes and two triggers.

| Node | Responsibility |
|---|---|
| Manual Trigger | Development execution |
| Weekly Schedule | Monday at 08:00, Asia/Jakarta |
| RSS Read | Fetch Google News RSS for Indonesian property news |
| Preprocess News | Clean text, filter seven-day window, exact-match deduplication, newest 15 |
| AI News Selection | Semantic filtering, deduplication and candidate scoring |
| Validate News Selection | Parse JSON, match source URLs, recalculate scores, threshold 7, maximum 3 |
| Check Eligible News | Continue only when validated articles exist |
| AI Content Generation | Generate one draft per selected article |
| Validate Generated Content | Check required fields, source metadata, word and emoji counts, hashtags, hook and format |
| AI Editorial Review & Revision | Review all drafts once using validation feedback and RSS evidence |
| Validate Revised Content | Repeat technical checks using the same JavaScript |
| Prepare Final Output | Flatten posts into individual records |
| Store Weekly Content | Upsert rows keyed by timestamp and article rank |
| Three Gemini model nodes | Supply the LLM for each chain |

Scoring weights: audience relevance 30%, educational value 25%, engagement potential 20%, timeliness 15%, source information quality 10%. The model selects candidates before JavaScript recalculates the scores; this is not an exhaustive deterministic ranking of all 15 articles.

Technical failures can be stored as `requires_revision`; passing drafts are stored as `pending_review`. Human review is a downstream editorial requirement, not an implemented approval interface. The false branch stops without generating content.
