# Pharma Disclaimers

> This feature is available only to eligible pharmaceutical advertisers in the United States and requires prior approval from Snap. Please contact your Snap Sales representative to learn more about eligibility and how to enable this feature.

Use `pharma_disclaimers` to add up to three disclosure links to a pharmaceutical ad creative. This field is separate from [`offer_disclaimer_id`](/marketing-api/Ads-API/offer-disclaimers.md).

## Eligibility and access[​**](#eligibility-and-access "Copy to clipboard")

* The initial integration covers Stories and Spotlight with `WEB_VIEW` creatives, including individual `WEB_VIEW` creatives used as Story Ad children. Configure each child's disclosures on that child.
* Use a US-billed ad account and US-only targeting. Dynamic Product Ads aren't supported. Validate the ad and its placement as well as the creative: a successful creative write doesn't prove the ad can serve.
* Contact your Snap representative to enable pharma disclaimers for the advertiser's ad account or organization. A partner integration writes to that account with [delegated OAuth access](/marketing-api/Ads-API/authentication.md). Each advertiser needs its own eligibility, even when it uses an OAuth app shared with other advertisers.

Confirm [Commercials](/marketing-api/Ads-API/commercials.md) support separately with Snap. [Sponsored Snaps](#sponsored-snaps) require separate enablement.

## Create, update, and read a creative[​**](#create-update-and-read-a-creative "Copy to clipboard")

Include `pharma_disclaimers` in the `creatives` array of `POST /v1/adaccounts/{ad_account_id}/creatives`. If the creative is eligible for [Sponsored Snaps](#sponsored-snaps) and the Chat Feed CTA should open a disclosure, choose that disclosure first and set its `usage` to `CTA_DESTINATION`. Set `usage` to `STANDARD` for the other entries. If the CTA should keep its usual destination, use `STANDARD` for every entry.

The following example uses `STANDARD` for a Stories or Spotlight creative. Replace the uppercase placeholders and example URLs with values for your account. See [Creatives](/marketing-api/Ads-API/creatives.md#create-a-snap-ad-with-web-view-attachment) for the other creative attributes.

```
{
  "creatives": [
    {
      "name": "Pharma creative example",
      "ad_account_id": "AD_ACCOUNT_ID",
      "type": "WEB_VIEW",
      "ad_product": "SNAP_AD",
      "shareable": true,
      "brand_name": "Example Pharma",
      "headline": "Example headline",
      "call_to_action": "VIEW",
      "top_snap_media_id": "MEDIA_ID",
      "profile_properties": { "profile_id": "PROFILE_ID" },
      "web_view_properties": { "url": "https://example.com/brand" },
      "pharma_disclaimers": [
        {
          "disclaimer_type": "PRESCRIBING_INFORMATION",
          "disclaimer_url": "https://example.com/prescribing-information",
          "usage": "STANDARD"
        },
        {
          "disclaimer_type": "MEDICATION_GUIDE",
          "disclaimer_url": "https://example.com/medication-guide",
          "usage": "STANDARD"
        }
      ]
    }
  ]
}
```

| Field             | Values                                                                                                                                                                                                               |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `disclaimer_type` | Required. `PRESCRIBING_INFORMATION`, `MEDICATION_GUIDE`, `PATIENT_INFORMATION`, or `IMPORTANT_SAFETY_INFORMATION`.                                                                                                   |
| `disclaimer_url`  | Required. Supply a nonblank URL for the document that matches the disclaimer type.                                                                                                                                   |
| `usage`           | `CTA_DESTINATION` makes this disclosure URL the Chat Feed CTA destination for an eligible Sponsored Snap. `STANDARD` makes it a disclosure link only. With no saved selection, omitted usage defaults to `STANDARD`. |

To update, send the full creative, including its `id` and the complete intended disclaimer list, to `PUT /v1/adaccounts/{ad_account_id}/creatives`. Send `"pharma_disclaimers": []` to remove the links from a creative that has no selected destination. If there's already a `CTA_DESTINATION` entry, follow the update rules below.

Use `GET /v1/creatives/{creative_id}` to compare the saved disclaimer types, URLs, and usage values with the request. An omitted or null legacy `usage` means `STANDARD` when reading.

## Sponsored Snaps[​**](#sponsored-snaps "Copy to clipboard")

Use the following contract only after Snap confirms Sponsored Snaps support for your ad account and environment. Use a non-AI `WEB_VIEW` creative. Don't combine pharma disclaimers with the `AI_CHATBOT` response setting. Confirm placement eligibility with Snap before using automatic placements.

* To open a disclosure from the Chat Feed CTA, set `usage` to `CTA_DESTINATION` on that disclaimer. The CTA uses its `disclaimer_url`; select at most one disclaimer per creative. Keep `web_view_properties.url` set to the ordinary website destination for the attachment inside the conversation.
* Set `usage` to `STANDARD` on all other disclaimers. If every entry is `STANDARD`, the Chat Feed CTA keeps its usual destination.
* On updates to a creative with a selection, send the full list with explicit `usage` for every entry. To remove the selection, first set every entry to `STANDARD` and confirm the saved state. To remove the disclosures entirely, then send an empty list. Omitting usage or sending an empty list while a selection exists can fail validation.

For example, add this field to the `WEB_VIEW` creative above to use the prescribing information URL as the Chat Feed CTA destination:

```
{
  "pharma_disclaimers": [
    {
      "disclaimer_type": "PRESCRIBING_INFORMATION",
      "disclaimer_url": "https://example.com/prescribing-information",
      "usage": "CTA_DESTINATION"
    },
    {
      "disclaimer_type": "MEDICATION_GUIDE",
      "disclaimer_url": "https://example.com/medication-guide",
      "usage": "STANDARD"
    }
  ]
}
```

## Validation errors[​**](#validation-errors "Copy to clipboard")

Creative writes check creative type, disclaimer fields, count, and pharma eligibility. Billing, targeting, and ad placement checks also apply when validating the associated ad.

| Code     | Error message                                                                                                                                                                                                                                                                                                                        | What to check                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| `E39671` | pharma\_disclaimers requires the pharma\_ads<!-- -->:enabled<!-- --> feature for this account.                                                                                                                                                                                                                                       | Confirm the advertiser has pharma access.                                               |
| `E39672` | pharma\_disclaimers must contain between 1 and 3 entries.                                                                                                                                                                                                                                                                            | Send at most three entries.                                                             |
| `E39673` | Each pharma disclaimer must have a recognized, non-null disclaimer\_type and a non-blank disclaimer\_url.                                                                                                                                                                                                                            | Provide a recognized type and a nonblank URL for every entry.                           |
| `E39674` | pharma\_disclaimers is only supported on WEB\_VIEW creatives.                                                                                                                                                                                                                                                                        | Use a supported creative type (`WEB_VIEW`).                                             |
| `E39675` | pharma\_disclaimers requires the ad squad to target only the United States.                                                                                                                                                                                                                                                          | Verify US billing and US-only targeting.                                                |
| `E39676` | pharma\_disclaimers is not supported for chat ads or DPA creatives.                                                                                                                                                                                                                                                                  | Remove unsupported DPA or Chat configurations.                                          |
| `E39725` | At most one pharma disclaimer may set usage to CTA\_DESTINATION.                                                                                                                                                                                                                                                                     | Select at most one CTA destination per creative.                                        |
| `E39726` | This creative has a pharma disclaimer selected as its Chat Feed destination, but the request does not state how to handle that selection. Send the full intended pharma\_disclaimers list with usage on every entry to keep or explicitly clear the selection; after clearing it, retry an empty list to disable pharma disclaimers. | Read the saved selection and retry with the full list and explicit usage on each entry. |
| `E39727` | pharma\_disclaimers requires the pharma\_ads<!-- -->:chat\_feed\_enabled<!-- --> feature for this account when a disclaimer is selected as the Chat Feed destination.                                                                                                                                                                | Confirm Sponsored Snaps pharma enablement before using `CTA_DESTINATION`.               |
| `E39728` | pharma\_disclaimers is not supported with the AI\_CHATBOT response interaction setting.                                                                                                                                                                                                                                              | Remove the `AI_CHATBOT` response setting from the pharma creative.                      |
| `E39729` | pharma\_disclaimers\[].usage must be STANDARD or CTA\_DESTINATION.                                                                                                                                                                                                                                                                   | Send a recognized `usage` value.                                                        |

The `E39676` message refers to Chat ads generally. Sponsored Snaps require separate enablement; contact your Snap Sales representative to confirm eligibility.
