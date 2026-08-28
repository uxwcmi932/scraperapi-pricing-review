# ScraperAPI Review: The Honest Truth About Credits, Speed, and Real Costs — Which Plan Is Right for You? Is It Worth It in 2026? (With Full Plan Breakdown and Discount Tips)

If you've been hunting for a reliable web scraping API, chances are ScraperAPI has crossed your radar more than once. It's one of the most recommended tools in the space, used by over 10,000 brands including Deloitte, Sony, and Alibaba, processing billions of API requests every month. But before you hand over your credit card, there's something almost every ScraperAPI review glosses over: the way credits actually work will make or break your budget.

I dug through the official documentation, independent benchmarks, Reddit threads, G2 and Capterra reviews, and competitor pricing pages to put together a ScraperAPI review that answers the questions that actually matter. How much does it really cost per request? Which plan fits your use case? Where does it shine, and where does it fall flat? Let's get into it.

## What Is ScraperAPI, and Who Is It Built For?

At its core, ScraperAPI is a web scraping API that handles the unglamorous infrastructure work behind large-scale data collection: proxy rotation across 40 million+ IPs in 50+ countries, automatic CAPTCHA and anti-bot bypass, JavaScript rendering, retries, and structured data endpoints for popular sites. You send a URL via a simple API call, and it returns clean HTML or parsed JSON.

Founded in 2018 by Daniel Ni and headquartered in Las Vegas, the company has grown into a serious infrastructure player. The primary audience is developer teams and technical ops building custom scraping pipelines. If you don't write code, ScraperAPI is not designed for you — and that distinction matters more than most reviews admit.

The feature set covers the essentials: proxy rotation, JavaScript rendering via headless browsers, geotargeting, structured data endpoints for Amazon, Google, Walmart, eBay, and Redfin, plus automatic retries for failed requests. It also offers an async scraper service, a no-code DataPipeline, and integrations for AI agents like LangChain.

## The Part Most ScraperAPI Reviews Skip: How Credits Actually Work

ScraperAPI bills on a credit system. The basic premise sounds simple: one API request equals one credit. Except that's almost never what happens in practice. The real cost depends on two things — the domain you're scraping, and the feature flags you enable — and these costs stack in non-intuitive ways.

### Domain-Based Credit Multipliers

Before you toggle a single parameter, the type of website you're scraping determines your base credit cost:

| Domain Category | Base Credits per Request | Examples |
| --- | --- | --- |
| Normal websites | 1 | Blogs, news sites, simple HTML |
| E-commerce | 5 | Amazon, eBay, Walmart |
| SERP (search engines) | 25 | Google, Bing |
| Social media | 30 | LinkedIn |

On top of that, bot-protected domains add extra credits automatically when anti-bot systems are detected: Cloudflare, Cloudflare Turnstile, DataDome, and PerimeterX/Human each add 10 credits per request — and these are applied automatically, not opt-in.

### Feature Flag Multipliers

Optional parameters add their own costs, and here's where it gets tricky:

| Parameter | Extra Credits |
| --- | --- |
| `premium=true` (premium proxy) | +10 |
| `render=true` (JS rendering) | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 (paid plans only) |
| `premium=true` + `render=true` combined | 25 total (not 20) |
| `ultra_premium=true` + `render=true` combined | 75 total (not 40) |

That last row is the kicker. Combining features costs more than the sum of the individual costs. Ultra-premium proxy plus JavaScript rendering should logically cost 40 extra credits, but ScraperAPI charges 75 — nearly double. This non-linear stacking is the primary reason users report credits vanishing faster than expected.

Parameters that cost zero extra credits include `wait_for_selector`, `country_code`, `session_number`, `device_type`, `output_format`, `keep_headers=true`, and `autoparse=true`.

One genuinely fair detail: ScraperAPI only charges for successful requests (200 and 404 status codes). Failed scrapes don't burn credits. However, 404 responses do count, and cancelled requests are charged if you cancel before the 70-second processing window completes.

### Why Credits Disappear Faster Than You Expect

Three things catch new users off guard. First, domain-based pricing is automatic — you don't opt into the 5-credit Amazon multiplier, it's applied the moment ScraperAPI detects the domain. Second, credits do not roll over month to month; unused credits expire at the end of each billing cycle. Third, Pay-As-You-Go overflow is only available on the Scaling plan and above — if you're on Hobby, Startup, or Business and exhaust credits mid-cycle, you're cut off until renewal or you upgrade.

