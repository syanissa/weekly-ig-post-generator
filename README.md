# Weekly IG Post Generator

An automated Make scenario that turns the latest Indonesian property headlines into a reviewed Instagram carousel draft every week. A person approves the draft before anything is posted.

Built for the 99 Group AI aptitude challenge, Option A (Weekly IG Post Generator).

## What it does

1. Reads recent property headlines from a Google News RSS feed.
2. Uses Gemini to summarize each headline (topic, trust flags, facts stated in the headline).
3. Picks the single best story for a trustworthy property brand.
4. Writes a 5-slide Instagram carousel and a caption in casual, professional Bahasa Indonesia.
5. Checks the draft against its source and returns PASS or FAIL with reasons.
6. Saves the story, the draft and the verdict to a Google Sheet for human review.

It does **not** post to Instagram. That is a deliberate choice: a person approves drafts first, because the verifier is not perfect and automatic posting needs an Instagram business account, Meta permissions and finished images.

## Architecture

```mermaid
flowchart LR
  A["RSS: Google News, query properti"] --> B["Gemini: triage each headline"]
  B --> C["Text aggregator"]
  C --> D["Gemini: selector"]
  D --> E["Gemini: writer"]
  E --> F["Gemini: verifier"]
  F --> G["Google Sheets: draft for human review"]
```


| Step | Tool | Job |
|---|---|---|
| RSS | Make RSS module | Fetch recent headlines (one bundle per item) |
| Summarize | Gemini | Label topic and trust flags, and list who/what/where/when only if stated in the headline |
| Sleep | Make | Stay under the free-tier rate limit |
| Text aggregator | Make | Merge all items into one list so later steps run once |
| Selector | Gemini | Choose the best story by relevance, trust, topic and brand fit |
| Writer | Gemini | Write a 5-slide carousel and a caption from the chosen story only |
| Verifier | Gemini | Fail drafts that add facts, change the subject, or make unsupported investment claims |
| Google Sheets | Make | Store one row per run |

## Prompts

The exact prompts are in the [`prompts/`](prompts/) folder:

- `1_headline_summarizer.md`
- `2_selector.md`
- `3_writer.md`
- `4_verifier.md`

Design choices in the prompts:
- **One job per prompt**, so problems are easy to locate.
- **Anti-guessing:** the model must write "not stated" instead of inventing details.
- **Brand safety:** no rumors, no stock picks, no promises of investment returns, no Rumah123 product promotion.
- **Fixed slide structure** (hook, what happened and where, why it matters, takeaway, comment question) so weekly output stays consistent.

## Model

Gemini 3.5 Flash Lite through Make's Google Gemini AI module. I chose it because the free tier suits a prototype. My first attempt used OpenAI, but the API account had no credits.

## Sample output

See [`samples/sample-outputs.md`](samples/sample-outputs.md) for real runs, including the verifier's verdict.

## Limitations

- Posts are written from headlines only. Google News RSS does not give article summaries, and fetching article pages through Google News links did not work, so details like location or cause are often missing.
- The verifier only checks a draft against the same limited source text, so a PASS means "nothing beyond the source", not "the post is good".
- Story selection sees only headlines.
- No images are generated, only slide text and a short visual direction per slide.

The full story of what went wrong and how I fixed it is in [`docs/build-log.md`](docs/build-log.md).

## What I would change next

- Use a publisher's own RSS feed and add HTTP and text-parser steps so the AI sees real article text.
- Produce 3 ranked drafts per run with a `decision` column for a human to approve or reject.
- Post only from approved rows.
- Generate image prompts for each slide.

## How to run it yourself

1. Create a Google Sheet with these headers in row 1: `date`, `selected_story`, `post_draft`, `verification`.
2. In Make, create a new scenario and import `workflow/make-blueprint.json` (look for an "Import Blueprint" option in the scenario menu).
3. Recreate the connections: a Google Gemini API key and your Google account. No keys are stored in this repository.
4. Point the Google Sheets module at your own spreadsheet.
5. Set the schedule to weekly. [CONFIRM: your schedule is weekly]
6. Run once to test, then switch the schedule on.

## Repository layout

```
.
├── README.md
├── workflow/make-blueprint.json
├── prompts/
├── samples/
└── docs/build-log.md
```

## Authorship

Hybrid: I designed, built and tested the workflow myself, with AI assistance for drafting prompts and documentation. 
