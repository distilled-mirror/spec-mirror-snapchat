# Ad Squads

An Ad Squad is owned by a *Campaign* and contains one or more *Ads*.

### Attributes[​**](#attributes "Copy to clipboard")

| Attribute                                  | Description                                                                                                                                                                                                                                                                                                              | Required                                                              | Possible Values                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| campaign\_id                               | Campaign ID                                                                                                                                                                                                                                                                                                              | R                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| bid\_micro                                 | Max Bid (micro-currency)                                                                                                                                                                                                                                                                                                 | R                                                                     | bid\_micro is currency specific see [Currency Specific bids](#Currency-specific-bids) for Mininum/Maximum value                                                                                                                                                                                                                                                  |
| billing\_event                             | Billing Event                                                                                                                                                                                                                                                                                                            | R                                                                     | IMPRESSION                                                                                                                                                                                                                                                                                                                                                       |
| brand\_safety\_config                      | Brand Safety Inventory Filter                                                                                                                                                                                                                                                                                            | O                                                                     | See [Brand Safety Config section](#Brand-safety-config)                                                                                                                                                                                                                                                                                                          |
| child\_ad\_type                            | Indicates what Ad `type` the Ad Squad uses, if not set this value will be set automatically once an Ad has been added under the Ad Squad, at that point the attribute becomes immutable                                                                                                                                  | O                                                                     | SNAP\_AD, LONGFORM\_VIDEO, APP\_INSTALL, REMOTE\_WEBPAGE, DEEP\_LINK, STORY, AD\_TO\_LENS, AD\_TO\_CALL, AD\_TO\_MESSAGE, FILTER, LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, LENS\_LONGFORM\_VIDEO, COLLECTION                                                                                                                                 |
| forced\_view\_setting                      | This value indicates whether the Ad Squad Contains Creatives that can serve as a [Commercial](/marketing-api/Ads-API/commercials.md), the value can be FULL\_DURATION or SIX\_SECONDS, the Creatives within the Ad Squad can be freely mixed and does not need to match the Ad Squad value of forced\_view\_eligibility. | O                                                                     | FULL\_DURATION, SIX\_SECONDS, NONE                                                                                                                                                                                                                                                                                                                               |
| daily\_budget\_micro                       | Daily Budget (micro-currency)                                                                                                                                                                                                                                                                                            | one of daily\_budget\_micro or lifetime\_budget\_micro must be set    | Minimum value 5000000 across all supported currencies                                                                                                                                                                                                                                                                                                            |
| lifetime\_budget\_micro                    | Lifetime budget (micro-currency)                                                                                                                                                                                                                                                                                         | one of lifetime\_budget\_micro or daily\_budget\_micro must be set    |                                                                                                                                                                                                                                                                                                                                                                  |
| end\_time                                  | End time                                                                                                                                                                                                                                                                                                                 | O                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| name                                       | Ad Squad name<br />**max length: 375 characters**                                                                                                                                                                                                                                                                        | R                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| optimization\_goal                         | Optimization Goal                                                                                                                                                                                                                                                                                                        | R                                                                     | IMPRESSIONS, SWIPES, APP\_INSTALLS, VIDEO\_VIEWS, VIDEO\_VIEWS\_15\_SEC, USES, STORY\_OPENS, PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, LANDING\_PAGE\_VIEW, LEAD\_FORM\_SUBMISSIONS, PIXEL\_PURCHASE, PIXEL\_SIGNUP, APP\_ADD\_TO\_CART, APP\_PURCHASE, APP\_SIGNUP, see [Squad Optimization Goals](/marketing-api/Ads-API/ad-squads.md#squad-optimization-goals) |
| conversion\_window                         | Delivery optimisation window                                                                                                                                                                                                                                                                                             | O                                                                     | SWIPE\_28DAY\_VIEW\_1DAY (default), SWIPE\_7DAY , see [Delivery Optimization Windows](#optimization-goal-and-conversion-window-combinations)                                                                                                                                                                                                                     |
| placement\_v2                              | Placement                                                                                                                                                                                                                                                                                                                | R                                                                     | Json object containing advanced placement options See [placement\_v2](#placement-v2)                                                                                                                                                                                                                                                                             |
| start\_time                                | Start time                                                                                                                                                                                                                                                                                                               | O                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| status                                     | Ad Squad status                                                                                                                                                                                                                                                                                                          | O                                                                     | ACTIVE, PAUSED                                                                                                                                                                                                                                                                                                                                                   |
| story\_ad\_creative\_type                  | Indicates the type of Creative used in Dynamic Story Ads, required when using Dynamic Story Ads                                                                                                                                                                                                                          | O                                                                     | APP\_INSTALL, WEB\_VIEW, DEEP\_LINK                                                                                                                                                                                                                                                                                                                              |
| targeting                                  | Targeting spec                                                                                                                                                                                                                                                                                                           | R                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| type                                       | Ad Squad Type                                                                                                                                                                                                                                                                                                            | R                                                                     | SNAP\_ADS, LENS, FILTER                                                                                                                                                                                                                                                                                                                                          |
| cap\_and\_exclusion\_config                | The frequency cap and exclusion spec                                                                                                                                                                                                                                                                                     | O                                                                     | If this is set and the Ad Squad is inside of an Auction campaign, [Multi-format Delivery](#multi-format-delivery) cannot be used and all ads in the ad squad must be of the same ad type. Read the [specifications for frequency caps](#frequency-cap-spec)                                                                                                      |
| ad\_scheduling\_config                     | The schedule for running ads                                                                                                                                                                                                                                                                                             | O                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| bid\_strategy                              | Bidding strategy for this Ad Squad                                                                                                                                                                                                                                                                                       | R                                                                     | AUTO\_BID, LOWEST\_COST\_WITH\_MAX\_BID, MIN\_ROAS\*, TARGET\_COST, see [bid\_strategy](/marketing-api/Ads-API/ad-squads.md#bid-strategy)                                                                                                                                                                                                                        |
| roas\_value\_micro\*                       | The desired ROAS used with the MIN\_ROAS BidStrategy                                                                                                                                                                                                                                                                     | R if BidStrategy = MIN\_ROAS                                          | Minimum value 10000 , Maximum value 100000000                                                                                                                                                                                                                                                                                                                    |
| pixel\_id                                  | Pixel to be associated with the Ad Squad                                                                                                                                                                                                                                                                                 | O                                                                     |                                                                                                                                                                                                                                                                                                                                                                  |
| measurement\_provider\_names               | approved measurement provider                                                                                                                                                                                                                                                                                            | O                                                                     | DOUBLEVERIFY                                                                                                                                                                                                                                                                                                                                                     |
| reach\_and\_frequency\_status\*\*          | Status of the reach and frequency booking                                                                                                                                                                                                                                                                                | R                                                                     | Must be set to PENDING which automatically updates to ACTIVE or FAILED after booking                                                                                                                                                                                                                                                                             |
| delivery\_constraint                       | Type of delivery                                                                                                                                                                                                                                                                                                         | R                                                                     | DAILY\_BUDGET (when using daily\_budget\_micro), LIFETIME\_BUDGET (when using lifetime\_budget\_micro), REACH\_AND\_FREQUENCY\*\*                                                                                                                                                                                                                                |
| reach\_goal\*\*                            | Reach goal as specified in the Forecasting request                                                                                                                                                                                                                                                                       | R                                                                     | Must match the value in the forecasting request                                                                                                                                                                                                                                                                                                                  |
| impression\_goal\*\*                       | Reach goal as specified in the Forecasting request                                                                                                                                                                                                                                                                       | R                                                                     | Must match the value in the forecasting request                                                                                                                                                                                                                                                                                                                  |
| pacing\_type                               | Type of pacing                                                                                                                                                                                                                                                                                                           | O                                                                     | STANDARD (default), ACCELERATED                                                                                                                                                                                                                                                                                                                                  |
| delivery\_status                           | Delivery status                                                                                                                                                                                                                                                                                                          | Read-only                                                             | See [Delivery status](/marketing-api/Ads-API/delivery-status.md)                                                                                                                                                                                                                                                                                                 |
| event\_sources                             | Snap App Id to be associated with the Ad Squad                                                                                                                                                                                                                                                                           | O/Required when using [SKAdnetwork enrollment](#skadnetwork-tracking) | Availble for Optimization Goals APP\_REENGAGE\_OPEN / APP\_REENGAGE\_PURCHASE and Dynamic Product Ads when using APP\_INSTALL / DEEP\_LINK                                                                                                                                                                                                                       |
| skadnetwork\_properties.status             | SKAdnetwork enrollment status                                                                                                                                                                                                                                                                                            | Read-only                                                             | ENROLLED, NEVER\_ENROLLED, WITHDRAWN                                                                                                                                                                                                                                                                                                                             |
| deleted                                    | Indicates whether the entity has been deleted or not, only shown when using the parameter `read_deleted_entities`                                                                                                                                                                                                        | Read-only                                                             | true                                                                                                                                                                                                                                                                                                                                                             |
| separated\_types                           | Indicates if a targeting spec type has been separated into the new "[targeting\_spec](/marketing-api/Ads-API/targeting.md#targeting-specs---greater-than-500-rows)" entity.                                                                                                                                              | Read-only                                                             | "separated\_types": \["GEO"]                                                                                                                                                                                                                                                                                                                                     |
| campaign\_budget\_optimization\_properties | This attribute can only be used when the Campaign is using Smart Budgets .                                                                                                                                                                                                                                               | O                                                                     | See [Smart Budgets](/marketing-api/Ads-API/campaigns.md#smart-budgets)                                                                                                                                                                                                                                                                                           |

\* The MIN\_ROAS bid\_strategy value and `roas_value_micro` were deprecated on 10 February 2025

\*\* See [Reach And Frequency](/marketing-api/Ads-API/reach-and-frequency.md)

## Brand Safety Config[​**](#brand-safety-config "Copy to clipboard")

| Attribute             | Description                                                                     | Required | Possible values                                                                  |
| --------------------- | ------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------- |
| brand\_safety\_config | Defines where ads are placed among Snapchat content. This attribute is mutable. | Optional | `“inventory_option”:”FULL_INVENTORY”` , `“inventory_option”:”LIMITED_INVENTORY”` |

### Validations - placement\_v2[​**](#validations---placement_v2 "Copy to clipboard")

The brand\_safety\_config is applied as per the below table.

| Brand safety availability           | placement\_v2.snapchat\_positions | placement\_v2.config | placement\_v2.platforms | Snap Ads Manager placement naming                     |
| ----------------------------------- | --------------------------------- | -------------------- | ----------------------- | ----------------------------------------------------- |
| FULL\_INVENTORY, LIMITED\_INVENTORY | PUBLIC\_STORIES\_INSTREAM         | custom               | snapchat                | Within content - Creator Stories                      |
| FULL\_INVENTORY, LIMITED\_INVENTORY | INTERSTITIAL\_CONTENT             | custom               | snapchat                | Between content - Publisher and Creator stories       |
| FULL\_INVENTORY, LIMITED\_INVENTORY | INTERSTITIAL\_SPOTLIGHT           | custom               | snapchat                | Between content - Spotlight                           |
| FULL\_INVENTORY                     | INTERSTITIAL\_USER                | custom               | snapchat                | Between content - User Stories                        |
| FULL\_INVENTORY                     | INSTREAM                          | custom               | snapchat                | Within content - Publisher stories                    |
| FULL\_INVENTORY                     | FEED                              | custom               | snapchat                | Discover Feed                                         |
| FULL\_INVENTORY                     | CAMERA                            | custom               | snapchat                | Camera                                                |
| FULL\_INVENTORY, LIMITED\_INVENTORY | -                                 | automatic            | -                       | Automatic placement - Runs ads across all of Snapchat |

### Behaviour - Brand Safety Config[​**](#behaviour---brand-safety-config "Copy to clipboard")

| Scenario                                       | Value                                                           | Behaviour                                                                                                                                             |
| ---------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| inventory\_option is set to FULL\_INVENTORY    | `brand_safety_config:{“inventory_option”: “FULL_INVENTORY”}`    | Shows ads near any Snapchat content to maximise reach. Content still adheres to Snap's Community Guidelines and content moderation rules.             |
| inventory\_option is set to LIMITED\_INVENTORY | `brand_safety_config:{“inventory_option”: “LIMITED_INVENTORY”}` | Shows ads near content that has passed additional moderation filters. This may decrease reach and increase costs. Only available for Creator stories. |
| inventory\_option is not defined on creation   | -                                                               | Same as FULL\_INVENTORY                                                                                                                               |

### Example request[​**](#example-request "Copy to clipboard")

This request creates an Ad Squad with `brand_safety_config:{“inventory_option”: “LIMITED_INVENTORY”}`

```
cURL -X POST \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    -H 'Content-Type: application/json' \
    'https://adsapi.snapchat.com/v1/campaigns/127c9fa9-8059-4a45-b81a-59125053b740/adsquads' \
    -D '{
  "adsquads": [
    {
      "name": "Badger Tunneling Campaign with Brand Safety LIMITED",
      "status": "ACTIVE",
      "campaign_id": "127c9fa9-8059-4a45-b81a-59125053b740",
      "type": "SNAP_ADS",
      "targeting": {
        "regulated_content": false,
        "demographics": [
          {
            "min_age": "18"
          }
        ],
        "geos": [
          {
            "country_code": "us"
          }
        ]
      },
      "targeting_reach_status": "VALID",
      "placement_v2": {
        "config": "AUTOMATIC"
      },
      "billing_event": "IMPRESSION",
      "bid_micro": 20000,
      "auto_bid": false,
      "target_bid": false,
      "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
      "lifetime_budget_micro": 100000000000,
      "start_time": "2023-11-28T14:35:55.000Z",
      "end_time": "2024-02-22T14:35:55.000Z",
      "optimization_goal": "IMPRESSIONS",
      "pixel_id": "7eda10b7-a5fe-4ac6-80f4-417e68d748fb",
      "pacing_type": "STANDARD",
      "brand_safety_config": {
        	"inventory_option": "LIMITED_INVENTORY"
       }
    }
  ]
}
```

Show more▼

**Example response**

```
{
    "request_status": "SUCCESS",
    "request_id": "fd5a9158-3408-4ee2-8441-44db3b841418",
    "adsquads": [
        {
            "sub_request_status": "SUCCESS",
            "adsquad": {
                "id": "d6317370-b7ef-4a16-9a9b-a194260e728d",
                "updated_at": "2024-09-12T10:19:59.008Z",
                "created_at": "2024-09-12T10:19:59.008Z",
                "name": "Badger Tunneling Campaign with Brand Safety LIMITED",
                "status": "ACTIVE",
                "campaign_id": "127c9fa9-8059-4a45-b81a-59125053b740",
                "type": "SNAP_ADS",
                "targeting": {
                    "regulated_content": false,
                    "demographics": [
                        {
                            "min_age": "18"
                        }
                    ],
                    "geos": [
                        {
                            "country_code": "us"
                        }
                    ],
                    "enable_targeting_expansion": true,
                    "auto_expansion_options": {
                        "interest_expansion_option": {
                            "enabled": true
                        },
                        "custom_audience_expansion_option": {
                            "enabled": true
                        }
                    }
                },
                "targeting_reach_status": "VALID",
                "placement_v2": {
                    "config": "AUTOMATIC"
                },
                "billing_event": "IMPRESSION",
                "bid_micro": 20000,
                "auto_bid": false,
                "target_bid": false,
                "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
                "lifetime_budget_micro": 100000000000,
                "start_time": "2023-11-28T14:35:55.000Z",
                "end_time": "2024-02-22T14:35:55.000Z",
                "optimization_goal": "IMPRESSIONS",
                "pixel_id": "7eda10b7-a5fe-4ac6-80f4-417e68d748fb",
                "delivery_constraint": "LIFETIME_BUDGET",
                "pacing_type": "STANDARD",
                "creation_state": "PUBLISHED",
                "delivery_status": [
                    "INVALID_END_TIME",
                    "INVALID_EFFECTIVE_INVALID"
                ],
                "skadnetwork_properties": {
                    "status": "NEVER_ENROLLED"
                },
                "brand_safety_config": {
                    "inventory_option": "LIMITED_INVENTORY"
                }
            }
        }
    ]
}
```

Show more▼

## Currency specific bids[​**](#currency-specific-bids "Copy to clipboard")

The minimum/maximum value of `bid_micro` is determined by the `currency` attribute which is set on the Ad Account entity. All values listed are in [micro-currency](/marketing-api/Ads-API/monetary-values.md).

| ISO code | Currency           | Minimum (micro-currency) | Maximum (micro-currency) |
| -------- | ------------------ | ------------------------ | ------------------------ |
| AED      | UAE Dirham         | 10,000                   | 500,000,000              |
| AUD      | Australian Dollar  | 10,000                   | 100,000,000              |
| BAM      | Bosnian Mark       | 10,000                   | 100,000,000              |
| CAD      | Canadian Dollar    | 10,000                   | 100,000,000              |
| CHF      | Swiss Franc        | 10,000                   | 100,000,000              |
| CNY      | Chinese Yuan       | 10,000                   | 500,000,000              |
| DKK      | Danish Krone       | 10,000                   | 500,000,000              |
| EUR      | Euro               | 10,000                   | 100,000,000              |
| GBP      | Pound Sterling     | 10,000                   | 100,000,000              |
| HKD      | Hong Kong Dollar   | 10,000                   | 500,000,000              |
| ILS      | Israeli New Shekel | 10,000                   | 500,000,000              |
| INR      | Indian Rupee       | 10,000                   | 500,000,000              |
| KWD      | Kuwaiti Dinar      | 10,000                   | 100,000,000              |
| NOK      | Norwegian Krone    | 10,000                   | 500,000,000              |
| QAR      | Qatari Rial        | 10,000                   | 500,000,000              |
| SAR      | Saudi Riyal        | 10,000                   | 500,000,000              |
| SEK      | Swedish Krona      | 10,000                   | 500,000,000              |
| USD      | US Dollar          | 10,000                   | 500,000,000              |

## Multi-Format Delivery[​**](#multi-format-delivery "Copy to clipboard")

It is possible to combine Ads of different types in the same Ad Squad with some restrictions.

* They must have the same Goal-based Bidding optimization goal.
* Dynamic Product Ads cannot be mixed with non-dynamic ad types.
* Commercials cannot mixed with non-commercial ads.
* Commercials using `forced_view_eligibility` with the value `FULL_DURATION` or `SIX_SECONDS` can mix in the same Ad Squad.
* Lens ads cannot be mixed with non-lens ad types.
* [SKAdNetwork enrolled](#skadnetwork-tracking) Ad Squads support multi-format delivery.
* Ad Squads that contain ads of multiple formats do not support frequency capping using the [`cap_and_exclusion_config`](#frequency-cap-spec) property if they are inside of Auction campaigns.

The rules governing Multi-Format Delivery are described further in the following sections.

### Eligible Ad Squad Optimization Goals[​**](#eligible-ad-squad-optimization-goals "Copy to clipboard")

If you use one of the following Goal-based Bidding optimization goals, you will be able to put multiple types of ads in an Ad Squad.

* `IMPRESSIONS`
* `SWIPES`
* `APP_INSTALLS`
* `PIXEL_PURCHASE`
* `PIXEL_SIGNUP`
* `APP_PURCHASE`
* `APP_REENGAGE_OPEN`
* `APP_REENGAGE_PURCHASE`

### Supported Ad Combinations[​**](#supported-ad-combinations "Copy to clipboard")

The following table shows which ad types can be combined in the same Ad Squad.

| Ad Name                                        | Ad Type                                                                                                                        | Supports Multi-Format Delivery? | Notes                                                                                                                                                                                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Snap Ads (attachment), Story Ad, Collection Ad | SNAP\_AD, APP\_INSTALL, REMOTE\_WEBPAGE, DEEP\_LINK, AD\_TO\_LENS, AD\_TO\_CALL, AD\_TO\_MESSAGE, LEAD\_GEN, STORY, COLLECTION | YES                             | Snap Ads with different attachment types, Story Ads and Collection Ads can be mixed in the same Ad Squad.<br /><br />Story Ads run in between stories (no thumbnail) when targeted at `INTERSTITIAL_USER` or `INTERSTITIAL_CONTENT`  |
| Dynamic Snap Ad                                | SNAP\_AD, STORY, COLLECTION                                                                                                    | YES                             | Dynamic Product Ads can be mixed with each other, cannot be mixed with non-dynamic Ad types.<br /><br />DPA Ad are Creatives with `render_type` DYNAMIC                                                                              |
| Commercial                                     | SNAP\_AD, REMOTE\_WEBPAGE, AD\_TO\_LENS                                                                                        | YES                             | Commercials can be mixed with each other, cannot be mixed with non-commercials.<br /><br />Commercials are Creatives with `forced_view_eligibility` set to `FULL_DURATION` or `SIX_SECONDS` and targeted at Premium Content Bundles. |
| Lens                                           | LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK                                                                    | YES                             | Lenses cannot be mixed with non-Lens Ad types.                                                                                                                                                                                       |
| SKAdnetwork enrolled Ads                       | SNAP\_AD, APP\_INSTALL, DEEP\_LINK, COLLECTION, STORY, REMOTE\_WEBPAGE                                                         | YES                             | SKAdnetwork enrolled Ad Squad                                                                                                                                                                                                        |

### List Ad Types in an Ad Squad[​**](#list-ad-types-in-an-ad-squad "Copy to clipboard")

```
curl -X GET \
-H 'Authorization: Bearer meowmeowmeow' \
'https://adsapi.snapchat.com/v1/adsquads/67fb5af9-b95f-413e-a998-130b4b58caad/ad_squad_ad_restrictions'
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6543215600ff04cc8908e19ab30001737e616473617069736300016275696c642d62333561306232372d312d3533332d3000123123",
  "ad_squad_ad_restrictions": [
    {
      "sub_request_status": "SUCCESS",
      "ad_squad_ad_restrictions": {
        "id": "567890f9-b95f-413e-a998-130b4b765432",
        "updated_at": "2022-04-15T19:10:19.220Z",
        "created_at": "2021-12-07T01:18:19.226Z",
        "ad_types": {
          "SNAP_AD": 3,
          "REMOTE_WEBPAGE": 1,
          "STORY": 1
        }
      }
    }
  ]
}
```

This API request fetches a summary of the Ad types currently in the Ad Squad. The list is found in the response's `ad_types` attribute.

**HTTP Request**

`GET https://adsapi.snapchat.com/v1/adsquads/{{ad_squad_id}}/ad_squad_ad_restrictions`

**Parameters**

| Parameter     | Possible values | Description |
| ------------- | --------------- | ----------- |
| ad\_squad\_id |                 | Ad Squad    |

## Multi-format Ad Squad Example 1[​**](#multi-format-ad-squad-example-1 "Copy to clipboard")

This is an example of an Ad Squad that contains a SNAP\_AD, a STORY Ad, and a REMOTE\_WEBSITE ad.

> Example output from listing the ads in the ad squad

```
{
    "request_status": "SUCCESS",
    "request_id": "625f4f7500ff054633669e73350001737e616473617069736300016275696c642d66316366613233612d312d353312345697800110",
    "paging": {},
    "ads": [
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "2b3b55f3-ddf6-43e8-9f76-c74d94db5e2a",
                "updated_at": "2022-04-19T07:53:07.943Z",
                "created_at": "2022-04-15T01:03:28.845Z",
                "effective_status": "PAUSED",
                "name": "My Snap Ad",
                "ad_squad_id": "654321ab-b95f-413e-a998-12345678xyza",
                "creative_id": "ee9a155d-0883-4888-aa25-3d7375yu5432",
                "status": "ACTIVE",
                "type": "SNAP_AD",
                "render_type": "STATIC",

                ...

                [[snip]]

                ...

            }
        },
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "3fbc4a8d-61f1-4a50-8327-b68a4d7042d6",
                "updated_at": "2022-04-19T07:40:06.541Z",
                "created_at": "2022-04-15T01:01:55.315Z",
                "effective_status": "PAUSED",
                "name": "My Story Ad",
                "ad_squad_id": "654321ab-b95f-413e-a998-12345678xyza",
                "creative_id": "f2afa2cd-799c-4848-8f71-192830jkf1211",
                "status": "ACTIVE",
                "type": "STORY",
                "render_type": "STATIC",

                ...

                [[snip]]

                ...
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "7976e781-ddc1-4f4f-80e4-82d91d3d596e",
                "updated_at": "2022-04-19T08:14:47.629Z",
                "created_at": "2022-04-15T19:10:19.174Z",
                "effective_status": "PAUSED",
                "name": "My Website Ad",
                "ad_squad_id": "654321ab-b95f-413e-a998-12345678xyza",
                "creative_id": "6fcc0703-c3e5-47ad-bf00-js82ks9102ec",
                "status": "ACTIVE",
                "type": "REMOTE_WEBPAGE",
                "render_type": "STATIC",

                ...

                [[snip]]

                ...
            }
        }
    ]
}
```

Show more▼

## Multi-format Ad Squad Example 2[​**](#multi-format-ad-squad-example-2 "Copy to clipboard")

This is an example of an Ad Squad that contains a LENS ad and a LENS\_REMOTE\_WEBPAGE ad.

> Example output from listing the ads in the ad squad

```
{
    "request_status": "SUCCESS",
    "request_id": "6yh2781920ff01d69c4f55568e0001737e616473617069736300016275696c642d66316366613233612d312d3533342d392k287620",
    "paging": {},
    "ads": [
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "87654231-a083-48bd-bda1-776b3944308e",
                "updated_at": "2022-04-16T07:06:46.062Z",
                "created_at": "2022-04-15T21:52:22.942Z",
                "name": "test lens ad no attachment",
                "ad_squad_id": "6543610c-9e8e-4b28-86b8-40acc2f4abcd",
                "creative_id": "ed2eaf37-515d-4a54-bf6b-113j827d6543",
                "status": "PAUSED",
                "type": "LENS",
                "render_type": "STATIC"

                ...

                [[snip]]

                ...

            }
        },
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "12349876-cbad-42da-8f57-091416cd75ed",
                "updated_at": "2022-04-20T00:53:59.890Z",
                "created_at": "2022-04-20T00:53:59.545Z",
                "name": "test lens remote webpage",
                "ad_squad_id": "6543610c-9e8e-4b28-86b8-40acc2f4abcd",
                "creative_id": "7684b71d-ec74-4de6-b1bd-c32abcdh7usi",
                "status": "ACTIVE",
                "type": "LENS_REMOTE_WEBPAGE",
                "render_type": "STATIC",

                ...

                [[snip]]

                ...
            }
        }
    ]
}
```

Show more▼

## Event sources[​**](#event-sources "Copy to clipboard")

> Example request setting the `event_sources` to Snap App ID

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads": [{"id": "7e52b0f4-a3fc-46f2-9a33-f03d71c55047","name": "Badger Supplies Ad Squad","status": "ACTIVE","campaign_id": "7b15f643-3052-4eb3-b5e1-09fa1ce0116a","type": "SNAP_ADS","targeting": {"regulated_content": false,"geos": [{"country_code": "uk"}],"devices": [{"os_type": "iOS"}],"auto_expansion_options":{"interest_expansion_option":{"enabled": true},"custom_audience_expansion_option":{"enabled": true}}},"placement_v2": {"config": "AUTOMATIC"},"billing_event": "IMPRESSION","bid_strategy": "AUTO_BID","daily_budget_micro": 50000000,"start_time": "2021-11-01T17:12:49.707Z","end_time": "2021-12-01T17:12:49.707Z","optimization_goal": "SWIPES","event_sources": {"MOBILE_APP": ["8b5b83ec-c593-4a64-9c6d-a0eb9da0edb8"]}}]}'
  https://adsapi.snapchat.com/v1/campaigns/88539b6b-93f2-4b3a-8181-ca869cb45088/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6011886c00ff09fe1978d146130001737e616473617069736300016275696c642d65386534326330362d312d3431372d3000010113",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "7e52b0f4-a3fc-46f2-9a33-f03d71c55047",
        "updated_at": "2021-01-27T15:36:13.676Z",
        "created_at": "2020-11-11T10:24:46.334Z",
        "name": "Badger Supplies Ad Squad",
        "status": "ACTIVE",
        "campaign_id": "7b15f643-3052-4eb3-b5e1-09fa1ce0116a",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "uk"
            }
          ],
          "devices": [
            {
              "os_type": "iOS"
            }
          ],
          "auto_expansion_options": {
            "interest_expansion_option": {
              "enabled": true
            },
            "custom_audience_expansion_option": {
              "enabled": true
            }
          }
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "auto_bid": true,
        "target_bid": false,
        "bid_strategy": "AUTO_BID",
        "daily_budget_micro": 50000000,
        "start_time": "2021-11-01T17:12:49.707Z",
        "end_time": "2021-12-01T17:12:49.707Z",
        "optimization_goal": "SWIPES",
        "event_sources": {
          "MOBILE_APP": ["8b5b83ec-c593-4a64-9c6d-a0eb9da0edb8"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED"
      }
    }
  ]
}
```

Show more▼

The `event_sources` attribute defines a Snap App ID which is associated with the Ad Squad, events triggered by the App will be eligible for conversions and can also used to set up Mobile custom audiences. It is recommended that you add `event_sources` to any Ad Squad using the optimization goals APP\_INSTALLS or DEEP\_LINK.

The `event_sources` attribute is a prerequisite for [App Install state targeting](/marketing-api/Ads-API/targeting.md#app-install-states).

## SKAdNetwork tracking[​**](#skadnetwork-tracking "Copy to clipboard")

### SKAdNetwork Enrollment[​**](#skadnetwork-enrollment "Copy to clipboard")

As of December 2025 it's possible to define [SKAd opt-in at the Campaign level](/marketing-api/Ads-API/campaigns.md#mobile-app-properties) via the `mobile_app_properties`, this will enforce the same settings across all the Ad Squads created for that Campaign.

* It's only possible to opt an Ad Squad into SKAd tracking at the point of creation ([see existing example](/marketing-api/Ads-API/ad-squads.md#skadnetwork-example-3))
* You can withdraw an opted-in Ad Squad from SKAd tracking by pausing it and detaching the Apple Campaign ID using the newly introduced `ecid_enroll_action`, this will free up the Campaign ID for use in a different Ad Squad ([see new example](/marketing-api/Ads-API/ad-squads.md#skadnetwork-example-4))
* You can re-enable an Ad Squad into SKAd tracking by updating the `ecid_enroll_action` to attach an Apple Campaign ID and unpausing the Ad Squad ([see new example](/marketing-api/Ads-API/ad-squads.md#skadnetwork-example-5)).
* We have deprecated the ability to [opt an Ad Squad into](/marketing-api/Ads-API/ad-squads.md#skadnetwork-example-1) SKAdnetwork tracking, and [opting an Ad Squad out of](/marketing-api/Ads-API/ad-squads.md#deprecated---skadnetwork-example-2---withdrawal-by-updating-an-ad-squad) SKAdnetwork tracking by editing it.
* We provide two methods to aid in keeping track of available Apple Campaign IDs, a method that checks if an [Apple Campaign ID is available](#skadnetwork-campaign-id-check) , and a method that [lists all Ad Squads](#skadnetwork-adsquad-ecid-status-check) that are visible to you that have an Apple Campaign ID attached to them.

### SKOverlay activation[​**](#skoverlay-activation "Copy to clipboard")

The Apple provided SKOverlay needs to be enabled for Ad Squads opted in to SKAdNetwork tracking given a number of conditions relating to the Ad Squad Optimization Goal and the Ad types used by the Ad Squad. The `enable_skoverlay` attribute needs to be enabled for any [App Install Creatives](/marketing-api/Ads-API/creatives.md#additional-attributes) used by the Ads in the Ad Squad.

| Ad types     | Creative type | Render type (read only) |
| ------------ | ------------- | ----------------------- |
| APP\_INSTALL | APP\_INSTALL  | STATIC, DYNAMIC         |
| STORY        | COMPOSITE     | STATIC, DYNAMIC         |

| Optimization Goals    | Description |
| --------------------- | ----------- |
| APP\_INSTALLS         |             |
| IMPRESSIONS           |             |
| SWIPES                |             |
| STORY\_OPENS          |             |
| APP\_ADD\_TO\_CART    |             |
| APP\_PURCHASE         |             |
| APP\_SIGNUP           |             |
| VIDEO\_VIEWS          |             |
| VIDEO\_VIEWS\_15\_SEC |             |

## SKAdNetwork prerequisites & restrictions[​**](#skadnetwork-prerequisites--restrictions "Copy to clipboard")

### SKAdNetwork prerequisites[​**](#skadnetwork-prerequisites "Copy to clipboard")

Enrolling your Ad Squad into SKAdnetwork attribution has a number of prerequisites:

1. A Snap App ID has been set up, the iOS App ID has been added and verified, this can be checked by fetching the App with the Snap App ID and reading the attribute `ios_app_id_verified`, read more about the [Snap App ID](/marketing-api/Ads-API/snap-app-id.md).
2. A SKAdnetwork Campaign ID is available for the Snap App ID.
3. The Ad Squad has the attribute `event_sources` set to the Snap App ID and is targeting only iOS devices.

### SKAdNetwork restrictions[​**](#skadnetwork-restrictions "Copy to clipboard")

Ad Squads that are enrolled into SKAdNetwork tracking are subject to the following restrictions:

* The Optimization goals (optimization\_goal) `APP_REENGAGE_OPEN` and `APP_REENGAGE_PURCHASE` are **not** available.
* The bid strategies (bid\_strategy) `MIN_ROAS` and `TARGET_COST` are **not** available.

## SKAdNetwork Campaign ID check[​**](#skadnetwork-campaign-id-check "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/mobile_apps/fb5b83ec-c593-4a64-9c6d-a0eb9da0edba/ecid_status"
  -H "Authorization: Bearer meowmeowmeow"
```

> Example - checking SKAdnetwork campaign id availability

```
{
  "request_status": "SUCCESS",
  "request_id": "6000ff63ae00ff0aca494709c9440001737e616473617069736300016275696c642d32396339353666662d312d3431332d3100010117",
  "ecid_status": "AVAILABLE_IN_GRACE_PERIOD"
}
```

Before you can create an Ad Squad which is opted into SKAdnetwork tracking you should carry out a check to find out the status of available Apple Campaign IDs (ecid) for the App in question. The response will inidcate whether there is a free Apple Campaign ID and the status which it is currently in.

An App is limited to 38 simultaneously live Ad sets that can be measured through the SKAdNetwork, you should allow for a cool-down period between uses of the same Apple Campaign ID to ensure clean reporting of your conversions.

### SKAdnetwork Campaign ID status[​**](#skadnetwork-campaign-id-status "Copy to clipboard")

| ecid\_status                 | Description                                                                                                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AVAILABLE                    | There is at least one available App Campaign ID                                                                                                                  |
| AVAILABLE\_IN\_GRACE\_PERIOD | An Apple Campaign ID is available but was recently attached to another campaign, some conversions might get attributed to the new Campagin for the next 48 hours |
| NOT\_AVAILABLE               | There is no available Apple Campaign ID                                                                                                                          |

### HTTP Request[​**](#http-request "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/mobile_apps/{snap_app_id}/ecid_status`

### Parameters[​**](#parameters "Copy to clipboard")

| Parameter     | Possible values | Description |
| ------------- | --------------- | ----------- |
| snap\_app\_id |                 | Snap App ID |

### SKAdnetwork enrollment[​**](#skadnetwork-enrollment-1 "Copy to clipboard")

If all the prerequisites are met an Ad Squad can be enrolled into SKAdnetwork tracking, this can happen by creating a new Ad Squad that is enrolled on creation.

| Attribute     | Description           | Possible Values               |
| ------------- | --------------------- | ----------------------------- |
| placement\_v2 | Placement for the Ads | [Placement V2](#placement-v2) |

## SKAdnetwork AdSquad ecid status check[​**](#skadnetwork-adsquad-ecid-status-check "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/mobile_apps/c1e6e929-acec-466f-b023-852b8cacc18f/skadnetwork_adsquads" \
  -H "Authorization: Bearer meowmeowmeow"
```

> Example - checking all AdSquads currently assigned an Apple Campaign ID

```
{
  "request_status": "SUCCESS",
  "request_id": "62730c8b00ff0c935616bdb0930001737e7465616d6b6f363139000161646d616e616765722d6170693a776e75636b6f6c737465737400010154",
  "ad_squads": [
    {
      "ad_squad_id": "2b985a73-eef7-4532-a64c-4b5b898666aa",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "1703100d-cc15-4857-b8bf-dfb590f33999"
    },
    {
      "ad_squad_id": "7fde64a5-936c-4ca8-b841-6d865b4ee929",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "1703100d-cc15-4857-b8bf-dfb590f33999"
    },
    {
      "ad_squad_id": "75a5de36-bcc0-4eae-a440-495e3b335d1b",
      "ad_squad_name": "United States, All Genders, All Ages - a",
      "ad_squad_status": "PAUSED",
      "ecid_status": "AVAILABLE_IN_GRACE_PERIOD",
      "ad_account_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
    },
    {
      "ad_squad_id": "42eb60be-91bd-4a9d-9ed0-806b550638b5",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
    },
    {
      "ad_squad_id": "0cb8390a-4c63-4cae-a6df-c77d1405546e",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "PAUSED",
      "ecid_status": "AVAILABLE_IN_GRACE_PERIOD",
      "ad_account_id": "1703100d-cc15-4857-b8bf-dfb590f33999"
    },
    {
      "ad_squad_id": "f3827145-dd9e-47d0-b57b-a2ad0eab4068",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "1703100d-cc15-4857-b8bf-dfb590f33999"
    },
    {
      "ad_squad_id": "f750048e-a1c4-4b50-979f-4d1fda2ea7d4",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
    },
    {
      "ad_squad_id": "4f579fce-9a65-4ba5-84d6-a475326b1796",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
    },
    {
      "ad_squad_id": "33773acc-c0af-49d7-846f-1d67325a400d",
      "ad_squad_name": "United States, All Genders, All Ages - a",
      "ad_squad_status": "PAUSED",
      "ecid_status": "AVAILABLE_IN_GRACE_PERIOD",
      "ad_account_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
    },
    {
      "ad_squad_id": "55b3c4c0-2406-4a37-b610-92951bb642a6",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
    },
    {
      "ad_squad_id": "bb5fb714-1d3c-4638-8e54-7320ab5ff81a",
      "ad_squad_name": "United States, All Genders, All Ages",
      "ad_squad_status": "ACTIVE",
      "ecid_status": "NOT_AVAILABLE",
      "ad_account_id": "1703100d-cc15-4857-b8bf-dfb590f33999"
    }
  ]
}
```

Show more▼

This method returns a list of all Ad Squads that are using an Apple Campaign Id (ecid) for the Snap App ID in question.

The response returns the status of that Campaign Id, the status can be either NOT\_AVAILABLE or AVAILABLE\_IN\_GRACE\_PERIOD. Since Apple Campaign IDs are platform wide, you may not have permission to see all Ad Squads that are assigned an Apple Campaign ID.

Once an Apple Campaign ID has come out of it’s cool-down period it’s no longer associated with an Ad Squad and is no longer visible in the response of this request.

### SKAdnetwork AdSquad status[​**](#skadnetwork-adsquad-status "Copy to clipboard")

| ecid\_status                 | Description                                                                                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AVAILABLE\_IN\_GRACE\_PERIOD | The Apple Campaign ID attached to this AdSquad is in a cooldown period, if used some conversions might get attributed to the new Campagin for the next 48 hours |
| NOT\_AVAILABLE               | This AdSquad has an Apple Campaign ID attached to it                                                                                                            |

### HTTP Request[​**](#http-request-1 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/mobile_apps/{{mobile_app_id}}/skadnetwork_adsquads`

### Parameters[​**](#parameters-1 "Copy to clipboard")

| Parameter     | Possible values | Description |
| ------------- | --------------- | ----------- |
| snap\_app\_id |                 | Snap App ID |

## SKAdnetwork example 1[​**](#skadnetwork-example-1 "Copy to clipboard")

This method will be deprecated on the 7 September 2022 , SKAdnetwork enrollment will only be possible at the point of Ad Squad creation.

### Deprecated- SKAdNetwork enrollement by updating an Ad Squad[​**](#deprecated--skadnetwork-enrollement-by-updating-an-ad-squad "Copy to clipboard")

> Example - Updating an Ad Squad to be enrolled in the SKAdnetwork tracking

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads":[{"id":"1b99bd80-5279-41c1-9d8d-e28875d7e7dd","name":"SKAdNetwork Example - Opt in","status":"ACTIVE","campaign_id":"46fb184a-d371-49f0-8384-ea533cef217a","type":"SNAP_ADS","targeting":{"regulated_content":false,"demographics":[{"min_age":"21","max_age":"24"}],"geos":[{"country_code":"us"}],"devices":[{"os_type":"iOS","os_version_min":"11.3"}]},"targeting_reach_status":"VALID","placement_v2":{"config":"AUTOMATIC"},"billing_event":"IMPRESSION","bid_micro":200000000,"auto_bid":false,"target_bid":false,"bid_strategy":"LOWEST_COST_WITH_MAX_BID","daily_budget_micro":2000000000,"start_time":"2021-08-15T19:16:17.444Z","end_time":"2021-08-19T19:16:17.444Z","optimization_goal":"APP_INSTALLS","event_sources":{"MOBILE_APP":["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]},"skadnetwork_properties":{"enroll_action":"OPT_IN"}}]}'
  https://adsapi.snapchat.com/v1/campaigns/46fb184a-d371-49f0-8384-ea533cef217a/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6006dd1400ff04d29d47769a7c0001737e616473617069736300016275696c642d34343839623532342d312d3431342d3000010141",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "1b99bd80-5279-41c1-9d8d-e28875d7e7dd",
        "updated_at": "2021-01-19T13:22:29.264Z",
        "created_at": "2021-01-15T13:46:43.768Z",
        "created_by_app_id": "ff503f30-8e94-450b-abac-18e3e25a8da1",
        "created_by_user": "82beca53-2402-45f6-bc0f-1244a2cb8936",
        "name": "SKAdNetwork Example - Opt in",
        "status": "ACTIVE",
        "campaign_id": "46fb184a-d371-49f0-8384-ea533cef217a",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "21",
              "max_age": "24"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "devices": [
            {
              "os_type": "iOS",
              "os_version_min": "11.3"
            }
          ]
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 200000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 2000000000,
        "start_time": "2021-08-15T19:16:17.444Z",
        "end_time": "2021-08-19T19:16:17.444Z",
        "optimization_goal": "APP_INSTALLS",
        "event_sources": {
          "MOBILE_APP": ["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": [
          "INVALID_START_TIME",
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ],
        "skadnetwork_properties": {
          "status": "ENROLLED"
        }
      }
    }
  ]
}
```

Show more▼

~~By updating the Ad Squad and including the attribute enroll\_action with the value OPT\_IN the Ad Squad will be enrolled into SKAdnetwork tracking.~~

`skadnetwork_properties":{"enroll_action":"OPT_IN"}}]}`

## Deprecated - SKAdnetwork example 2 - withdrawal by updating an Ad Squad[​**](#deprecated---skadnetwork-example-2---withdrawal-by-updating-an-ad-squad "Copy to clipboard")

This method will be deprecated on the 7 September 2022 , please manage SKAdNetwork tracking by using the `ecid_status`.

### SKAdNetwork withdrawal by updating an Ad Squad[​**](#skadnetwork-withdrawal-by-updating-an-ad-squad "Copy to clipboard")

> Example - Updating an Ad Squad to be withdrawn from the SKAdnetwork tracking

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads":[{"id":"1b99bd80-5279-41c1-9d8d-e28875d7e7dd","name":"SKAdNetwork Example - Opt out","status":"ACTIVE","campaign_id":"46fb184a-d371-49f0-8384-ea533cef217a","type":"SNAP_ADS","targeting":{"regulated_content":false,"demographics":[{"min_age":"21","max_age":"24"}],"geos":[{"country_code":"us"}],"devices":[{"os_type":"iOS","os_version_min":"11.3"}]},"targeting_reach_status":"VALID","placement_v2":{"config":"AUTOMATIC"},"billing_event":"IMPRESSION","bid_micro":200000000,"auto_bid":false,"target_bid":false,"bid_strategy":"LOWEST_COST_WITH_MAX_BID","daily_budget_micro":2000000000,"start_time":"2021-08-15T19:16:17.444Z","end_time":"2021-08-19T19:16:17.444Z","optimization_goal":"APP_INSTALLS","event_sources":{"MOBILE_APP":["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]},"skadnetwork_properties":{"enroll_action":"OPT_OUT"}}]}'
  https://adsapi.snapchat.com/v1/campaigns/46fb184a-d371-49f0-8384-ea533cef217a/adsquads
