# Attribuly Setup Guide: ads and email

Guide version: c8a5a1f6a21b

Companion to https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/agent.md?v=c8a5a1f6a21b , which holds the rules. Read that first.

If the last line you can read is not `End of guide: c8a5a1f6a21b`, this file was cut off: say so, and do not answer from sections you could not read.

## references/ads.md

# Meta / Facebook and Google Ads

## Choose the outcome from the latest question
To connect ad accounts, start with the direct links below. For general ad setup, mention both directions in one sentence and start with the links too. Already connected? Continue from the next missing check. Check each platform separately.
- Spend, click tracking or ROAS → reporting below. Skip outbound setup for reporting alone.
- Send store events back to ad platforms → Destinations below. No Klaviyo segment or Auto tracking prerequisite. For both goals cover both paths.
- Audience lists are a separate request. Do not propose ad creation or ad spend as setup steps.

## Connect ad accounts with direct links

Use this when the customer wants to connect ad platforms. Nothing in this section turns on Auto tracking or Destinations.

1. Ask once which to connect, several allowed: Meta, Google Ads, TikTok, Bing, Pinterest, Snapchat, LinkedIn. Skip this if already named.
2. Before the first link say: at the Attribuly login choose **email** and tick **Keep me signed in for 30 days** (not on a shared computer). Otherwise each link may ask for login again.
3. Send **one link only**, on its own line. Never list all the links or have two open: Attribuly remembers only the last page opened before store selection.

`https://app.attribuly.com/cherry/#/integrations/PLATFORM?autoConnect=true`

Replace PLATFORM with meta, google, tiktok, bing, pinterest, snapchat or linkedin. Send the finished link, never the placeholder.

4. Say what will happen: choose the store to set up (it is normal to be asked each time), then the platform's authorization page opens. The customer signs in, approves and selects the ad account. Never ask for a password or code.
5. Wait for the customer. If they only say it is done, ask whether the page shows connected with the right store and ad account. Send the next link only after they confirm both, in a separate message.

If it lands on the home page, open the same link again. If no authorization page appears after choosing the store, allow pop-ups for app.attribuly.com in the browser or click the connect button on that platform's page. If the link fails, use Connections → Sources. GA4 has no such link or authorization: in Connections → Destinations → GA4 the customer enters a Measurement ID and Measurement Protocol API secret themselves, never in chat. If another tool already sends purchases to that property, do not add it: they would count twice.

After the last one continue with the tracking checks below for each platform. Offer Destinations only if the customer wants events sent back.

## Reporting and click attribution

1. Connect the account with the direct links above. Confirm the correct account appears connected. If absent, check account access with the admin before reconnecting.
2. Check whether ad identifiers are already passed. Auto tracking can edit tracking parameters on active ads. Review existing templates, redirects and third-party trackers with the campaign owner before enabling. Preserve existing UTMs. Some edits may trigger ad review. If the template is managed elsewhere, pause changes and consult the guide.
3. Check All Attribution → Ad tracking warnings after processing. For flagged ads, inspect the tracking parameters and whether redirects strip them. Meta uses an ad ID such as {{ad.id}}, Google Ads uses {creative} where supported. Do not paste one provider's template into another. Check spend for a period with known activity and verify a tagged visit maps to the expected campaign. No warnings alone cannot prove attribution. For ROAS, also check an eligible attributed purchase and corresponding spend. Google Performance Max may lack ad-level detail.

