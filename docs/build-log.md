# Build log: Weekly IG Post Generator (Make + Gemini)
## Summary

I built a Make scenario that reads Indonesian property headlines from a Google News RSS feed, then uses Gemini to sumarize the headlines, pick one story, write a 5-slide Instagram carousel plus caption, and check the draft against its source. The result is saved to a Google Sheet for a human to review. It does not post to Instagram automatically.

Built with model: Gemini 3.5 Flash Lite

## Final workflow

RSS -> Gemini (summarize each headline) -> Text aggregator -> Gemini (selector) -> Gemini (writer) -> Gemini (verifier) -> Google Sheets


## Problems and fixes
1. OpenAI API-key
What I saw: "You have no credits remaining" in the Make log.
Cause: Firstly I use this OpenAI API-key but it turns out I don't have the credit.
Fix: switched to Gemini, which had a free tier.
Lesson: check accessible API especially check the billing before building around a provider.
2. Gemini 3.8 Model returned a 503 "high demand" error
What I saw: "This model is currently experiencing high demand."
Cause: temporary overload on the provider's side.
Fix: retried dome other model like 3.6 and 3.6 Flash but it has some limit so I switched to a different model, final model that I use: 3.5 Flash Lite.
3. Google Sheets showed nothing after a "successful" run
What I saw: Make reported success, but the sheet had no data. The module's "Values in columns" was empty.
Cause: Make was not reading the column headers, so there were no fields to map.
Fix: deleted the module, added it again with "Enter manually" for the spreadsheet, and mapped columns A to D directly.
Lesson: a run marked "successful" can still write empty rows, so check the actual output.
4. The RSS description contained only the headline
What I saw: the Google News "description" was the headline repeated inside HTML, plus the publisher name.
Cause: Google News RSS does not provide article summaries.
Fix: none fully. The writer works from the headline alone, and the prompts tell it never to add details the source does not state.
Lesson: the quality of a generated post is limited by the quality of its source text.
5. The aggregator removed access to the RSS fields
What I saw: modules after the Text aggregator could not use the RSS fields (title, URL).
Cause: an aggregator merges many bundles into one, so per-item fields are no longer available.
Fix: changed the workflow. Add one Gemini AI to summarize the headline to be passed to aggregrator
Lesson: decide what data later steps need before placing an aggregator.
6. The verifier passed a draft that changed the subject
What I saw: the carousel hook said "Beli rumah bonus jadi Wali Kota?" for a story about a whole city being sold, and the verifier still returned PASS.
Cause: the verifier only checked facts against a headline, and its prompt did not ask it to check for a change of subject.
Fix: rewrote the verifier prompt to also fail drafts that change the subject, state places or dates the source does not give, or make unsupported investment claims.
Lesson: PASS only means "nothing beyond the source", not "the post is good".
7. Fetching the article text failed
What I saw: an HTTP request to a Google News link returned status 200, but the response came from Google (Google server headers and an English-language page), not from the news site.
Cause: Google News links are encoded redirect links that open the article through a script in the browser.
Fix: dropped the HTTP and parser steps and kept a headline-only workflow.
Lesson: this could work with a publisher's own RSS feed, where links point straight to the article.

## Design decisions and trade-offs
- No automatic posting. A person approves drafts first. Auto-posting needs an Instagram business account, Meta permissions and finished images, and the verifier is not perfect.
- General audience. I did not target specific buyers since this is a news content that everyone can read and because property news interests buyers, upgraders, investors and renters alike.
- News as information, not marketing. The post reads as a news item and does not push Rumah123's products.
- Separate prompts. Each Gemini step has one job (summarize headline, select, write, verify), which makes problems easier to find.

## Limitations
- Posts are written from headlines only, so details like location or cause are often missing.
- The verifier can only check a draft against the same limited source text.
- Story selection sees only headlines.
- No images are generated, only slide text and a short visual direction.

## What I would change next
- Use a publisher's own RSS feed, add the HTTP and text-parser steps back, and give the AI real article text for a true 5W1H summary.
- Generate 3 ranked drafts per run, with a decision column in the sheet for a human to mark approved or rejected.
- Trigger posting only from approved rows.
- Generate image prompts for each slide.