```

~~By updating the Ad Squad and including the attribute enroll\_action with the value OPT\_OUT the Ad Squad will be withdrawn from SKAdnetwork tracking.~~

`skadnetwork_properties":{"enroll_action":"OPT_OUT"}}]}`

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6006dd1400ff04d29d47769a7c0001737e616473617069736300016275696c642d34343839623532342d312d3431342d3000010141",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "1b99bd80-5279-41c1-9d8d-e28875d7e7dd",
        "updated_at": "2021-01-19T13:22:29.264Z",
        "created_at": "2021-01-15T13:46:43.768Z",
        "created_by_app_id": "ff503f30-8e94-450b-abac-18e3e25a8da1",
        "created_by_user": "82beca53-2402-45f6-bc0f-1244a2cb8936",
        "name": "SKAdNetwork Example - Opt out",
        "status": "ACTIVE",
        "campaign_id": "46fb184a-d371-49f0-8384-ea533cef217a",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "21",
              "max_age": "24"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "devices": [
            {
              "os_type": "iOS",
              "os_version_min": "11.3"
            }
          ]
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 200000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 2000000000,
        "start_time": "2021-08-15T19:16:17.444Z",
        "end_time": "2021-08-19T19:16:17.444Z",
        "optimization_goal": "APP_INSTALLS",
        "event_sources": {
          "MOBILE_APP": ["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": [
          "INVALID_START_TIME",
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ],
        "skadnetwork_properties": {
          "status": "WITHDRAWN"
        }
      }
    }
  ]
}
```

Show more▼

## SKAdnetwork example 3[​**](#skadnetwork-example-3 "Copy to clipboard")

### SKAdNetwork enrollement at Ad Squad creation including SKOverlay[​**](#skadnetwork-enrollement-at-ad-squad-creation-including-skoverlay "Copy to clipboard")

> Example - Creating an Ad Squad opted in to the SKAdnetwork tracking and SKOverlay (App Install Snap Ads/Story Ads)

```
curl -X POST \
  -d '{"adsquads":[{"name":"SKAdNetwork Example - Creation Opt in with SKOverlay enabled","status":"ACTIVE","campaign_id":"46fb184a-d371-49f0-8384-ea533cef217a","bid_micro":"200000000","bid_strategy":"LOWEST_COST_WITH_MAX_BID","daily_budget_micro":"2000000000","start_time":"2021-08-15T12:16:17.444-07:00","end_time":"2021-08-19T12:16:17.444-07:00","optimization_goal":"APP_INSTALLS","event_sources":{"MOBILE_APP":["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]},"skadnetwork_properties":{"enroll_action":"OPT_IN", "enable_skoverlay": true},"placement_v2":{"config":"AUTOMATIC"},"targeting":{"regulated_content":"false","demographics":[{"min_age":"21","max_age":"24"}],"geos":[{"country_code":"us"}],"devices":[{"os_type":"iOS"},"os_version_min":"11.3"]}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/campaigns/46fb184a-d371-49f0-8384-ea533cef217a/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6006dd1400ff04d29d47769a7c0001737e616473617069736300016275696c642d34343839623532342d312d3431342d3000010141",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "7b99bd80-5279-41c1-9d8d-e28875d7e7dd",
        "updated_at": "2021-01-19T13:22:29.264Z",
        "created_at": "2021-01-15T13:46:43.768Z",
        "name": "SKAdNetwork Example - Creation Opt in with SKOverlay enabled",
        "status": "ACTIVE",
        "campaign_id": "46fb184a-d371-49f0-8384-ea533cef217a",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "21",
              "max_age": "24"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "devices": [
            {
              "os_type": "iOS",
              "os_version_min": "11.3"
            }
          ]
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 200000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 2000000000,
        "start_time": "2021-08-15T19:16:17.444Z",
        "end_time": "2021-08-19T19:16:17.444Z",
        "optimization_goal": "APP_INSTALLS",
        "event_sources": {
          "MOBILE_APP": ["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": [
          "INVALID_START_TIME",
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ],
        "skadnetwork_properties": {
          "status": "ENROLLED",
          "enable_skoverlay": true
        }
      }
    }
  ]
}
```

Show more▼

By creating an Ad Squad and including the attribute enroll\_action with the value OPT\_IN the Ad Squad will be enrolled into SKAdnetwork tracking, this this assumes an Apple Campaign ID is available. This Ad Squad also makes use of the SKOverlay which assumes the Creative and Ad used will be an [App Install Creative](/marketing-api/Ads-API/creatives.md#additional-attributes) where the SKOverlay also is enabled.

```
"skadnetwork_properties":{"enroll_action":"OPT_IN"}}]},
"enable_skoverlay": true
```

## SKAdnetwork example 4[​**](#skadnetwork-example-4 "Copy to clipboard")

### SKAdNetwork enrollement at Ad Squad creation[​**](#skadnetwork-enrollement-at-ad-squad-creation "Copy to clipboard")

> Example - Creating an Ad Squad opted in to SKAdnetwork tracking only (Deep Link Ad, Collection Ad, Remote webpage Ad, Lens Ad)

```
curl -X POST \
  -d '{"adsquads":[{"name":"SKAdNetwork Example - Creation Opt in","status":"ACTIVE","campaign_id":"91fb184a-d371-49f0-8384-ea533cef217a","bid_micro":"200000000","bid_strategy":"LOWEST_COST_WITH_MAX_BID","daily_budget_micro":"3000000000","start_time":"2023-08-15T12:16:17.444-07:00","end_time":"2023-08-19T12:16:17.444-07:00","optimization_goal":"USES","event_sources":{"MOBILE_APP":["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]},"skadnetwork_properties":{"enroll_action":"OPT_IN"},"placement_v2":{"config":"AUTOMATIC"},"targeting":{"regulated_content":"false","demographics":[{"min_age":"18","max_age":"30"}],"geos":[{"country_code":"us"}],"devices":[{"os_type":"iOS"},"os_version_min":"11.3"]}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/campaigns/46fb184a-d371-49f0-8384-ea533cef217a/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6006dd1400ff04d29d47769a7c0001737e616473617069736300016275696c642d34343839623532342d312d3431342d3000010141",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "7b99bd80-5279-41c1-9d8d-e28875d7e7dd",
        "updated_at": "2023-01-19T13:22:29.264Z",
        "created_at": "2023-01-15T13:46:43.768Z",
        "name": "SKAdNetwork Example - Creation Opt in",
        "status": "ACTIVE",
        "campaign_id": "91fb184a-d371-49f0-8384-ea533cef217a",
        "type": "LENS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "18",
              "max_age": "30"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "devices": [
            {
              "os_type": "iOS",
              "os_version_min": "11.3"
            }
          ]
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 300000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 3000000000,
        "start_time": "2023-08-15T19:16:17.444Z",
        "end_time": "2023-08-19T19:16:17.444Z",
        "optimization_goal": "USES",
        "event_sources": {
          "MOBILE_APP": ["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": [
          "INVALID_START_TIME",
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ],
        "skadnetwork_properties": {
          "status": "ENROLLED"
        }
      }
    }
  ]
}
```

Show more▼

By creating an Ad Squad and including the attribute enroll\_action with the value OPT\_IN the Ad Squad will be enrolled into SKAdnetwork tracking, but this assumes an Apple Campaign ID is available.

`skadnetwork_properties":{"enroll_action":"OPT_IN"}}]}`

