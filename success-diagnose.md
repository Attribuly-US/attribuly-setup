# Attribuly Customer Success Assistant: diagnosis and product facts

Guide version: 6f76a54fa8b8

Companion to https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/success.md?v=6f76a54fa8b8 , which holds the rules for answering. Read that first.

If the last line you can read is not `End of guide: 6f76a54fa8b8`, this file was cut off: say so, and do not answer from sections you could not read.

## references/diagnose.md

# Diagnosing data problems

## Six kinds of cause
Work out which one fits before proposing a fix.

| Cause | Typical sign | Quick separator |
|---|---|---|
| Definition | Stable gap, two tools count differently | Do both columns count the same thing, by the same date, under the same model? |
| Timing | Only today/yesterday, or just after connecting | Does a finished period, at least 2 days old, still show it? |
| Setup | One channel, campaign or event is off, or everything since a certain day | Does one real click or test visit show correctly in Live Events? |
| Other platform | Attribuly is fine, the platform's own page has a warning or expired login | Status in Connections → Sources / Destinations, and in the platform |
| Real business change | Shopify orders or ad delivery moved too | Did the store's own total orders move by a similar amount? |
| Attribuly fault | Same account, finished days, time zone and currency all match, and it is still wrong | Several rows or stores affected, duplicates, missing days |

## Order of checks for "the data is wrong"
1. **Total orders.** Compare total purchases in All Attribution with orders in the store admin: same dates, store time zone, days after installation. Allow for exclusion rules (customer/order tags, sales channels).
   - Totals match → order tracking works. The question is about how credit is split or how traffic is recognised.
   - Totals do not match → check installation, exclusions, time zone, then hand over.
2. **One channel in Live Events.** Filter to one channel, today. Do clicks show the right account and campaign names? Wrong or blank → channel identification (setup/channels.md).
3. **Spend.** Same account, finished days, same currency and time zone.
4. **Same model and window** on both sides.
5. **What changed around the start date?** New theme, new ads, edited links, expired login, new exclusion rule, new custom channel, plan change.

A sudden step on one date suggests a change or outage. A slow drift suggests traffic mix or performance. A constant ratio suggests definitions.

## Symptoms

### Attribuly shows fewer (or more) sales than Meta, Google, TikTok or another platform
**Answer "which do I trust" or "did you miss orders" in the first sentence: for budget and comparing channels, use Attribuly.** This holds for every platform: each claims the whole sale if it touched it, so the same order is counted twice. Then give the example, using the platform asked about. Meta also counts people who only viewed an ad (commonly 7-day click + 1-day view). Others have their own rules: check the setting, never assume Meta's. Google conversions may include non-purchases. Attribuly's default linear model splits one order among all non-direct clicks. Example: a $100 order after a Meta click and a Google click. Meta reports $100, Google reports $100, Attribuly gives $50 each. The store received $100, not $200.
- For comparison with a platform's own number: Ads Attribution → Full Credit model, plus the "including view-through" columns for Meta.
- Keep one Attribuly model for all channels. A platform's own trend is still useful for comparing ads inside it.
- There is no official "normal" gap. Do not invent a percentage.
- Health check: compare by campaign. If you can open the dashboard, do this and read Ad tracking warnings yourself before asking for a screenshot. If some campaigns are close and others far apart, setup is generally sound, and the far ones deserve a look at Ad tracking warnings. If **every** campaign is far lower, or a campaign shows spend with zero attributed orders, suspect missing parameters → setup/channels.md.
- Do not say Attribuly is always right or the platform is wrong. If parameters are missing, fix that before trusting the gap. Click models miss view-only influence, so video or awareness campaigns can look too low.

### Differs from Shopify
- Total orders should agree. Shopify's **source** of an order can differ, because it looks at the current session and does not look back at earlier visits.
- Add to cart is higher in Attribuly: Attribuly counts each add-to-cart action, Shopify counts sessions with one. Five items added in one visit = 5 versus 1.
- Orders placed directly in POS or Facebook Shop have no site clicks to follow. They appear under their own channels.

### Differs from GA4
GA4 loses events to blockers and uses its own models and windows. Compare totals first, then the same model. Purchases missing inside GA4 can be a GA4 display setting: Reporting identity → Device-based. Doubled GA4 purchases suggest two tools sending the same events to the same property. Check for another sender before changing anything.

