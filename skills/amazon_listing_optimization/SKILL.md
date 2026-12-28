# Amazon Listing Optimization

Adapted from nexscope-ai/Amazon-Skills `amazon-listing-optimization` and `amazon-a-plus-content` (MIT, https://github.com/nexscope-ai/Amazon-Skills). Scripts, install commands and any API-key steps from the source are removed; work from text the user provides, screenshots, or pages the user opens.

## Two modes
- Create: build a listing from keywords + product facts + competitor ASINs the user supplies.
- Optimize: audit an existing listing, find keyword gaps, score it, rewrite only what is weak.

## Audit before rewriting
- Score title, bullets, description/A+, images, pricing, reviews and keyword coverage separately; lead with the weakest dimension and the fix order.
- Map each target keyword to where it appears: title / bullets / A+ / backend / missing. A keyword repeated everywhere is stuffing, not coverage.
- Check the listing answers buyer questions directly (size, count, material, use case, care, compatibility) in plain words, so both shoppers and Amazon's AI assistant can extract facts. Add a short Q&A block for the questions reviews keep asking.
- Never invent specs, certifications, sales, ratings or comparisons. Mark missing facts as "待确认" and ask for the supplier spec instead of filling the gap.

## Rewrite rules (cundao plastic cups, US marketplace)
- Title: core keyword + count/size + material + main use, readable by a human first. No keyword piles, no ALL CAPS hype, no competitor brand names.
- Bullets: one benefit per bullet, backed by a fact (capacity in oz, pack count, BPA-free only if documented, leak/heat limits only if tested). Seasonal angles (Christmas, New Year party) go in bullets/A+, not by rewriting the whole title each season.
- Backend search terms: synonyms and misspellings buyers actually type, no repeats of title words, no brand names, no ASINs.
- A+ modules: story first (use scene), then spec table, then comparison against the seller's own variants only. Image briefs follow the product-image rules: real product unchanged, JPG, white background with soft shadow for main image.
- Keep claims evidence-aware: "disposable", "recyclable", "compostable", "food-safe" each need a document behind them; flag the claim if the document is missing.

## Deliver
- Give the coverage map, the rewritten copy ready to paste, and a short list of what still needs the user's confirmation (facts, price, images). Do not publish or edit the live listing without the user's explicit go-ahead.
