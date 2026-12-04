# Dynamic Product Ads Guide

Dynamic ads power automated, personalized ad experiences based off of a set of predefined product catalogs.

## Overview[​**](#overview "Copy to clipboard")

Setting up Dynamic Product Ads allows us to help you generate ads automatically based on a live product catalog. This let's you advertise products at scale by removing the requirement of manual ad creation.

To create Dynamic Product Ads we must first setup and configure entities with specific fields.

### Setup[​**](#setup "Copy to clipboard")

#### A. Setup Product Catalog & Feed[​**](#a-setup-product-catalog--feed "Copy to clipboard")

1. Create a [Product Catalog](#product-catalog) for your Organization.
2. Create a [Product Feed](#product-feed) under this catalog, providing the URL to your product data file (e.g., CSV, XML) and a schedule for Snap to fetch it.

Your feed file must contain all required product attributes (ID, title, image link, price, etc.). Click [here](https://businesshelp.snapchat.com/s/article/product-catalog-specs?language=en_US) for more details.

#### B. Feed Upload & Processing[​**](#b-feed-upload--processing "Copy to clipboard")

1. Snap systems will fetch your product feed based on the prescribed [feed schedule](#schedule-attributes).
2. The products from your feed are processed and ingested into your Product Catalog. You can monitor the status and summary of these [uploads](#feed-upload).

#### C. Create Product Sets (Optional)[​**](#c-create-product-sets-optional "Copy to clipboard")

1. Define [Product Sets](#product-set) within your catalog using filters to group relevant products for different ad strategies (e.g., "Best Sellers," "New Arrivals," "Items on Sale")

#### D. Create a DPA Campaign[​**](#d-create-a-dpa-campaign "Copy to clipboard")

1. Create a [Campaign](/marketing-api/Ads-API/campaigns.md)
2. Set the appropriate objective: \_ `objective_v2_type: SALES` [for version 2](/marketing-api/Ads-API/campaigns.md#:~:text=SALES)
   <!-- -->
   👈
   <!-- -->
   recommended \_ `objective: CATALOG_SALES` [for legacy](/marketing-api/Ads-API/campaigns.md#:~:text=CATALOG_SALES)
3. Associate the catalog: \* set `product_properties` to point to the `catalog5_id` as illustrated [here](#create-the-campaign)

#### E. Create a DPA Ad Squad[​**](#e-create-a-dpa-ad-squad "Copy to clipboard")

1. Create an Ad Squad [set for DPA](#create-the-ad-squad) under the Campaign from the previous step.
2. FACT CHECK - Similar to the Campaign entity, the Ad Squad entity requires the `product_properties` field but expects a `product_set_id` from which this Ad Squad's ads will dynamically pull products
3. [Setup](#product_audiences) `targeting`, including `product_audiences` for retargeting users who interacted with items from this (or another) product set.
4. Define `pixel_id` or `event_sources` for tracking

#### F. Create a Dynamic Template (if not using a default)[​**](#f-create-a-dynamic-template-if-not-using-a-default "Copy to clipboard")

1. Design how your product information will be displayed in the ad using [Dynamic Templates](#dynamic-templates). This involves specifying layouts, text fields (e.g., title, price), colors, and overlays.

#### G. Create a DPA Creative[​**](#g-create-a-dpa-creative "Copy to clipboard")

1. Create a [Creative](#create-a-creative) with `render_type: DYNAMIC`
2. In `dynamic_render_properties`, provide the `dynamic_template_id` and the same `product_set_id` that you used in the **Ad Squad**.

#### H. Create the Ad[​**](#h-create-the-ad "Copy to clipboard")

1. Create an [Ad](#create-the-ad) entity, linking your DPA **Creative** to your DPA `Ad Squad`
2. Set the **Ad** `render_type` to `DYNAMIC`.

### Conclusion[​**](#conclusion "Copy to clipboard")

When this ad is served, Snap's Ad system dynamically selects products from the Product Set specified in the Ad Squad and Creative. It then uses the Dynamic Template to arrange the product information (title, image, price, etc. from your feed) into the visual ad that the user sees. This allows for highly personalized and relevant ads without manually creating an ad for each product.

The process for [Dynamic Collection Ads](/marketing-api/Ads-API/dynamic-collections-ads.md) is similar but involves creating Creative Elements and an Interaction Zone first, and then a Creative of type COLLECTION that references these and a product\_set\_id for its dynamic parts.

This interconnected system allows you to automate the creation and delivery of personalized product ads at scale by leveraging existing or new product feeds.

## Product Catalog[​**](#product-catalog "Copy to clipboard")

A detailed spec of the Catalog and available file formats can be found in the following [article](https://businesshelp.snapchat.com/en-US/article/catalog-format), the current item limit of a Product Catalog is 10 million items. The permission `Organization Admin` is required to create, update or delete a Product Catalog.

### Attributes[​**](#attributes "Copy to clipboard")

| Attribute                 | Description                                                                   | Required  | Possible Values                                                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| name                      |                                                                               | R         | max 375 characters                                                                                                                        |
| organization\_id          | Organization ID                                                               | R         |                                                                                                                                           |
| vertical                  |                                                                               | R         | UNKNOWN\_VERTICAL, COMMERCE, HOTELS, PLACES, FLIGHTS                                                                                      |
| source                    | Indicates the source of Catalog, set automatically on creation                | Read-only | BUSINESS\_MANAGER, FEED, WOOCOMMERCE, SHOPIFY                                                                                             |
| default\_product\_set\_id | Default product set that includes all the products in the catalog             | Read-only |                                                                                                                                           |
| event\_sources            | List of Pixel IDs and/or the Snap App IDs that reports events for the Catalog | O         | \[ {"id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa","type": "MOBILE\_APP"}, {"id": "2bbb22b2-b22bb-2bb2-22b2-222b22b222bb","type": "PIXEL"} ] |

### API Limits[​**](#api-limits "Copy to clipboard")

* Max # of catalogs per organization: 200
* Max # of catalogs per batch: 10
* Catalog name length: 1-375

## Create a Catalog[​**](#create-a-catalog "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
   -d '{"catalogs": [{"organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058","name": "Honeybear Catalog","vertical": "COMMERCE","event_sources": [{"id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa","type": "PIXEL"},{"id": "2bbb22b2-b22bb-2bb2-22b2-222b22b222bb","type": "MOBILE_APP"}] }]}' \
   "https://adsapi.snapchat.com/v1/organizations/8fdeefec-f502-4ca8-9a84-6411e0a51058/catalogs"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f73b68a00ff0e59830e4d95c80001737e616473617069736300016275696c642d63326234383933652d312d3338392d3000010129",
  "catalogs": [
    {
      "sub_request_status": "SUCCESS",
      "catalog": {
        "created_at": "2020-09-29T22:34:52.540013Z",
        "updated_at": "2020-09-29T22:34:52.540013Z",
        "id": "39ae292e-7ec7-4ed7-a0c4-7567731e9c78",
        "name": "Honeybear Catalog",
        "organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058",
        "event_sources": [
          {
            "id": "2bbb22b2-b22bb-2bb2-22b2-222b22b222bb",
            "type": "MOBILE_APP"
          },
          {
            "id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa",
            "type": "PIXEL"
          }
        ],
        "default_product_set_id": "728912bf-4402-49d9-aa38-9b60fb98ee73",
        "vertical": "COMMERCE"
      }
    }
  ]
}
```

This creates a Catalog under the organization

### HTTP Request[​**](#http-request "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/organizations/{organization_id}/catalogs`

### Parameters[​**](#parameters "Copy to clipboard")

| Parameter        | Default | Description     |
| ---------------- | ------- | --------------- |
| organization\_id |         | Organization ID |

## Update a Catalog[​**](#update-a-catalog "Copy to clipboard")

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"catalogs": [{"id":"39ae292e-7ec7-4ed7-a0c4-7567731e9c78","organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058","name": "Honeybear Catalog II","vertical": "COMMERCE","event_sources": [{"id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa","type": "PIXEL" },{"id": "bb1b11bb-b111-1b11-1b1b-b1bb1bb1bbb","type": "PIXEL" },{ "id": "2bbb22b2-b22bb-2bb2-22b2-222b22b222bb", "type": "MOBILE_APP"}]}]}'
  https://adsapi.snapchat.com/v1/organizations/8fdeefec-f502-4ca8-9a84-6411e0a51058/catalogs
```

> The above request updates the name of the Catalog and adds an additional PIXEL to the event\_sources, it returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f73cddc00ff0167a5aa92d5900001737e616473617069736300016275696c642d63326234383933652d312d3338392d300001012c",
  "catalogs": [
    {
      "sub_request_status": "SUCCESS",
      "catalog": {
        "created_at": "2020-09-29T22:34:52.540013Z",
        "updated_at": "2020-09-30T00:14:20.491333Z",
        "id": "39ae292e-7ec7-4ed7-a0c4-7567731e9c78",
        "name": "Honeybear Catalog II",
        "organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058",
        "event_sources": [
          {
            "id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa",
            "type": "PIXEL"
          },
          {
            "id": "bb1b11bb-b111-1b11-1b1b-b1bb1bb1bbb",
            "type": "PIXEL"
          },
          {
            "id": "2bbb22b2-b22bb-2bb2-22b2-222b22b222bb",
            "type": "MOBILE_APP"
          }
        ],
        "default_product_set_id": "728912bf-4402-49d9-aa38-9b60fb98ee73",
        "vertical": "COMMERCE"
      }
    }
  ]
}
```

Show more▼

This request updates the specified Catalog.

IMPORTANT! The API expects the entire object when updating any fields. Omitting attributes that have default values will reset those attributes to the default.

### Attributes that can be updated[​**](#attributes-that-can-be-updated "Copy to clipboard")

| Attribute      | Description                                                               | Required | Possible Values                                                                                                                        |
| -------------- | ------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| name           | End time                                                                  | R        |                                                                                                                                        |
| event\_sources | The Pixel IDs and/or the Snap App IDs that reports events for the Catalog | O        | {"id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa","type": "MOBILE\_APP"}, {"id": "2bbb22b2-b22bb-2bb2-22b2-222b22b222bb","type": "PIXEL"} ] |

### HTTP Request[​**](#http-request-1 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/organizations/{organization_id}/catalogs`

### Parameters[​**](#parameters-1 "Copy to clipboard")

| Parameter        | Default | Description     |
| ---------------- | ------- | --------------- |
| organization\_id |         | Organization ID |

## Get All Catalogs[​**](#get-all-catalogs "Copy to clipboard")

```
curl
"https://adsapi.snapchat.com/v1/organizations/8fdeefec-f502-4ca8-9a84-6411e0a51058/catalogs?limit=100" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
    "request_status": "SUCCESS",
    "request_id": "5d6f282800ff099634a02909d20001737e7465616d6b6f363139000161646d616e616765722d6170693a6275696c642d36373633363336342d312d3238352d300001014e",
    "catalogs": [
        {
            "sub_request_status": "SUCCESS",
            "catalog": {
                "created_at": "2020-09-29T22:34:52.540013Z",
                "updated_at": "2020-09-30T00:14:20.491333Z",
                "id": "39ae292e-7ec7-4ed7-a0c4-7567731e9c78",
                "name": "Honeybear Catalog II",
                "organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058",
                "event_sources": [
                    {
                        "id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa",
                        "type": "PIXEL"
                    },
                    {
                        "id": "fb5b83ec-c593-4a64-9c6d-a0eb9da0edba",
                        "type": "MOBILE_APP"
                    },
                    {
                        "id": "bb1b11bb-b111-1b11-1b1b-b1bb1bb1bbb",
                        "type": "PIXEL"
                    }
                ],
                "default_product_set_id": "728912bf-4402-49d9-aa38-9b60fb98ee73",
                "vertical": "COMMERCE"
            }
        },
        ...
        {
            "sub_request_status": "SUCCESS",
            "catalog": {
                "created_at": "2020-09-29T21:49:51.063514Z",
                "updated_at": "2020-09-29T21:49:51.063514Z",
                "id": "419f565a-ae00-40b5-b159-3c5b051f742a",
                "name": "Honeybear Catalog",
                "organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058",
                "default_product_set_id": "10e7d339-0ff1-434a-996a-94d34918c948",
                "vertical": "COMMERCE"
            }
        },

    ],
    "paging": {
        "next_link": "https://adsapi.snapchat.com/v1/organizations/8fdeefec-f502-4ca8-9a84-6411e0a51058/catalogs?cursor=def456&limit=100"
    }
}
```

Show more▼

This request will retrieve a list of all the catalogs within an organization

### HTTP Request[​**](#http-request-2 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/organizations/{organization_id}/catalogs`

### Parameters[​**](#parameters-2 "Copy to clipboard")

| Parameter        | Default | Description     |
| ---------------- | ------- | --------------- |
| organization\_id |         | Organization ID |

## Get a specific Catalog[​**](#get-a-specific-catalog "Copy to clipboard")

```
curl
"https://adsapi.snapchat.com/v1/catalogs/0e854f6a-523a-4f9e-8b82-5a9071e023a6" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f7ef67500ff053956b806c94a0001737e616473617069736300016275696c642d31663731616139352d312d3339312d3100010118",
  "catalogs": [
    {
      "sub_request_status": "SUCCESS",
      "catalog": {
        "created_at": "2020-09-29T22:23:37.676100Z",
        "updated_at": "2020-09-29T22:23:37.676100Z",
        "id": "0e854f6a-523a-4f9e-8b82-5a9071e023a6",
        "name": "Honeybear Catalog",
        "organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51058",
        "event_sources": [
          {
            "id": "aa1a11aa-a111-1a11-1a1a-a1aa1aa1aaa",
            "type": "PIXEL"
          }
        ],
        "default_product_set_id": "b6d35541-d5b6-4e06-a400-03f9937392cc",
        "vertical": "COMMERCE"
      }
    }
  ]
}
```

This request retrieves a specific Catalog.

### HTTP Request[​**](#http-request-3 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/catalogs/{catalog_id}`

### Parameters[​**](#parameters-3 "Copy to clipboard")

| Parameter   | Default | Description |
| ----------- | ------- | ----------- |
| catalog\_id |         | Catalog ID  |

## Delete a Catalog[​**](#delete-a-catalog "Copy to clipboard")

```
curl -X DELETE "https://adsapi.snapchat.com/v1/catalogs/bbe607b2-03ab-4387-9cb6-0cc6c2cc4b44" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f74cc3a00ff02642c414049a30001737e616473617069736300016275696c642d63326234383933652d312d3338392d300001010f",
  "catalogs": []
}
```

This request deletes a specific Catalog.

### HTTP Request[​**](#http-request-4 "Copy to clipboard")

`DELETE https://adsapi.snapchat.com/v1/catalogs/{catalog_id}`

### Parameters[​**](#parameters-4 "Copy to clipboard")

| Parameter   | Default | Description |
| ----------- | ------- | ----------- |
| catalog\_id |         | Catalog ID  |

### ERRORS[​**](#errors "Copy to clipboard")

| Error                                                    | Cause                                                                       |
| -------------------------------------------------------- | --------------------------------------------------------------------------- |
| CAT\_VALIDATION\_ERROR\_TOO\_MANY\_CATALOGS\_IN\_BATCH   | Thrown when there are too many catalogs in a batch                          |
| CAT\_VALIDATION\_ERROR\_INVALID\_PAGINATION\_READ\_LIMIT | Thrown if the read limit specified by user is invalid                       |
| CAT\_VALIDATION\_ERROR\_READ\_LIMIT\_MUST\_BE\_SPECIFIED | Thrown if only pagination cursor is provided but not an explicit read limit |
| CAT\_VALIDATION\_ERROR\_INVALID\_CURSOR                  | Thrown if the pagination cursor provided by the user is invalid             |
| NOT\_FOUND                                               | Thrown when catalog is not found                                            |
| FORBIDDEN                                                | Thrown when catalog cannot be accessed by this user                         |

## Product Feed[​**](#product-feed "Copy to clipboard")

The relationship between a Catalog and a Product feed is currently 1:1, there can only ever be one Product Feed under a Catalog.

### Product Feed attributes[​**](#product-feed-attributes "Copy to clipboard")

| Attribute         | Description                                                                                                                  | Required | Possible Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name              |                                                                                                                              | R        | max 375 characters                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| catalog\_id       | The Catalog ID                                                                                                               | R        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| status            |                                                                                                                              | O        | ACTIVE (default)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| feed\_type        | The type of Product Feed, a Primary feed can only ever have one Supplemental feed                                            | R        | PRIMARY (default), SUPPLEMENTAL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| parent\_feed\_id  | Only required when feed\_type is SUPPLEMENTAL, this attribute is the ID of the Product Feed designated as feed\_type PRIMARY | O        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| default\_currency | The Currency used by the feed using the three letter ISO 4217 code                                                           | R        | AED, AFN, ALL, AMD, ANG, AOA, ARS, AUD, AWG, AZN, BAM, BBD, BDT, BGN, BHD, BIF, BMD, BND, BOB, BOV, BRL, BSD, BTN, BWP, BYN, BZD, CAD, CDF, CHE, CHF, CHW, CLF, CLP, CNY, COP, COU, CRC, CUC, CUP, CVE, CZK, DJF, DKK, DOP, DZD, EGP, ERN, ETB, EUR, FJD, FKP, GBP, GEL, GHS, GIP, GMD, GNF, GTQ, GYD, HKD, HNL, HRK, HTG, HUF, IDR, ILS, INR, IQD, IRR, ISK, JMD, JOD, JPY, KES, KGS, KHR, KMF, KPW, KRW, KWD, KYD, KZT, LAK, LBP, LKR, LRD, LSL, LYD, MAD, MDL, MGA, MKD, MMK, MNT, MOP, MRU, MUR, MVR, MWK, MXN, MXV, MYR, MZN, NAD, NGN, NIO, NOK, NPR, NZD, OMR, PAB, PEN, PGK, PHP, PKR, PLN, PYG, QAR, RON, RSD, RUB, RWF, SAR, SBD, SCR, SDG, SEK, SGD, SHP, SLL, SOS, SRD, SSP, STN, SVC, SYP, SZL, THB, TJS, TMT, TND, TOP, TRY, TTD, TWD, TZS, UAH, UGX, USD, USN, UYI, UYU, UYW, UZS, VES, VND, VUV, WST, XAF, XBC, XCD, XOF, XPF, XSU, XUA, YER, ZAR, ZMW, ZWL |
| schedule          | Json configuration which defines the schedule for fetching the product feed                                                  | O        | See schedule attributes below                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

> Sample schedule #1 - This schedule is set to fetch a non-password protected feed 15 minutes past every hour given the America/Los\_Angeles timezone

```
"schedule": {
    "interval_type": "HOURLY",
    "timezone": "America/Los_Angeles",
    "minute": 15,
    "url": "https://example.com/product_feed.csv"
}
```

> Sample schedule #2 - This schedule is set to fetch a non-password protected every Tuesday at 6 am given the Europe/Berlin timezone, since minute is left out it defaults to 0

```
"schedule": {
    "interval_type": "WEEKLY",
    "timezone": "Europe/Berlin",
    "hour": 6,
    "day_of_week": "TUESDAY",
    "url": "https://example.com/product_feed.csv"
}
```

> Sample schedule #3 - This schedule is set to fetch a password protected FTP hosted feed on the 10th day of every month at 6:30 AM given the Europe/London timezone

```
"schedule": {
    "interval_type": "MONTHLY",
    "timezone": "Europe/London",
    "day_of_month": 10,
    "hour": 06,
    "minute": 30,
    "url": "ftp://example.com/product_feed.csv"
    "username": "H0neyBadger",
    "password": "BeezAreCool99"
}
```

### Schedule attributes[​**](#schedule-attributes "Copy to clipboard")

The schedule attribute allows you to define how often Snap should fetch your Product Feed, the attributes you can use vary depending on the interval type that you pick.

| Schedule attribute | Description                                                                                  | Required                                | Possible Values                                                |
| ------------------ | -------------------------------------------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------------- |
| url                | The FTP/SFTP/HTTP/HTTPS URL including file name where the product feed is to be fetched from | R                                       |                                                                |
| username           | The username to access the product feed                                                      | O/Required if url is password protected |                                                                |
| password           | The password to access the product feed                                                      | O/Required if url is password protected |                                                                |
| timezone           | The time zone used for the schedule, default timezone is UTC                                 | O                                       |                                                                |
| interval\_type     | The interval by which the product feed will be fetched                                       | R                                       | HOURLY, DAILY, WEEKLY, MONTHLY                                 |
| interval\_count    | Specifies number of intervals between the feed being fetched                                 | See below table                         | See below table                                                |
| day\_of\_month     | Represents a day of the month                                                                | See below table                         | 1-31                                                           |
| day\_of\_week      | Represents a day of the week                                                                 | See below table                         | MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY |
| hour               | Represents the hour setting                                                                  | See below table                         | 00-23                                                          |
| minute             | Represents the minute setting                                                                | See below table                         | 00-59                                                          |

### interval\_type required values[​**](#interval_type-required-values "Copy to clipboard")

Different interval settings require different attributes, this table outlines which attributes that can be included.

| interval\_type | day\_of\_month | day\_of\_week | hour | minute | interval\_count | interval\_count value                                      |
| -------------- | -------------- | ------------- | ---- | ------ | --------------- | ---------------------------------------------------------- |
| MONTHLY        | R              | -             | R    | R      | -               | -                                                          |
| WEEKLY         | -              | R             | R    | R      | -               | -                                                          |
| DAILY          | -              | -             | R    | R      | O               | 1-31 , specifies the number of days in between each fetch  |
| HOURLY         | -              | -             | -    | R      | O               | 1-23 , specifies the number of hours in between each fetch |

## Create a Product Feed[​**](#create-a-product-feed "Copy to clipboard")

This request creates a Product Feed, it allows for the option to specify a schedule and URL for retrieving an updated Product Feed.

### HTTP Request[​**](#http-request-5 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_feeds`

### Parameters[​**](#parameters-5 "Copy to clipboard")

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| feed\_id  |         | Feed ID     |

## Example 1 - Creating a PRIMARY Product Feed[​**](#example-1---creating-a-primary-product-feed "Copy to clipboard")

Setting up a PRIMARY feed with a scheduile

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
   -d '{"product_feeds":[{"catalog_id":"419f565a-ae00-40b5-b159-3c5b051f742a","name":"Badger Burrow supplies","default_currency":"USD","status":"ACTIVE","schedule":{"url":"ftp://93.184.216.34/timber_product_feed.csv","username":"H0neyBadger","password":"BeezAreCool99","interval_type":"HOURLY","interval_count":"1","timezone":"PST","minute":"15"}}]}' \
  "https://adsapi.snapchat.com/v1/catalogs/419f565a-ae00-40b5-b159-3c5b051f742a/product_feeds"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f74db4600ff0d85ee173e68b30001737e616473617069736300016275696c642d63326234383933652d312d3338392d3000010149",
  "product_feeds": [
    {
      "sub_request_status": "SUCCESS",
      "product_feed": {
        "created_at": "2020-09-30T19:23:51.441770Z",
        "updated_at": "2020-09-30T19:23:51.441770Z",
        "id": "63397464-b02e-4da5-93d7-fc00e4ac9a5b",
        "catalog_id": "419f565a-ae00-40b5-b159-3c5b051f742a",
        "name": "Badger Burrow supplies",
        "default_currency": "USD",
        "schedule": {
          "interval_type": "HOURLY",
          "timezone": "PST",
          "minute": 15,
          "interval_count": 1,
          "url": "ftp://93.184.216.34/timber_product_feed.csv"
        }
      }
    }
  ]
}
```

## Example 2 - Creating a SUPPLEMENTAL Product Feed[​**](#example-2---creating-a-supplemental-product-feed "Copy to clipboard")

Setting up a Supplemental feed with a schedule, the request uses the Product Feed ID of the Product Feed created in example 1; 63397464-b02e-4da5-93d7-fc00e4ac9a5b , setting this as the value of the parent\_feed\_id.

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
   -d '{"product_feeds":[{"catalog_id":"419f565a-ae00-40b5-b159-3c5b051f742a",
"name":"Supplemental feed for badgers","schedule":{"url":"https://example.com/productfeeds/badger_product_feed.csv","interval_type":"DAILY","timezone":"Europe/London","hour":21,"minute":8},"feed_type":"SUPPLEMENTAL","parent_feed_id":"63397464-b02e-4da5-93d7-fc00e4ac9a5b"}]}' \
  "https://adsapi.snapchat.com/v1/catalogs/419f565a-ae00-40b5-b159-3c5b051f742a/product_feeds"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "8501b552-e7b2-4a19-8efa-8a6f4d6eade7",
  "product_feeds": [
    {
      "sub_request_status": "SUCCESS",
      "product_feed": {
        "created_at": "2024-12-30T15:43:39.480202Z",
        "updated_at": "2024-12-30T15:43:39.480202Z",
        "id": "22b2bda4-926d-44ed-9a47-ddd667292ee2",
        "catalog_id": "419f565a-ae00-40b5-b159-3c5b051f742a",
        "name": "Supplemental feed for badgers",
        "default_currency": "USD",
        "schedule": {
          "timezone": "Europe/London",
          "hour": 21,
          "minute": 8,
          "interval_count": 1,
          "url": "https://example.com/productfeeds/badger_product_feed.csv",
          "interval_type": "DAILY"
        },
        "feed_type": "SUPPLEMENTAL",
        "parent_feed_id": "63397464-b02e-4da5-93d7-fc00e4ac9a5b",
        "source": "EXTERNAL_URL"
      }
    }
  ]
}
```

## Update a Product Feed[​**](#update-a-product-feed "Copy to clipboard")

This request updates a specific Product Feed.

### HTTP Request[​**](#http-request-6 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_feeds`

### Parameters[​**](#parameters-6 "Copy to clipboard")

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| feed\_id  |         | Feed ID     |

```
curl -X PUT \
  -d '{"product_feeds":[{"id":"b5139779-d001-4f12-ae33-d86a2faf05a6","catalog_id":"79ae292e-7ec7-4ed7-a0c4-7567731e9c78","name":"Badger Burrow supplies","default_currency":"GBP","status":"ACTIVE","schedule":{"url":"ftp://93.184.216.34/timber_product_feed.csv","username":"H0neyBadger","password":"BeezAreCool99","interval_type":"HOURLY","interval_count":"4","timezone":"PST","hour":"12","minute":"30"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/39ae292e-7ec7-4ed7-a0c4-7567731e9c78/product_feeds
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f74bfb500ff05f08282c21d6d0001737e616473617069736300016275696c642d63326234383933652d312d3338392d300001012e",
  "product_feeds": [
    {
      "sub_request_status": "SUCCESS",
      "product_feed": {
        "created_at": "2020-09-30T16:09:20.748830Z",
        "updated_at": "2020-09-30T17:26:13.749843Z",
        "id": "b5139779-d001-4f12-ae33-d86a2faf05a6",
        "catalog_id": "79ae292e-7ec7-4ed7-a0c4-7567731e9c78",
        "name": "Badger Burrow supplies",
        "default_currency": "GBP",
        "schedule": {
          "interval_type": "HOURLY",
          "timezone": "PST",
          "minute": 30,
          "interval_count": 4,
          "url": "ftp://93.184.216.34/timber_product_feed.csv"
        }
      }
    }
  ]
}
```

## Get all Product Feeds[​**](#get-all-product-feeds "Copy to clipboard")

This request lists all Product Feeds under the Catalog, at the moment there can only be one Product Feed under the catalog.

### HTTP Request[​**](#http-request-7 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_feeds`

### Parameters[​**](#parameters-7 "Copy to clipboard")

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| feed\_id  |         | Feed ID     |

```
curl
"https://adsapi.snapchat.com/v1/catalogs/19bc3acf-20ce-444f-9829-c3e635ead3a9/product_feeds" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f74d7e000ff0ec7804b0e6f540001737e616473617069736300016275696c642d63326234383933652d312d3338392d3000010105",
  "product_feeds": [
    {
      "sub_request_status": "SUCCESS",
      "product_feed": {
        "created_at": "2020-09-30T18:49:46.429529Z",
        "updated_at": "2020-09-30T18:49:54.681827Z",
        "id": "72cffebf-b91b-4af7-a8b9-d2a91e51b456",
        "catalog_id": "19bc3acf-20ce-444f-9829-c3e635ead3a9",
        "name": "Badger Burrow supplies",
        "default_currency": "EUR",
        "schedule": {
          "interval_type": "WEEKLY",
          "timezone": "CET",
          "hour": 6,
          "interval_count": 1,
          "day_of_week": "TUESDAY",
          "url": "ftp://93.184.216.34/timber_product_feed.csv"
        }
      }
    }
  ]
}
```

## Get a specific Product Feed[​**](#get-a-specific-product-feed "Copy to clipboard")

This request returns a specific Product Feed based on the Product Feed id.

### HTTP Request[​**](#http-request-8 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/product_feeds/{product_feed_id}`

### Parameters[​**](#parameters-8 "Copy to clipboard")

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| feed\_id  |         | Feed ID     |

```
curl
"https://adsapi.snapchat.com/v1/product_feeds/b5139779-d001-4f12-ae33-d86a2faf05a9" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f74d7f300ff025b1dcfd518760001737e616473617069736300016275696c642d63326234383933652d312d3338392d3000010136",
  "product_feeds": [
    {
      "sub_request_status": "SUCCESS",
      "product_feed": {
        "created_at": "2020-09-30T16:09:20.748830Z",
        "updated_at": "2020-09-30T17:26:51.410921Z",
        "id": "b5139779-d001-4f12-ae33-d86a2faf05a9",
        "catalog_id": "39ae292e-7ec7-4ed7-a0c4-7567731e9c78",
        "name": "Badger Burrow Supplies",
        "default_currency": "GBP",
        "schedule": {
          "interval_type": "HOURLY",
          "timezone": "PST",
          "minute": 30,
          "interval_count": 4,
          "url": "ftp://93.184.216.34/timber_product_feed.csv"
        }
      }
    }
  ]
}
```

## Delete a Product Feed[​**](#delete-a-product-feed "Copy to clipboard")

This request deletes a specific Product Feed.

### HTTP Request[​**](#http-request-9 "Copy to clipboard")

`DELETE https://adsapi.snapchat.com/v1/product_feeds/{product_feed_id}`

### Parameters[​**](#parameters-9 "Copy to clipboard")

| Parameter         | Default | Description |
| ----------------- | ------- | ----------- |
| product\_feed\_id |         | Feed ID     |

```
curl -X DELETE "https://adsapi.snapchat.com/v1/product_feeds/ab2ac629-b218-4699-9e19-6946d17faaa3" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f74d24400ff06f46ef9a8b6c00001737e616473617069736300016275696c642d63326234383933652d312d3338392d3000010155",
  "product_feeds": []
}
```

## Feed Upload[​**](#feed-upload "Copy to clipboard")

A Feed Upload is an individual upload of new data to the Product feed, when using the Product Feed **schedule** attribute the Feed Uploads are created automatically by the API at the set timings as specified by the **schedule** setting.

It's possible to create a Feed Upload without using the **schedule** attribute, this is suitable for feeds that remain largely static and only need to be updated occasionally. Such an upload is referred to as a one time upload, one time uploads can only happen in product feeds where there is no **schedule** attribute defined.

### Feed Upload attributes[​**](#feed-upload-attributes "Copy to clipboard")

| Attribute    | Description                                                                                                                                                                                                                                                                     | Required                                | Possible Values                                      |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | ---------------------------------------------------- |
| url          | The FTP/SFTP/HTTP/HTTPS URL including file name where the product feed is to be fetched from                                                                                                                                                                                    | R                                       |                                                      |
| update\_type | Indicates the type of update, REPLACE means existing product feed will be replaced by the new file, UPSERT means products in the uploaded file will be updated or added to the product feed, any products already in the product feed but missing in the file will be preserved | R                                       | REPLACE, UPSERT                                      |
| username     | The username to access the product feed                                                                                                                                                                                                                                         | O/Required if url is password protected |                                                      |
| password     | The password to access the product feed                                                                                                                                                                                                                                         | O/Required if url is password protected |                                                      |
| id           | The id of the upload                                                                                                                                                                                                                                                            | Read only                               |                                                      |
| feed\_id     | The product feed id                                                                                                                                                                                                                                                             | Read only                               |                                                      |
| status       | Indicates the current status of the upload                                                                                                                                                                                                                                      | Read only                               | INITIALIZED, FETCHING, PROCESSING, COMPLETE, ERRORED |
| summary      | A summary of the items affected by the upload including errors and recommendations                                                                                                                                                                                              | Read only                               |                                                      |

### Feed Upload Status[​**](#feed-upload-status "Copy to clipboard")

| Status attribute | Description                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------- |
| INITIALIZED      | The feed upload has been created and is expected to start downloading soon                |
| FETCHING         | The file is currently being downloaded                                                    |
| PROCESSING       | The file is downloaded and the catalog is being updated                                   |
| COMPLETE         | The file was downloaded and the catalog was updated                                       |
| ERRORED          | All products in the upload failed because of a problem with the download or with the file |

### Feed Upload Summary[​**](#feed-upload-summary "Copy to clipboard")

| Summary attribute     | Description                                      | Possible Values                |
| --------------------- | ------------------------------------------------ | ------------------------------ |
| total\_items          | Total number of items affected by the upload     |                                |
| items\_modified       | Number of items that were modified by the upload |                                |
| items\_deleted        | Number of items that were deleted by the upload  |                                |
| items\_errored        | Number of items that has an error                |                                |
| items\_with\_warnings | Number of items that have a warning              |                                |
| issues\_summary       | Summary of all errors and recommendations        | see errors and recommendations |

### Errors and Recommendations[​**](#errors-and-recommendations "Copy to clipboard")

| Recommendation                                         | Description                                                       |
| ------------------------------------------------------ | ----------------------------------------------------------------- |
| CAT\_RECOMMENDATION\_MISSING\_APP\_INSTALL\_PROPERTIES | Properties required to run App Install Ads haven't been provided. |
| CAT\_RECOMMENDATION\_MISSING\_DEEP\_LINK\_PROPERTIES   | Properties required to run Deep Link Ads haven't been provided.   |

| Error                                                                              | Description                                                         |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| CAT\_VALIDATION\_ERROR\_CATALOG\_ID\_INVALID                                       | Catalog id is invalid/malformed                                     |
| CAT\_VALIDATION\_ERROR\_EVENT\_SOURCE\_ID\_INVALID                                 | Event source id is invalid/malformed                                |
| CAT\_VALIDATION\_ERROR\_FEED\_ID\_INVALID                                          | Feed id is invalid/malformed                                        |
| CAT\_VALIDATION\_ERROR\_UPLOAD\_ID\_INVALID                                        | Upload id is invalid/malformed                                      |
| CAT\_VALIDATION\_ERROR\_FILTER\_ID\_INVALID                                        | Filter id is invalid/malformed                                      |
| CAT\_VALIDATION\_ERROR\_ORGANIZATION\_ID\_INVALID                                  | Organization id is invalid/malformed                                |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_SET\_ID\_INVALID                                  | Product set id is invalid/malformed                                 |
| CAT\_VALIDATION\_ERROR\_SNAP\_PRODUCT\_ID\_INVALID                                 | Snap product id is invalid                                          |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_SCAN\_FILTER\_INVALID                             | Product scan filter is invalid                                      |
| CAT\_VALIDATION\_ERROR\_REQUIRED\_INPUT\_PARAMETER\_EMPTY                          | Required parameter is empty                                         |
| CAT\_VALIDATION\_ERROR\_REQUIRED\_INPUT\_PARAMETER\_NULL                           | Required parameter cannot be null                                   |
| CAT\_VALIDATION\_ERROR\_DUPLICATE\_PRODUCT                                         | Duplicate Product detected. Please make sure product 'id' is unique |
| CAT\_VALIDATION\_ERROR\_DEEP\_LINK\_INVALID                                        | Link is invalid                                                     |
| CAT\_VALIDATION\_ERROR\_IMAGE\_LINK\_INVALID                                       | Image Link must be a well formed URL                                |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_TYPE\_INVALID                                     | Product Type is invalid                                             |
| CAT\_VALIDATION\_ERROR\_BRAND\_INVALID                                             | Brand is invalid                                                    |
| CAT\_VALIDATION\_ERROR\_ICON\_MEDIA\_URL\_INVALID                                  | Icon Media Link must be a well formed URL                           |
| CAT\_VALIDATION\_ERROR\_DEEP\_LINK\_APP\_NAME\_INVALID                             | App Name is invalid                                                 |
| CAT\_VALIDATION\_ERROR\_DEEP\_LINK\_ANDROID\_INFO\_INVALID                         | Android Information is invalid/malformed                            |
| CAT\_VALIDATION\_ERROR\_DEEP\_LINK\_STORE\_ID\_INVALID                             | Apple Store ID is invalid/malformed                                 |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_LINK\_INVALID                                     | Product Link must be a well formed URL                              |
| CAT\_VALIDATION\_ERROR\_MOBILE\_LINK\_INVALID                                      | Mobile Link must be a well formed URL                               |
| CAT\_VALIDATION\_ERROR\_ADDITIONAL\_IMAGES\_LINK\_INVALID                          | The additional image Link must be a well formed URL                 |
| CAT\_VALIDATION\_ERROR\_ADDITIONAL\_IMAGES\_TAG\_INVALID                           | Image Tags for additional images is not valid                       |
| CAT\_VALIDATION\_ERROR\_TOO\_MANY\_TAGS                                            | Too many tags have been used for a product                          |
| CAT\_VALIDATION\_ERROR\_TOO\_MANY\_ADDITIONAL\_IMAGES                              | Too many additional images have been used for a product             |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_CONDITION\_INVALID                                | Product condition value is invalid                                  |
| CAT\_VALIDATION\_ERROR\_AVAILABILITY\_INVALID                                      | Product availability value is invalid                               |
| CAT\_VALIDATION\_ERROR\_ADULT\_INVALID                                             | Adult value is invalid                                              |
| CAT\_VALIDATION\_ERROR\_REQUIRED\_INPUT\_PARAMETER\_TOO\_LARGE                     | Parameter is too large                                              |
| CAT\_VALIDATION\_ERROR\_SALE\_PRICE\_EFFECTIVE\_DATE\_INVALID                      | Sale Price Effective Date is invalid/malformed                      |
| CAT\_VALIDATION\_ERROR\_GTIN\_INVALID                                              | GTIN value is invalid                                               |
| CAT\_VALIDATION\_ERROR\_MPN\_INVALID                                               | MPN value is invalid                                                |
| CAT\_VALIDATION\_ERROR\_COLOR\_INVALID                                             | Color value is invalid                                              |
| CAT\_VALIDATION\_ERROR\_GENDER\_INVALID                                            | Gender value is invalid                                             |
| CAT\_VALIDATION\_ERROR\_MATERIAL\_INVALID                                          | Material value is invalid                                           |
| CAT\_VALIDATION\_ERROR\_PATTERN\_INVALID                                           | Pattern is value invalid                                            |
| CAT\_VALIDATION\_ERROR\_SIZE\_INVALID                                              | Size value is invalid                                               |
| CAT\_VALIDATION\_ERROR\_ITEM\_GROUP\_ID\_INVALID                                   | Item Group ID is invalid                                            |
| CAT\_VALIDATION\_ERROR\_CUSTOM\_LABEL\_INVALID                                     | Custom Label is invalid                                             |
| CAT\_VALIDATION\_ERROR\_REQUIRED\_INPUT\_PARAMETER\_MALFORMED                      | Required input parameter is malformed                               |
| CAT\_VALIDATION\_ERROR\_REQUIRED\_INPUT\_PARAMETER\_TOO\_SMALL                     | Required input parameter is too small                               |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_PRICE\_INVALID                                    | Price is invalid/malformed                                          |
| CAT\_VALIDATION\_ERROR\_SALE\_PRICE\_INVALID                                       | Sale Price is invalid/malformed                                     |
| CAT\_VALIDATION\_EXPIRATION\_DATE\_INVALID                                         | Expiration Date is invalid/malformed                                |
| CAT\_VALIDATION\_ERROR\_INVALID\_GOOGLE\_PRODUCT\_CATEGORY                         | Google product category is invalid/malformed                        |
| CAT\_VALIDATION\_ERROR\_AVAILABILITY\_RADIUS\_INVALID                              | Availability Radius is invalid/malformed                            |
| CAT\_VALIDATION\_ERROR\_GEOGRAPHIC\_COORDINATES\_INVALID                           | Geographic Coordinates are invalid/malformed                        |
| CAT\_VALIDATION\_ERROR\_AVAILABILITY\_RADIUS\_AND\_GEOGRAPHIC\_COORDINATE\_MISSING | Availability Radius and geographic coordinates are both required    |
| CAT\_FX\_RATE\_NOT\_SUPPORTED                                                      | The provided currency is currently not supported in our Fx Service  |
| CAT\_SALE\_PRICE\_EQUAL\_OR\_GREATER\_THAN\_PRICE                                  | Sale price is greater than or equal to the regular price            |
| CAT\_VALIDATION\_ERROR\_AGE\_GROUP\_INVALID                                        | Age Group is invalid                                                |
| CAT\_VALIDATION\_ERROR\_CURRENCY\_INVALID                                          | Currency Code is invalid/malformed                                  |
| CAT\_VALIDATION\_ERROR\_DESCRIPTION\_INVALID                                       | Description is invalid                                              |
| CAT\_VALIDATION\_ERROR\_TITLE\_INVALID                                             | Title is invalid.                                                   |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_ID\_INVALID                                       | Product 'ID' is invalid                                             |
| CAT\_FEED\_FILE\_SIZE\_TOO\_LARGE                                                  | The file is above the 14 gb file size for product feeds             |
| CAT\_FEED\_FILE\_NO\_DATA                                                          | File containing feed is empty or cannot be fully parsed             |

## Get all Feed Uploads[​**](#get-all-feed-uploads "Copy to clipboard")

This request lists the 200 latest Feed Uploads for the Product feed in order of creation.

### HTTP Request[​**](#http-request-10 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/product_feeds/{product_feed_id}/feed_uploads`

### Parameters[​**](#parameters-10 "Copy to clipboard")

| Parameter         | Default | Description |
| ----------------- | ------- | ----------- |
| product\_feed\_id |         | Feed ID     |

```
curl
"https://adsapi.snapchat.com/v1/product_feeds/c03a1fd9-97f2-4f87-a1c2-7696a8d6bde8/feed_uploads" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f7e5a1b00ff0d38ed96d3af7c0001737e616473617069736300016275696c642d31663731616139352d312d3339312d3100010105",
  "feed_uploads": [
    {
      "sub_request_status": "SUCCESS",
      "feed_upload": {
        "created_at": "2020-10-08T00:15:06.631226Z",
        "updated_at": "2020-10-08T00:15:06.631226Z",
        "id": "f5e58ff4-1014-401a-baeb-5866e515deb0",
        "feed_id": "c03a1fd9-97f2-4f87-a1c2-7696a8d6bde8",
        "summary": {
          "issues_summary": {}
        },
        "url": "https://www.example.com/productfeed/timber_product_feed.csv",
        "update_type": "REPLACE",
        "status": "INITIALIZED"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "feed_upload": {
        "created_at": "2020-10-07T23:15:00.702Z",
        "updated_at": "2020-10-07T23:15:35.624449Z",
        "id": "0aea4326-80cf-49de-9555-6d7c01566d9d",
        "feed_id": "c03a1fd9-97f2-4f87-a1c2-7696a8d6bde8",
        "summary": {
          "total_items": 16,
          "items_modified": 16,
          "issues_summary": {
            "recommendations": {
              "CAT_RECOMMENDATION_MISSING_APP_INSTALL_PROPERTIES": 5,
              "CAT_RECOMMENDATION_MISSING_DEEP_LINK_PROPERTIES": 5
            }
          }
        },
        "url": "https://www.example.com/productfeed/timber_product_feed.csv",
        "update_type": "REPLACE",
        "status": "COMPLETE"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "feed_upload": {
        "created_at": "2020-10-07T22:15:01.366260Z",
        "updated_at": "2020-10-07T22:15:32.186709Z",
        "id": "6d3e1ecd-362a-4386-b2b7-71b199d20c5b",
        "feed_id": "c03a1fd9-97f2-4f87-a1c2-7696a8d6bde8",
        "summary": {
          "total_items": 7,
          "items_modified": 7,
          "issues_summary": {
            "recommendations": {
              "CAT_RECOMMENDATION_MISSING_APP_INSTALL_PROPERTIES": 7,
              "CAT_RECOMMENDATION_MISSING_DEEP_LINK_PROPERTIES": 7
            }
          }
        },
        "url": "https://www.example.com/productfeed/timber_product_feed.csv",
        "update_type": "REPLACE",
        "status": "COMPLETE"
      }
    }
  ]
}
```

Show more▼

## Create a Feed Upload[​**](#create-a-feed-upload "Copy to clipboard")

The Create Feed upload request is used to create a one off Feed Upload for a Product Feed where the schedule attribute has not been defined, this is also sometimes referred to as an "on-demand" upload or one-time upload.

When using the `update_type` UPSERT option it's possible to delete items from the current product feed, to achieve this the catalog itself needs to include a `delete` column per item. Items that should be deleted should contain a boolean to indicate whether they should be deleted or not. An empty cell is treated as false, items with an empty cell for the `delete` column will not be deleted.

1. Create a Product Feed without the **schedule** attribute.
2. Create a Feed Upload specifying **url** and **update\_type**, if the url is password protected **username** and **password** are required.

### Body[​**](#body "Copy to clipboard")

| Attribute    | Description                                                                                                                                                                                                                                                                     | Required                                | Possible Values |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| url          | The FTP/SFTP/HTTP/HTTPS URL including file name where the product feed is to be fetched from                                                                                                                                                                                    | R                                       |                 |
| update\_type | Indicates the type of update, REPLACE means existing product feed will be replaced by the new file, UPSERT means products in the uploaded file will be updated or added to the product feed, any products already in the product feed but missing in the file will be preserved | R                                       | REPLACE, UPSERT |
| username     | The username to access the product feed                                                                                                                                                                                                                                         | O/Required if url is password protected |                 |
| password     | The password to access the product feed                                                                                                                                                                                                                                         | O/Required if url is password protected |                 |

This API request cannot be used to create a Feed Upload for a Product Feed that contains the **schedule** attribute.

### HTTP Request[​**](#http-request-11 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/product_feeds/{product_feed_id}/feed_uploads`

### Parameters[​**](#parameters-11 "Copy to clipboard")

| Parameter         | Default | Description |
| ----------------- | ------- | ----------- |
| product\_feed\_id |         | Feed ID     |

### Example 1 - Feed upload using `update_type` REPLACE[​**](#example-1---feed-upload-using-update_type-replace "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"product_feeds":[{"catalog_id":"7ae3e924-dc70-48f6-9733-4d009d4f2152","name":"The No Schedule Feed","default_currency":"EUR","status":"ACTIVE"}]}' \
  "https://adsapi.snapchat.com/v1/catalogs/7ae3e924-dc70-48f6-9733-4d009d4f2152/product_feeds"
```

> The above request creates a Product Feed without the **scheduling** attribute, a prerequisite for creating a Feed Upload:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f7e532800ff070665a0c9d0a00001737e616473617069736300016275696c642d31663731616139352d312d3339312d310001010b",
  "product_feeds": [
    {
      "sub_request_status": "SUCCESS",
      "product_feed": {
        "created_at": "2020-10-07T23:45:44.925724Z",
        "updated_at": "2020-10-07T23:45:44.925724Z",
        "id": "c79a127a-3ff2-4278-ae5a-f3f35f4093ae",
        "catalog_id": "7ae3e924-dc70-48f6-9733-4d009d4f2152",
        "name": "The No Schedule Feed",
        "default_currency": "EUR"
      }
    }
  ]
}
```

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
   -d '{"feed_uploads":[{"url":"ftp://93.184.216.34/timber_product_feed.csv","username":"H0neyBadger","password":"BeezAreCool99","update_type":"REPLACE"}]}' \
   "https://adsapi.snapchat.com/v1/product_feeds/c79a127a-3ff2-4278-ae5a-f3f35f4093ae/feed_uploads"
```

> The above request creates a one time upload of the designated file to the Product feed, the **update\_type** REPLACE value stipulates all items in the current feed will be replaced by the items in the new file:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f7db87900ff0627f67519a13a0001737e616473617069736300016275696c642d31663731616139352d312d3339312d3100010121",
  "feed_uploads": [
    {
      "sub_request_status": "SUCCESS",
      "feed_upload": {
        "created_at": "2020-10-07T12:45:45.884998Z",
        "updated_at": "2020-10-07T12:45:45.884998Z",
        "id": "2c2a503a-01cf-4695-986b-b8281e7136e2",
        "feed_id": "c79a127a-3ff2-4278-ae5a-f3f35f4093ae",
        "summary": {
          "issues_summary": {}
        },
        "url": "ftp://93.184.216.34/timber_product_feed.csv",
        "update_type": "REPLACE",
        "status": "INITIALIZED"
      }
    }
  ]
}
```

### Example 2 - Feed upload using `update_type` UPSERT with deletion[​**](#example-2---feed-upload-using-update_type-upsert-with-deletion "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
   -d '{"feed_uploads":[{"url":"ftp://93.184.216.34/tree_logs_product_feed.csv","username":"H0neyBadger","password":"BeezAreCool99","update_type":"UPSERT"}]}' \
   "https://adsapi.snapchat.com/v1/product_feeds/c89a127a-3ff2-4278-ae5a-f3f35f4093ae/feed_uploads"
```

> The above request creates a one time upload of the designated file to the Product feed, the **update\_type** UPSERT value stipulates all new items in the uploaded feed will be added, items already present in the Product feed will be preserved and items marked as true in the `delete` column of the feed will be deleted:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f7db87900ff0627f67519a13a0001737e616473617069736300016275696c642d31663731616139352d312d3339312d3100010121",
  "feed_uploads": [
    {
      "sub_request_status": "SUCCESS",
      "feed_upload": {
        "created_at": "2026-03-07T12:45:45.884998Z",
        "updated_at": "2026-03-07T12:45:45.884998Z",
        "id": "2c2a503a-01cf-4695-986b-b8281e7136e2",
        "feed_id": "c89a127a-3ff2-4278-ae5a-f3f35f4093ae",
        "summary": {
          "total_items": 4999,
          "items_modified": 4399,
          "items_deleted": 600
        },
        "url": "ftp://93.184.216.34/tree_logs_product_feed.csv",
        "update_type": "UPSERT",
        "status": "COMPLETE"
      }
    }
  ]
}
```

## Get a Feed Upload[​**](#get-a-feed-upload "Copy to clipboard")

This request will fetch a specific Feed upload, the Feed upload contains a summary of any recommendations or feedback for the latest executed upload.

### HTTP Request[​**](#http-request-12 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/product_feeds/{product_feed_id}/feed_uploads`

### Parameters[​**](#parameters-12 "Copy to clipboard")

| Parameter         | Default | Description |
| ----------------- | ------- | ----------- |
| product\_feed\_id |         | Feed ID     |

```
curl
"https://adsapi.snapchat.com/v1/feed_uploads/ea7534f3-5576-4698-b48c-5a955aca0747" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above request returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5f7d150400ff0b8aba6ba67c710001737e616473617069736300016275696c642d31663731616139352d312d3339312d3100010121",
  "feed_uploads": [
    {
      "sub_request_status": "SUCCESS",
      "feed_upload": {
        "created_at": "2020-10-06T04:00:06.146753Z",
        "updated_at": "2020-10-06T04:03:06.001196Z",
        "id": "ea7534f3-5576-4698-b48c-5a955aca0747",
        "feed_id": "72cffebf-b91b-4af7-a8b9-d2a91e51b456",
        "summary": {
          "total_items": 7,
          "items_modified": 7,
          "issues_summary": {
            "recommendations": {
              "CAT_RECOMMENDATION_MISSING_APP_INSTALL_PROPERTIES": 7,
              "CAT_RECOMMENDATION_MISSING_DEEP_LINK_PROPERTIES": 7
            }
          }
        },
        "url": "ftp://93.184.216.34/timber_product_feed.csv",
        "update_type": "REPLACE",
        "status": "COMPLETE"
      }
    }
  ]
}
```

## Catalog Diagnostics[​**](#catalog-diagnostics "Copy to clipboard")

```
curl -X POST \
  -d '{"facets": [{"property": "BRAND"}], "filter": {"AVAILABILITY": {"EQ": "IN_STOCK"}}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/f1180af0-949b-4439-8f62-021ac96cfcff
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ed4fe0a00ff00ff18b512bc3ae30001737e616473617069736300016275696c642d36653163373061642d312d3335352d3000010154",
  "summary": {
    "total_products": {
      "count": "100",
      "relation": "EQ"
    }
  },
  "facets": [
    {
      "facet": {
        "property": "BRAND"
      },
      "values": [
        {
          "name": "Farmani",
          "count": "89"
        },
        {
          "name": "Rolo Ralph",
          "count": "10"
        },
        {
          "name": "Thomas Hillgren",
          "count": "1"
        }
      ]
    }
  ]
}
```

Show more▼

Catalog diagnostics allows you to group existing items given the properties you define, either for an entire Catalog, or for a single Product Set.

The `facets` body allows you to specify a property to group items by. You can also use a single AND/OR operator to select up to ten additional item properties, this is defined within the `filter` part the request, you can filter by up to ten item properties using AND/OR.

If you want to keep the grouping to a single Product Set you can do so by using the `product_set_id` within the `filter` part of the request.

### HTTP Request[​**](#http-request-13 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/facets?limit=100`

### Parameters[​**](#parameters-13 "Copy to clipboard")

| Parameter   | Required | Description                                              |
| ----------- | -------- | -------------------------------------------------------- |
| catalog\_id | R        | Catalog ID                                               |
| limit       | O        | Integer, min 1, max 50, the number of groupings returned |

### Attributes[​**](#attributes-1 "Copy to clipboard")

These attributes can be used within the `facets` part of

| Attribute | Description                                                | Required | Possible values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| --------- | ---------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| property  | The property you want to group products by                 | R        | AGE\_GROUP, AVAILABILITY, BASE\_PRICE\_CURRENCY, BRAND, COLOR, CONDITION, CUSTOM\_LABEL\_0, CUSTOM\_LABEL\_1, CUSTOM\_LABEL\_2, CUSTOM\_LABEL\_3, CUSTOM\_LABEL\_4, GENDER, GOOGLE\_PRODUCT\_CATEGORY, ITEM\_GROUP\_ID, MATERIAL, PATTERN, PRICE\_CURRENCY, PRODUCT\_TYPE, SIZEEL\_3, CUSTOM\_LABEL\_4, GOOGLE\_PRODUCT\_CATEGORY, ITEM\_GROUP\_ID, MATERIAL, PATTERN, SALE\_PRICE\_CURRENCY, SIZE, AGE\_GROUP, AVAILABILITY, COLOR, CONDITION, GENDER, PRICE\_CURRENCY, LOYALTY\_PROGRAM, ACTIVITY, LOCALITY, POSTAL\_CODE, COUNTRY\_CODE, ORIGIN\_AIRPORT, DESTINATION\_AIRPORT, ORIGIN\_CITY, DESTINATION\_CITY |
| filter    | Optional filtering, can use one logical operator (AND, OR) | O        | PRODUCT\_SET\_ID, AGE\_GROUP, AVAILABILITY, BRAND, COLOR, CONDITION, CUSTOM\_LABEL\_0, CUSTOM\_LABEL\_1, CUSTOM\_LABEL\_2, CUSTOM\_LABEL\_3, CUSTOM\_LABEL\_4, GENDER, GOOGLE\_PRODUCT\_CATEGORY, ITEM\_GROUP\_ID, MATERIAL, PATTERN, PRICE\_CURRENCY, PRODUCT\_TYPE, SIZE, BASE\_PRICE\_AMOUNT, SALE\_PRICE\_AMOUNT, NEIGHBORHOOD, STAR\_RATING, LOYALTY\_PROGRAM, ACTIVITY, LOCALITY, POSTAL\_CODE, COUNTRY\_CODE, NUMBER\_OF\_RATERS, GUEST\_RATING\_SCORE, ORIGIN\_AIRPORT, DESTINATION\_AIRPORT, ORIGIN\_CITY, DESTINATION\_CITY                                                                              |

### Filter Operator[​**](#filter-operator "Copy to clipboard")

| Operator         | Description                                                                                           | Can be used with       |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------- |
| EQ               | Equal to                                                                                              | Integer, Float, String |
| NEQ              | Not Equal to                                                                                          | Integer, Float, String |
| GT               | Greater than                                                                                          | Integer, Float         |
| GTE              | Greater than or equal to                                                                              | Integer, Float         |
| LT               | Less than                                                                                             | Integer, Float         |
| LTE              | Less than or equal to                                                                                 | Integer, Float         |
| CONTAINS         | Contains                                                                                              | String                 |
| NOT\_CONTAINS    | Does not contain                                                                                      | String                 |
| I\_CONTAINS      | Contains - Case insensitive                                                                           | String                 |
| I\_NOT\_CONTAINS | Does not contain - Case insensitive                                                                   | String                 |
| STARTS\_WITH     | Starts with                                                                                           | String                 |
| I\_STARTS\_WITH  | Starts with - Case insensitive                                                                        | String                 |
| IS\_ANY          | Is any of the list. Only works with strings containing alphanumeric characters                        | List of Strings        |
| IS\_NOT\_ANY     | Is not any of the list. Only works with strings containing alphanumeric characters                    | List of Strings        |
| I\_IS\_ANY       | Is any of the list - Case insensitive. Only works with strings containing alphanumeric characters     | List of Strings        |
| I\_IS\_NOT\_ANY  | Is not any of the list - Case insensitive. Only works with strings containing alphanumeric characters | List of Strings        |

## Example 1 - Diagnostics[​**](#example-1---diagnostics "Copy to clipboard")

### Diagnostics for a single Product Set using product\_set\_id[​**](#diagnostics-for-a-single-product-set-using-product_set_id "Copy to clipboard")

```
curl -X POST \
  -d '{"facets": [{"property": "BRAND"}], "filter": {"PRODUCT_SET_ID": {"EQ": "99246572-4c2b-4e66-935c-1b1ee1ea2360"}}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8318ff5c-78f7-47db-8a32-675f0b787c75/facets?limit=50
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ed517ff0000ff0a11b020203f100001737e616473617069736300016275696c642d36653163373061642d312d3335352d300001014f",
  "summary": {
    "total_products": {
      "count": "33",
      "relation": "EQ"
    }
  },
  "facets": [
    {
      "facet": {
        "property": "BRAND"
      },
      "values": [
        {
          "name": "Rolo Ralph",
          "count": "33"
        }
      ]
    }
  ]
}
```

## Example 2 - Diagnostics[​**](#example-2---diagnostics "Copy to clipboard")

### Diagnostics using several AND operators (gender, availablity, size)[​**](#diagnostics-using-several-and-operators-gender-availablity-size "Copy to clipboard")

```
curl -X POST \
  -d '{"facets": [{"property": "BRAND"}], "filter": {"AND": [{"GENDER": {"EQ": "UNISEX"}},{"AVAILABILITY": {"EQ": "IN_STOCK"}},{"SIZE": {"EQ": "M"}}]}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8318ff5c-78f7-47db-8a32-675f0b787c75/facets?limit=50
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ed5252800ff0e424ba54e30da0001737e616473617069736300016275696c642d36653163373061642d312d3335352d3000010115",
  "summary": {
    "total_products": {
      "count": "11",
      "relation": "EQ"
    }
  },
  "facets": [
    {
      "facet": {
        "property": "BRAND"
      },
      "values": [
        {
          "name": "Rolo Ralph",
          "count": "11"
        }
      ]
    }
  ]
}
```

## Example 3 - Diagnostics[​**](#example-3---diagnostics "Copy to clipboard")

### Diagnostics using several AND operators (product\_set\_id, gender, availablity, size)[​**](#diagnostics-using-several-and-operators-product_set_id-gender-availablity-size "Copy to clipboard")

```
curl -X POST \
  -d '{"facets": [{"property": "BRAND"}], "filter": {"AND": [{"PRODUCT_SET_ID": {"EQ":"99246572-4c2b-4e66-935c-1b1ee1ea2360"}},{"GENDER": {"EQ": "UNISEX"}},{"AVAILABILITY": {"EQ": "IN_STOCK"}},{"SIZE": {"EQ": "M"}}]}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8318ff5c-78f7-47db-8a32-675f0b787c75/facets?limit=50
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ed5252800ff0e424ba54e30da0001737e616473617069736300016275696c642d36653163373061642d312d3335352d3000010115",
  "summary": {
    "total_products": {
      "count": "11",
      "relation": "EQ"
    }
  },
  "facets": [
    {
      "facet": {
        "property": "BRAND"
      },
      "values": [
        {
          "name": "Rolo Ralph",
          "count": "11"
        }
      ]
    }
  ]
}
```

## Product Search[​**](#product-search "Copy to clipboard")

The product search is used to search a catalog for products given a provided filter, each level of the filter can only have one operator and we allow up to two levels of nesting, for each operator we can have up to 10 fields

### HTTP Request[​**](#http-request-14 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/products/search`

### Request Parameters[​**](#request-parameters "Copy to clipboard")

| Parameter   | Required | Description |
| ----------- | -------- | ----------- |
| catalog\_id | R        | Catalog ID  |

### Body Parameters[​**](#body-parameters "Copy to clipboard")

| Parameter | Required | Description                                                                  |
| --------- | -------- | ---------------------------------------------------------------------------- |
| limit     | O        | this pagination variable specifies the number of products per page 50 - 1000 |

### Filter properties[​**](#filter-properties "Copy to clipboard")

| Property                  | Possible values                                                          | Description          |
| ------------------------- | ------------------------------------------------------------------------ | -------------------- |
| AGE\_GROUP                | NEWBORN, INFANT, TODDLER, KIDS, ADULT                                    |                      |
| AVAILABILITY              | IN\_STOCK, OUT\_OF\_STOCK, PREORDER, DISCONTINUED, AVAILABLE\_FOR\_ORDER |                      |
| BRAND                     | -                                                                        | User specified value |
| COLOR                     | -                                                                        | User specified value |
| CONDITION                 | NEW, REFURBISHED, USED                                                   |                      |
| CUSTOM\_LABEL\_0          | -                                                                        | User specified value |
| CUSTOM\_LABEL\_1          | -                                                                        | User specified value |
| CUSTOM\_LABEL\_2          | -                                                                        | User specified value |
| CUSTOM\_LABEL\_3          | -                                                                        | User specified value |
| CUSTOM\_LABEL\_4          | -                                                                        | User specified value |
| GENDER                    | FEMALE, MALE, UNISEX                                                     |                      |
| GOOGLE\_PRODUCT\_CATEGORY | -                                                                        | User specified value |
| ID                        | -                                                                        | User specified value |
| ITEM\_GROUP\_ID           | -                                                                        | User specified value |
| MATERIAL                  | -                                                                        | User specified value |
| PATTERN                   | -                                                                        | User specified value |
| PRICE\_AMOUNT             | -                                                                        | User specified value |
| PRICE\_CURRENCY           | -                                                                        | User specified value |
| PRODUCT\_TYPE             | -                                                                        | User specified value |
| SIZE                      | -                                                                        | User specified value |
| TITLE                     | -                                                                        | User specified value |
| PRODUCT\_SET\_ID          | -                                                                        | User specified value |
| PRODUCT\_STATUS           | COMPLETE, FAILED                                                         |                      |
| MEDIA\_ELIGIBLE\_AD\_TYPE | APP\_INSTALL, REMOTE\_WEBPAGE, DEEPLINK\_ATTACHMENT                      |                      |

### Filter Operator[​**](#filter-operator-1 "Copy to clipboard")

| Operator         | Description                                                                                           | Can be used with       |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------- |
| EQ               | Equal to                                                                                              | Integer, Float, String |
| NEQ              | Not Equal to                                                                                          | Integer, Float, String |
| GT               | Greater than                                                                                          | Integer, Float         |
| GTE              | Greater than or equal to                                                                              | Integer, Float         |
| LT               | Less than                                                                                             | Integer, Float         |
| LTE              | Less than or equal to                                                                                 | Integer, Float         |
| CONTAINS         | Contains                                                                                              | String                 |
| NOT\_CONTAINS    | Does not contain                                                                                      | String                 |
| I\_CONTAINS      | Contains - Case insensitive                                                                           | String                 |
| I\_NOT\_CONTAINS | Does not contain - Case insensitive                                                                   | String                 |
| STARTS\_WITH     | Starts with                                                                                           | String                 |
| I\_STARTS\_WITH  | Starts with - Case insensitive                                                                        | String                 |
| IS\_ANY          | Is any of the list. Only works with strings containing alphanumeric characters                        | List of Strings        |
| IS\_NOT\_ANY     | Is not any of the list. Only works with strings containing alphanumeric characters                    | List of Strings        |
| I\_IS\_ANY       | Is any of the list - Case insensitive. Only works with strings containing alphanumeric characters     | List of Strings        |
| I\_IS\_NOT\_ANY  | Is not any of the list - Case insensitive. Only works with strings containing alphanumeric characters | List of Strings        |

## Example 1 - Product Search[​**](#example-1---product-search "Copy to clipboard")

Request the entire Product Catalog using a pagination of 50 products, setting `"limit":50` attribute achieves this.

```
curl -X POST \
  -d '{"limit": 50}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/products/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f19a01000ff00fff430ee807f720001737e616473617069736300016275696c642d63616265303361622d312d3336392d3000010108",
    "summary": {
        "total_products": {
            "count": "209",
            "relation": "EQ"
        }
    },
    "paging": {
        "next_link": "https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/products/search?cursor=IlNDLTE1MCI=&limit=50",
        "next_link_body": "H4sIAAAAAAAAAONiAAB1-ja7AgAAAA=="
    },
    "products": [
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9156245200715568072",
                "external_id": "SC-101",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Denim Shirt - Women's",
                "description": "Women's denim shirt - crafted from the finest squirrel made denim.",
                "link": "https://www.example.com/ch/en/jj/denim/denim-jackets/jean-cj-195-denim-jacket-12169148.html?cgid=jj-outerwear-denim&dwvar_colorPattern=12169148_BlueDenim",
                "image_link": "https://www.example.com/dw/image/v2/ABBT_PRD/on/demandware.static/-/Sites-bd-catalog/default/dw7809338c/pim-static/large/12169148_BlueDenim_003_ProductLarge.jpg?sw=685",
                "availability": "in stock",
                "google_product_category": "Apparel & Accessories > Clothing > Shirts & Tops",
                "product_type": "Women's > Tops > Denim",
                "brand": "Honeybear Denim Jackets",
                "gtin": "912345678905",
                "mpn": "912345678905",
                "condition": "new",
                "age_group": "adult",
                "color": "blue",
                "gender": "female",
                "size": "L",
                "item_group_id": "SC-1",
                "custom_label_0": "Bestseller",
                "price": {
                    "value": "24.99",
                    "currency": "USD"
                },
                "sale_price": {
                    "value": "22.99",
                    "currency": "USD"
                },
                "created_at": "2020-07-23T14:34:56.532179Z",
                "updated_at": "2020-07-23T14:34:56.532202Z",
                "additional_media": [
                    {
                        "url": "https://example.com/images/womensdenimshirt/altimage.jpeg"
                    }
                ]
            }
        },
    ...
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9151706793146519301",
                "external_id": "SC-150",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Denim trousers",
                "description": "Blue jeans for men",
                "link": "https://www.example.com.com/loose-fit-jeans-1999.html?cgid=jj-nl-some-37&dwvar_colorPattern=12179324_BlueDenim",
                "image_link": "https://www.example.com/static/large/11239324_BlueDenim_003_ProductLarge.jpg",
                "availability": "in stock",
                "product_type": "Unisex > Trousers",
                "brand": "Honeybear Denim",
                "gtin": "912345678905",
                "mpn": "912345678905",
                "condition": "new",
                "age_group": "adult",
                "color": "blue",
                "gender": "unisex",
                "size": "M",
                "item_group_id": "SC-5",
                "custom_label_0": "Bestseller",
                "price": {
                    "value": "14.99",
                    "currency": "USD"
                },
                "created_at": "2020-07-23T14:34:56.536774Z",
                "updated_at": "2020-07-23T14:34:56.536779Z"
            }
        }
    ]
}
```

Show more▼

## Example 2 - Product Search[​**](#example-2---product-search "Copy to clipboard")

Request all products within a specific Product Set.

```
curl -X POST \
  -d '{"limit": 50,"filter": {"PRODUCT_SET_ID": {"EQ": "dcaa2832-48bd-4df6-8ba5-0edac83971c2"}}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/products/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f19a9fc00ff0356de38dde9990001737e616473617069736300016275696c642d63616265303361622d312d3336392d3000010131",
    "summary": {
        "total_products": {
            "count": "20",
            "relation": "EQ"
        }
    },
    "products": [
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "998335299479914169",
                "external_id": "SC-106",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Beanie hat",
                "description": "Honeybear knitted beanie hat",
                "link": "https://www.example.com/accessories/beanies/ackman-short-knit-beanie-beanie-12164650.html?cgid=jj-accessories-beanies&dwvar_colorPattern=12164650_WinterMoss",
                "image_link": "https://www.example.com/image/e/12164650_ProductLarge.jpg",
                "availability": "in stock",
                "product_type": "Unisex > Headwear",
                "brand": "Honeybear Headwear",
                "gtin": "912345678905",
                "mpn": "912345678905",
                "condition": "new",
                "age_group": "adult",
                "color": "red",
                "gender": "unisex",
                "size": "M",
                "item_group_id": "SC-6",
                "custom_label_0": "Bestseller",
                "price": {
                    "value": "14.99",
                    "currency": "USD"
                },
                "created_at": "2020-07-23T15:17:16.594913Z",
                "updated_at": "2020-07-23T15:17:16.594933Z"
            }
        },
        ...
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9435790241890490957",
                "external_id": "SC-209",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Cap",
                "description": "Cap with Kevin",
                "link": "https://www.example.com/accessories/caps/billy-baseball-cap.html?ar_colorPattern=121_Black",
                "image_link": "https://www.example.com/image/9964499_Black_001_ProductLarge.jpg",
                "availability": "in stock",
                "product_type": "Unisex > Headwear",
                "brand": "Honeybear Caps",
                "gtin": "912345778905",
                "mpn": "912345778905",
                "condition": "new",
                "age_group": "adult",
                "color": "green",
                "gender": "unisex",
                "size": "M",
                "item_group_id": "SC-10",
                "custom_label_0": "Bestseller",
                "price": {
                    "value": "4.99",
                    "currency": "USD"
                },
                "created_at": "2020-07-23T15:17:16.597499Z",
                "updated_at": "2020-07-23T15:17:16.597501Z"
            }
        }
    ]
}
```

Show more▼

## Example 3 - Product Search[​**](#example-3---product-search "Copy to clipboard")

Request all products in a feed where the media failed due to being unavailable.

```
curl -X POST \
  -d '{"limit": 50,"filter":{"PRODUCT_STATUS": {"EQ": "FAILED_MEDIA"}}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/products/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f1af77c00ff075e0536d7780d0001737e616473617069736300016275696c642d32363038643739372d312d3337302d3000010145",
    "summary": {
        "total_products": {
            "count": "12",
            "relation": "EQ"
        }
    },
    "products": [
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9877985877291710328",
                "external_id": "W999-HOT-M",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Honeybear Bikini",
                "description": "A bikini made out of the finest fox crafted fabric.",
                "link": "https://www.example.com/products/womens-bikini-red.jpg",
                "image_link": "https://example.com/external/images/5a54e8920edac/94d9b4004d87f46722801c503514585a.jpg",
                "availability": "out of stock",
                "product_type": "Swimwear",
                "brand": "Honeybear Swimwear",
                "condition": "new",
                "age_group": "adult",
                "color": "red",
                "gender": "female",
                "item_group_id": "123",
                "custom_label_0": "Women's Bikini",
                "custom_label_2": "Subscription Available",
                "custom_label_4": "additional_images",
                "price": {
                    "value": "18.00",
                    "currency": "USD"
                },
                "created_at": "2020-07-24T15:00:12.854449Z",
                "updated_at": "2020-07-24T15:00:12.854470Z",
                "feed_id": "852733e2-6838-4c61-9d23-7e5fddaca3f8",
                "main_media": {
                    "url": "https://example.com/external/images/5a54e8920edac/94d9b4004d87f46722801c503514585a.jpg",
                    "internal_url_status": "FAILURE",
                    "internal_url_error_code": "NOT_FOUND"
                },
                "icon_media": {}
            }
        },
    ...
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9940768843314259508",
                "external_id": "W9990-HTH-XXXL/XXXXL",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Women's Robe",
                "description": "This robe is the perfect addition to your wardrobe.",
                "link": "https://www.example.com/products/womens-robe.jpg",
                "image_link": "https://example.com/external/images/5a54e8920edac/b90a21dfe0c3da11d7b37232f599a5db.jpg",
                "availability": "in stock",
                "google_product_category": "Apparel & Accessories > Clothing > Sleepwear & Loungewear > Loungewear",
                "product_type": "Robes",
                "brand": "Honeybear Homewear",
                "condition": "new",
                "age_group": "adult",
                "color": "green",
                "gender": "female",
                "item_group_id": "368",
                "custom_label_0": "Women's Robe",
                "custom_label_2": "Subscription Not Available",
                "custom_label_4": "additional_images",
                "price": {
                    "value": "88.00",
                    "currency": "USD"
                },
                "created_at": "2020-07-24T15:00:12.856278Z",
                "updated_at": "2020-07-24T15:00:12.856287Z",
                "feed_id": "852733e2-6838-4c61-9d23-7e5fddaca3f8",
                "main_media": {
                    "url": "https://example.com/external/images/5a54e8920edac/b90a21dfe0c3da11d7b37232f599a5db.jpg",
                    "internal_url_status": "FAILURE",
                    "internal_url_error_code": "NOT_FOUND"
                },
                "icon_media": {}
            }
        }
    ]
}
```

Show more▼

## Example 4 - Product Search[​**](#example-4---product-search "Copy to clipboard")

Request all products within a specific Product Set, where the title attribute contains the term 'jacket' or 'hat', and where the availability is in stock and the product status is complete.

```
curl -X POST \
  -d '{"filter": {"AND": [{"OR": [{"TITLE": {"I_CONTAINS": "jacket"}},{"TITLE": {"I_CONTAINS": "hat"}}]},{"PRODUCT_STATUS": {"EQ": "COMPLETE"}},{"AVAILABILITY": {"EQ": "IN_STOCK" }},{"PRODUCT_SET_ID": {"EQ": "99246572-4c2b-4e66-935c-1b1ee1ea2360"}}]}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/products/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f1ad42e00ff09810a9af6828c0001737e616473617069736300016275696c642d32363038643739372d312d3337302d300001015d",
    "summary": {
        "total_products": {
            "count": "11",
            "relation": "EQ"
        }
    },
    "products": [
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9767298711984673596",
                "external_id": "SC-103",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Denim Jacket",
                "description": "Oversized denim jacket",
                "link": "https://www.example.com/index.php?jj-outerwear-denim&dwvar_colorPattern=12166869_BlueDenim",
                "image_link": "https://www.example.com/dw/image/large/12166811_BlueDenim_008_ProductLarge.jpg?sw=685",
                "availability": "in stock",
                "product_type": "Men's > Jackets > Denim",
                "brand": "Badger Denim",
                "gtin": "912345678905",
                "mpn": "912345678905",
                "condition": "new",
                "age_group": "adult",
                "color": "green",
                "gender": "unisex",
                "size": "M",
                "item_group_id": "SC-3",
                "custom_label_0": "Bestseller",
                "price": {
                    "value": "14.99",
                    "currency": "USD"
                },
                "created_at": "2020-07-24T12:29:35.036864Z",
                "updated_at": "2020-07-24T12:29:35.036901Z"
            }
        },
    ...
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9285992718921035814",
                "external_id": "SC-193",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "title": "Denim Jacket",
                "description": "Skinny fit denim jacket",
                "link": "https://www.example.com/index.php?bd-outerwear-denim&dwvar_colorPattern=12166869_BlueDenim",
                "image_link": "https://www.example.com/dw/image/large/12166869_BlueDenim_003_ProductLarge.jpg?sw=685",
                "availability": "in stock",
                "product_type": "Men's > Jackets > Denim",
                "brand": "Honeybear Denim",
                "gtin": "912345678905",
                "mpn": "912345678905",
                "condition": "new",
                "age_group": "adult",
                "color": "light blue",
                "gender": "unisex",
                "size": "M",
                "item_group_id": "SC-3",
                "custom_label_0": "Bestseller",
                "price": {
                    "value": "24.99",
                    "currency": "USD"
                },
                "created_at": "2020-07-24T12:29:35.039136Z",
                "updated_at": "2020-07-24T12:29:35.039142Z"
            }
        }
    ]
}
```

Show more▼

## Hotel Search[​**](#hotel-search "Copy to clipboard")

The hotel search is used to search a catalog for hotels given a provided filter, each level of the filter can only have one operator and we allow up to two levels of nesting, for each operator we can have up to 10 fields

### HTTP Request[​**](#http-request-15 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/hotels/search`

### Request Parameters[​**](#request-parameters-1 "Copy to clipboard")

| Parameter   | Required | Description |
| ----------- | -------- | ----------- |
| catalog\_id | R        | Catalog ID  |

### Body Parameters[​**](#body-parameters-1 "Copy to clipboard")

| Parameter | Required | Description                                                                  |
| --------- | -------- | ---------------------------------------------------------------------------- |
| limit     | O        | this pagination variable specifies the number of products per page 50 - 1000 |

### Filter properties[​**](#filter-properties-1 "Copy to clipboard")

| Property              | Possible values                                     | Description          |
| --------------------- | --------------------------------------------------- | -------------------- |
| ID                    | -                                                   | User specified value |
| NAME                  | -                                                   | User specified value |
| BASE\_PRICE\_AMOUNT   | -                                                   | User specified value |
| BASE\_PRICE\_CURRENCY | -                                                   | User specified value |
| SALE\_PRICE\_AMOUNT   | -                                                   | User specified value |
| SALE\_PRICE\_CURRENCY | -                                                   | User specified value |
| BRAND                 | -                                                   | User specified value |
| NEIGHBORHOOD          | -                                                   | User specified value |
| STAR\_RATING          | -                                                   | User specified value |
| LOYALTY\_PROGRAM      | -                                                   | User specified value |
| ACTIVITY              | ACTIVE, INACTIVE                                    |                      |
| CUSTOM\_LABEL\_0      | -                                                   | User specified value |
| CUSTOM\_LABEL\_1      | -                                                   | User specified value |
| CUSTOM\_LABEL\_2      | -                                                   | User specified value |
| CUSTOM\_LABEL\_3      | -                                                   | User specified value |
| CUSTOM\_LABEL\_4      | -                                                   | User specified value |
| LOCALITY              | -                                                   | User specified value |
| POSTAL\_CODE          | -                                                   | User specified value |
| COUNTRY\_CODE         | -                                                   | User specified value |
| NUMBER\_OF\_RATERS    | -                                                   | User specified value |
| GUEST\_RATING\_SCORE  | -                                                   | User specified value |
| PRODUCT\_SET\_ID      | -                                                   | User specified value |
| PRODUCT\_STATUS       | COMPLETE, FAILED                                    |                      |
| ELIGIBLE\_AD\_TYPE    | APP\_INSTALL, REMOTE\_WEBPAGE, DEEPLINK\_ATTACHMENT |                      |

### Filter Operator[​**](#filter-operator-2 "Copy to clipboard")

| Operator         | Description                                                                                           | Can be used with       |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------- |
| EQ               | Equal to                                                                                              | Integer, Float, String |
| NEQ              | Not Equal to                                                                                          | Integer, Float, String |
| GT               | Greater than                                                                                          | Integer, Float         |
| GTE              | Greater than or equal to                                                                              | Integer, Float         |
| LT               | Less than                                                                                             | Integer, Float         |
| LTE              | Less than or equal to                                                                                 | Integer, Float         |
| CONTAINS         | Contains                                                                                              | String                 |
| NOT\_CONTAINS    | Does not contain                                                                                      | String                 |
| I\_CONTAINS      | Contains - Case insensitive                                                                           | String                 |
| I\_NOT\_CONTAINS | Does not contain - Case insensitive                                                                   | String                 |
| STARTS\_WITH     | Starts with                                                                                           | String                 |
| I\_STARTS\_WITH  | Starts with - Case insensitive                                                                        | String                 |
| IS\_ANY          | Is any of the list. Only works with strings containing alphanumeric characters                        | List of Strings        |
| IS\_NOT\_ANY     | Is not any of the list. Only works with strings containing alphanumeric characters                    | List of Strings        |
| I\_IS\_ANY       | Is any of the list - Case insensitive. Only works with strings containing alphanumeric characters     | List of Strings        |
| I\_IS\_NOT\_ANY  | Is not any of the list - Case insensitive. Only works with strings containing alphanumeric characters | List of Strings        |

## Example 1 - Hotel Search[​**](#example-1---hotel-search "Copy to clipboard")

Request the entire Hotel Catalog using a pagination of 50 products, setting `"limit":50` attribute achieves this.

```
curl -X POST \
  -d '{"limit": 50}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/hotels/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f19a01000ff00fff430ee807f720001737e616473617069736300016275696c642d63616265303361622d312d3336392d3000010108",
    "summary": {
        "total_products": {
            "count": "209",
            "relation": "EQ"
        }
    },
    "paging": {
        "next_link": "https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/hotels/search?cursor=IlNDLTE1MCI=&limit=50",
        "next_link_body": "H4sIAAAAAAAAAONiAAB1-ja7AgAAAA=="
    },
    "products": [
        {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9156245200715568072",
                "external_id": "SC-101",
                "created_at": "2020-07-23T14:34:56.532179Z",
                "updated_at": "2020-07-23T14:34:56.532202Z",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "name": "Snapchat Hotel",
                "description": "Located in sunny Santa Monica",
                "link": "https://www.example.com/hotel",
                "mobile_link": "https://www.m.example.com/hotel",
                "main_media": {
                    "url": "https://storage.example.com/hotels-assets/image1926.jpg",
                    "tags": [
                        "Swimming pool",
                        "Gym"
                    ]
                },
                "additional_media": [
                    {
                        "url": "https://storage.example.com/hotels-assets/image19262.jpg",
                        "tags": [
                            "Lobby view",
                            "Overview"
                        ]
                    }
                ],
                "address": {
                    "line": "1600 Pennsylvania Avenue",
                    "line2": "Unit 1",
                    "locality": "Los Angeles",
                    "postal_code": "90210",
                    "region": "California",
                    "country_code": "US"
                },
                "price": {
                    "value": "199",
                    "currency": "USD"
                },
                "sale_price": {
                    "value": "299",
                    "currency": "USD"
                },
                "neighborhoods": [
                    "uptown",
                    "downtown"
                ],
                "geographic_coordinates": {
                    "longitude": 2.294464,
                    "latitude": 48.858353
                },
                "guest_ratings": {
                    "rating_system": "tripAdvisor",
                    "score": "7.8",
                    "max_score": "10",
                    "number_of_reviewers": "300"
                },
                "star_rating": "3.5",
                "ios_app_link": {
                    "url": "myapp://a/random/path",
                    "app_store_id": "427916203",
                    "app_name": "Snapchat Hotel App"
                },
                "android_app_link": {
                    "url": "https://snapchathoteldeeplink.com",
                    "package": "com.snap.hotel",
                    "app_name": "Snapchat Hotel App"
                },
                "loyalty_program": "Premium program",
                "custom_labels": {},
                "activity": "ACTIVE",
            }
        },
    ...
          {
            "sub_request_status": "SUCCESS",
            "product": {
                "id": "9156245200715568072",
                "external_id": "SC-101",
                "created_at": "2020-07-23T14:34:56.532179Z",
                "updated_at": "2020-07-23T14:34:56.532202Z",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "name": "Fantastic Hotel",
                "description": "This hotel features a restaurant, an outdoor pool, and a front-desk safe.",
                "link": "https://www.example.com/hotel",
                "brand": "Independent",
                "main_media": {
                    "url": "https://storage.example.com/hotels-assets/image1.jpg",
                    "tags": ["Lobby View"]
                },
                "address":  {
                    "line1": "342 Snap Avenue",
                    "line2": "Unit 505",
                    "locality": "Las Vegas",
                    "region": "Nevada",
                    "postal_code": "90210",
                    "country": "US"
                },
                "price": {
                    "value": "499",
                    "currency": "USD"
                },
                "sale_price": {
                    "value": "599",
                    "currency": "USD"
                },
                "neighborhoods": [
                    "eastside",
                ],
                "geographic_coordinates": {
                    "longitude": 24.294464,
                    "latitude": -48.858353
                },
                "guest_ratings": {
                    "rating_system": "tripAdvisor",
                    "score": "7.8",
                    "max_score": "10",
                    "number_of_reviewers": "300"
                },
                "star_rating": "2.5",
                "ios_app_link": {
                    "url": "myapp://a/random/path",
                    "app_store_id": "427916203",
                    "app_name": "Snapchat Hotel App"
                },
                "android_app_link": {
                    "url": "https://snapchathoteldeeplink.com",
                    "package": "com.snap.hotel",
                    "app_name": "Snapchat Hotel App"
                },
                "loyalty_program": "Loyalty Diamond Program",
                "custom_labels": {},
                "activity": "ACTIVE",
            }
        },
    ]
}
```

Show more▼

## Example 2 - Hotel Search[​**](#example-2---hotel-search "Copy to clipboard")

Request all hotels within a specific Product Set, where the name attribute contains the term 'Snap' or 'elmwood', and the star rating is greater or equal than 3.5.

```
curl -X POST \
  -d '{"filter": {"AND":[{"OR":[{"NAME": {"I_CONTAINS": "Snap"}},{"NAME": {"I_CONTAINS": "elmwood"}}]},{"STAR_RATING": {"GTE": "3.5"}}]}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/hotels/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
  "request_status": "SUCCESS",
  "request_id": "5f19a01000ff00fff430ee807f720001737e616473617069736300016275696c642d63616265303361622d312d3336392d3000010108",
  "summary": {
    "total_hotels": {
      "count": "1",
      "relation": "EQ"
    }
  },
  "hotels": [
    {
      "sub_request_status": "SUCCESS",
      "product": {
        "id": "9156245200715568072",
        "external_id": "SC-101",
        "created_at": "2020-07-23T14:34:56.532179Z",
        "updated_at": "2020-07-23T14:34:56.532202Z",
        "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
        "name": "Snapchat Hotel",
        "description": "Located in sunny Santa Monica",
        "link": "https://www.example.com/hotel",
        "mobile_link": "https://www.m.example.com/hotel",
        "main_media": {
          "url": "https://storage.example.com/hotels-assets/image1926.jpg",
          "tags": ["Swimming pool", "Gym"]
        },
        "additional_media": [
          {
            "url": "https://storage.example.com/hotels-assets/image19262.jpg",
            "tags": ["Lobby view", "Overview"]
          }
        ],
        "address": {
          "line": "1600 Pennsylvania Avenue",
          "line2": "Unit 1",
          "locality": "Los Angeles",
          "postal_code": "90210",
          "region": "California",
          "country_code": "US"
        },
        "price": {
          "value": "199",
          "currency": "USD"
        },
        "sale_price": {
          "value": "299",
          "currency": "USD"
        },
        "neighborhoods": ["uptown", "downtown"],
        "geographic_coordinates": {
          "longitude": 2.294464,
          "latitude": 48.858353
        },
        "guest_ratings": {
          "rating_system": "tripAdvisor",
          "score": "7.8",
          "max_score": "10",
          "number_of_reviewers": "300"
        },
        "star_rating": "3.5",
        "ios_app_link": {
          "url": "myapp://a/random/path",
          "app_store_id": "427916203",
          "app_name": "Snapchat Hotel App"
        },
        "android_app_link": {
          "url": "https://snapchathoteldeeplink.com",
          "package": "com.snap.hotel",
          "app_name": "Snapchat Hotel App"
        },
        "loyalty_program": "Premium program",
        "custom_labels": {},
        "activity": "ACTIVE"
      }
    }
  ]
}
```

Show more▼

## Flight Search[​**](#flight-search "Copy to clipboard")

The flight search is used to search a catalog for flights given a provided filter, each level of the filter can only have one operator and we allow up to two levels of nesting, for each operator we can have up to 10 fields

### HTTP Request[​**](#http-request-16 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/flights/search`

### Request Parameters[​**](#request-parameters-2 "Copy to clipboard")

| Parameter   | Required | Description |
| ----------- | -------- | ----------- |
| catalog\_id | R        | Catalog ID  |

### Body Parameters[​**](#body-parameters-2 "Copy to clipboard")

| Parameter | Required | Description                                                                  |
| --------- | -------- | ---------------------------------------------------------------------------- |
| limit     | O        | this pagination variable specifies the number of products per page 50 - 1000 |

### Filter properties[​**](#filter-properties-2 "Copy to clipboard")

| Property             | Possible values                                     | Description          |
| -------------------- | --------------------------------------------------- | -------------------- |
| ID                   | -                                                   | User specified value |
| ORIGIN\_AIRPORT      | -                                                   | User specified value |
| DESTINATION\_AIRPORT | -                                                   | User specified value |
| ORIGIN\_CITY         | -                                                   | User specified value |
| DESTINATION\_CITY    | -                                                   | User specified value |
| PRICE\_AMOUNT        | -                                                   | User specified value |
| CUSTOM\_LABEL\_0     | -                                                   | User specified value |
| CUSTOM\_LABEL\_1     | -                                                   | User specified value |
| CUSTOM\_LABEL\_2     | -                                                   | User specified value |
| CUSTOM\_LABEL\_3     | -                                                   | User specified value |
| CUSTOM\_LABEL\_4     | -                                                   | User specified value |
| ITEM\_SET\_ID        | -                                                   | User specified value |
| PRODUCT\_STATUS      | COMPLETE, FAILED                                    |                      |
| ELIGIBLE\_AD\_TYPE   | APP\_INSTALL, REMOTE\_WEBPAGE, DEEPLINK\_ATTACHMENT |                      |

### Filter Operator[​**](#filter-operator-3 "Copy to clipboard")

| Operator         | Description                                                                                           | Can be used with       |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------- |
| EQ               | Equal to                                                                                              | Integer, Float, String |
| NEQ              | Not Equal to                                                                                          | Integer, Float, String |
| GT               | Greater than                                                                                          | Integer, Float         |
| GTE              | Greater than or equal to                                                                              | Integer, Float         |
| LT               | Less than                                                                                             | Integer, Float         |
| LTE              | Less than or equal to                                                                                 | Integer, Float         |
| CONTAINS         | Contains                                                                                              | String                 |
| NOT\_CONTAINS    | Does not contain                                                                                      | String                 |
| I\_CONTAINS      | Contains - Case insensitive                                                                           | String                 |
| I\_NOT\_CONTAINS | Does not contain - Case insensitive                                                                   | String                 |
| STARTS\_WITH     | Starts with                                                                                           | String                 |
| I\_STARTS\_WITH  | Starts with - Case insensitive                                                                        | String                 |
| IS\_ANY          | Is any of the list. Only works with strings containing alphanumeric characters                        | List of Strings        |
| IS\_NOT\_ANY     | Is not any of the list. Only works with strings containing alphanumeric characters                    | List of Strings        |
| I\_IS\_ANY       | Is any of the list - Case insensitive. Only works with strings containing alphanumeric characters     | List of Strings        |
| I\_IS\_NOT\_ANY  | Is not any of the list - Case insensitive. Only works with strings containing alphanumeric characters | List of Strings        |

## Example 1 - Flight Search[​**](#example-1---flight-search "Copy to clipboard")

Request the entire Flight Catalog using a pagination of 50 products, setting `"limit":50` attribute achieves this.

```
curl -X POST \
  -d '{"limit": 50}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/flights/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f19a01000ff00fff430ee807f720001737e616473617069736300016275696c642d63616265303361622d312d3336392d3000010108",
    "summary": {
        "total_flights": {
            "count": "209",
            "relation": "EQ"
        }
    },
    "paging": {
        "next_link": "https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/flights/search?cursor=IlNDLTE1MCI=&limit=50",
        "next_link_body": "H4sIAAAAAAAAAONiAAB1-ja7AgAAAA=="
    },
    "flights": [
        {
            "sub_request_status": "SUCCESS",
            "flight": {
                "id": "3675153106588450894",
                "external_id": "1",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "created_at": "2022-07-06T01:14:01.354366Z",
                "updated_at": "2022-07-06T02:12:36.444333Z",
                "origin_airport_code": "BWI",
                "destination_airport_code": "SEA",
                "link": "https://www.example.com/flights/tt0080339/2",
                "description": "Flight to Seattle from Baltimore",
                "price": {
                    "value": "95.00",
                    "currency": "USD"
                },
                "main_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/image1.jpg",
                    "tags": [
                        "banner"
                    ]
                },
                "icon_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/icon.jpg",
                },
                "additional_media": [
                    {
                        "url": "https://storage.snap-flights-example.com/flights-assets/image2.jpg",
                    }
                ],
                "origin_city": "Baltimore",
                "destination_city": "Seattle",
                "ios_app_link": {
                    "url": "myapp://a/random/path",
                    "app_store_id": "427916203",
                    "app_name": "Snap Flight App"
                },
                "android_app_link": {
                    "url": "https://snapairplanedeeplink.com",
                    "package": "com.snap.airplane",
                    "app_name": "Snap Flight App"
                },
                "custom_labels": {}
            }
        },
    ...
        {
            "sub_request_status": "SUCCESS",
            "flight": {
                "id": "877657809172084551",
                "external_id": "6",
                "catalog_id": "6d5def3e-a2af-4dcc-88c1-9da72632e25f",
                "created_at": "2022-07-06T01:14:01.354366Z",
                "updated_at": "2022-07-06T02:12:26.927293Z",
                "origin_airport_code": "SFO",
                "destination_airport_code": "LAX",
                "link": "https://www.example.com/flights/tt0080339/4",
                "description": "Flight SFO to LAX",
                "price": {
                    "value": "495.00",
                    "currency": "USD"
                },
                "main_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/image1.jpg",
                    "tags": [
                        "banner"
                    ]
                },
                "icon_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/icon.jpg",
                },
                "additional_media": [
                    {
                        "url": "https://storage.snap-flights-example.com/flights-assets/image2.jpg",
                    }
                ],
                "origin_city": "San Francisco",
                "destination_city": "Los Angeles",
                "ios_app_link": {
                    "url": "myapp://a/random/path",
                    "app_store_id": "427916203",
                    "app_name": "Snap Flight App"
                },
                "android_app_link": {
                    "url": "https://snapairplanedeeplink.com",
                    "package": "com.movie.airplane",
                    "app_name": "Snap Flight App"
                },
                "custom_labels": {}
            }
        },
    ]
}
```

Show more▼

## Example 2 - Flight Search[​**](#example-2---flight-search "Copy to clipboard")

Request all flights within a specific Product Set, where the origin airport attribute contains the term 'BWI'.

```
  -d '{"filter": {"ORIGIN_AIRPORT": {"CONTAINS": "BWI"}}}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/catalogs/8818ff5c-78f7-47db-8a88-675f0b787c78/flights/search
```

> The above command returns JSON structured like this (this response has been shortened):

```
{
    "request_status": "SUCCESS",
    "request_id": "5f19a01000ff00fff430ee807f720001737e616473617069736300016275696c642d63616265303361622d312d3336392d3000010108",
    "summary": {
        "total_flights": {
            "count": "209",
            "relation": "EQ"
        }
    },
     "flights": [
        {
            "sub_request_status": "SUCCESS",
            "flight": {
                "id": "3675153106588450894",
                "external_id": "1",
                "catalog_id": "8818ff5c-78f7-47db-8a88-675f0b787c78",
                "created_at": "2022-07-06T01:14:01.354366Z",
                "updated_at": "2022-07-06T02:12:36.444333Z",
                "origin_airport_code": "BWI",
                "destination_airport_code": "SEA",
                "link": "https://www.example.com/flights/tt0080339/2",
                "description": "Flight to Seattle from Baltimore",
                "price": {
                    "value": "95.00",
                    "currency": "USD"
                },
                "main_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/image1.jpg",
                    "tags": [
                        "banner"
                    ]
                },
                "icon_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/icon.jpg",
                },
                "additional_media": [
                    {
                        "url": "https://storage.snap-flights-example.com/flights-assets/image2.jpg",
                    }
                ],
                "origin_city": "Baltimore",
                "destination_city": "Seattle",
                "ios_app_link": {
                    "url": "myapp://a/random/path",
                    "app_store_id": "427916203",
                    "app_name": "Snap Flight App"
                },
                "android_app_link": {
                    "url": "https://snapairplanedeeplink.com",
                    "package": "com.snap.airplane",
                    "app_name": "Snap Flight App"
                },
                "custom_labels": {}
            }
        },
    ...
        {
            "sub_request_status": "SUCCESS",
            "flight": {
                "id": "877657809172084551",
                "external_id": "3",
                "catalog_id": "6d5def3e-a2af-4dcc-88c1-9da72632e25f",
                "created_at": "2022-07-06T01:14:01.354366Z",
                "updated_at": "2022-07-06T02:12:26.927293Z",
                "origin_airport_code": "BWI",
                "destination_airport_code": "LAX",
                "link": "https://www.example.com/flights/tt0080339/4",
                "description": "Flight BWI to LAX",
                "price": {
                    "value": "295.00",
                    "currency": "USD"
                },
                "main_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/image1.jpg",
                    "tags": [
                        "banner"
                    ]
                },
                "icon_media": {
                    "url": "https://storage.snap-flights-example.com/flights-assets/icon.jpg",
                },
                "additional_media": [
                    {
                        "url": "https://storage.snap-flights-example.com/flights-assets/image2.jpg",
                    }
                ],
                "origin_city": "Baltimore",
                "destination_city": "Los Angeles",
                "ios_app_link": {
                    "url": "myapp://a/random/path",
                    "app_store_id": "427916203",
                    "app_name": "Snap Flight App"
                },
                "android_app_link": {
                    "url": "https://snapairplanedeeplink.com",
                    "package": "com.movie.airplane",
                    "app_name": "Snap Flight App"
                },
                "custom_labels": {}
            }
        },
    ]
}
```

Show more▼

## Product Set[​**](#product-set "Copy to clipboard")

A product set is a group of products defined by a filter object, it defines which products are dynamically pulled into the product set. Filters are parsed as a strict condition tree. The following rules apply when parsing filters.

* **Maximum array size `ID` property:** When using array-matching operators (`IS_ANY` or `I_IS_ANY`) on the `ID` property, you can pass a maximum of 1,000 values.
* **Maximum array size - other fields:** For all other fields (`BRAND`, `TITLE` etc), the maximum array size is 15.
* **Property Key Uniqueness (Critical):** A property field name (like `ID` or `BRAND`) can only appear exactly once in your filter request payload.
* **No Field Duplication in Logic Blocks:** You cannot bypass the 1,000-item limit by splitting your items into multiple duplicate blocks under an `OR` or `AND` array wrapper. Doing so will trigger a `CAT_VALIDATION_ERROR_INVALID_FILTER_EXPRESSION` error.

## Create a Product Set[​**](#create-a-product-set "Copy to clipboard")

| Parameter | Description                                |
| --------- | ------------------------------------------ |
| name      | Name of the Product Set                    |
| filter    | Filter rule to be applied. See table below |

### Product Set Filter[​**](#product-set-filter "Copy to clipboard")

| Parameter         | Description                                  |
| ----------------- | -------------------------------------------- |
| operator          | At most 1 type of logical operator (AND, OR) |
| product attribute | The attribute of the product to filter on    |
| filter operator   | The operator to be used                      |
| filter value      | The value to be matched                      |

### Filter Operator[​**](#filter-operator-4 "Copy to clipboard")

| Operator         | Description                                                                                           | Can be used with       |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------- |
| EQ               | Equal to                                                                                              | Integer, Float, String |
| NEQ              | Not Equal to                                                                                          | Integer, Float, String |
| GT               | Greater than                                                                                          | Integer, Float         |
| GTE              | Greater than or equal to                                                                              | Integer, Float         |
| LT               | Less than                                                                                             | Integer, Float         |
| LTE              | Less than or equal to                                                                                 | Integer, Float         |
| CONTAINS         | Contains                                                                                              | String                 |
| NOT\_CONTAINS    | Does not contain                                                                                      | String                 |
| I\_CONTAINS      | Contains - Case insensitive                                                                           | String                 |
| I\_NOT\_CONTAINS | Does not contain - Case insensitive                                                                   | String                 |
| STARTS\_WITH     | Starts with                                                                                           | String                 |
| I\_STARTS\_WITH  | Starts with - Case insensitive                                                                        | String                 |
| IS\_ANY          | Is any of the list. Only works with strings containing alphanumeric characters                        | List of Strings        |
| IS\_NOT\_ANY     | Is not any of the list. Only works with strings containing alphanumeric characters                    | List of Strings        |
| I\_IS\_ANY       | Is any of the list - Case insensitive. Only works with strings containing alphanumeric characters     | List of Strings        |
| I\_IS\_NOT\_ANY  | Is not any of the list - Case insensitive. Only works with strings containing alphanumeric characters | List of Strings        |

### Product attributes And Supported Filters[​**](#product-attributes-and-supported-filters "Copy to clipboard")

| Product Attribute         | Filter Operators Supported | Filter Value                                                             |
| ------------------------- | -------------------------- | ------------------------------------------------------------------------ |
| AGE\_GROUP                | EQ, NEQ                    | NEWBORN, INFANT, TODDLER, KIDS, ADULT                                    |
| AVAILABILITY              | EQ, NEQ                    | IN\_STOCK, OUT\_OF\_STOCK, PREORDER, DISCONTINUED, AVAILABLE\_FOR\_ORDER |
| BRAND                     | ALL                        | String, List of Strings                                                  |
| COLOR                     | ALL                        | String, List of Strings                                                  |
| CONDITION                 | EQ, NEQ                    | NEW, REFURBISHED, USED                                                   |
| CUSTOM\_LABEL\_0          | ALL                        | String, List of Strings                                                  |
| CUSTOM\_LABEL\_1          | ALL                        | String, List of Strings                                                  |
| CUSTOM\_LABEL\_2          | ALL                        | String, List of Strings                                                  |
| CUSTOM\_LABEL\_3          | ALL                        | String, List of Strings                                                  |
| CUSTOM\_LABEL\_4          | ALL                        | String, List of Strings                                                  |
| GENDER                    | EQ, NEQ                    | MALE, FEMALE, UNISEX                                                     |
| GOOGLE\_PRODUCT\_CATEGORY | ALL                        | String, List of Strings                                                  |
| ID                        | ALL                        | String, List of Strings                                                  |
| ITEM\_GROUP\_ID           | ALL                        | String, List of Strings                                                  |
| MATERIAL                  | ALL                        | String, List of Strings                                                  |
| PATTERN                   | ALL                        | String, List of Strings                                                  |
| PRICE\_AMOUNT             | EQ, NEQ, GT, GTE, LT, LTE  | Number, 2 decimals                                                       |
| PRICE\_CURRENCY           | EQ, NEQ                    | ISO 4217 currency code                                                   |
| PRODUCT\_TYPE             | ALL                        | String, List of Strings                                                  |
| SIZE                      | ALL                        | String, List of Strings                                                  |
| TITLE                     | ALL                        | String, List of Strings                                                  |

### API Limits[​**](#api-limits-1 "Copy to clipboard")

* Max # of product sets per catalog: 50
* Max # of product sets per batch: 50
* Number of filter rules chained by a logical operator (AND, OR) per product set: 10
* Product set name length: 3-255
* List of Strings for all IS\_ANY queries max length: 10
* Any string filter value length: 1-255

### Product Set Filter Entry Examples[​**](#product-set-filter-entry-examples "Copy to clipboard")

### TITLE contains “Red Shoes"[​**](#title-contains-red-shoes "Copy to clipboard")

```
{"TITLE": {
       "CONTAINS": "Red Shoes"
   }
}
```

### BRAND is any of “brand1”, “brand2”[​**](#brand-is-any-of-brand1-brand2 "Copy to clipboard")

```
{"BRAND": {
       "IS_ANY": ["brand1", "brand2"]
   }
}
```

### AVAILABILITY is IN\_STOCK[​**](#availability-is-in_stock "Copy to clipboard")

Note: Caps separated by underscore should be used for enums.

```
{"AVAILABILITY": {
       "EQ": "IN_STOCK"
   }
}
```

### PRICE\_AMOUNT greater than US$15.50[​**](#price_amount-greater-than-us1550 "Copy to clipboard")

Note: Float value should be wrapped in a string

```
{"AND": [
       {"PRICE_AMOUNT": {
               "GT": "15.50"
           }
       },
       {"PRICE_CURRENCY": {
               "EQ": "US"
           }
       }
   ]
}
```

### Filter for 1,000 products based on the item ID[​**](#filter-for-1000-products-based-on-the-item-id "Copy to clipboard")

1,000 values is the limit for a filter based on the `ID` field

```
{
  "ID": {
    "IS_ANY": [
      "sp-001",
      "sp-002",
      "sp-003",
      "..."
    ]
  }
}
```

### Filter for a shared attribute[​**](#filter-for-a-shared-attribute "Copy to clipboard")

All items marked with the value **summer\_2026** in the `CUSTOM_LABEL_0` column will be selected for the product set, there is no limit to how many items this can encompass.

```
{
  "CUSTOM_LABEL_0": {
    "EQ": "summer_2026"
  }
}
```

### Filter chaining[​**](#filter-chaining "Copy to clipboard")

Price greater than $15.50 and availability is in stock. Only one operator is allowed at a time.

```
{"AND": [
       {"PRICE_AMOUNT": {
               "GT": "15.50"
           }
       },
       {"AVAILABILITY": {
               "EQ": "IN_STOCK"
           }
       }
   ]
}
```

## Create a Product Set[​**](#create-a-product-set-1 "Copy to clipboard")

```
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
-d '{"product_sets": [{"name": "In Stock", "filter": {"AVAILABILITY": {"EQ": "IN_STOCK"}}}]}' \
https://adsapi.snapchat.com/v1/catalogs/306544db-be30-472c-ab87-c277b4d61d0f/product_sets
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "caf894e2-3bd1-420a-ae3a-5b1a19289488",
  "product_sets": [
    {
      "sub_request_status": "SUCCESS",
      "product_set": {
        "id": "8d2d659e-0e3c-4938-a417-09d1a8fa4348",
        "catalog_id": "306544db-be30-472c-ab87-c277b4d61d0f",
        "name": "In Stock",
        "filter": {
          "AVAILABILITY": {
            "EQ": "IN_STOCK"
          }
        },
        "created_at": "2019-06-14T18:38:49.640871Z",
        "updated_at": "2019-06-14T18:38:49.640871Z"
      }
    }
  ]
}
```

This creates an Product Set within a Catalog.

### Attributes[​**](#attributes-2 "Copy to clipboard")

| Attribute | Description               | Required | Possible Values  |
| --------- | ------------------------- | -------- | ---------------- |
| name      | Name of the Product Set   | Yes      |                  |
| filter    | Filter rule to be applied | Yes      | See tables above |

### HTTP Request[​**](#http-request-17 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_sets`

### Parameters[​**](#parameters-14 "Copy to clipboard")

| Parameter   | Default | Description |
| ----------- | ------- | ----------- |
| catalog\_id |         | Catalog ID  |

### ERRORS[​**](#errors-1 "Copy to clipboard")

| Error                                                                    | Cause                                                                       |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| CAT\_VALIDATION\_ERROR\_INVALID\_PRODUCT\_SET\_FILTER                    | Thrown when the product set filter provided is invalid                      |
| CAT\_VALIDATION\_ERROR\_MAX\_PRODUCT\_SET\_COUNT\_FOR\_CATALOG\_REACHED  | Thrown when the maximum product set count for catalog has been reached      |
| CAT\_VALIDATION\_ERROR\_MAX\_PRODUCT\_SET\_FILTER\_ENTRY\_COUNT\_REACHED | Thrown if the max product set filter entry count is reached                 |
| CAT\_VALIDATION\_ERROR\_TOO\_MANY\_PRODUCT\_SETS\_IN\_BATCH              | Thrown when there are too many product sets in a batch                      |
| CAT\_VALIDATION\_ERROR\_PRODUCT\_SET\_NAME\_LENGTH\_INVALID              | Thrown if the product set name length is not valid                          |
| CAT\_VALIDATION\_ERROR\_INVALID\_PRODUCT\_SET\_ID                        | Thrown if the product set id provided is invalid                            |
| CAT\_VALIDATION\_ERROR\_INVALID\_PAGINATION\_READ\_LIMIT                 | Thrown if the read limit specified by user is invalid                       |
| CAT\_VALIDATION\_ERROR\_READ\_LIMIT\_MUST\_BE\_SPECIFIED                 | Thrown if only pagination cursor is provided but not an explicit read limit |
| CAT\_VALIDATION\_ERROR\_INVALID\_CURSOR                                  | Thrown if the pagination cursor provided by the user is invalid             |

## Update a Product Set[​**](#update-a-product-set "Copy to clipboard")

```
curl -X PUT -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
-d '{"product_sets": [{ "id": "8d2d659e-0e3c-4938-a417-09d1a8fa4348","name": "In Stock & Red","filter": {"AND": [{"AVAILABILITY": {"EQ": "IN_STOCK"}},{"COLOR": {"IS_ANY": ["red"]}}]}}]}' \
https://adsapi.snapchat.com/v1/product_sets
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "caf894e2-3bd1-420a-ae3a-5b1a19289488",
  "product_sets": [
    {
      "sub_request_status": "SUCCESS",
      "product_set": {
        "id": "8d2d659e-0e3c-4938-a417-09d1a8fa4348",
        "catalog_id": "306544db-be30-472c-ab87-c277b4d61d0f",
        "name": "In Stock & Red",
        "filter": {
          "AND": [
            {
              "AVAILABILITY": {
                "EQ": "IN_STOCK"
              }
            },
            {
              "COLOR": {
                "IS_ANY": ["red"]
              }
            }
          ]
        },
        "created_at": "2019-06-14T18:38:49.640871Z",
        "updated_at": "2019-06-14T20:38:49.640871Z"
      }
    }
  ]
}
```

This endpoint will update a specified Product Set.

### HTTP Request[​**](#http-request-18 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_sets`

### Parameters[​**](#parameters-15 "Copy to clipboard")

| Parameter   | Default | Description |
| ----------- | ------- | ----------- |
| catalog\_id |         | Catalog ID  |

## Delete a Product Set[​**](#delete-a-product-set "Copy to clipboard")

```
curl -X DELETE -H https://adsapi.snapchat.com/v1/product_sets/8d2d659e-0e3c-4938-a417-09d1a8fa4348 \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "caf894e2-3bd1-420a-ae3a-5b1a19289488",
  "product_sets": []
}
```

This endpoint will delete a specified Product Set.

### HTTP Request[​**](#http-request-19 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/product_sets/{product_set_id}`

### Parameters[​**](#parameters-16 "Copy to clipboard")

| Parameter   | Default | Description |
| ----------- | ------- | ----------- |
| catalog\_id |         | Catalog ID  |

## Get All Product Sets[​**](#get-all-product-sets "Copy to clipboard")

```
curl
"https://adsapi.snapchat.com/v1/catalogs/306544db-be30-472c-ab87-c277b4d61d0f/product_sets?cursor=abc123&limit=50" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "caf894e2-3bd1-420a-ae3a-5b1a19289488",
  "product_sets": [
    {
      "sub_request_status": "SUCCESS",
      "product_set": {
        "id": "8d2d659e-0e3c-4938-a417-09d1a8fa4348",
        "catalog_id": "306544db-be30-472c-ab87-c277b4d61d0f",
        "name": "In Stock",
        "filter": {
          "AVAILABILITY": {
            "EQ": "IN_STOCK"
          }
        },
        "created_at": "2019-06-14T18:38:49.640871Z",
        "updated_at": "2019-06-14T18:38:49.640871Z"
      }
    }
  ],
  "paging": {
    "next_link": "https://adsapi.snapchat.com/v1/catalogs/306544db-be30-472c-ab87-c277b4d61d0f/product_sets?cursor=def456&limit=50"
  }
}
```

This endpoint will get all the Product Sets within the Catalog.

### HTTP Request[​**](#http-request-20 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_sets?cursor=abc123&limit=50`

### Parameters[​**](#parameters-17 "Copy to clipboard")

| Parameter   | Default | Description |
| ----------- | ------- | ----------- |
| catalog\_id |         | Catalog ID  |

## Get a Product Set by ID[​**](#get-a-product-set-by-id "Copy to clipboard")

```
curl
"https://adsapi.snapchat.com/v1/product_sets/8d2d659e-0e3c-4938-a417-09d1a8fa4348" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "caf894e2-3bd1-420a-ae3a-5b1a19289488",
  "product_sets": [
    {
      "sub_request_status": "SUCCESS",
      "product_set": {
        "id": "8d2d659e-0e3c-4938-a417-09d1a8fa4348",
        "catalog_id": "306544db-be30-472c-ab87-c277b4d61d0f",
        "name": "In Stock",
        "filter": {
          "AVAILABILITY": {
            "EQ": "IN_STOCK"
          }
        },
        "created_at": "2019-06-14T18:38:49.640871Z",
        "updated_at": "2019-06-14T18:38:49.640871Z"
      }
    }
  ]
}
```

This endpoint will get a specified Product Set.

### HTTP Request[​**](#http-request-21 "Copy to clipboard")

`GET: https://adsapi.snapchat.com/v1/product_sets/{product_set_id}`

### Parameters[​**](#parameters-18 "Copy to clipboard")

| Parameter        | Default | Description    |
| ---------------- | ------- | -------------- |
| product\_set\_id |         | Product Set ID |

## Create the Campaign[​**](#create-the-campaign "Copy to clipboard")

For DPA, the following fields have been updated or added to the Campaign object:

| Attribute           | Description                                           | Required | Possible Values |
| ------------------- | ----------------------------------------------------- | -------- | --------------- |
| product\_properties | Product Properties to be associated with the Campaign | Yes      | See table below |

### product\_properties[​**](#product_properties "Copy to clipboard")

| Attribute   | Description                                               | Required | Possible Values                                         |
| ----------- | --------------------------------------------------------- | -------- | ------------------------------------------------------- |
| catalog\_id | The Product Catalog ID to be associated with the Campaign | Yes      | "product\_properties": {"catalog\_id": "1bcfb8cd-2e57"} |

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
   -d '"campaigns": [{"name": "First DPA campaign", "ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca","daily_budget_micro": "100000000000","status": "PAUSED","start_time": "2019-12-01T17:12:49.707Z","end_time": "2019-12-12T17:12:49.707Z","product_properties" : {"catalog_id": "079d2a83-e422-4c0e-918b-8db17f087205"}}]}' \
"https://adsapi.snapchat.com/v1/adaccounts/{ad_acount_id}/campaigns"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5d8bd65100ff0d03b71380cd950001737e616473617069736300016275696c642d34353936393233352d312d3239312d3100010119",
  "campaigns": [
    {
      "sub_request_status": "SUCCESS",
      "campaign": {
        "id": "41b98396-4aaa-4a8e-acd4-50d25ac87488",
        "updated_at": "2019-09-25T21:04:18.433Z",
        "created_at": "2019-09-25T21:04:18.433Z",
        "name": "First DPA campaign",
        "ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca",
        "daily_budget_micro": 100000000000,
        "status": "PAUSED",
        "objective": "BRAND_AWARENESS",
        "start_time": "2019-12-01T17:12:49.707Z",
        "end_time": "2019-12-12T17:12:49.707Z",
        "product_properties": {
          "catalog_id": "079d2a83-e422-4c0e-918b-8db17f087205"
        }
      }
    }
  ]
}
```

## Pixel[​**](#pixel "Copy to clipboard")

The Pixel associated with the Ad Account will be the one assumed as the event source for targeting.

## Create the Ad Squad[​**](#create-the-ad-squad "Copy to clipboard")

DPA Ad Squads have specific requirements for the `targeting` and `optimization_goal` attributes, DPA Ad Squads also require the `product_properties` attribute. Visit [Ad Squads](/marketing-api/Ads-API/ad-squads.md#attributes) for the full list.

| Attribute                    | Description                                                                                     | Required                                                           | Possible Values                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| campaign\_id                 | Campaign ID                                                                                     | R                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid\_micro                   | Max Bid (micro-currency)                                                                        | R                                                                  | Minimum value 10000 , Maximum value 1000000000                                                                                                                                                                                                                                                                                                                                                               |
| billing\_event               | Billing Event                                                                                   | R                                                                  | IMPRESSION                                                                                                                                                                                                                                                                                                                                                                                                   |
| daily\_budget\_micro         | Daily Budget (micro-currency)                                                                   | one of daily\_budget\_micro or lifetime\_budget\_micro must be set | Minimum value 5000000 across all supported currencies                                                                                                                                                                                                                                                                                                                                                        |
| lifetime\_budget\_micro      | Lifetime budget (micro-currency)                                                                | one of lifetime\_budget\_micro or daily\_budget\_micro must be set |                                                                                                                                                                                                                                                                                                                                                                                                              |
| end\_time                    | End time                                                                                        | O                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                              |
| name                         | Ad Squad name                                                                                   | R                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                              |
| optimization\_goal           | Optimization Goal                                                                               | R                                                                  | **For prospecting**; IMPRESSIONS, SWIPES, APP\_INSTALLS, VIDEO\_VIEWS, VIDEO\_VIEWS\_15\_SEC, PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, PIXEL\_PURCHASE, PIXEL\_SIGNUP, APP\_ADD\_TO\_CART, APP\_PURCHASE, APP\_SIGNUP , **For re-targeting**; PIXEL\_PURCHASE, PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, APP\_PURCHASE, APP\_SIGNUP, APP\_ADD\_TO\_CART, APP\_REENGAGE\_OPEN, APP\_REENGAGE\_PURCHASE, SWIPES |
| placement\_v2                | Placement                                                                                       | R                                                                  | Json object containing advanced placement options See [placement\_v2](/marketing-api/Ads-API/ad-squads.md#placement-v2)                                                                                                                                                                                                                                                                                      |
| start\_time                  | Start time                                                                                      | O                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                              |
| status                       | Ad Squad status                                                                                 | R                                                                  | ACTIVE, PAUSED                                                                                                                                                                                                                                                                                                                                                                                               |
| story\_ad\_creative\_type    | Indicates the type of Creative used in Dynamic Story Ads, required when using Dynamic Story Ads | O                                                                  | APP\_INSTALL, WEB\_VIEW, DEEP\_LINK                                                                                                                                                                                                                                                                                                                                                                          |
| targeting                    | Targeting spec                                                                                  | R                                                                  | Must contain `product_audiences` array for retargeting. For prospecting, the `product_audiences` array is optional and you can omit the array if you don't use the Snap Pixel, also see [App Install states targeting](/marketing-api/Ads-API/targeting.md#app-install-states)                                                                                                                               |
| type                         | Ad Squad Type                                                                                   | R                                                                  | SNAP\_ADS                                                                                                                                                                                                                                                                                                                                                                                                    |
| cap\_and\_exclusion\_config  | The frequency cap and exclusion spec                                                            | O                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                              |
| ad\_scheduling\_config       | The schedule for running ads                                                                    | O                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                              |
| bid\_strategy                | Bidding strategy for this Ad Squad                                                              | R                                                                  | AUTO\_BID, LOWEST\_COST\_WITH\_MAX\_BID, MIN\_ROAS, TARGET\_COST, see [bid\_strategy](/marketing-api/Ads-API/ad-squads.md#bid-strategy)                                                                                                                                                                                                                                                                      |
| roas\_value\_micro           | The minimum ROAS for the MIN\_ROAS BidStrategy                                                  | R if BidStrategy = MIN\_ROAS                                       | Minimum desired ROAS                                                                                                                                                                                                                                                                                                                                                                                         |
| pixel\_id                    | Pixel to be associated with the Ad Squad                                                        | Required for **retargeting**, Optional for **prospecting**         |                                                                                                                                                                                                                                                                                                                                                                                                              |
| measurement\_provider\_names | approved measurement provider                                                                   | O                                                                  | MOAT\_SS, DOUBLEVERIFY                                                                                                                                                                                                                                                                                                                                                                                       |
| delivery\_constraint         | Type of delivery                                                                                | R                                                                  | DAILY\_BUDGET (when using daily\_budget\_micro), LIFETIME\_BUDGET (when using lifetime\_budget\_micro)                                                                                                                                                                                                                                                                                                       |
| pacing\_type                 | Type of pacing                                                                                  | O                                                                  | STANDARD (default), ACCELERATED                                                                                                                                                                                                                                                                                                                                                                              |
| event\_sources               | Snap App Id to be associated with the Ad Squad                                                  | O                                                                  | Availble for Dynamic Product Ads when using APP\_INSTALL / DEEP\_LINK, see [App Install states](/marketing-api/Ads-API/targeting.md#app-install-states)                                                                                                                                                                                                                                                      |

For DPA, the following attribute has been added to the Ad Squad object. Only retargeting and prospecting are supported now, cross-sell and upsell use cases will be supported soon.

| Attribute           | Description                                           | Required | Possible Values |
| ------------------- | ----------------------------------------------------- | -------- | --------------- |
| product\_properties | Product Properties to be associated with the Ad Squad | R        | See table below |

### product\_properties[​**](#product_properties-1 "Copy to clipboard")

| Attribute         | Description                                           | Required  | Possible Values                                         |
| ----------------- | ----------------------------------------------------- | --------- | ------------------------------------------------------- |
| product\_set\_id  | The Product Set ID to be associated with the Ad Squad | R         | "product\_properties": {"catalog\_id": "1bcfb8cd-2e57"} |
| catalog\_vertical | Catalog vertical, automatically set by the Catalog    | Read-only | COMMERCE, HOTELS, PLACES, FLIGHTS                       |

### product\_audiences[​**](#product_audiences "Copy to clipboard")

| Attribute          | Description                                           | Required | Possible Values                                                           |
| ------------------ | ----------------------------------------------------- | -------- | ------------------------------------------------------------------------- |
| event\_type        | The Pixel or App event type to be targeted            | R        | Only PAGE\_VIEW, VIEW\_CONTENT, ADD\_CART, PURCHASE are supported         |
| product\_set       | The Product Set ID used to track pixel events against | R        | For retargeting, product\_set must match product\_set\_id on the Ad Squad |
| retention\_seconds | Retention in seconds                                  | R        | Min 86400 (1 day), Max 2592000 (30 days)                                  |
| operation          | Operation to be applied                               | R        | INCLUDE or EXCLUDE                                                        |

## Prospecting Ad Squad[​**](#prospecting-ad-squad "Copy to clipboard")

Prospecting does not require that the Snap Pixel is activated at Ad Account level and associated with the Ad Squad, having a pixel however will allow you to track PIXEL\_PURCHASE events which along with the purchase value and transaction id will allow you to calculate a Return on Ad Spend.

### Prospecting Example[​**](#prospecting-example "Copy to clipboard")

```
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  -d '{"adsquads": [{"name": "DPA Prospecting Ad Squad example","optimization_goal": "IMPRESSIONS","status": "ACTIVE","campaign_id": "4114749d-7362-42e8-b05d-48ef7984a91d","type": "SNAP_ADS","targeting": {"regulated_content": false,"geos": [{"country_code": "us"}],"product_audiences": [{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "PAGE_VIEW","retention_seconds": 1209600,"operation": "EXCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "ADD_CART","retention_seconds": 1209600,"operation": "EXCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "PURCHASE","retention_seconds": 1209600,"operation": "EXCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "VIEW_CONTENT","retention_seconds": 1209600,"operation": "EXCLUDE"}],"auto_expansion_options":{"interest_expansion_option":{"enabled": true},"custom_audience_expansion_option":{"enabled": true}}},"placement_v2": {"config": "AUTOMATIC"},"billing_event": "IMPRESSION","bid_strategy": "AUTO_BID","daily_budget_micro": 50000000,"start_time": "2020-06-16T23:25:34.370Z","end_time": "2020-06-21T06:59:59.000Z","pixel_id": "9315b2c2-3680-411d-b6c1-d17de25fc1e0","delivery_constraint": "DAILY_BUDGET","pacing_type": "STANDARD","product_properties": {"product_set_id": "da17a495-0392-448f-b4f4-f027ecdcb794"}}]}' \
https://adsapi.snapchat.com/v1/campaigns/4114749d-7362-42e8-b05d-48ef7984a91d/adsquads
```

> The above example request for Prospecting returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5eea238500ff08f85033418b420001737e616473617069736300016275696c642d37316537353330622d312d3335392d3300010129",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "5d9556b8-eb0c-4209-b23a-385a79918e6b",
        "updated_at": "2020-06-17T14:07:02.933Z",
        "created_at": "2020-06-17T14:07:02.933Z",
        "name": "DPA Prospecting Ad Squad example",
        "status": "ACTIVE",
        "campaign_id": "4114749d-7362-42e8-b05d-48ef7984a91d",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "product_audiences": [
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "PAGE_VIEW",
              "retention_seconds": 1209600,
              "operation": "EXCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "ADD_CART",
              "retention_seconds": 1209600,
              "operation": "EXCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "PURCHASE",
              "retention_seconds": 1209600,
              "operation": "EXCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "VIEW_CONTENT",
              "retention_seconds": 2592000,
              "operation": "EXCLUDE"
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
        "start_time": "2020-06-16T23:25:34.370Z",
        "end_time": "2020-06-21T06:59:59.000Z",
        "optimization_goal": "IMPRESSIONS",
        "pixel_id": "9315b2c2-3680-411d-b6c1-d17de25fc1e0",
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "product_properties": {
          "product_set_id": "da17a495-0392-448f-b4f4-f027ecdcb794",
          "catalog_vertical": "COMMERCE"
        }
      }
    }
  ]
}
```

Show more▼

In the following example of `product_audiences` we target all users who haven't triggered the specific events PAGE\_VIEW, ADD\_CART, PURCHASE, VIEW\_CONTENT on your website/app for the past 14 days = 1209600 seconds.

`"product_audiences": [`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "PAGE_VIEW",`<br />`"retention_seconds": 1209600,`<br />`"operation": "EXCLUDE"`<br />`},`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "ADD_CART",`<br />`"retention_seconds": 1209600,`<br />`"operation": "EXCLUDE"`<br />`},`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "PURCHASE",`<br />`"retention_seconds": 1209600,`<br />`"operation": "EXCLUDE"`<br />`},`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "VIEW_CONTENT",`<br />`"retention_seconds": 1209600,`<br />`"operation": "EXCLUDE"`<br />`}`<br />`]`

## Retargeting Ad Squad[​**](#retargeting-ad-squad "Copy to clipboard")

Retargeting requires that you have a Pixel activated and associated with the Ad Squad.

### Retargeting Example 1[​**](#retargeting-example-1 "Copy to clipboard")

```
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  -d '{"adsquads": [{"name": "DPA Retargeting Ad Squad - Viewers and Add Cart","optimization_goal": "SWIPES","status": "ACTIVE","campaign_id": "4114749d-7362-42e8-b05d-48ef7984a91d","type": "SNAP_ADS","targeting": {"regulated_content": false,"geos": [{"country_code": "us"}],"product_audiences": [{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "PAGE_VIEW","retention_seconds": 1209600,"operation": "INCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "ADD_CART","retention_seconds": 1209600,"operation": "INCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "PURCHASE","retention_seconds": 1209600,"operation": "EXCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "VIEW_CONTENT","retention_seconds": 1209600,"operation": "INCLUDE"}],"auto_expansion_options":{"interest_expansion_option":{"enabled": true},"custom_audience_expansion_option":{"enabled": true}}},"placement_v2": {"config": "AUTOMATIC"},"billing_event": "IMPRESSION","bid_strategy": "TARGET_COST","bid_micro": 1000000,"daily_budget_micro": 50000000,"start_time": "2020-06-16T23:25:34.370Z","end_time": "2020-06-21T06:59:59.000Z","pixel_id": "9315b2c2-3680-411d-b6c1-d17de25fc1e0","delivery_constraint": "DAILY_BUDGET","pacing_type": "STANDARD","product_properties": {"product_set_id": "da17a495-0392-448f-b4f4-f027ecdcb794"}}]}' \
https://adsapi.snapchat.com/v1/campaigns/4114749d-7362-42e8-b05d-48ef7984a91d/adsquads
```

> The above request for Retargeting Example 1 returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5eea3a9800ff07b42dbea034bf0001737e616473617069736300016275696c642d37316537353330622d312d3335392d3300010122",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "a7171164-12b0-4576-a441-52eb57679ede",
        "updated_at": "2020-06-17T03:44:19.788Z",
        "created_at": "2020-06-17T00:44:19.486Z",
        "name": "DPA Retargeting Ad Squad - Viewers and Add Cart",
        "status": "ACTIVE",
        "campaign_id": "4114749d-7362-42e8-b05d-48ef7984a91d",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "product_audiences": [
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "PAGE_VIEW",
              "retention_seconds": 1209600,
              "operation": "INCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "ADD_CART",
              "retention_seconds": 1209600,
              "operation": "INCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "PURCHASE",
              "retention_seconds": 1209600,
              "operation": "EXCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "VIEW_CONTENT",
              "retention_seconds": 1209600,
              "operation": "INCLUDE"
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
        "bid_strategy": "TARGET_COST",
        "daily_budget_micro": 50000000,
        "start_time": "2020-06-16T23:25:34.370Z",
        "end_time": "2020-06-21T06:59:59.000Z",
        "optimization_goal": "SWIPES",
        "pixel_id": "9315b2c2-3680-411d-b6c1-d17de25fc1e0",
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "product_properties": {
          "product_set_id": "da17a495-0392-448f-b4f4-f027ecdcb794",
          "catalog_vertical": "COMMERCE"
        }
      }
    }
  ]
}
```

Show more▼

In the following example of `product_audiences` we target all users who have triggered the specific events PAGE\_VIEW, ADD\_CART, VIEW\_CONTENT, but not triggered a PURCHASE event on your website/app in the past 14 days = 1209600 seconds.

`"product_audiences": [`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "PAGE_VIEW",`<br />`"retention_seconds": 1209600,`<br />`"operation": "INCLUDE"`<br />`},`<br />`{ ``"product_set": "{{product_set_id}}",`<br />`"event_type": "VIEW_CONTENT",`<br />`"retention_seconds": 1209600,`<br />`"operation": "INCLUDE"`<br />`},`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "ADD_CART",`<br />`"retention_seconds": 1209600,`<br />`"operation": "INCLUDE"`<br />`},`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "PURCHASE",`<br />`"retention_seconds": 1209600,`<br />`"operation": "EXCLUDE"`<br />`}`<br />`]`

### Retargeting Example 2[​**](#retargeting-example-2 "Copy to clipboard")

```
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  -d '{"adsquads": [{"name": "DPA Retargeting Ad Squad - Add Cart","optimization_goal": "PIXEL_PURCHASE","status": "ACTIVE","campaign_id": "4114749d-7362-42e8-b05d-48ef7984a91d","type": "SNAP_ADS","targeting": {"regulated_content": false,"geos": [{"country_code": "us"}],"product_audiences": [{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "ADD_CART","retention_seconds": 2592000,"operation": "INCLUDE"},{"product_set": "da17a495-0392-448f-b4f4-f027ecdcb794","event_type": "PURCHASE","retention_seconds": 2592000,"operation": "EXCLUDE"}],"auto_expansion_options":{"interest_expansion_option":{"enabled": true},"custom_audience_expansion_option":{"enabled": true}}},"placement_v2": {"config": "AUTOMATIC"},"billing_event": "IMPRESSION","bid_strategy": "TARGET_COST","bid_micro": 1000000,"daily_budget_micro": 50000000,"start_time": "2020-06-16T23:25:34.370Z","end_time": "2020-06-21T06:59:59.000Z","pixel_id": "9315b2c2-3680-411d-b6c1-d17de25fc1e0","delivery_constraint": "DAILY_BUDGET","pacing_type": "STANDARD","product_properties": {"product_set_id": "da17a495-0392-448f-b4f4-f027ecdcb794"}}]}' \
https://adsapi.snapchat.com/v1/campaigns/4114749d-7362-42e8-b05d-48ef7984a91d/adsquads
```

> The above request for Retargeting Example 2 returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5eea3a9800ff07b42dbea034bf0001737e616473617069736300016275696c642d37316537353330622d312d3335392d3300010122",
  "adsquads": [
    {
      "sub_request_status": "SUCCESS",
      "adsquad": {
        "id": "a7171164-12b0-4576-a441-52eb57679ede",
        "updated_at": "2020-06-15T03:44:19.788Z",
        "created_at": "2020-06-15T00:44:19.486Z",
        "name": "DPA Retargeting Ad Squad - Add Cart",
        "status": "ACTIVE",
        "campaign_id": "4114749d-7362-42e8-b05d-48ef7984a91d",
        "type": "SNAP_ADS",
        "targeting": {
          "regulated_content": false,
          "geos": [
            {
              "country_code": "us"
            }
          ],
          "product_audiences": [
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "ADD_CART",
              "retention_seconds": 2592000,
              "operation": "INCLUDE"
            },
            {
              "product_set": "da17a495-0392-448f-b4f4-f027ecdcb794",
              "event_type": "PURCHASE",
              "retention_seconds": 2592000,
              "operation": "EXCLUDE"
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
        "bid_strategy": "TARGET_COST",
        "daily_budget_micro": 50000000,
        "start_time": "2020-06-18T23:25:34.370Z",
        "end_time": "2020-06-21T06:59:59.000Z",
        "optimization_goal": "PIXEL_PURCHASE",
        "pixel_id": "9315b2c2-3680-411d-b6c1-d17de25fc1e0",
        "delivery_constraint": "DAILY_BUDGET",
        "pacing_type": "STANDARD",
        "product_properties": {
          "product_set_id": "da17a495-0392-448f-b4f4-f027ecdcb794"
        }
      }
    }
  ]
}
```

Show more▼

In the following example of `product_audiences` we target all users who have triggered ADD\_CART, but not triggered a PURCHASE event on your website/app, in the past 30 days = 2592000 seconds.

`"product_audiences": [`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "ADD_CART",`<br />`"retention_seconds": 2592000,`<br />`"operation": "INCLUDE"`<br />`},`<br />`{`<br />`"product_set": "{{product_set_id}}",`<br />`"event_type": "PURCHASE",`<br />`"retention_seconds": 2592000,`<br />`"operation": "EXCLUDE"`<br />`}`<br />`]`

## Create a Creative[​**](#create-a-creative "Copy to clipboard")

For DPA, the following fields have been updated or added to the Creative object. Only Creatives of type WEB\_VIEW, APP\_INSTALL and DEEP\_LINK are supported now. To view the full list of Creative attributes visit [this](/marketing-api/Ads-API/creatives.md).

| Attribute                   | Description                                                              | Required | Possible Values                                                                                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| render\_type                | Render Type                                                              | Yes      | DYNAMIC (required for DPA)                                                                                                                                                           |
| type                        | Type of the Creative                                                     | Yes      | Must be set to WEB\_VIEW, APP\_INSTALL or DEEP\_LINK for render\_type=DYNAMIC. If type is APP\_INSTALL or DEEP\_LINK, Campaign must contain “measurement\_spec” for proper tracking. |
| dynamic\_render\_properties | Properties to be set when render\_type is DYNAMIC                        | Yes      | See table below                                                                                                                                                                      |
| url\_macro\_parameters      | Property that provides url macro parameters appended to all product urls | O        | Supported macros: - campaign name<br />- campaign id<br />- adSet name<br />- adSet id<br />- ad id<br />Format eg: utm\_campaign=campaign.id\&utm\_term=ad.name                     |

> IMPORTANT! Shopify advertisers using the [Snapchat Ads App for Shopify](https://apps.shopify.com/snapchat-ads) will have their "snap\_campaign\_id" URL parameter set to a default, unique identifier for web view and deep link ads. This is to ensure proper attribution in the Shopify Admin Dashboard. The "snap\_campaign\_id" URL parameter cannot be overwritten by the Snapchat URL Macros builder or with url\_macro\_parameters.

### dynamic\_render\_properties[​**](#dynamic_render_properties "Copy to clipboard")

| Attribute             | Description                                                                       | Required | Possible Values                                                                                                       |
| --------------------- | --------------------------------------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------- |
| dynamic\_template\_id | ID of the Dynamic template to be used                                             | R        | Dynamic Template ID                                                                                                   |
| product\_set\_id      | ID of the Product Set from which products will be selected to be shown in the ads | Yes      | Valid Product Set ID. Product Set must exist. Product Set must have products. Must match Ad Squad’s product\_set\_id. |

```
curl -X POST \
  -d '{"creatives": [{"name": "DPA Ad", "ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca", "type": "WEB_VIEW", "headline": "Shopping Forever", "call_to_action": "SHOP_NOW", "render_type": "DYNAMIC", "url_macro_parameters": "utm_campaign=adset.name&utm_content=ad.id","profile_properties": {"profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"}, "dynamic_render_properties": {"dynamic_template_id": "75aa5c00-cabf-4b37-991a-7462ecf9a1cc", "product_set_id": "62984de1-0c0c-46e6-a21b-14e9cf5e2523"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
https://adsapi.snapchat.com/v1/adaccounts/497979f0-ed17-4971-8288-054883f1cbca/creatives
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5d8c2f9c00ff051b94bb93a0a70001737e616473617069736300016275696c642d35653536303765312d312d3239312d3500010124",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "bb0c57ca-8bf2-4f15-8162-704e9c33d88e",
        "updated_at": "2019-09-26T03:25:16.459Z",
        "created_at": "2019-09-26T03:25:16.459Z",
        "name": "DPA Ad",
        "ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Shopping Forever",
        "call_to_action": "SHOP_NOW",
        "render_type": "DYNAMIC",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "dynamic_render_properties": {
          "dynamic_template_id": "75aa5c00-cabf-4b37-991a-7462ecf9a1cc",
          "product_set_id": "62984de1-0c0c-46e6-a21b-14e9cf5e2523"
        },
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD"
      }
    }
  ]
}
```

Show more▼

## Create the Ad[​**](#create-the-ad "Copy to clipboard")

For DPA, the following fields have been updated or added to the Ad object. To view the full list of Ads attributes visit [this](/marketing-api/Ads-API/ads.md)

| Attribute     | Description                                | Required | Possible Values                                                                                                                                                              |
| ------------- | ------------------------------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| creative\_id  | ID of the Creative to be used              | Yes      | product\_set\_id of the Creative used must match the product\_set\_id on the Ad Squad associated with this Ad.                                                               |
| ad\_squad\_id | ID of the Ad Squad                         | Yes      | Ad Squad must have a `product_set_id` associated with it. And `product_set_id` of the Creative used must match the `product_set_id` on the Ad Squad associated with this Ad. |
| type          | Type of the Ad                             | Yes      | Must be set to REMOTE\_WEBPAGE, APP\_INSTALL or DEEP\_LINK. If type is APP\_INSTALL or DEEP\_LINK, Campaign must contain “measurement\_spec” for proper tracking.            |
| render\_type  | The render type for the Dynamic Product Ad | Required | DYNAMIC                                                                                                                                                                      |

```
curl -X POST \
  -d '{"ads": [{"name": "DPA Ad", "ad_squad_id": "57d7ad65-1a40-40da-9443-6eafb15b0273", "creative_id": "bb0c57ca-8bf2-4f15-8162-704e9c33d88e", "status": "PAUSED", "type": "REMOTE_WEBPAGE", "render_type": "DYNAMIC"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
https://adsapi.snapchat.com/v1/adsquads/57d7ad65-1a40-40da-9443-6eafb15b0273/ads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5d8c331f00ff0a2bc7749e4dbc0001737e616473617069736300016275696c642d35653536303765312d312d3239312d3500010145",
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "1c0deb89-bf95-458f-9c57-32c736046135",
        "updated_at": "2019-09-26T03:40:16.264Z",
        "created_at": "2019-09-26T03:40:16.264Z",
        "name": "DPA Ad",
        "ad_squad_id": "57d7ad65-1a40-40da-9443-6eafb15b0273",
        "creative_id": "bb0c57ca-8bf2-4f15-8162-704e9c33d88e",
        "status": "PAUSED",
        "type": "REMOTE_WEBPAGE",
        "render_type": "DYNAMIC",
        "review_status": "APPROVED"
      }
    }
  ]
}
```

## Dynamic Templates[​**](#dynamic-templates "Copy to clipboard")

Dynamic Templates allows you to construct your own product template for use with your Dynamic Ads. The Dynamic Template entity is made up of a combination of Overlays and Text Overlays which define what the template will look like when it renders.

### Dynamic Template Attributes[​**](#dynamic-template-attributes "Copy to clipboard")

| Name                   | Description                                                                     | Required | Possible Values                                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id        | Ad Account ID                                                                   | R        |                                                                                                                                        |
| name                   | Template Name                                                                   | R        | Max length 375 characters                                                                                                              |
| ios\_url               | The URL which will render the Ad                                                | R        | <https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html>                                                                  |
| android\_url           | The URL which will render the Ad                                                | R        | <https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html>                                                                  |
| layout                 | Layout of the template                                                          | R        | AUTOMATIC, FILL\_WIDTH, FILL\_HEIGHT, FIT, HEADER, TILT, CAROUSEL\*, SLIDESHOW\*                                                       |
| text\_fields           | Text field out of Catalog attributes                                            | R        | Array with a maximum of two Text fields from the [Catalog attributes](https://businesshelp.snapchat.com/en-US/a/product-catalog-specs) |
| background\_color      | Background color of template                                                    | O        | Represented as three- or six-digit hexadecimal number                                                                                  |
| background\_media\_id  | Media ID of the image that will be used as a background of the Dynamic Template | O        | Media ID in UUID format number                                                                                                         |
| preferred\_image\_tags | Array of Image tags out of Product Feed                                         | O        | A list of Image tags from the product feed, see section on [preferred\_image\_tags](#preferred-image-tags)                             |
| preferred\_video\_tags | Array of Video tags out of Product Feed                                         | O        | A list of Video tags from the product feed, see section on [preferred\_video\_tags](#preferred-video-tags)                             |
| overlay\_specs         | Array of Overlay elements                                                       | O        | See Overlay table                                                                                                                      |

\* The CAROUSEL and SLIDESHOW layout requires that the Creative is a Collection Ad.

### text\_fields - Catalog specific[​**](#text_fields---catalog-specific "Copy to clipboard")

The options available for the `text_fields` depends on the vertical of the Catalog.

#### COMMERCE catalog[​**](#commerce-catalog "Copy to clipboard")

The options available to the `text_fields` attribute when using the COMMERCE catalog.

| Catalog name   | Template name        |
| -------------- | -------------------- |
| Title          | title                |
| Price          | price                |
| Description    | descriptionTruncated |
| Sale Price     | salePrice            |
| Availability   | availability         |
| Brand          | brand                |
| Condition      | condition            |
| Age Group      | ageGroup             |
| Colour         | color                |
| Gender         | gender               |
| Product Type   | productType          |
| Size           | size                 |
| Custom Label 0 | customLabel\_0       |
| Custom Label 1 | customLabel\_1       |
| Custom Label 2 | customLabel\_2       |
| Custom Label 3 | customLabel\_3       |
| Custom Label 4 | customLabel\_4       |

#### HOTELS catalog[​**](#hotels-catalog "Copy to clipboard")

The options available to the `text_fields` attribute when using the HOTELS catalog.

| Catalog name      | Template name        |
| ----------------- | -------------------- |
| Name              | name                 |
| Price             | price                |
| Description       | descriptionTruncated |
| Sale price        | salePrice            |
| Brand             | brand                |
| Guest rating      | guestRating          |
| Loyalty programme | loyaltyProgram       |
| Number of raters  | numberOfReviewers    |
| Star rating       | starRating           |
| Custom Label 0    | customLabel\_0       |
| Custom Label 1    | customLabel\_1       |
| Custom Label 2    | customLabel\_2       |
| Custom Label 3    | customLabel\_3       |
| Custom Label 4    | customLabel\_4       |

#### FLIGHTS catalog[​**](#flights-catalog "Copy to clipboard")

The options available to the `text_fields` attribute when using the FLIGHT catalog.

| Catalog name        | Template name        |
| ------------------- | -------------------- |
| Title               | title                |
| Price               | price                |
| Description         | descriptionTruncated |
| Origin airport      | originAirport        |
| Destination airport | destinationAirport   |
| Origin city         | originCity           |
| Destination city    | destinationCity      |
| Custom Label 0      | customLabel\_0       |
| Custom Label 1      | customLabel\_1       |
| Custom Label 2      | customLabel\_2       |
| Custom Label 3      | customLabel\_3       |
| Custom Label 4      | customLabel\_4       |

### Overlay Attributes[​**](#overlay-attributes "Copy to clipboard")

| Name                      | Description                             | Required                      | Possible Values                                                                                                          |
| ------------------------- | --------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| type                      | The type of overlay                     | R                             | IMAGE, FRAME, TEXT                                                                                                       |
| media\_id                 | Media ID of an IMAGE/FRAME type overlay | O, R when type is IMAGE/FRAME | Media ID                                                                                                                 |
| text                      | The text of a TEXT type overlay         | O                             | Max length 34 characters                                                                                                 |
| position                  | Position of the overlay                 | R                             | BOTTOM\_MIDDLE, BOTTOM\_LEFT, BOTTOM\_RIGHT, CENTER, TOP\_MIDDLE, TOP\_LEFT, TOP\_RIGHT, must be CENTER if type is FRAME |
| opacity                   | Opacity of the overlay                  | O                             | Integer, between 75-100                                                                                                  |
| text\_overlay\_properties | Text Overlay                            | O                             | See Text Overlay table                                                                                                   |

### Text Overlay Attributes[​**](#text-overlay-attributes "Copy to clipboard")

| Name         | Description                                                           | Required | Possible Values                                       |
| ------------ | --------------------------------------------------------------------- | -------- | ----------------------------------------------------- |
| shape        | Background shape of text overlay, NONE means no shape underneath text | R        | NONE, CIRCLE, PILL, RECTANGLE                         |
| shape\_color | Color of background of text overlay                                   | O        | Represented as three- or six-digit hexadecimal number |
| text\_color  | Color of the text in the text overlay                                 | R        | Represented as three- or six-digit hexadecimal number |

## Preferred Image Tags[​**](#preferred-image-tags "Copy to clipboard")

If a product feed includes the columns for additional images (`image.url` and `image.tag`) there is an option to use the attribute `preferred_image_tags` in the Dynamic Template.

When a Dynamic Template includes the `preferred_image_tags` attribute the Template will first look at the value in the `image.tags` column and attempt to fetch the corresponding image url out of the `image.url` column.

If no corresponding image url can be found in the product feed the image in the `image_link` column will be used for the Creative.

### Preferred Image Tags Example[​**](#preferred-image-tags-example "Copy to clipboard")

Here is a product feed that includes the columns required for additional images to be pulled into a Creative via the Dynamic Template.

| id   | title              | image\_link                                                                    | price | availability | image\[0].url                                                                    | image\[0].tag\[0]  |
| ---- | ------------------ | ------------------------------------------------------------------------------ | ----- | ------------ | -------------------------------------------------------------------------------- | ------------------ |
| A001 | Spectacles Classic | `https://developers.snap.com/assets/images/white-bg-spectacles3-1020x1020.jpg` | 129   | IN\_STOCK    | `https://developers.snap.com/assets/images/spectacles3-1020x1020.jpg`            | spectacles\_friday |
| A002 | Spectacles Charger | `https://developers.snap.com/assets/images/white-bg-cable1020x1020.png`        | 15    | IN\_STOCK    | `https://https://developers.snap.com/assets/images/charging-cable-1020x1020.jpg` | spectacles\_friday |

The below Dynamic Template uses `preferred_image_tags`, in this case the logic is instructed to look for the tag value *spectacles\_friday*, since this value is present in the Product feed the corresponding image URL in the product feed will be used for the Creative.

```
{
  "dynamic_template": {
    "name": "Preferred Image tags demo Template",
    "ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca",
    "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
    "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
    "layout": "AUTOMATIC",
    "text_fields": ["", ""],
    "preferred_image_tags": ["spectacles_friday"]
  }
}
```

## Preferred Video Tags[​**](#preferred-video-tags "Copy to clipboard")

A product feed can be used with Videos if it contains the columns `video.url` and `video.tag`.

When a Dynamic Template includes the `preferred_video_tags` attribute the Template will first look at the value in the `video.tags` column and attempt to fetch the corresponding video out of the `video.url` column.

If no video is found in the product feed, the logic will instead look at the `preferred_image_tags` and look for the tag in the `image.tag` column, if found the corresponding `image.url` will be used in the Creative.

If neither a video or image can be found, the image in the `image_link` column will be used for the Creative.

### Preferred Video Tags Example[​**](#preferred-video-tags-example "Copy to clipboard")

Here is a product feed that includes the columns required for both additional images and for a video to be pulled into a Creative using a Dynamic Template.

| id   | title              | image\_link                                                                     | price | availability | video\[0].url                                                        | video\[0].tag\[0] | image\[0].url                                                            | image\[0].tag\[0]  |
| ---- | ------------------ | ------------------------------------------------------------------------------- | ----- | ------------ | -------------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------ | ------------------ |
| A001 | Spectacles Classic | `https://developers.snap.com/assets/images/white-bg-spectacles3-1020x1020.jpg`  | 129   | IN\_STOCK    | `https://developers.snap.com/assets/images//spectacles-original.mov` | spectacles\_hand  | `https://developers.snap.com/assets/images/spectacles3-1020x1020.jpg`    | spectacles\_friday |
| A002 | Spectacles Charger | `https://https://developers.snap.com/assets/images/white-bg-cable1020x1020.png` | 15    | IN\_STOCK    | `https://developers.snap.com/assets/images/spectacles-cable.mov`     | spectacles\_hand  | `https://developers.snap.com/assets/images/charging-cable-1020x1020.jpg` | spectacles\_friday |

The below Dynamic Template specifies both `preferred_video_tags` and `preferred_image_tags`, the order of preference would be to first use the video for the tag `spectacles_hand` , if the video isn't available the second choice would be the image for the tag `spectacles_friday`, if that image isn't available the image in the `image_link` column will be used for the Creative.

```
{
  "dynamic_template": {
    "name": "Preferred Video and Image Tags demo Template",
    "ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca",
    "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
    "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
    "layout": "AUTOMATIC",
    "text_fields": ["", ""],
    "preferred_video_tags": ["spectacles_hand"],
    "preferred_image_tags": ["spectacles_friday"]
  }
}
```

## Media Requirements[​**](#media-requirements "Copy to clipboard")

The Media used for IMAGE/FRAME overlays within a Dynamic Template have the following requirements.

### File Requirements[​**](#file-requirements "Copy to clipboard")

| Name          | Description   | File Type  | File Dimension   | File size   |
| ------------- | ------------- | ---------- | ---------------- | ----------- |
| Overlay Frame | Used as frame | JPG or PNG | 1080px \* 1920px | maximum 2mb |
| Overlay Image | Used as logo  | JPG or PNG | 200px \* 200px   | maximum 2mb |

### Media Requirements[​**](#media-requirements-1 "Copy to clipboard")

| Attribute       | Description   | Required | Possible Values |
| --------------- | ------------- | -------- | --------------- |
| ad\_account\_id | Ad Account ID | R        |                 |
| name            | Media name    | R        |                 |
| type            | Media Type    | R        | IMAGE           |
| visibility      |               | R        | INVISIBLE       |

## Create Dynamic Template[​**](#create-dynamic-template "Copy to clipboard")

```
curl -X POST \
  -d '{"dynamic_templates": [{"ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","name": "Test Template III","ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","layout": "FILL_WIDTH","text_fields": ["title","price"],"background_color": "FFFF00","overlay_specs": [{"type": "IMAGE","media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840","position": "BOTTOM_LEFT"},{"type": "FRAME","media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161","position": "CENTER","opacity": "80"},{"type": "TEXT","text": "meow meow","position": "BOTTOM_RIGHT","opacity": "80","text_overlay_properties": {"shape": "CIRCLE","shape_color": "09C","text_color": "4287F5"}},{"type": "TEXT","text": "woof woof","position": "TOP_RIGHT","opacity": "80","text_overlay_properties": {"shape": "PILL","shape_color": "09C","text_color": "000"}}]}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/dynamic_templates
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ee4011200ff030f7b28c958f70001737e616473617069736300016275696c642d32313965343130312d312d3335382d310001010a",
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "a523ad2d-226a-40c1-8645-4420cac49b76",
        "updated_at": "2020-06-12T22:26:26.638Z",
        "created_at": "2020-06-12T22:26:26.638Z",
        "name": "Test Template III",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "FILL_WIDTH",
        "text_fields": ["title", "price"],
        "background_color": "FFFF00",
        "overlay_specs": [
          {
            "type": "IMAGE",
            "media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840",
            "position": "BOTTOM_LEFT"
          },
          {
            "type": "FRAME",
            "media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161",
            "position": "CENTER",
            "opacity": 80
          },
          {
            "type": "TEXT",
            "text": "meow meow",
            "position": "BOTTOM_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "CIRCLE",
              "shape_color": "09C",
              "text_color": "4287F5"
            }
          },
          {
            "type": "TEXT",
            "text": "woof woof",
            "position": "TOP_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "PILL",
              "shape_color": "09C",
              "text_color": "000"
            }
          }
        ]
      }
    }
  ]
}
```

Show more▼

This request creates a Dynamic Template.

### HTTP Request[​**](#http-request-22 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/dynamic_templates`

### URL Parameters[​**](#url-parameters "Copy to clipboard")

| Parameter       | Description                                                         |
| --------------- | ------------------------------------------------------------------- |
| ad\_account\_id | The ID of the Ad Account where the Dynamic Template will be created |

## Update Dynamic Template[​**](#update-dynamic-template "Copy to clipboard")

```
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"dynamic_templates": [{"id": "c2987693-f5c3-43b1-90bd-31445493cef1","name": "Grey Seal Template","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","layout": "FILL_WIDTH","text_fields": ["title","price"],"background_color": "FFFFFF","preferred_image_tags": ["tag1","tag2"],"overlay_specs": [{"type": "IMAGE","media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840","position": "TOP_LEFT"},{"type": "FRAME","media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161","position": "CENTER","opacity": 75},{"type": "TEXT","text": "Diving Equipment","position": "BOTTOM_RIGHT","opacity": 80,"text_overlay_properties": {"shape": "CIRCLE","shape_color": "09C","text_color": "4287F5"}},{"type": "TEXT","text": "Sliding Attire","position": "BOTTOM_LEFT","opacity": 80,"text_overlay_properties": {"shape": "PILL","shape_color": "09C","text_color": "6342F5"}}]}]}'
  https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/dynamic_templates
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ee7660600ff0b01c7922c0efc0001737e616473617069736300016275696c642d32313965343130312d312d3335382d310001011e",
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "c2987693-f5c3-43b1-90bd-31445493cef1",
        "updated_at": "2020-06-15T12:13:59.179Z",
        "created_at": "2020-06-10T15:19:27.803Z",
        "name": "Grea Seal Template",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "FIT",
        "text_fields": ["title", "price"],
        "background_color": "FFFFFF",
        "preferred_image_tags": ["tag1", "tag2"],
        "overlay_specs": [
          {
            "type": "IMAGE",
            "media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840",
            "position": "TOP_LEFT"
          },
          {
            "type": "FRAME",
            "media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161",
            "position": "CENTER",
            "opacity": 75
          },
          {
            "type": "TEXT",
            "text": "Diving Equipment",
            "position": "BOTTOM_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "CIRCLE",
              "shape_color": "09C",
              "text_color": "4287F5"
            }
          },
          {
            "type": "TEXT",
            "text": "Sliding Attire",
            "position": "BOTTOM_LEFT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "PILL",
              "shape_color": "09C",
              "text_color": "6342F5"
            }
          }
        ]
      }
    }
  ]
}
```

Show more▼

This request updates a Dynamic Template.

### HTTP Request[​**](#http-request-23 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/dynamic_templates`

### URL Parameters[​**](#url-parameters-1 "Copy to clipboard")

| Parameter       | Description              |
| --------------- | ------------------------ |
| ad\_account\_id | The ID of the Ad Account |

## Get Dynamic Template by ID[​**](#get-dynamic-template-by-id "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/dynamic_templates/baf5c1d9-7a86-4453-aba1-b27a9ce8348b" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ee3ec5000ff0553580d379f2c0001737e616473617069736300016275696c642d32313965343130312d312d3335382d3100010133",
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "baf5c1d9-7a86-4453-aba1-b27a9ce8348b",
        "updated_at": "2020-06-11T18:07:20.968Z",
        "created_at": "2020-06-11T18:07:20.968Z",
        "name": "Test Template II",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "FILL_WIDTH",
        "text_fields": ["title", "price"],
        "background_color": "FFFFFF",
        "preferred_image_tags": ["tag1", "tag2"],
        "overlay_specs": [
          {
            "type": "IMAGE",
            "media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840",
            "position": "TOP_LEFT"
          },
          {
            "type": "FRAME",
            "media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161",
            "position": "CENTER",
            "opacity": 75
          },
          {
            "type": "TEXT",
            "text": "meow meow",
            "position": "BOTTOM_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "CIRCLE",
              "shape_color": "09C",
              "text_color": "4287F5"
            }
          },
          {
            "type": "TEXT",
            "text": "woof woof",
            "position": "BOTTOM_LEFT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "PILL",
              "shape_color": "09C",
              "text_color": "6342F5"
            }
          }
        ]
      }
    }
  ]
}
```

Show more▼

This request gets a Template by it's template id.

### HTTP Request[​**](#http-request-24 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/dynamic_templates/{dynamic_template_id}`

### URL Parameters[​**](#url-parameters-2 "Copy to clipboard")

| Parameter             | Description                                |
| --------------------- | ------------------------------------------ |
| dynamic\_template\_id | The ID of the Dynamic Template to retrieve |

## Get Dynamic Templates by Ad Account ID[​**](#get-dynamic-templates-by-ad-account-id "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/dynamic_templates" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ee4060700ff0d381e5ae4f67a0001737e616473617069736300016275696c642d32313965343130312d312d3335382d3100010107",
  "paging": {},
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "a523ad2d-226a-40c1-8645-4420cac49b76",
        "updated_at": "2020-06-12T22:26:26.638Z",
        "created_at": "2020-06-12T22:26:26.638Z",
        "name": "Fox Template",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "FILL_WIDTH",
        "text_fields": ["title", "price"],
        "background_color": "FFFF00",
        "overlay_specs": [
          {
            "type": "IMAGE",
            "media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840",
            "position": "BOTTOM_LEFT"
          },
          {
            "type": "FRAME",
            "media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161",
            "position": "CENTER",
            "opacity": 80
          },
          {
            "type": "TEXT",
            "text": "meow meow",
            "position": "BOTTOM_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "CIRCLE",
              "shape_color": "09C",
              "text_color": "4287F5"
            }
          },
          {
            "type": "TEXT",
            "text": "woof woof",
            "position": "TOP_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "PILL",
              "shape_color": "09C",
              "text_color": "000"
            }
          }
        ]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "baf5c1d9-7a86-4453-aba1-b27a9ce8348b",
        "updated_at": "2020-06-11T18:07:20.968Z",
        "created_at": "2020-06-11T18:07:20.968Z",
        "name": "Honey Bear Template",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "FILL_WIDTH",
        "text_fields": ["title", "price"],
        "background_color": "FFFFFF",
        "preferred_image_tags": ["tag1", "tag2"],
        "overlay_specs": [
          {
            "type": "IMAGE",
            "media_id": "e292db69-139f-41fb-b79b-4cb7ab2e9840",
            "position": "TOP_LEFT"
          },
          {
            "type": "FRAME",
            "media_id": "e8aa0151-9a6f-48a0-bcaa-82fc4f714161",
            "position": "CENTER",
            "opacity": 75
          },
          {
            "type": "TEXT",
            "text": "meow meow",
            "position": "BOTTOM_RIGHT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "CIRCLE",
              "shape_color": "09C",
              "text_color": "4287F5"
            }
          },
          {
            "type": "TEXT",
            "text": "woof woof",
            "position": "BOTTOM_LEFT",
            "opacity": 80,
            "text_overlay_properties": {
              "shape": "PILL",
              "shape_color": "09C",
              "text_color": "6342F5"
            }
          }
        ]
      }
    }
  ]
}
```

Show more▼

This request gets all Dynamic Templates under an Ad Account.

### HTTP Request[​**](#http-request-25 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/dynamic_templates`

### URL Parameters[​**](#url-parameters-3 "Copy to clipboard")

| Parameter       | Description              |
| --------------- | ------------------------ |
| ad\_account\_id | The ID of the Ad Account |

## Reporting[​**](#reporting "Copy to clipboard")

All standard reporting metrics and granularities are supported for DPA. Please refer to the [DPA reporting section](/marketing-api/Ads-API/measurement.md#reporting-for-dynamic-product-ads-dpa) for more details
