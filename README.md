# Runpod discount: is there a working promo code? The 4 real ways to pay less, from a $5 referral bonus to $10K in startup credits

Short answer first: RunPod has no official public promo code, and no free trial. Its own docs and help center list neither, as of late 2026. The codes floating around coupon sites are unverified and usually dead. What actually exists is a set of four discounts that work: a **$5–$500 referral bonus** for new users, **up to 30% off** batch inference requests, **$1K–$25K in credits** through the Startup Program, and the price gap between Community and Secure Cloud, which can cut an RTX 4090 from $0.89 to $0.34 per hour.

RunPod is a per-second-billed GPU cloud for AI workloads (Pods, Serverless, Clusters), based in Moorestown, New Jersey, with over a million developers on the platform and SOC 2 Type II certification. If you're trying to shrink a GPU bill, here's what's real and what isn't.

> **Quick picks**
> - **Individual developer:** sign up with Google through a referral link, load $10, get a $5–$500 bonus credit (96% of users get $10 or less; credits expire after 90 days).
> - **Startup with real GPU workloads:** apply for Startup Program credits — $1K–$5K free depending on funding, or a $10K–$25K bonus on a Growth Track commit.
> - **Steady batch inference:** off-peak batch requests bill at up to 30% below on-demand.
>
> 👉 [Sign up with Google through the referral link and claim the $5–$500 new-user bonus](https://console.runpod.io/signup?ref=9vs4cwnv)

## What RunPod actually sells, and what it costs

RunPod bills by usage rather than subscription tiers, so its "plans" are the units you can buy. GPU rates below come from a price check on October 18, 2026; billing and storage rules come from RunPod's documentation as read on December 3, 2026.

| What you buy | Price | Billing cycle | Where to buy |
| --- | --- | --- | --- |
| Community Cloud pod, on-demand | From **$0.34/hr** (RTX 4090 24GB); H100 SXM $2.69/hr; B200 $5.98/hr; H200 $3.59/hr | Per second | [Deploy a Community pod](https://runpod.io?ref=9vs4cwnv) |
| Secure Cloud pod, on-demand | From **$0.89/hr** (RTX 4090); A100 PCIe $1.79/hr; H100 PCIe $2.89/hr | Per second | [Deploy a Secure pod](https://runpod.io?ref=9vs4cwnv) |
| Serverless endpoint | Per-second worker time per request; cold starts billed; idle timeout (default 5s) billed | Per second of worker time | [Set up a Serverless endpoint](https://runpod.io?ref=9vs4cwnv) |
| Batch Inference | **Up to 30% off** on-demand pricing, depending on GPU; **20% off** on H100, H200, B200, B300 (official blog, Oct 28, 2026) | Per request compute time | [Run batch jobs on a Serverless endpoint](https://runpod.io?ref=9vs4cwnv) |
| Volume disk storage | $0.10/GB/mo while running, **$0.20/GB/mo while stopped** | Monthly | [Set up storage](https://runpod.io?ref=9vs4cwnv) |
| Network volume | $0.07/GB/mo for the first 1TB, **$0.05/GB/mo beyond 1TB** | Monthly | [Set up storage](https://runpod.io?ref=9vs4cwnv) |
| Global volume (object storage) | **First 100GB free**, then $0.09/GB/mo plus small request fees | Monthly | [Set up storage](https://runpod.io?ref=9vs4cwnv) |
| Startup Program credits | $1K–$5K free, or $10K–$25K bonus on a paid commit | Credits, expire 1 year after issue | [Check the Startup Program tiers and apply](https://www.runpod.io/startup-program?ref=9vs4cwnv) |

The key trade within the GPU rows: Community Cloud runs on shared, peer-hosted infrastructure and is dramatically cheaper, while Secure Cloud is network-isolated data-center capacity that RunPod recommends for production. One caveat on Community: RunPod's docs say it no longer accepts new Community hosts, so existing capacity stays but don't build a long-term production plan around it. Also check the console at deploy time for the latest per-GPU rate, since RunPod's docs say that's where current pricing lives.

👉 [See RunPod's current GPU rates and pick a card](https://runpod.io?ref=9vs4cwnv)

## Why the coupon codes you'll find online almost certainly don't work

Before chasing a code, know what the code sites themselves admit. The largest RunPod coupon page (captured December 12, 2026) states at the top that there's a low chance of finding a working code right now, lists just two codes, shows **zero new codes in the past 30 days**, and reports a typical code lifespan of about 30 days. Its "best" code claims 20% off the GPU platform, but that claim has no way to be verified, and it conflicts with RunPod's official position that no public promo codes exist.

The bigger offers on some coupon aggregators are worse. One December 2026 coupon page lists a "25% off annual subscription," a "3-month savings plan at 20% off," and a "free trial on your first plan" as verified offers. All three contradict RunPod's own documentation: **savings plans are deprecated and can no longer be purchased** (they remain active only for people who bought one earlier), and **there is no free tier or free trial**. RunPod's billing docs suggest starting with $10 to evaluate the platform, and prepaid credits can't be withdrawn once deposited — so loading money on the assumption that a code will apply at checkout is a real way to lose $10.

There's also a pattern worth knowing about GPU cloud "promo codes" generally: when independent reviewers trace them, they often turn out to be referral codes wearing a coupon label, and on at least one competing platform those give the new user nothing at all. RunPod is the exception among the GPU clouds checked in mid-December 2026 — its referral code actually pays the new user something. Which brings us to the real discounts.

## The four real discounts, with their conditions

### 1. Referral bonus: $5–$500 for new users

This is the only new-user incentive for individual accounts, and it comes with conditions that trip people up:

- **You must sign up with Google SSO.** RunPod's referral docs say accounts created any other way are not eligible, and the code can't be added or changed after sign-up.
- **You must load at least $10** on a brand-new email (no previous RunPod account under that email, deleted ones included).
- **The amount is fixed in Europe ($5) and random elsewhere: $5–$500.** RunPod says most people get $5 and about 96% get $10 or less. Treat it as a nice $5–$10 top-up, not a jackpot.
- **Credits expire after 90 days.**
- **The referral lives in your browser session.** Click the link and complete sign-up in the same browser without clearing cookies, and use the console sign-up URL rather than the main site, so the code actually reaches the console.

One more rule worth respecting: self-referrals and referral manipulation can get accounts suspended.

👉 [Start your RunPod sign-up with the referral bonus attached](https://console.runpod.io/signup?ref=9vs4cwnv)

### 2. Batch Inference: up to 30% off on-demand pricing

RunPod made Batch Inference generally available on October 28, 2026. Batch requests run on your own model and container on dedicated off-peak workers, billed per request at **up to 30% below on-demand rates depending on GPU type; on H100, H200, B200 and B300 the discount is 20%**. You can push up to 3 million requests a day (limits vary by account), and if you cancel a batch, queued requests aren't billed — only in-progress ones finish and bill.

The trade-off is latency. Start times aren't guaranteed because RunPod schedules batch workers on off-peak capacity, aiming to complete each batch within 24 hours on a best-effort basis. RunPod also doesn't show a cost estimate before you finalize a batch; its own recommendation is to run a small test batch (around 100 requests) and extrapolate. This discount fits embeddings over a corpus, evaluation runs, dataset scoring, overnight processing and backfills. If your workload needs answers in seconds, keep it on the real-time endpoint.

### 3. Startup Program: $1K–$25K in credits

This is by far the largest discount on the table, if you qualify. Tiers are based on funding raised, which RunPod may verify:

| Tier | Who qualifies | What you get |
| --- | --- | --- |
| Starter | Raised under $1M | **$1,000 credits**, self-serve onboarding |
| Venture | Backed by a verified VC (a16z, Neo and South Park Commons today), raised under $5M | **$5,000 credits**, team follow-up as you scale |
| Growth Track | Raised over $5M | Commit $25K, get **$10K bonus**; commit $50K, get **$25K bonus**; larger commits go through sales |

Credits work across Pods, Serverless, Clusters and Storage, and expire **one year after issue**. Rules that matter: one free offer per company (a later Growth Track commit is still allowed, and Venture companies can move to Growth Track and keep their credits), and existing RunPod customers aren't eligible for the free Starter or Venture credits — only Growth Track. Applications are reviewed against having a real company, a real GPU workload and near-term compute needs, so production inference, training or fine-tuning plans help your case. You don't need a RunPod account to apply.

👉 [Check the Startup Program tiers and apply with your company details](https://www.runpod.io/startup-program?ref=9vs4cwnv)

### 4. Pick the cheaper cloud and storage tier

Beyond the discounts above, the price structure itself rewards informed choices. On the same RTX 4090, Community Cloud costs $0.34/hr against Secure Cloud's $0.89/hr — a 62% cut for accepting shared infrastructure. An A100 PCIe 80GB drops from $1.79 to $1.19, and an H100 PCIe from $2.89 to $1.99.

Storage has two easy wins. Network volumes cost $0.07/GB/mo for the first 1TB and drop to $0.05/GB/mo beyond it, so consolidating model weights onto one volume past 1TB is cheaper than spreading across smaller ones. And global volume storage is free for the first 100GB, then $0.09/GB/mo, which covers a surprising amount of checkpoints or datasets. The cheapest storage option, though, is needing less of it: a volume disk bills at $0.20/GB/mo while a pod is stopped, double the running rate, so delete volumes you're not actually going back to.

## What a real month costs

Because billing is per second with no data ingress or egress fees, short experiments cost what they actually run: a 20-minute test on a $0.34/hr card costs about $0.11. Sustained use adds up differently. An H100 SXM on Community Cloud at $2.69/hr runs **$1,936.80 for a 720-hour month**. A B200 at $5.98/hr Community was the lowest single-card B200 rate in the pricing data checked; a comparable offering elsewhere required an 8-GPU minimum at $7.00/hr per card.

For context on where that lands you: a competitor raised its H100 SXM rate to $4.89/hr after a November 2026 price increase, and one marketplace's median H100 host runs roughly $158.40/month cheaper than RunPod's Community rate — though that marketplace also gives new users no referral bonus at all. On the other side, RunPod's Community H100 SXM undercuts a major generalist cloud by about $1,238.40/month for the same card. Prices move, so treat these as the December 2026 picture and verify at deploy time.

## The limits that affect your bill

These are the details that live in the billing docs rather than the marketing pages:

- **Credits are non-refundable** and "cannot be withdrawn once deposited." Only load what you plan to spend.
- **Default spend limit is $80/hour across all resources.** That's about 27 Secure H100 PCIe GPUs, and it rises automatically with account history or on request — but a brand-new account will hit it before launching a large multi-GPU pod.
- **You need at least one hour of credit** for your chosen configuration to launch a pod (for one Secure H100 PCIe, that's $2.89; for eight, $23.12).
- **Volumes can only grow, never shrink**, and anything over 4TB requires contacting support.
- **Serverless bills cold starts** (mostly model loading into VRAM) and the 5-second default idle timeout.
- **Global volume isn't fully POSIX**: no file locking, no atomic renames, no hard links, and two pods writing the same file resolve to last-write-wins. If your balance hits zero, pods without a network volume get terminated and the data is gone after 15 days of arrears.
- **Sales tax applies in some regions** — RunPod's own example: an 18% rate turns a $100 credit purchase into a $118 charge.

## Which discount is yours

- **Just you, an idea, and a GPU bill to keep small:** the referral bonus is the only new-user money on offer. Sign up with Google, in one browser, through the console link, then load $10. A $5–$10 bonus isn't life-changing, but it's the only free credit available, and it costs you nothing extra.
- **A funded startup with real GPU workloads:** apply to the Startup Program before you spend anything. $1K–$5K in credits covers a month or more of meaningful usage, and the credits apply to everything including storage.
- **Steady, latency-tolerant inference:** batch your work. 20–30% off recurring request volume compounds faster than any one-time bonus.
- **Short, interruptible jobs:** use Community Cloud and per-second billing, and skip Secure Cloud unless you need network isolation for production.

Two things to confirm before you commit money: make sure you're registering through Google SSO so the referral bonus actually attaches, and check the console price for your specific GPU at deploy time, since list rates shift.

👉 [Create your RunPod account, load $10, and pick up the referral bonus](https://console.runpod.io/signup?ref=9vs4cwnv)