A $49/month Hobby plan advertised as "100,000 credits" delivers only about 1,333 actual requests when scraping protected sites with ultra-premium plus JavaScript rendering. That works out to roughly $36.75 per 1,000 pages — more expensive than many fully managed scraping services. Run your numbers before committing.

## ScraperAPI Pricing: Full Plan Comparison Table

Here's the complete current lineup, pulled from the official pricing page. All plans include JavaScript rendering, premium proxies, JSON auto-parsing, rotating proxy pools, custom headers, CAPTCHA and anti-bot bypass, custom sessions, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee. The difference between tiers is volume, concurrency, geotargeting scope, and pay-as-you-go availability.

| Plan | Monthly Price | Annual Price (10% off) | API Credits / Month | Concurrent Threads | Geotargeting | Pay-As-You-Go | Get Started |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Free Trial** | $0 (7 days) | — | 5,000 (one-time) | 5 | — | No | [Start free trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Free Plan** | $0 | — | 1,000 | 5 | — | No | [Sign up free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | No | [Get Hobby plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | No | [Get Startup plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global | No | [Get Business plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** (Most Popular) | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | Yes | [Get Scaling plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | Yes | [Get Professional plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | Yes | [Get Advanced plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | Yes | [Contact sales](https://www.scraperapi.com/?fp_ref=coupons) |

A few things worth noting that aren't obvious at a glance:

- **Geotargeting is gated by tier.** Hobby and Startup are limited to US and EU proxies only. If your project needs country-level targeting anywhere else, you need at least the Business plan.
- **Pay-as-you-go kicks in at Scaling.** On Hobby, Startup, and Business, running out of credits mid-cycle means upgrading or contacting support — there's no PAYG overflow option.
- **Credits don't roll over.** Whatever you don't use resets at renewal, so size your plan to your actual monthly volume rather than overbuying "just in case."
- **Analytics history** is capped at 30 days on Hobby and Startup, and becomes unlimited starting at the Business plan.

## Effective Cost per 1,000 Requests by Use Case

Headline pricing is meaningless without accounting for multipliers. Here's the effective cost per 1,000 requests at each paid tier, factoring in the credit math:

| Plan | Standard (1 credit) | JS Rendering (10) | E-commerce (5) | SERP (25) | Ultra-Premium + JS (75) |
| --- | --- | --- | --- | --- | --- |
| Hobby ($49) | $0.49 | $4.90 | $2.45 | $12.25 | $36.75 |
| Startup ($149) | $0.15 | $1.49 | $0.75 | $3.73 | $11.18 |
| Business ($299) | $0.10 | $1.00 | $0.50 | $2.49 | $7.48 |
| Scaling ($475) | $0.10 | $0.95 | $0.48 | $2.38 | $7.13 |

The takeaway: the higher the tier, the more competitive the per-request cost becomes, especially on hard targets. If your scraping mix is dominated by SERP or ultra-premium requests, the price-per-credit advantage of upper tiers pays for itself quickly.

## Where ScraperAPI Shines — and Where It Struggles

No scraping API works equally well on every website. Independent benchmarks from Scrapeway paint a sharply bimodal story.

### Performance by Site Category

| Target Site | Success Rate | Avg Speed | Cost per 1K (Business Plan) |
| --- | --- | --- | --- |
| Zillow | 100% | 10.5s | $0.49 |
| Etsy | 99% | 4.8s | $4.90 |
| Amazon | 98% | 6.5s | $2.45 |
| LinkedIn | 95% | 17.8s | $14.70 |
| Walmart | 93% | 11.4s | $2.45 |
| Indeed | 90% | 15.8s | $4.90 |
| StockX | 84% | 3.9s | $4.90 |
| Realtor.com | 12% | 11.8s | $0.49 |
| Instagram | 0% | — | — |
| Booking.com | 0% | — | — |
| Twitter/X | 0% | — | — |

The overall average success rate sits around 63%, slightly above the industry average of roughly 59%, with an average response time of about 7.3 seconds — better than the industry average of around 9.8 seconds.

### Where It Performs Well

ScraperAPI is genuinely strong on e-commerce (Amazon, Walmart, Etsy) and real estate (Zillow). The structured data endpoints for these sites return parsed JSON with high reliability. If your primary use case is scraping Amazon product pages or Google SERPs, ScraperAPI is a reasonable, well-supported choice. 👉 [Test it on your targets with a free trial](https://www.scraperapi.com/?fp_ref=coupons)

### Where It Falls Short

Social media is a dead zone. Instagram, Twitter/X, and Booking.com all show 0% success rates in independent testing. LinkedIn works at 95%, but at 30 credits per request, the cost is steep. Login-required sites are explicitly off-limits — ScraperAPI supports session persistence via the `session_number` parameter, but it forbids scraping data behind login walls and cannot handle form filling, two-factor authentication, or complex auth flows.

There's also a 10-minute forced result cache on difficult targets, meaning if you're scraping time-sensitive data like pricing or stock levels, you may receive results up to 10 minutes old.

## Structured Data Endpoints: Worth the Premium Credits?

ScraperAPI offers 18 structured data endpoints across 5 platforms, returning parsed JSON instead of raw HTML:

- **Amazon** (3 endpoints): Product details by ASIN, search results, competitor offers. Returns 18+ fields including pricing, ratings, descriptions, reviews, BSR, images, and seller info across 21 regional marketplaces.
- **Google** (5 endpoints): SERP, Shopping, Maps, News, Jobs.
- **Walmart** (4 endpoints): Product, Search, Category, Reviews.
- **eBay** (2 endpoints): Product, Search.
- **Redfin** (4 endpoints): Search, Agent Details, Rental Properties, For Sale.

SDEs are available on all plans, including Free. On the Business plan, scraping 10,000 Amazon products via the SDE costs 50,000 credits (5 each) — about $5 worth of the plan. Building your own parser with a standard request would cost only 10,000 credits, but you'd invest developer time building and maintaining it. For small teams without developers, SDEs save real time. For teams with engineering capacity scraping at scale, the 5-credit premium is harder to justify.

## What Real Users Say: G2, Capterra, and Trustpilot Sentiment

Independent review aggregation paints a fairly consistent picture across three platforms:

| Platform | Rating | Reviews |
| --- | --- | --- |
| G2 | 4.4/5 | 16 |
| Capterra | 4.6/5 | 62 |
| Trustpilot | 4.5/5 | 43 |

Capterra sub-ratings: Ease of Use 4.9/5, Customer Service 4.6/5, Features 4.5/5, Value for Money 4.5/5.

### Sentiment Summary by Theme

| Theme | Positive Signals | Negative Signals |
| --- | --- | --- |
| Ease of setup / docs | "Super easy to set up. You can start scraping in minutes." | — |
| Pricing transparency | "Affordable entry tier" | "Breakdown of credit costs can be confusing" |
| Reliability | "Works great for Amazon/Google" | "Becomes shaky for heavy-duty jobs" |
| Customer support | "Responsive team" | Reports of being quoted one price, billed at 5× the rate |
| Value over time | Only charges for successful requests | "Expenses can add up quickly at scale" |

The takeaway: ScraperAPI is well-regarded for ease of initial setup and performs reliably on popular, well-supported targets. The complaints cluster around pricing surprises (multipliers, unexpected increases) and reliability on harder targets.

## ScraperAPI vs. the Competition

If you're weighing ScraperAPI against alternatives, here's roughly how the positioning shakes out based on current market comparisons:

- **vs. Bright Data** — More powerful and more expensive enterprise option, generally starting around $499/mo, aimed at teams needing the highest possible success rates regardless of cost. Bright Data's Web Unlocker is notable for not charging extra for JavaScript rendering.
- **vs. Scrape.do** — Undercuts ScraperAPI on raw entry price (around $29/mo), appealing to budget-conscious solo developers running simple, unprotected scrapes.
- **vs. ScrapingBee** — Similar developer experience and a comparable $49/mo entry point, generally without the same credit multiplier system, which makes its costs more predictable for some workloads. Note: ScrapingBee enables JavaScript rendering by default at 5-credit cost.
- **vs. Scrapfly** — Strong on JavaScript rendering performance; competitive at the ~$250/mo tier for basic HTML scraping.

None of these are universally "better" — it depends on whether your priority is price predictability, raw success rate on hard targets, or ease of integration. For most developers running moderate-volume scrapes against mainstream sites, ScraperAPI's balance of price and simplicity is exactly why it remains one of the most recommended starting points. 👉 [Compare plans and start your free trial](https://www.scraperapi.com/?fp_ref=coupons)

## Practical Tips for Getting the Most Out of ScraperAPI

If you decide ScraperAPI is the right fit, here's how to avoid the common pitfalls and squeeze maximum value out of your subscription.

**Monitor your credit consumption daily.** ScraperAPI's dashboard provides usage statistics including average latency, domains scraped, and concurrency metrics, but there are no proactive usage alerts — no email or SMS when credits are running low. You have to check manually. Set a calendar reminder during your first month to build intuition for how fast credits burn on your specific targets.

**Start with the free tier to test your target sites.** Use the 1,000 free credits (plus the 7-day trial with 5,000 credits) to test success rates on your specific targets before committing to a paid plan. Document which sites need JavaScript rendering or premium proxies so you can estimate realistic monthly costs with multipliers applied. The dashboard also includes a Domain Multiplier tool and API Playground — use them before scraping at scale.

**Disable premium features unless the target requires them.** ScraperAPI does not auto-enable premium proxies or JavaScript rendering — you must explicitly set `render=true`, `premium=true`, or `ultra_premium=true`. But domain-based pricing is automatic, and anti-bot bypass credits are added automatically when detected. Know this before you run a batch.

**Use structured data endpoints for supported sites.** If you're scraping Amazon or Google, the SDEs save development time even though they cost more credits. For unsupported sites, evaluate whether a custom parser or a no-code tool would be faster and cheaper.

**Know the gotchas.** 404 responses consume credits. Cancelled requests are charged if you cancel before the 70-second processing window. The 10-minute forced caching on difficult targets means potential stale data. Pay-As-You-Go is only available on Scaling and above. Geotargeting beyond US and EU requires the Business plan.

## Which Plan Should You Actually Pick?

This is the question that matters more than the raw price tag, since the "right" plan depends entirely on what you're scraping and how often.

**Pick Hobby ($49/mo) if:** You're running a personal project, a small side hustle, or testing an idea — checking competitor prices on a handful of products, monitoring a few dozen pages, or building a prototype. 100,000 credits sounds like a lot until you remember Amazon costs 5× and Google costs 25×; for plain unprotected pages, though, this genuinely covers a lot of ground. 👉 [Start with Hobby](https://www.scraperapi.com/?fp_ref=coupons)

**Pick Startup ($149/mo) if:** You've outgrown casual scraping and need consistent volume — say, a small SaaS product or an agency running scraping jobs for a handful of clients. 1,000,000 credits with 50 concurrent threads is a meaningful step up, though you're still capped at US/EU geotargeting. 👉 [Get the Startup plan](https://www.scraperapi.com/?fp_ref=coupons)

**Pick Business ($299/mo) if:** You need global geotargeting (not just US/EU), unlimited analytics history, or you're running production-grade infrastructure that other parts of your business depend on. This is the first tier where the jump in concurrent threads (100) starts to matter for larger parallel jobs. 👉 [Get the Business plan](https://www.scraperapi.com/?fp_ref=coupons)

**Pick Scaling and above if:** You're past the "which plan" question and into "how do we keep this predictable at high volume" territory — these tiers add pay-as-you-go overflow billing so you're never hard-capped mid-month, plus priority support starting at Professional. 👉 [Get the Scaling plan](https://www.scraperapi.com/?fp_ref=coupons)

## Is There a ScraperAPI Discount or Promo Code?

There's an automatic 10% discount baked into every plan if you choose annual billing instead of monthly — no code needed, it's applied at checkout. For new users on monthly billing who want to test the waters at a reduced cost, signing up through a current promotional link before subscribing is generally the easiest way to lock in whatever introductory offer is active at the time. Third-party coupon sites list codes like `TECHJURY10` (10% off sitewide) and `CRAFTO25` (30% instant savings on eligible purchases), though these are third-party offers and may expire or have restrictions — always verify at checkout. 👉 [Check current offers and start your free trial](https://www.scraperapi.com/?fp_ref=coupons)

## ScraperAPI Pros and Cons at a Glance

| Pros | Cons |
| --- | --- |
| Strong proxy infrastructure (40M+ IPs, 50+ countries) | Confusing credit multiplier system — combining features costs more than the sum |
| Excellent documentation and easy initial setup (Capterra Ease of Use: 4.9/5) | Credits do not roll over month to month |
| Reliable on Amazon, Google, Zillow, Etsy | 0% success on Instagram, Twitter/X, Booking.com |
| Only charges for successful requests (200/404) | 404 responses do consume credits |
| 18 structured data endpoints with parsed JSON output | Login-required sites explicitly forbidden |
| Available on all plans including Free | Pay-As-You-Go only on Scaling ($475/mo) and above |
| 7-day no-questions-asked refund policy | 10-minute forced cache on difficult targets — stale data risk |
| Active development and consistent growth | Geotargeting beyond US & EU requires Business plan ($299/mo) |
|  | No proactive usage alerts — must manually check dashboard |

## The Bottom Line on This ScraperAPI Review

After all the research, here's where I landed.

ScraperAPI is a solid choice for developer teams scraping high-volume, well-supported targets like Amazon, Google, Walmart, and Zillow. The structured data endpoints are genuinely useful, the proxy infrastructure is large, and the documentation is above average. The credit multiplier system is the biggest risk — if you don't understand how multipliers stack, you will overspend, and the gap between advertised credits and actual requests can be 5× to 75×. Reliability is site-dependent: excellent on e-commerce and real estate, mediocre on job boards and social media, and completely useless on Instagram, Twitter/X, and Booking.com.

The cleanest way to find out which plan fits your actual workload is to just test it. Sign up for the free trial, point it at your real targets, and watch your credit consumption in the dashboard before deciding anything. The 7-day, 5,000-credit trial is enough to run real numbers against your actual scraping mix — not a toy example.

If your scraping target is mostly plain pages without heavy anti-bot protection, the Hobby plan's $49/month genuinely covers a lot of ground for personal projects or early-stage products. The moment Amazon, Google, LinkedIn, or Cloudflare-protected sites enter the picture, run your numbers through the credit table first — the sticker price and the real cost per successful scrape are two different things.

👉 [Start your free ScraperAPI trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

## Frequently Asked Questions

### Is ScraperAPI free?

Yes, ScraperAPI offers a free tier with 1,000 API credits per month and a 7-day trial with 5,000 credits. However, credit multipliers for JavaScript rendering, premium proxies, or high-cost domains mean your real capacity may be far lower than the headline number. On the free tier, ultra-premium proxies are not available.

### How much does ScraperAPI cost per request?

It depends on the feature flags and target domain. A standard request to a simple HTML site costs 1 credit. Amazon costs 5 credits. Google SERP costs 25 credits. LinkedIn costs 30 credits. Adding JavaScript rendering adds 10 credits. Combining ultra-premium proxy with JavaScript rendering costs 75 credits per request. On the Hobby plan, that ranges from $0.00049 per request (standard) to $0.0368 per request (ultra-premium + JS).

### Is ScraperAPI good for scraping Amazon?

Yes. ScraperAPI's Amazon Structured Data endpoint is one of its strongest features, with a 98% success rate in independent benchmarks and comprehensive parsed JSON output (18+ fields). However, each Amazon request costs 5 credits minimum, so costs add up at scale.

### Can ScraperAPI scrape sites that require login?

No. ScraperAPI supports session persistence via the `session_number` parameter, but it explicitly forbids scraping data behind login walls. It cannot handle form filling, two-factor authentication, or complex auth flows.

### Do unused credits roll over?

No. Your credit balance resets at each renewal, so it's worth matching your plan size to your actual monthly usage rather than stockpiling unused credits.

### What happens if I run out of credits mid-month?

On Hobby, Startup, or Business, you can upgrade to the next tier or contact support about a custom arrangement. Scaling, Professional, Advanced, and Enterprise customers can keep scraping via pay-as-you-go at a fixed rate, with an optional spending cap to protect against surprise bills.

### Is there a refund policy?

Yes. ScraperAPI offers a 7-day, no-questions-asked refund if you're not satisfied with the service. Contact support to process it.
