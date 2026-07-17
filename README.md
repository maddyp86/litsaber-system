# Litsaber: An AI-Native Storefront With a Production Analyst Agent

A live e-commerce system I designed, built, and shipped. A headless Shopify storefront on Next.js, instrumented end to end, feeding a production agent that runs a weekly conversion analysis, proposes tests, and emails a report without a human in the loop.

**Status:** Launched 2026-06-27. `getlitsaber.com` resolves to the new build, WooCommerce retired. The agent runs on schedule now. It is deliberately in establish-baseline mode, so it holds funnel-rate targets in calibration until real traffic sets a floor rather than grading against a number I invented. There is no conversion lift to report yet. The deliverable here is the system and the method, not an outcome I do not have.

---

## What it is, in one paragraph

I replatformed a real hardware brand off WordPress onto a modern headless stack, then treated the site not as a marketing page but as a learning system. The storefront is Next.js on Vercel, commerce runs through the Shopify Storefront API with hosted checkout, and every meaningful interaction is instrumented in PostHog and mirrored into Supabase as a clean SQL surface. On top of that data sits an n8n pipeline that fetches the week, reads its own prior report as memory, hands a structured payload to a Claude reasoning step, writes the new report back, renders a PDF, and delivers it. A separate daily pipeline flags interesting sessions and summarizes them as qualitative evidence the weekly agent reads but never counts.

---

## Build method: one tool per phase

The senior move was not tool fluency, it was matching the tool to the job and knowing where each one stops.

- **Figma** as the source of truth for visual and messaging decisions.
- **Bolt** for the fast Figma-to-Next.js scaffold, then retired as the write path once its sync collisions started costing more than it saved.
- **Claude Code** as the operational write path for integration and the agent layer, working on a `staging` branch, promoted to `main` by pull request.
- **Shopify Storefront API** for commerce, with hosted checkout chosen specifically because Stripe is off-limits for the category and hosted checkout removes a class of compliance and payment risk.
- **PostHog plus Vercel Analytics** for product and performance data.
- **Supabase** as the queryable surface the agent reads directly.
- **n8n** for orchestration.
- **Claude API** as the one reasoning island inside an otherwise deterministic pipeline.

---

## The storefront

Next.js 14, App Router, TypeScript strict mode, Tailwind, deployed on Vercel.

The commerce architecture decision that made the rest tractable was decoupling UI from commerce. Every component talks to a local cart store with a Shopify-shaped interface, never to Shopify directly. The store held mock data through four phases of layout work, then the swap to real Storefront API mutations happened last and in isolation. When it landed I changed only the store's internals and did not touch a single component that reads it.

A few integration decisions that fell out of building it for real:

- **Cart persistence.** I persist only the Shopify cart ID and re-fetch the lines on load. The server cart is the source of truth. Cached local line data only drifts.
- **One source of truth for money.** I had written a client-side pricing module. Once real discounts went into Shopify, the cart returned the discounted total in its own cost field, so I sourced price from Shopify and demoted my module to an optimistic-UI fallback. Two sources of truth for money is a bug waiting to happen.
- **Invariants at the chokepoint.** The product page capped quantity at five but the cart did not, so a back-and-forth path could reach seven at the wrong price. I fixed it at the store action, not the button, with an idempotent set-to-exactly-five update, so every path that adds inventory passes through one cap.
- **Reading the API honestly.** Three different Shopify admin states (draft, zero inventory, unpublished variant) all return the same null from the Storefront API. One branch handles all three, but they are indistinguishable until a second variant exists, so I logged it rather than pretend I could show sold-out versus paused versus discontinued today.

---

## Instrumentation

The rule for the whole layer was that a measurement has to mean what its name says.

PostHog captures the funnel (page view, product view, add to cart, checkout started, checkout completed) plus device and channel context. Events mirror into Supabase so the agent can run arbitrary SQL against a clean schema instead of scraping an analytics UI.

Getting this honest took real debugging, and the debugging discipline is the point:

