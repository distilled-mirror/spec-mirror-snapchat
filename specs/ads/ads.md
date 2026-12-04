# Ads

Ad is a light weight entity that contains all the information needed to display the ad. It also contains a third party measurement URL if needed.

### Attributes[​**](#attributes "Copy to clipboard")

| Attribute                                      | Description                                                                                                       | Required  | Possible Values                                                                                                                                                                                                      |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_squad\_id                                  | Ad Squad ID                                                                                                       | R         |                                                                                                                                                                                                                      |
| creative\_id                                   | Creative ID                                                                                                       | R         |                                                                                                                                                                                                                      |
| name                                           | Ad name                                                                                                           | R         | max length: 375 characters                                                                                                                                                                                           |
| paying\_advertiser\_name                       | Name of the paying advertiser/political entity                                                                    | O         | This value is inherited from the Ad Account entity and is immutable                                                                                                                                                  |
| review\_status                                 | Ad Review Status                                                                                                  | READ ONLY | PENDING, APPROVED, REJECTED                                                                                                                                                                                          |
| review\_status\_reasons                        | List of Ad Review Rejection Reasons                                                                               | READ ONLY | if rejected, list of reasons                                                                                                                                                                                         |
| status                                         | Ad status                                                                                                         | R         | ACTIVE, PAUSED                                                                                                                                                                                                       |
| type                                           | Ad type                                                                                                           | R         | SNAP\_AD, APP\_INSTALL, REMOTE\_WEBPAGE, DEEP\_LINK, STORY, AD\_TO\_LENS, AD\_TO\_CALL, AD\_TO\_MESSAGE, FILTER, LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, COLLECTION, LEAD\_GENERATION, REMINDER |
| third\_party\_on\_swipe\_tracking\_urls        | Third-party swipe-up tags                                                                                         | O         | Array of strings, see [approved Third Party Tracking URL domains](/marketing-api/Ads-API/ads.md#approved-third-party-tracking-url-domains)                                                                           |
| third\_party\_paid\_impression\_tracking\_urls | Third-party impression tags                                                                                       | O         | Array of strings, see [approved Third Party Tracking URL domains](/marketing-api/Ads-API/ads.md#approved-third-party-tracking-url-domains)                                                                           |
| delivery\_status                               | Delivery status                                                                                                   | Read-only | See [Delivery status](/marketing-api/Ads-API/delivery-status.md)                                                                                                                                                     |
| deleted                                        | Indicates whether the entity has been deleted or not, only shown when using the parameter `read_deleted_entities` | Read-only | true                                                                                                                                                                                                                 |

### Ad Type <-> Creative Type Mapping[​**](#ad-type---creative-type-mapping "Copy to clipboard")

| Ad Type               | Allowed Creative Type        |
| --------------------- | ---------------------------- |
| APP\_INSTALL          | APP\_INSTALL                 |
| SNAP\_AD              | SNAP\_AD (aka top snap only) |
| REMOTE\_WEBPAGE       | WEB\_VIEW                    |
| DEEP\_LINK            | DEEP\_LINK                   |
| STORY                 | COMPOSITE                    |
| AD\_TO\_LENS          | AD\_TO\_LENS                 |
| AD\_TO\_CALL          | AD\_TO\_CALL                 |
| AD\_TO\_MESSAGE       | AD\_TO\_MESSAGE              |
| LENS                  | LENS                         |
| LENS\_REMOTE\_WEBPAGE | LENS\_WEB\_VIEW              |
| LENS\_APP\_INSTALL    | LENS\_APP\_INSTALL           |
| LENS\_DEEP\_LINK      | LENS\_DEEP\_LINK             |
| COLLECTION            | COLLECTION                   |
| LEAD\_GENERATION      | LEAD\_GENERATION             |
| REMINDER              | REMINDER                     |

## Create an Ad[​**](#create-an-ad "Copy to clipboard")

This endpoint creates an Ad within an Ad Squad.

### HTTP Request[​**](#http-request "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}/ads`

### Parameters[​**](#parameters "Copy to clipboard")

| Parameter     | Default | Description |
| ------------- | ------- | ----------- |
| ad\_squad\_id |         | Ad Squad ID |

There are rate limits on creating ads with the same creative consecutively within a second. If the response is 429 and you are using same creative id to create ads, please consider using bulk requests.

### Example - Create an Ad[​**](#example---create-an-ad "Copy to clipboard")

```
curl -X POST \
  -d '{"ads":[{"ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe", "creative_id":"c1e6e929-acec-466f-b023-852b8cacc18f", "name": "Ad One", "type": "SNAP_AD", "status": "PAUSED"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adsquads/23995202-bfbc-45a0-9702-dd6841af52fe/ads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b018c500ff0d22d3cefd730d0001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010107",
  "ads": [
    {
      "sub_request_status": "success",
      "ad": {
        "id": "e8d6217f-32ab-400f-9e54-39a86a7963e4",
        "updated_at": "2016-08-14T07:07:50.241Z",
        "created_at": "2016-08-14T07:07:50.241Z",
        "name": "Ad One",
        "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "creative_id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "status": "PAUSED",
        "type": "SNAP_AD"
      }
    }
  ]
}
```

## Update an Ad (PUT)[​**](#update-an-ad-put "Copy to clipboard")

This endpoint updates an Ad, see this section for a list of [attributes that can be added/edited/removed](/marketing-api/Ads-API/ads.md#ad---editable-attributes).

IMPORTANT! The API expects the entire object when updating any fields. Omitting attributes that have default values will reset those attributes to the default.

### Attributes that can be updated[​**](#attributes-that-can-be-updated "Copy to clipboard")

| Attribute                                      | Description                 | Required | Possible Values |
| ---------------------------------------------- | --------------------------- | -------- | --------------- |
| name                                           | Ad name                     | R        |                 |
| status                                         | Ad status                   | R        | ACTIVE, PAUSED  |
| third\_party\_on\_swipe\_tracking\_urls        | Third-party swipe-up tags   | O        |                 |
| third\_party\_paid\_impression\_tracking\_urls | Third-party impression tags | O        |                 |

### HTTP Request[​**](#http-request-1 "Copy to clipboard")

`PUT https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}/ads`

### Parameters[​**](#parameters-1 "Copy to clipboard")

| Parameter     | Default | Description |
| ------------- | ------- | ----------- |
| ad\_squad\_id |         | Ad Squad ID |

### Example - Update an Ad[​**](#example---update-an-ad "Copy to clipboard")

```
curl -X PUT \
  -d '{"ads":[{"id": "e8d6217f-32ab-400f-9e54-39a86a7963e4", "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe", "creative_id":"c1e6e929-acec-466f-b023-852b8cacc18f", "name": "Ad One", "type": "SNAP_AD", "status": "ACTIVE"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adsquads/23995202-bfbc-45a0-9702-dd6841af52fe/ads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b01a6300ff0c09d23a7706470001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010108",
  "ads": [
    {
      "sub_request_status": "success",
      "ad": {
        "id": "e8d6217f-32ab-400f-9e54-39a86a7963e4",
        "updated_at": "2016-08-14T07:14:45.174Z",
        "created_at": "2016-08-14T07:07:50.241Z",
        "name": "Ad One",
        "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "creative_id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "status": "ACTIVE",
        "type": "SNAP_AD"
      }
    }
  ]
}
```

## Patch an Ad (PATCH)[​**](#patch-an-ad-patch "Copy to clipboard")

This endpoint partially updates a specified ad. Only the fields targeted by patch operations are modified; all other fields remain unchanged. See [Patch a Single Entity](/marketing-api/Ads-API/api-patterns.md#patch-a-single-entity) for supported operations and restrictions.

See this section for a list of [attributes that can be added/edited/removed](/marketing-api/Ads-API/ads.md#ad---editable-attributes).

### HTTP Request[​**](#http-request-2 "Copy to clipboard")

`PATCH https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}/ads/{ad_id}`

### Parameters[​**](#parameters-2 "Copy to clipboard")

| Parameter     | Default | Description |
| ------------- | ------- | ----------- |
| ad\_squad\_id |         | Ad Squad ID |
| ad\_id        |         | Ad ID       |

### Example 1 - Updating the status of an Ad[​**](#example-1---updating-the-status-of-an-ad "Copy to clipboard")

```
curl -X PATCH \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json-patch+json" \
  -d '[{"op": "replace", "path": "/status", "value": "PAUSED"}]' \
  https://adsapi.snapchat.com/v1/adsquads/23995202-bfbc-45a0-9702-dd6841af52fe/ads/e8d6217f-32ab-400f-9e54-39a86a7963e4
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b01a6300ff0c09d23a7706470001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010108",
  "ads": [
    {
      "sub_request_status": "success",
      "ad": {
        "id": "e8d6217f-32ab-400f-9e54-39a86a7963e4",
        "updated_at": "2016-08-14T07:14:45.174Z",
        "created_at": "2016-08-14T07:07:50.241Z",
        "name": "Kitty Ad one",
        "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "creative_id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "status": "PAUSED",
        "type": "SNAP_AD"
      }
    }
  ]
}
```

### Example 2 - Adding an Impression tracking url to an Ad[​**](#example-2---adding-an-impression-tracking-url-to-an-ad "Copy to clipboard")

```
curl -X PATCH \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json-patch+json" \
  -d '[{"op": "add","path":"/third_party_paid_impression_tracking_urls","value":["https://ad.doubleclick.net/ddm/ad/N1111.2222222SNAPCHAT.COM/B11111111.222222222;sz=1x1;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=;gdpr=${GDPR};gdpr_consent=${GDPR_CONSENT_755};dc_tdv=1"]}]' \
  https://adsapi.snapchat.com/v1/adsquads/23995202-bfbc-45a0-9702-dd6841af52fe/ads/88d6217f-32ab-400f-9e54-39a86a7963e1
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "c68225f6-c3de-4975-8ded-dcbdeceb4491",
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "88d6217f-32ab-400f-9e54-39a86a7963e1",
        "updated_at": "2026-05-15T15:12:13.335Z",
        "created_at": "2026-03-18T18:10:30.713Z",
        "name": "Tuxedo Cat 2",
        "ad_squad_id": "17ad40cc-9270-4e28-8078-9b30d74b908b",
        "creative_id": "0ffb88c8-a70b-447a-b2ac-60b891f1ff9b",
        "third_party_paid_impression_tracking_urls": [
          {
            "trackingUrlMetadata": null,
            "expandedTrackingUrl": "https://ad.doubleclick.net/ddm/ad/N1111.2222222SNAPCHAT.COM/B11111111.222222222;sz=1x1;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=;gdpr=${GDPR};gdpr_consent=${GDPR_CONSENT_755};dc_tdv=1",
            "tracking_url": "https://ad.doubleclick.net/ddm/ad/N1111.2222222SNAPCHAT.COM/B11111111.222222222;sz=1x1;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=;gdpr=${GDPR};gdpr_consent=${GDPR_CONSENT_755};dc_tdv=1"
          }
        ],
        "status": "ACTIVE",
        "type": "COLLECTION",
        "render_type": "STATIC",
        "review_status": "APPROVED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"]
      }
    }
  ]
}
```

## Ad - Editable attributes[​**](#ad---editable-attributes "Copy to clipboard")

These attributes can be updated/added via the PATCH request. Attributes that are required (R) cannot be removed from the Ad, attributes that are optional (O) can be removed from an ad in most cases.

| Attribute                                      | Description                                             | Required | Possible Values                              |
| ---------------------------------------------- | ------------------------------------------------------- | -------- | -------------------------------------------- |
| name                                           | Ad name                                                 | R        | String, max 375 chars                        |
| status                                         | Ad status                                               | R        | ACTIVE, PAUSED                               |
| start\_time                                    | Start time                                              | R        | ISO 8601 datetime                            |
| end\_time                                      | End time                                                | O        | ISO 8601 datetime; must be after start\_time |
| third\_party\_paid\_impression\_tracking\_urls | Third-party impression tags, executed on ad impression  | O        | List of approved values                      |
| third\_party\_on\_swipe\_tracking\_urls        | Third-party swipe tags, executed on swipe of attachment | O        | List of approved values                      |

## Get all Ads under an Ad Squad[​**](#get-all-ads-under-an-ad-squad "Copy to clipboard")

This endpoint retrieves all ads within a specified ad squad.

### HTTP Request[​**](#http-request-3 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}/ads`

### Parameters[​**](#parameters-3 "Copy to clipboard")

| Parameter     | Default                            | Description                                                                                                                             |
| ------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_squad\_id |                                    | Ad Squad ID                                                                                                                             |
| limit         | 50-1000                            | Parameter for pagination, sets the number of Ads returned per page                                                                      |
| sort          | updated\_at-desc, created\_at-desc | optional parameter, sorts the resulting Ads in descending order, either by when the Ads were last updated or by when they were created. |

### Example - Get all Ads under an Ad Squad[​**](#example---get-all-ads-under-an-ad-squad "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/adsquads/ae838988-238b-4e47-ba5d-b6ceb523ce43/ads?sort=updated_at-desc&limit=10" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "a6f034eb-137d-45c4-afc7-d1e505acdc63",
  "paging": {},
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "719ca339-79d4-49b5-86fa-165decfa1d08",
        "updated_at": "2025-10-06T23:23:07.358Z",
        "created_at": "2025-10-06T10:26:25.771Z",
        "name": "Domino Preview test",
        "ad_squad_id": "ae838988-238b-4e47-ba5d-b6ceb523ce43",
        "creative_id": "df69d82c-6006-4fa2-af9a-396ce27ada0e",
        "status": "ACTIVE",
        "type": "REMOTE_WEBPAGE",
        "render_type": "DYNAMIC",
        "review_status": "APPROVED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "2a6a6f97-7d92-406e-ba11-cd246c5e254b",
        "updated_at": "2025-10-06T11:48:55.103Z",
        "created_at": "2025-10-06T11:26:27.554Z",
        "name": "Partly Dynamic Collection Ad",
        "ad_squad_id": "ae838988-238b-4e47-ba5d-b6ceb523ce43",
        "creative_id": "f0ed1565-062a-4643-89b2-2cc3441b7fbd",
        "status": "ACTIVE",
        "type": "COLLECTION",
        "render_type": "DYNAMIC",
        "review_status": "APPROVED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "2c5494cb-c87b-43f2-a416-893d493a58b1",
        "updated_at": "2025-10-06T10:34:10.909Z",
        "created_at": "2025-10-06T10:25:52.455Z",
        "name": "Domino Preview test",
        "ad_squad_id": "ae838988-238b-4e47-ba5d-b6ceb523ce43",
        "creative_id": "80311974-14d3-4306-aa84-3233dcc9c588",
        "status": "ACTIVE",
        "type": "COLLECTION",
        "render_type": "DYNAMIC",
        "review_status": "REJECTED",
        "review_status_reasons": [
          "Your Brand Name does not reflect the Paying Advertiser. Paying Advertiser examples include your Organization Name, Product Name, Parent Company, Artist Name or Co-Branded Partnerships. Please update your Brand Name to be reflective of the content you are advertising, resubmit for review, and our team will take another look."
        ],
        "delivery_status": [
          "INVALID_NOT_APPROVED_REVIEW_STATUS",
          "INVALID_EFFECTIVE_INVALID"
        ]
      }
    }
  ]
}
```

Show more▼

## Get all Ads under a Campaign[​**](#get-all-ads-under-a-campaign "Copy to clipboard")

This endpoint retrieves all Ads under a specified Campaign.

### HTTP Request[​**](#http-request-4 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/ads`

### Parameters[​**](#parameters-4 "Copy to clipboard")

| Parameter    | Default                            | Description                                                                                                                             |
| ------------ | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| campaign\_id |                                    | Campaign ID                                                                                                                             |
| limit        | 50-1000                            | Parameter for pagination, sets the number of Ads returned per page                                                                      |
| sort         | updated\_at-desc, created\_at-desc | optional parameter, sorts the resulting Ads in descending order, either by when the Ads were last updated or by when they were created. |

### Example - Get all Ads under a Campaign[​**](#example---get-all-ads-under-a-campaign "Copy to clipboard")

This request gets 20 Ad Squads per result page sorted in descending order of the creation date.

```
curl "https://adsapi.snapchat.com/v1/campaigns/77b217e4-7a2c-455b-9fd6-02a55c924177/ads?sort=created_at-desc&limit=20" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "b63bc373-c9d3-4025-a754-4924c5b7eac7",
  "paging": {},
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "bdde66d3-fe79-4862-a5db-1f052bef98d4",
        "updated_at": "2025-05-21T16:15:17.118Z",
        "created_at": "2025-05-21T16:13:32.338Z",
        "name": "Tuxedo Cat - Story Ad without PREVIEW creative",
        "ad_squad_id": "c4cb4ba0-a352-4257-b5ff-c26456d834ef",
        "creative_id": "3a8e2b42-ae77-4c64-99bc-85c747120b3b",
        "status": "ACTIVE",
        "type": "STORY",
        "render_type": "STATIC",
        "review_status": "APPROVED",
        "delivery_status": [
          "INVALID_NOT_APPROVED_REVIEW_STATUS",
          "INVALID_EFFECTIVE_INVALID"
        ]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "ee8ebf82-06b8-4944-bd6d-a187afd39754",
        "updated_at": "2025-05-21T10:57:50.683Z",
        "created_at": "2025-05-21T10:04:54.621Z",
        "name": "Badgers - Story Ad with chat_properties",
        "ad_squad_id": "c4cb4ba0-a352-4257-b5ff-c26456d834ef",
        "creative_id": "e99442b4-9626-4069-9d39-e483fc11a221",
        "status": "ACTIVE",
        "type": "STORY",
        "render_type": "STATIC",
        "review_status": "REJECTED",
        "review_status_reasons": [
          "Your ad is in violation of Snap policy. Please see our Advertising Policies, Community Guidelines, Snap Ad Specifications and Creative Guidelines for more information."
        ],
        "delivery_status": [
          "INVALID_NOT_APPROVED_REVIEW_STATUS",
          "INVALID_EFFECTIVE_INVALID"
        ]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "0b653b96-a43b-40b4-b55e-21ac4d277c9e",
        "updated_at": "2025-01-31T13:58:03.030Z",
        "created_at": "2025-01-31T13:25:53.608Z",
        "name": "Boxer - Sponsored Snap - No Response",
        "ad_squad_id": "17993c19-2745-42da-b830-37a68314a71e",
        "creative_id": "fbcfe23b-99ba-4281-a139-49308538481c",
        "status": "ACTIVE",
        "type": "REMOTE_WEBPAGE",
        "render_type": "STATIC",
        "review_status": "APPROVED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"]
      }
    }
  ]
}
```

Show more▼

## Get all Ads under an Ad Account[​**](#get-all-ads-under-an-ad-account "Copy to clipboard")

This endpoint retrieves all Ads under a specified Ad account.

### HTTP Request[​**](#http-request-5 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/ads`

### Parameters[​**](#parameters-5 "Copy to clipboard")

| Parameter               | Default                            | Description                                                                                                                                                                                                                         |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id         |                                    | Ad Account ID                                                                                                                                                                                                                       |
| read\_deleted\_entities | true                               | optional parameter, this param will return the `deleted` attribute on deleted Ad entities                                                                                                                                           |
| limit                   | 50-1000                            | Parameter for pagination, sets the number of Ads returned per page                                                                                                                                                                  |
| sort                    | updated\_at-desc, created\_at-desc | optional parameter, sorts the resulting Ads in descending order, either by when they were last updated or by when they were created, this parameter can be combined with limit, but cannot be combined with read\_deleted\_entities |

### Example - Get all Ads under an Ad Account[​**](#example---get-all-ads-under-an-ad-account "Copy to clipboard")

This request returns 10 results per page sorted by when the Ads were last updated in descending order.

```
curl "https://adsapi.snapchat.com/v1/adaccounts/82825ba6-7559-4000-9663-bace8adff5f2/ads?sort=updated_at-desc&limit=10" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
    "request_status": "SUCCESS",
    "request_id": "b7677337-da1a-43ef-b3b7-309b0d08443d",
    "paging": {
        "next_link": "https://adsapi.snapchat.com/v1/adaccounts/82825ba6-7559-4000-9663-bace8adff5f2/ads?cursor=QWRzLzAyY2YzYWQ4LTY0MTQtNGQ4Mi1hMDBiLTNkZmI0MTllNjAxYg&limit=10&sort=updated_at-desc"
    },
    "ads": [
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "719ca339-79d4-49b5-86fa-165decfa1d08",
                "updated_at": "2025-10-06T23:23:07.358Z",
                "created_at": "2025-10-06T10:26:25.771Z",
                "name": "Collection Ad - Webview",
                "ad_squad_id": "ae838988-238b-4e47-ba5d-b6ceb523ce43",
                "creative_id": "df69d82c-6006-4fa2-af9a-396ce27ada0e",
                "status": "ACTIVE",
                "type": "REMOTE_WEBPAGE",
                "render_type": "DYNAMIC",
                "review_status": "APPROVED",
                "delivery_status": [
                    "INVALID_EFFECTIVE_INVALID"
                ]
            }
        },
        ...
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "2a6a6f97-7d92-406e-ba11-cd246c5e254b",
                "updated_at": "2025-10-06T11:48:55.103Z",
                "created_at": "2025-10-06T11:26:27.554Z",
                "name": "Partly Dynamic Collection Ad",
                "ad_squad_id": "ae838988-238b-4e47-ba5d-b6ceb523ce43",
                "creative_id": "f0ed1565-062a-4643-89b2-2cc3441b7fbd",
                "status": "ACTIVE",
                "type": "COLLECTION",
                "render_type": "DYNAMIC",
                "review_status": "APPROVED",
                "delivery_status": [
                    "INVALID_EFFECTIVE_INVALID"
                ]
            }
        }
    ]
}
```

Show more▼

## Get a specific Ad[​**](#get-a-specific-ad "Copy to clipboard")

This endpoint retrieves a specific ad.

### HTTP Request[​**](#http-request-6 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/ads/{ad_id}`

### URL Parameters[​**](#url-parameters "Copy to clipboard")

| Parameter               | Default | Description                                                                               |
| ----------------------- | ------- | ----------------------------------------------------------------------------------------- |
| ad\_id                  |         | Ad ID                                                                                     |
| read\_deleted\_entities | true    | optional parameter, this param will return the `deleted` attribute on deleted Ad entities |

### Example - Get a specific Ad[​**](#example---get-a-specific-ad "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/ads/e8d6217f-32ab-400f-9e54-39a86a7963e4"
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b01adc00ff0a5290ad9d42c00001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010103",
  "ads": [
    {
      "sub_request_status": "success",
      "ad": {
        "id": "e8d6217f-32ab-400f-9e54-39a86a7963e4",
        "updated_at": "2016-08-14T07:14:45.174Z",
        "created_at": "2016-08-14T07:07:50.241Z",
        "name": "Ad One",
        "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "creative_id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "status": "ACTIVE",
        "type": "SNAP_AD"
      }
    }
  ]
}
```

## Fetch Multiple Ads (POST)[​**](#fetch-multiple-ads-post "Copy to clipboard")

This endpoint allows you to request up to 2,000 specific Ads from the same Ad Account by using the POST request body.

### HTTP Request[​**](#http-request-7 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/{ad_account_id}/get_ads_by_ids`

