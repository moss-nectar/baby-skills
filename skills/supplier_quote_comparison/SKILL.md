# Supplier Quote Comparison

Adapted from Jakeschincariol/ecom-skill `ecom-source` (MIT, https://github.com/Jakeschincariol/ecom-skill). Scripts from the source are not used; quotes are recorded in the conversation or a simple table the user can see. This complements cross_border_product_evaluation (whether to test) by handling which supplier to buy from.

## Record each quote completely
- Supplier, link, unit cost, shipping per unit, MOQ, lead days, rating/orders if shown, pack contents exactly as quoted, packed size and weight.
- A quote without packed weight cannot be landed-costed; ask for it before ranking.

## Compare on landed cost, not unit price
- Landed cost = unit cost + inbound shipping + labeling/packaging + expected defect allowance.
- Margin at the real selling terms: for Mercado Libre semi-managed use per-unit take-home gross profit minus landed cost; for lumieara use price minus fees, shipping and landed cost.
- Rank by margin and risk together: cheapest unit price with slow lead time or high MOQ can lose to a slightly pricier, faster, lower-MOQ quote for a 5-unit test.

## Risk flags before any order
- Trademark, licensed characters, copied designs, brand names in the listing title: flag and do not list under the user's brand.
- Safety marks by category and destination (electrical, children, food contact, batteries): name the mark needed and whether the supplier documents it; undocumented means treat as absent.
- Voltage/plug, language of instructions, and return-risk wording checked per destination country, as in cross_border_product_evaluation.

## Sample orders
- Propose the sample (supplier, quantity, total including shipping) and wait for the user's explicit yes and budget. Never pay, order, or sign up for anything on the user's behalf; the user places the order and enters payment details themselves.
- After the sample arrives, compare against the quote (contents, weight, finish) before any restock recommendation.