## SKAdnetwork example 5[​**](#skadnetwork-example-5 "Copy to clipboard")

### SKAdNetwork detaching an Apple Campaign ID[​**](#skadnetwork-detaching-an-apple-campaign-id "Copy to clipboard")

> Example - detaching an Apple Campaign ID (ecid)

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads":[{"id":"1b99bd80-5279-41c1-9d8d-e28875d7e7dd","name":"SKAdNetwork Example - ECID Detach","status":"PAUSED","campaign_id":"46fb184a-d371-49f0-8384-ea533cef217a","type":"SNAP_ADS","targeting":{"regulated_content":false,"demographics":[{"min_age":"21","max_age":"24"}],"geos":[{"country_code":"us"}],"devices":[{"os_type":"iOS","os_version_min":"11.3"}]},"targeting_reach_status":"VALID","placement_v2":{"config":"AUTOMATIC"},"billing_event":"IMPRESSION","bid_micro":200000000,"auto_bid":false,"target_bid":false,"bid_strategy":"LOWEST_COST_WITH_MAX_BID","daily_budget_micro":2000000000,"start_time":"2021-08-15T19:16:17.444Z","end_time":"2021-08-19T19:16:17.444Z","optimization_goal":"APP_INSTALLS","event_sources":{"MOBILE_APP":["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]},"skadnetwork_properties":{"ecid_enroll_action":"DETACH"}}]}'
  https://adsapi.snapchat.com/v1/campaigns/46fb184a-d371-49f0-8384-ea533cef217a/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6006dd1400ff04d29d47769a7c0001737e616473617069736300016275696c642d34343839623532342d312d3431342d3000010141",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "1b99bd80-5279-41c1-9d8d-e28875d7e7dd",
        "updated_at": "2021-01-19T13:22:29.264Z",
        "created_at": "2021-01-15T13:46:43.768Z",
        "name": "SKAdNetwork Example - ECID Detach",
        "status": "ACTIVE",
        "campaign_id": "46fb184a-d371-49f0-8384-ea533cef217a",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "21",
              "max_age": "24"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "devices": [
            {
              "os_type": "iOS",
              "os_version_min": "11.3"
            }
          ]
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 200000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 2000000000,
        "start_time": "2021-08-15T19:16:17.444Z",
        "end_time": "2021-08-19T19:16:17.444Z",
        "optimization_goal": "APP_INSTALLS",
        "event_sources": {
          "MOBILE_APP": ["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": [
          "INVALID_START_TIME",
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ],
        "skadnetwork_properties": {
          "status": "ENROLLED",
          "ecid_enrollment_status": "DETACHED"
        }
      }
    }
  ]
}
```

Show more▼

To detach an Apple Campaign ID from an Opted-in Ad Squad in order to free it up for use elsewhere you will need to detach the Apple Campaign ID and pause the Ad Squad in question.

You can detach the Campaign ID via `ecid_enroll_action` and so withdraw the Ad Squad from SKAd tracking, it's possible to set the Ad Squad to paused and to detach the Campaign ID with the same API request. Note that it's not possible to set an Ad Squad live once the Apple Campaign ID has been detached.

`“skadnetwork_properties”:{“ecid_enroll_action”:”DETACH”}`

## SKAdnetwork example 6[​**](#skadnetwork-example-6 "Copy to clipboard")

### SKAdNetwork re-attaching an Apple Campaign ID[​**](#skadnetwork-re-attaching-an-apple-campaign-id "Copy to clipboard")

> Example - Re-attaching an Apple Campaign ID (ecid)

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads":[{"id":"1b99bd80-5279-41c1-9d8d-e28875d7e7dd","name":"SKAdNetwork Example - ECID attach","status":"ACTIVE","campaign_id":"46fb184a-d371-49f0-8384-ea533cef217a","type":"SNAP_ADS","targeting":{"regulated_content":false,"demographics":[{"min_age":"21","max_age":"24"}],"geos":[{"country_code":"us"}],"devices":[{"os_type":"iOS","os_version_min":"11.3"}]},"targeting_reach_status":"VALID","placement_v2":{"config":"AUTOMATIC"},"billing_event":"IMPRESSION","bid_micro":200000000,"auto_bid":false,"target_bid":false,"bid_strategy":"LOWEST_COST_WITH_MAX_BID","daily_budget_micro":2000000000,"start_time":"2021-08-15T19:16:17.444Z","end_time":"2021-08-19T19:16:17.444Z","optimization_goal":"APP_INSTALLS","event_sources":{"MOBILE_APP":["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]},"skadnetwork_properties":{"ecid_enroll_action":"ATTACH"}}]}'
  https://adsapi.snapchat.com/v1/campaigns/46fb184a-d371-49f0-8384-ea533cef217a/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "6006dd1400ff04d29d47769a7c0001737e616473617069736300016275696c642d34343839623532342d312d3431342d3000010141",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "1b99bd80-5279-41c1-9d8d-e28875d7e7dd",
        "updated_at": "2021-01-19T13:22:29.264Z",
        "created_at": "2021-01-15T13:46:43.768Z",
        "name": "SKAdNetwork Example - ECID attach",
        "status": "ACTIVE",
        "campaign_id": "46fb184a-d371-49f0-8384-ea533cef217a",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "21",
              "max_age": "24"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "devices": [
            {
              "os_type": "iOS",
              "os_version_min": "11.3"
            }
          ]
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 200000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 2000000000,
        "start_time": "2021-08-15T19:16:17.444Z",
        "end_time": "2021-08-19T19:16:17.444Z",
        "optimization_goal": "APP_INSTALLS",
        "event_sources": {
          "MOBILE_APP": ["fb5b83ec-c593-4a64-9c6d-a0eb9da0edba"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": [
          "INVALID_START_TIME",
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ],
        "skadnetwork_properties": {
          "status": "ENROLLED",
          "ecid_enrollment_status": "ATTACHED"
        }
      }
    }
  ]
}
```

Show more▼

To re-enable a withdrawn Ad Squad into SKAdnetwork tracking again you need to attach a free Apple Campaign ID (ecid) to the Ad Squad.

