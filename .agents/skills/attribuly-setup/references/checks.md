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