- A promo and product-view event that "fired, just five minutes late" was not slow, it was broken. A callback registered before PostHog initialized never fired, so it only resolved on a much later flag reload. A five-minute delay on a funnel step is a broken event, because almost no real visitor stays that long. The fix was to initialize before any child component mounts.
- Fixing that exposed a worse problem. On the homepage the buy section is below the fold, so "mounted" was never "seen." I moved the event to fire on first viewport entry. The count will drop when this ships, and that drop is the measurement getting honest.
- A doubled product-view event was not a bad dependency array, it was two correct emitters on one page. The fix was deletion, not another guard. One source of truth, not two guards fighting.

The recurring method underneath all three: when an integration point does not fire, read the artifact that actually landed (the webhook response, the stored row, the real capture timestamps), do not reason about what the code intended.

---

## The production agent

This is the part I am proudest of, and the design choice that defines it is restraint.

I built the weekly analyst as a deterministic spine with the model as one reasoning island, not an agent that orchestrates everything. Every node runs unconditionally and in order. The model writes prose and proposes tests. It never decides whether to save and never types a number into storage. Numbers are the parser's truth. The model owns judgment. An agent that usually generates the report is worse than a pipeline that always does.

**Weekly pipeline:**

```mermaid
flowchart TD
  Cron[Weekly cron, Monday] --> Parse[Parse PostHog tiles]
  Parse --> DateCtx[Date context, Monday week boundary]
  DateCtx --> Targets[Read targets from Supabase]
  Targets --> LastWeek[Read last week's report as memory]
  LastWeek --> Assemble[Assemble structured payload]
  Assemble --> Agent[Claude reasoning island: prose + proposed tests]
  Agent --> Write[Write this week's report to Supabase]
  Write --> PDF[Render PDF]
  PDF --> Email[Founder email]
```

**Daily pipeline (separate):** flag interesting sessions, shape them, upsert to Supabase, summarize each through an MCP-connected step, merge, and mark reviewed. Those summaries feed the weekly report as qualitative evidence, walled off from the numbers on purpose. The funnel and trend tiles stay the canonical measurement. Flagged sessions are texture the agent reads for the why, never a denominator it counts.

Design principles that came out of building it:

- **Name the canonical source when tiles disagree.** Three tiles disagreed on orders. I made revenue the commerce source of truth and told the agent to flag the discrepancy as a tracking artifact in prose rather than average it away or pick silently per run.
- **Pull the artifact before trusting the story about it.** A batch of sessions read converted-true while every summary said abandoned. I pulled the actual event timeline and found the purchase fired server-side about thirty-four seconds after checkout, inside the window but invisible to the recording. So in this data model every real conversion narrates as abandonment. The flag is ground truth. The narrative is a partial view of one browser visit.
- **Refuse to invent the number.** I caught myself about to hardcode a ninety-day target of twenty orders a week while sitting at zero real sales. A target with no basis poisons every grade after it. Inventory targets ground top-down from what we already bought and priced. Funnel rates are the only thing that actually needs a baseline, so those stay in calibration until traffic gives them a floor.

---

## A pattern worth naming: plan-review

The single most transferable habit from this build is that I review the AI builder's written plan the way you would review a pull request, before it writes a line of code. Three real bugs in one plan, six gaps in another, all caught at the paragraph stage. It is far cheaper to fix a paragraph than a commit, and the builder does not defend a plan the way it defends code it has already written.

The corollary showed up when an add-to-cart button stayed live on a variant I had marked unavailable. The builder pasted the file, declared its own code correct, and pointed me at a different function. The bug was one line it had pasted but never quoted back in its analysis. It checked whether the variant existed, not whether it was available for sale. When the tool says its code is correct, the bug is in the line it skipped reading.

---

## What is honest about the current state

The store is live and the agent runs on schedule. Real sales data is still accumulating, targets are in calibration, and the first reports run off launch-week traffic. I am not claiming a conversion result I have not earned yet. The system is the result. As real weeks land, the same pipeline that grades this week against last week is what will produce the outcome story, and that story will be measured the same way it was built, by reading the artifact instead of reasoning about the intent.

---

*Built by Matt Hall. Happy to walk through the live n8n workflow, the Supabase tables, or a real weekly report on a call.*
