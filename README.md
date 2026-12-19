# RunPod vs Vast.ai pricing compared: which GPU cloud is cheaper per hour? What storage, bandwidth and idle time really cost (hourly rates, 100-hour cost examples, and where each platform wins)

RunPod and Vast.ai price GPUs in fundamentally different ways, and which one comes out cheaper depends almost entirely on the card you need. Comparing RunPod vs Vast.ai pricing across checks from late October to early December 2026: Vast.ai's median A100 rate ran about 40% below RunPod Community Cloud and its median H100 about 10% below, while RunPod Community Cloud beat Vast's median on the RTX 4090 and B200 — and RunPod charges nothing for data transfer, which matters more than most headline rates suggest, because Vast's hosts bill every byte both ways.

RunPod is a fixed-price GPU cloud: one company, two published rates per card. Secure Cloud pods run in T3/T4 data centers; Community Cloud pods run on vetted third-party hosts at lower prices. Vast.ai is a marketplace where individual hosts set their own rates, so its "price" is really a spread between a typical (median) offer and the cheapest one, and that spread moves hourly. Both bill by the second, and neither gives free credits to new users — RunPod does add a small bonus if you sign up through a referral link and top up $10.

> **At a glance.** On a budget with an A100 or H100 and a checkpointed job? Vast.ai's median is genuinely cheaper. On an RTX 4090, 5090 or B200, or if you want the listed price to be the price plus free data transfer? RunPod Community Cloud wins. Most people comparing these two are deciding between exactly those two situations.
>
> 👉 [Check RunPod's current prices and GPU catalog](https://www.runpod.io/pricing?ref=9vs4cwnv)

## What you're actually paying for on RunPod

RunPod's pricing page has four things you can rent, all billed per second with no commitment:

| What you rent | How it's priced | Rates seen on the pricing page (Oct 18 – Dec 5 reads) | Link |
| --- | --- | --- | --- |
| Pod, Secure Cloud | Fixed per-GPU rate, T3/T4 data centers | H100 SXM $3.99/hr, RTX 4090 $0.89/hr | [See Secure Cloud pod rates](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| Pod, Community Cloud | Fixed per-GPU rate, vetted third-party hosts | RTX 4090 $0.34/hr, A100 SXM $1.39/hr | [See Community Cloud pod rates](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| Storage | Monthly, billed separately from the GPU | $0.10/GB/mo for running disks; network volumes $0.07/GB/mo under 1TB, $0.05 over; $0.20/GB/mo while a pod is stopped | [Check current storage rates](https://www.runpod.io/pricing?ref=9vs4cwnv) |
| Serverless | Per worker, billed per second, scales to zero between requests | Separate price sheet; one December read of the pricing pages listed an H100-class worker at $5.89/hr and a 4090-class worker at $1.34/hr — verify on the Serverless pricing page | [See RunPod's full pricing page](https://www.runpod.io/pricing?ref=9vs4cwnv) |

Prices move occasionally; treat everything in this article as a snapshot and confirm on the live page before you rent.

## Hourly GPU rates: the full comparison

RunPod prices below were read from its pricing page between October 18 and December 3, 2026. Vast.ai medians come from its public offers API on checks from October 28 through November 11 (they fluctuate by the hour); the "lowest" column shows the cheapest offer from a verified host, read from the API on December 13. Cheaper absolute offers exist on Vast — a 4090 was seen as low as $0.13–0.14/hr in October and November — but those often come from brand-new or unverified hosts, and Vast's own docs note that rates track host reliability, location and market conditions.

| GPU | RunPod Secure | RunPod Community | Vast.ai median | Vast.ai lowest (verified) | Cheaper at the typical price |
| --- | --- | --- | --- | --- | --- |
| RTX 3090 24GB | $0.50 | $0.22 | $0.21 (Nov 11) | $0.16 | Near tie at the median; Vast at the low end |
| RTX 4090 24GB | $0.89 | $0.34 | $0.45 (Nov 11) | $0.36 | RunPod Community |
| RTX 5090 32GB | $1.19 | $0.69 | $0.62–0.73 (two Nov checks) | $0.44 | Near tie — within 7¢ either way |
| RTX A6000 48GB | $0.59 | $0.33 | $0.47 (Oct 28) | $0.42 | RunPod Community |
| L40S 48GB | $1.09 | $0.79 | $0.73 (Nov 2) | $0.57 | Vast.ai |
| A100 80GB SXM | $1.79 | $1.39 | $0.72–0.80 | $0.40 (Oct 28 offer) | Vast.ai, ~40% less |
| H100 80GB SXM | $3.99 | $2.69 | $2.40–2.67 | $1.79 | Vast.ai, ~10% less at the median |
| H100 PCIe 80GB | $2.89 | $1.99 | $2.47 (Nov 11) | $2.79 (Oct 28) | **RunPod Community — the exception** |
| B200 | $7.99 (180GB) | $5.98 (180GB) | $8.13–8.63 (192GB) | $6.25 | RunPod Community |

Two things the table doesn't show. First, RunPod adjusts rates: a December 5 read of its pricing FAQ put the Secure Cloud H100 SXM at $4.39/hr and the A100 SXM at $2.19/hr, above the October figures, so treat the Secure column as possibly stale and check the checkout page. Second, the catalogs differ. RunPod lists around two dozen GPU models, including cards Vast doesn't have (MI300X, H100 NVL, H200, B300, the RTX Pro 6000 line, A40/L40/L4); Vast lists 11 models and is the only one of the two with an A100 SXM4 40GB, seen at $0.40/hr.

## What 100 hours actually costs

The hourly rate is only the first line of the bill. Storage and bandwidth change the order on real jobs.

RunPod's data transfer is free in both directions — downloading models, uploading datasets, serving outputs, none of it bills. A 200 GB network volume costs $14/month at the $0.07/GB rate. Vast.ai charges per byte, both directions, at a rate each host sets, and its storage and bandwidth prices are likewise per host.


H100 SXM, 100 hours:
  RunPod Community:  $269 GPU + $14 storage (200 GB network volume) = $283
  Vast.ai median:    $240 GPU + storage and bandwidth at host-set rates

A100 SXM, 100 hours:
  RunPod Community:  $139 GPU + $14 storage = $153
  Vast.ai median:    $72 GPU + storage and bandwidth at host-set rates


Do the arithmetic and the H100 gap is only $29 in Vast's favor. Vast's host has to charge less than $43 combined in storage and bandwidth for the total to still beat RunPod's $283. On the A100 the picture is different: Vast starts $81 ahead, so a host could bill up to $73 in extras before RunPod catches up. Whether that holds depends entirely on the individual host, which is why checking a Vast host's bandwidth rate before renting isn't optional if you're moving large datasets or model checkpoints.

For always-on capacity the gap compounds. Running 24/7 (720 hours/month):

- **H100 SXM:** Vast.ai at the $2.40 median runs $21,024/year against RunPod Community's $23,564 — about $2,540/year apart.
- **A100 SXM:** $7,008 vs $12,176 — about $5,168/year apart, Vast's way.
- **RTX 4090:** the other direction. RunPod Community runs $2,978/year against Vast's median $4,117 — RunPod cheaper by about $1,139.

One practical note if you're renting to test quantized LLMs: every one of the 94 GGUF files an independent comparison site tested fit fully on a 24GB card with an 8K-token context, the largest weighing 23.5GB. A $0.22–0.34/hr Community Cloud 3090 or 4090 covers most local-model experiments; bigger cards are for full-precision runs.

## Storage, bandwidth and the $0-balance problem

|  | RunPod | Vast.ai |
| --- | --- | --- |
| Data in/out | Free, both directions | Per byte, both directions, rate set by each host |
| Storage while running | $0.10/GB/mo (container and volume disk); network volume $0.07/GB/mo under 1TB, $0.05 above | Host-set |
| Storage while stopped | Volume disk bills at $0.20/GB/mo; container disk stops billing | Keeps billing, usually at a higher rate than running; only deleting the instance stops it |
| Portable storage | Network volumes mount to other pods | Volumes are tied to one physical machine |
| Free credits | None (referral sign-up + $10 top-up earns a small bonus) | None |

Two operational details worth knowing before either platform charges you. Leaving a 500 GB volume on a stopped RunPod pod costs $100/month at the stopped rate — delete or move volumes you're not using. On Vast, a stopped instance keeps billing at a rate that's typically higher than the running rate, so "paused" isn't free there either.

The other trap hits when a prepaid balance runs out. Both platforms are prepaid and stop you at $0, but what happens next differs. RunPod shuts down all your pods: pods without a network volume are terminated and their data is not recoverable, network volumes keep billing, and a balance stuck at $0 can eventually get volumes terminated too. Vast.ai auto-charges a card on file to restore the balance and keeps your data; with no card saved, your instances and data get scheduled for deletion.

RunPod also has two small gates at deployment: your balance must cover at least one hour of the GPU you're launching, and there's a default spend cap of $80/hour across all your resources. Official docs say $10 is enough to get started, and the referral bonus applies on top of a $10 top-up. If you're weighing whether egress fees or opaque marketplace rates worry you more, the pricing page lays out RunPod's side of it:

👉 [Check RunPod's pod rates and storage fees](https://www.runpod.io/pricing?ref=9vs4cwnv)

## Discounts: what each one actually offers

Vast.ai has three ways to rent. On-demand is the marketplace price you see. Interruptible instances are bidded; Vast's docs say they're often 50%+ cheaper than on-demand, but the machine can be paused when someone outbids you or an on-demand renter takes it — your data is kept and the job resumes, so this only makes sense for workloads that checkpoint frequently. Reserved instances are pre-paid on-demand with up to a 50% discount based on commitment length, on 1, 3 or 6-month terms.

RunPod's savings plans are no longer sold to new customers; existing ones keep working until they expire. The current pricing page shows no spot or interruptible pods, which means new users pay the listed rate, full stop. If a half-price H100 is the thing that makes your project viable, Vast's interruptible market is currently the only place to get it between these two — with the caveat that its docs quote "often 50%+" as a tendency, not a number you can count on.

## Reliability and the rest of the product

Vast.ai rates every machine with a reliability score starting at 60%, and its own guidance is to pick 95%+ hosts for anything important. Its machines come in three tiers: Unverified (hidden from default search), Verified (passed internal tests), and Secure Cloud datacenter. Recommended templates use base images most hosts have cached, which Vast says usually means a start within five minutes.

RunPod's Secure Cloud is its answer to the same concern, running in T3/T4 data centers it recommends for production and sensitive data. Community Cloud is the budget tier on third-party hosts with what RunPod itself calls variable reliability — and its docs say it's no longer accepting new Community Cloud hosts, though existing capacity stays available. Templates bundle a Docker image with disk sizes, ports, environment variables and startup commands, with support on official templates. Serverless workers spin up on request, scale to zero after a short idle timeout, and bill only while running (including cold starts); the vLLM worker serves open models and is documented by RunPod as a drop-in replacement for the OpenAI API, which is the fastest path from "rented GPU" to "hosted endpoint" between these two.

On compliance, as each company states it: RunPod lists SOC 2 Type II, ISO 27001, HIPAA and a GDPR DPA; Vast.ai lists SOC 2 Type II, HIPAA and a GDPR DPA, with no ISO 27001. Neither publishes platform-wide uptime, so treat any uptime claim you see elsewhere with suspicion.

## Which one for your use case

- **Production LLM API or app:** RunPod. Fixed prices, Secure Cloud data centers, serverless that scales to zero, and no transfer fees make the bill predictable.
- **Training or fine-tuning on an A100 or H100 on a budget:** Vast.ai. The median A100 is ~40% below RunPod Community and the median H100 ~10% below. Pick a Secure Cloud or 95%+ verified host, read its bandwidth rate first, and use interruptible instances only if your job checkpoints.
- **Stable Diffusion, ComfyUI or hobby LLM work on a 4090 or 5090:** RunPod Community Cloud at $0.34 and $0.69/hr beats Vast's medians, and downloading models costs nothing.
- **Frequently moving large datasets or model weights:** RunPod. Free ingress and egress plus network volumes that mount to other pods is a combination Vast can't match, since its volumes live on one machine.
- **B200 work:** RunPod Community at $5.98/hr against Vast's $8.13–8.63 median.
- **The lowest possible price and you can tolerate pauses:** Vast.ai interruptible, with disciplined checkpointing.

Two things to confirm before you click buy on either side. Check that the specific GPU is actually available when you deploy, not just listed — cheap rates on scarce cards mean little if the machine is gone at launch time. And if Vast is in the running for your job, add up its host's storage and bandwidth rates against the $43–$73 slack from the 100-hour examples above; if that host is expensive on bytes, the GPU savings evaporate.

👉 [Check current RunPod pricing and GPU availability](https://www.runpod.io/pricing?ref=9vs4cwnv)
