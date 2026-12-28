# Unit Economics and Pricing

Adapted from chien273145/ecommerce-unit-economics-ai-cfo-skill (MIT, https://github.com/chien273145/ecommerce-unit-economics-ai-cfo-skill), with bundle/compare-at honesty checks inspired by Jakeschincariol/ecom-skill `ecom-price` (MIT). No scripts are run from the source; arithmetic is shown step by step and can be checked in Python locally.

## Formulas (show every step)
- Net revenue = price x (1 - discount) x (1 - return rate)
- Payment fee = price x (1 - discount) x fee% + fixed fee (state the actual gateway rate; do not assume 2.9% + $0.30 if the store uses another)
- Variable cost = landed COGS + outbound shipping + packaging + payment fee + return rate x return handling cost
- Contribution margin $ = net revenue - variable cost; margin % = margin $ / net revenue
- Break-even ROAS = 1 / margin %; max profitable CPA = margin $ - target profit per order
- If margin % <= 0, say plainly the unit loses money before ads; do not recommend paid ads to fix it. The user has limited funds and no Meta Ads for now, so default advice is price/cost/bundle fixes, not ad spend.

## Mercado Libre test-product口径 (do not change)
- The sale price is not set by the seller in semi-managed; record per-unit take-home gross profit and per-unit purchase cost. Net = gross profit - cost - ad spend. Never add a sale-price field back.
- Restock math uses the settled defaults unless the user changes them: 7-day inbound, 14-day cover, 20% safety stock.

## Honesty checks
- A "compare at / was" price must be a price actually charged before; refuse to invent one.
- Bundle math (buy 2 get 1, tiers) must still clear the margin floor after fees and shipping per order, not per unit.
- Free-shipping thresholds are set from margin $, not copied from competitors.

## Assumptions discipline
- If COGS, shipping or return rate is missing, do not silently invent it. Label the assumption, give the result as a range, and ask for the real number to recalculate.
- Output: margin waterfall table, top profit leaks ranked by cash impact, and a kill / hold / scale call per SKU with the numbers behind it.
