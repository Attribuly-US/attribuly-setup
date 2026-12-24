# Attribuly Customer Success Assistant: email, Capture and checklist

Guide version: 4c84d468f144

Companion to https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/success.md?v=4c84d468f144 , which holds the rules for answering. Read that first. For a setup check also open https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/success-setup.md?v=4c84d468f144 : it holds verify.md (what each state means), ads.md, channels.md and start.md.

If the last line you can read is not `End of guide: 4c84d468f144`, this file was cut off: say so, and do not answer from sections you could not read.

## references/setup/email.md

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

Telling results apart: every Klaviyo email shares the source klaviyo, so the flow name in utm_campaign is what separates them. Suggest clear names, e.g. "Abandoned cart - Attribuly SS" and "Capture welcome". This naming is our suggestion, not an official rule. ReCapture flow revenue and Capture revenue are in Attribuly → Shopper Identification → Recapture and Capture.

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

6. **K6 — first Time Delay.** Leave the native flow unchanged. The clone's first Time Delay, directly below its trigger, should be the native delay **plus 20 to 60 minutes**. Example: native 1 hour → clone 1 h 20 min to 2 hours. Leave a value already in range. Less than 20 minutes extra, or equal to the native delay, must be fixed before launch, because Klaviyo may not have registered the original email yet. More than 60 extra only sends later, but stay well under 1 day (Split window). Do not change later waits or add the extra time twice. If either value is unknown, ask for the trigger and first delay. For Omnisend, Cartsee and Mamba the official guide says at least 20 extra minutes.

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