### Body Parameters[​**](#body-parameters "Copy to clipboard")

| Parameter   | Description                                       |
| ----------- | ------------------------------------------------- |
| entity\_ids | Array of up to 2000 entries of `{"id":"{ad_id}"}` |

### Example - Fetch Multiple Ads (POST)[​**](#example---fetch-multiple-ads-post "Copy to clipboard")

```
curl -X POST \
  -d '{"entity_ids":[{"id":"ffa35afc-92c3-4ac4-9232-5c5dd3f2a3fa"},{"id":"4bbebef6-38fd-45d8-83f6-e736032d470b"},{"id":"b0c23943-f5b6-4fc4-8902-daa00692a0b9"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/497979f0-ed17-4971-8288-054883f1cbca/get_ads_by_ids
```

> The above command fetches three Ads and returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "c2ac4663-543a-4200-9855-a296f5cd5c07",
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "ffa35afc-92c3-4ac4-9232-5c5dd3f2a3fa",
        "updated_at": "2020-12-08T04:24:58.142Z",
        "created_at": "2020-12-08T00:44:38.482Z",
        "name": "Collection App Install",
        "ad_squad_id": "430f2506-205b-4d98-a8af-907ec215e39a",
        "creative_id": "2ad2a298-ada6-4dfc-a636-1874461b4188",
        "status": "PAUSED",
        "type": "COLLECTION",
        "render_type": "STATIC",
        "review_status": "APPROVED",
        "delivery_status": [
          "INVALID_NOT_EFFECTIVE_ACTIVE",
          "INVALID_NOT_ACTIVE",
          "INVALID_EFFECTIVE_INVALID"
        ]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "4bbebef6-38fd-45d8-83f6-e736032d470b",
        "updated_at": "2024-10-15T16:55:45.737Z",
        "created_at": "2024-10-10T18:09:33.517Z",
        "name": "test 1",
        "ad_squad_id": "078923ff-7d27-4050-94a8-2ed4f10f0e45",
        "creative_id": "641e490d-a54d-4314-a0cb-9c782c01000c",
        "status": "ACTIVE",
        "type": "LEAD_GENERATION",
        "render_type": "STATIC",
        "review_status": "APPROVED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "b0c23943-f5b6-4fc4-8902-daa00692a0b9",
        "updated_at": "2025-06-11T19:14:14.939Z",
        "created_at": "2025-06-11T19:13:45.052Z",
        "name": "test",
        "ad_squad_id": "aa6c517e-a298-4430-86e9-856e7fe90b6a",
        "creative_id": "3ece291a-e98d-49fc-a118-74ba1c243e99",
        "status": "ACTIVE",
        "type": "REMOTE_WEBPAGE",
        "render_type": "STATIC",
        "review_status": "APPROVED",
        "delivery_status": ["INVALID_EFFECTIVE_INVALID"]
      }
    }
  ]
}
```

Show more▼

## Delete an Ad[​**](#delete-an-ad "Copy to clipboard")

This endpoint deletes a specific ad.

### HTTP Request[​**](#http-request-8 "Copy to clipboard")

`DELETE https://adsapi.snapchat.com/v1/ads/{ad_id}`