The two methods [SKAdNetwork Campaign ID check](#skadnetwork-campaign-id-check) and [SKAdNetwork AdSquad ecid status check](#skadnetwork-adsquad-ecid-status-check) will allow you to find out if a Campaign ID is available, or if you need to free one up by detaching it from an AdSquad.

Once you have a free Campaign ID you can attach it by updating the Ad Squad using the `ecid_enroll_action`

`“skadnetwork_properties”:{“ecid_enroll_action”:”ATTACH”}`

## Bid Strategy[​**](#bid-strategy "Copy to clipboard")

On the 20th of March 2020 we announced the deprecation of the attributes `auto_bid` and `target_bid`, please ensure that you have switched to using only `bid_strategy` by the 20th of June 2020. Creation of AdSquads and updating of AdSquads should only use the `bid_strategy` attribute.

The API will return the attributes `auto_bid`/`target_bid` when requesting the AdSquad entity but these attributes should be stripped out for any update AdSquad requests you make or the API will reject your requests come the 20th June 2020.

The below table outlines the relationship between the old bid settings and `bid_strategy`.

| auto\_bid | target\_bid | bid\_micro   | bid\_strategy                |
| --------- | ----------- | ------------ | ---------------------------- |
| true      | false       | -----        | AUTO\_BID                    |
| false     | false       | used for bid | LOWEST\_COST\_WITH\_MAX\_BID |
| false     | true        | used for bid | TARGET\_COST                 |

The `bid_strategy` attribute defines the bid strategy used for the Ad Squad, `bid_strategy` is an enumeration field which should be set to the bidding strategy of your choice, given the below options.

| bid\_strategy                | Description                                                                                                                                                                                       | Additional Settings                                                                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AUTO\_BID                    | Drive the most efficient cost per action while spending your budget                                                                                                                               | -----                                                                                                                                                                                                                 |
| LOWEST\_COST\_WITH\_MAX\_BID | Bids conservatively at or below your desired bid                                                                                                                                                  | use `bid_micro` to set bid                                                                                                                                                                                            |
| MIN\_ROAS\*\*                | Achieves the most purchase value while maintaining a minimum return on your ad spend, this strategy requires that that `APP_PURCHASE` event along with the `price` parameter has been implemented | use `roas_value_micro` to set minimum ROAS in micro currency, one full unit of a currency in `roas_value_micro` represents a ROAS of 1, `roas_value_micro` value can be set between 10000 and a maximum of 100000000. |
| TARGET\_COST                 | Achieves the most volume while aiming to keep your average cost per action below your target cost                                                                                                 | use `bid_micro` to set bid                                                                                                                                                                                            |

\*\* The MIN\_ROAS bid strategy and `roas_value_micro` were deprecated 10 February 2025

### Bid Strategy to Optimization Goal mapping[​**](#bid-strategy-to-optimization-goal-mapping "Copy to clipboard")

| bid\_strategy                | Optimization goals                                                                                                                                                                                                                                                                      |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AUTO\_BID                    | APP\_INSTALLS, IMPRESSIONS, STORY\_OPENS, SWIPES, USES, VIDEO\_VIEWS, VIDEO\_VIEWS\_15\_SEC, PIXEL\_PURCHASE, PIXEL\_SIGNUP, PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, APP\_PURCHASE, APP\_SIGNUP, APP\_ADD\_TO\_CART, APP\_REENGAGE\_PURCHASE, APP\_REENGAGE\_OPEN, LANDING\_PAGE\_VIEW |
| LOWEST\_COST\_WITH\_MAX\_BID | No restrictions                                                                                                                                                                                                                                                                         |
| TARGET\_COST                 | APP\_INSTALLS, SWIPES, USES, VIDEO\_VIEWS\_15\_SEC, PIXEL\_PURCHASE, PIXEL\_SIGNUP, PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, APP\_PURCHASE, APP\_SIGNUP, APP\_ADD\_TO\_CART, APP\_REENGAGE\_PURCHASE, APP\_REENGAGE\_OPEN, STORY\_OPENS, LANDING\_PAGE\_VIEW                            |

### Example - bid\_strategy[​**](#example---bid_strategy "Copy to clipboard")

> Example request setting `bid_strategy` and `bid_micro`

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads":[{"id": "9077bb86-fb9a-4ded-9da9-67bc2e1dd6c5","name": "Badger Supplies Ad Squad - event sources","status": "ACTIVE","campaign_id": "4813d068-370b-45f6-a8d6-e01de878f1b5","type": "SNAP_ADS","targeting": {"regulated_content": false,"geos": [{"country_code": "uk"}],"devices": [{"os_type": "ANDROID"}],"auto_expansion_options":{"interest_expansion_option":{"enabled": true},"custom_audience_expansion_option":{"enabled": true}}},"placement_v2": {"config": "AUTOMATIC"},"bid_micro": 1000000,"bid_strategy": "TARGET_COST","daily_budget_micro": 50000000,"start_time": "2021-01-30T23:43:45.000Z","end_time": "2021-02-08T07:59:59.000Z","optimization_goal": "APP_INSTALLS","event_sources": {"MOBILE_APP": ["9b5b83ec-c593-4a64-9c6d-a0eb9da0edb9"]}}]}'
  https://adsapi.snapchat.com/v1/campaigns/4813d068-370b-45f6-a8d6-e01de878f1b5/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "60118f4f00ff026a940c321500ff0001737e616473617069736300016275696c642d65386534326330362d312d3431372d3000010143",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "9077bb86-fb9a-4ded-9da9-67bc2e1dd6c5",
        "updated_at": "2021-01-27T16:05:35.770Z",
        "created_at": "2021-01-27T16:03:14.293Z",
        "name": "Badger Supplies Ad Squad - event sources",
        "status": "ACTIVE",
        "campaign_id": "4813d068-370b-45f6-a8d6-e01de878f1b5",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "uk"
            }
          ],
          "devices": [
            {
              "os_type": "ANDROID"
            }
          ],
          "auto_expansion_options": {
            "interest_expansion_option": {
              "enabled": true
            },
            "custom_audience_expansion_option": {
              "enabled": true
            }
          }
        },
        "targeting_reach_status": "VALID",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 1000000,
        "auto_bid": false,
        "target_bid": true,
        "bid_strategy": "TARGET_COST",
        "daily_budget_micro": 50000000,
        "start_time": "2021-01-30T23:43:45.000Z",
        "end_time": "2021-02-08T07:59:59.000Z",
        "optimization_goal": "APP_INSTALLS",
        "event_sources": {
          "MOBILE_APP": ["9b5b83ec-c593-4a64-9c6d-a0eb9da0edb9"]
        },
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED"
      }
    }
  ]
}
```

Show more▼

## MIN\_ROAS examples[​**](#min_roas-examples "Copy to clipboard")

The minimum ROAS (MIN\_ROAS) bid strategy was deprecated on the 10 February 2025, this section is preserved purely for informational purposes and may be removed in the future.

The minimum ROAS (MIN\_ROAS) bid strategy allowed advertisers to define their desired ROAS in relation to the `currency` they are using within that [Ad Account](/marketing-api/Ads-API/ad-accounts.md) entity.

MIN\_ROAS assumes the advertiser has implemented the in-app event `APP_PURCHASE` with the `price` parameter via their MMP. The `roas_value_micro` is used to define the expected ROAS and is defined in micro currency

Examples using "bid\_strategy":"MIN\_ROAS";

* A `roas_value_micro` 1000000 in an Ad Account using the currency USD, optimizes to deliver $1 for every $1 in spend.
* A `roas_value_micro` 500000 in an Ad Account using the currency GBP, optimizes to deliver £0.50 for every £1 in spend.
* A `roas_value_micro` 1500000 in an Ad Account using the currency EUR, optimizes to deliver €1.50 for every €1 in spend.

## Bid Recommendation[​**](#bid-recommendation "Copy to clipboard")

The Bid Recommendation endpoint provides a recommended bid range when using the `TARGET_COST` bid strategy.

#### HTTP Request[​**](#http-request-2 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adaccounts/{{ad_account_id}}/spend_guidance/?signal_type=PIXEL&signal_id={pixel_id}&optimization_goal={optimization_goal}`

#### Request Parameters[​**](#request-parameters "Copy to clipboard")

| Attribute          | Description                                                                                                                                                  | Required | Possible Values                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------------------------------------------------------------------------------------------------------------------ |
| signal\_type       | Currently the only option available is PIXEL                                                                                                                 | R        | PIXEL                                                                                                              |
| signal\_id         | This is the id value for the signal type                                                                                                                     | R        |                                                                                                                    |
| optimization\_goal |                                                                                                                                                              | R        | PIXEL\_PURCHASE, PIXEL\_ADD\_TO\_CART, PIXEL\_PAGE\_VIEW, PIXEL\_SIGNUP, LANDING\_PAGE\_VIEW, SWIPES, STORY\_OPENS |
| conversion\_window | Can be used to surface recommendations for a specific conversion\_window, if this parameter is not used the request will return all valid conversion windows | O        | SWIPE\_28DAY\_VIEW\_1DAY, SWIPE\_7DAY                                                                              |

### Example 1 - Bid Recommendation PIXEL\_PURCHASE[​**](#example-1---bid-recommendation-pixel_purchase "Copy to clipboard")

A request using the PIXEL\_PURCHASE optimization\_goal, no conversion\_window is specified so recommendations for all conversion windows are returned.

```
curl "https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/spend_guidance/?signal_type=PIXEL&signal_id=8eda10b7-a5fe-4ac6-80f4-417e68d748fb&optimization_goal=PIXEL_PURCHASE" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "c9a2a25e-5543-4cef-af88-47cc301d43d5",
  "spend_guidance": [
    {
      "sub_request_status": "SUCCESS",
      "spend_guidance": {
        "guidance_id": "398095de-885e-48ea-8e34-11e19d6e86f8",
        "guidance": {
          "bid_strategy": "TARGET_COST",
          "default_bid_amount_micros": 36730000,
          "min_suggested_bid_amount_micros": 28250000,
          "max_suggested_bid_amount_micros": 36730000,
          "default_daily_budget_micros": 565000000
        },
        "dimensions": {
          "signal_type": "PIXEL",
          "signal_id": "8eda10b7-a5fe-4ac6-80f4-417e68d748fb",
          "optimization_goal": "PIXEL_PURCHASE",
          "conversion_window": "SWIPE_7DAY",
          "objective_v2": "SALES"
        }
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "spend_guidance": {
        "guidance_id": "398095de-885e-48ea-8e34-11e19d6e86f8",
        "guidance": {
          "bid_strategy": "TARGET_COST",
          "default_bid_amount_micros": 6500000,
          "min_suggested_bid_amount_micros": 5000000,
          "max_suggested_bid_amount_micros": 6500000,
          "default_daily_budget_micros": 91000000
        },
        "dimensions": {
          "signal_type": "PIXEL",
          "signal_id": "8eda10b7-a5fe-4ac6-80f4-417e68d748fb",
          "optimization_goal": "PIXEL_PURCHASE",
          "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
          "objective_v2": "SALES"
        }
      }
    }
  ]
}
```

Show more▼

### Example 2 - Bid Recommendation PIXEL\_ADD\_TO\_CART[​**](#example-2---bid-recommendation-pixel_add_to_cart "Copy to clipboard")

A request using the PIXEL\_ADD\_TO\_CART optimization\_goal and the conversion\_window SWIPE\_7DAY.

```
curl "https://adsapi.snapchat.com/v1/adaccounts/897979f0-ed17-4971-8288-054883f1cbca/spend_guidance/?signal_type=PIXEL&signal_id=5002a7fc-70d2-4258-b9e2-ae28fec318c6&conversion_window=SWIPE_7DAY&optimization_goal=PIXEL_ADD_TO_CART" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "b109bc6d-f249-4330-84d4-73afbfe65c5c",
  "spend_guidance": [
    {
      "sub_request_status": "SUCCESS",
      "spend_guidance": {
        "guidance_id": "6e631e70-8a1f-47b2-ae89-22af3d329c11",
        "guidance": {
          "bid_strategy": "TARGET_COST",
          "default_bid_amount_micros": 41100000,
          "min_suggested_bid_amount_micros": 31620000,
          "max_suggested_bid_amount_micros": 41100000,
          "default_daily_budget_micros": 158000000
        },
        "dimensions": {
          "signal_type": "PIXEL",
          "signal_id": "5002a7fc-70d2-4258-b9e2-ae28fec318c6",
          "optimization_goal": "PIXEL_ADD_TO_CART",
          "conversion_window": "SWIPE_7DAY",
          "objective_v2": "SALES"
        }
      }
    }
  ]
}
```

## Placement V2[​**](#placement-v2 "Copy to clipboard")

Starting February 15, 2027, we are consolidating the placement\_v2 snapchat positions `INTERSTITIAL_CONTENT` and `INTERSTITIAL_SPOTLIGHT` values into a single value, `INTERSTITIAL_CONTENT`, representing the combined Publisher & Creator Stories & Spotlight placement.

* `INTERSTITIAL_CONTENT` will represent the new consolidated placement, this placement will be named "Public Content" in Snap Ads Manager. This placement combines Publisher & Creator Stories and Spotlight inventory.

* Starting February 15, 2027, any newly created Ad Squads using the `INTERSTITIAL_SPOTLIGHT` value will be automatically mapped to `INTERSTITIAL_CONTENT` and return a warning that `INTERSTITIAL_SPOTLIGHT` has been deprecated.

* Existing Ad Squads using both `INTERSTITIAL_CONTENT` and `INTERSTITIAL_SPOTLIGHT` will automatically remain opted into the new consolidated placement, and their campaigns will continue delivering without interruption.

* Existing Ad Squads using only one of these placements (`INTERSTITIAL_CONTENT` OR `INTERSTITIAL_SPOTLIGHT`) will not automatically be opted into the new consolidated placement. As a result, they will not deliver ads to the consolidated placement unless explicitly migrated. If either was the Ad Squad's only selected placement, the Ad Squad will stop delivering ads entirely until its placement settings are updated.

* The position `INTERSTITIAL_USER` will remain unchanged.

If your application uses the `INTERSTITIAL_SPOTLIGHT` you should take these two actions by February 15, 2027

* Please remove the `INTERSTITIAL_SPOTLIGHT` placement option from your application by February 15, 2027.

* You may want to rename the `INTERSTITIAL_CONTENT` placement by February 15, 2027 to reflect that it represents the combined Publisher & Creator Stories & Spotlight placement.

### placement / placement\_v2[​**](#placement--placement_v2 "Copy to clipboard")

The below table outlines the relationship between `placement` and `placement_v2`.

| placement      | placement\_v2 - snapchat\_positions                                          |
| -------------- | ---------------------------------------------------------------------------- |
| SNAP\_ADS      | INTERSTITIAL\_USER, INTERSTITIAL\_CONTENT, INTERSTITIAL\_SPOTLIGHT, INSTREAM |
| USER\_STORIES  | INTERSTITIAL\_USER                                                           |
| CONTENT        | INSTREAM                                                                     |
| DISCOVER\_FEED | FEED                                                                         |
| CAMERA         | CAMERA                                                                       |

**Placement V2 Specification**

| Attribute           | Description                                    | Required                                                                                                                          | Possible Values                                                                                                                                                                                                                                                                                                                                                |
| ------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config              | Configuration for placement                    | R                                                                                                                                 | AUTOMATIC, CUSTOM                                                                                                                                                                                                                                                                                                                                              |
| platforms           | The platform to place the ads                  | O                                                                                                                                 | SNAPCHAT                                                                                                                                                                                                                                                                                                                                                       |
| snapchat\_positions | List of possible placement positions           | INTERSTITIAL\_USER, INTERSTITIAL\_CONTENT, INTERSTITIAL\_SPOTLIGHT, INSTREAM, PUBLIC\_STORIES\_INSTREAM, CHAT\_FEED, FEED, CAMERA |                                                                                                                                                                                                                                                                                                                                                                |
| inclusion           | Details about the content types to be included | O                                                                                                                                 | {"content\_types": \[List of possible content types]} Ad Squad must be of `type` SNAP\_ADS. `snapchat_positions` must include INSTREAM. Inclusion and exclusion content types must be mutually exclusive NEWS, ENTERTAINMENT, SCIENCE\_TECHNOLOGY, BEAUTY\_FASHION, MENS\_LIFESTYLE, WOMENS\_LIFESTYLE, GAMING, GENERAL\_LIFESTYLE, FOOD, SPORTS, YOUNG\_BOLD  |
| exclusion           | Details about the content types to be included | O                                                                                                                                 | {"content\_types": \[List of possible content types]}. Ad Squad must be of `type` SNAP\_ADS. `snapchat_positions` must include INSTREAM. Inclusion and exclusion content types must be mutually exclusive NEWS, ENTERTAINMENT, SCIENCE\_TECHNOLOGY, BEAUTY\_FASHION, MENS\_LIFESTYLE, WOMENS\_LIFESTYLE, GAMING, GENERAL\_LIFESTYLE, FOOD, SPORTS, YOUNG\_BOLD |

Placement v2 gives advertisers more options and control over the location and context of where ads are placed, and includes all the advanced placement options that Snapchat has to offer. The `inclusion` and `exclusion` attributes within `placement_v2` replaces the previously used `included_content_types` and `included_content_types` attributes which were defined at Ad Squad level.

### config[​**](#config "Copy to clipboard")

| Value     | Description                                                                                                                                  |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| AUTOMATIC | Snapchat will choose the optimal placement for your ad across all of Snapchat, none of the other properties in placement\_v2 can be provided |
| CUSTOM    | Advertiser will chose all the settings for the placement. `platforms` must contain a value and `snapchat_positions` must not be empty        |

### snapchat\_positions[​**](#snapchat_positions "Copy to clipboard")

When config is set to AUTOMATIC, the `snapchat_positions` where the Ad shows will be automatically set based on the Ad type and type Optimization Goal. If you want to edit to any `snapchat_positions`, the `config` must be set to CUSTOM.

| Position                        | Description                                                               |
| ------------------------------- | ------------------------------------------------------------------------- |
| INTERSTITIAL\_USER              | Ads run between friends stories.                                          |
| INTERSTITIAL\_CONTENT\*         | Ads run before and after publisher stories.                               |
| INTERSTITIAL\_SPOTLIGHT\*\*     | Ads run before and after public Snaps from the community.                 |
| INSTREAM                        | Ads run inside i.e. in between stories in publisher and our stories.      |
| PUBLIC\_STORIES\_INSTREAM       | Ads run within public stories.                                            |
| CHAT\_FEED\*\*\*                | Ads run in the Chat tab                                                   |
| FEED                            | Story Ads run alongside Publisher and Creator content in the Stories tab. |
| CAMERA                          | Ads run in the pre-capture Lens carousel.                                 |
| POST\_CAPTURE\_CAROUSEL\*\*\*\* | Ads run in the post-capture Lens carousel.                                |

\* Starting February 15 2027 the INTERSTITIAL\_CONTENT will include the position INTERSTITIAL\_SPOTLIGHT - This means Ads run before and after public snaps from the community, publisher stories and our stories

\*\* The INTERSTITIAL\_SPOTLIGHT placement cannot be targeted on its own, it needs to be combined with other placements, starting February 15 2027 the INTERSTITIAL\_SPOTLIGHT will be merged into the INTERSTITIAL\_CONTENT position.

\*\*\* CHAT\_FEED has to be added to any Ad Squad using `"placement_v2":"CUSTOM"`, CHAT\_FEED cannot be the only selected `snapchat_positions` entry but must be used in conjunction with at least one additional placement.

\*\*\*\* Only Lens Media that fulfill [specific criteria](/marketing-api/Ads-API/lenses.md#lens-package-attributes-lens_package_metadata) as indicated per the `lens_applicable_types` qualifies a lens to run in the POST\_CAPTURE\_CAROUSEL placement

### snapchat\_positions Ad Squad type / Ad type[​**](#snapchat_positions-ad-squad-type--ad-type "Copy to clipboard")

This table outlines the Ad Squad and Ad availability per placement position.

| Position                      | Ad Squad Type | Ad Type                                                                                                                                           |
| ----------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| INTERSTITIAL\_USER            | SNAP\_ADS     | SNAP\_AD, AD\_TO\_CALL, AD\_TO\_LENS, AD\_TO\_MESSAGE, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMINDER, REMOTE\_WEBPAGE, STORY\* |
| INTERSTITIAL\_CONTENT         | SNAP\_ADS     | SNAP\_AD, AD\_TO\_CALL, AD\_TO\_LENS, AD\_TO\_MESSAGE, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMINDER, REMOTE\_WEBPAGE, STORY\* |
| INTERSTITIAL\_SPOTLIGHT\*\*\* | SNAP\_ADS     | SNAP\_AD, AD\_TO\_CALL, AD\_TO\_LENS, AD\_TO\_MESSAGE, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMINDER, REMOTE\_WEBPAGE, STORY\* |
| INSTREAM\_SPOTLIGHT           | SNAP\_ADS     | SNAP\_AD, AD\_TO\_CALL, AD\_TO\_LENS, AD\_TO\_MESSAGE, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMINDER, REMOTE\_WEBPAGE, STORY\* |
| INSTREAM                      | SNAP\_ADS     | AD\_TO\_CALL, AD\_TO\_LENS, AD\_TO\_MESSAGE, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMOTE\_WEBPAGE, SNAP\_AD, STORY             |
| PUBLIC\_STORIES\_INSTREAM     | SNAP\_ADS     | AD\_TO\_CALL, AD\_TO\_LENS, AD\_TO\_MESSAGE, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMOTE\_WEBPAGE, SNAP\_AD, STORY             |
| CHAT\_FEED                    | SNAP\_ADS     | APP\_INSTALL, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*                                                                                                |
| FEED                          | SNAP\_ADS     | STORY\*\*                                                                                                                                         |
| CAMERA                        | LENS          | LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK                                                                                       |
| POST\_CAPTURE\_CAROUSEL       | LENS          | LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK                                                                                       |

\* Story Ads using the INTERSTITIAL\_USER, INTERSTITIAL\_CONTENT, INTERSTITIAL\_SPOTLIGHT, CHAT\_FEED placements are not required to have a Preview Creative

\*\* Story Ads using the FEED placement are required to have a Preview Creative

\*\*\* Ads serving in the INTERSTITIAL\_SPOTLIGHT placement are required to have the Top Snap Media type VIDEO (IMAGE media is not allowed), Dynamic Ads are not allowed in the INTERSTITIAL\_SPOTLIGHT placement

### Example[​**](#example "Copy to clipboard")

```
{
 "config": "CUSTOM",
 "platforms": [
 "SNAPCHAT",
 ],
 "snapchat_positions": [
 "INTERSTITIAL_USER",
 "INSTREAM"
 ],
 "inclusion": {
 "content_types": [
 "BEAUTY"
 ]
}
```

placement\_v2 config Examples for different types of Ad Squads based on Ad type

## Example 1[​**](#example-1 "Copy to clipboard")

### Snap Ads running with Automatic placement[​**](#snap-ads-running-with-automatic-placement "Copy to clipboard")

```
"placement_v2": {
  "config": "AUTOMATIC"
},
```

## Example 2[​**](#example-2 "Copy to clipboard")

### Snap Ads running between User stories only[​**](#snap-ads-running-between-user-stories-only "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "INTERSTITIAL_USER"
  ]
},
```

## Example 3[​**](#example-3 "Copy to clipboard")

### Snap Ads running between User stories and Curated content[​**](#snap-ads-running-between-user-stories-and-curated-content "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "INTERSTITIAL_CONTENT",
    "INTERSTITIAL_USER"
  ]
},
```

