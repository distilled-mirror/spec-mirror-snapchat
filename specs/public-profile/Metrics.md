# Metrics

This section covers metrics for Profile Content.

> **Tip:** These stats endpoints are also available publicly. Try prefixing them with `/public` (e.g., `/public/v1/public_profiles/{profile_id}/stats`) to see publicly available metrics.

## Profile Stats

The profile stats endpoint is a single endpoint to retrieve stats for all assets related to a profile. This includes the Profile, Lenses, Stories and Saved Stories. The API can also retrieve stats for different granularities and supports multiple different breakdowns. This endpoint retrieves all available stats for a profile.

**HTTP Request**

GET

```sh
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stats
```

**Parameters**

| Field name          | Required | Description                                                                                                                                                                                                                                                                                                                                  | Possible Values                                                                                                  |
| ------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| profile\_id         | R        | This is provided in the URL. This is a required field.                                                                                                                                                                                                                                                                                       |                                                                                                                  |
| assetType           | O        | Default value is PROFILE. Providing an asset type other than PROFILE returns stats of all assets of the specified type under the profile.                                                                                                                                                                                                    | PROFILE, STORY, SAVED\_STORY, LENS, SPOTLIGHT                                                                    |
| fields              | O        | A comma separated list of the fields for which stats are required. If this parameter is not specified in the request then stats of all fields supported by the asset type are provided in the response. Request Validation : If a requested field is not available for the requested asset type, then a validation exception will be thrown. | All possible values can be found in the metrics table below                                                      |
| granularity         | O        | Granularity of the stats. Default Value is LIFETIME.                                                                                                                                                                                                                                                                                         | DAY, TOTAL, LIFETIME                                                                                             |
| startTime           | O        | Start time of the stats. Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 Start time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                            |                                                                                                                  |
| endTime             | O        | End time of the stats Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 End time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                                 |                                                                                                                  |
| breakdownDimensions | O        | A comma separated list of breakdown dimensions Breaks down the stats over the provided dimensions. Request Validation : PRODUCT breakdown is only available when Asset Type is Lens. PLACEMENT breakdown is only available for the SUBSCRIBERS metric field.                                                                                 | AGE, GENDER, COUNTRY, REGION, OS, SUBSCRIPTION, AGE\_GENDER,COUNTRY\_GENDER, COUNTRY\_AGE, COUNTRY\_SUBSCRIPTION |
| limit               | O        | Number of assets per page. This is useful when asset type is not PROFILE.                                                                                                                                                                                                                                                                    | 10 - 1000                                                                                                        |
| cursor              | O        | This can be provided to fetch the next page of stats. Its value would be the next\_page\_id received in the previous response.                                                                                                                                                                                                               |                                                                                                                  |

**HTTP Response**

| Name            | Description                                                                                                                                        | Possible Values             |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| request\_id     | A UUID to identify this request.                                                                                                                   |                             |
| request\_status |                                                                                                                                                    | SUCCESS / PARTIAL           |
| granularity     | The requested level of granularity.                                                                                                                | LIFETIME, TOTAL, DAY        |
| assets          | List of all assets Each entry represents stats for an asset                                                                                        | Refer to assets table below |
| page            | Information about the next page of response. If there is a next page available then this will contain the next\_page\_id and the next\_page\_link. |                             |

**Assets**

| Name                 | Description                                                                                                                                                               | Possible Values                    |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| sub\_request\_status |                                                                                                                                                                           | SUCCESS / ERROR                    |
| error\_message       | If there was an error then the error message will be present                                                                                                              |                                    |
| asset\_type          | The type of the asset for which stats are being provided.                                                                                                                 | PROFILE, STORY, SAVED\_STORY, LENS |
| asset\_id            | Id of the asset                                                                                                                                                           |                                    |
| timeseries           | An array of stats. Each entry represents an asset’s Daily, Total or Lifetime stats. If the requested granularity is DAY, then this array can contain more than one entry. | Refer to timeseries table below    |

**TimeSeries**

| Name        | Description                                                          | Possible Values             |
| ----------- | -------------------------------------------------------------------- | --------------------------- |
| start\_time | Start time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss |                             |
| end\_time   | End time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss   |                             |
| fields      | Array of all stats fields that were requested.                       | Refer to fields table below |

**Fields**

| Name  | Description                                                                                             | Possible Values            |
| ----- | ------------------------------------------------------------------------------------------------------- | -------------------------- |
| field | Contains the field name and the breakdown dimension.                                                    | Refer to field table below |
| stats | List of stats for this field. If no breakdown was requested then this list will contain only one entry. | Refer to stats table below |

**Field**

| Name              | Description                                                                                                | Possible Values |
| ----------------- | ---------------------------------------------------------------------------------------------------------- | --------------- |
| field\_name       | The field’s name                                                                                           |                 |
| report\_dimension | The requested breakdown dimension. If no breakdown was requested then this field’s value would be DEFAULT. |                 |

**Stats**

| Name                 | Description                                                                                                                                                                                                                                                                  | Possible Values |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| dimension\_breakdown | A string representing the value of the breakdown. For example if the dimension breakdown for AGE was requested then this string could be “AGE\_13\_17” or “AGE\_35\_UP” e.t.c If no dimension breakdown was requested then this field will not be available in the response. |                 |
| value                | The stats value.                                                                                                                                                                                                                                                             |                 |
| percentage\_value    | If dimension breakdown was requested then this value represents the percent of the total field value this breakdown makes.                                                                                                                                                   |                 |

**Example**

