# API Patterns

The API has a consistent pattern for requests.

## Get Many Entities[​**](#get-many-entities "Copy to clipboard")

**Pattern:**

```
GET /v1/\{PLURAL_PARENT_ENTITY_NAME}/\{PARENT_ENTITY_ID}/\{PLURAL_ENTITY_NAME}
```

**Example:**

```
GET /v1/adaccounts/ff869d1f-0923-4d28-8577-4c36291f0fca/campaigns
```

## Get a Single Entity[​**](#get-a-single-entity "Copy to clipboard")

**Pattern:**

GET /v1/{PLURAL\_ENTITY\_NAME}/{ENTITY\_ID}

**Example:**

```
GET /v1/adaccounts/ff869d1f-0923-4d28-8577-4c36291f0fca
```

## Pagination[​**](#pagination "Copy to clipboard")

**Pattern:**

```
GET /v1/{PLURAL_ENTITY_NAME}/{ENTITY_ID}?limit={value between 50 - 1000}
```

**Example:**

```
GET /v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/ads?limit=50
```

**Example Request & Response**

```
curl "https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/ads?limit=50" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
    "request_status": "SUCCESS",
    "request_id": "5b3f92d000ff0943024587937a0001737e616473617069736300016275696c642d33346664346130642d312d3138322d320001010d",
    "paging": {
        "next_link": "https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/ads?cursor=CnEKFgoJY3JlYXRlZEF0EgkIoLnp8JLP0QISU2oKc35hZHNhcGlzY3ItCxIDQWRzIiQzMmFkZmYzMC1iNDk0LTQ4NWQtODMwYi04MjZlNDAzZTVkNjgMogEVYWQtbWFuYWdlci1wcm9kdWN0aW9uGAAgAQ&limit=50"
    },
    "ads": [
        {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "8ade8ef7-0cde-4eaa-bde6-990133575229",
                "updated_at": "2018-04-04T00:59:02.774Z",
                "created_at": "2018-04-04T00:56:35.051Z",
                "name": "Test",
                "ad_squad_id": "4c8e53c2-1747-4b50-a8a8-8200fe75aac5",
                "creative_id": "6ad4e432-f679-4a9b-af1d-c5781212dd75",
                "status": "ACTIVE",
                "type": "SNAP_AD",
                "review_status": "APPROVED"
            }.
            {
            "sub_request_status": "SUCCESS",
            "ad": {
                "id": "32adff30-b494-485d-830b-826e403e5d68",
                "updated_at": "2017-07-31T21:34:50.311Z",
                "created_at": "2017-01-19T21:26:02.020Z",
                "name": "happy time in 910 2",
                "ad_squad_id": "33a7ea1e-6413-4bb7-a4ac-35b0a258681e",
                "creative_id": "9e37d1ee-5f27-45ff-8317-ab35a57a5bf4",
                "status": "PAUSED",
                "type": "SNAP_AD",
                "review_status": "APPROVED"
            }
        }
    ]
}
```

Show more▼

For calls that fetch many entities we recommend that you use pagination. The limit parameter specifies how many entities should be returned per page.

The returned result will contain a **paging** attribute, this in turn holds a **next\_link** attribute which holds the API call to fetch the next page. Paginated calls are ordered by the attribute `CreatedAt`, non-paginated calls are unsorted.

Paginated calls are supported for these requests;

* Get all Ads under an Ad Account/Campaign/Ad Squad
* Get all Ad Squads under an Ad Account/Campaign
* Get all Campaigns under an Ad Account
* Get all Creatives under an Ad Account
* Get all Media under an Ad Account
* Get all Ad Accounts under an Organization
* Get all Audience Segments under an Ad Account
* Get all Mobile Apps under an Organization
* Get all Billing Centers under an Organization
* Get all Pixels under an Organization
* Get all Interaction Zones under an Ad Account
* Get all Dynamic Templates under an Ad Account
* Get Zipcode targeting options
* Get Audit logs

| Parameter | Required | Description               |
| --------- | -------- | ------------------------- |
| limit     | O        | integer, min 50, max 1000 |