### Too much Direct
Direct means no referrer or tracking parameters were recognised on the journey. Direct only gets credit when nothing else was found. Likely causes, in order:
1. Parameters missing: Auto tracking off, or ads it cannot tag (TikTok Smart+, Snapchat, Pinterest need manual parameters).
2. Email, SMS, influencer or affiliate links without tags.
3. A redirect, landing-page tool or separate domain dropped the parameters, or that page has no Attribuly pixel.
4. Recently installed: earlier clicks were never recorded, so early orders look Direct. This fades as data builds up.
5. Cookies cleared or refused, and real direct visitors. Direct never reaches zero. There is no official normal percentage: judge against the store's own earlier level.

For a **sudden** jump, start with what changed that week (new ads, edited links, new landing page, theme, expired login) rather than this list.

Separator: click one of your own live ads or email links, then look at the final address in the browser. Are dm_… or utm_… parameters still there? Missing → link problem. Present but Live Events still says Direct → hand over with time and page. (Clicking a live ad costs a click. The ad preview link or tagged URL works too, but does not test the ad's own redirect.)

### Unassigned
The visit had UTM parameters that match no channel rule. Look at which source/medium values are in Unassigned, then either correct the links to the standard values or create a custom channel in Settings → Channel group. Custom channels apply to **new** traffic only and are checked top to bottom, so place a specific one above the general one and save the order.

### In the wrong channel
Rules run in priority order. Traffic with both a Google Ads and an Impact/ShareASale mark goes to affiliate, by design. Influencer > ShareASale/Impact > paid ads > others. Affiliate orders missing usually means the network's links lack their marks: look up that network in setup/channels.md. For Awin it is `sv1=affiliate&sv_campaign_id=!!!id!!!`, which only the Awin contact can change, and it works for later visits only. Visits with utm_source=shop_app go to Shopify Shop.

### No conversions / no data after connecting
Three questions: connected when, looking at which dates, and has a tagged click happened since?
- Attribuly cannot recover visits or email clicks from before installation or before links were tagged. Set the start date after setup.
- Email: at least one email must have been **sent** after UTM setup, with tracking on in every live flow and campaign.
- Ad spend also missing: allow time for the first sync, then check the account still shows connected in Sources.
- Spend present, names missing: names have not synced yet. Refresh later.
- Spend present, no orders attributed: parameters. Without the ad ID, an order cannot be tied to that ad's cost.

### Spend differs from the ad platform
1. Exclude today and yesterday. Sync is roughly every 30 minutes, but one official page says Google can take up to 24 hours.
2. Match account, currency and time zone. Check that every ad account in use is connected.
3. In All Attribution broken down by campaign, only campaigns **with conversions** are listed, so visible rows can add up to less than total spend. Compare in Ads Attribution at account level.
4. Still different on finished days → treat as a possible Attribuly sync fault. Hand over with account alias, dates and both amounts. Do not ask the customer to reconnect repeatedly.

### ROAS or revenue suddenly dropped
First ask whether the **store's own** orders dropped over the same days.
- Store orders dropped too → likely business: compare spend, clicks, CTR, conversion rate, product stock, promotion ending. Use Compare to in Attribution and Product Analytics.
- Store orders steady, attributed revenue dropped or moved to Direct/Unassigned → tracking. Look for new ads without parameters, an expired login, a theme change or edited links.
- Only recent days look low → timing. Customers may still buy within the window. Attribuly's docs call ROAS most accurate for data at least 30 days old. For week-on-week, compare two finished weeks of equal length under the same model, leave out the last two days, and treat the newer week as provisional.
- Model, window or filter changed → compare again with the same settings.

### Numbers disagree between Attribuly pages
Different pages count differently on purpose (data.md, "Which report answers what"). Common cases:
- Web Analytics credits every source on the path with the full order, so channel rows add up to more than the total.
- Product Analytics uses last click. All Attribution defaults to linear.
- Segment revenue is those customers' all-time revenue and does not show which channel caused it. Capture revenue counts orders after an email was identified and an ad or email was clicked.
- Decimal order counts come from linear or position models sharing one order.

### Live Events is empty or an event is missing
Everything missing → installation (setup/start.md): right store, Shopify app embed, SHOPLINE custom pixel connected, consent refused, wrong domain. Only checkout steps missing → plan and platform limits (product.md). Only form or sign-up events missing → App embed is required. Only one page type missing → external landing page or subdomain without the pixel.

### Conversions sent to Meta / Google look wrong
- **Doubled in Meta:** two server senders to one dataset, usually Shopify Facebook & Instagram plus Attribuly. Keep one server sender. Also, Events Manager's total adds Browser and Conversions API events. Open View details before concluding there are duplicates.
- **Google total conversion value too high:** more than one Purchase action set as Primary.
- **Destination shows Error:** Google authorisation or Facebook token expired. Reconnect with an account that has access.
- **"Enhanced conversions not configured":** enable it and accept customer data terms in Google Ads, then edit the Attribuly destination.
- **Pixel Helper shows nothing:** it cannot detect a pixel installed through Shopify custom pixels. Check activity in Events Manager instead.
- Sending conversions improves the platform's signals. It does not make the two reports equal.

### Where to see ReCapture and Capture revenue
Attribuly left menu → **Shopper Identification**:
- **Recapture**: revenue from the ReCapture flows.
- **Capture**: revenue from Capture.

Send customers here first when they ask what a flow or Capture brought in. Do not add the two figures together or to Email channel revenue: the documentation does not say whether they overlap. If a customer needs the exact counting rule for the Recapture figure, say it is not documented and ask support.

### ReCapture shows no or little revenue
Look in Shopper Identification → Recapture. Follow the chain and stop at the first break: event received in the email tool ("… Attribuly SS" activity) → a **cloned** flow uses that trigger → flow is live → shoppers pass the duplicate filter → emails sent → clicks carry UTM → orders. "Flow not configured" means the cloned flow step is missing. The Recapture page's Action Center lists blocking issues as P0. For Cartsee or Omnisend figures on that page, reconnect the source once if it was connected before 2026-08-22. Few recipients can be correct: the clone should only reach people the email tool missed.

### Customers receive two emails
The native and Attribuly flows both sent. Priority: recommend pausing the cloned flow until the split and wait time are checked (setup/email.md K5, K6), because real shoppers are affected.

### Capture shows zero or low numbers
Look in Shopper Identification → Capture.
1. Date: the Capture page's default "last 7 days" does **not include today**. Pick today. This explains zeros only on the first day. The Capture page is live, Segments update once a day.
2. Activation: first-time use needs Attribuly to enable the service after conditions are saved.
3. Audience: documentation says only shoppers in the **US** are identified. Mostly non-US traffic means low results by design.
4. Conditions: only visitors meeting the trigger count, and existing customers and email traffic are skipped by default.
5. Allowance used up with overage switched off → identification pauses.
Compare Recognition Attempts with Recognition Rate: zero attempts on a day with traffic → probably not activated, or no visitor met the trigger. The customer cannot confirm activation alone, so ask support. Few attempts → trigger or traffic. Many attempts, low rate → match limits.

### Audience synced to Meta / Google is much smaller than the segment
Segment size includes anonymous visitors, and platforms match only part of a list (Attribuly's guide cites 30–60%). The rate can only apply to people with contact details, so first find how many members have an email. Example: 30,000 members, 2,500 with email → about 750–1,500 matched. Meta needs at least 100 profiles. "Inactive" is a preset RFM segment: bought long ago and rarely. If the gap is far beyond that, check that the destination was really created and saved, and allow for the daily segment update.

### Daily report email missing
Check spam first and the notification setting, then hand over with the missing dates. If the email arrives but channels are missing, hand over directly.

## When it is probably Attribuly
Hand over without more homework when finished days still differ after account, currency and time zone match; amounts are exactly doubled; whole days or channels vanish; Live Events misreads a click whose final address has correct parameters; or a page fails to load. Say plainly: "这看起来不像是您的设置问题，需要我们团队查后台。"

## references/product.md

# Product facts

Plans and prices change. Check the live [pricing page](https://attribuly.com/zh-CN/pricing/) or the customer's Billing page before quoting anything. Facts below were read on 2026-12-22.

## What each part does
- **Attribution**: which marketing brought each order.
- **Destinations (conversion feed)**: sends store events from Attribuly's server to Meta, Google, TikTok, GA4, Klaviyo and others. **Sources** brings data in. Customers often mix these up.
- **ReCapture**: recognises shoppers the email tool **already has a profile for** but failed to recognise, and sends their actions so abandonment flows trigger.
- **Capture**: finds an email for eligible **anonymous** visitors. Documentation says **US shoppers only**: tell customers with mostly non-US traffic before they set up or pay. These people did not subscribe, so messages should not say "thanks for subscribing".
- **Post-Purchase Survey**: asks buyers how they first heard of the brand.
- **MCP**: lets ChatGPT, Codex, Claude Desktop and similar read the store's Attribuly data. Server URL https://data.api.attribuly.com/mcp, OAuth sign-in, read-only, customer picks the store. Order details may contain names and emails. Listed under Enterprise. [Connection guide](https://attribuly.com/zh-CN/product/mcp/)
- **Ally Chat** was retired in December 2026. Point to MCP instead. The Ally Email Agent is a separate product.

## Plans
- Pro and Enterprise are priced by the store's last-12-month GMV band. The monthly fee shows on Billing before confirming. 7-day trial of Pro features.
- Listed as Enterprise: ReCapture, MCP, Web Analytics, Product Analytics, Full Impact AI and custom models, AppLovin, BigQuery/Looker, raw data API, page-level permissions.
- Listed as Pro and up: multi-touch attribution, survey, all destinations except one free Google Ads destination, audience sync.
- Capture is a separate subscription with a monthly email allowance and can be bought on its own, with up to 7 days' trial. Older help text saying "Enterprise only, 600 credits per email" is outdated.
- **Capture overage** is on by default since 2026-11-13 unless the customer had turned it off: $0.30 per extra email. Turn off in Billing → Capture. Identification then pauses when the allowance is used. Mention this whenever a customer asks about unexpected Capture charges.
- History kept: pricing page lists 3 months / 1 year / 2 years for Free / Pro / Enterprise. An older help page has different figures. Check with support before relying on it.

A missing menu can mean plan limits **or** member permissions. Check avatar → My Permissions first. A 403 page means permissions.

## Checkout events
Contact, address and shipping steps need Shopify Plus. For checkout start and payment info the documentation conflicts: older help and the pricing page say Plus only, the GA4 guide says all Shopify plans. Tell the customer it is uncertain, look at Live Events for the store, and confirm with support. Payment info is not recorded for Shop Pay or PayPal express. Purchases are tracked on every plan's store.

## Changes that surprise people
- **Uninstalling** stops collection, and behaviour data is deleted within 48 hours. Export first. Short links still redirect. Cancelling without uninstalling keeps the data, with free features only.
- **Downgrading** stops server-side delivery to Meta/Google, disables short and influencer links above the free limit and stops ad automation. Contact support to downgrade.
- **Editing parameters on live Meta ads** can restart learning. Official pages describe it as unlikely (one cites about 5% for the Fix button), not impossible. For new ads, set parameters at creation. [Lower-risk method](https://attribuly.com/zh-CN/resources/help/product-guides/meta-ads-avoid-relearning/)
- **Sending conversions to Impact, Awin or ShareASale** can increase commissions paid, because more orders are reported.
- **Refunds:** decided by the Attribuly team, case by case. Do not say yes or no. Help the customer write the request and send it to support.

## Frequent how-to
- Exclude wholesale or test orders: Settings → exclusion list, by customer tag, order tag or sales channel. Applies to later orders.
- Exclude a referring site such as a payment page: referral exclusion list, same rule.
- Members: Settings → Members → Invite, then an administrator approves the pending person.
- Compare periods: Compare to in the date picker of Attribution. Product Analytics has its own Compare.
- Several stores: one organisation per store. Main site and country subdomains as one journey: cross-site reporting, Enterprise, enabled by support, no backfill.
- Affiliate connection asks for Transportation Identifier: long number = Order ID, short number = Order Number, mixed characters = Order Name.
- Custom short-link domain: one per store. DNS can take 1–2 hours to verify. Use the values shown in Settings → Custom domain.

End of guide: 6f76a54fa8b8