```sh
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stats" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```json
{
  "request_id": "ecfe244d-0b1b-4787-9919-4ee7dd275a0a",
  "request_status": "SUCCESS",
  "granularity": "DAY",
  "assets": [
    {
      "sub_request_status": "SUCCESS",
      "asset_type": "PROFILE",
      "asset_id": "6cbe6ba5-9ee8-43f3-9a2d-dbe3e6aa8f21",
      "timeseries": [
        {
          "start_time": "2021-11-10T00:00:00Z",
          "end_time": "2021-11-11T00:00:00Z",
          "fields": [
            {
              "field": {
                "field_name": "STORY_VIEWS",
                "report_dimension": "AGE"
              },
              "stats": [
                {
                  "dimension_breakdown": "AGE_UNKNOWN",
                  "value": "0"
                },
                {
                  "dimension_breakdown": "AGE_13_17",
                  "value": "20"
                },
                …
              ]
            },
            {
              "field": {
                "field_name": "VIEWS",
                "report_dimension": "AGE"
              },
              "stats": […]
            }
          ]
        },
        {
          "start_time": "2021-11-11T00:00:00Z",
          "end_time": "2021-11-12T00:00:00Z",
          "fields": […]
        },
        …
      ]
    }
  ],
  "paging": {
    "next_page_id": "…",
    "next_page_link": "…"
  }
}
```

**API Usage** This API can be used to

* Read lifetime stats of a profile : [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_Id}/stats](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_Id%7D/stats)
* Read lifetime stats of all assets of a specific type under a profile by specifying the assetType parameter. For example, if assetType=LENS is specified in the request, then the response contains stats of all the lenses under the profile : [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_Id}/stats?assetType=\[](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_Id%7D/stats?assetType=%5B) LENS /STORY / SAVED\_STORY ]
* Get daily or total stats within a specified start and end date. If granularity=DAY is provided in the request, then the response contains separate stats for each day : [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_Id}/stats?startTime=yyyy-mm-ddT00:00:00Z\&endTime=yyyy-mm-ddT00:00:00Z\&granularity=\[](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_Id%7D/stats?startTime=yyyy-mm-ddT00:00:00Z\&endTime=yyyy-mm-ddT00:00:00Z\&granularity=%5B) TOTAL / DAY ]

> **Info:** Profile-level metrics do not update when an underlying asset is deleted. E.g., total `SAVED_STORY_VIEWS` on the profile will *not* be reduced if a saved story is deleted.

**Retrieving specific Metrics** If you would like to retrieve just a few specific metrics, then you can provide the fields parameter with a comma separated list of all metrics that are needed.<br />E.g.: [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_Id}/stats?fields=VIEWS,STORY\_VIEWS,LENS\_UNIQUES](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_Id%7D/stats?fields=VIEWS,STORY_VIEWS,LENS_UNIQUES)

Please refer to the Metrics section for all the fields, their descriptions and supported asset types for each metric.

If the fields parameter includes a field that is not listed in the Metrics section, or is not supported for the requested asset type, the request fails with a validation error (invalid field) and no stats are returned. Unsupported fields are never silently omitted from the response.

> **Warning:** This applies to `RETURNING_USER_RATE`, `RETURNING_USER_COUNT` and `RETURNING_USER_RATE_PERCENTILE`, which are not listed in the Metrics section. Previously, if one of these fields was included in the fields parameter, it was ignored and the remaining fields were returned. Such a request now fails with a validation error (invalid field). If your integration passes these fields explicitly, remove them from the fields parameter. Requests that omit the fields parameter are unaffected.

**Breakdown Dimensions** Stats can be broken down into dimensions using the breakdownDimensions parameter. The breakdownDimensions parameter accepts a comma separated list of dimensions. Example : [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_Id}/stats?breakdownDimensions=AGE,AGE\_GENDER,COUNTRY](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_Id%7D/stats?breakdownDimensions=AGE,AGE_GENDER,COUNTRY)

If you want the audience breakdown by country you can provide "breakdown\_dimensions=country" in the request.

**Http Request** curl -v [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_id}/stats?fields=STORY\_VIEWS\&breakdown\_dimensions=country](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_id%7D/stats?fields=STORY_VIEWS\&breakdown_dimensions=country)

**Pagination** The API supports paginating over assets, if the assetType parameter is specified in the request, and a limit is also specified, then the response may be split into multiple pages. Each response will contain the next page’s id.

**Example:** If we have a profile with 4 lenses in it. We can get stats for those lenses in 2 pages by making the following request :

[https://businessapi.snapchat.com/v1/public\_profiles/{profile\_id}/stats?assetType=LENS\&limit=2](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_id%7D/stats?assetType=LENS\&limit=2) The response from the above request will contain the stats for the first 2 lenses and a next\_page\_id (“next\_page\_id”:“c9dd5567-975a-4e1e-9415-559b821d7ba9”).

The next page of lens stats can be requested by specifying the cursor parameter in the request : [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_Id}/stats?assetType=LENS\&limit=2\&cursor=c9dd5567-975a-4e1e-9415-559b821d7ba9](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_Id%7D/stats?assetType=LENS\&limit=2\&cursor=c9dd5567-975a-4e1e-9415-559b821d7ba9)

## Saved Story Stats

This endpoint retrieves all available stats for a saved story.

**HTTP Request**

GET

```sh
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories/{id}/stats
```

**Parameters**

| Field name          | Required | Description                                                                                                                                                                                                                                                                                                                                  | Possible Values                                                                                                              |
| ------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| profile\_id         | R        | This is provided in the URL. This is a required field.                                                                                                                                                                                                                                                                                       |                                                                                                                              |
| id                  | R        | The story id. This is provided in the URL.                                                                                                                                                                                                                                                                                                   |                                                                                                                              |
| assetType           | O        | Default value is SAVED\_STORY. Providing SNAP as the assetType returns stats of the snaps in the story.                                                                                                                                                                                                                                      | SAVED\_STORY, SNAP                                                                                                           |
| fields              | O        | A comma separated list of the fields for which stats are required. If this parameter is not specified in the request then stats of all fields supported by the asset type are provided in the response. Request Validation : If a requested field is not available for the requested asset type, then a validation exception will be thrown. | All possible values can be found in the metrics section.                                                                     |
| granularity         | O        | Default Value is LIFETIME. Granularity of the stats.                                                                                                                                                                                                                                                                                         | DAY, TOTAL, LIFETIME.                                                                                                        |
| startTime           | O        | Start time of the stats. Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00Z Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00Z Start time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                          |                                                                                                                              |
| endTime             | O        | End time of the stats Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00Z Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00Z End time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                               |                                                                                                                              |
| breakdownDimensions | O        | A comma separated list of breakdown dimensions Breaks down the stats over the provided dimensions. Request Validation : PRODUCT breakdown is only available when Asset Type is Lens. PLACEMENT breakdown is only available for the SUBSCRIBERS metric field.                                                                                 | AGE\_GENDER COUNTRY INTEREST\_CATEGORY\_ID OS PLACEMENT PLATFORM PRODUCT PRODUCT\_CATEGORY REGION SDK\_VERSION SPONSOR\_TYPE |
| limit               | O        | Number of assets per page. This is useful when asset type is not PROFILE.                                                                                                                                                                                                                                                                    | 10 - 1000                                                                                                                    |
| cursor              | O        | This can be provided to fetch the next page of stats. Its value would be the next\_page\_id received in the previous response.                                                                                                                                                                                                               |                                                                                                                              |

**HTTP Response**

| Name            | Description                                                                                                                                                      | Possible Values      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| request\_id     | A UUID to identify this request.                                                                                                                                 |                      |
| request\_status |                                                                                                                                                                  | SUCCESS / PARTIAL    |
| granularity     | The requested level of granularity.                                                                                                                              | LIFETIME, TOTAL, DAY |
| assets          | List of all assets Each entry represents stats for an asset                                                                                                      |                      |
| error\_code     | If an error occurs then an error code will be present in this field.                                                                                             |                      |
| debug\_message  | An error message in case an error occurs.                                                                                                                        |                      |
| paging          | Information about the next page of response. If there is a next page available then this object will contain the next\_page\_id and the next\_page\_link fields. |                      |

**Assets**

| Name                 | Description                                                                                                                                                               | Possible Values    |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| sub\_request\_status |                                                                                                                                                                           | SUCCESS / ERROR    |
| error\_code          | If an error occurs then an error code will be present in this field.                                                                                                      |                    |
| debug\_message       | If there was an error then the debug message will be present                                                                                                              |                    |
| asset\_type          | The type of the asset for which stats are being provided.                                                                                                                 | SAVED\_STORY, SNAP |
| asset\_id            | Id of the asset                                                                                                                                                           |                    |
| timeseries           | An array of stats. Each entry represents an asset’s Daily, Total or Lifetime stats. If the requested granularity is DAY, then this array can contain more than one entry. |                    |

**TimeSeries**

| Name        | Description                                                          | Possible Values             |
| ----------- | -------------------------------------------------------------------- | --------------------------- |
| start\_time | Start time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss |                             |
| end\_time   | End time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss   |                             |
| fields      | Array of all stats fields that were requested.                       | Refer to fields table below |

**Fields**

| Name  | Description                                                                                             | Possible Values            |
| ----- | ------------------------------------------------------------------------------------------------------- | -------------------------- |
| field | Contains the field name and the breakdown dimension.                                                    | Refer to field table below |
| stats | List of stats for this field. If no breakdown was requested then this list will contain only one entry. | Refer to stats table below |

**Field**

| Name              | Description                                                                                                | Possible Values |
| ----------------- | ---------------------------------------------------------------------------------------------------------- | --------------- |
| field\_name       | The field’s name                                                                                           |                 |
| report\_dimension | The requested breakdown dimension. If no breakdown was requested then this field’s value would be DEFAULT. |                 |

**Stats**

| Name                 | Description                                                                                                                                                                                                                                                                  | Possible Values |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| dimension\_breakdown | A string representing the value of the breakdown. For example if the dimension breakdown for AGE was requested then this string could be “AGE\_13\_17” or “AGE\_35\_UP” e.t.c If no dimension breakdown was requested then this field will not be available in the response. |                 |
| value                | The stats value.                                                                                                                                                                                                                                                             |                 |
| percentage\_value    | If dimension breakdown was requested then this value represents the percent of the total field value this breakdown makes.                                                                                                                                                   |                 |

**Example**

```sh
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories/{id}/stats" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```json
{
  "request_id": "ecfe244d-0b1b-4787-9919-4ee7dd275a0a",
  "request_status": "SUCCESS",
  "granularity": "DAY",
  "assets": [
    {
      "sub_request_status": "SUCCESS",
      "asset_type": "SAVED_STORY",
      "asset_id": "6cbe6ba5-9ee8-43f3-9a2d-dbe3e6aa8f21",
      "timeseries": [
        {
          "start_time": "2021-11-10T00:00:00Z",
          "end_time": "2021-11-11T00:00:00Z",
          "fields": [
            {
              "field": {
                "field_name": "SAVED_STORY_VIEWS",
                "report_dimension": "AGE"
              },
              "stats": [
                {
                  "dimension_breakdown": "AGE_UNKNOWN",
                  "value": "0"
                },
                {
                  "dimension_breakdown": "AGE_13_17",
                  "value": "20"
                },
                …
              ]
            },
            {
              "field": {
                "field_name": "SAVED_STORY_SUBSCRIBES",
                "report_dimension": "AGE"
              },
              "stats": […]
            }
          ]
        },
        {
          "start_time": "2021-11-11T00:00:00Z",
          "end_time": "2021-11-12T00:00:00Z",
          "fields": […]
        },
        …
      ]
    }
  ],
  "paging": {
    "next_page_id": "…",
    "next_page_link": "…"
  }
}
```

## Story Stats

This endpoint retrieves all available stats for a story.

**HTTP Request**

GET

```sh
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories/{id}/stats
```

**Parameters**

| Field name          | Required | Description                                                                                                                                                                                                                                                                                                                                  | Possible Values                                                                                                              |
| ------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| profile\_id         | R        | This is provided in the URL. This is a required field.                                                                                                                                                                                                                                                                                       |                                                                                                                              |
| id                  | R        | The story id. This is provided in the URL.                                                                                                                                                                                                                                                                                                   |                                                                                                                              |
| assetType           | O        | Default value is STORY. Providing SNAP as the assetType returns stats of the snaps in the story.                                                                                                                                                                                                                                             | STORY, SNAP                                                                                                                  |
| fields              | O        | A comma separated list of the fields for which stats are required. If this parameter is not specified in the request then stats of all fields supported by the asset type are provided in the response. Request Validation : If a requested field is not available for the requested asset type, then a validation exception will be thrown. | All possible values can be found in the metrics section.                                                                     |
| granularity         | O        | Default Value is LIFETIME. Granularity of the stats.                                                                                                                                                                                                                                                                                         | DAY, TOTAL, LIFETIME.                                                                                                        |
| startTime           | O        | Start time of the stats. Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 Start time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                            |                                                                                                                              |
| endTime             | O        | End time of the stats Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 End time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                                 |                                                                                                                              |
| breakdownDimensions | O        | A comma separated list of breakdown dimensions Breaks down the stats over the provided dimensions. Request Validation : PRODUCT breakdown is only available when Asset Type is Lens. PLACEMENT breakdown is only available for the SUBSCRIBERS metric field.                                                                                 | AGE\_GENDER COUNTRY INTEREST\_CATEGORY\_ID OS PLACEMENT PLATFORM PRODUCT PRODUCT\_CATEGORY REGION SDK\_VERSION SPONSOR\_TYPE |
| limit               | O        | Number of assets per page. This is useful when asset type is not PROFILE.                                                                                                                                                                                                                                                                    | 10 - 1000                                                                                                                    |
| cursor              | O        | This can be provided to fetch the next page of stats. Its value would be the next\_page\_id received in the previous response.                                                                                                                                                                                                               |                                                                                                                              |
| created\_at         | O        | Created timestamp of the story if AssetType is SNAP                                                                                                                                                                                                                                                                                          | Format of UTC like 2021-03-05T02:33:39.240Z                                                                                  |
| ended\_at           | O        | Ended timestamp of the story if AssetType is SNAP                                                                                                                                                                                                                                                                                            | ended\_at should be within 24hr range of PST if created\_at is provided                                                      |

We **highly recommend** including `created_at` and `ended_at` <!-- -->in the request.

To get the `created_at` and `ended_at` values, first [get the profileʼs stories](./ProfileAssetManagement#stories). In the response, each story has a `created_at` and `ended_at` timestamp, which can be used to get the storyʼs stats:

```text
GET https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories

