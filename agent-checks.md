# Attribuly Setup Guide: checklist and examples

Guide version: 9936f90d1459

Companion to https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/agent.md?v=9936f90d1459 , which holds the rules. Read that first.

If the last line you can read is not `End of guide: 9936f90d1459`, this file was cut off: say so, and do not answer from sections you could not read.

## references/checks.md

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
| K6 | Klaviyo ReCapture clone timing | Matched triggers, first Time Delay SS = native + 20 to 60 minutes (60 → 80–120), even if K5 passed | Missing value → unknown. Below +20 → flag. Above +60 → note the later send only |
| K7 | Smart Sending in clones and Capture welcome | Off in every message, then K6 rechecked | On → turn off, recently messaged people are skipped |
| O1 | Omnisend source | Intended brand connected | Compare brand aliases |
| O2 | Omnisend routing | Matching saved event and brand, Active and Completed | Review checklist |
| O3 | Omnisend receipt | Matching SS activity for test contact and time | Check destination report |
| F1 | Workflow readiness | Trigger, exclusions, consent and overlap reviewed for target audience | Keep draft |
| F2 | Email sent | Provider send record for correct workflow, test recipient and time | Receipt of event alone insufficient |
| C1 | Capture rules | Saved conditions match intent or documented trial defaults apply | Check trial vs custom |
| C2 | Capture activation | Explicit enabled status or staff confirmation visible for target store | Check first activation |
| C3 | Capture result | Relevant new identification result after activation | Check eligibility and reporting period |

## references/cases.md

# Diagnostic examples (synthetic)

| Observation | Likely distinction | Next discriminating check |
|---|---|---|
| Published theme changed yesterday, sync stopped | Embed settings can vary by theme | Compare the current published theme's App embeds with the old screenshot |
| After finishing Klaviyo flows, merchant asks to configure Google and Meta | Change of target platform | Check Attribuly Sources, explain Destinations for conversion delivery. No audience sync assumed |
| Meta spend visible, ad warnings remain | Imported costs and tagged clicks are separate | Inspect affected ad IDs and redirected landing parameters |
| Google campaign totals only | Performance Max granularity may differ | Confirm campaign type before diagnosing a broken connection |
| Klaviyo SS metric exists but last activity predates setup | Old data cannot establish new delivery | Compare event time, destination and authorized test action |
| Klaviyo native and cloned SS both wait 60 minutes, previews passed | K6 fails independently of K5 | Keep native at 60, change only the first SS wait to 80–120 minutes and recheck |
| Two abandonment emails | Native and SS paths may both send | Compare triggers, timing and Split (K5) before enabling anything else |
| Omnisend destination active but report empty | No eligible identified action or wrong brand | Compare brand, event selection and test time |
| Capture settings saved, no results | First activation may still be pending | Check activation evidence before changing rules |

## Official visual and provider references
Use the relevant illustration as a layout reference only. Interface labels may vary.
- [Meta and Google Sources, Auto tracking and warnings screenshots](https://attribuly.com/resources/help/product-guides/channel-identification/)
- [Shopify app embeds](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/apps)
- [Klaviyo flow path preview](https://help.klaviyo.com/hc/en-us/articles/30325266432539)
- [Google Ads final URLs and tracking templates](https://support.google.com/google-ads/answer/6273460/)
- [Omnisend events and activity](https://support.omnisend.com/en/articles/17456209-integrate-attribuly-with-omnisend)

End of guide: 9936f90d1459