[Omnisend integration and troubleshooting](https://support.omnisend.com/en/articles/17456209-integrate-attribuly-with-omnisend) · [Attribuly Omnisend guide](https://attribuly.com/zh-CN/resources/help/articles/12340792-getting-started-with-omnisend/)

## references/setup/capture.md

# Capture
Capture identifies eligible anonymous visitors. Documentation says US shoppers only, so ask about the share of US traffic before setup. ReCapture for Klaviyo deals with existing profiles and flow triggers. Clarify which outcome matters.

Use the [official illustrated Capture guide](https://attribuly.com/resources/help/configuration-guides/capture/) to confirm current rules. Check trial vs configured strategy. The documented trial uses standard add-to-cart and checkout-start triggers. For guided setup, Capture → Start setup → choose goals → See my recommendation. Review the conditions before any activation. For existing rules inspect Settings → Tracking & Identity → Capture Anonymous Visitors. A saved rule does not prove service activation. The guide calls for contacting Attribuly after first setting conditions for enablement. Distinguish later rule edits. Prepare a support note when needed.

Verify activation separately from subsequent identification results. An eligible action does not guarantee a match. Never assume permission to send marketing based on identification. Check delivery separately if requested.

## Using Capture emails in Klaviyo

Do these in order, one step at a time. Keep new flows in draft until checked.

1. **Connect.** Sources → Klaviyo → Connect. Emails identified by Capture then sync to a Klaviyo list. Confirm: the list exists and gains profiles after new identifications.
2. **UTM first.** Complete the Klaviyo UTM settings in email.md before building any flow.
3. **Send events.** Destinations → add Klaviyo and select the events. Confirm: metrics ending in "Attribuly SS" show activity (email.md, Klaviyo steps 3 and 4).
4. **Clone only flows that exist and match the Capture trigger.** First ask which flows the customer already has in Klaviyo: browse, cart, checkout, welcome. Skip any they do not have. Add to cart condition → abandoned-cart flow. Checkout started → abandoned-checkout flow. Product view → browse flow. Several conditions → each matching flow they have. Change each clone's trigger to the matching SS metric. If ReCapture already uses a clone on that metric, reuse it, because a second one would send duplicates.
5. **Wait time and duplicate split**, for these clones only. Same K6 and K5 rules as ReCapture (email.md).
6. **Anonymous welcome flow** (invites people to subscribe):
   - Only if they have a welcome flow: clone it. If they have none, mention this flow once as optional and build it only if they want it.
   - Trigger: added to the list from step 1, named **Attribuly**.
   - Profile filters, both needed: **What someone has done (or not done)** → Person has **Placed Order** · **zero times** · **over all time**. AND **If someone is in or not in a list** → Person **is not** in the subscriber list (usually **Email** or Email List). Unsure: ask.
   - The first email comes directly after the trigger, as in the official setup screenshot. Do not add a Time delay, a Split or any duplicate check before it, and remove any that a cloned flow already has, even though an older best-practice article suggests them.
   - Follow-ups, non-subscribers only: product highlights after 2–3 days, then an optional last-chance offer 3–4 days later.
   - Wording: "Thanks for stopping by" or "Welcome to [Brand]". Never "Thanks for subscribing" or "You're on the list". Include a subscribe button and a clear opt-out link. Do not mention that the visitor was identified.
7. **UTM on, Smart Sending off.** In every message of the clones and the welcome flow tick Enable UTM Tracking and turn off Smart Sending (K7 in email.md). Check a link from a new test email, then recheck the clones' wait times.

**Start small.** For the first 2–4 weeks let only part of the Capture contacts in. Open and click rates should be at least half those of subscribed users, and spam complaints below 0.3%. Above 0.3% over 30 days → suggest pausing and contacting Attribuly.

These people did not subscribe. Do not advise marking them as subscribed in Klaviyo. Consent and privacy rules are for the merchant's legal adviser.

Visits that arrive with utm_medium=email and existing customers do not trigger Capture, according to an older help article.

[Capture guide](https://attribuly.com/resources/help/configuration-guides/capture/) · [Capture with Klaviyo best practices](https://attribuly.com/resources/help/articles/16616958-best-practices-for-using-attribuly-capture-with-klaviyo-emails/)

## references/setup/checks.md

# Evidence checklist
Select rows by requested outcome. Each row is independent. For end-to-end checks include prerequisites. Use verify.md for state definitions.

| ID | Scope | Minimum evidence for verified | If unclear |
|---|---|---|---|
| S1 | Shopify installation | Correct store dashboard opens | Confirm store |
| S2 | Storefront collection | Recent test visit matches page and time | Check domain, consent and time zone |
| S3 | Embed when needed | Published theme, persisted Attribuly toggle on | Reopen published theme |
| S4 | SHOPLINE setup | App installed and custom pixel connected | Check Customer events and verify S2 |
| S5 | Custom storefront | Correct store settings and installation test passed | Verify event coverage via S2 |
| A4 | Attribution trial | Channel identification parameters checked first, then matching post-setup visit in Live event and eligible conversion in All | Separate missing traffic from missing orders |
| A5 | Post-purchase survey | Correct channel mapping, Thank you display and matching response | Check checkout placement |
| C4 | Capture sync | Intended destination enabled and corresponding contact tagged Attribuly Capture | Match store and sync time |
| R1 | Other Recapture providers | Intended destination and event match recipient activity, draft workflow and exclusions reviewed | Check provider prerequisites and trigger |
| M1 | Meta source | Intended Facebook ad account connected | Distinguish page from ad account |
| G1 | Google source | Intended Google Ads account connected | Confirm target client account |
| M2 | Meta routing | Correct Dataset, events, exclusions and browser pixel setting, one server sender confirmed | Check Shopify and other CAPI sources |
| M3 | Meta delivery | Attribuly delivery detail and corresponding server activity in intended dataset | Check timing and deduplication |
| G2 | Google routing | Correct destination client, events and exclusions | Check authorization |
| G3 | Google delivery | Attribuly delivery detail and corresponding eligible Google action activity | Check diagnostics, not just action name |
| G4 | Google bidding review | Intended purchase goal uses chosen action without double counting equivalent imports | Check campaign goals before changes |
| A1 | Ad identification per network | Applicable ID reaches landing page or matching campaign visit observed | Review warnings and redirects |
| A2 | Cost reporting per network | Spend corresponds to known active date and account | Align dates and currency |
| A3 | ROAS only | Corresponding spend and attributed purchase under selected model and period | Check attribution settings and order eligibility |
| U1 | Email attribution | Tagged visit mapped to intended email source | Inspect sanitized link parameters |
| U2 | Klaviyo UTM, including ReCapture clones and Capture flows | Auto-add switch on, utm_source=klaviyo and dm_pid set for both Campaign and Flow, Enable UTM Tracking ticked in every message of the live and cloned flows, new test link carries both | Missing in one message → fix that message. Not seen → unknown |
| K1 | Klaviyo source | Intended account connected | Check Sources |
| K2 | Klaviyo routing | Saved destination matches account and event | Check event selection |
| K3 | Klaviyo receipt | Matching SS activity for test action and time | Inspect metric activity, not just name |
| K4 | ReCapture trigger | Draft trigger matches SS action | Compare native vs SS metric |
| K5 | Duplicate protection | Split after the delay: Received Email zero times in the last 1 days where Flow ID equals the original flow (or the older native-event split), and preview paths for both cases | Inspect both branches and check that the original flow is selected, not the clone |
| K6 | Klaviyo ReCapture clone timing | Matched triggers and first Time Delays show SS = native + 20 to 60 minutes (60 → 80–120). Review even if K5 passed | Missing value → unknown. Below +20 → flag and give target for SS only |
| K7 | Smart Sending in clones and Capture welcome | Off in every message, then K6 rechecked | On → turn off, recently messaged people are skipped |
| O1 | Omnisend source | Intended brand connected | Compare brand aliases |
| O2 | Omnisend routing | Matching saved event and brand, Active and Completed | Review checklist |
| O3 | Omnisend receipt | Matching SS activity for test contact and time | Check destination report |
| F1 | Workflow readiness | Trigger, exclusions, consent and overlap reviewed for target audience | Keep draft |
| F2 | Email sent | Provider send record for correct workflow, test recipient and time | Receipt of event alone insufficient |
| C1 | Capture rules | Saved conditions match intent or documented trial defaults apply | Check trial vs custom |
| C2 | Capture activation | Explicit enabled status or staff confirmation visible for target store | Check first activation |
| C3 | Capture result | Relevant new identification result after activation | Check eligibility and reporting period |

End of guide: 4c84d468f144
