# PageSpeed Toolkit

A small suite of self-hosted, open-source tools for tracking web performance
on Google Cloud — built as three separate projects, each usable entirely on
its own, that ended up telling one connected story.

## The three repos

1. **[pagespeed-insights-dashboard](https://github.com/robertsoliva/pagespeed-insights-dashboard)**
   — self-hosted PageSpeed Insights monitoring for your own site. A
   scheduled Cloud Run Job runs real Lighthouse audits (desktop + mobile)
   against a CSV of URLs or a whole domain (sitemap/crawl discovery),
   writes results to BigQuery, and a Streamlit dashboard visualizes trends
   from Core Web Vitals down through accessibility/SEO scores, real-user
   field data, and the long tail of optimization opportunities.

2. **[pagespeed-competitor-analysis](https://github.com/robertsoliva/pagespeed-competitor-analysis)**
   — self-hosted Chrome UX Report competitor benchmarking. Instead of lab
   audits, this tracks real-user field data for a list of competitor
   homepages — the only data source that's fair to compare across sites
   you don't own, since it queries Google's own aggregated Chrome telemetry
   rather than hitting competitors' servers. Optionally tags your own site
   as one of the tracked origins so it's benchmarked on the same terms as
   everyone else in the comparison.

3. **[full-pagespeed-insights](https://github.com/robertsoliva/full-pagespeed-insights)**
   — the two above, unified into one Streamlit app. Three tabs: Setup
   (configure either or both pipelines from one page), Website Evolution
   (your own site's PSI trends), and Competitor Analysis (the CrUX
   comparison). The two GCP pipelines still deploy and run completely
   independently under the hood — this merges the *visualization*, not the
   infrastructure.

## Why three repos instead of one

Each was built as a complete, working tool in its own right before the
next one started — the competitor-benchmarking project reused the first
one's architecture and conventions, and the unified suite vendors both
rather than rewriting either. Keeping them separate means each one still
stands alone (clone just `pagespeed-insights-dashboard` if all you want is
your own site's trends), while `full-pagespeed-insights` is there for
anyone who wants both in one place.

## Common ground

All three share the same shape: a Typer CLI + Streamlit wizard for setup,
a scheduled Cloud Run Job as the fetch pipeline, BigQuery as storage
(partitioned + clustered, upserted rather than naively appended), two
dedicated least-privilege service accounts per deployment, and a Streamlit
dashboard for the read side. No key files — authentication is always via
`gcloud`/Application Default Credentials, and API keys live in Secret
Manager.