## Example 4[​**](#example-4 "Copy to clipboard")

### Snap Ads running inside of curated content[​**](#snap-ads-running-inside-of-curated-content "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "INSTREAM"
  ]
},
```

## Example 5[​**](#example-5 "Copy to clipboard")

### Snap Ads running as commercials via premium content bundle[​**](#snap-ads-running-as-commercials-via-premium-content-bundle "Copy to clipboard")

```
"placement_v2":{
  "config":"CUSTOM",
  "platforms":[
    "SNAPCHAT"
  ],
  "snapchat_positions":[
    "INSTREAM"
  ],
  "inclusion":{
  "premium_content_bundle_ids":[
    "c7e251af-3606-4f03-91f1-98456161655d"
  ]
},
```

## Example 6[​**](#example-6 "Copy to clipboard")

### Story Ad running in the Stories tab[​**](#story-ad-running-in-the-stories-tab "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "FEED"
  ]
},
```

## Example 7[​**](#example-7 "Copy to clipboard")

### Story Ad running in the Stories tab, between User stories and between Curated content[​**](#story-ad-running-in-the-stories-tab-between-user-stories-and-between-curated-content "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "FEED",
    "INTERSTITIAL_USER",
    "INTERSTITIAL_CONTENT"
  ]
},
```

## Example 8[​**](#example-8 "Copy to clipboard")

### Lens Ad placed in the Camera[​**](#lens-ad-placed-in-the-camera "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "CAMERA"
  ]
},
```

## Example 9[​**](#example-9 "Copy to clipboard")

### Story Ad running in the Stories tab and placed in between public Snaps from the community.[​**](#story-ad-running-in-the-stories-tab-and-placed-in-between-public-snaps-from-the-community "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "FEED",
    "INTERSTITIAL_SPOTLIGHT"
  ]
},
```

## Example 10[​**](#example-10 "Copy to clipboard")

### Snap Ad running between User stories and the Chat feed[​**](#snap-ad-running-between-user-stories-and-the-chat-feed "Copy to clipboard")

```
"placement_v2": {
  "config": "CUSTOM",
  "platforms": [
    "SNAPCHAT"
  ],
  "snapchat_positions": [
    "INTERSTITIAL_USER",
    "CHAT_FEED"
  ]
},
```

## Sponsored Snaps[​**](#sponsored-snaps "Copy to clipboard")

"Sponsored Snaps" are Creatives that deliver in the Chat tab, this placement is only available to Ad Squads that conform to a specific set of conditions. Only a specific set of Creatives are eligible to serve in the Chat tab, the user experience of these Creatives can be tailored via the chat properties attribute.

### CHAT\_FEED requirement - Optimization goals[​**](#chat_feed-requirement---optimization-goals "Copy to clipboard")

The CHAT\_FEED placement is automatically included when an Ad Squads specifies certain individual placements via a custom configuration. For lower funnel optimization goals the CHAT\_FEED has to be bundled with at least one of the following placements INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER, from the 6 May 2026 those placements will also include the FEED placement.

The below table outlines the Campaign Objective and Optimization Goal combinations where the CHAT\_FEED placement is required, this is applicable for the three Ad types APP\_INSTALL, REMOTE\_WEBPAGE and STORY, for countries that [support the CHAT\_FEED placement](/marketing-api/Ads-API/ad-squads.md#country-targeting).

* As of June 2026 Ad Squads under a Campaign advertising Credit, Housing and Employment (HCE) products can now be used with the **CHAT\_FEED** placement.
* As of 27 July 2026, the number of countries where the **CHAT\_FEED** placement is available was extended - [complete list of countries where Sponsored Snaps can be served](/marketing-api/Ads-API/ad-squads.md#country-targeting)
* As of 18 August 2026 Dynamic Ads are allowed in the **CHAT\_FEED** placement.

| Campaign Objective - objective\_v2\_type | Optimization Goal       | Required placement\_v2.positions                                                                                 | Snap Ads Manager UI behaviour       |
| ---------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| APP\_PROMOTION                           | APP\_INSTALLS           | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER or \*FEED | Chat Feed is preselected and locked |
| APP\_PROMOTION                           | APP\_PURCHASE           | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER or \*FEED | Chat Feed is preselected and locked |
| SALES, TRAFFIC, LEAD\_GENERATION         | LANDING\_PAGE\_VIEW     | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT or INTERSTITIAL\_USER         | Chat Feed is preselected and locked |
| SALES                                    | PIXEL\_PURCHASE         | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER or \*FEED | Chat Feed is preselected and locked |
| SALES, TRAFFIC                           | PIXEL\_PAGE\_VIEW       | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER or \*FEED | Chat Feed is preselected and locked |
| SALES                                    | PIXEL\_ADD\_CART        | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER or \*FEED | Chat Feed is preselected and locked |
| SALES,LEAD\_GENERATION                   | PIXEL\_SIGNUP           | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER or \*FEED | Chat Feed is preselected and locked |
| LEAD\_GENERATION                         | LEAD\_FORM\_SUBMISSIONS | CHAT\_FEED placement enforced alongside with at least one of INTERSTITIAL\_CONTENT or INTERSTITIAL\_USER         | Chat Feed is preselected and locked |

\*From the 6 May 2026 the FEED placement\_v2.position will be added as an option that can be one of the placements bundled with the CHAT\_FEED

Note that if your application is using only the Automatic placement configuration no changes are required.

**Example - Automatic configuration for placement\_v2** (no changes required)

```
"placement_v2": {
 "config": "AUTOMATIC"
}
```

### CHAT\_FEED recommendations - Optimization goals[​**](#chat_feed-recommendations---optimization-goals "Copy to clipboard")

The below table outlines the CHAT\_FEED availability for combinations of Campaign objectives and the optimization goals IMPRESSIONS and STORY\_OPENS.

These settings are not enforced, but are recommended if you want to mimic the business logic of Snap Ads Manager (<https://ads.snapchat.com>) and take full advantage of the CHAT\_FEED placement.

| Campaign Objective - objective\_v2\_type        | Optimization Goal | placement\_v2.positions                                                                         | Snap Ads Manager UI behaviour             |
| ----------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------- |
| AWARENESS\_AND\_ENGAGEMENT,APP\_PROMOTION,SALES | IMPRESSIONS       | The CHAT\_FEED placement can be used on its own or in combination with any other placements.    | Chat Feed is not selected, but available. |
| AWARENESS\_AND\_ENGAGEMENT                      | STORY\_OPENS      | The CHAT\_FEED placement is not allowed and cannot be selected in conjunction with STORY\_OPENS | Chat feed is not selected and locked      |

### Pixel combinations[​**](#pixel-combinations "Copy to clipboard")

The below combinations of `optimization_goal` and `conversion_window` can be used with the Creative `type` WEB\_VIEW and the Ad `type` REMOTE\_WEBPAGE.

| optimization\_goal   | conversion\_window       |
| -------------------- | ------------------------ |
| PIXEL\_PURCHASE      | SWIPE\_28DAY\_VIEW\_1DAY |
| PIXEL\_PURCHASE      | SWIPE\_7DAY              |
| PIXEL\_ADD\_TO\_CART | SWIPE\_28DAY\_VIEW\_1DAY |
| PIXEL\_ADD\_TO\_CART | SWIPE\_7DAY              |
| PIXEL\_SIGNUP        | SWIPE\_28DAY\_VIEW\_1DAY |
| PIXEL\_SIGNUP        | SWIPE\_7DAY              |
| PIXEL\_PAGE\_VIEW    | SWIPE\_28DAY\_VIEW\_1DAY |

### App combinations[​**](#app-combinations "Copy to clipboard")

The below combinations of `optimization_goal` and `conversion_window` can be used with the Creative `type` APP\_INSTALL and the Ad `type` APP\_INSTALL.

| optimization\_goal | conversion\_window       | skadnetwork\_properties |
| ------------------ | ------------------------ | ----------------------- |
| APP\_INSTALLS      | SWIPE\_28DAY\_VIEW\_1DAY | -                       |
| APP\_INSTALLS      | SWIPE\_7DAY              | -                       |
| APP\_PURCHASE      | SWIPE\_28DAY\_VIEW\_1DAY | -                       |
| APP\_PURCHASE      | SWIPE\_7DAY              | -                       |
| Skad APP\_INSTALLS | SWIPE\_28DAY\_VIEW\_1DAY | "status": "ENROLLED"    |
| Skad APP\_INSTALLS | -                        | "status": "ENROLLED"    |
| Skad APP\_PURCHASE | SWIPE\_28DAY\_VIEW\_1DAY | "status": "ENROLLED"    |
| Skad APP\_PURCHASE | -                        | "status": "ENROLLED"    |

### Country targeting[​**](#country-targeting "Copy to clipboard")

On the 27 July 2026 we expanded the list of countries where Sponsored Snaps are delivered, Ad Squads targeting the following countries can use the CHAT\_FEED placement.

| Country                              | Code |
| ------------------------------------ | ---- |
| United Arab Emirates                 | AE   |
| Argentina                            | AR   |
| Austria                              | AT   |
| Australia                            | AU   |
| Belgium                              | BE   |
| Bulgaria                             | BG   |
| Bahrain                              | BH   |
| Brazil                               | BR   |
| Canada                               | CA   |
| Switzerland                          | CH   |
| Chile                                | CL   |
| Colombia                             | CO   |
| Costa Rica                           | CR   |
| Czech Republic                       | CZ   |
| Germany                              | DE   |
| Denmark                              | DK   |
| Dominican Republic                   | DO   |
| Algeria                              | DZ   |
| Ecuador                              | EC   |
| Egypt                                | EG   |
| Spain                                | ES   |
| Finland                              | FI   |
| France                               | FR   |
| Greece                               | GR   |
| Hong Kong                            | HK   |
| Croatia                              | HR   |
| Hungary                              | HU   |
| Indonesia                            | ID   |
| Ireland                              | IE   |
| Israel                               | IL   |
| India                                | IN   |
| Iraq                                 | IQ   |
| Italy                                | IT   |
| Jordan                               | JO   |
| Japan                                | JP   |
| Kenya                                | KE   |
| Kuwait                               | KW   |
| Kazakhstan                           | KZ   |
| Lebanon                              | LB   |
| Lithuania                            | LT   |
| Luxembourg                           | LU   |
| Morocco                              | MA   |
| Monaco                               | MC   |
| Mexico                               | MX   |
| Malaysia                             | MY   |
| Nigeria                              | NG   |
| Netherlands                          | NL   |
| Norway                               | NO   |
| New Zealand                          | NZ   |
| Oman                                 | OM   |
| Peru                                 | PE   |
| Philippines                          | PH   |
| Pakistan                             | PK   |
| Poland                               | PL   |
| Puerto Rico                          | PR   |
| Palestine                            | PS   |
| Portugal                             | PT   |
| Qatar                                | QA   |
| Romania                              | RO   |
| Serbia                               | RS   |
| Russia                               | RU   |
| Saudi Arabia                         | SA   |
| Sweden                               | SE   |
| Singapore                            | SG   |
| Slovenia                             | SI   |
| Slovakia                             | SK   |
| Thailand                             | TH   |
| Tunisia                              | TN   |
| Turkey                               | TR   |
| United Kingdom                       | UK   |
| United States Minor Outlying Islands | UM   |
| United States                        | US   |
| Uruguay                              | UY   |
| South Africa                         | ZA   |

### Creatives for Sponsored Snaps[​**](#creatives-for-sponsored-snaps "Copy to clipboard")

| Title                               | Ad type         | Creative type | Description                                                                                                                                                                                                                                                                                   |
| ----------------------------------- | --------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Snap ad with webview attachment     | REMOTE\_WEBPAGE | WEB\_VIEW     | `chat_properties` can be used to configure message response, message background and other attributes.                                                                                                                                                                                         |
| Snap ad with App Install attachment | APP\_INSTALL    | APP\_INSTALL  | `chat_properties` can be used to configure message response, message background and other attributes.                                                                                                                                                                                         |
| Snap ad with Deep Link attachment   | DEEP\_LINK      | DEEP\_LINK    | `chat_properties` can be used to configure message response, message background and other attributes.                                                                                                                                                                                         |
| Story Ad                            | STORY           | COMPOSITE     | Story ads with APP\_INSTALL, DEEP\_LINK and/or WEB\_VIEW creatives are eligible to serve in the CHAT\_FEED placement. In this case the composite creative can hold the `chat_properties`, none of the snap ads that make up the story are allowed to contain the `chat_properties` attribute. |

### Chat properties[​**](#chat-properties "Copy to clipboard")

Creatives that contain the `chat_properties` can tailor the experience for users that get served the ad in the chat feed, see [Chat Properties](/marketing-api/Ads-API/creatives.md#chat-properties). More information on "Sponsored Snaps" can be found in our [Business Help Centre](https://businesshelp.snapchat.com/s/article/ads-in-chat).

## Pacing Types[​**](#pacing-types "Copy to clipboard")

### Validations[​**](#validations "Copy to clipboard")

If `pacing_type` is set to `ACCELERATED` for accelerated delivery the following validations apply:

* `bid_strategy` must be set to 'LOWEST\_COST\_WITH\_MAX\_BID'
* `bid_micro` must be set
* `optimization_goal` must be one of IMPRESSIONS, USES, SWIPES, VIDEO\_VIEWS, VIDEO\_VIEWS\_15\_SEC or STORY\_OPENS

`pacing_type` is immutable and can be changed given the correct validations are in place.

## Squad Optimization Goals[​**](#squad-optimization-goals "Copy to clipboard")

Goal-Based Bidding (GBB) allows a squad to be optimized toward a specific outcome, use the [eligibility endpoint](/marketing-api/Ads-API/ad-squads.md#pixel-and-app-optimization-goal-and-conversion-window-eligibility-check) to find out which Optimization Goals a specific Pixel/Snap App/Ad Account is eligible to use.

**Optimization Goal** changes how the squad's *bid\_micro* is interpreted.

Note: No matter what Optimization Goal is selected, the Billing Event will still be IMPRESSION. This may change in the future.

| Optimization Goal        | Bid Interpretation                       | Details                                                             |
| ------------------------ | ---------------------------------------- | ------------------------------------------------------------------- |
| IMPRESSIONS              | Cost Per 1000 Impressions (CPM)          | bid\_micro will not be exceeded                                     |
| SWIPES                   | Target Cost Per Swipe                    | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| APP\_INSTALLS            | Target Cost Per Install                  | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| VIDEO\_VIEWS             | Target Cost per 2 second Video View      | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| VIDEO\_VIEWS\_15\_SEC    | Target Cost per 15 second Video View     | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| USES                     | Cost Per Use (of filter)                 | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| STORY\_OPENS             | Target Cost Per Story Open for Story Ads | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| PIXEL\_PAGE\_VIEW        | Target Cost Per PAGE\_VIEW on web        | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| PIXEL\_ADD\_TO\_CART     | Target Cost Per ADD\_TO\_CART on web     | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| PIXEL\_PURCHASE          | Target Cost Per PURCHASE on web          | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| PIXEL\_SIGNUP            | Target Cost Per SIGNUP on web            | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| APP\_ADD\_TO\_CART       | Target Cost Per ADD\_TO\_CART on app     | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| APP\_PURCHASE            | Target Cost Per PURCHASE on app          | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| APP\_SIGNUP              | Target Cost Per PURCHASE on app          | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| APP\_REENGAGE\_OPEN†     | Target Cost Per App open                 | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| APP\_REENGAGE\_PURCHASE† | Target Cost Per App Purchase             | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| LANDING\_PAGE\_VIEW      | Target Cost Per Landing Page View        | bid\_micro is treated as a goal, not a maximum, and can be exceeded |
| LEAD\_FORM\_SUBMISSIONS  | Target Cost Per Lead Form Submission     | bid\_micro is treated as a goal, not a maximum, and can be exceeded |

† These optimization goals require [App Install State targeting](/marketing-api/Ads-API/targeting.md#app-install-states) for the App where the re-engagement takes place, see [targeting example](/marketing-api/Ads-API/example-targeting-specs.md#example-20)

## Squad Optimization Goal Per Ad Type[​**](#squad-optimization-goal-per-ad-type "Copy to clipboard")

This table outlines the Optimization Goals availability per Ad Type. Since October 2024 the availability of Story Ads is also dependent on the `conversion_window` options that are available for a specific `optimization_goal`, this is outlined in the [Delivery Window Optimization](/marketing-api/Ads-API/ad-squads.md#delivery-optimization-windows) table.

| Optimization Goal       | Ad Types                                                                                                                                                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IMPRESSIONS             | SNAP\_AD, AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, FILTER, LEAD\_GENERATION, LENS, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, LENS\_REMOTE\_WEBPAGE, REMOTE\_WEBPAGE, STORY\*, REMINDER, AD\_TO\_CALL, AD\_TO\_MESSAGE |
| SWIPES                  | AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, LENS\_APP\_INSTALL, REMOTE\_WEBPAGE, REMINDER, STORY\*, AD\_TO\_CALL, AD\_TO\_MESSAGE, LENS, LENS\_DEEP\_LINK, LENS\_REMOTE\_WEBPAGE                   |
| APP\_INSTALLS           | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*, LENS, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK                                                                                                                                    |
| VIDEO\_VIEWS            | SNAP\_AD, AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY, LEAD\_GENERATION, REMOTE\_WEBPAGE                                                                                                                       |
| VIDEO\_VIEWS\_15\_SEC   | SNAP\_AD, AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY, LEAD\_GENERATION, REMOTE\_WEBPAGE                                                                                                                       |
| USES                    | LENS, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, LENS\_REMOTE\_WEBPAGE                                                                                                                                                            |
| STORY\_OPENS            | STORY\* , SNAP\_AD, REMOTE\_WEBPAGE, APP\_INSTALL                                                                                                                                                                            |
| PIXEL\_PAGE\_VIEW       | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                                      |
| PIXEL\_ADD\_TO\_CART    | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                                      |
| PIXEL\_PURCHASE         | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                                      |
| PIXEL\_SIGNUP           | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                                      |
| APP\_ADD\_TO\_CART      | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*\*                                                                                                                                                                              |
| APP\_PURCHASE           | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*                                                                                                                                                                                |
| APP\_SIGNUP             | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*\*                                                                                                                                                                              |
| APP\_REENGAGE\_OPEN     | DEEP\_LINK, COLLECTION, STORY\*\* (COLLECTION and STORY Ads require `deep_link_properties` in Creative entity)                                                                                                               |
| APP\_REENGAGE\_PURCHASE | DEEP\_LINK, COLLECTION, STORY\*\* (COLLECTION and STORY Ads require `deep_link_properties` in Creative entity)                                                                                                               |
| LANDING\_PAGE\_VIEW     | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*\*                                                                                                                                                                           |
| LEAD\_FORM\_SUBMISSIONS | LEAD\_GENERATION                                                                                                                                                                                                             |

\*For these Optimization Goals both STORY ads that have a Preview Creative and STORY Ads without a Preview Creative ("Tileless" Story Ads) are supported. When an Ad Squad uses the CHAT\_FEED placement the STORY Ad may contain DEEP\_LINK Ads<br />\*\*For these Optimization Goals only STORY ads without a Preview Creative ("Tileless" Story Ads) are supported

## Squad Optimization Goal for Housing Credit Employment (HCE)[​**](#squad-optimization-goal-for-housing-credit-employment-hce "Copy to clipboard")

Ad Squads created under a Campaigns promoting Housing, Credit and Employment have a limited set of Optimization Goals available to them. Campaigns targeting HCE will have the setting `"regulations": {"restricted_delivery_signals": true}`, this indicates they can only use the Optimization Goals listed below.

| Campaign setting                                       | Optimization Goal                                                                                                                                         |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"regulations": {"restricted_delivery_signals": true}` | PIXEL\_PURCHASE, PIXEL\_ADD\_TO\_CART, PIXEL\_PAGE\_VIEW, PIXEL\_SIGNUP, LANDING\_PAGE\_VIEW, LEAD\_FORM\_SUBMISSIONS, APP\_INSTALLS, IMPRESSIONS, SWIPES |