## Fetch Multiple Entities (POST)[​**](#fetch-multiple-entities-post "Copy to clipboard")

**Pattern:**

```
POST /v1/\{PLURAL_PARENT_ENTITY_NAME}/\{PARENT_ENTITY_ID}/\get_{PLURAL_ENTITY_NAME}_by_id
```

### Body Parameters[​**](#body-parameters "Copy to clipboard")

| Parameter   | Description                                           |
| ----------- | ----------------------------------------------------- |
| entity\_ids | Array of up to 2000 entries of `{"id":"{ENTITY_ID}"}` |

**Example:**

```
POST /v1/adaccounts/497979f0-ed17-4971-8288-054883f1cbca/get_ads_by_ids
```

**Example Request & Response**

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

This endpoint allows you to request up to 2,000 specific entities from the same parent entity by using the POST request body.

Multiple entity fetch calls are supported for these requests;

* Get all Ads under an Ad Account
* Get all Ad Squads under an Ad Account
* Get all Campaigns under an Ad Account
* Get all Creatives under an Ad Account
* Get all Media under an Ad Account

## Entity Request Limits[​**](#entity-request-limits "Copy to clipboard")

Whilst the *Create* and *Update* endpoints support the creation/editing of several objects in a single *POST* request there is a limit to the number of entities that can be created/edited in a single request.

| Entity type  | Create/Update limit per Request |
| ------------ | ------------------------------- |
| Creative     | 10                              |
| Media        | 10                              |
| Organization | 15                              |
| Ad Account   | 15                              |
| Segments     | 15                              |
| Campaign     | 30                              |
| Ad Squad     | 30                              |
| Ad           | 30                              |

## Create One or More Entities[​**](#create-one-or-more-entities "Copy to clipboard")

The *Create* endpoints support bulk creation, meaning you can create several objects at the same time as long as they share the same parent. For example, you can create muliple **Campaigns** within a single **Ad Account** in a single *POST* request.

**Pattern:**

```
POST /v1/{PLURAL_PARENT_ENTITY_NAME}/{PARENT_ENTITY_ID}/{PLURAL_ENTITY_NAME}
```

**Example:**

```
POST /v1/adaccounts/ff869d1f-0923-4d28-8577-4c36291f0fca/campaigns
```

## Update One or More Entities[​**](#update-one-or-more-entities "Copy to clipboard")

The *Update* endpoints support bulk update, meaning you can update several objects at the same time as long as they share the same parent. For example, you can update muliple **Campaigns** within a single **Ad Account** in a single *PUT* request.

**Pattern:**

```
PUT /v1/{PLURAL_PARENT_ENTITY_NAME}/{PARENT_ENTITY_ID}/{PLURAL_ENTITY_NAME}
```

**Example:**

```
PUT /v1/adaccounts/ff869d1f-0923-4d28-8577-4c36291f0fca/campaigns
```

IMPORTANT! The API expects the entire object when updating any fields. Omitting attributes that have default values will reset those attributes to the default.

## Patch a Single Entity[​**](#patch-a-single-entity "Copy to clipboard")