### URL Parameters[​**](#url-parameters-1 "Copy to clipboard")

| Parameter | Description                |
| --------- | -------------------------- |
| ID        | The ID of the ad to delete |

### Example - Delete an Ad[​**](#example---delete-an-ad "Copy to clipboard")

```
curl -X DELETE "https://adsapi.snapchat.com/v1/ads/2ded6d53-0805-4ff8-b984-54a7eb5c8918" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b01b6200ff05d100ff30ca9b1d0001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010101",
  "ads": []
}
```

## Third-Party Tracking Tags[​**](#third-party-tracking-tags "Copy to clipboard")

**On the 1st of January 2020 we will be sunsetting the fields** `on_swipe_tracking_urls` **and** `third_party_tracking_urls`.

From the 1st of January 2020 it won't be possible to update an Ad entity without removing the third-party tracking from the deprecated fields. This tracking can instead be implemented within the two fields `third_party_on_swipe_tracking_urls` and `third_party_paid_impression_tracking_urls`.

If you are trafficking third-party tags to the fields `on_swipe_tracking_urls` and/or `third_party_tracking_urls` you should amend your app as soon as possible and make use of the corresponding fields `third_party_on_swipe_tracking_urls` and `third_party_paid_impression_tracking_urls`.

Additionally MOAT tracking at Ad level will also be sunset on the 1st of January 2020, for any Ads where you wish to implement MOAT tracking you should instead activate the MOAT tracking at AdSquad level, using the new `measurement_provider_names` attribute. Activation at AdSquad level will apply MOAT tracking to all Ad entities within the AdSquad.

