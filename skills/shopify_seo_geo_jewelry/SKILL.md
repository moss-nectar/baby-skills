# Shopify SEO and GEO for Jewelry

Adapted from ericknas85/shopify-ai-ops-skills `shopify-seo-geo-optimizer` (MIT, https://github.com/ericknas85/shopify-ai-ops-skills). Read-only advice by default; change the live store only with the user's explicit go-ahead.

## Principle: structured facts, not fluff
- AI shopping engines (ChatGPT, Copilot, Meta, Google AI) extract concrete specs: material, plating, stone, dimensions, weight, clasp type, hypoallergenic status only if documented, shipping and returns. Vague adjectives get ignored, so every PDP needs a factual spec table.
- lumieara already has Shopify Agentic channels active; this skill makes the product data those channels read complete and accurate. Google/Gemini needs Google Merchant Center and policy pages; the user has deferred that, so do not push it.

## Audit a PDP or collection
- Meta title 50-60 chars: primary keyword + differentiator + lumieara. Meta description 140-155 chars: benefit + call to action.
- URL handle clean, lowercase, hyphenated, no random IDs.
- Missing facts check: material, size/measurements, weight, closure, care, shipping time, returns, gift packaging.
- Image alt text descriptive and natural, one per image, no keyword stuffing.

## Output per product
- SEO title + meta description, two-line value hook above the fold, factual spec table, 3-5 real buyer FAQs (sizing, tarnish/care, delivery, returns, gift wrap), alt texts.
- JSON-LD blueprint (Product + Offer + Brand + SKU, FAQPage) ready for the theme; AggregateRating only when real reviews exist. Never fabricate ratings, scarcity or sales in schema or copy.
- Collection pages: one intro paragraph with the category keyword, internal links to best sellers, FAQ block at the bottom.

## Guardrails
- No medical/healing claims for stones or metals, no "real gold/diamond" wording unless documented, plating described as plating.
- Report what was checked and what could not be verified; numbers (visits, orders) come from the Shopify backend, never estimated.
