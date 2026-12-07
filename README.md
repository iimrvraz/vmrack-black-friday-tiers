# VMRack Black Friday: What the 15% Code Covers, Which Network Tier Fits Your Workload, and What $6.5/mo Actually Buys (Tier Table, Sourced Prices, and What to Confirm Before Paying)

The public Black Friday discount is **15% off all VPS packages with code UFL6UP85**, published in VMRack's own event post and repeated by 2026 deal roundups; whether it applies to the tier and billing cycle you pick is something you confirm on the checkout page, not in a blog post. The entry cloud VPS line lists at **$6.5/mo for 1 vCPU and 1GB with a US native IP**. The rest of this page answers the two questions that actually decide the order: which of the three network tiers your workload belongs on, and what the prices floating around from different years really refer to.

> **Quick pick.** Serving mainland-China visitors from a production site → **Premium** (CN2 GIA + CUII + CMIN2). Unlocking US streaming or AI tools → **Global BGP**. Pushing large files and media → **Platinum**. Paste UFL6UP85 at checkout and check the discount line before you pay.
> 👉 [See the current Black Friday price on each tier and configure a server](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## The four lines, side by side

Read the price column carefully. Three of these figures come from a November 2025 Black Friday post and describe three different products, not a ladder of increasing specs on one plan.

| Tier | Best for | What the route looks like | Price (as sourced) | Get it |
| --- | --- | --- | --- | --- |
| Global BGP | Streaming unlock, geo-restricted AI tools, global apps | Cogent / Arelion (AS1299) return, clean IP reputation | $2/mo for 1 vCPU (EPYC) + 2GB RAM — 2025 Black Friday pricing, verify | [Configure a Global BGP server](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| Platinum | Download nodes, media hosting, personal cloud | 163 / 10099 / CMI, return via AS10099, ~190ms average to mainland, 500Mbps pipe | $3/mo including 1TB — 2025 Black Friday pricing, verify | [Configure a Platinum server](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| Premium | Production sites, e-commerce, SSH and RDP sessions | CN2 GIA (AS4809) + CUII (AS9929) + CMIN2, ~159ms average to mainland | $3.5/mo for 1C/1G — 2025 Black Friday pricing, verify | [Configure a Premium server](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| Entry cloud VPS | Small sites and projects that need a US native IP | US native IP | from $6.5/mo list price, observed November 2026 | [Check the entry line's current price](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

The official pricing page sells by bandwidth type (Premium, Platinum, Global BGP) and lets you choose traffic-package billing or fixed bandwidth, so the final number comes out of the configurator rather than any table. That $6.5 entry figure is a separate, cheaper product line, and it is a list price rather than a promotional one.

## Bare metal on the same price page

VMRack also sells dedicated hardware out of the Los Angeles facility, and unlike most of the VPS line, the prices here are printed in full. These are the entries visible on the pricing page at the time of writing; the list continues beyond them.

| Plan | CPU | RAM / Storage | Network | Price |
| --- | --- | --- | --- | --- |
| bms.s1g.xlarge | 1× Xeon Gold 6140, 18C/36T | 64GB DDR4 / 1.6TB NVMe | 100Mbps–1Gbps | $860.00/mo |
| bms.s1g.2xlarge (sold out) | 2× Xeon Gold 6140, 36C/72T | 64GB DDR4 / 1.6TB NVMe | 100Mbps–1Gbps | $879.00/mo |
| bms.i1g.2xlarge | 1× Xeon Gold 6133, 20C/40T | 64GB DDR4 / 3.2TB NVMe | 100Mbps–1Gbps | $919.00/mo |
| bms.s1c.4xlarge | 2× Xeon Gold 6150, 36C/72T | 256GB DDR4 / 3.2TB NVMe | 100Mbps–1Gbps | $969.00/mo |
| bms.i1c.4xlarge | 2× Xeon Gold 6140, 36C/72T | 128GB DDR4 / 6.4TB NVMe | 100Mbps–1Gbps | $979.00/mo |
| bms.i1c.8xlarge | 2× Xeon Gold 6148, 40C/80T | 128GB DDR4 / 6.4TB NVMe | 100Mbps–1Gbps | $999.00/mo |

All six include 10 IPv4 addresses (up to 200 available). At $860/mo the cheapest box here costs more per year than a decade of the entry VPS, so this is a different conversation entirely: dedicated cores, no noisy neighbours, and a single-tenant machine for databases, rendering or inference.

## What actually separates the three tiers

The return path is the whole difference. Global BGP hands your traffic to Cogent or Arelion, the ordinary international carriers, which is why it is cheap and why the IPs behave like clean US residential-adjacent addresses for Netflix, Disney+ and AI tools that check where you are. Platinum keeps China in mind but optimises for volume: 163 and 10099 routes with the return leg on AS10099, a 500Mbps pipe, and roughly 190ms average to the mainland. Premium is the expensive routing, aggregating China Telecom's CN2 GIA, Unicom's CUII (AS9929) and Mobile's CMIN2, with priority handling when the Pacific links congest after 8pm Beijing time.

VMRack's own product page advertises mainland latency "as low as 120ms" on the premium routes, while its tier post quoted a ~159ms average. Both are vendor claims, and 150–190ms from Los Angeles to China is the normal range regardless of who sells it. What you are buying on Premium is consistency during peak hours, not a smaller number in a ping test at 4am.

A November 2026 third-party test of a 2C2G Premium instance is worth reading before you order, because it shows where the marketing simplifies things. Telecom return ran on CN2 GIA in Beijing, Shanghai, Guangzhou and Chengdu. Unicom ran on AS9929 in the first three cities but fell back to AS4837 in Chengdu. Mobile was a mix of plain CMI and CMIN2 rather than CMIN2 everywhere. If a large share of your users are on China Mobile in second-tier cities, ask support for a looking-glass test from your region before paying.

That same test also reported an Intel Xeon Skylake CPU at 2.49GHz, 20GB of disk and a 500Mbps port, while VMRack's marketing leads with AMD EPYC cores. Different nodes carry different hardware. Buy the configuration you are shown at checkout, not the CPU brand on the homepage. Disk numbers in the test were ordinary NVMe territory (around 100MB/s at 4K, roughly 500–590MB/s at larger blocks), which is fine for web workloads and unremarkable for anything else.

## Who should not buy VMRack

If your visitors are all in North America or Europe, the China-optimised routing is dead weight and you are overpaying for it. RackNerd's Black Friday plans start at $10.76/year and its historical low was $10.18/year, spread across San Jose, Seattle, Dallas, New York, Chicago and Atlanta. CloudCone starts at $9.99/year. For European latency, Hetzner's CX22 (2 vCPU, 4GB RAM, 40GB NVMe) sits around €4/mo at list price. Any of those beats $78/year for a 1C/1G entry box if geography is not your problem.

If you want premium China routing but your budget is tighter, DMIT's Black Friday offer was $39.9/year for 1000GB monthly traffic at 1Gbps on CN2 GIA and CMIN2, which is in the same neighbourhood as VMRack's Premium tier and worth pricing against it. BandwagonHost runs CN2 GIA across the US, Canada, Hong Kong and Japan with 1–10Gbps ports and regular Double Eleven discounts. VMRack's case rests on the self-built Los Angeles facility, the three-carrier Premium routing, the bundled CDN and always-on filtering, plus US native IPs. It is not the cheapest option in any category.

## What comes with every tier

The extras are the reason the effective price is lower than it looks. Each VPS includes access to VMRack's own CDN with **30GB of free traffic per month**, then $0.005/GB, with WAF, CC and DDoS filtering built into the edge. Free perpetual SSL certificates come with the service. Servers carry always-on WAF, layer-7 DDoS and CC protection, which matters if you have ever watched a $10 VPS get nullrouted during an attack.

Object storage has a free monthly allowance of **5GB storage plus 10GB transfer**, no credit card required, which covers small site backups and an image host. OS templates include Ubuntu, Debian, CentOS, Rocky Linux and Windows. Payment options are USDT, PayPal, Stripe and Alipay, so both card-averse and China-based buyers are covered.

GPU rental runs from H100 (training, fine-tuning, inference, single card to full machine) through H200 for long-context and memory-heavy work, to the Blackwell B100, B200 and B300 for large-model training and cluster-scale inference. Prices are not published in the material available, so ask before planning around a number.

## Before you pay: four things to confirm

**1. Whether 15% applies to your tier.** The code is universal in the 2025 event post and repeated by 2026 roundups, but no official 2026 coupon page confirms the current terms. Watch the discount line at checkout.

**2. Whether it stacks with annual billing.** One low-confidence source claims annual payment adds two free months. That is unverified, and whether it combines with UFL6UP85 is unknown. Test both in the cart and take whichever total is lower.

**3. The renewal price.** No public source states VMRack's renewal rates, and promotional pricing usually applies to the first term only. Open a ticket and get the renewal number in writing before you commit to an annual plan.

**4. The refund window.** No refund policy or free trial is published anywhere I could verify. Ask for the refund terms in writing and request a test IP so you can run latency and traceroute checks from your own city during Chinese peak hours.

👉 [Open the configurator, apply UFL6UP85, and confirm the total before paying](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## FAQ

**Is UFL6UP85 still valid?**
It is the code from VMRack's Black Friday post and the one repeated across 2026 deal lists. No official coupon page confirmed it for the current period, so enter it at checkout and check the deduction. If it is rejected, ask support for the active code rather than assuming the discount is gone.

**Can I still get the $2/mo Global BGP plan?**
That price came with 1 vCPU (EPYC) and 2GB RAM during the 2025 event. Current Global BGP stock and pricing have to be read from the configurator, since tier inventory and prices change between promotions.

**Premium or Platinum for a site with Chinese readers?**
Premium, if the site earns money or people log into it. The CN2 GIA, CUII and CMIN2 combination holds up during evening congestion, which is exactly when a cheaper route starts dropping packets. Platinum makes sense when you are moving terabytes and cost per GB matters more than a 30ms difference.

**What payment methods work?**
USDT, PayPal, Stripe and Alipay.

## The final rule

Streaming unlocks and AI tools → Global BGP. Bulk downloads and media delivery → Platinum. Anything mainland-China users depend on → Premium. A hobby project that just needs a US IP → the $6.5/mo entry line, and skip the routing premium entirely. Then confirm three numbers before you pay: the discount actually applied, the renewal rate, and the refund window.

👉 [Check today's tier pricing and order with the Black Friday code](https://www.vmrack.net?ref_code=5whBVvrNuhh)
