# Capture
Capture identifies eligible anonymous visitors. ReCapture for Klaviyo deals with existing profiles and flow triggers. Clarify which outcome matters.

Use the [official illustrated Capture guide](https://attribuly.com/resources/help/configuration-guides/capture/) to confirm current rules. Check trial vs configured strategy. The documented trial uses standard add-to-cart and checkout-start triggers. For guided setup, Capture → Start setup → choose goals → See my recommendation. Review the conditions before any activation. For existing rules inspect Settings → Tracking & Identity → Capture Anonymous Visitors. A saved rule does not prove service activation. The guide calls for contacting Attribuly after first setting conditions for enablement. Prepare a support note when needed.

Verify activation separately from subsequent identification results. An eligible action does not guarantee a match. Never assume permission to send marketing based on identification. Check delivery separately if requested.

If Capture emails will be used in Klaviyo, complete the Klaviyo UTM settings in email.md right after connecting Klaviyo, before building flows. Then ask which flows the merchant already has (browse, cart, checkout, welcome) and work only on those that exist and match the Capture trigger. Use K5 to K7 in email.md for the browse, cart and checkout clones.

Anonymous welcome flow, which invites people to subscribe:
   - Only if they have a welcome flow: clone it. If they have none, mention this flow once as optional and build it only if they want it.
   - Trigger: added to the Attribuly list that Capture syncs to.
   - Profile filters, both needed: **What someone has done (or not done)** → Person has **Placed Order** · **zero times** · **over all time**. AND **If someone is in or not in a list** → Person **is not** in the newsletter or master list.
   - The first email comes directly after the trigger, as in the official setup screenshot. Do not add a Time delay, a Split or any duplicate check before it, and remove any that a cloned flow already has, even though an older best-practice article suggests them.
   - Wording: "Thanks for stopping by", never "Thanks for subscribing". Tick Enable UTM Tracking and turn off Smart Sending (K7).
