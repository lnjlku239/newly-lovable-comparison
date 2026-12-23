# Newly vs Lovable: Pricing, Credits, Native Apps, and Which Builder Fits What You're Making

Both tools start at $25 a month, and both promise an app from a plain-language prompt. For most of 2026 the choice between them was genuinely simple: Lovable built web apps, Newly built native iOS and Android apps, and you picked based on where your users live. Then on December 17, 2026, Lovable announced that it can now build native mobile apps too — five days ago as I write this.

That announcement reshuffles the old comparison, but it doesn't dissolve it. The two tools are still built around different jobs, their credit systems work differently, and the real cost of a finished app can diverge a lot from the sticker price. This article walks through everything you'd check on both pricing pages, how each credit system behaves when you actually build, and where each tool genuinely wins — including the cases where the honest answer is "not this one."

## Newly's plans: every tier, price, and the link to buy

Newly sells one product, Newly Apex, in seven sizes. The features are identical on every tier — Newly Agent, iOS and Android builds, publishing to TestFlight, the App Store and Google Play, app landing pages and domains, and human chat support. Only the monthly credit allowance changes. Every plan works out to 4 credits per dollar, or 25 cents a credit.

| Plan | Credits / month | Monthly | Yearly (20% off) | Buy |
| --- | --- | --- | --- | --- |
| Apex 100 | 100 | $25 | $240 | [Start Apex 100](https://newly.app/?ref=li1t) |
| Apex 200 | 200 | $50 | $480 | [Start Apex 200](https://newly.app/?ref=li1t) |
| Apex 400 | 400 | $100 | $960 | [Start Apex 400](https://newly.app/?ref=li1t) |
| Apex 800 | 800 | $200 | $1,920 | [Start Apex 800](https://newly.app/?ref=li1t) |
| Apex 1,600 | 1,600 | $400 | $3,840 | [Start Apex 1,600](https://newly.app/?ref=li1t) |
| Apex 3,200 | 3,200 | $800 | $7,680 | [Start Apex 3,200](https://newly.app/?ref=li1t) |
| Apex 6,400 | 6,400 | $1,600 | $15,360 | [Start Apex 6,400](https://newly.app/?ref=li1t) |

The yearly column is worth a second look. Annual billing on Newly is 20% cheaper than paying monthly, which puts the entry tier at $240 a year — about $20 a month, or 20 cents a credit. All tier features are the same, so the only question is how much you expect the agent to build.

Things the table doesn't show, but you should know before you buy:

- **There is no free plan and no trial.** A new Newly account starts with 0 credits, and you can't create a project or message the agent until your balance is positive. Newly sometimes sends gift links that claim one free month of the $25 plan with no card required, but you can't summon one on demand — a gift only works on an account without a plan and expires 30 days after it's created.
- **Plan credits don't roll over.** Unused credits expire at the end of each monthly cycle. If you buy 100 a month and use 60, the 40 are gone.
- **Top-ups exist, but cost more per credit.** One-time purchases run from $5.80 (for $5 of credit, 20 credits at about 29 cents each) up to $2,900 (for $2,500 of credit), last 12 months, and get spent only after your plan credits. Top-up credits currently cost about 16% more than plan credits.
- **Refunds aren't mentioned anywhere in Newly's billing docs.** Buy the smallest tier that plausibly fits your first build, not the one that flatters your ambitions.
- **Apple's and Google's developer accounts are separate and paid by you.** So are domains and connected services. Newly's $25 gets you the building; the $99/year Apple Developer Program membership is yours to cover.

If you already know you want a native store app and don't want to write Swift or Kotlin, 👉 [Newly's signup takes a couple of minutes](https://newly.app/?ref=li1t), and the entry tier covers most first builds.

## What each tool actually builds

**Lovable** is, at heart, a full-stack web app builder. You describe an app in chat and it writes the frontend, backend, database, and sign-in as real code — React, TypeScript, Tailwind — running on Lovable Cloud. It connects to GitHub, GitLab, or Bitbucket on every plan, integrates with Supabase, Stripe, Slack, Notion, HubSpot, Figma, and Airtable, and supports custom MCP servers. It has dedicated Mac, Windows, iPhone, and Android apps for building from anywhere. Historically, publishing meant deploying to a web URL; until December 17, its own docs pointed people to a progressive web app or an out-of-Lovable Capacitor wrapper if they wanted the stores.

**Newly** was purpose-built for the other half of that problem. It writes a React Native and Expo project in TypeScript — one codebase that compiles to real native code for iOS and Android, not a webview. While the agent works, the app streams into your browser on native iOS and Android cloud simulators. For shipping: iOS builds happen on a cloud Mac and get uploaded to TestFlight from a chat card, Android gives you a standalone APK download or a push to Google Play internal testing. You submit for review yourself in App Store Connect. On the backend side, you can plug in a Supabase project you already own — including one built with Lovable — or use Newly Backend, which Newly hosts and which currently doesn't burn credits.

The practical difference for a non-developer: with Newly, you never need a Mac, Xcode, or a certificate signing tutorial to get a build onto TestFlight. Apple's review process — the store listing, screenshots, privacy disclosures, test accounts for reviewers — still lands in your lap in both tools, but the build-and-upload plumbing is handled for you.

## How Newly's credits actually behave

This is where the real cost lives, so it deserves more than a pricing line.

Newly switched to effort-based billing on September 15, 2026: credits follow the work the agent does, not the number of messages. A quick question can cost a fraction of a credit; the first build of a new app can use dozens. Newly's FAQ carries the only published estimates — simple apps 10–30 credits, feature-rich apps 50–100, very complex apps 200+ — but those are guidance, not quotes, and there's no setting to cap spending or any per-message cost history to reconstruct where credits went. Treat your first project as a calibration exercise: start a small build, watch what it consumes, then size your plan.

The counterweight is what **doesn't** cost credits. Previews, cloud simulator time, native builds, TestFlight uploads, Newly Backend hosting, and undo/restore are all free. So the expensive part is agent reasoning and code-writing, not the loop of looking at what it made and asking for changes — which is where credit-hungry builders tend to bleed people dry.

One candid note from early independent coverage: a detailed third-party review scored Newly 3.7/5, praising the conventional React Native and Expo code (any React Native developer can pick it up), the agent checking its own work in a simulator, and the diff and version history — while reporting that an APK build took far longer than advertised and that the agent fabricated inflated star ratings in a test app. The same reviewer noted credit limits can constrain long iteration cycles, and that store submission, device testing, and security review remain your job. None of that is disqualifying, but go in expecting to supervise, not to fire and forget.

## Lovable's pricing, and what its free plan gets you

Lovable runs freemium. The free tier is real but tight: 5 build credits a day, capped at 30 a month, plus monthly grants of 20 Cloud credits and 4 AI credits. You get unlimited collaborators and up to 5 lovable.app domains, but no custom domains, no code editing, and the Lovable badge stays on. One Build message can cost several credits, so 30 a month runs out fast — it's a trial by another name, not a free tier you can ship from.

Paid plans:

- **Pro — $25/month, or $250/year** (the yearly toggle is labeled "2 months free," which works out to about $21 a month). 100 credits a month at entry, with tiers up to 10,000. Adds credit rollovers, top-ups, custom domains, code editing, and badge removal.
- **Business — $50/month, $500/year.** Same 100-credit entry allowance — you're paying twice as much for SSO, role-based access, internal publishing, a security center, and the Lovable API, not for more credits.
- **Education — 50% off Pro** for verified students and teachers, $12.50/month for up to 12 months, once per person.
- **Enterprise — custom pricing.**

Like Newly, Lovable meters Build messages by task complexity, so you can't know in advance how far 100 credits go. Plan mode, where you talk through an idea before anything gets built, costs 1 credit per message.

## Lovable's new mobile feature: what it changes and what it doesn't

Here's the part most comparisons written before last week get wrong. On December 17, 2026, Lovable announced native iOS and Android app building, available across all of its subscription plans. It's built on Expo and React Native — the same stack Newly uses — and covers prompt-based creation of an app and its backend, testing on your own phone, and the app store submission steps, including signing certificates, store listings, and privacy information. You can turn an existing Lovable web app into a native app, paste reviewer feedback back into the chat to fix flagged issues, and Lovable flags store requirements as you build. Building a native app uses regular credits, and through the end of December, adding a first mobile app is free (up to 20 credits, once per account).

That's a genuine addition, and if you have a Lovable web app you want in the stores, it's now the most direct path. But some caution is warranted. The feature is five days old. Lovable's own docs, as of December 9, described no built-in way to package a project for the stores — the new announcement changes that, but the workflow hasn't accumulated the track record of a tool that has been doing cloud-Mac builds, TestFlight uploads, and APK generation all year. TechCrunch also flagged the flip side of any prompt-to-App-Store tool: a flood of low-effort submissions could slow review times for everyone.

Newly's counter-argument is maturity and economics, not existence. Its pipeline has been running since well before Lovable's announcement, its pricing page publishes a monthly and yearly figure for every tier, and previews, simulator time, and builds don't touch your credit balance at all. On Lovable, native building draws from the same credits as everything else.

## Where each one wins

**Pick Lovable if** you're building a web app — that's still its core, and it's the strongest full-stack web builder in this class, with a richer integration catalog (Stripe, Figma, Airtable, MCP servers), real team features on Business, dedicated desktop and mobile apps for building, a free tier to start on, a student discount, and a 4.8 rating across roughly 2,200 App Store reviews. Its native app feature makes it a credible option if you already have a Lovable web project and want it on the stores. For a web-first product, Newly is simply the wrong end of the category — its own docs are upfront that the mobile version of a web app is a separate project.

**Pick Newly if** what you're making is, specifically, a native iOS or Android app, and you don't write code. You get a tool designed around that single job: cloud simulators streaming the build into your browser, TestFlight uploads without owning a Mac, APK downloads on demand, a hosted backend that's currently free of credit costs, human chat support on every tier, and code you genuinely own — a full React Native and Expo project you can export as a ZIP or sync to GitHub and keep developing in any editor. The entry tier at $240 a year also undercuts Lovable Pro's $250, and the flat 25 cents per credit makes budgeting simpler than a plan where one heavy message can quietly eat a day's allowance.

## Quick answers to the questions that come up right before buying

**Does Newly have a free trial?** No. A new account starts at zero credits, and you need a positive balance before the agent will build anything. The cheapest way in is the $25 entry tier or a yearly plan at $240.

**Do I need a Mac or Xcode for iOS?** No. Newly builds your iOS app on a cloud Mac and uploads it to TestFlight, so Windows and Linux users work fine. You do need a paid Apple Developer Program membership, and you click the final "submit for review" yourself in App Store Connect.

**Can I connect the Supabase database from my Lovable project?** Yes, if you own the Supabase project. Connect it from a chat card or Integrations, and the agent deploys database changes and Edge Functions to it. Apps with no backend get Newly Backend, hosted by Newly.

**Can I leave with my code?** Yes. Download the full project — app, configuration, assets, backend code — as a ZIP from project settings, or keep a GitHub repository in sync. It's standard React Native, so any mobile developer can continue it.

**How many credits will my app actually take?** Newly's own guidance says simple apps run 10–30 credits, feature-rich ones 50–100, and complex ones 200+. A first build can easily consume dozens, so the 100-credit tier covers one solid app or a few iterations of one — not a whole portfolio.

## The short version

If your app belongs in a browser, use Lovable and skip the rest of this page. If your app belongs on the App Store or Google Play and you're not a developer, Newly is the tool that was built for exactly that from day one — proven pipeline, code you own, and the cheapest credible annual price in the pair. Start on Apex 100, calibrate your credit burn on a real build, and upgrade only when the agent earns it: 👉 [start building with Newly](https://newly.app/?ref=li1t).

One transparency note, since it's the right thing to say: the links above are affiliate links, and I earn a commission if you subscribe through them. It doesn't change a number in this article, and the refund caveat stands regardless of where you buy — size your first plan conservatively.