The *Patch* endpoints allow partial updates using [JSON Patch (RFC 6902)](https://datatracker.ietf.org/doc/html/rfc6902). Instead of sending the entire entity body, you send a list of operations describing only what to change. The PATCH request is supported for the entities Creative, Ad, Ad Squad and Campaign.

**Pattern:**

```
PATCH /v1/{PLURAL_PARENT_ENTITY_NAME}/{PARENT_ENTITY_ID}/{PLURAL_ENTITY_NAME}/{ENTITY_ID}
```

**Example:**

```
PATCH /v1/adaccounts/ff869d1f-0923-4d28-8577-4c36291f0fca/campaigns/0be21d8a-2720-4668-9576-0fa566a6ff55
```

The request body is a JSON array of operation objects. The `Content-Type` header must be `application/json-patch+json`.

### Supported Operations[​**](#supported-operations "Copy to clipboard")

| Operation | Description                                              |
| --------- | -------------------------------------------------------- |
| replace   | Change an existing field's values                        |
| add       | Set a field that is null or missing                      |
| remove    | Clear an optional field (set to null)                    |
| test      | Assert a field's current value; fail if it doesn't match |

The `move` and `copy` operations are not supported.

### Restrictions[​**](#restrictions "Copy to clipboard")

IMPORTANT! The entity ID cannot be modified via PATCH. Any operation targeting /id will be rejected.

Array index paths (e.g. /targeting/geos/0) are not supported. To update an array field, replace the entire array.

After the patch is applied, the resulting entity goes through the same validation as a PUT update. If the patched entity violates any validation rule, the request fails and no changes are persisted.

### Error Codes[​**](#error-codes "Copy to clipboard")

A patch failure is returned in `sub_request_error_reason` as `Error code: <code>, message: <message> : [<context>]`. The `[<context>]` segment is only present when a specific sub-cause is available.

| Error Code | Description                                                                                                                                                                                                                                                                                                                                                           |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E1165      | The patch request does not follow the correct format for JSON Patches. Contexts: `Unsupported patch operation: <op>` (`op` is not `add`, `remove`, `replace`, or `test`); `Patch must not modify the entity ID` (operation targets `/id`); `Array index paths are not supported: <path>` (path segment is a numeric array index); or no context (malformed document). |
| E1166      | The patch request could not be applied to the object. The target `path` does not exist on the entity's wire schema, a `test` operation's expected value did not match, or an `add` operation targeted a child whose parent object is null.                                                                                                                            |
| E2023      | The resulting entity changed a field that is immutable once set. The `[<context>]` segment identifies the field — for example, `[attribution_method cannot be changed once set.]`.                                                                                                                                                                                    |

> A rejected patch returns JSON structured like this:

```
{
  "request_status": "ERROR",
  "request_id": "UNIQUE_ID",
  "campaigns": [
    {
      "sub_request_status": "ERROR",
      "sub_request_error_reason": "Error code: E1165, message: The patch request does not follow the correct format for JSON Patches : [Patch must not modify the entity ID]"
    }
  ]
}
```

## Delete a Single Entity[​**](#delete-a-single-entity "Copy to clipboard")

**Pattern:**

```
DELETE /v1/{PLURAL_ENTITY_NAME}/{ENTITY_ID}
```

**Example:**

```
DELETE /v1/campaigns/0be21d8a-2720-4668-9576-0fa566a6ff55
```

IMPORTANT! Deleted objects cannot be undeleted.

## Sorting parameter[​**](#sorting-parameter "Copy to clipboard")

Several entities support a sorting parameter that allows entities to be sorted either by when they were created or when they were most recently updated.

Rather than having to iterate through a big data set to find the last updated entities, this parameter allows you to have entities returned in the created/last updated order, this returned set of data can then be compared to a specific date to find entities that were all created/edited given a specific time frame, eliminating the need to fetch all entities and iterate through every single entity.

**Supported entities:** Ad Squads, Ads, Creatives and Media.

**Parameters:** `sort=updated_at-desc` , `sort=created_at-desc`

**Note:** The `sort` parameter can be used on its own or alongside the `limit` parameter. The `sort` parameter *cannot* be used with the following parameters, `type`, `review_status` or `read_deleted_entities`

### Endpoint availability[​**](#endpoint-availability "Copy to clipboard")

| Name                                    | Entity   | Endpoint                                                                  |
| --------------------------------------- | -------- | ------------------------------------------------------------------------- |
| Fetch all Ad Squads under an Ad Account | Ad Squad | `GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/adsquads`  |
| Fetch all Ad Squads under a Campaign    | Ad Squad | `GET https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/adsquads`     |
| Fetch all Ads under an Ad Account       | Ad       | `GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/ads`       |
| Fetch all Ads under a Campaign          | Ad       | `GET https://adsapi.snapchat.com/v1/campaigns/{campaign_id}/ads`          |
| Fetch all Ads under an Ad Squad         | Ad       | `GET https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}/ads`           |
| Fetch all Media under an Ad Account     | Media    | `GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/media`     |
| Fetch all Creatives under an Ad Account | Creative | `GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives` |
