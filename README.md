# AI-Powered Weekly Property News to Instagram Generator

An independent prototype for the 99 Group Graduate Program AI Aptitude Challenge (Section 2, Option A). It converts recent Indonesian property news into up to three Instagram content drafts for Rumah123. It does not publish to Instagram and is not an official Rumah123 product.

## Overview

The n8n workflow combines Google News RSS, Gemini and deterministic JavaScript checks. It runs manually for development or on a weekly schedule (Monday, 08:00 Asia/Jakarta). It retrieves headlines and snippets, removes invalid and duplicate records, selects relevant stories, generates captions, performs one AI editorial revision and revalidates the results before storing drafts in an n8n Data Table.

```mermaid
flowchart TD
 M[Manual Trigger] --> R[RSS Read]
 S[Weekly Schedule] --> R
 R --> P[Preprocess News]
 P --> N[AI News Selection]
 N --> V[Validate News Selection]
 V --> I{Eligible news?}
 I -->|Yes| G[AI Content Generation]
 I -->|No| X[End]
 G --> C[Validate Generated Content]
 C --> E[AI Editorial Review and Revision]
 E --> F[Validate Revised Content]
 F --> O[Prepare Final Output]
 O --> D[Store Weekly Content]
 D --> H[Human editorial review outside workflow]
```

## Stack and model

- n8n Cloud (trial used during development), Google News RSS, JavaScript and n8n Data Tables.
- Google Gemini 3 Flash Preview was displayed in the model configuration during development; the exported model nodes use their default configuration. Select this model explicitly after import if available, or document the replacement model. Default model options were retained.
- Gemini was chosen for accessible API testing, Indonesian-language generation and semantic analysis. JavaScript handles deterministic checks rather than trusting model arithmetic or formatting claims. API quotas and model availability may change.

## Setup

1. Obtain access to n8n with Data Tables and the Google Gemini Chat Model node, and a Gemini API credential from Google AI Studio.
2. Import `workflow.json` into a new workflow. The public export is intentionally inactive and has no credentials or private instance identifiers.
3. Attach your Gemini credential to all three Google Gemini Chat Model nodes. Check the model selection in each node.
4. Create an n8n Data Table named `weekly_instagram_content` with the columns below. In `Store Weekly Content`, select your own table to replace the placeholder ID; retain the upsert condition on `content_id` and map the fields to matching columns.
5. Confirm workflow timezone `Asia/Jakarta`, run the manual trigger and inspect the output of `Validate Revised Content` and `Store Weekly Content`. Publish only after checking the configuration and reviewing API quotas.
6. Inspect scheduled executions when the next Monday run occurs. Hosting and API access must remain available.

### Data Table schema

| Column | Type |
|---|---|
| `content_id` | string |
| `execution_date` | string |
| `news_title` | string |
| `source_url` | string |
| `target_audience` | string |
| `instagram_format` | string |
| `complete_instagram_post` | string |
| `visual_concept` | string |
| `word_count` | number |
| `emoji_count` | number |
| `technical_status` | string |
| `factual_status` | string |
| `publication_status` | string |
| `editorial_notes` | string |

## Observed results

| Metric | Observed result |
|---|---:|
| Initial RSS articles | 69 |
| After preprocessing | 62 |
| Sent for AI selection | 15 |
| Reduction in article count | 78.26% |
| Initial AI weighted scores corrected | 2 of 3 |
| Initial caption technical compliance | 1 of 3 |
| First revision technical compliance | 3 of 3 |
| Later storage test technical compliance | 2 of 3 |
| Final observed manual run | 3 of 3 validated and stored |

These are small-batch observations, not benchmark accuracy or measured Instagram engagement. The final observed run preceded the last v1.0.1 configuration cleanup; the sanitized export has not been imported and executed in a separate workspace.

## Repository contents

- [Workflow](workflow.json): sanitized v1.0.1 n8n export, all 16 nodes and connections.
- [Actual prompts](prompts/): system and dynamic user messages for all three AI stages.
- [Generated Instagram drafts](outputs/instagram-posts.md) and [raw output](outputs/sample-output.json).
- [Test results](tests/test-results.md): observed results and untested cases.
- [Architecture](docs/architecture.md) and [development reflection](docs/development-reflection.md).

## Limitations and responsible use

The workflow uses RSS headlines and snippets, not full articles. Source matching validates metadata, not factual truth. AI editorial review can miss unsupported claims. All posts remain pending human review, including technically passing drafts. The system generates text and visual concepts only, not images or videos. Semantic deduplication and relevance scores are model judgments; the 7/10 cutoff and weights are design choices. New executions can select the same news again because storage IDs use execution timestamp and rank. No comprehensive failure recovery or independent fact-checking is implemented. Scheduled execution and fresh-workspace import have not been verified. Free-trial hosting is temporary.
