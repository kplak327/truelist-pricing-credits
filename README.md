# Truelist pay as you go pricing: what 1,000 credits cost, how catch-all addresses are billed, and when Unlimited beats per-email credits (full plan table)

Truelist's pay-as-you-go credits run from **$1.40 per 1,000 addresses down to $0.70 per 1,000**, and a 10,000-credit pack costs **$14**. No subscription is attached, and the credits never expire, so one purchase can cover several list cleans spread over a year. What actually sets your bill is the metering: a standard check costs one credit when it returns a definitive verdict, and resolving a catch-all address costs three.

> **Short answer for most readers:** buy credits, not a subscription. If your list is under 25,000 rows and you clean it once or twice, the smallest pack that covers it is the cheapest route, and 10,000 addresses cost $14. Unlimited starts at $799/month on a 12-month term paid upfront, which is a different size of buyer.

👉 [See the current credit packs and Unlimited prices](https://truelist.io/pricing?via=li-wen)

## Every Truelist plan at a glance

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| Free | 100 validations, standard + enhanced catch-all resolution, syntax/DNS/SMTP checks, 1 seat | $0 | Forever, no card | [ Open a free account](https://truelist.io/pricing?via=li-wen) |
| Pay as you go | Credits: 1 per definitive standard result, 3 per resolved catch-all; bulk lists and API | $1.40 → $0.70 per 1,000 | One-off purchase, credits never expire | [ Buy credits](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 3-month term | Unlimited standard validations, 10,000 enhanced catch-alls/month, monitoring (25 domains + 50 IPs), API, unlimited seats | $999/mo | $2,997 upfront | [ Start a 3-month plan](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 6-month term | Same as above | $899/mo | $5,394 upfront | [ Start a 6-month plan](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 12-month term | Same as above | $799/mo | $9,588 upfront | [ Start a 12-month plan](https://truelist.io/pricing?via=li-wen) |
| Enterprise | Unlimited plus SLA with uptime guarantee, SOC 2 Type II report, SAML/SSO, dedicated support, white labeling, custom throughput | from $2,000/mo | Contract | [ Ask for an Enterprise quote](https://truelist.io/pricing?via=li-wen) |

Prices are read from Truelist's pricing page and cross-checked against a listing last verified on 4 December 2026. The Unlimited monthly rates appear on the page only through the plan selector, not in the FAQ text, which is why they are worth re-checking at checkout.

## How pay-as-you-go credits are actually charged

One standard validation costs one credit, and one resolved catch-all costs three.

The standard rate applies to an email "with a definitive verdict", in Truelist's own wording. Enhanced catch-all resolution runs automatically only when a standard check returns "unknown", and it is billed at 3 credits per address it resolves. You are not charged the enhanced rate on addresses that validate cleanly on the first pass, so a list of ordinary mailboxes costs the headline price.

Two gaps are worth knowing before you commit to a big pack. Truelist's pricing page does not state what an address costs when the standard check returns "unknown" and the enhanced check also fails to resolve it, and it does not explain how the 10,000 enhanced resolutions included in Unlimited are handled past that ceiling. If your list is heavily catch-all, put those questions to support before buying six figures of credits.

Credits work for bulk uploads and for API calls, the balance is shared, and they do not expire. The company repeated the no-expiry point in a November 2026 announcement, along with per-1,000 rates running from $1.40 down to $0.70.

## The pack prices, and where the discount actually steps

The volume discount is not linear. It jumps at three thresholds, and each rate applies to the whole pack you buy in that transaction.

| Credits | Total price | Per 1,000 | Per email |
| --- | --- | --- | --- |
| 1,000 | $1.40 | $1.40 | $0.0014 |
| 5,000 | $7 | $1.40 | $0.0014 |
| 10,000 | $14 | $1.40 | $0.0014 |
| 25,000 | $27.50 | $1.10 | $0.0011 |
| 50,000 | $55 | $1.10 | $0.0011 |
| 100,000 | $90 | $0.90 | $0.0009 |
| 250,000 | $225 | $0.90 | $0.0009 |
| 500,000 | $350 | $0.70 | $0.0007 |
| 1,000,000 | $700 | $0.70 | $0.0007 |

Anything above 1,000,000 credits goes through sales.

The first drop lands at 25,000 credits, not at 10,000. Buying 10,000 costs the same per address as buying 1,000. That produces a quirk worth exploiting: two separate 10,000 purchases cost $28 for 20,000 credits, while a single 25,000 pack costs $27.50 for 25,000. Because credits never expire, buying up to the next threshold is cheaper than buying twice, and the surplus is not wasted if you clean lists more than once a year.

At 10,000 credits you are paying about 0.14 cents per address.

## Budget three credits for every catch-all on a B2B list

This is the number that turns a $14 clean into a $27.50 clean.

Suppose a 10,000-row B2B list has 30% of its addresses on catch-all domains, and Truelist resolves all of them. The job consumes 7,000 standard credits plus 3,000 × 3 = 9,000 enhanced credits, so 16,000 credits in total. The 10,000 pack no longer covers it and the 25,000 pack does.

You can measure your own multiplier before spending anything. The Free plan includes enhanced catch-all resolution, so run 100 addresses sampled from the domains you actually mail, count how many come back resolved through the enhanced path, and multiply. A list of corporate domains from lead databases will skew catch-all far more than a list of signups from your own website.

## When Unlimited is the better buy

Unlimited removes the per-email charge on standard validations and caps the rest: 10,000 enhanced catch-all resolutions per month, deliverability monitoring for 25 domains and 50 sending IPs, API access, integrations and unlimited team members.

Run the equivalent-credit arithmetic before signing. At $799/month on the 12-month term, you are paying $9,588 a year. That same money buys roughly **1.14 million credits** at the $0.70 tier, or roughly **570,000** if you are still buying at $1.40 per 1,000. A team validating 100,000 addresses a month spends $90 on credits and would be overpaying by a wide margin on Unlimited.

The plan starts to hold up above roughly a million standard validations a month, or around half that if you would otherwise buy in small packs at the top rate. Bundled monitoring is worth $49/month on its own, and unlimited seats matter to agencies billing clients for access. Below those volumes, credits win on price and leave you with a balance you can spend whenever.

"Unlimited" covers standard validation only. Enhanced catch-all resolution is capped at 10,000 a month on every Unlimited term, so a catch-all-heavy operation still runs into a ceiling.

## The add-ons that show up on the invoice

- **Deliverability monitoring, $49/month standalone.** DMARC, SPF and DKIM checks on up to 5 domains, blacklist status for up to 10 sending IPs, email alerts when a record breaks or the health score drops. Unlimited plans include a larger allowance of 25 domains and 50 IPs.
- **Outbound sending infrastructure, from $149/month.** Foundation at $149, Dedicated at $299, Agency at $999, with domains registered in your name, warmed mailboxes and sending caps.
- **Email finder, 25 credits per search.** It runs on the same balance, and a search that finds nothing still costs 25 credits. Catch-all domains and domains with no mail server are free to search, and CSV uploads can be given a per-run credit cap.
- **Phone validation.** Listed as coming soon, using the same credit balance. A free single-number validator is live now.

The email finder's no-match charge is the easiest cost to miss. A hundred searches with a 40% hit rate burns 2,500 credits whether or not you get usable addresses.

## Free plan, trial and payment

The Free plan gives 100 validations with no card, and it includes enhanced catch-all resolution, which makes it a genuine test rather than a demo. There is no free trial on the paid plans, and the free allowance is the only way to evaluate results before paying.

Payment is by major credit card through Stripe. Refund terms are not published in a form that could be verified while researching this, so read the checkout terms before you buy a large pack or commit to a 12-month Unlimited term.

## One third-party comparison worth knowing

SimpleVerifier, which sells a competing verifier and publishes its own arithmetic, puts the break-even between Truelist credits and its $39/month flat plan at roughly 35,000 addresses. Below that, one-off cleans are cheaper on Truelist; from 50,000 addresses upward, the flat plan is cheaper on price. Treat the conclusion as a competitor's view of its own product, and the price inputs as accurate readings of Truelist's page.

## FAQ

**Do credits expire?** No. Truelist states that credits never expire, for both bulk lists and API use.

**Is there a free trial?** No trial was found on the site. The Free plan offers 100 validations with no credit card.

**What does 10,000 validations cost?** $14, or $1.40 per 1,000.

**How are catch-all addresses charged?** Three credits per resolved address, charged only when the standard check returns "unknown" and the enhanced check resolves it.

**Can I buy a very small amount?** Yes. The smallest pack is 1,000 credits for $1.40, and the balance carries over indefinitely.

**What is in Enterprise?** Everything in Unlimited plus an uptime SLA, a SOC 2 Type II report, SAML/SSO, dedicated support, white labeling and custom throughput, from $2,000/month.

**Which payment methods work?** Major credit cards, processed by Stripe.

## Which one to buy

- **One clean under 10,000 addresses:** the 10,000 pack at $14. Skip the 1,000 pack unless you are still testing.
- **Between 10,000 and 25,000, or repeat cleans:** the 25,000 pack at $27.50, since it costs less than two 10,000 packs and the balance does not expire.
- **Catch-all-heavy B2B data:** run the 100 free validations first, then budget three credits for every address that goes to enhanced resolution.
- **Sustained volume above a million standard validations a month:** Unlimited at $799/month on the 12-month term, provided you can pay $9,588 upfront.
- **Anyone in between:** stay on credits. You keep the balance, avoid a term commitment, and can move to Unlimited later.

Two things to confirm on the checkout page before paying: the current per-pack rate, since the discount steps are applied by the quantity selector, and the refund terms for the term you are choosing.

👉 [Check today's credit pack prices and Unlimited rates](https://truelist.io/pricing?via=li-wen)
