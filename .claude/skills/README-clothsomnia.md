# Clothsomnia ad & branding skills

Third-party Claude skills, copied 2026-12-02 after a safety read. All are instructions/reference files; no hooks, no install scripts.
Only the `brand` skill ships scripts (local Node, reads/writes project files only, no network). `meta-ads-build` has a local CSV checker (Python, no network).

| Skills | Source | Licence |
|---|---|---|
| ads, ads-* (34: audit, meta, math, creative, report, plan, budget, competitor...) | github.com/AgriciDaniel/claude-ads | MIT |
| notfair-meta-ads, notfair-meta-ads-audit | github.com/nowork-studio/NotFair | MIT |
| competitive-ads-extractor | github.com/ComposioHQ/awesome-claude-skills | Apache-2.0 |
| brand, banner-design | github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT |
| mb-* (21 Meta media-buying skills) | github.com/hayesti54-eng/ai-media-buying-skills | MIT |
| meta-ads-analyzer | github.com/gooseworks-ai/goose-skills | MIT |
| facebook-ads, competitor-ads-analyst, social-media-strategy | github.com/thatrebeccarae/claude-marketing | MIT |
| ad-creative | github.com/coreyhaines31/marketingskills | MIT |
| scroll-stopping-creative, headline-matrix, full-funnel-campaign-orchestrator + 9 siblings | github.com/realkimbarrett/advertising-skills | MIT (frontmatter) |
| brandpack-meta-ads | github.com/arnabbagxd/Brand-building-skills | MIT |
| meta-ads-build | github.com/ashleahwilson/ai-marketing-bench | MIT |

Changes made: renamed colliding skills (notfair-, mb-, brandpack- prefixes); NotFair wrappers repointed to the bundled `notfair-meta-ads/workflows/`; NotFair live MCP not installed; removed facebook-ads `.env.example` / `requirements.txt` (Meta API token setup).

Notes: claude-ads skills mention helper scripts (generate_image.py, fetch_page.py) that were NOT copied, since they call outside APIs. Use the official Meta connector for live account data; never paste ad account tokens into these skills.

Not installed (need a token, a paid connector, or spend money): meta-ads-kit, openclaw meta-ads-connect, goose launch-meta-ad-campaign, hyperfx meta-ads-library (Hyper MCP), LetsTok, Orshot, Postiz. anthropics canvas-design / xlsx / pptx are already in the account.
