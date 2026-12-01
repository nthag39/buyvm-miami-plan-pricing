# BuyVM Miami: What Each Plan Costs, Which Tier You Actually Need, and How to Catch a Restock

BuyVM's Miami location lists six KVM plans, priced from **$5.00/mo for 1GB of RAM to $145.00/mo for 32GB**, all billed monthly. As of 14 November 2026, the only tier showing in stock is the 32GB at $145.00; the 1GB, 2GB, 4GB, 8GB and 12GB plans are all marked sold out.

What follows is the full price and spec table, which tier fits which job, the restock pattern for the 4GB that everyone watches, and what the $145 plan does and doesn't buy you. Prices and stock come from third-party monitoring of the BuyVM cart, so treat checkout as the final word.

## Which Miami plan should you go for?

For a personal site, a proxy, a WireGuard endpoint or a small bot, aim for the **1GB at $5.00/mo**. Step up to the **2GB at $10.00/mo** if a database or a couple of containers will sit alongside it. Both are also the hardest to buy, because they disappear within hours of a restock. If you need a server today, the 32GB is the only tier that was available on 14 November.

> Most readers want the 1GB or 2GB. Need more than one core? Start at the 8GB at $38.00 and work up.
>
> 👉 [See the current Miami lineup and stock status](https://my.frantech.ca/aff.php?aff=7343)

## All six Miami plans, with prices and stock

| Plan | Cores / RAM | NVMe | Price (monthly) | Stock, 14 Nov 2026 | Order |
| --- | --- | --- | --- | --- | --- |
| MIA RYZEN KVM 1GB | 1 core / 1GB | 20GB | $5.00/mo | Sold out | [Check 1GB stock](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 2GB | 1 core / 2GB | 40GB | $10.00/mo | Sold out | [Check 2GB stock](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 4GB | 1 core / 4GB | 80GB | $20.00/mo | Sold out | [Check 4GB stock](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 8GB | 2 cores / 8GB | 160GB | $38.00/mo | Sold out | [Check 8GB stock](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 12GB | 3 cores / 12GB | 240GB | $56.00/mo | Sold out | [Check 12GB stock](https://my.frantech.ca/aff.php?aff=7343) |
| MIA RYZEN KVM 32GB | 8 cores / 32GB | 640GB | $145.00/mo | In stock | [Order the 32GB](https://my.frantech.ca/aff.php?aff=7343) |

Every plan is billed monthly and each listing checked includes an IPv4 address. The 4GB and 32GB statuses were read on 14 November 2026 at 08:12; the 2GB and 8GB checks date from 15 September and the 12GB from 14 September, so those three statuses are older and worth re-checking before you assume anything.

## The tiers scale in a straight line, so pick by RAM

Every plan carries exactly **20GB of NVMe per 1GB of RAM**: 1GB gets 20GB, 4GB gets 80GB, 32GB gets 640GB. Cores follow a similar pattern, with one core covering everything from 1GB to 4GB, two cores at 8GB, three at 12GB, and eight at 32GB. There is no tier where the disk or the core count falls behind the price you pay.

That leaves one real decision: how much memory you need. The only jump point is 8GB, where the allocation goes from one core to two. If 4GB is genuinely enough for your workload, the 4GB at $20.00 is the buy, and the 8GB adds $18.00/mo for memory and a second core you may not use.

The per-gigabyte math is flat enough to ignore:

- 1GB, 2GB and 4GB: $5.00 per GB
- 8GB: $4.75 per GB
- 12GB: $4.67 per GB
- 32GB: $4.53 per GB

👉 [Compare the six Miami tiers on the order page](https://my.frantech.ca/aff.php?aff=7343)

## How often does the 4GB come back, and how do you get one

A tracker followed the 4GB plan for 96 days and logged **three restocks, an average gap of 23 days, an average of 5 days in stock, and a last restock on 13 October 2026 at 22:29**. Another monitor's page for the same plan has recorded ten switches between sold out and restocked, which describes the same behaviour from a different angle.

The individual windows matter more than the averages:

- 28 August 21:48 restocked, 29 August 09:58 sold out. About 12 hours on sale.
- 1 October 03:39 restocked, 11 October 07:19 sold out. About 10 days on sale.
- 13 October 22:29 restocked, later sold out again.

An average of 5 days is the midpoint between a half-day window and a ten-day one. If you wait for a convenient moment to order, you'll catch the half-day windows and miss them.

Some practical advice drawn from that pattern: set a stock alert or a page watcher rather than checking manually, keep your payment method and account details ready before a restock lands, and treat the tier above the one you want as a fallback if the timing matters more than the price. Restocks don't follow a schedule you can build a launch around.

One tracker still displays the 4GB as in stock, but its most recent status change is from 13 October. The check run on 14 November shows sold out, and the newer reading is the one to trust.

👉 [Open the Miami order page and check stock yourself](https://my.frantech.ca/aff.php?aff=7343)

## Is the $145 32GB worth buying just because it's available?

Per gigabyte it works out to **$4.53, against $5.00 on the three smallest plans**. That's roughly 9% cheaper per GB, or about $15 a month saved on 32GB of memory compared with small-tier pricing. The $125/mo you add over the 4GB buys capacity, not a discount.

So the answer depends entirely on whether you need 8 cores and 32GB. Build boxes, game servers, CI runners and container hosts can use that. A personal site, a proxy or a single small app cannot. Paying seven times the 4GB price to skip a wait measured in weeks is a poor trade unless the hardware is the point.

There is one honest argument for it: it is the only Miami tier you can buy today, and it has been restocked repeatedly in recent checks while the smaller plans stay sold out.

## What a Miami plan includes (2021 announcement, confirm current terms)

Miami opened on 21 June 2021 as BuyVM's first new location in more than five years, running on Ryzen 3900X CPUs at 3.9GHz and above. The launch post listed the extras that came with it: free snapshots with a limit on how many you can keep, paid backups stored as 7 daily copies, DDoS protection from Path.net, a free routed /48 IPv6 block per service, a free isolated private LAN in each location, free BGP sessions, ECMP IP load balancing through a private ASN assigned by support, custom ISO uploads through the Stallion panel, and free DirectAdmin, Softaculous and Blesta licences.

That was the package in 2021. Read it as a checklist of what to confirm at checkout now, since add-on pricing and licence terms change.

## The $2 and $3.50 Miami prices in older posts are a different product line

At launch, Miami sold "Slice" plans: a 512MB slice at $2.00/mo, a 1GB slice at $3.50/mo and a 2GB slice at $7.00/mo, with fractional cores of ⅛, ¼ and ½. Those names and prices belong to the 2021 lineup. The current Miami range is sold as MIA RYZEN KVM and priced at $5.00 per GB, so the 1GB went from $3.50 to $5.00 and the naming changed entirely. If an older article quotes $2 or $3.50 as the going Miami rate, it's describing hardware that is no longer on the menu.

## FAQ

**Is anything in Miami in stock right now?**
On the 14 November 2026 check, only the 32GB at $145.00/mo. The other five tiers showed sold out.

**Monthly or annual billing?**
Every monitored listing is monthly. Quarterly or annual options and any discount attached to them aren't confirmed in what could be verified, so check the billing cycle selector in the cart before you pay.

**How much bandwidth do I get?**
The monitored plan pages show bandwidth as N/A. One third-party listing records 1Gbps unmetered on the 4GB tier, but that figure doesn't come from BuyVM's own page, so treat it as unconfirmed until you see it during checkout.

**Can I get a refund if I don't like it?**
No current refund policy could be confirmed. Read the terms of service before ordering and don't plan around a money-back window or a trial.

**When will the 4GB be back?**
There's no published schedule. The observed behaviour is three restocks in 96 days, an average gap of 23 days, an average of 5 days in stock and a last restock on 13 October 2026.

## What to buy

- Personal site, proxy, small bot → 1GB at $5.00/mo, or 2GB at $10.00/mo for headroom. Budget for a wait.
- Need 2 or 3 cores → 8GB at $38.00/mo or 12GB at $56.00/mo.
- Need 8 cores and 32GB → the $145 tier, and it's the one you can actually buy today.
- Need 4GB and can wait → set a stock alert and leave the 32GB alone.

Two things to confirm on the order page before paying: the billing cycle and the cart price, since trackers lag behind the live cart, and the bandwidth allowance, which the monitored pages don't display at all.

👉 [Start from the BuyVM Miami order page](https://my.frantech.ca/aff.php?aff=7343)