Snap currently allows third-party tags from DCM, MDAR and Integral Ad Science (IAS). MOAT tracking should be implemented at [AdSquad level tracking activation](#third-party-tracking-tags) via the `measurement_provider_names` attribute.

Innovid tags are no longer supported

```
curl -X PUT \
  -d '{"ads":[{"id": "ebb64f61-0e12-4f3c-a55c-71a9a6d1ea63", "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe", "creative_id":"c1e6e929-acec-466f-b023-852b8cacc18f", "name": "Ad One", "type": "SNAP_AD", "status": "ACTIVE", "third_party_paid_impression_tracking_urls": ["https://ad.doubleclick.net/ddm/trackimp/N0000.1111111SNAPCHAT.COM/B22222222.222222222;dc_trk_aid=111111111;dc_trk_cid=111111111;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=?"],"third_party_on_swipe_tracking_urls": ["https://ad.doubleclick.net/ddm/trackimp/N0000.1111111SNAPCHAT.COM/B22222222.333333333;dc_trk_aid=111111111;dc_trk_cid=111111111;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=?"]}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adsquads/23995202-bfbc-45a0-9702-dd6841af52fe/ads
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "58bb7c5000ff06616e9fa0e86e0001737e616473617069736300016275696c642d33333562626234342d312d35302d330001013d",
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "ebb64f61-0e12-4f3c-a55c-71a9a6d1ea63",
        "updated_at": "2017-03-18T00:16:17.690Z",
        "created_at": "2017-03-18T00:16:17.690Z",
        "name": "Ad One",
        "ad_squad_id": "23995202-bfbc-45a0-9702-dd6841af52fe",
        "creative_id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "third_party_paid_impression_tracking_urls": [
          {
            "trackingUrlMetadata": null,
            "expandedTrackingUrl": "https://ad.doubleclick.net/ddm/trackimp/N0000.1111111SNAPCHAT.COM/B22222222.222222222;dc_trk_aid=111111111;dc_trk_cid=111111111;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=?",
            "tracking_url": "https://ad.doubleclick.net/ddm/trackimp/N0000.1111111SNAPCHAT.COM/B22222222.222222222;dc_trk_aid=111111111;dc_trk_cid=111111111;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=?"
          }
        ],
        "third_party_on_swipe_tracking_urls": [
          {
            "trackingUrlMetadata": null,
            "expandedTrackingUrl": "https://ad.doubleclick.net/ddm/trackimp/N0000.1111111SNAPCHAT.COM/B22222222.33333333;dc_trk_aid=111111111;dc_trk_cid=111111111;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=?",
            "tracking_url": "https://ad.doubleclick.net/ddm/trackimp/N0000.1111111SNAPCHAT.COM/B22222222.33333333;dc_trk_aid=111111111;dc_trk_cid=111111111;ord=~.~TIMESTAMP~.~;dc_lat=;dc_rdid=;tag_for_child_directed_treatment=;tfua=?"
          }
        ],
        "status": "PAUSED",
        "type": "SNAP_AD",
        "review_status": "APPROVED"
      }
    }
  ]
}
```

Show more▼

### Additional Ad Attributes[​**](#additional-ad-attributes "Copy to clipboard")

| Attribute                                      | Description                                                           | Required |
| ---------------------------------------------- | --------------------------------------------------------------------- | -------- |
| third\_party\_on\_swipe\_tracking\_urls        | Third-party swipe tags, executed on swipe of attachment               | O        |
| third\_party\_paid\_impression\_tracking\_urls | Third-party impression tags, executed on ad impression                | O        |
| ~~on\_swipe\_tracking\_urls~~                  | DEPRECATED, Use attribute `third_party_on_swipe_tracking_urls`        | -        |
| ~~third\_party\_tracking\_urls~~               | DEPRECATED, Use attribute `third_party_paid_impression_tracking_urls` | -        |

### Approved Third Party Tracking URL domains[​**](#approved-third-party-tracking-url-domains "Copy to clipboard")

| URL                             | Description                                                                                                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| secure-gl.imrworldwide.com      |                                                                                                                                                                                 |
| secure-cert.imrworldwide.com    |                                                                                                                                                                                 |
| pixel.adsafeprotected.com       |                                                                                                                                                                                 |
| ad.doubleclick.net/ddm/trackclk | Click tracker intended for `third_party_on_swipe_tracking_urls`                                                                                                                 |
| ad.doubleclick.net/ddm/trackimp | Impression tracker intended for `third_party_paid_impression_tracking_urls`                                                                                                     |
| ~~ad.doubleclick.net/ddm/ad~~   | Should not be used in the Third-party tracking attributes                                                                                                                       |
| ~~ad.doubleclick.net/ddm/clk~~  | Not allowed in the Third-party tracking attributes, but can be placed in the URL attribute of a [Webview Creative](/marketing-api/Ads-API/creatives.md#additional-attributes-1) |
| ~~sn.moatads.com~~              | DEPRECATED, Use [AdSquad level tracking activation](#third-party-tracking-tags)                                                                                                 |

### How to get tags[​**](#how-to-get-tags "Copy to clipboard")

* DCM and IAS: Refer to your DCM/IAS Account Manager to request tags or generate them using the campaign management tools.

* mDAR: Clients should request their Snapchat Account Manager to provide a tag.

### Notes[​**](#notes "Copy to clipboard")

* Ensure all tags are secure and use https
* Choose standard type 1x1 pixel and not Javascript or iframe
* Make sure cachebusting parameter is `~.~TIMESTAMP~.~` and not `[timestamp]`

### URL Macros[​**](#url-macros "Copy to clipboard")

There are several dynamic placeholder macros that can be used within the URL that are replaced on-the-fly:

| Macro                            | Description     |
| -------------------------------- | --------------- |
| `~.~SERVER_ORG_ID~.~`            | Organization ID |
| `~.~SERVER_AD_ACCOUNT_ID~.~`     | Ad Account ID   |
| `~.~SERVER_CAMPAIGN_ID~.~`       | Campaign ID     |
| `~.~SERVER_AD_SQUAD_ID~.~`       | Ad Squad ID     |
| `~.~SERVER_CREATIVE_ID~.~`       | Creative ID     |
| `~.~SERVER_AD_ID~.~`             | Ad ID           |
| `~.~SERVER_MOAT_PRODUCT_TYPE~.~` | Ad Product Type |
| `~.~TIMESTAMP~.~`                | Timestamp       |