{
  "request_id": "0efe011f-4f91-409b-8329-987d29769c40",
  "request_status": "SUCCESS",
  "stories": [
    {
      "sub_request_status": "SUCCESS",
      "story": {
        "id": "1ea5a405-85b7-40f0-bcc5-148a29d142c2",
        "profile_id": "{profile_id}",
        "thumbnail_url": "https://cf-st.sc-cdn.net/d/nOyACxG8CUS7VOKjUqSL1.410.IRZXSOY?uc=12",
        "created_at": "2021-03-05T02:33:39.240Z",
        "type": "PUBLIC_STORY",
        "ended_at": "2021-03-05T12:37:00.210Z"
      }
    },
    …
  ]
}

GET https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories/{id}/stats?
    created_at=2021-03-05T02:33:39.240Z&
    ended_at=2021-03-05T12:37:00.210Z
```

Without `created_at` and `ended_at`, the stats request may timeout for popular profiles.

**HTTP Response**

| Name            | Description                                                                                                                                                      | Possible Values      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| request\_id     | A UUID to identify this request.                                                                                                                                 |                      |
| request\_status |                                                                                                                                                                  | SUCCESS / PARTIAL    |
| granularity     | The requested level of granularity.                                                                                                                              | LIFETIME, TOTAL, DAY |
| assets          | List of all assets Each entry represents stats for an asset                                                                                                      |                      |
| error\_code     | If an error occurs then an error code will be present in this field.                                                                                             |                      |
| debug\_message  | An error message in case an error occurs.                                                                                                                        |                      |
| paging          | Information about the next page of response. If there is a next page available then this object will contain the next\_page\_id and the next\_page\_link fields. |                      |

**Assets**

| Name                 | Description                                                                                                                                                               | Possible Values    |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| sub\_request\_status |                                                                                                                                                                           | SUCCESS / ERROR    |
| error\_code          | If an error occurs then an error code will be present in this field.                                                                                                      |                    |
| debug\_message       | If there was an error then the debug message will be present                                                                                                              |                    |
| asset\_type          | The type of the asset for which stats are being provided.                                                                                                                 | SAVED\_STORY, SNAP |
| asset\_id            | Id of the asset                                                                                                                                                           |                    |
| timeseries           | An array of stats. Each entry represents an asset’s Daily, Total or Lifetime stats. If the requested granularity is DAY, then this array can contain more than one entry. |                    |

**TimeSeries**

| Name        | Description                                                          | Possible Values             |
| ----------- | -------------------------------------------------------------------- | --------------------------- |
| start\_time | Start time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss |                             |
| end\_time   | End time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss   |                             |
| fields      | Array of all stats fields that were requested.                       | Refer to fields table below |

**Fields**

| Name  | Description                                                                                             | Possible Values            |
| ----- | ------------------------------------------------------------------------------------------------------- | -------------------------- |
| field | Contains the field name and the breakdown dimension.                                                    | Refer to field table below |
| stats | List of stats for this field. If no breakdown was requested then this list will contain only one entry. | Refer to stats table below |

**Field**

| Name              | Description                                                                                                | Possible Values |
| ----------------- | ---------------------------------------------------------------------------------------------------------- | --------------- |
| field\_name       | The field’s name                                                                                           |                 |
| report\_dimension | The requested breakdown dimension. If no breakdown was requested then this field’s value would be DEFAULT. |                 |

**Stats**

| Name                 | Description                                                                                                                                                                                                                                                                  | Possible Values |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| dimension\_breakdown | A string representing the value of the breakdown. For example if the dimension breakdown for AGE was requested then this string could be “AGE\_13\_17” or “AGE\_35\_UP” e.t.c If no dimension breakdown was requested then this field will not be available in the response. |                 |
| value                | The stats value.                                                                                                                                                                                                                                                             |                 |
| percentage\_value    | If dimension breakdown was requested then this value represents the percent of the total field value this breakdown makes.                                                                                                                                                   |                 |

**Example**

```sh
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories/{id}/stats" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```json
{
  "request_id": "ecfe244d-0b1b-4787-9919-4ee7dd275a0a",
  "request_status": "SUCCESS",
  "granularity": "DAY",
  "assets": [
    {
      "sub_request_status": "SUCCESS",
      "asset_type": "STORY",
      "asset_id": "6cbe6ba5-9ee8-43f3-9a2d-dbe3e6aa8f21",
      "timeseries": [
        {
          "start_time": "2021-11-10T00:00:00Z",
          "end_time": "2021-11-11T00:00:00Z",
          "fields": [
            {
              "field": {
                "field_name": "STORY_VIEWS",
                "report_dimension": "AGE"
              },
              "stats": [
                {
                  "dimension_breakdown": "AGE_UNKNOWN",
                  "value": "0"
                },
                {
                  "dimension_breakdown": "AGE_13_17",
                  "value": "20"
                },
                …
              ]
            },
            {
              "field": {
                "field_name": "STORY_SUBSCRIBES",
                "report_dimension": "AGE"
              },
              "stats": […]
            }
          ]
        },
        {
          "start_time": "2021-11-11T00:00:00Z",
          "end_time": "2021-11-12T00:00:00Z",
          "fields": […]
        },
        …
      ]
    }
  ],
  "paging": {
    "next_page_id": "…",
    "next_page_link": "…"
  }
}
```

## Spotlight Stats

This endpoint retrieves all available stats for a spotlight.

**HTTP Request**

GET

```sh
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights/{id}/stats
```

**Parameters**

| Field name          | Required | Description                                                                                                                                                                                                                                                                                                                                  | Possible Values                                                                                                              |
| ------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| profile\_id         | R        | This is provided in the URL. This is a required field.                                                                                                                                                                                                                                                                                       |                                                                                                                              |
| id                  | R        | The spotlight id. This is provided in the URL.                                                                                                                                                                                                                                                                                               |                                                                                                                              |
| assetType           | O        | Default value is SPOTLIGHT.                                                                                                                                                                                                                                                                                                                  | SPOTLIGHT                                                                                                                    |
| fields              | O        | A comma separated list of the fields for which stats are required. If this parameter is not specified in the request then stats of all fields supported by the asset type are provided in the response. Request Validation : If a requested field is not available for the requested asset type, then a validation exception will be thrown. | All possible values can be found in the metrics section.                                                                     |
| granularity         | O        | Default Value is LIFETIME. Granularity of the stats.                                                                                                                                                                                                                                                                                         | DAY, TOTAL, LIFETIME.                                                                                                        |
| startTime           | O        | Start time of the stats. Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 Start time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                            |                                                                                                                              |
| endTime             | O        | End time of the stats Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 End time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                                 |                                                                                                                              |
| breakdownDimensions | O        | A comma separated list of breakdown dimensions Breaks down the stats over the provided dimensions. Request Validation : PRODUCT breakdown is only available when Asset Type is Lens. PLACEMENT breakdown is only available for the SUBSCRIBERS metric field.                                                                                 | AGE\_GENDER COUNTRY INTEREST\_CATEGORY\_ID OS PLACEMENT PLATFORM PRODUCT PRODUCT\_CATEGORY REGION SDK\_VERSION SPONSOR\_TYPE |
| limit               | O        | Number of assets per page. This is useful when asset type is not PROFILE.                                                                                                                                                                                                                                                                    | 10 - 1000                                                                                                                    |
| cursor              | O        | This can be provided to fetch the next page of stats. Its value would be the next\_page\_id received in the previous response.                                                                                                                                                                                                               |                                                                                                                              |

**HTTP Response**

| Name            | Description                                                                                                                                                      | Possible Values      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| request\_id     | A UUID to identify this request.                                                                                                                                 |                      |
| request\_status |                                                                                                                                                                  | SUCCESS / PARTIAL    |
| granularity     | The requested level of granularity.                                                                                                                              | LIFETIME, TOTAL, DAY |
| assets          | List of all assets Each entry represents stats for an asset                                                                                                      |                      |
| error\_code     | If an error occurs then an error code will be present in this field.                                                                                             |                      |
| debug\_message  | An error message in case an error occurs.                                                                                                                        |                      |
| paging          | Information about the next page of response. If there is a next page available then this object will contain the next\_page\_id and the next\_page\_link fields. |                      |

**Assets**

| Name                 | Description                                                                                                                                                               | Possible Values |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| sub\_request\_status |                                                                                                                                                                           | SUCCESS / ERROR |
| error\_code          | If an error occurs then an error code will be present in this field.                                                                                                      |                 |
| debug\_message       | If there was an error then the debug message will be present                                                                                                              |                 |
| asset\_type          | The type of the asset for which stats are being provided.                                                                                                                 | SPOTLIGHT       |
| asset\_id            | Id of the asset                                                                                                                                                           |                 |
| timeseries           | An array of stats. Each entry represents an asset’s Daily, Total or Lifetime stats. If the requested granularity is DAY, then this array can contain more than one entry. |                 |

**TimeSeries**

| Name        | Description                                                          | Possible Values             |
| ----------- | -------------------------------------------------------------------- | --------------------------- |
| start\_time | Start time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss |                             |
| end\_time   | End time of metrics time bucket in UTC yyyy-mm-ddThh:mm<!-- -->:ss   |                             |
| fields      | Array of all stats fields that were requested.                       | Refer to fields table below |

**Fields**

| Name  | Description                                                                                             | Possible Values            |
| ----- | ------------------------------------------------------------------------------------------------------- | -------------------------- |
| field | Contains the field name and the breakdown dimension.                                                    | Refer to field table below |
| stats | List of stats for this field. If no breakdown was requested then this list will contain only one entry. | Refer to stats table below |

**Field**

| Name              | Description                                                                                                | Possible Values |
| ----------------- | ---------------------------------------------------------------------------------------------------------- | --------------- |
| field\_name       | The field’s name                                                                                           |                 |
| report\_dimension | The requested breakdown dimension. If no breakdown was requested then this field’s value would be DEFAULT. |                 |

**Stats**

| Name                 | Description                                                                                                                                                                                                                                                                  | Possible Values |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| dimension\_breakdown | A string representing the value of the breakdown. For example if the dimension breakdown for AGE was requested then this string could be “AGE\_13\_17” or “AGE\_35\_UP” e.t.c If no dimension breakdown was requested then this field will not be available in the response. |                 |
| value                | The stats value.                                                                                                                                                                                                                                                             |                 |
| percentage\_value    | If dimension breakdown was requested then this value represents the percent of the total field value this breakdown makes.                                                                                                                                                   |                 |

**Example**

```sh
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights/{id}/stats" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```json
{
  "request_id": "ecfe244d-0b1b-4787-9919-4ee7dd275a0a",
  "request_status": "SUCCESS",
  "granularity": "DAY",
  "assets": [
    {
      "sub_request_status": "SUCCESS",
      "asset_type": "SPOTLIGHT",
      "asset_id": "W7_EDlXWTBiXAEEniNoMPwAAYcGV3eGF4aXVnAX5Pn720AX5Pn7ufAAAAAA",
      "timeseries": [
        {
          "start_time": "2021-11-10T00:00:00Z",
          "end_time": "2021-11-11T00:00:00Z",
          "fields": [
            {
              "field": {
                "field_name": "SPOTLIGHT_VIEWS",
                "report_dimension": "AGE"
              },
              "stats": [
                {
                  "dimension_breakdown": "AGE_UNKNOWN",
                  "value": "0"
                },
                {
                  "dimension_breakdown": "AGE_13_17",
                  "value": "20"
                },
                …
              ]
            },
            {
              "field": {
                "field_name": "SPOTLIGHT_SUBSCRIBES",
                "report_dimension": "AGE"
              },
              "stats": […]
            }
          ]
        },
        {
          "start_time": "2021-11-11T00:00:00Z",
          "end_time": "2021-11-12T00:00:00Z",
          "fields": […]
        },
        …
      ]
    }
  ],
  "paging": {
    "next_page_id": "…",
    "next_page_link": "…"
  }
}
```

## Snap Stats

This endpoint retrieves all available stats for a Snap by its Snap id. The creator who owns the Snap is resolved from the Snap itself, so you only need the Snap id — you do not need to know the creator's profile id.

Access is granted when any of the following holds for the caller: they own the Snap, they have a sharing policy on the Snap (pass `brand_profile_id`), or they have an ad partnership with the creator and the creator has enabled insights sharing.

**HTTP Request**

GET

```sh
https://businessapi.snapchat.com/v1/snaps/{id}/stats
```

> **Note:** The previous path `GET /v1/public_profiles/{profile_id}/snaps/{id}/stats` still works but is **deprecated**. Its `{profile_id}` path segment is overloaded (it could refer to either the creator who owns the Snap or the brand accessing it) and is no longer required, since the creator is resolved from the Snap. Prefer `GET /v1/snaps/{id}/stats` and, when accessing a Snap shared with your brand, pass the `brand_profile_id` query parameter. When calling the deprecated path, its `{profile_id}` is treated as `brand_profile_id`.

**Parameters**

| Field name         | Required | Description                                                                                                                                                                                                                                                                                                                                  | Possible Values                                          |
| ------------------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| id                 | R        | The Snap id. This is provided in the URL.                                                                                                                                                                                                                                                                                                    |                                                          |
| brand\_profile\_id | O        | The profile id of the brand requesting access to a Snap that was shared with it via a sharing policy. Only needed for that shared-Snap access path; omit it when accessing a Snap from a creator you have an ad partnership with, as the creator is resolved from the Snap.                                                                  |                                                          |
| assetType          | O        | Default value is SNAP.                                                                                                                                                                                                                                                                                                                       | SNAP                                                     |
| fields             | O        | A comma separated list of the fields for which stats are required. If this parameter is not specified in the request then stats of all fields supported by the asset type are provided in the response. Request Validation : If a requested field is not available for the requested asset type, then a validation exception will be thrown. | All possible values can be found in the metrics section. |
| granularity        | O        | Default Value is LIFETIME. Granularity of the stats.                                                                                                                                                                                                                                                                                         | DAY, TOTAL, LIFETIME.                                    |
| startTime          | O        | Start time of the stats. Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 Start time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                            |                                                          |
| endTime            | O        | End time of the stats Required if granularity is not LIFETIME Input format : yyyy-mm-ddT00:00:00 Request Validation : String Should be in UTC yyyy-mm-ddT00:00:00 End time must be within the past 90 days. end\_time - start\_time should be greater than 0                                                                                 |                                                          |

> **Note:** `profile_id` (previously a required path segment) is **deprecated** in favor of `brand_profile_id`. It is retained only for backward compatibility with the deprecated path above.

**Not found responses**

This endpoint returns `404` (`RESOURCE_NOT_FOUND`) in two distinct cases, distinguished by `debug_message`:

* `No snap was found for the provided snap id` — the Snap id does not exist.
* `No public profile is associated with the snap's creator` — the Snap exists, but its creator has no associated public profile (e.g. deleted or unlinked).

