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