## Ads on web[​**](#ads-on-web "Copy to clipboard")

Snap Ads with Webview attachment can be delivered on the web version of Snapchat (<https://web.snapchat.com>) provided certain conditions are in place. When ads serve on the Web version of Snapchat they appear between friend stories. It’s not possible to target the Web version of Snapchat on it’s own; at least one of iOS or Android targeting is required.

**Conditions**

Ads will only serve on <https://web.snapchat.com> given the following configurations.

| Entity                       | Entity attribute                                             | Description                                                                                                                                  |
| ---------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Ad Squad - Targeting         | —                                                            | Device targeting not set , WEB device targeting is assumed by default. See example targeting table below.                                    |
| Ad Squad - Targeting         | `“devices”:[ { "os_type": "WEB", "operation": "INCLUDE" } ]` | WEB device targeting is specified, note that at least one of iOS or Android needs to be targeted as well. See example targeting table below. |
| Ad Squad - Optimization goal | `"optimization_goal": "IMPRESSIONS"`                         |                                                                                                                                              |
| Ad                           | `“type”:”REMOTE_WEBPAGE”`                                    | Snap Ads with Webview attachments are the only type of Ad eligible for WEB                                                                   |
| Creative                     | `“type”:”WEB_VIEW”`                                          | Snap Ads with Webview attachments are the only type of Ad eligible for WEB                                                                   |

**Example Targeting - Ads on web**

| Scenario                                             | Value                                                                                                                                                         | Behaviour                                                                                                      |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Device targeting not set                             | —                                                                                                                                                             | Ad serves on: ANDROID, iOS and WEB, assuming Optimization Goal, Ad, Creative type match the correct conditions |
| Device targeting set to all os\_types                | `"devices": [ { "os_type": "ANDROID", "operation": "INCLUDE" }, { "os_type": "iOS", "operation": "INCLUDE" }, { "os_type": "WEB", "operation": "INCLUDE" } ]` | Ad serves on: ANDROID, iOS and WEB, assuming Optimization Goal, Ad, Creative type match the correct conditions |
| Device targeting set to mobile only ( ANDROID , iOS) | `“devices”:[ { "os_type": "ANDROID", "operation": "INCLUDE" }, { "os_type": "iOS", "operation": "INCLUDE" } ]`                                                | Ad serves on: ANDROID, iOS                                                                                     |

## Pixel and App Optimization goal and conversion window eligibility check[​**](#pixel-and-app-optimization-goal-and-conversion-window-eligibility-check "Copy to clipboard")

The eligibility check is made against a Pixel ID or a Snap App ID, in combination with an Ad Account, it produces a response which lists all valid optimization goals and conversion windows for an Ad Squad.

As of October 2026 the response for Snap App ID<!-- -->:s<!-- --> also return whether an Optimization Goal qualifies to be used with [Unified Attributions](https://businesshelp.snapchat.com/s/article/unified-attribution).

If you maintain a user interface as part of your application, it’s recommended that you first query the eligibility endpoint and then build menus based on the optimization goals and conversion windows available. This ensures your users are only presented with options that will be accepted and avoids disruption when setting up Ad Squads.

The response from the eligibility check falls into three different categories **ELIGIBLE**, **ELIGIBLE\_WARNING** and **INELIGIBLE**, outlining the options available to the user when setting up a new Ad Squad.

### Optimization Goal and Conversion Window combinations[​**](#optimization-goal-and-conversion-window-combinations "Copy to clipboard")

The `conversion_window` attribute specifies the delivery optimisation window to be used for the Ad Squad, further information on the delivery optimization window can be found in our [Business Help Centre](https://businesshelp.snapchat.com/s/article/delivery-optimization-window).

Conversion window eligibility is tied to events reported to Snap via the Snap Pixel, the Snap Conversion API or other methods, the frequency and quality of events and conversions determines whether a specific conversion window is available. The eligibility can be checked using the [Conversion Window Eligibility API request](/marketing-api/Ads-API/ad-squads.md#conversion-window-eligibility)

| Optimization Goal       | Conversion window availability | Ad Types                                                                                                                                                                                                           | Eligibility                                                                                                           |
| ----------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| IMPRESSIONS             | SWIPE\_28DAY\_VIEW\_1DAY       | SNAP\_AD, AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, FILTER, LEAD\_GENERATION, LENS, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, LENS\_REMOTE\_WEBPAGE, REMOTE\_WEBPAGE, STORY\*, AD\_TO\_CALL, AD\_TO\_MESSAGE | No eligibility criteria                                                                                               |
| SWIPES                  | SWIPE\_28DAY\_VIEW\_1DAY       | AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, LENS\_APP\_INSTALL, REMOTE\_WEBPAGE, STORY\*, AD\_TO\_CALL, AD\_TO\_MESSAGE                                                                  | No eligibility criteria                                                                                               |
| APP\_INSTALLS           | SWIPE\_28DAY\_VIEW\_1DAY       | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*, LENS, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK                                                                                                                          | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
|                         | SWIPE\_7DAY                    | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*\*                                                                                                                                                                    | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| VIDEO\_VIEWS            | SWIPE\_28DAY\_VIEW\_1DAY       | SNAP\_AD, AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMOTE\_WEBPAGE                                                                                                                    | No eligibility criteria                                                                                               |
| VIDEO\_VIEWS\_15        | SWIPE\_28DAY\_VIEW\_1DAY       | SNAP\_AD, AD\_TO\_LENS, APP\_INSTALL, COLLECTION, DEEP\_LINK, LEAD\_GENERATION, REMOTE\_WEBPAGE                                                                                                                    | No eligibility criteria                                                                                               |
| USES                    | SWIPE\_28DAY\_VIEW\_1DAY       | LENS, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, LENS\_REMOTE\_WEBPAGE                                                                                                                                                  | No eligibility criteria                                                                                               |
| STORY\_OPENS            | SWIPE\_28DAY\_VIEW\_1DAY       | STORY\*                                                                                                                                                                                                            | No eligibility criteria                                                                                               |
| PIXEL\_PAGE\_VIEW       | SWIPE\_28DAY\_VIEW\_1DAY       | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                            | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
|                         | SWIPE\_7DAY                    | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                            | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| PIXEL\_ADD\_TO\_CART    | SWIPE\_28DAY\_VIEW\_1DAY       | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                            | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
|                         | SWIPE\_7DAY                    | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*\*                                                                                                                                                                 | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| PIXEL\_PURCHASE         | SWIPE\_28DAY\_VIEW\_1DAY       | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                            | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
|                         | SWIPE\_7DAY                    | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*\*                                                                                                                                                                 | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| PIXEL\_SIGN\_UP         | SWIPE\_28DAY\_VIEW\_1DAY       | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                            | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
|                         | SWIPE\_7DAY                    | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*\*, LENS\_REMOTE\_WEBPAGE                                                                                                                                          | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| APP\_ADD\_TO\_CART      | SWIPE\_28DAY\_VIEW\_1DAY       | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*\*                                                                                                                                                                    | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
| APP\_PURCHASE           | SWIPE\_28DAY\_VIEW\_1DAY       | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*                                                                                                                                                                      | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
|                         | SWIPE\_7DAY                    | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*\*                                                                                                                                                                    | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| APP\_SIGNUP             | SWIPE\_28DAY\_VIEW\_1DAY       | APP\_INSTALL, COLLECTION, DEEP\_LINK, STORY\*\*                                                                                                                                                                    | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| APP\_REENGAGE\_OPEN     | SWIPE\_28DAY\_VIEW\_1DAY       | DEEP\_LINK, COLLECTION, STORY\*\* (COLLECTION and STORY Ads require deep\_link\_properties in Creative entity)                                                                                                     | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| APP\_REENGAGE\_PURCHASE | SWIPE\_28DAY\_VIEW\_1DAY       | DEEP\_LINK, COLLECTION, STORY\*\* COLLECTION and STORY Ads require deep\_link\_properties in Creative entity                                                                                                       | Use eligibility endpoint to list optimization goals and conversion windows. Eligibility check will take place in 2025 |
|                         | SWIPE\_7DAY                    | DEEP\_LINK, COLLECTION, STORY\*\* COLLECTION and STORY Ads require deep\_link\_properties in Creative entity                                                                                                       | Use eligibility endpoint to list optimization goals and conversion windows.                                           |
| LANDING\_PAGE\_VIEW     | SWIPE\_28DAY\_VIEW\_1DAY       | COLLECTION, DEEP\_LINK, REMOTE\_WEBPAGE, STORY\*\*                                                                                                                                                                 | No eligibility criteria                                                                                               |
| LEAD\_FORM\_SUBMISSIONS | SWIPE\_28DAY\_VIEW\_1DAY       | LEAD\_GENERATION                                                                                                                                                                                                   | No eligibility criteria                                                                                               |

\*For these Optimization Goals both STORY ads that have a Preview Creative and STORY Ads without a Preview Creative ("Tileless" Story Ads) are supported<br />\*\*For these Optimization Goals only STORY ads without a Preview Creative ("Tileless" Story Ads) are supported

## Delivery Optimisation window example[​**](#delivery-optimisation-window-example "Copy to clipboard")

### Using conversion\_window with PIXEL\_PURCHASE[​**](#using-conversion_window-with-pixel_purchase "Copy to clipboard")

> Example - Using PIXEL\_PURCHASE optimization goal with SWIPE\_7DAY

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads":[{"campaign_id":"91a5edee-a6cf-42e7-8317-a310e0f65a54","name":"7 Day click delivery optimization","type":"SNAP_ADS","placement":"SNAP_ADS","optimization_goal":"PIXEL_PURCHASE","conversion_window":"SWIPE_7DAY","pixel_id":"5eda10b7-a5fe-4ac6-80f4-417e68d748fb","bid_micro":10000,"daily_budget_micro":50000000,"targeting":{"regulated_content":false,"demographics":[{"min_age":"18","gender":"FEMALE"}],"geos":[{"country_code":"us"}]},"delivery_constraint":"DAILY_BUDGET","start_time":"2021-07-13T21:12:45Z","status":"ACTIVE"}]}'
  https://adsapi.snapchat.com/v1/campaigns/91a5edee-a6cf-42e7-8317-a310e0f65a54/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "25356d15-e8b1-4757-9a93-92fda600f861",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "544b400a-c13e-4733-bfed-62aba316156b",
        "updated_at": "2023-07-21T17:39:36.611Z",
        "created_at": "2023-07-21T17:39:36.611Z",
        "effective_status": "ACTIVE",
        "name": "7 Day click delivery optimization",
        "status": "ACTIVE",
        "campaign_id": "91a5edee-a6cf-42e7-8317-a310e0f65a54",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "demographics": [
            {
              "min_age": "18",
              "gender": "FEMALE"
            }
          ],
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "enable_targeting_expansion": true,
          "auto_expansion_options": {
            "interest_expansion_option": {
              "enabled": true
            },
            "custom_audience_expansion_option": {
              "enabled": true
            }
          }
        },
        "targeting_reach_status": "VALID",
        "placement": "SNAP_ADS",
        "billing_event": "IMPRESSION",
        "bid_micro": 10000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 50000000,
        "start_time": "2021-07-13T21:12:45.000Z",
        "optimization_goal": "PIXEL_PURCHASE",
        "conversion_window": "SWIPE_7DAY",
        "pixel_id": "5eda10b7-a5fe-4ac6-80f4-417e68d748fb",
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "creation_state": "PUBLISHED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"],
        "skadnetwork_properties": {
          "status": "NEVER_ENROLLED"
        }
      }
    }
  ]
}
```

Show more▼

Creating an Ad Squad using the optimisation goal PIXEL\_PURCHASE in combination with the delivery window SWIPE\_7DAY , optimising delivery towards users that will click on the ad and convert within 7 days of swiping on the ad.

## Conversion Window Eligibility[​**](#conversion-window-eligibility "Copy to clipboard")

The eligibility API endpoints allows you to check if a specific Pixel or Snap App is allowed to use a specific Optimization goal and the conversion windows that are available for the optimization goal.

If you do not attach any parameters the API will return the status for all available optimization goals, if you provide an `optimization_goal` the API will only check and return the status for that specific `optimization_goal`.

The response body contains the attribute `eligibility_status` which indicates whether the `optimization_goal` is able to use the 7-0 conversion window.

| eligibility\_status | Description                                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| ELIGIBLE            | The Pixel/Snap App is eligible to use the 7-0 conversion optimization                               |
| ELIGIBLE\_WARNING   | The Pixel/Snap App is may use the 7-0 conversion optimization but is at risk of losing this status. |
| INELIGIBLE          | The Pixel/Snap App is not eligible to use the 7-0 conversion optimization                           |

## Unified Attribution Eligibility[​**](#unified-attribution-eligibility "Copy to clipboard")

The eligibility response from the API for a Snap App will let you know whether the App can be used with the Unified Attribution logic, eligibility depends on Ad Account activity and signal readiness.

| eligibility\_status | Description                                                                         |
| ------------------- | ----------------------------------------------------------------------------------- |
| ELIGIBLE            | The Snap App is eligible to use Unified Attribution logic                           |
| ELIGIBLE\_WARNING   | The Snap App may use Unified Attribution logic but is at risk of losing this status |
| INELIGIBLE          | The Snap App is not eligible to use Unified Attribution logic                       |

## Pixel ID - Conversion Window availability[​**](#pixel-id---conversion-window-availability "Copy to clipboard")

This endpoint returns all possible combinations of Optimization Goals and Conversion Windows for the Pixel ID and Ad Account ID.

#### HTTP Request[​**](#http-request-3 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/pixels/{pixel_id}/campaign_eligibilities`

#### Request Parameters[​**](#request-parameters-1 "Copy to clipboard")

| Attribute          | Description                                                                        | Required | Possible values                                                                              |
| ------------------ | ---------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------- |
| optimization\_goal |                                                                                    | O        | PIXEL\_PAGE\_VIEW, PIXEL\_PURCHASE, PIXEL\_PURCHASE\_VO, PIXEL\_SIGNUP, PIXEL\_ADD\_TO\_CART |
| conversion\_window |                                                                                    | O        | SWIPE\_7DAY, SWIPE\_28DAY\_VIEW\_1DAY                                                        |
| ad\_account\_id    | Ad Account ID to be checked for eligible optimization goals and conversion windows | O        |                                                                                              |

### Example 1 - No parameters[​**](#example-1---no-parameters "Copy to clipboard")

This request uses no parameters and so returns all the available Optimisation goals and conversion window combinations available for Pixel Id 3eda10b7-a5fe-4ac6-80f4-417e68d748fb.

```
cURL \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    https://adsapi.snapchat.com/v1/pixels/3eda10b7-a5fe-4ac6-80f4-417e68d748fb/campaign_eligibilities
```

**Example response**

```
{
   "request_status": "SUCCESS",
   "request_id": "544bd102-d639-4eaa-aa94-192d9b5e0903",
   "paging": {},
   "campaign_eligibilities": [
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "id": "0c6ba43b-677e-4da1-8da4-db1f3b87153a",
               "updated_at": "2024-05-09T20:42:58.059Z",
               "created_at": "2024-05-09T20:42:58.059Z",
               "conversion_window": "SWIPE_7DAY",
               "optimization_goal": "PIXEL_PURCHASE",
               "eligibility_status": "ELIGIBLE_WARNING",
               "event_quality_score_snapshot": 0.0,
               "purchase_volume_l7_snapshot": 0,
               "attributed_click_through_conversion_l7_snapshot": 0,
               "is_shopify_snapshot": false,
               "ineligible_properties": [
                   "attributed_click_through_conversion_l7",
                   "event_quality_score"
               ]
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "id": "98b304bb-2fef-4e36-9d91-b0390c65e4ae",
               "updated_at": "2024-05-09T21:43:24.690Z",
               "created_at": "2024-05-09T21:43:24.690Z",
               "conversion_window": "SWIPE_7DAY",
               "optimization_goal": "PIXEL_SIGNUP",
               "eligibility_status": "ELIGIBLE_WARNING",
               "event_quality_score_snapshot": 0.0,
               "purchase_volume_l7_snapshot": 0,
               "attributed_click_through_conversion_l7_snapshot": 0,
               "is_shopify_snapshot": false,
               "ineligible_properties": [
                   "attributed_click_through_conversion_l7",
                   "event_quality_score"
               ]
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "id": "fb59af12-745b-44a7-ac30-c56224840ce5",
               "updated_at": "2024-05-09T21:33:46.474Z",
               "created_at": "2024-05-09T21:33:46.474Z",
               "conversion_window": "SWIPE_7DAY",
               "optimization_goal": "PIXEL_ADD_TO_CART",
               "eligibility_status": "ELIGIBLE_WARNING",
               "event_quality_score_snapshot": 0.0,
               "purchase_volume_l7_snapshot": 0,
               "attributed_click_through_conversion_l7_snapshot": 0,
               "is_shopify_snapshot": false,
               "ineligible_properties": [
                   "attributed_click_through_conversion_l7",
                   "event_quality_score"
               ]
           }
       }
   ]
}
```

Show more▼

### Example 2 - Using a Parameter[​**](#example-2---using-a-parameter "Copy to clipboard")

This request returns the conversion windows available for Pixel Id 3eda10b7-a5fe-4ac6-80f4-417e68d748fb when using the PIXEL\_PURCHASE optimization goal.

```
cURL \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    https://adsapi.snapchat.com/v1/pixels/3eda10b7-a5fe-4ac6-80f4-417e68d748fb/campaign_eligibilities?optimization_goal=PIXEL_PURCHASE
```

**Example response**

```
{
    "request_status": "SUCCESS",
    "request_id": "5a10c853-6f2e-4695-a562-7b8a3794aafd",
    "paging": {},
    "campaign_eligibilities": [
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "0c6ba43b-677e-4da1-8da4-db1f3b87153a",
                "updated_at": "2024-05-09T20:42:58.059Z",
                "created_at": "2024-05-09T20:42:58.059Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "PIXEL_PURCHASE",
                "eligibility_status": "ELIGIBLE_WARNING",
                "event_quality_score_snapshot": 0.0,
                "purchase_volume_l7_snapshot": 0,
                "attributed_click_through_conversion_l7_snapshot": 0,
                "is_shopify_snapshot": false,
                "ineligible_properties": [
                    "attributed_click_through_conversion_l7",
                    "event_quality_score"
                ]
            }
        }
    ]
}
```

### Example 3 - Ad Account ID[​**](#example-3---ad-account-id "Copy to clipboard")

This request uses no parameters and so returns all the available Optimisation goals and conversion window combinations available for Pixel Id 78dadff3-7ee8-4482-95fa-f5d65d524503, additionally it passes in an Ad Account ID which returns any Optimization Goals unlocked at the Ad Account level.

```
cURL \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    https://adsapi.snapchat.com/v1/pixels/78dadff3-7ee8-4482-95fa-f5d65d524503/campaign_eligibilities?ad_account_id=5597211d-2cf7-40e6-ad57-ee7369cadb13
```