**Example**

```sh
curl "https://businessapi.snapchat.com/v1/snaps/{id}/stats" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```json
{
  "request_id": "4a7f9b8c-1234-5678-abcd-9876543210ef",
  "request_status": "SUCCESS",
  "granularity": "LIFETIME",
  "assets": [
    {
      "sub_request_status": "SUCCESS",
      "asset_type": "SNAP",
      "asset_id": "-Zz9YxRvQwU3aBmTpL2HcYgAAgYWNobmdiZG10AZdaZUW6AZdaZUCoAAAAAA",
      "timeseries": [
        {
          "end_time": "2025-09-19T21:19:51.205Z",
          "fields": [
            {
              "field": {
                "fieldName": "SAVED_STORY_FAVORITES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "3"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SPOTLIGHT_FAVORITES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "12"
                }
              ]
            },
            {
              "field": {
                "fieldName": "STORY_FAVORITES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "95"
                }
              ]
            },
            {
              "field": {
                "fieldName": "VIEWS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "25841"
                }
              ]
            },
            {
              "field": {
                "fieldName": "UNIQUE_SESSIONS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "21345"
                }
              ]
            },
            {
              "field": {
                "fieldName": "VIEWERS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "22901"
                }
              ]
            },
            {
              "field": {
                "fieldName": "REPLIES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "17"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SCREENSHOTS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "24"
                }
              ]
            },
            {
              "field": {
                "fieldName": "UNIQUE_SCREENSHOTS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "19"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SWIPE_UPS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "980"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SWIPE_DOWNS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "5102"
                }
              ]
            },
            {
              "field": {
                "fieldName": "INTERACTIONS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "23547"
                }
              ]
            },
            {
              "field": {
                "fieldName": "AVG_VIEW_TIME_MILLIS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "3987"
                }
              ]
            },
            {
              "field": {
                "fieldName": "VIEW_TIME_MILLIS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "78123456"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SHARES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "5"
                }
              ]
            },
            {
              "field": {
                "fieldName": "TAP_FORWARD"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "15678"
                }
              ]
            },
            {
              "field": {
                "fieldName": "TAP_BACK"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "1350"
                }
              ]
            },
            {
              "field": {
                "fieldName": "LONG_IMPRESSIONS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "7"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SNAP_PAID_VIEWS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "35001234"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SNAP_PAID_UNIQUES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "14509876"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SNAP_COMBINED_VIEWS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "35027075"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SNAP_COMBINED_UNIQUES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "14532789"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SAVED_STORY_SNAP_PAID_VIEWS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "0"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SAVED_STORY_SNAP_PAID_UNIQUES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "0"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SAVED_STORY_SNAP_COMBINED_VIEWS"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "2"
                }
              ]
            },
            {
              "field": {
                "fieldName": "SAVED_STORY_SNAP_COMBINED_UNIQUES"
              },
              "stats": [
                {
                  "dimensionBreakdown": "DEFAULT",
                  "value": "2"
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "paging": {}
}
```

## Earnings

This endpoint retrieves a creator's daily earnings for a profile over a date range. Each row is one day's earning from one source. The date range selects earnings by the UTC day they were recorded, so a row's `earned_date` can be earlier than `start_date`. The creator who owns the profile can read its earnings through an access token issued on the creator's behalf. A user with the Manager role on the profile, or with the Admin role on the organization that owns the profile, can also read them. Other callers receive a permission error.

**HTTP Request**

GET

```sh
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/earnings
```

**Parameters**

| Field name  | Required | Description                                                                                                                                                                                               | Possible Values |
| ----------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| profile\_id | R        | The profile whose earnings to read. This is provided in the URL.                                                                                                                                          |                 |
| start\_date | R        | First UTC day on which earnings were recorded to include. Input format: yyyy-mm-dd                                                                                                                        |                 |
| end\_date   | R        | Last UTC day on which earnings were recorded to include. Input format: yyyy-mm-dd. Must not be before start\_date. The range may span at most 92 days; a wider range is rejected with a validation error. |                 |
| limit       | O        | Maximum number of rows per page. Defaults to 100; values above 1000 are reduced to 1000.                                                                                                                  |                 |
| cursor      | O        | Fetches the next page of earnings. Its value is the next\_page\_id received in the previous response.                                                                                                     |                 |

**HTTP Response**

| Name             | Description                                                                                                                                                                                                                        | Possible Values                   |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| request\_id      | A UUID to identify this request.                                                                                                                                                                                                   |                                   |
| request\_status  |                                                                                                                                                                                                                                    | SUCCESS / ERROR                   |
| earnings         | List of earnings. Each entry is one day's earning from one source.                                                                                                                                                                 | Refer to the earnings table below |
| data\_through    | The most recent UTC day (yyyy-mm-dd) with recorded earnings in the range, or end\_date when there are none. Earnings for later days may still be recorded, so a short result after this date does not mean there were no earnings. |                                   |
| paging           | Information about the next page of response. If there is a next page available then this object will contain the next\_page\_id and the next\_link fields.                                                                         |                                   |
| error\_code      | If an error occurs then an error code will be present in this field.                                                                                                                                                               |                                   |
| debug\_message   | An error message in case an error occurs.                                                                                                                                                                                          |                                   |
| display\_message | A user-facing error message in case an error occurs.                                                                                                                                                                               |                                   |

**Earnings**

| Name                | Description                                                                                                                                    | Possible Values                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| earned\_date        | UTC day the earning is attributed to, yyyy-mm-dd.                                                                                              |                                                                                 |
| amount\_usd\_millis | Earning amount in thousandths of a US dollar; 125000 is $125.00. This is the amount earned, not the amount paid out.                           |                                                                                 |
| currency            | ISO 4217 currency code.                                                                                                                        | USD                                                                             |
| state               | Lifecycle state of the earning. More states may be added; handle values not listed here.                                                       | PENDING, AVAILABLE, FORFEITED                                                   |
| source              | Where the earning came from. A source without a specific value is reported as OTHER. More sources may be added; handle values not listed here. | STORY, SPOTLIGHT, GIFTING, INCENTIVE, FAN\_PASS, SNAP\_BOOST, LENS\_FUND, OTHER |

**Example**

```sh
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/earnings?start_date=2026-06-01&end_date=2026-06-07&limit=2" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```json
{
  "request_id": "5f1c2a8e-3b7d-4c11-9a2e-6d0f8b9e4c21",
  "request_status": "SUCCESS",
  "earnings": [
    {
      "earned_date": "2026-06-01",
      "amount_usd_millis": "125000",
      "currency": "USD",
      "state": "AVAILABLE",
      "source": "SPOTLIGHT"
    },
    {
      "earned_date": "2026-06-01",
      "amount_usd_millis": "40500",
      "currency": "USD",
      "state": "PENDING",
      "source": "STORY"
    }
  ],
  "data_through": "2026-06-06",
  "paging": {
    "next_page_id": "…",
    "next_link": "…"
  }
}
```

## Core Metrics

| Field Name                            | Is Public | Field Description                                                                                                                                                   |
| ------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| METRIC\_FIELD\_UNSET                  |           | Placeholder if the field is not set.                                                                                                                                |
| VIEWS                                 |           | Number of times an asset has been viewed                                                                                                                            |
| STORY\_FAVORITES                      |           | Number of times an asset has been liked                                                                                                                             |
| STORY\_VIEWS                          |           | Views for Story container                                                                                                                                           |
| STORY\_UNIQUES                        |           | Unique users who have viewed a story / snap within a story                                                                                                          |
| STORY\_VIEW\_TIME\_MILLIS             |           | Milliseconds a story & snap in story asset has been viewed                                                                                                          |
| STORY\_AVG\_VIEW\_TIME\_MILLIS        |           | calculated field: STORY\_VIEW\_TIME\_MILLIS / STORY\_UNIQUES                                                                                                        |
| STORY\_SUBSCRIBES                     |           | Number of subscribe events occurring on story asset                                                                                                                 |
| SAVED\_STORY\_FAVORITES               |           | Number of times an asset has been liked                                                                                                                             |
| SAVED\_STORY\_VIEWS                   |           | Views for Saved Stories                                                                                                                                             |
| SAVED\_STORY\_UNIQUES                 |           | Unique users who have viewed a saved story / snap within a saved story                                                                                              |
| SAVED\_STORY\_VIEW\_TIME\_MILLIS      |           | milliseconds a saved story has been viewed                                                                                                                          |
| SAVED\_STORY\_SUBSCRIBES              |           | Number of subscribe events occurring on a saved story                                                                                                               |
| SAVED\_STORY\_AVG\_VIEW\_TIME\_MILLIS |           | calculated field : SAVED\_STORY\_VIEW\_TIME\_MILLIS/SAVED\_STORY\_VIEWS                                                                                             |
| SPOTLIGHT\_AVG\_VIEW\_TIME\_MILLIS    |           | calculated field : SPOTLIGHT\_VIEW\_TIME\_MILLIS/SPOTLIGHT\_VIEWS                                                                                                   |
| SPOTLIGHT\_VIEWS                      | Y         | Views for Spotlight container                                                                                                                                       |
| SPOTLIGHT\_UNIQUES                    |           | Unique users who have viewed a spotlight asset                                                                                                                      |
| SPOTLIGHT\_VIEW\_TIME\_MILLIS         |           | Milliseconds a spotlight asset has been viewed                                                                                                                      |
| SPOTLIGHT\_SUBSCRIBES                 |           | Number of subscribe events occurring on spotlight asset                                                                                                             |
| LENS\_VIEWS                           |           | Views for lens                                                                                                                                                      |
| LENS\_UNIQUES                         |           | Unique users who have viewed a lens asset                                                                                                                           |
| LENS\_VIEW\_TIME\_MILLIS              |           | milliseconds a lens asset has been viewed                                                                                                                           |
| LENS\_SUBSCRIBES                      |           | Number of subscribe events occurring on lens asset                                                                                                                  |
| LENS\_AVG\_VIEW\_TIME\_MILLIS         |           | calculated field: LENS\_VIEW\_TIME\_MILLIS / LENS\_VIEWS                                                                                                            |
| UNIQUE\_SESSIONS                      |           | Number of unique sessions an asset has been engaged in                                                                                                              |
| VIEWERS                               |           | Number of unique users who have viewed an asset                                                                                                                     |
| REPLIES                               |           | Number of replies to a snap or story                                                                                                                                |
| SCREENSHOTS                           |           | Number of screenshots of a snap                                                                                                                                     |
| UNIQUE\_SCREENSHOTS                   |           | Number of users who have taken a screenshot of a snap                                                                                                               |
| SWIPE\_UPS                            |           | Number of swipe ups on an asset                                                                                                                                     |
| SWIPE\_DOWNS                          |           | Number of swipe downs on an asset                                                                                                                                   |
| INTERACTIONS                          |           | Number of times a user interacted with an asset. These include: tap forwards/backwards, swipe-away                                                                  |
| AVG\_VIEW\_TIME\_MILLIS               |           | \*\*calculated fields, not aggregation VIEW\_TIME\_MILLIS/VIEWS                                                                                                     |
| VIEW\_TIME\_MILLIS                    |           | milliseconds an asset has been viewed                                                                                                                               |
| SHARES                                |           | Number of times an asset has been shared                                                                                                                            |
| LENS\_PLAYS                           |           | number of plays on a lens                                                                                                                                           |
| PLAY\_TIME\_MILLIS                    |           | lens play time, only available for lens                                                                                                                             |
| SUBSCRIBES                            |           | Number of subscribe events                                                                                                                                          |
| UNSUBSCRIBES                          |           | Number of unsubscribe events                                                                                                                                        |
| FAVORITES                             |           | Number of times an asset has been favorited                                                                                                                         |
| SUBSCRIBERS\_GAINED                   |           | Incremental subscribers gained - only available at TOTAL & DAILY granularity- PLACEMENT LEVEL ONLY INSIGHTS ONLY AVAILABLE AT PROFILE/USER ENTITY                   |
| SUBSCRIBERS                           | Y         | Unique subscribers ONLY AVAILABLE AT PROFILE/USER ENTITY                                                                                                            |
| SCANS                                 |           | A Lens’s total scans by scanning its Snapcode, opening the Lens from Snapcode Scan History, or opening the Lens by tapping on its Lens link on their mobile device. |
| SOCIAL\_UNLOCKS                       |           | Number of Unlocks from social context card                                                                                                                          |
| LENS\_DAU\_OVER\_WAU                  |           | t\[0, 1)/t\[-7,0) (these are date ranges for lens uniques)                                                                                                          |
| LENS\_DAU\_OVER\_MAU                  |           | t\[0, 1)/t\[-28,0) (these are date ranges for lens uniques)                                                                                                         |
| TAP\_FORWARD                          |           | Number of times a user taps forward on an asset                                                                                                                     |
| TAP\_BACK                             |           | Number of times a user taps backward on an asset                                                                                                                    |
| LONG\_IMPRESSIONS                     |           | The total number of times a tile was viewed at least 1.2 seconds and viewed at least 25% of the tile on Snapchat within selected time range.                        |
| PRODUCT\_PLAYS                        |           | Number of times a user has played with a lens for a specific product variant                                                                                        |
| PRODUCT\_SWIPES                       |           | Number of times a user has swiped/click on a lens for a specific product variant                                                                                    |
| PRODUCT\_SHARES                       |           | Number of times a user has shared a lens for a specific product variant                                                                                             |
| PRODUCT\_PLAY\_TIME\_MILLIS           |           | Milliseconds a lens asset has been viewed                                                                                                                           |
| PRODUCT\_AVG\_PLAY\_TIME\_MILLIS      |           | calculated fields: PRODUCT\_PLAYTIME\_MILLIS/PRODUCT\_PLAYS                                                                                                         |
| CAMERA\_PLAY\_TIME\_MILLIS            |           | The total amount of time a Lens is used by Snap Camera users                                                                                                        |
| LENS\_SHARES                          |           | Number of times a lens has been shared                                                                                                                              |
| COMPLETES                             |           | Number of times an asset is finished (story complete, stories & saved stories)                                                                                      |
| LENS\_SUBSCRIBERS\_GAINED             |           | Incremental lens subscribers gained - only available at TOTAL & DAILY granularity- PLACEMENT LEVEL ONLY INSIGHTS ONLY AVAILABLE AT PROFILE/USER ENTITY              |
| LENS\_SUBSCRIBERS                     |           | Unique lens subscribers ONLY AVAILABLE AT PROFILE/USER ENTITY                                                                                                       |
| STORY\_SUBSCRIBERS\_GAINED            |           | Incremental story subscribers gained - only available at TOTAL & DAILY granularity- PLACEMENT LEVEL ONLY INSIGHTS ONLY AVAILABLE AT PROFILE/USER ENTITY             |
| STORY\_SUBSCRIBERS                    |           | Unique story subscribers ONLY AVAILABLE AT PROFILE/USER ENTITY                                                                                                      |
| PROFILE\_VIEWS                        |           | Number of views for a Profile                                                                                                                                       |
| SPOTLIGHT\_SCREENSHOTS                |           | Number of screenshots of a snap in spotlight                                                                                                                        |
| SPOTLIGHT\_FAVORITES                  |           | Number of times a spotlight has been favorited                                                                                                                      |
| SPOTLIGHT\_SHARES                     | Y         | Number of times a spotlight has been shared                                                                                                                         |
| SPOTLIGHT\_SUBSCRIBERS\_GAINED        |           | Incremental spotlight subscribers gained - only available at TOTAL & DAILY granularity - PLACEMENT LEVEL ONLY INSIGHTS                                              |

## Combined Metrics

| **Metric Name**                       | **Description**                                                                     |
| ------------------------------------- | ----------------------------------------------------------------------------------- |
| ADS\_SUBSCRIBES                       | Number of subscribe events resulting from SnapPromote Ads                           |
| PROFILE\_PAID\_VIEWS                  | Number of clicks to a profile on ads                                                |
| SNAP\_PAID\_VIEWS                     | The sum of paid impression for ads promoting the snaps within the Public Story      |
| SNAP\_PAID\_UNIQUES                   | The sum of paid uniques for ads promoting the snaps within the Public Story         |
| SNAP\_COMBINED\_VIEWS                 | The combined value of SNAP\_PAID\_VIEWS and SNAP\_VIEWS                             |
| SNAP\_COMBINED\_UNIQUES               | The combined value of SNAP\_PAID\_UNIQUES + STORY\_UNIQUES                          |
| SPOTLIGHT\_PAID\_VIEWS                | The sum of paid impression for ads promoting the snaps within the Spotlight         |
| SPOTLIGHT\_PAID\_UNIQUES              | The sum of paid uniques for ads promoting the snaps within the Spotlight            |
| SPOTLIGHT\_COMBINED\_VIEWS            | The combined value of SPOTLIGHT\_PAID\_VIEWS and SPOTLIGHT\_VIEWS                   |
| SPOTLIGHT\_COMBINED\_UNIQUES          | The combined value of SPOTLIGHT\_PAID\_UNIQUES and SPOTLIGHT\_UNIQUES               |
| SAVED\_STORY\_SNAP\_PAID\_VIEWS       | The sum of paid impression for ads promoting the snaps within the Saved Story       |
| SAVED\_STORY\_SNAP\_PAID\_UNIQUES     | The sum of paid uniques for ads promoting the snaps within the Saved Story          |
| SAVED\_STORY\_SNAP\_COMBINED\_VIEWS   | The combined value of SAVED\_STORY\_SNAP\_PAID\_VIEWS and SAVED\_STORY\_SNAP\_VIEWS |
| SAVED\_STORY\_SNAP\_COMBINED\_UNIQUES | The combined value of SAVED\_STORY\_SNAP\_PAID\_UNIQUES and SAVED\_STORY\_UNIQUES   |

## Metrics By Asset Type

| Field Name                            | PROFILE | STORY | SAVED\_STORY | SNAP | LENS | SPOTLIGHT |
| ------------------------------------- | ------- | ----- | ------------ | ---- | ---- | --------- |
| ADS\_SUBSCRIBES                       | X       |       |              |      |      |           |
| PROFILE\_PAID\_VIEWS                  | X       |       |              |      |      |           |
| VIEWS                                 | X       | X     | X            | X    | X    | X         |
| STORY\_FAVORITES                      | X       | X     |              |      |      |           |
| STORY\_VIEWS                          | X       | X     |              |      |      |           |
| STORY\_UNIQUES                        | X       | X     |              |      |      |           |
| STORY\_VIEW\_TIME\_MILLIS             | X       | X     |              |      |      |           |
| STORY\_AVG\_VIEW\_TIME\_MILLIS        | X       | X     |              |      |      |           |
| STORY\_SUBSCRIBES                     | X       | X     |              |      |      |           |
| SNAP\_PAID\_VIEWS                     | X       | X     |              | X    |      |           |
| SNAP\_PAID\_UNIQUES                   | X       | X     |              | X    |      |           |
| SNAP\_COMBINED\_VIEWS                 | X       | X     |              | X    |      |           |
| SNAP\_COMBINED\_UNIQUES               | X       | X     |              | X    |      |           |
| SAVED\_STORY\_FAVORITES               | X       |       | X            |      |      |           |
| SAVED\_STORY\_VIEWS                   | X       |       | X            |      |      |           |
| SAVED\_STORY\_UNIQUES                 | X       |       | X            |      |      |           |
| SAVED\_STORY\_VIEW\_TIME\_MILLIS      | X       |       | X            |      |      |           |
| SAVED\_STORY\_SUBSCRIBES              | X       |       | X            |      |      |           |
| SAVED\_STORY\_AVG\_VIEW\_TIME\_MILLIS | X       |       | X            |      |      |           |
| SAVED\_STORY\_SNAP\_PAID\_VIEWS       | X       |       | X            |      |      |           |
| SAVED\_STORY\_SNAP\_PAID\_UNIQUES     | X       |       | X            |      |      |           |
| SAVED\_STORY\_SNAP\_COMBINED\_VIEWS   | X       |       | X            |      |      |           |
| SAVED\_STORY\_SNAP\_COMBINED\_UNIQUES | X       |       | X            |      |      |           |
| SPOTLIGHT\_AVG\_VIEW\_TIME\_MILLIS    | X       |       |              |      |      | X         |
| SPOTLIGHT\_VIEWS                      | X       |       |              |      |      | X         |
| SPOTLIGHT\_UNIQUES                    | X       |       |              |      |      | X         |
| SPOTLIGHT\_VIEW\_TIME\_MILLIS         | X       |       |              |      |      | X         |
| SPOTLIGHT\_SUBSCRIBES                 | X       |       |              |      |      | X         |
| SPOTLIGHT\_PAID\_VIEWS                | X       |       |              |      |      | X         |
| SPOTLIGHT\_PAID\_UNIQUES              | X       |       |              |      |      | X         |
| SPOTLIGHT\_COMBINED\_VIEWS            | X       |       |              |      |      | X         |
| SPOTLIGHT\_COMBINED\_UNIQUES          | X       |       |              |      |      | X         |
| LENS\_VIEWS                           | X       |       |              |      | X    |           |
| LENS\_UNIQUES                         | X       |       |              |      | X    |           |
| LENS\_VIEW\_TIME\_MILLIS              | X       |       |              |      | X    |           |
| LENS\_SUBSCRIBES                      | X       |       |              |      | X    |           |
| LENS\_AVG\_VIEW\_TIME\_MILLIS         | X       |       |              |      | X    |           |
| UNIQUE\_SESSIONS                      | X       | X     | X            | X    | X    | X         |
| VIEWERS                               | X       | X     | X            | X    | X    | X         |
| REPLIES                               | X       | X     |              | X    |      | X         |
| SCREENSHOTS                           | X       |       |              | X    |      |           |
| UNIQUE\_SCREENSHOTS                   | X       |       |              | X    |      |           |
| SWIPE\_UPS                            | X       | X     | X            | X    | X    | X         |
| SWIPE\_DOWNS                          | X       | X     | X            | X    | X    | X         |
| INTERACTIONS                          | X       | X     | X            | X    | X    | X         |
| AVG\_VIEW\_TIME\_MILLIS               | X       | X     | X            | X    | X    | X         |
| VIEW\_TIME\_MILLIS                    | X       | X     | X            | X    | X    | X         |
| SHARES                                | X       | X     | X            | X    | X    | X         |
| LENS\_PLAYS                           | X       |       |              |      | X    |           |
| PLAY\_TIME\_MILLIS                    | X       |       |              |      | X    |           |
| SUBSCRIBES                            | X       |       |              |      |      |           |
| UNSUBSCRIBES                          | X       |       |              |      |      |           |
| FAVORITES                             | X       | X     | X            |      | X    |           |
| SUBSCRIBERS\_GAINED                   | X       |       |              |      |      |           |
| SUBSCRIBERS                           | X       |       |              |      |      |           |
| SCANS                                 | X       |       |              |      | X    |           |
| SOCIAL\_UNLOCKS                       | X       |       |              |      | X    |           |
| LENS\_DAU\_OVER\_WAU                  | X       |       |              |      | X    |           |
| LENS\_DAU\_OVER\_MAU                  | X       |       |              |      | X    |           |
| TAP\_FORWARD                          |         |       |              | X    |      |           |
| TAP\_BACK                             |         |       |              | X    |      |           |
| LONG\_IMPRESSIONS                     |         |       |              | X    |      |           |
| PRODUCT\_PLAYS                        |         |       |              |      | X    |           |
| PRODUCT\_SWIPES                       |         |       |              |      | X    |           |
| PRODUCT\_SHARES                       |         |       |              |      | X    |           |
| PRODUCT\_PLAY\_TIME\_MILLIS           |         |       |              |      | X    |           |
| PRODUCT\_AVG\_PLAY\_TIME\_MILLIS      |         |       |              |      | X    |           |
| CAMERA\_PLAY\_TIME\_MILLIS            |         |       |              |      | X    |           |
| LENS\_SHARES                          |         |       |              |      | X    |           |
| COMPLETES                             |         | X     | X            |      |      |           |
| LENS\_SUBSCRIBERS\_GAINED             | X       |       |              |      |      |           |
| LENS\_SUBSCRIBERS                     | X       |       |              |      |      |           |
| STORY\_SUBSCRIBERS\_GAINED            | X       |       |              |      |      |           |
| STORY\_SUBSCRIBERS                    | X       |       |              |      |      |           |
| PROFILE\_VIEWS                        | X       |       |              |      |      |           |
| SPOTLIGHT\_SCREENSHOTS                |         |       |              |      | X    | X         |
| SPOTLIGHT\_FAVORITES                  |         |       |              |      | X    | X         |
| SPOTLIGHT\_SHARES                     |         |       |              |      | X    | X         |
| SPOTLIGHT\_SUBSCRIBERS\_GAINED        |         |       |              |      | X    | X         |

## Metrics and Supported Granularities

The following table lists any metric not supported with a particular granularity.

| Granularity | Unsupported Metrics                                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DAY         |                                                                                                                                                        |
| TOTAL       | LENS\_DAU\_OVER\_WAU, LENS\_DAU\_OVER\_MAU                                                                                                             |
| LIFETIME    | SUBSCRIBERS\_GAINED, STORY\_SUBSCRIBERS\_GAINED, LENS\_SUBSCRIBERS\_GAINED, SPOTLIGHT\_SUBSCRIBERS\_GAINED, LENS\_DAU\_OVER\_WAU, LENS\_DAU\_OVER\_MAU |