[Channel identification and templates](https://attribuly.com/resources/help/product-guides/channel-identification/) · [Ad tracking limitations](https://support.attribuly.com/en/articles/8554360-ad-tracking-in-attribuly)

## Conversion delivery from Attribuly

First verify both requested sources individually. Inspect Connections → Destinations for an existing route to the same target before adding one. Review current providers, consent and exclusions. Saving can start live delivery and edits take effect immediately. During an audit only inspect. During setup let the merchant approve changes.

### Meta Conversions API
1. Check which tools already send server events to the same Dataset / Pixel, including Shopify Facebook & Instagram. Plan one server-side sender per target before enabling Attribuly. If another is active, pause for a coordinated handover. Do not blindly disable the browser pixel or assume that stopping server delivery removes it.
2. Attribuly → Connections → Destinations → Add destinations → Facebook. Choose Business Manager and Dataset. If missing, check the Facebook source user's business access. Choose intended events including Purchase if applicable. Select “I don't have Meta browser-side pixel” only after confirming none exists. Review exclusions before Save.
3. Check the Facebook row, configuration and View data analysis. In Meta Events Manager compare the same dataset, server event and time against eligible activity. Review browser/server deduplication when both are used. A browser event alone does not verify CAPI.

### Google Ads Conversion Feed
1. Attribuly → Connections → Destinations → Add destinations → Google Ads. Select intended events, then the linked Google Ads client account. If missing, verify Sources authorization. Review order exclusions (tags or channels) before Save.
2. Check the Google row and View data analysis. In Google Ads → Goals → Conversions → Summary inspect the corresponding Attribuly action, diagnostics and activity for an eligible conversion. An action appearing there does not prove receipt. Check Enhanced Conversions separately if flagged.
3. For bidding, review the actual goals used by campaigns and other Purchase imports. Avoid counting the same purchase twice. If adopting Attribuly for Purchase optimization, the Attribuly guide recommends using its action as Primary and equivalent duplicate actions as Secondary. This can change bidding. Do not automatically switch goals or demote unrelated actions.

[Attribuly illustrated setup for both destinations](https://attribuly.com/resources/help/configuration-guides/conversion-feed/) · [Meta destination](https://attribuly.com/resources/help/articles/6859245-meta-facebook-destination-the-server-side-tracking/) · [Google Ads Conversion Feed](https://attribuly.com/resources/help/articles/8276350-google-ads-conversion-feed/) · [Google Ads primary action](https://attribuly.com/resources/help/product-guides/google-ads-primary-action/)

## references/email.md

# Email measurement and delivery

## Only measuring email clicks

Inspect a test link's UTM tags. For Klaviyo follow the UTM section below. For Omnisend use utm_source=omnisend. Preserve other parameters. Check a permitted test click survives redirects and the visit appears under the intended email source in Attribuly. A click doesn't prove purchase attribution. Skip outbound events for this goal.

## Klaviyo UTM settings

One account-level setup serves ordinary campaigns, native flows, ReCapture clones and Capture emails. There is no separate UTM setup for Capture or ReCapture.

**Do this first in every Klaviyo setup**, whether the goal is email attribution, ReCapture or Capture: straight after connecting Klaviyo, before events and flows. Missing UTM does not stop events or emails, so when a customer reports a different fault, fix that fault first and check UTM afterwards.

1. Klaviyo → Settings → Other → UTM tracking. Turn on **Automatically add UTM parameters to links**.
2. Set the rows:

| Parameter | Campaign value | Flow value | |
| --- | --- | --- | --- |
| utm_source | Klaviyo | Klaviyo | Required |
| dm_pid (Add UTM parameter, type the name) | Klaviyo profile id | Klaviyo profile id | Required |
| utm_campaign | Campaign name | Flow name | Recommended. Tick the row |
| utm_medium | Message type | Message type | As in the official screenshot. The text gives no rule |

3. Every **live flow**: each email and SMS needs **Enable UTM Tracking** ticked. Check cloned flows too.
4. Every **campaign**: tick **Include tracking parameters**.
5. If a message uses **Customize tracking parameters**, it must keep both utm_source=klaviyo and dm_pid = Klaviyo profile id.

Confirm: send a **new** email to a test profile, click a link, and check the final address has utm_source=klaviyo and dm_pid. Then find the visit in Attribuly under Email. Emails sent before this setup cannot be tracked afterwards. dm_pid identifies a person: hide its value in screenshots.

Telling results apart: every Klaviyo email shares the source klaviyo, so the flow name in utm_campaign is what separates them. Suggest clear names, e.g. "Abandoned cart - Attribuly SS" and "Capture welcome".

[Klaviyo configuration guide with screenshots](https://attribuly.com/resources/help/configuration-guides/recapture-klaviyo/)

## Sending storefront events

Verify storefront tracking for the chosen platform (on Shopify check the published theme's Attribuly App Embed). Review which existing automations might react before enabling sync. Use only an authorized, identified test profile and a matching action, such as adding an item to cart. Prevent live sends to real shoppers during testing. If isolation isn't possible, use an existing eligible event or pause. Verify each stage separately.

### Klaviyo

Use the words on the Klaviyo screen, in screen order (Person has … · zero times · in the last … · where Flow ID equals …). Do not invent labels such as Metric, Frequency or Time Range. If the customer's screen differs, follow their screen.

1. Sources → Klaviyo → Connect. Review permissions and approve in the correct Klaviyo account. Confirm it appears connected.
2. **UTM first (U2).** Complete the Klaviyo UTM settings above before events, flows or Capture emails. Emails sent earlier cannot be tracked afterwards. If the customer says it is done, confirm the switch, utm_source and dm_pid once, then move on.
3. Connections → Destination → Add destination → Klaviyo. Select the needed server-side events → Next → choose the linked account. Saving can start event delivery. Verify the saved destination and selected events.
4. After an eligible action, check Klaviyo → Analytics → Metrics for the corresponding metric ending in “Attribuly SS”, e.g. Added to Cart - Attribuly SS. Match its activity to the test time. Metrics may first appear after an event. If missing, check account, selected event, embed and test identity before editing flows.
5. **Ask which flows already exist.** Not every merchant has every flow. Ask which of these are live in Klaviyo → Flows: browse abandonment, abandoned cart, abandoned checkout. Work only on those, one at a time. Do not mark the rest as missing. If they have none, build one only if they ask. For each existing flow: clone it into draft (AI can do it: operate.md section 4), change the trigger to the matching SS metric, then do steps 6 to 9.

6. **K6 — first Time Delay.** Leave the native flow unchanged. The clone's first Time Delay, directly below its trigger, should be the native delay **plus 20 to 60 minutes**. Example: native 1 hour → clone 1 h 20 min to 2 hours. Leave a value already in range. Less than 20 minutes extra, or equal to the native delay, must be fixed before launch, because Klaviyo may not have registered the original email yet. More than 60 extra only sends later, but stay well under 1 day (Split window). Do not change later waits or add the extra time twice. If either value is unknown, ask for the trigger and first delay.

7. **K5 — duplicate protection.** Right after that delay add a **Split** and set its path in the order the Klaviyo screen shows:
   - **What someone has done (or not done)**
   - Person has **Received Email** · **zero times** · **in the last** **1** **days**
   - Click the filter icon, then where **Flow ID** **equals** the **original** flow. The list shows it as "ID (flow name)". Some accounts label this field Flow. Never pick the clone.
   - Original also sends SMS: add **AND** the same condition with **Received Text Message**

   Matching people did not get the original, so the clone's messages go in this path. The other path ends. Keep zero times here.
   If the account still has the older **Conditional split**, this also works: Person has [matching native event] · at least once · since starting this flow. There Yes → end, No → continue: the opposite direction.
   Preview one shopper who got the original email and one who did not. If either would double-send, keep the clone in draft. Confirm purchase exclusions and consent before considering launch.

8. **U2 again — the clone.** In the **cloned** flow tick **Enable UTM Tracking** in every email and SMS. Without it their visits and orders may not be credited to this flow. Give the clone its own name so utm_campaign separates it from the native flow. Confirm with a link from a new test email.

9. **K7 — Smart Sending off, then recheck the wait.** In every email of the clone open Settings and clear **Skip recently emailed profiles** (Smart Sending). For SMS turn off **Turn on Smart Sending**. While it is on, anyone messaged recently (default 16 hours for email, 24 for SMS) is skipped and that message is not rescheduled. Leave the original flow as it is. With it off, only the wait and the Split prevent duplicates, so compare the first Time Delay of both flows again (K6) before launch.

[Attribuly Klaviyo setup and deduplication](https://attribuly.com/resources/help/articles/10001282-getting-started-with-klaviyo/)

### Omnisend

1. Connections → Sources → Browse All Sources → Omnisend → Connect now → Connect Omnisend Account. Review access, choose the correct brand and confirm connection.
2. Connections → Destinations → Add destination → Omnisend. Choose the account and events → Save Configuration. Complete the checklist including the published theme embed. Go Live starts forwarding events and can trigger existing workflows. After approval, verify Active and Completed.
3. Check the destination data report and Omnisend → Audience → Contacts → test contact → Contact activity. Expand the matching event, e.g. Added to Cart - Attribuly SS, and compare time and product. Add-to-cart and view events can take a few hours. If still absent, check brand, status, identification, embed and selected event. A segment sync is separate from event sync.
4. For cart, checkout or browse reminders, keep the original automation and make a copy: change its trigger to the matching SS event, wait at least 20 minutes longer than the original (we use 30, in the wait before the automation starts; a **Delay** right after the trigger also follows Attribuly's document), and turn on **Skip contacts who are currently in or have recently completed other automations** with the original selected. There is no Split to add. Cart button and product fields must be changed to the Attribuly event's fields. AI can do this through Omnisend's own connection: https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/omnisend.md?v=d55a4b6d . Preview with event data and test for duplicates before enabling. Event receipt alone does not verify email delivery.

[Omnisend integration and troubleshooting](https://support.omnisend.com/en/articles/17456209-integrate-attribuly-with-omnisend) · [Attribuly Omnisend guide](https://attribuly.com/resources/help/articles/12340792-getting-started-with-omnisend/)

End of guide: c8a5a1f6a21b
