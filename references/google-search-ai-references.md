# Google Search generative AI reference notes

Primary Google documentation reviewed December 23, 2026. References are URLs for manual reading; no skill retrieves them automatically. Provider features can evolve, so compare new assumptions to current documentation.

| Question | Official documentation |
|---|---|
| guide | [Google Search Central: optimizing for generative AI Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) |
| attribution | [Google Search Central: attribution and factuality](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) |
| helpful | [Google Search Central: people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) |
| control | [Search Console Help: Search generative AI control](https://support.google.com/webmasters/answer/16908024) |
| control-map | [Google Search Central: generative AI controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) |
| robots | [Google Search Central: robots meta and snippet controls](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) |
| report | [Search Console Help: generative AI performance report](https://support.google.com/webmasters/answer/16984139) |
| insights | [Search Console Help: Insights report](https://support.google.com/webmasters/answer/16308503) |
| traffic | [Google Search Central: identify Google Search traffic](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic) |
| essentials | [Google Search Essentials](https://developers.google.com/search/docs/essentials) |
| spam | [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies) |
| structured | [Google Search structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) |
| canonical | [Google Search Central: canonical URL methods](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) |
| inspect | [Search Console URL Inspection Help](https://support.google.com/webmasters/answer/9012289) |

## Practical guardrails

- Search generative AI supporting-link eligibility depends on ordinary Search prerequisites and applicable inclusion choices; eligibility does not imply selection.
- Generated answers, links and ordinary Search results are different observables. Preserve a timestamped capture and separate supported, contradicted and uncertain claims.
- Use the current generative AI performance report where available, and Insights query groups only where actually shown. Keep provider metric definitions, filters, buckets, reporting dates, and canonical/page versus property aggregation explicit. Avoid adding overlapping datasets.
- An absent report or missing group is not necessarily zero activity. Do not extrapolate a single observation, a UK-specific analytics cohort or a grouped report to all users or one specific AI interface.
- Distinguish inclusion, indexing, preview limits and training or non-Search uses; don't infer authorization to change them.
- Prefer useful original evidence and careful editorial work to speculative universal AEO markup or guaranteed-placement tactics. Review official policies before making claims about features.

## Evidence record contract

For every finding record its source label and date; exact property and canonical or observed query; surface; filters/window; evidence artifact; metric and denominator where relevant; what is observed versus inferred; uncertainty; owner approval; and next validation. Use fictional or redacted examples for sharing.