**Example response**

```
{
   "request_status": "SUCCESS",
   "request_id": "1ca39aa4-0a98-4708-b551-a85aa126e412",
   "paging": {},
   "campaign_eligibilities": [
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
               "optimization_goal": "PIXEL_ADD_TO_CART",
               "eligibility_status": "ELIGIBLE"
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
               "optimization_goal": "PIXEL_PURCHASE_VO",
               "eligibility_status": "INELIGIBLE",
               "ineligible_properties": [
                   "not_allowlisted"
               ]
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
               "optimization_goal": "PIXEL_SIGNUP",
               "eligibility_status": "ELIGIBLE"
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
               "optimization_goal": "PIXEL_PAGE_VIEW",
               "eligibility_status": "ELIGIBLE"
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_7DAY",
               "optimization_goal": "PIXEL_PAGE_VIEW",
               "eligibility_status": "INELIGIBLE",
               "ineligible_properties": [
                   "not_allowlisted"
               ]
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_7DAY",
               "optimization_goal": "PIXEL_PURCHASE_VO",
               "eligibility_status": "INELIGIBLE",
               "ineligible_properties": [
                   "not_allowlisted"
               ]
           }
       },
       {
           "sub_request_status": "SUCCESS",
           "campaign_eligibility": {
               "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
               "optimization_goal": "PIXEL_PURCHASE",
               "eligibility_status": "ELIGIBLE"
           }
       }
   ]
}
```

Show more▼

## Snap App ID - Conversion Window availability[​**](#snap-app-id---conversion-window-availability "Copy to clipboard")

This endpoint returns all possible combinations of Optimization Goals and Conversion Windows for the Snap App ID and Ad Account ID.

#### HTTP Request[​**](#http-request-4 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/mobile_apps/{snap_app_id}/campaign_eligibilities`

#### Request Parameters[​**](#request-parameters-2 "Copy to clipboard")

| Attribute          | Description                                                                        | Required | Possible values                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------ |
| optimization\_goal |                                                                                    | O        | APP\_ADD\_TO\_CART, APP\_INSTALLS, APP\_PURCHASE, APP\_SIGNUP, APP\_REENGAGE\_PURCHASE , APP\_REENGAGE\_OPEN |
| conversion\_window |                                                                                    | O        | SWIPE\_7DAY, SWIPE\_28DAY\_VIEW\_1DAY                                                                        |
| ad\_account\_id    | Ad Account ID to be checked for eligible optimization goals and conversion windows | O        |                                                                                                              |

### Example 1 - No parameters[​**](#example-1---no-parameters-1 "Copy to clipboard")

This example doesn't use parameters to check the status of a specific combination, for this reason the response in the `campaign_eligibilities` will contain all possible combinations of Optimization goals and Conversion windows.

Since this request is checking a Snap App ID the response also contains the eligibility for the Unified Attribution logic for the Optimization goal via the `unified_campaign_eligibilities` node.

Additionally an ad\_account\_id is passed in order to check if any optimization goals at the Ad Account level are available.

This response is ideal to use when building a menu for a user offering all available configurations.

```
cURL \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    https://adsapi.snapchat.com/v1/mobile_apps/51be7ed8-8593-4c08-8def-d23fb3531ct4/campaign_eligibilities?ad_account_id=8739f891-2fd6-46cd-bc70-18c0cd57a561
```

**Example response**

```
{
    "request_status": "SUCCESS",
    "request_id": "6700e664-91cc-4218-b125-7aff4e5a5e56",
    "paging": {},
    "unified_campaign_eligibilities": [
        {
            "sub_request_status": "SUCCESS",
            "unified_campaign_eligibility": {
                "optimization_goal": "APP_SIGNUP",
                "eligibility_state": "ELIGIBLE",
                "campaign_visual_state": "VISIBLE"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "unified_campaign_eligibility": {
                "optimization_goal": "APP_PURCHASE",
                "eligibility_state": "ELIGIBLE",
                "campaign_visual_state": "VISIBLE"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "unified_campaign_eligibility": {
                "optimization_goal": "APP_INSTALLS",
                "eligibility_state": "ELIGIBLE",
                "campaign_visual_state": "VISIBLE"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "unified_campaign_eligibility": {
                "optimization_goal": "APP_REENGAGE_PURCHASE",
                "eligibility_state": "INELIGIBLE",
                "campaign_visual_state": "HIDDEN"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "unified_campaign_eligibility": {
                "optimization_goal": "APP_ADD_TO_CART",
                "eligibility_state": "ELIGIBLE",
                "campaign_visual_state": "VISIBLE"
            }
        }
    ],
    "campaign_eligibilities": [
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "2711958e-d200-45b2-8d06-1e8e4f6de817",
                "updated_at": "2026-10-04T17:11:22.565Z",
                "created_at": "2026-09-23T22:51:05.468Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "APP_SIGNUP",
                "eligibility_status": "INELIGIBLE",
                "attributed_click_through_conversion_l7_snapshot": 0,
                "signal_readiness_status_snapshot": "BAD",
                "ineligible_properties": [
                    "signal_readiness_status"
                ]
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "311245ec-d944-4915-b90f-438465af8a95",
                "updated_at": "2026-10-04T17:11:22.565Z",
                "created_at": "2026-01-08T17:04:40.894Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "APP_PURCHASE",
                "eligibility_status": "ELIGIBLE",
                "attributed_click_through_conversion_l7_snapshot": 0,
                "signal_readiness_status_snapshot": "OKAY"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "5accd8b9-9271-46c6-93a0-f789169e85e8",
                "updated_at": "2026-10-04T17:11:22.565Z",
                "created_at": "2024-06-18T20:25:48.338Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "APP_INSTALLS",
                "eligibility_status": "ELIGIBLE",
                "attributed_click_through_conversion_l7_snapshot": 0,
                "signal_readiness_status_snapshot": "GOOD"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "884bc46c-d7f7-4a06-9624-4114c53c6d7d",
                "updated_at": "2026-10-04T17:11:22.592Z",
                "created_at": "2026-01-08T17:04:40.909Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "APP_REENGAGE_PURCHASE",
                "eligibility_status": "ELIGIBLE",
                "attributed_click_through_conversion_l7_snapshot": 0,
                "signal_readiness_status_snapshot": "OKAY"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "dfad19cf-574a-4a18-ae0f-ea11418587b0",
                "updated_at": "2026-10-04T17:11:22.565Z",
                "created_at": "2026-09-23T22:51:05.468Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "APP_ADD_TO_CART",
                "eligibility_status": "INELIGIBLE",
                "attributed_click_through_conversion_l7_snapshot": 0,
                "signal_readiness_status_snapshot": "BAD",
                "ineligible_properties": [
                    "signal_readiness_status"
                ]
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
                "optimization_goal": "APP_ADD_TO_CART",
                "eligibility_status": "ELIGIBLE",
                "unattributed_conversions_l28": 6602766
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
                "optimization_goal": "APP_REENGAGE_OPEN",
                "eligibility_status": "ELIGIBLE",
                "unattributed_conversions_l28": 12738318
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
                "optimization_goal": "APP_SIGNUP",
                "eligibility_status": "ELIGIBLE",
                "unattributed_conversions_l28": 74659
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
                "optimization_goal": "APP_REENGAGE_PURCHASE",
                "eligibility_status": "ELIGIBLE",
                "unattributed_conversions_l28": 395596
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
                "optimization_goal": "APP_INSTALLS",
                "eligibility_status": "ELIGIBLE",
                "unattributed_conversions_l28": 246598
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "conversion_window": "SWIPE_28DAY_VIEW_1DAY",
                "optimization_goal": "APP_PURCHASE",
                "eligibility_status": "ELIGIBLE",
                "unattributed_conversions_l28": 395596
            }
        }
    ]
}
```

Show more▼

### Example 2 - Using parameters[​**](#example-2---using-parameters "Copy to clipboard")

This request uses parameters to check the status of the **APP\_PURCHASE** optimization goal in combination with the **SWIPE\_7DAY** conversion window, for this reason the response in the `campaign_eligibilities` will only contain the status of that Optimization goal and that Conversion window.

Since this request is checking a Snap App ID the response also contains the eligibility for the Unified Attribution logic for the Optimization goal via the `unified_campaign_eligibilities` node.

Because the

```
cURL \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    https://adsapi.snapchat.com/v1/mobile_apps/84be7ed8-8593-4c08-8def-d23fb3531ca8/campaign_eligibilities?conversion_window=SWIPE_7DAY&optimization_goal=APP_PURCHASE
```

**Example response**

```
{
    "request_status": "SUCCESS",
    "request_id": "49b5a3b3-1d5e-4d75-82f4-3573f48a2a2f",
    "paging": {},
    "unified_campaign_eligibilities": [
        {
            "sub_request_status": "SUCCESS",
            "unified_campaign_eligibility": {
                "optimization_goal": "APP_PURCHASE",
                "eligibility_state": "ELIGIBLE",
                "campaign_visual_state": "VISIBLE"
            }
        }
    ],
    "campaign_eligibilities": [
        {
            "sub_request_status": "SUCCESS",
            "campaign_eligibility": {
                "id": "311245ec-d944-4915-b90f-438465af8a95",
                "updated_at": "2026-10-04T17:11:22.565Z",
                "created_at": "2026-01-08T17:04:40.894Z",
                "conversion_window": "SWIPE_7DAY",
                "optimization_goal": "APP_PURCHASE",
                "eligibility_status": "ELIGIBLE",
                "attributed_click_through_conversion_l7_snapshot": 0,
                "signal_readiness_status_snapshot": "OKAY",
                "is_unified_app_attribution_eligible": true
            }
        }
    ]
}
```

Show more▼

## Frequency Cap Spec[​**](#frequency-cap-spec "Copy to clipboard")

The Frequency cap spec **cap\_and\_exclusion\_config** allows you to specify the maximum number of times a user should be exposed to an ad over a period of time.

Ad Squads that are [delivering ads of multiple formats](#multi-format-delivery) do not support frequency capping using the `cap_and_exclusion_config` if they are inside of Auction campaigns.

| Attribute                | Description                                                                                                                                    | Type    | Possible Values |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------- | --------------- |
| frequency\_cap\_count    | Number of times an ad is shown to the user in the interval                                                                                     | integer |                 |
| frequency\_cap\_type     | The optimization Goals which allow frequency capping are IMPRESSIONS, SWIPES, VIDEO\_VIEWS\_15\_SEC, VIDEO\_VIEWS, STORY\_OPENS, USES          | string  | IMPRESSIONS     |
| time\_interval           | Interval during which the frequency cap rule is applied. frequency\_cap\_count is reset at the end of the interval. (Max 30 days or 720 hours) | integer |                 |
| frequency\_cap\_interval | Unit for time\_interval                                                                                                                        | string  | HOURS, DAYS     |

### Example 1 - Four impressions every 48 hours[​**](#example-1---four-impressions-every-48-hours "Copy to clipboard")

```
"cap_and_exclusion_config": {
    "frequency_cap_config": [
        {
            "frequency_cap_count": 4,
            "frequency_cap_type": "IMPRESSIONS",
            "time_interval": 48,
            "frequency_cap_interval": "hours"
        }
    ]
}
```

### Example 2 - Five impressions every two days[​**](#example-2---five-impressions-every-two-days "Copy to clipboard")

```
                "cap_and_exclusion_config": {
                    "frequency_cap_config": [
                        {
                            "frequency_cap_count": 5,
                            "frequency_cap_type": "IMPRESSIONS",
                            "time_interval": 2,
                            "frequency_cap_interval": "DAYS"
                        }
                    ]
                }
```

## Third-Party Tracking Tags[​**](#third-party-tracking-tags "Copy to clipboard")

Snap partners with select vendors are able to use a “tagless” integration, where measurement can be set at the ad squad level, which will then apply to all child ad units within the ad Squad.

| Measurement Solution | Vendor Name  |
| -------------------- | ------------ |
| Viewability          | DoubleVerify |

### How to Apply Third Party Tracking[​**](#how-to-apply-third-party-tracking "Copy to clipboard")

To apply third-party tracking for tagless integrations at the ad squad level, set the following value for the appropriate attribute:

| Measurement Solution         | Vendor Name                                                                                        | Required | Possible values |
| ---------------------------- | -------------------------------------------------------------------------------------------------- | -------- | --------------- |
| measurement\_provider\_names | Flag denotes auto-tagging of all child ads in the ad squad when set to the approved vendor’s enum. | O        | DOUBLEVERIFY    |

## Ad Scheduling[​**](#ad-scheduling "Copy to clipboard")

With **ad\_scheduling\_config**, you can explicitly set which days of the week and, to what hours within each day your ads should run.

1. Ad Squads that use ad scheduling must have a lifetime\_budget\_micro set instead of a daily\_budget\_micro
2. The schedule set in ad\_scheduling\_config cannot conflict with the flight dates of the Ad Squad
3. Ad Squads should have a minimum interval of 1 hour across any day they select to run on
4. Ad scheduling will respect the *user's timezone*. The flight dates will continue to respect the *ad account timezone*. So an Ad Squad scheduled for Sunday morning 8-11 AM will show for a user based in Los Angeles between 8 AM and 11 AM Pacific time and for a New York based user between 8 AM - 11 AM Eastern Time which is 5AM - 8AM Pacific Time.
5. Ad scheduling is mutable
6. Ad scheduling config can supoort multiple ranges per day

### Usage[​**](#usage "Copy to clipboard")

```
"ad_scheduling_config": {
    "monday": {
        "hour_of_day": [1, 2, 3, 8, 9, 10]
    },
    "tuesday": {
        "hour_of_day": [11, 12, 13]
    }
}
```

This would describe an ad running on Monday from 1am - 3am && 8am - 10am and Tuesday from 11am - 1pm. The possible values for the keys are: monday, tuesday, wednesday, thursday, friday, saturday, sunday

| Attribute     | Description                                   | Type              | Possible Values |
| ------------- | --------------------------------------------- | ----------------- | --------------- |
| hour\_of\_day | array of integers specifying the times of day | array of integers | 0-23            |

## Targeting Spec Examples[​**](#targeting-spec-examples "Copy to clipboard")

See the [Targeting Spec Examples](/marketing-api/Ads-API/example-targeting-specs.md)

## Content Type[​**](#content-type "Copy to clipboard")

**included\_content\_types** and **excluded\_content\_types** can be used to specify more granular placement depending on the type of content.

Depending on the **placement**, **included\_content\_types** and **excluded\_content\_types** may or may not be specified.

| placement      | included\_content\_types | excluded\_content\_types |
| -------------- | ------------------------ | ------------------------ |
| SNAP\_ADS      | Cannot be specified      | Can be specified         |
| CONTENT        | Can be specified         | Can be specified         |
| USER\_STORIES  | Cannot be specified      | Cannot be specified      |
| DISCOVER\_FEED | Cannot be specified      | Cannot be specified      |

## Create an Ad Squad[​**](#create-an-ad-squad "Copy to clipboard")

This endpoint creates an Ad Squad within a Campaign.

On the 15 September 2026 we will introduce a new warning attribute in the response for Ad Squads named `sub_request_warnings`. This warning does not prevent creation of the Ad Squads, it just warns the user of missing settings - [read more about the sub\_request\_warnings response](/marketing-api/Ads-API/ad-squads.md#ad-squad-sub_request_warnings).

### HTTP Request[​**](#http-request-5 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/adsquads`

### Parameters[​**](#parameters-2 "Copy to clipboard")

| Parameter    | Possible values | Description |
| ------------ | --------------- | ----------- |
| campaign\_id |                 | Campaign ID |

### Example - Creating an Ad Squad[​**](#example---creating-an-ad-squad "Copy to clipboard")

```
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  -d '{"adsquads": [{"campaign_id": "6cf25572-048b-4447-95d1-eb48231751be", "name": "Ad Squad Uno", "type": "SNAP_ADS", "placement_v2":{"config": "AUTOMATIC"}, "optimization_goal": "IMPRESSIONS", "bid_micro": 1000000, "daily_budget_micro": 1000000000, "bid_strategy": "LOWEST_COST_WITH_MAX_BID", "billing_event": "IMPRESSION", "targeting": {"geos": [{"country_code": "us"}]}, "start_time": "2026-08-11T22:03:58.869Z"}]}' \
  https://adsapi.snapchat.com/v1/campaigns/6cf25572-048b-4447-95d1-eb48231751be/adsquads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b007e000ff09058b02a9e0220001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010110",
  "adsquads": [
    {
      "sub_request_status": "success",
      "adsquad": {
        "id": "69cde0e6-0ccb-4982-8fce-1fa33507f213",
        "updated_at": "2026-08-08T05:55:45.250Z",
        "created_at": "2026-08-08T05:55:45.250Z",
        "name": "Ad Squad Uno",
        "status": "PAUSED",
        "campaign_id": "6cf25572-048b-4447-95d1-eb48231751be",
        "type": "SNAP_ADS",
        "targeting": {
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 1000000,
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 1000000000,
        "start_time": "2026-08-11T22:03:58.869Z",
        "optimization_goal": "IMPRESSIONS"
      }
    }
  ]
}
```

Show more▼

## Update an Ad Squad (PUT)[​**](#update-an-ad-squad-put "Copy to clipboard")

This endpoint will update a specified ad squad, see this section for a list of [attributes that can be added/edited/removed](/marketing-api/Ads-API/ad-squads.md#ad-squad---editable-attributes).

IMPORTANT! The API expects the entire object when updating any fields. Omitting attributes that have default values will reset those attributes to the default.

### HTTP Request[​**](#http-request-6 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/adsquads`

### Parameters[​**](#parameters-3 "Copy to clipboard")

| Parameter     | Possible values | Description                                                                        |
| ------------- | --------------- | ---------------------------------------------------------------------------------- |
| campaign\_id  |                 | Campaign ID                                                                        |
| targeting\_v2 | ENABLED         | Optional parameter, Returns the `targeting` part of the Ad Squad in compact format |

### Example - Updating an Ad Squad[​**](#example---updating-an-ad-squad "Copy to clipboard")

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"adsquads": [{"id": "990d22f3-86a5-4e9e-8afd-ac4c118896d4", "campaign_id": "d7540dee-5675-429b-95b6-a35b68537663", "name": "Ad Squad Un", "type": "SNAP_ADS", "placement_v2":{"config": "AUTOMATIC"}, "placement": "SNAP_ADS", "optimization_goal": "IMPRESSIONS", "bid_micro": 1000, "bid_strategy": "LOWEST_COST_WITH_MAX_BID", "daily_budget_micro": 5555555, "targeting": {"gender": 1}}]}'
  https://adsapi.snapchat.com/v1/campaigns/d7540dee-5675-429b-95b6-a35b68537663/adsquads
```

> The above command returns JSON structured like this:

```
{
  "status": "success",
  "request_id": "5792746b00019a287b52009b",
  "adsquads": [
    {
      "status": "success",
      "adsquad": {
        "id": "990d22f3-86a5-4e9e-8afd-ac4c118896d4",
        "updated_at": "2026-07-22T12:30:51.169-07:00",
        "created_at": "2026-07-22T12:16:17.461-07:00",
        "name": "Ad Squad Un",
        "campaign_id": "d7540dee-5675-429b-95b6-a35b68537663",
        "type": "SNAP_ADS",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "optimization_goal": "IMPRESSIONS",
        "bid_micro": 1000,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 5555555
      }
    }
  ]
}
```

## Patch an Ad Squad (PATCH)[​**](#patch-an-ad-squad-patch "Copy to clipboard")

This endpoint partially updates a specified ad squad. Only the fields targeted by patch operations are modified; all other fields remain unchanged. See [Patch a Single Entity](/marketing-api/Ads-API/api-patterns.md#patch-a-single-entity) for supported operations and restrictions.

See this section for a list of [attributes that can be added/edited/removed](/marketing-api/Ads-API/ad-squads.md#ad-squad---editable-attributes).

### HTTP Request[​**](#http-request-7 "Copy to clipboard")

`PATCH https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/adsquads/{ad_squad_id}`

### Parameters[​**](#parameters-4 "Copy to clipboard")

| Parameter     | Default | Description |
| ------------- | ------- | ----------- |
| campaign\_id  |         | Campaign ID |
| ad\_squad\_id |         | Ad Squad ID |

### Example - PATCH an Ad Squad[​**](#example---patch-an-ad-squad "Copy to clipboard")

```
curl -X PATCH \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json-patch+json" \
  -d '[{"op": "replace", "path": "/targeting/geos", "value": [{"country_code": "us"}, {"country_code": "ca"}]}]' \
  https://adsapi.snapchat.com/v1/campaigns/d7540dee-5675-429b-95b6-a35b68537663/adsquads/990d22f3-86a5-4e9e-8afd-ac4c118896d4
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5792746b00019a287b52009b",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "990d22f3-86a5-4e9e-8afd-ac4c118896d4",
        "updated_at": "2016-07-22T12:30:51.169-07:00",
        "created_at": "2016-07-22T12:16:17.461-07:00",
        "name": "Ad Squad Un",
        "campaign_id": "d7540dee-5675-429b-95b6-a35b68537663",
        "type": "SNAP_ADS",
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "optimization_goal": "IMPRESSIONS",
        "bid_micro": 1000,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "daily_budget_micro": 5555555,
        "targeting": {
          "geos": [{ "country_code": "us" }, { "country_code": "ca" }]
        }
      }
    }
  ]
}
```

## Ad Squad - Editable attributes[​**](#ad-squad---editable-attributes "Copy to clipboard")

These attributes can be updated/added via the PATCH request. Attributes that are required (R) cannot be removed from the Ad Squad, attributes that are optional (O) can be removed from an Ad squad in most cases.

Updating the targeting of an Ad Squad will push the ads back into review and for live Ad Squads the delivery will be paused momentarily while the ads are re-reviewed and will resume once the ads are approved.

| Name                         | Description                                                                                                                                              | Required | Possible Values                                                                                                                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name                         | Ad Squad display name.                                                                                                                                   | R        | String, max 375 chars                                                                                                                                                            |
| status                       | Configured delivery state (configuredStatus).                                                                                                            | R        | ACTIVE, PAUSED                                                                                                                                                                   |
| bid\_strategy                | How bids are optimized.                                                                                                                                  | R        | lowest\_cost\_with\_max\_bid, auto\_bid, target\_cost                                                                                                                            |
| bid\_micro                   | Max bid or target bid in micro-currency, required if bid\_strategy is lowest\_cost\_with\_max\_bid or target\_cost, if AUTO\_BID this value is optional. | R/O      | Micro-currency                                                                                                                                                                   |
| daily\_budget\_micro         | Spend cap per day.                                                                                                                                       | R        | Micro-currency                                                                                                                                                                   |
| lifetime\_budget\_micro      | Total spend cap for the squad lifetime.                                                                                                                  | R        | Micro-currency                                                                                                                                                                   |
| start\_time                  | When the squad should start delivering, on update new value must be current time or forward in time.                                                     | R        | ISO 8601 datetime                                                                                                                                                                |
| end\_time                    | When the squad stops (earliest of campaign/ad/squad end).                                                                                                | O        | ISO 8601; must be after start\_time when both are set.                                                                                                                           |
| targeting                    | The targeting of the Ad Squad, the country cannot be changed for ad squads with AD\_TO\_CALL or AD\_TO\_MESSAGE ads                                      | R        | As per the settings of the [Targeting spec](/marketing-api/Ads-API/targeting.md#targeting-spec)                                                                                  |
| pixel\_id                    | Snap Pixel for measurement.                                                                                                                              | O        | Pixel ID string                                                                                                                                                                  |
| cap\_and\_exclusion\_config  | Frequency caps / exclusion settings.                                                                                                                     | O        | frequency cap as per [settings for cap\_and\_exclusion\_config](/marketing-api/Ads-API/ad-squads.md#frequency-cap-spec)                                                          |
| included\_content\_types     | List of content types for delivery                                                                                                                       | O        | List of: NEWS, ENTERTAINMENT, SCIENCE\_TECHNOLOGY, BEAUTY\_FASHION, MENS\_LIFESTYLE, WOMENS\_LIFESTYLE, GENERAL\_LIFESTYLE, OFFICIAL\_STORIES, FOOD, SPORTS, YOUNG\_BOLD, GAMING |
| excluded\_content\_types     | Block-list of content types.                                                                                                                             | O        | Same enum set as included\_content\_types.                                                                                                                                       |
| pacing\_type                 | Marketplace pacing mode, accelerated only with allowed bid strategies, e.g. LOWEST\_COST\_WITH\_MAX\_BID / TARGET\_COST)                                 | O        | STANDARD, ACCELERATED                                                                                                                                                            |
| placement\_v2                | Where ads run (automatic vs custom positions).                                                                                                           | O        | As per the [Placement V2 specs](/marketing-api/Ads-API/ad-squads.md#placement-v2)                                                                                                |
| event\_sources               | The Snap App                                                                                                                                             | O        | An array with a single entry holding a Snap App Id                                                                                                                               |
| measurement\_provider\_names | Third-party measurement providers.                                                                                                                       | O        | As per [third party tracking](/marketing-api/Ads-API/ad-squads.md#third-party-tracking-tags)                                                                                     |
| ad\_scheduling\_config       | Day-parting / scheduling.                                                                                                                                | O        | As per [ad scheduling settings](/marketing-api/Ads-API/ad-squads.md#ad-scheduling)                                                                                               |

Micro-currency conversion: 1.00 local currency unit = 1000000 Micro-currency. See [monetary values](/marketing-api/Ads-API/monetary-values.md) for more details.

### Ad Squad - Non-editable attributes[​**](#ad-squad---non-editable-attributes "Copy to clipboard")

| Name                                                                                     | Why                                        |
| ---------------------------------------------------------------------------------------- | ------------------------------------------ |
| id, created\_at, updated\_at, delivery\_status, effective\_status, reporting/dump fields | Server-managed or read-only attributes     |
| campaign\_id                                                                             | Immutable on creation                      |
| billing\_event                                                                           | Immutable on creation for auction products |
| optimization\_goal                                                                       | Immutable on creation                      |

## Fetch All Ad Squads under a Campaign[​**](#fetch-all-ad-squads-under-a-campaign "Copy to clipboard")

This endpoint retrieves all ad squads within a specified campaign, the Ad Squads can be sorted either in the order they were created or by when they were last updated.

### HTTP Request[​**](#http-request-8 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/adsquads`

