# Email measurement and delivery

## Only measuring email clicks

Inspect a test link's UTM tags. Klaviyo → Settings → Other → UTM tracking, use the linked guide's current template. For Omnisend use utm_source=omnisend. Preserve other parameters. Check a permitted test click survives redirects and the visit appears under the intended email source in Attribuly. A click doesn't prove purchase attribution. Skip outbound events for this goal.

## Sending storefront events

Verify storefront tracking for the chosen platform (on Shopify check the published theme's Attribuly App Embed). Review which existing automations might react before enabling sync. Use only an authorized, identified test profile and a matching action, such as adding an item to cart. Prevent live sends to real shoppers during testing. If isolation isn't possible, use an existing eligible event or pause. Verify each stage separately.

### Klaviyo

1. Sources → Klaviyo → Connect. Review permissions and approve in the correct Klaviyo account. Confirm it appears connected.
2. Connections → Destination → Add destination → Klaviyo. Select the needed server-side events → Next → choose the linked account. Saving can start event delivery. Verify the saved destination and selected events.
3. After an eligible action, check Klaviyo → Analytics → Metrics for the corresponding metric ending in “Attribuly SS”, e.g. Added to Cart - Attribuly SS. Match its activity to the test time. Metrics may first appear after an event. If missing, check account, selected event, embed and test identity before editing flows.
4. For ReCapture, review the existing abandonment flow. If absent, design the base flow first. Clone into draft, change the trigger to the matching SS metric and compare timing before checking the split.

5. **K6 — first Time Delay.** Use the Attribuly customer success team's setup standard for paired Klaviyo flows. Leave the native flow unchanged. Record the native delay, current SS delay and expected SS delay in minutes. The first Time Delay immediately below the cloned trigger must be the corresponding native delay plus 20 to 60 minutes. Any value in that range passes, so do not ask the customer to change it. For a native 1 hour, a clone at 1 hour fails even if both split previews passed. Set the draft clone's first delay to between 1 hour 20 minutes and 2 hours total. If it is already in that range, do not add more. Less than 20 minutes extra must be fixed before launch. More than 60 extra is outside the standard but is not a duplicate risk, the email just goes out later. Do not change later waits. If either duration or trigger pairing is unclear, request a redacted crop of the missing trigger and first delay, or ask for their labels and values. Do not assume a default for a missing delay or convert a scheduled send into a fixed interval. Keep timing unresolved until clarified. Attribute the rule to this team's checklist, not a Klaviyo platform requirement.

6. **K5 — duplicate protection.** Timing alone cannot guarantee deduplication. After that delay add a Conditional Split checking the matching native event at least once since starting this flow. Yes → end without sending. No → continue subject to normal filters. Preview both SS-only and overlapping native/SS cases, including event order. If either would double-send, keep the copy in draft. Confirm purchase exclusions and consent before considering launch.

[Attribuly Klaviyo setup and deduplication](https://attribuly.com/resources/help/articles/10001282-getting-started-with-klaviyo/)

### Omnisend

1. Connections → Sources → Browse All Sources → Omnisend → Connect now → Connect Omnisend Account. Review access, choose the correct brand and confirm connection.
2. Connections → Destinations → Add destination → Omnisend. Choose the account and events → Save Configuration. Complete the checklist including the published theme embed. Go Live starts forwarding events and can trigger existing workflows. After approval, verify Active and Completed.
3. Check the destination data report and Omnisend → Audience → Contacts → test contact → Contact activity. Expand the matching event, e.g. Added to Cart - Attribuly SS, and compare time and product. If absent, check brand, status, identification, embed and selected event. A segment sync is separate from event sync.
4. If building an automation, choose the matching custom event in a draft workflow. Check any native abandonment workflow for overlap and preview with test data before enabling. Event receipt alone does not verify email delivery.

[Omnisend integration and troubleshooting](https://support.omnisend.com/en/articles/17456209-integrate-attribuly-with-omnisend) · [Attribuly Omnisend guide](https://attribuly.com/resources/help/articles/12340792-getting-started-with-omnisend/)
