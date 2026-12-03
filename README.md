# AI chatbot for real estate agents: what it costs, whether your IDX site can run it, and the questions it must hand to a human (full plan comparison)

A real estate chatbot that answers from your own listing pages starts at roughly $24 a month on annual billing, $49 month to month, with 500 AI conversations and three seats (InChat's published entry plan). CloseBot prices the other way: a free plan with 100 messages a month, then paid plans billed by message volume rather than by agent seat, a 7-day trial before the first charge, and no refunds after it.

Three things separate a bot that earns its keep from one you switch off in a month. It answers from your listings and names the page the answer came from. It hands offers and mortgage questions to a person. Your website lets you paste a script tag. Below: CloseBot's plans, the Fair Housing problem that never appears in a demo, and what happens to the bill when your lead volume triples.

> **Short version:** most solo agents and two-to-fifteen-person teams should start on CloseBot's free plan, run their own listing pages through it, and move to a Business plan only once the 100 included messages a month disappear every month. The Agency plan is built for people reselling the bot to clients, and it is the wrong purchase for a buyer team.
> 👉 [Compare CloseBot's Free, Business and Agency plans](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, and why the bill is measured in messages

CloseBot runs three plan types: Free, Business and Agency. Seats aren't the unit. Messages are.

| Plan | Messages included | How you're billed | Who it fits | Link |
| --- | --- | --- | --- | --- |
| Free | 100 messages/month, no cost | $0 base, then $0.08 per message over the cap | Testing the bot on your own listing pages; one-person shops with low volume | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | 500 messages on any paid business plan; you can raise the ceiling | Monthly fee that scales with the ceiling you set; overage at 2× the per-message rate, drawn from a wallet | Teams running their own lead flow, no client re-billing | [See current Business pricing](https://app.closebot.com/a?fpr=li87) |
| Agency | Billed per message at a flat rate (the plans page lists $0.012), which you re-bill to clients | Per-message rate plus wallet top-ups; 7-day Agency trial | Agencies building done-for-you AI services they resell | [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two lines matter more than the table. Business pricing scales with the message ceiling you choose, so the number worth comparing across vendors is cost per message at your volume, not a sticker price. And the per-message fee does not cover your AI provider's token costs: CloseBot V2 requires your own OpenAI or Anthropic API key, billed separately by those companies.

There are no refunds. The 7-day trial on any paid plan is the risk-free window, which means the trial is also the deadline for deciding whether the answers on your own pages are good enough.

## What the bot should answer, and the four questions it should refuse

CloseBot's real estate setup pulls live property details, checks drive times, qualifies intent and books showings onto your calendar. It describes a US property dataset of 100M+ data points, and its own figures put real estate volume at 30,000+ daily messages and 250,000+ appointments booked. Those are vendor numbers, not audited ones, but the shape of the product is clear: qualify, then book, then get out of the way.

The qualifying questions are the same across every serious tool in this category. Buyers get asked area, budget, bedroom count, timeline and whether they're pre-approved. Sellers get asked about the property, the area and when they plan to sell, then routed to a valuation visit. Renters get asked move-in date, rent, occupant count and pets. Landlords get routed to a valuation or a call. HiQBot splits conversations this way before answering anything else, and Chatfuel tags each lead hot, warm or cold off the same answers.

Four topics have to leave the bot:

- **Offers and price negotiation.** Elfsight's own demo has a buyer ask whether $460,000 would be accepted; the bot replies that it can't speak for the sellers and hands the thread to the agent.
- **What the home is worth.** HiQBot books a valuation instead of producing a number, and states plainly that it never predicts prices or calls a property a good investment.
- **Mortgages and contract terms.** Financing and paperwork go to a licensed person, on every plan, in every tool.
- **Whether a listing is still available, when your data doesn't say.** HiQBot's documented behaviour is to tell the client an agent will confirm before the viewing, and a booked viewing never holds the property. That last detail prevents the worst outcome in this category: a buyer who thinks Saturday at 2pm is locked in.

## The compliance gate before you go live

A chatbot speaks for your brokerage, so it inherits your obligations. The federal Fair Housing Act prohibits discrimination on race, color, religion, sex, disability, familial status and national origin, and many states add protected classes on top.

The high-risk questions are the friendly ones. "Is this a safe neighborhood?" and "what kind of people live there?" are where a helpful-sounding answer turns into steering, and a bot trained on your website has no instinct for the line.

Handle it in the instructions. Tell the bot to answer neighborhood questions only with facts from your own pages (commute, amenities, listing details), to point visitors to public sources for crime and school data, and to hand everything else to an agent. Review transcripts in the first weeks, before the phrasing settles into something you'd have to defend. Your broker of record and your state's real estate commission rules apply exactly as they do to any ad you run.

This is where CloseBot's real estate tooling helps if you aim it correctly. Drive times and property specs answer the legitimate version of "what is this area like" with data. They are not a reason to let the bot characterize the people who live there.

## Will it install on your website?

Most agent sites are WordPress with an IDX plugin, Squarespace, Wix, Webflow, or a hosted platform from a real estate website vendor. A chatbot is one script tag, so it goes into a header-and-footer plugin, the theme footer, or the platform's custom code field.

The trap sits in that last option. Some hosted IDX platforms lock custom scripts on their lower plans, so the chatbot you just bought has nowhere to live. Check your plan's script permissions before you pay for anything.

CloseBot installs as a standalone chat widget, which means it can run without touching your CRM. It has native integrations with HubSpot and HighLevel/LeadConnector, an API for custom CRMs, and a webhook for qualified leads if your system isn't on that list.

👉 [Add CloseBot's chat widget to your site](https://app.closebot.com/a?fpr=li87)

## The costs that aren't on the pricing table

Three of them decide whether CloseBot is cheap or expensive for you.

**Your own API key.** V2 requires your own OpenAI or Anthropic credentials, and CloseBot doesn't cover those token costs. A busy conversation with long listing context burns more tokens than a short one, so this line item grows with both volume and verbosity.

**Knowledge library storage.** CloseBot bills on the actual text size you upload, not the file size. Their own comparison: 1MB of text is roughly 1,000 pages.

**Overage.** Free plan messages past 100 cost $0.08 each. Business plans charge 2× the per-message rate once you pass your ceiling, taken from a wallet you top up. Agency plans run on wallets at both ends, yours to CloseBot and your client's to you.

Run the arithmetic on a realistic month. InChat's published example is a three-person buyer team at 240 conversations a month, about half of them outside office hours. On CloseBot's free plan that's 100 included messages plus 140 at $0.08, so **about $11.20 a month** before API costs. The same 240 conversations on InChat's Starter plan cost $24 a month billed yearly, or $49 monthly, with three seats included.

That comparison shows the structural difference rather than a winner. Seat-based pricing stays flat when leads spike and rises when you hire. Message-based pricing tracks conversations, so a viral listing or a paid-ad push shows up on the invoice the same month it shows up in your inbox.

👉 [Start on the free plan and see what 100 messages covers](https://app.closebot.com/a?fpr=li87)

## How CloseBot compares with the tools you'll also be quoted

All figures below are published vendor numbers. None of the performance claims have been independently verified.

| Tool | Entry price | Channels | Where listings come from |
| --- | --- | --- | --- |
| CloseBot | Free plan, 100 messages/month, $0.08 overage; Business and Agency billed by message | Chat widget, plus HubSpot and HighLevel integrations and an API | Its own US property dataset; property tools are US-only, other features work internationally |
| InChat | $24/month billed yearly ($49 monthly) for 500 conversations and 3 seats; Plus $74/month yearly for 2,000 conversations and 10 seats | Website chat and inbox only, no phone or text | Trained on your own site, answers name the source page |
| HiQBot | Not published on the page reviewed; 7-day free trial | Website, WhatsApp, Instagram, Messenger, Telegram, LINE | Spreadsheet, linked Google Sheet or documents; no MLS, IDX or portal sync |
| Chatfuel | Plan-dependent, listed on its pricing page | WhatsApp, Instagram, Facebook, website | Listings and FAQs you supply; built-in CRM plus HubSpot, Sheets, Zapier |
| Elfsight | Plan-based | Website widget | Learns from your site URL in about a minute |

Two differences are worth more than the price column. InChat's own comparison puts it on website chat and inbox only, so if your leads arrive on WhatsApp, it isn't the fit regardless of price. HiQBot covers six channels but doesn't sync with MLS, IDX feeds or portals, which means someone maintains the listing sheet by hand and an out-of-date row becomes a wrong answer.

CloseBot sits closest to the agency and CRM-integration end. Reviewers on G2 describe building a qualification agent once and reusing the logic across verticals, and the plans page is explicit that the Agency tier exists so agencies can white-label and re-bill. A solo agent gets the same conversation engine, but pays for the resale machinery in the pricing structure.

## Which setup fits your situation

**You want evening website answers and nothing else.** Free plan until 100 messages a month stops being enough, then the smallest Business ceiling. Skip the Agency tier entirely.

**Your leads land in WhatsApp or Instagram DMs.** CloseBot's documented entry point is its chat widget; channel-first tools like HiQBot and Chatfuel are built around those inboxes. Confirm channel support on the plan you're buying before you commit.

**You have five or more agents sharing one inbox.** Seat-based plans get expensive per head, message-based plans don't care how many people log in. Check whether the tool charges per seat at all.

**Your listings change weekly and you have no feed.** Fix the listing data before you buy a bot. A chatbot that reads from a stale sheet answers "yes, still available" about a home that closed in March.

**You sell done-for-you AI to agents.** The Agency plan, 7-day trial, per-message rate with your own markup on top.

## Questions buyers actually ask

**Can it tell a buyer whether the seller will take their offer?** No, and you don't want it to. Every credible tool in this category routes offers to a human, because a number from a bot becomes a representation from your brokerage.

**Will it make things up?** It answers from what you feed it. CloseBot builds its knowledge from documents and sites you upload; Elfsight's agent asks you when it hits something it doesn't know rather than guessing. If a listing isn't in the knowledge base, no bot can quote it accurately.

**Does CloseBot sync with my MLS or IDX feed?** Its real estate page describes live property details from its own US dataset and states that the property data tools work specifically within the United States. An MLS or IDX feed connection isn't described, so if listing accuracy depends on your feed, confirm it before you buy.

**What happens to the bill when volume triples?** On the free plan, 100 messages are included and the rest cost $0.08 each, so 600 messages runs about $40 in overage. On a Business plan, messages past your ceiling cost 2× the per-message rate from your wallet. Raising the ceiling before a busy season is cheaper than discovering the overage rate after it.

**Is there a refund?** No. There's a 7-day trial of any paid plan, and a free plan you can stay on indefinitely.

## Before you enter a card number

Match the plan to the job: free plan for a solo agent testing answers on their own listing pages, Business once you're consistently over 100 messages a month, Agency only if you're reselling. Then confirm three things in writing: your website platform allows custom scripts on your current plan, your API key costs are budgeted on top of the message fee, and the trial window is long enough to test the questions your buyers actually ask, not the demo ones.

👉 [Check CloseBot's current plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)