### Parameters[​**](#parameters-5 "Copy to clipboard")

| Parameter             | Possible values                    | Description                                                                                                                               |
| --------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| campaign\_id          |                                    | Campaign ID                                                                                                                               |
| limit                 | 50-1000                            | Parameter for pagination, sets the number of Ad Squads returned per page                                                                  |
| sort                  | updated\_at-desc, created\_at-desc | optional parameter, sorts the resulting Ad Squads in descending order, either by when they were last updated or by when they were created |
| return\_placement\_v2 | true                               | optional parameter for retrieving placement\_v2 attribute                                                                                 |

### Example - Fetch all Ad Squads under a Campaign[​**](#example---fetch-all-ad-squads-under-a-campaign "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/adsquads?return_placement_v2=true" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b00b1500ff0476bcfb96faa20001737e616473617069736300016275696c642d35396264653638322d312d31312d370001010b",
  "adsquads": [
    {
      "sub_request_status": "success",
      "adsquad": {
        "id": "0633e159-0f41-4675-a0ba-224fbd70ac4d",
        "updated_at": "2016-08-14T05:52:45.186Z",
        "created_at": "2016-08-14T05:52:45.186Z",
        "name": "Ad Squad Apples",
        "status": "PAUSED",
        "campaign_id": "6cf25572-048b-4447-95d1-eb48231751be",
        "type": "SNAP_ADS",
        "targeting": {
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "auto_bid": true,
        "target_bid": false,
        "bid_strategy": "AUTO_BID",
        "daily_budget_micro": 1000000000,
        "start_time": "2016-08-11T22:03:58.869Z",
        "optimization_goal": "IMPRESSIONS"
      }
    },
    {
      "sub_request_status": "success",
      "adsquad": {
        "id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "updated_at": "2016-08-14T05:58:55.409Z",
        "created_at": "2016-08-14T05:58:55.409Z",
        "name": "Ad Squad Uno",
        "status": "ACTIVE",
        "campaign_id": "6cf25572-048b-4447-95d1-eb48231751be",
        "type": "SNAP_ADS",
        "targeting": {
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 1000000,
        "auto_bid": false,
        "target_bid": true,
        "bid_strategy": "TARGET_COST",
        "daily_budget_micro": 1000000000,
        "start_time": "2016-08-11T22:03:58.869Z",
        "optimization_goal": "IMPRESSIONS"
      }
    }
  ]
}
```

Show more▼

## Fetch All Ad Squads under an Ad Account[​**](#fetch-all-ad-squads-under-an-ad-account "Copy to clipboard")

This endpoint retrieves all ad squads within a specified ad account, the Ad Squads can be sorted either in the order they were created or by when they were last updated.

### HTTP Request[​**](#http-request-9 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/adsquads`

### Parameters[​**](#parameters-6 "Copy to clipboard")

| Parameter               | Possible values                    | Description                                                                                                                                                                                                                               |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id         |                                    | Ad Account ID                                                                                                                                                                                                                             |
| limit                   | 50-1000                            | Parameter for pagination, sets the number of Ad Squads returned per page                                                                                                                                                                  |
| sort                    | updated\_at-desc, created\_at-desc | optional parameter, sorts the resulting Ad Squads in descending order, either by when they were last updated or by when they were created, this parameter can be combined with limit, but cannot be combined with read\_deleted\_entities |
| return\_placement\_v2   | true                               | optional parameter for retrieving placement\_v2 attribute                                                                                                                                                                                 |
| read\_deleted\_entities | true                               | optional parameter, this param will return the `deleted` attribute on deleted Ad Squad entities                                                                                                                                           |

### Example - Fetch all Ad Squads under an Ad Account[​**](#example---fetch-all-ad-squads-under-an-ad-account "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/adaccounts/8cf88872-048b-4447-95d1-eb48231788be/adsquads?return_placement_v2=true" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b00b1500ff0476bcfb96faa20001737e616473617069736300016275696c642d35396264653638322d312d31312d370001010b",
  "adsquads": [
    {
      "sub_request_status": "success",
      "adsquad": {
        "id": "0633e159-0f41-4675-a0ba-224fbd70ac4d",
        "updated_at": "2016-08-14T05:52:45.186Z",
        "created_at": "2016-08-14T05:52:45.186Z",
        "name": "Ad Squad Apples",
        "status": "PAUSED",
        "campaign_id": "6cf25572-048b-4447-95d1-eb48231751be",
        "type": "SNAP_ADS",
        "targeting": {
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "auto_bid": true,
        "target_bid": false,
        "bid_strategy": "AUTO_BID",
        "daily_budget_micro": 1000000000,
        "start_time": "2016-08-11T22:03:58.869Z",
        "optimization_goal": "IMPRESSIONS"
      }
    },
    {
      "sub_request_status": "success",
      "adsquad": {
        "id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "updated_at": "2016-08-14T05:58:55.409Z",
        "created_at": "2016-08-14T05:58:55.409Z",
        "name": "Ad Squad Uno",
        "status": "ACTIVE",
        "campaign_id": "6cf25572-048b-4447-95d1-eb48231751be",
        "type": "SNAP_ADS",
        "targeting": {
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 1000000,
        "auto_bid": false,
        "target_bid": true,
        "bid_strategy": "TARGET_COST",
        "daily_budget_micro": 1000000000,
        "start_time": "2016-08-11T22:03:58.869Z",
        "optimization_goal": "IMPRESSIONS"
      }
    }
  ]
}
```

Show more▼

## Get a Specific Ad Squad[​**](#get-a-specific-ad-squad "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/adsquads/23995202-bfbc-45a0-9702-dd6841af52fe?return_placement_v2=true" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b00bd200ff0a1092e59e2ec90001737e616473617069736300016275696c642d35396264653638322d312d31312d370001010d",
  "adsquads": [
    {
      "sub_request_status": "success",
      "adsquad": {
        "id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "updated_at": "2016-08-14T05:58:55.409Z",
        "created_at": "2016-08-14T05:58:55.409Z",
        "name": "Ad Squad Uno",
        "status": "ACTIVE",
        "campaign_id": "6cf25572-048b-4447-95d1-eb48231751be",
        "type": "SNAP_ADS",
        "targeting": {
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "bid_micro": 1000000,
        "auto_bid": false,
        "target_bid": true,
        "bid_strategy": "TARGET_COST",
        "daily_budget_micro": 1000000000,
        "start_time": "2016-08-11T22:03:58.869Z",
        "optimization_goal": "IMPRESSIONS"
      }
    }
  ]
}
```

Show more▼

This endpoint retrieves a specific ad squad.

### HTTP Request[​**](#http-request-10 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}`

### URL Parameters[​**](#url-parameters "Copy to clipboard")

| Parameter               | Possible values | Description                                                                                     |
| ----------------------- | --------------- | ----------------------------------------------------------------------------------------------- |
| ID                      |                 | The ID of the adsquad to retrieve                                                               |
| return\_placement\_v2   | true            | optional parameter for retrieving placement\_v2 attribute                                       |
| read\_deleted\_entities | true            | optional parameter, this param will return the `deleted` attribute on deleted Ad Squad entities |
| targeting\_v2           | ENABLED         | optional parameter, returns the `targeting` part of the Ad Squad in compact format              |

## Fetch Multiple Ad Squads (POST)[​**](#fetch-multiple-ad-squads-post "Copy to clipboard")

This endpoint allows you to request up to 2,000 specific Ad Squads from the same Ad Account by using the POST request body.

### HTTP Request[​**](#http-request-11 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/{ad_account_id}/get_adsquads_by_ids`

### Body Parameters[​**](#body-parameters "Copy to clipboard")

| Parameter   | Description                                            |
| ----------- | ------------------------------------------------------ |
| entity\_ids | Array of up to 2000 entries of `{"id":"{adsquad_id}"}` |

### Example - Fetch Multiple Ad Squads (POST)[​**](#example---fetch-multiple-ad-squads-post "Copy to clipboard")

```
curl -X POST \
  -d '{"entity_ids":[{"id":"16274a22-81d6-49b3-a549-08e680ce72d3"},{"id":"49034f97-22b9-4370-9e13-690a041ddce2"},{"id":"97c3b4be-8bcc-4aa3-a342-cf8cb80f78f3"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/497979f0-ed17-4971-8288-054883f1cbca/get_adsquads_by_ids
```

> The above command fetches three Ad Squads and returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "1e4106cd-1fa1-4b88-a8e4-b4b9d5cef0e3",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "16274a22-81d6-49b3-a549-08e680ce72d3",
        "updated_at": "2020-10-05T23:59:51.029Z",
        "created_at": "2020-08-12T18:59:33.433Z",
        "name": "clone ad set",
        "status": "PAUSED",
        "campaign_id": "5cc51462-f25a-4a6f-b31b-faf1920b0682",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "auto_bid": true,
        "target_bid": false,
        "bid_strategy": "AUTO_BID",
        "daily_budget_micro": 50000000,
        "start_time": "2020-08-12T18:58:18.411Z",
        "optimization_goal": "SWIPES"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "49034f97-22b9-4370-9e13-690a041ddce2",
        "updated_at": "2020-10-06T01:11:57.346Z",
        "created_at": "2018-07-21T12:49:25.514Z",
        "name": "Snap Ad, United States, All Genders, All Ages",
        "status": "ACTIVE",
        "campaign_id": "6f4e8ff9-9d05-4feb-83f5-605977a9a9bf",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "CUSTOM",
          "platforms": ["SNAPCHAT"],
          "snapchat_positions": ["INSTREAM"]
        },
        "billing_event": "IMPRESSION",
        "auto_bid": true,
        "target_bid": false,
        "bid_strategy": "AUTO_BID",
        "daily_budget_micro": 50000000,
        "start_time": "2018-07-21T12:49:25.247Z",
        "optimization_goal": "IMPRESSIONS"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "97c3b4be-8bcc-4aa3-a342-cf8cb80f78f3",
        "updated_at": "2020-10-06T02:53:10.115Z",
        "created_at": "2020-09-03T21:27:21.047Z",
        "name": "Snap Ad, United States, All Genders, All Ages",
        "status": "PAUSED",
        "campaign_id": "d6337188-1b58-43ce-af60-68842bd0dfd3",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "us"
            }
          ]
        },
        "placement_v2": {
          "config": "AUTOMATIC"
        },
        "billing_event": "IMPRESSION",
        "auto_bid": false,
        "target_bid": false,
        "bid_strategy": "LOWEST_COST_WITH_MAX_BID",
        "lifetime_budget_micro": 11116112130,
        "start_time": "2020-09-06T21:26:49.000Z",
        "end_time": "2020-10-06T21:26:49.000Z",
        "optimization_goal": "IMPRESSIONS"
      }
    }
  ]
}
```

Show more▼

## Delete an Ad Squad[​**](#delete-an-ad-squad "Copy to clipboard")

This endpoint deletes a specific ad squad, deleted ad squads cannnot be retrieved via the API.

### HTTP Request[​**](#http-request-12 "Copy to clipboard")

`DELETE https://adsapi.snapchat.com/v1/adsquads/<ID>`

### URL Parameters[​**](#url-parameters-1 "Copy to clipboard")

| Parameter | Description                     |
| --------- | ------------------------------- |
| ID        | The ID of the adsquad to delete |

### Example - Ad Squad deletion[​**](#example---ad-squad-deletion "Copy to clipboard")

```
curl -X DELETE "https://adsapi.snapchat.com/v1/adsquads/0633e159-0f41-4675-a0ba-224fbd70ac4d" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b00c6a00ff068aea0cfe17bd0001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010109",
  "adsquads": []
}
```

## Ad Squad sub\_request\_warnings[​**](#ad-squad-sub_request_warnings "Copy to clipboard")

On the 15 September 2026 we will introduce an additional attribute in the response (`sub_request_warnings`) when setting up an Ad Squad, the warning will surface in these different scenarios:

* Ad Squads that does not define the `conversion_window` on creation
* Ad Squads that define a start\_time and end\_time that is outside of the parent Campaign's start\_time and end\_time
* Ad Squads that define a `start_time` that is before the `start_time` of the parent Campaign's
* Ad Squads that define an `end_time` that is after the parent Campaign's `end_time`

In all scenarios the Ad Squad creation will be successful and a new `sub_request_warnings` will be returned by the response.

| Scenario                                                                                                 | Behaviour                                                                                                    | sub\_request\_warnings                                                                                                                                                                    |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The Ad Squad `conversion_window` is left out or set to null on creation.                                 | Ad Squad is created with warningThe `conversion_window` is automatically set to **SWIPE\_28DAY\_VIEW\_1DAY** | `"sub_request_warnings": [ { "code": "CONVERSION_WINDOW_NULL_AUTO_SET", "message": "Warning, ConversionWindow is null, auto-set to 28/1." } ]`                                            |
| The Ad Squad `start_time` and `end_time` is outside of the parent Campaign’s `start_time` and `end_time` | Ad Squad is created with warning                                                                             | `"sub_request_warnings": [ { "code": "ADSQUAD_DATES_OUTSIDE_CAMPAIGN_WINDOW", "message": "Ad squad dates do not overlap the campaign's date range; the ad squad will never deliver." } ]` |
| The Ad Squad `start_time` is before the parent Campaign’s `start_time`                                   | Ad Squad is created with warning                                                                             | `"sub_request_warnings": [ { "code": "ADSQUAD_DATES_OUTSIDE_CAMPAIGN_WINDOW", "message": "Ad squad starts before the campaign; delivery will be clamped to the campaign start." } ]`      |
| The Ad Squad `end_time` is after the parent Campaign’s `end_time`                                        | Ad Squad is created with warning                                                                             | `"sub_request_warnings": [ { "code": "ADSQUAD_DATES_OUTSIDE_CAMPAIGN_WINDOW", "message": "Ad squad ends after the campaign; delivery will be clamped to the campaign end." } ]`           |
