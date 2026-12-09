# Creator Discovery

In this section we go over the APIs that can be used for Creator Discovery.

## Public vs Authorized Endpoints[​**](#public-vs-authorized-endpoints "Copy to clipboard")

### Public Endpoints[​**](#public-endpoints "Copy to clipboard")

There are a set of Public Profile API endpoints that do not require profile owner authorization and are referred to as Public Endpoints in the documentation. You can use Public Profile API public endpoints to get basic metadata and stats about any Public Profile on Snapchat. Since public endpoints return information about any Public Profiles, they only return a subset of publicly available information. For additional metadata or statistics pertaining to Public Profiles, refer to the [Access Authorized Profile Data](#access-authorized-profile-data) section.

Public endpoints have the same patterns as the rest of the Marketing API endpoints but share a common public prefix, i.e., `/public/v1/[PLURAL_PARENT_ENTITY_NAME]`.

### Authorized Data Sharing[​**](#authorized-data-sharing "Copy to clipboard")

Partners can access authorized data about Creators (i.e., Public Profiles) in one of two ways:

1. Creator OAuth; or,
2. Creator opts-in to data sharing. If they opt in to sharing their insights publicly, API partners can access a subset of authorized endpoints for their profile without individual profile owner authorization.

More on the differences between Public and Authorized endpoints can be found [here](/marketing-api/Public-Profile-API/GetStarted.md#public-vs-authorized-endpoints).

## Get Creator Change Logs and Roster[​**](#get-creator-change-logs-and-roster "Copy to clipboard")

### List Creator Change Log and Roster Files[​**](#list-creator-change-log-and-roster-files "Copy to clipboard")

This endpoint serves two feeds of downloadable CSV files, selected with the `feed_type` parameter:

* **`INCREMENTAL`** (default) — change logs: each file contains the Profile IDs of eligible creators whose profile was created or modified, or who became eligible, since the previous file. Use this to keep an existing catalog current.
* **`FULL_SNAPSHOT`** — the complete roster of eligible creators as of the latest export, split across one or more file shards. Use this for an initial import or a periodic full re-sync; use `shard_count` to verify you received every shard. A shard may contain only the header row.

The response contains short-lived signed download urls for the files. Both feeds contain only creators — Person-category Public Profiles (emerging creators and Snap Stars) that are eligible for Creator Monetization opportunities; business profiles are not included. See [Categories & Tiers of Public Profiles](/marketing-api/Public-Profile-API/Introduction.md#categories--tiers-of-public-profiles). `FULL_SNAPSHOT` additionally requires that your application is approved for Creator Discovery; `INCREMENTAL` is available to all allowlisted Profile API partners as before.

**File Formats**

Files are UTF-8, comma-separated CSV with a header row. Values that contain a comma or a double quote are enclosed in double quotes, and a double quote inside a value is escaped by doubling it (`""`). The two feeds name the Profile ID column differently: `BusinessProfileId` in incremental files and `profile_id` in full-roster files.

Incremental files (`INCREMENTAL`):

| Column            | Type          | Always populated | Description                                                                                                              |
| ----------------- | ------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------ |
| BusinessProfileId | String (UUID) | Yes              | Profile ID of an eligible creator whose profile was created or modified, or who became eligible, since the previous file |

Full-roster files (`FULL_SNAPSHOT`):

| Column          | Type              | Always populated | Description                                                                                                                                                                                  |
| --------------- | ----------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| profile\_id     | String (UUID)     | Yes              | The creator's Profile ID                                                                                                                                                                     |
| creator\_name   | String            | No; may be empty | The creator's display name                                                                                                                                                                   |
| creator\_handle | String            | No; may be empty | The creator's Snapchat username                                                                                                                                                              |
| eligible\_since | Date (YYYY-MM-DD) | Yes              | The first date the creator was observed as eligible. For creators who were already eligible when tracking began, this is the tracking start date rather than their original eligibility date |

**HTTP Request**

GET

```
https://businessapi.snapchat.com/public/v1/public_profiles/change_logs
```

**Parameters**

| Parameter            | Required | Description                                                                                             | Possible Values                                                        |
| -------------------- | -------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| feed\_type           | No       | Which feed to return. Defaults to INCREMENTAL                                                           | INCREMENTAL, FULL\_SNAPSHOT                                            |
| start\_at\_timestamp | No       | Only return change logs generated on or after this time. Ignored when feed\_type is FULL\_SNAPSHOT      | Timestamp, e.g. 2024-04-09T00:00:00Z                                   |
| limit                | No       | The number of change logs to return per page, default is 100. Ignored when feed\_type is FULL\_SNAPSHOT | Integer greater than 0                                                 |
| cursor               | No       | Encoded cursor for the next page. Ignored when feed\_type is FULL\_SNAPSHOT                             | Use the next\_page\_id provided in the response to fetch the next page |

**HTTP Response**

| Field           | Description                                          | Possible Values         |
| --------------- | ---------------------------------------------------- | ----------------------- |
| request\_id     | UUID of the request                                  | UUID                    |
| request\_status | String to indicate the request status                | SUCCESS, ERROR, PARTIAL |
| change\_logs    | List of sub responses which contains change log URLs |                         |

**Change Logs**

| Field                | Description                           | Possible Values         |
| -------------------- | ------------------------------------- | ----------------------- |
| sub\_request\_status | String to indicate the request status | SUCCESS, ERROR, PARTIAL |
| change\_log          | The change log file (see below)       |                         |

**Change Log**

| Field        | Description                                                                                                                                | Possible Values |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| url          | Signed download url for the file. Expires after 1 hour and is re-signed on every request, so it does not identify the file across requests | URL             |
| filename     | Stable identity of the file — use this to de-duplicate files across requests                                                               | String          |
| exported\_at | Time of the export run that produced this file. Files sharing an exported\_at belong to the same export                                    | Timestamp       |
| shard\_index | Zero-based position of this file within its export                                                                                         | Integer         |
| shard\_count | Total number of files in this export, so you can verify you received the complete set. Only populated for FULL\_SNAPSHOT                   | Integer         |
| size\_bytes  | File size in bytes — compare with the bytes you downloaded to detect truncated transfers                                                   | Integer         |

**Example**

```
curl --request GET "https://businessapi.snapchat.com/public/v1/public_profiles/change_logs?start_at_timestamp=2024-04-09T00:00:00Z" \
--header "Authorization: Bearer <ACCESS_TOKEN>"
```

To fetch the complete roster instead:

```
curl --request GET "https://businessapi.snapchat.com/public/v1/public_profiles/change_logs?feed_type=FULL_SNAPSHOT" \
--header "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "3678e260-32f3-4f73-8bfe-d3066c97b74d",
  "request_status": "SUCCESS",
  "change_logs": [
    {
      "sub_request_status": "SUCCESS",
      "change_log": {
        "url": "https://storage.googleapis.com/creator-monetization-roster-exports/delta/export_1789086063589_000000000000.csv?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=business-api%40adsapisc.iam.gserviceaccount.com%2F20240409%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20240409T201318Z&X-Goog-Expires=3600&X-Goog-SignedHeaders=host&X-Goog-Signature=...",
        "filename": "export_1789086063589_000000000000.csv",
        "exported_at": "2026-09-10T00:21:03Z",
        "shard_index": 0,
        "size_bytes": 726439
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "change_log": {
        "url": "https://storage.googleapis.com/creator-monetization-roster-exports/delta/export_1789172463589_000000000000.csv?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=business-api%40adsapisc.iam.gserviceaccount.com%2F20240409%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20240409T201318Z&X-Goog-Expires=3600&X-Goog-SignedHeaders=host&X-Goog-Signature=...",
        "filename": "export_1789172463589_000000000000.csv",
        "exported_at": "2026-09-11T00:21:03Z",
        "shard_index": 0,
        "size_bytes": 412087
      }
    }
  ]
}
```

## Discover Creators[​**](#discover-creators "Copy to clipboard")

Use this endpoint to search for Creators based on follower count, spotlight video views, country and other filters. Note: The results are sorted by follower count if the request specifies filters but no "query".

**HTTP Request**

GET

```
https://businessapi.snapchat.com/public/v1/public_profiles/discover
```

New filters available as of June 5 2026 :

* `snap_stars_only`
* `has_paid_partnership_experience`
* `audience_gender`
* `audience_countries`
* `share_insights`
* `share_expired_stories`

See the definitions of these filters in the parameters section below

The `can_share_data` filter has been deprecated in favor of more granular filters :

* `share_insights`
* `share_expired_stories`

Please use these filters instead.

The `share_authorized_data_with_api_partners` response field is deprecated in favor of more granular fields :

* `share_insights`
* `share_expired_stories`

The `spotlight_views` count is no longer provided in the response for each creator

The following parameters have been deprecated:

* `country_code`
* `subcategory`

Future API versions may not support these filters. Please use `creator_l_90_country_codes` and `creator_categories`, respectively, instead.

**Parameters**

| Parameter                          | Required | Description                                                                                                                                                                                                                                                                                                   | Possible Values                                                                                                                                                                                                       |
| ---------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| limit                              | No       | The number of results to return per page. Default is 100.                                                                                                                                                                                                                                                     | Integers that is bigger than 0                                                                                                                                                                                        |
| cursor                             | No       | Pagination is cursor-based. Cursors are encoded strings — do not parse or modify them. A cursor is only valid for the original query parameters (changing the query or filters invalidates it), and the total result set is limited to 5,000 creators.                                                        | Use the next\_page\_id provided in the response to fetch the next page                                                                                                                                                |
| creator\_l\_90\_country\_codes     | No       | The creatorʼs country code(s). If provided, then only creators from these countries will be included in the response.                                                                                                                                                                                         | Values should be ISO 3166-1 alpha-2 country codes. Examples: US, FR, SA. If including multiple countries, repeat the parameter, e.g., creator\_l\_90\_country\_codes=US\&creator\_l\_90\_country\_codes=FR            |
| creator\_categories                | No       | The subcategory the creator selected on their profile. If provided, then only creators with one of these subcategories will be returned.                                                                                                                                                                      | See [Subcategory Values](#subcategory-values). If including multiple subcategories, repeat the parameter, e.g., creator\_categories=SUBCATEGORY\_V3\_ARTIST\&creator\_categories=SUBCATEGORY\_V3\_HEALTH\_BEAUTY      |
| min\_followers                     | No       | The minimum number of followers a creator should have to be included in the results                                                                                                                                                                                                                           | Should be a positive number                                                                                                                                                                                           |
| max\_followers                     | No       | The maximum number of followers a creator should have to be included in the response. Creators with more than max\_followers will not be included in the response.                                                                                                                                            | Should be a positive number, greater than min\_followers                                                                                                                                                              |
| min\_spotlight\_views              | No       | Search creators with at least min\_spotlight\_views. Only includes the views received in the last 24 hours.                                                                                                                                                                                                   | Should be a positive number                                                                                                                                                                                           |
| max\_spotlight\_views              | No       | Search creators with at most max\_spotlight\_views. Only includes the views received in the last 24 hours.                                                                                                                                                                                                    | Should be a positive number greater than min\_spotlight\_views                                                                                                                                                        |
| share\_insights                    | No       | Set this to true if you want the response to only include creators who have opted to share their stats.                                                                                                                                                                                                       | Only one possible value: true                                                                                                                                                                                         |
| share\_expired\_stories            | No       | Set this to true if you want the response to only include creators who have opted to share their expired story snaps.                                                                                                                                                                                         | Only one possible value: true                                                                                                                                                                                         |
| snap\_stars\_only                  | No       | Set this to true if you want the response to only include creators who are snap stars.                                                                                                                                                                                                                        | Only one possible value: true                                                                                                                                                                                         |
| has\_paid\_partnership\_experience | No       | Set this to true if you want the response to only include creators who done a paid partnership with a brand in the past 1 year.                                                                                                                                                                               | Only one possible value: true                                                                                                                                                                                         |
| audience\_gender                   | No       | Set this if you want the response to only include creators whos majority audience is of the specified gender.                                                                                                                                                                                                 | Should be GENDER\_MALE or GENDER\_FEMALE.                                                                                                                                                                             |
| audience\_countries                | No       | Set this if you want the response to only include creators who have atleast 30% audience from the specified countries                                                                                                                                                                                         | Values should be ISO 3166-1 alpha-2 country codes. Examples: US, FR, SA. If including multiple countries, repeat the parameter, e.g., audience\_countries=US\&audience\_countries=FR                                  |
| query                              | No       | Does a keyword search on the creator’s metadata and content.                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                       |
| creator\_industries                | No       | Industries Snap associates with the creator based on their recent public content. A creator may be associated with several industries. If provided, then only creators associated with at least one of these industries will be returned. This is a filter only; industries are not returned in the response. | See [Industry Values](#industry-values). If including multiple industries, repeat the parameter, e.g., creator\_industries=INDUSTRY\_CPG\_BEAUTY\&creator\_industries=INDUSTRY\_RETAIL\_BEAUTY\_AND\_PERSONAL\_CARE   |
| brand\_partnership\_industries     | No       | If provided, then only creators who have published paid partnership content in at least one of these industries will be returned. This is a filter only; industries are not returned in the response.                                                                                                         | See [Industry Values](#industry-values). If including multiple industries, repeat the parameter, e.g., brand\_partnership\_industries=INDUSTRY\_CPG\_BEAUTY\&brand\_partnership\_industries=INDUSTRY\_RETAIL\_APPAREL |

* Parameters that accept multiple values must be repeated, e.g., `creator_l_90_country_codes=SA&creator_l_90_country_codes=AE`. Comma-separated values (e.g., `creator_l_90_country_codes=SA,AE`) are rejected with a validation error.
* `creator_categories`, `creator_industries` and `brand_partnership_industries` accept only the enum values listed below. Display labels such as `Beauty & Personal Care` are not accepted and return a validation error. To search for topics that have no dedicated value (for example, makeup or skincare), use `query`, optionally combined with these filters.
* Filters are combined: only creators matching all provided filters are returned.

**HTTP Response**

| Field                                        | Description                                                         | Possible Values                                                                                          |
| -------------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| request\_id                                  | UUID of the request.                                                | UUID                                                                                                     |
| request\_status                              | Status of the request.                                              | SUCCESS, ERROR, PARTIAL                                                                                  |
| public\_profiles                             | Array of public profile objects containing details of the creators. |                                                                                                          |
| sub\_request\_status                         | String to indicate the request status                               | SUCCESS, ERROR, PARTIAL                                                                                  |
| display\_name                                | Display name of the creator.                                        | String containing the name of the creator                                                                |
| subcategory                                  | The subcategory the creator selected on their profile.              | See [Subcategory Values](#subcategory-values)                                                            |
| logo\_urls                                   | Object containing URLs to various logos.                            | Array of URL Strings e.g., `{"original_logo_url": "https://cf-st.sc-cdn.net/d/…"}`                       |
| l\_90\_country\_code                         | Country code of the creator.                                        | ISO 3166-1 alpha-2 codes, e.g., "US"                                                                     |
| snap\_user\_name                             | Snapchat username of the creator.                                   | String containing the username of the creator                                                            |
| subscriber\_count                            | Number of subscribers the creator has.                              | Number of subscribers                                                                                    |
| share\_authorized\_data\_with\_api\_partners | \[deprecated].                                                      | true. field will not be present if it is false.                                                          |
| share\_insights                              | true, if creator has opted to share their content's metrics         | true. field will not be present in response if creator has not opted in                                  |
| share\_expired\_stories                      | true, if creator has opted to share their expired story snaps       | true. field will not be present in response if creator has not opted in                                  |
| description                                  | an optional description set by the creator on their profile         | String containing the description                                                                        |
| category                                     | an optional category set by the creator on their profile            | CATEGORY\_V3\_UNKNOWN, CATEGORY\_V3\_BUSINESS\_GROUP, CATEGORY\_V3\_PEOPLE, CATEGORY\_V3\_PRODUCT\_BRAND |
| email                                        | an optional email provided by the creator on their profile          | String                                                                                                   |
| website                                      | an optional website url provided by the creator on their profile    | String                                                                                                   |

**Example**

```
curl "https://businessapi.snapchat.com/public/v1/public_profiles/discover?limit=2&creator_l_90_country_codes=US&min_followers=100&min_spotlight_views=100"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
 "request_id": "8e4c6de0-de92-4d95-bf58-dae51f16edd7",
 "request_status": "SUCCESS",
 "public_profiles": [
  {
   "sub_request_status": "SUCCESS",
   "public_profile": {
    "id": "62d2298b-...",
    "display_name": "hugo",
    "description": "description",
    "category": "CATEGORY_V3_UNKNOWN",
    "subcategory": "SUBCATEGORY_V3_UNKNOWN",
    "email": "email@gmail.com",
    "website": "https://website.ai",
    "logo_urls": {
      "original_logo_url": ""
    },
    "snap_user_name": "alitestaccount",
    "subscriber_count": "210",
    "l_90_country_code": "US",
    "share_insights": true,
    "share_expired_stories": true
   }
  },
  …
 ],
 "paging": {
  "next_page_id": "…",
  "next_link": "https://businessapi.snapchat.com/public/v1/public_profiles/discover…"
 }
}
```

Show more▼

### Subcategory Values[​**](#subcategory-values "Copy to clipboard")

Values accepted by `creator_categories` and returned in the `subcategory` response field. The subcategory is selected by the creator on their profile, so it reflects how the creator describes themselves.

* `SUBCATEGORY_V3_BUSINESS`
* `SUBCATEGORY_V3_CHARITY_CAUSE`
* `SUBCATEGORY_V3_COLLEGE_UNIVERSITY`
* `SUBCATEGORY_V3_COMMUNITY_ORG`
* `SUBCATEGORY_V3_COMPANY_ENTERPRISE`
* `SUBCATEGORY_V3_GOVERNMENT_ORG`
* `SUBCATEGORY_V3_GROUP`
* `SUBCATEGORY_V3_INTERNET_COMPANY`
* `SUBCATEGORY_V3_MEDIA_NEWS_COMPANY`
* `SUBCATEGORY_V3_NONPROFIT_ORG`
* `SUBCATEGORY_V3_POLITICAL_ORG`
* `SUBCATEGORY_V3_RELIGIOUS_ORG`
* `SUBCATEGORY_V3_RESTAURANT_CHAIN`
* `SUBCATEGORY_V3_RETAIL_COMPANY`
* `SUBCATEGORY_V3_SPORTS_LEAGUE`
* `SUBCATEGORY_V3_SPORTS_TEAM`
* `SUBCATEGORY_V3_RECORD_LABEL`
* `SUBCATEGORY_V3_ACTOR`
* `SUBCATEGORY_V3_ARTIST`
* `SUBCATEGORY_V3_ATHLETE`
* `SUBCATEGORY_V3_COACH`
* `SUBCATEGORY_V3_COMEDIAN`
* `SUBCATEGORY_V3_CREATOR`
* `SUBCATEGORY_V3_DANCER`
* `SUBCATEGORY_V3_ENTREPRENEUR`
* `SUBCATEGORY_V3_FASHION_MODEL`
* `SUBCATEGORY_V3_FILM_DIRECTOR`
* `SUBCATEGORY_V3_FILM_TV_PERSONALITY`
* `SUBCATEGORY_V3_FITNESS_PRO`
* `SUBCATEGORY_V3_FOOD_PRO`
* `SUBCATEGORY_V3_GOVERNMENT_OFFICIAL`
* `SUBCATEGORY_V3_JOURNALIST`
* `SUBCATEGORY_V3_LENS_CREATOR`
* `SUBCATEGORY_V3_LIFESTYLE_INFLUENCER`
* `SUBCATEGORY_V3_MOTIVATIONAL_SPEAKER`
* `SUBCATEGORY_V3_MOVIE_CHARACTER`
* `SUBCATEGORY_V3_MUSICIAN_BAND`
* `SUBCATEGORY_V3_NEWS_PERSONALITY`
* `SUBCATEGORY_V3_PERSON`
* `SUBCATEGORY_V3_PHOTOGRAPHER`
* `SUBCATEGORY_V3_POLITICAL_CANDIDATE`
* `SUBCATEGORY_V3_POLITICIAN`
* `SUBCATEGORY_V3_PRODUCER`
* `SUBCATEGORY_V3_PROFESSIONAL_GAMER`
* `SUBCATEGORY_V3_PUBLIC_FIGURE`
* `SUBCATEGORY_V3_SCIENTIST`
* `SUBCATEGORY_V3_SPORTS_PERSONALITY`
* `SUBCATEGORY_V3_TRAVELER`
* `SUBCATEGORY_V3_VIDEO_GAME_CREATOR`
* `SUBCATEGORY_V3_VLOGGER_BLOGGER`
* `SUBCATEGORY_V3_WRITER`
* `SUBCATEGORY_V3_APPAREL_FASHION`
* `SUBCATEGORY_V3_BRAND`
* `SUBCATEGORY_V3_PRODUCT`
* `SUBCATEGORY_V3_FILM_TV`
* `SUBCATEGORY_V3_HEALTH_BEAUTY`
* `SUBCATEGORY_V3_PUBLISHER`
* `SUBCATEGORY_V3_SERVICE`
* `SUBCATEGORY_V3_SHOW`
* `SUBCATEGORY_V3_VIDEO_GAME`
* `SUBCATEGORY_V3_MUSIC_FESTIVAL`

### Industry Values[​**](#industry-values "Copy to clipboard")

Values accepted by `creator_industries` and `brand_partnership_industries`.

* `INDUSTRY_AFFILIATE_MARKETING`
* `INDUSTRY_AGENCY`
* `INDUSTRY_AUTO_LUXURY`
* `INDUSTRY_AUTO_MAINSTREAM`
* `INDUSTRY_AUTO_SERVICES`
* `INDUSTRY_BUSINESS_SERVICES_CLEANING_SERVICES`
* `INDUSTRY_BUSINESS_SERVICES_PROFESSIONAL_SERVICES`
* `INDUSTRY_BUSINESS_SERVICES_REAL_ESTATE`
* `INDUSTRY_BUSINESS_SERVICES_SOFTWARE`
* `INDUSTRY_BUSINESS_SERVICES_UTILITIES`
* `INDUSTRY_CPG_ALCBEV`
* `INDUSTRY_CPG_BEAUTY`
* `INDUSTRY_CPG_BEVERAGE`
* `INDUSTRY_CPG_CANDY_AND_CONFECTIONERY`
* `INDUSTRY_CPG_FOOD`
* `INDUSTRY_CPG_HOME`
* `INDUSTRY_CPG_PANTRY`
* `INDUSTRY_CPG_PERSONAL_CARE`
* `INDUSTRY_CPG_PET_CARE`
* `INDUSTRY_EDUCATION_ONLINE_EDUCATION_AND_SERVICES`
* `INDUSTRY_EDUCATION_PRIVATE_SCHOOLS`
* `INDUSTRY_EDUCATION_PUBLIC_SCHOOLS`
* `INDUSTRY_EDUCATION_SPECIALTY_SCHOOLS`
* `INDUSTRY_ENERGY_AND_INDUSTRIAL_GOODS_GAS_AND_OIL`
* `INDUSTRY_ENERGY_AND_INDUSTRIAL_GOODS_GOODS_AND_MANUFACTURING`
* `INDUSTRY_ENERGY_AND_INDUSTRIAL_GOODS_RENEWABLE`
* `INDUSTRY_ENTERTAINMENT_EXHIBITORS`
* `INDUSTRY_ENTERTAINMENT_MUSIC`
* `INDUSTRY_ENTERTAINMENT_SPORTS`
* `INDUSTRY_ENTERTAINMENT_STREAMING`
* `INDUSTRY_ENTERTAINMENT_TV_AND_HOME_ENTERTAINMENT`
* `INDUSTRY_ENTERTAINMENT_THEATRICAL`
* `INDUSTRY_FINANCIAL_SERVICES_FINTECH`
* `INDUSTRY_FINANCIAL_SERVICES_INSURANCE`
* `INDUSTRY_FINANCIAL_SERVICES_RETAIL_BANKING`
* `INDUSTRY_FINANCIAL_SERVICES_TAX`
* `INDUSTRY_FINANCIAL_SERVICES_WEALTH_AND_INVESTMENTS`
* `INDUSTRY_GAMING_BLOCKCHAIN`
* `INDUSTRY_GAMING_CONSOLE_GAMES`
* `INDUSTRY_GAMING_HARDWARE`
* `INDUSTRY_GAMING_MOBILE`
* `INDUSTRY_GAMING_MULTI_PLATFORM`
* `INDUSTRY_GAMING_PC_GAMES_AND_SOFTWARE`
* `INDUSTRY_GAMING_REAL_MONEY`
* `INDUSTRY_GAMING_SERVICES`
* `INDUSTRY_GAMING_ESPORTS`
* `INDUSTRY_GOVERNMENT_GOVERNMENT_AGENCY`
* `INDUSTRY_GOVERNMENT_POLITICAL`
* `INDUSTRY_HEALTH_AND_WELLNESS_CANNABIS_CBD`
* `INDUSTRY_HEALTH_AND_WELLNESS_FITNESS`
* `INDUSTRY_HEALTH_AND_WELLNESS_OTC`
* `INDUSTRY_HEALTH_AND_WELLNESS_PHARMA`
* `INDUSTRY_HEALTH_AND_WELLNESS_SERVICES`
* `INDUSTRY_HEALTH_AND_WELLNESS_SUPPLEMENTS`
* `INDUSTRY_MEDIA_DIGITAL`
* `INDUSTRY_MEDIA_ONLINE_DATING`
* `INDUSTRY_MEDIA_PUBLISHERS`
* `INDUSTRY_MEDIA_SOCIAL`
* `INDUSTRY_MEDIA_TRADITIONAL`
* `INDUSTRY_NON_PROFIT_SOCIAL_CAUSE`
* `INDUSTRY_NON_PROFIT_TRADE_GROUPS`
* `INDUSTRY_ON_DEMAND_ALCOHOL`
* `INDUSTRY_ON_DEMAND_CONSUMER_SERVICES`
* `INDUSTRY_ON_DEMAND_FOOD_DELIVERY`
* `INDUSTRY_ON_DEMAND_MEAL_KITS_PREPARED_MEALS`
* `INDUSTRY_ON_DEMAND_RIDE_HAILING`
* `INDUSTRY_ON_DEMAND_TICKETING`
* `INDUSTRY_ON_DEMAND_TRANSPORT_SHARING`
* `INDUSTRY_ON_DEMAND_TRAVEL_AND_HOME_SHARE`
* `INDUSTRY_RESTAURANTS_FULL_SERVICE_CASUAL`
* `INDUSTRY_RESTAURANTS_QUICK_SERVICE`
* `INDUSTRY_RETAIL_APPAREL`
* `INDUSTRY_RETAIL_BABY_AND_CHILDREN`
* `INDUSTRY_RETAIL_BEAUTY_AND_PERSONAL_CARE`
* `INDUSTRY_RETAIL_BOOKS`
* `INDUSTRY_RETAIL_CARD_GIFT_AND_BOOK`
* `INDUSTRY_RETAIL_DEPARTMENT_STORE`
* `INDUSTRY_RETAIL_DISCOUNT_AND_WAREHOUSE`
* `INDUSTRY_RETAIL_DRUGSTORE_AND_PHARMACY`
* `INDUSTRY_RETAIL_GROCERY_AND_SUPERMARKET`
* `INDUSTRY_RETAIL_HOME`
* `INDUSTRY_RETAIL_MEDIA_NETWORK`
* `INDUSTRY_RETAIL_ONLINE_MARKETPLACE`
* `INDUSTRY_RETAIL_PET`
* `INDUSTRY_RETAIL_SPECIALTY_RETAILER`
* `INDUSTRY_RETAIL_SPORTING_GOODS`
* `INDUSTRY_RETAIL_SUBSCRIPTION`
* `INDUSTRY_RETAIL_TOY_STORES`
* `INDUSTRY_TECH_APPLICATIONS`
* `INDUSTRY_TECH_DESKTOP_SOFTWARE`
* `INDUSTRY_TECH_HARDWARE_AND_DEVICES`
* `INDUSTRY_TELECOMMUNICATIONS_FIXED_LINE`
* `INDUSTRY_TELECOMMUNICATIONS_INTEGRATED_OPERATOR`
* `INDUSTRY_TELECOMMUNICATIONS_MVNO`
* `INDUSTRY_TELECOMMUNICATIONS_WIRELESS`
* `INDUSTRY_TRAVEL_AND_TOURISM_ATTRACTIONS`
* `INDUSTRY_TRAVEL_AND_TOURISM_AVIATION`
* `INDUSTRY_TRAVEL_AND_TOURISM_CAR_BUS_AND_TRAIN`
* `INDUSTRY_TRAVEL_AND_TOURISM_CRUISES`
* `INDUSTRY_TRAVEL_AND_TOURISM_HOTELS_AND_RESORTS`
* `INDUSTRY_TRAVEL_AND_TOURISM_OTA`
* `INDUSTRY_TRAVEL_AND_TOURISM_RESEARCH_AND_TOURISM_BOARDS`

## Search[​**](#search "Copy to clipboard")

### Search For Profiles[​**](#search-for-profiles "Copy to clipboard")

This endpoint returns a list of public profiles that match the search criteria.

`query` is a text search, not an exact username lookup. By default the endpoint returns the profiles that rank highest for the query, so if the profile you want is not found, the response can contain a different profile with a similar name instead of an empty result. To look up a specific Creator, set `include_standard=true`, which returns only profiles whose Snap user name exactly matches `query` and also includes standard tier profiles. Either way, confirm that `snap_user_name` in the response equals the username you searched for before you use the profile.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/public/v1/public_profiles/search
```

**Parameters**

| Parameter         | Required | Default                | Description                                                                                                         |
| ----------------- | -------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| query             | R        |                        | The Snap user name or profile display name to search by                                                             |
| limit             | O        | 100                    | The maximum number of profiles to return. Pagination is not currently supported for this endpoint                   |
| category          | O        | CATEGORY\_BUSINESS     | The profile category; one of CATEGORY\_PERSON or CATEGORY\_BUSINESS                                                 |
| tier              | O        | TIER\_PUBLIC\_OFFICIAL | The profile tier; one of TIER\_PUBLIC or TIER\_PUBLIC\_OFFICIAL                                                     |
| include\_standard | O        | true, false (default)  | Boolean whether to include standard tier public profiles. When true, only exact Snap user name matches are returned |

If a Snap user name returns no results, or a different profile, in the search endpoint, it may belong to a standard tier profile. Try setting `include_standard=true`.

**HTTP Response**

| Field            | Description                                                       | Possible Values                           |   |   |
| ---------------- | ----------------------------------------------------------------- | ----------------------------------------- | - | - |
| request\_id      | UUID of the request                                               | UUID                                      |   |   |
| request\_status  | String to indicate the request status                             | SUCCESS, ERROR, PARTIAL                   |   |   |
| public\_profiles | List of sub responses which contains profiles                     | Refer to the public\_profiles table below |   |   |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                           |   |   |
| display\_message | Display information string if request\_status is ERROR or Partial |                                           |   |   |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                           |   |   |

**Public Profiles**

| Field                       | Description                                                     | Possible Values                                                                                                                    |   |   |
| --------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | - | - |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS, ERROR, PARTIAL                                                                                                            |   |   |
| public\_profile             | Profile metadata object                                         | Refer to Public Profile Entity, fields marked as Y in the Is Public column. Excluding share\_authorized\_data\_with\_api\_partners |   |   |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                                                                                                                                    |   |   |

**Example**

```
curl "https://businessapi.snapchat.com/public/v1/public_profiles/search?query=arbiz-test"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "ce0066a8-cdaa-4c1f-9537-4d85e0d5357f",
  "request_status": "SUCCESS",
  "public_profiles": [
    {
      "sub_request_status": "SUCCESS",
      "public_profile": {
        "id": "36b8655e-2523-410f-ab00-02061267c3b6",
        "display_name": "ARBIZ Test",
        "description": "ARBIZ, we've got the meats!",
        "category": "CATEGORY_V3_PEOPLE",
        "subcategory": "CATEGORY_V3_ARTIST",
        "email": "me@arbiz.com",
        "website": "https://arbiz.com",
        "logo_urls": {
          "original_logo_url": "https://cf-st.sc-cdn.net/d/FnezixeVnJNHDAR2ZycK1?bo=Eg0aABoAMgEESAJQGWAB&uc=25",
          "discover_feed_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRm5leml4ZVZuSk5IREFSMlp5Y0sxP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,72_FMjpeg",
          "mega_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRm5leml4ZVZuSk5IREFSMlp5Y0sxP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,90_FMjpeg",
          "manage_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRm5leml4ZVZuSk5IREFSMlp5Y0sxP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,640_FMjpeg"
        },
        "address_line_1": "123 Main Street",
        "locality": "Edmonds",
        "administrative_district_level_1": "WA",
        "postal_code": "98020",
        "country": "US",
        "snap_user_name": "arbiz-test",
        "profile_tier": "TIER_PUBLIC_OFFICIAL",
        "profile_type": "PUBLIC_PROFILE",
        "internal_profile_category": "PERSON",
        "subscriber_count": 4
      }
    }
  ]
}
```

Show more▼

## Metrics[​**](#metrics "Copy to clipboard")

Brands are leaning into smaller creators, who provide access to niche audiences at lower cost, creating a more rich and diverse ecosystem where more Creators can flourish. A key factor that Brands evaluate when searching for Creators to collaborate with is how engaged their audience is. Today, Creators do not necessarily need to have a large following.

**Snap Star Profile Avg. ER**

* Option 1 (using Followers/Subscribers as denominator) = Total Shares + Total Screenshots + Total Favorites + Total Swipe Ups + Total Story Replies / Total Followers
* Options 2 (using Views as the denominator) = Total Shares + Total Screenshots + Total Favorites + Total Swipe Ups + Total Story Replies / Total Views

**Stories ER**

* Option 1 (using Followers/Subscribers as denominator) = Total Shares + Total Screenshots + Total Favorites + Total Swipe Ups + Total Story Replies / Total Followers
* Option 2 (using Views as the denominator) = Total Shares + Total Screenshots + Total Swipe Ups + Total Story Replies / Total Views

**Snaps ER**

* Option 1 (using Followers/Subscribers as denominator) = Total Shares + Total Screenshots + Total Favorites + Total Swipe Ups + Total Story Replies / Total Followers
* Option 2 (using Views as the denominator) = Total Shares + Total Screenshots + Total Swipe Ups + Total Replies / Total Views

**Spotlights ER**

* Option 1 (using Followers/Subscribers as denominator) = Total Shares + Total Screenshots + Total Favorites / Total Followers
* Option 2 (using Views as the denominator) = Total Shares + Total Screenshots + Total Favorites / Total Views

**Lenses ER**

* Option 1 (using Followers/Subscribers as denominator) = Total Shares + Total Favorites / Total Followers
* Option 2 (using Views as the denominator) = Total Shares +Total Favorites / Total Views

## Get Publicly Available Profile Metadata[​**](#get-publicly-available-profile-metadata "Copy to clipboard")

### Get Profile by Profile ID[​**](#get-profile-by-profile-id "Copy to clipboard")

This endpoint retrieves the public metadata of a Public Profile by its ID.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/public/v1/public_profiles/{profile_id}
```

**Parameters**

| Parameter   | Default | Description |   |   |
| ----------- | ------- | ----------- | - | - |
| profile\_id |         | Profile ID  |   |   |

**HTTP Response**

| Field            | Description                                                       | Possible Values                           |   |   |
| ---------------- | ----------------------------------------------------------------- | ----------------------------------------- | - | - |
| request\_id      | UUID of the request                                               | UUID                                      |   |   |
| request\_status  | String to indicate the request status                             | SUCCESS, ERROR, PARTIAL                   |   |   |
| public\_profiles | List of sub responses which contains profiles                     | Refer to the public\_profiles table below |   |   |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                           |   |   |
| display\_message | Display information string if request\_status is ERROR or Partial |                                           |   |   |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                           |   |   |

**Public Profiles**

| Field                       | Description                                                     | Possible Values                                                            |   |   |
| --------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------- | - | - |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS, ERROR, PARTIAL                                                    |   |   |
| public\_profile             | Profile metadata object                                         | Refer to Public Profile Entity, fields marked as Y in the Is Public column |   |   |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                                                                            |   |   |

### Example - Get Profile by Profile ID[​**](#example---get-profile-by-profile-id "Copy to clipboard")

This example fetches a Profile that is sharing data with partners via the API ("share\_authorized\_data\_with\_api\_partners": true)

```
curl "https://businessapi.snapchat.com/public/v1/public_profiles/b975d22d-aea4-4929-b2bb-b0e6bfa95e12"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

The above command returns JSON structured like this:

```
{
  "request_id": "db338ee8-b6bd-4c2f-a329-5a253d072a39",
  "request_status": "SUCCESS",
  "public_profiles": [
    {
      "sub_request_status": "SUCCESS",
      "public_profile": {
        "id": "b975d22d-aea4-4929-b2bb-b0e6bfa95e12",
        "display_name": "Snap AR",
        "description": "Your place to find all things AR for Snap",
        "category": "CATEGORY_V3_PRODUCT_BRAND",
        "subcategory": "SUBCATEGORY_V3_PRODUCT",
        "website": "https://linktr.ee/SnapAR",
        "logo_urls": {
          "original_logo_url": "https://cf-st.sc-cdn.net/d/iIijIDRFkVUhHbHuSd3jO?bo=Eg0aABoAMgEESAJQGWAB&uc=25",
          "discover_feed_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvaUlpaklEUkZrVlVoSGJIdVNkM2pPP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,72_FMpng",
          "mega_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvaUlpaklEUkZrVlVoSGJIdVNkM2pPP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,90_FMpng",
          "manage_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvaUlpaklEUkZrVlVoSGJIdVNkM2pPP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,640_FMpng"
        },
        "locality": "Los Angeles",
        "administrative_district_level_1": "CA",
        "country": "US",
        "snap_user_name": "snaplensscape",
        "profile_tier": "TIER_PUBLIC_OFFICIAL",
        "internal_profile_category": "PERSON",
        "subscriber_count": "73441",
        "share_authorized_data_with_api_partners": true,
        "l_90_country_code": "US"
      }
    }
  ]
}
```

Show more▼

### Get Profile by Snap ID[​**](#get-profile-by-snap-id "Copy to clipboard")

This endpoint retrieves a user’s public profile id given the snap id of the snap this user created.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/public/v1/snaps/{snap_id}/public_profile
```

**HTTP Response**

| Field            | Description                                                       | Possible Values       | Possible Values                |   |
| ---------------- | ----------------------------------------------------------------- | --------------------- | ------------------------------ | - |
| request\_id      | UUID of the request                                               | UUID                  | UUID                           |   |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL | Integers that is bigger than 0 |   |
| profile\_id      | UUID of the creator’s profile                                     | UUID string           | UUID string                    |   |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                       |                                |   |
| display\_message | Display information string if request\_status is ERROR or Partial |                       |                                |   |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                       |                                |   |

**Example**

```
curl "https://businessapi.snapchat.com/public/v1/snaps/{snap_id}/public_profile"
-H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "5adcb413-642d-44d0-ba51-110d2574420f",
  "request_status": "SUCCESS",
  "profile_id": "72aa026e-6940-4613-bc06-2f1cf573a8b4"
}
```

## Get Publicly Available Profile Assets[​**](#get-publicly-available-profile-assets "Copy to clipboard")

The following assets are available on the Public endpoints (as denoted by the `/public` prefix). They show a subset of the data available on the [Authorized endpoints](#access-authorized-profile-data).

| Asset       | Public endpoint                                         | Authorized endpoint                                                                               |
| ----------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Profile     | `/public/v1/public_profiles/{profile_id}`               | [Link](/marketing-api/Public-Profile-API/Profiles.md#get-profile-by-profile-id)                   |
| Lens        | `/public/v1/public_profiles/{profile_id}/lenses`        | [Link](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-lenses-by-profile-id)      |
| Saved Story | `/public/v1/public_profiles/{profile_id}/saved_stories` | [Link](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-saved-story-by-profile-id) |
| Spotlight   | `/public/v1/public_profiles/{profile_id}/spotlights`    | [Link](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#spotlights)                    |

## Access Authorized Profile Data[​**](#access-authorized-profile-data "Copy to clipboard")

These endpoints are only available when creators have authorized brands to access profile and asset data. Only a subset of creators allow this access, and the data is filtered based on what is shared.

Add `/v1/public_profiles/{profile_id}` before these endpoints to access authorized profile data:

| Asset            | Get all                                                                                                                       | Get one                                                                                                                  | Get stats                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Profile          | N/A                                                                                                                           | `/` ([more](/marketing-api/Public-Profile-API/Profiles.md#get-profile-by-profile-id))                                    | `/stats` ([more](/marketing-api/Public-Profile-API/Metrics.md#profile-stats))                        |
| Lens             | `/lenses` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-lenses-by-profile-id))                      | `/lenses/{id}` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-lens-by-lens-id))                 | N/A                                                                                                  |
| Story            | `/stories` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-stories-by-profile-id))                    | N/A                                                                                                                      | `/stories/{id}/stats` ([more](/marketing-api/Public-Profile-API/Metrics.md#story-stats))             |
| Story Snap       | `/stories/{id}/snaps` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-snaps-by-story-id))             | N/A                                                                                                                      | N/A                                                                                                  |
| Saved Story      | `/saved_stories` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-saved-stories-by-profile-id))        | N/A                                                                                                                      | `/saved_stories/{id}/stats` ([more](/marketing-api/Public-Profile-API/Metrics.md#saved-story-stats)) |
| Saved Story Snap | `/saved_stories/{id}/snaps` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-snaps-by-saved-story-id)) | N/A                                                                                                                      | N/A                                                                                                  |
| Spotlight        | `/spotlights` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-spotlights-by-profile-id))              | `/spotlights/{id}` ([more](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-a-spotlight-by-spotlight-id)) | `/spotlights/{id}/stats` ([more](/marketing-api/Public-Profile-API/Metrics.md#spotlight-stats))      |

## Brand-Creator Collaborations[​**](#brand-creator-collaborations "Copy to clipboard")

### Create Pre-Approved Creators[​**](#create-pre-approved-creators "Copy to clipboard")

A brand profile is able to invite pre-approved creator(s) for brand collaboration.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/roles
```

**Parameters**

| Field name  | Required | Description                                                                                                        | Possible Values |
| ----------- | -------- | ------------------------------------------------------------------------------------------------------------------ | --------------- |
| profile\_id | R        | Brand profile ID.                                                                                                  | UUID            |
| roles       | R        | List of ProfileRole objects (see below for details) to create. Currently only supports one input object each call. | Text only       |

**ProfileRole**

| Field name             | Required | Description                                                                                                                                                                                                                                                      | Possible Values                       |
| ---------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| invitee\_username      | R        | The invitee Snapchat user name.                                                                                                                                                                                                                                  | Text only                             |
| invitee\_display\_name | O        | The invitee Snapchat user display name.                                                                                                                                                                                                                          | Text only                             |
| invitee\_user\_id      | R        | Unique identifier of the invitee Snapchat user.                                                                                                                                                                                                                  | UUID                                  |
| invitor\_user\_id      | O        | Unique identifier of the invitor Snapchat user. Note: only populated in response.                                                                                                                                                                                | UUID                                  |
| role\_type             | R        | Role type the invitee Snapchat user will be assigned. When `partnership_level` is `AD_LEVEL` or `BRAND_LEVEL`, must be `"business_account_story_contributor"`. The API returns the canonical role type (e.g., `preapproved_creator_ad_partner`) in the response. | business\_account\_story\_contributor |
| role\_status           | O        | Enum for the invite role status. Note: only populated in response.                                                                                                                                                                                               | PENDING, APPROVED, EXPIRED, REJECTED  |
| partnership\_level     | R        | Brand partnership enum the invitee Snapchat user will be assigned. Currently only supports "AD\_LEVEL".                                                                                                                                                          | AD\_LEVEL, BRAND\_LEVEL               |

**HTTP Response**

| Name             | Description                                                                 | Possible Values |
| ---------------- | --------------------------------------------------------------------------- | --------------- |
| request\_id      | A UUID to identify this request.                                            | UUID            |
| request\_status  |                                                                             | SUCCESS, ERROR  |
| roles            | List of ProfileRole objects (see above for details) that have been created. | Text only       |
| auto\_approved   | true if target and source users are bidirectional friends.                  | True, False     |
| debug\_message   | A debug message to help debug if there is an error.                         |                 |
| display\_message | Display message if there is an error.                                       |                 |
| error\_code      | Error code if there is an error.                                            |                 |

**role\_type input vs. response:** Send `"business_account_story_contributor"` with `partnership_level: "AD_LEVEL"` when inviting pre-approved creators. The API internally maps this to the canonical role type and returns `"preapproved_creator_ad_partner"` in the response. Both values refer to the same pre-approved creator role.

**Example Request**

```
{
  "roles": [
    {
      "invitee_username": "mytestuser",
      "invitee_user_id": "a474fcea-c5f3-473a-8bb3-2aa1787c139d",
      "role_type": "business_account_story_contributor",
      "partnership_level": "AD_LEVEL"
    }
  ]
}
```

**Example Response**

```
{
  "request_id": "862ed9f0-096e-406f-834c-aa29bf211a66",
  "request_status": "SUCCESS",
  "roles": [
    {
      "invitee_username": "mytestuser",
      "invitee_display_name": "Snap Test User",
      "invitee_user_id": "a474fcea-c5f3-473a-8bb3-2aa1787c139d",
      "invitor_user_id": "3edf7e14-88cc-43a2-aee0-5adee2ae9ed9",
      "role_type": "preapproved_creator_ad_partner",
      "role_status": "PENDING",
      "partnership_level": "AD_LEVEL"
    }
  ],
  "auto_approved": false
}
```

### Retrieve Collaboration Snaps[​**](#retrieve-collaboration-snaps "Copy to clipboard")

This endpoint enables a partner to retrieve paid partnerships posts where the brand is tagged by a Creator. Its response may contain Spotlights, Saved Stories, and Public Stories depending on the types of creators collaborations the brand has executed.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/shared_snaps
```

**Parameters**

| Parameter                  | Required | Description                                                                                                             | Possible Values                                                    |   |
| -------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | - |
| profile\_id                | Yes      | The Profile ID of the Brand being tagged                                                                                | UUID                                                               |   |
| limit                      | No       | Pagination limit size of returned snap. If not specified, default is 10                                                 | Integer greater than 0                                             |   |
| cursor                     | No       | Pagination encoded cursor for the next page of snaps. Default is empty                                                  |                                                                    |   |
| fetch\_in\_aggregate\_view | No       | If set to true, Story ID and Story type will be included in the response per Snap. Default is TRUE                      | True/False                                                         |   |
| filter\_date\_from         | No       | Inclusive lower bound on a Snap's creation time. When set, only Snaps created on or after this timestamp are returned.  | ISO-8601 / RFC-3339 timestamp string (e.g. `2024-01-01T00:00:00Z`) |   |
| filter\_date\_to           | No       | Inclusive upper bound on a Snap's creation time. When set, only Snaps created on or before this timestamp are returned. | ISO-8601 / RFC-3339 timestamp string (e.g. `2024-01-31T23:59:59Z`) |   |

`filter_date_from` and `filter_date_to` may be supplied together or individually. If both are provided and `filter_date_from` is later than `filter_date_to`, the request is rejected with a validation error. When either bound is specified, the response bypasses the page cache so that results always reflect the requested date range; this may add latency compared with an unfiltered request. Date-range filtering applies to paid partnership shares; organic discovery shares are not filtered by these parameters.

**HTTP Response**

| Parameter                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Possible Values |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| id                       | First snap                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | UUID            |
| story\_id                | The ID of the full Story                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | UUID            |
| media\_metadata          | Object contianing information about the media such as type and url                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                 |
| sponsor                  | The Public Profile of the Brand being tagged in the shared\_snap and the post is marked as paid partnership. The sponsor field appears before the status hits APPROVED. The possible values of this field are:<br />**PENDING**: Pending for the brand to review the snap.<br />**REJECTED**: Rejected by the brand<br />**NOT\_SPECIFIED**: The snap is sponsored without specifying a sponsor explicitly, thus no need to review.<br />**AUTO\_APPROVED**: The snap was auto-approved because the brand has provided certain permissions to the creator |                 |
| username                 | The Snap username of the Creator tagging the Brand’s Public Profile                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                 |
| display\_name            | The display name of the Creator’s Public Profile                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                 |
| multi\_snaps\_bundle\_id | A bundle ID for when the story > 10s                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                 |
| story\_type              | For example is its a SAVED\_STORY                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                 |

**Response**

```
{
  "request_id": "2c9a2329-f73a-4c21-8dc8-e819457322ab",
  "request_status": "SUCCESS",
  "shared_snaps": [
    {
      "sub_request_status": "SUCCESS",
      "shared_snap": {
        "id": "f2bcb0e8-97a6-4cc9-add8-c8d98fb46e1e",
        "story_id": "5f8b9adb-7799-40cd-bd38-e3d4b7e9f80f",
        "media_metadata": {
          "media_type": "MEDIA_TYPE_IMAGE",
          "media_url": "https://cf-st.sc-cdn.net/d/HMbAELp8f4v8c3uH27reH.999.IRZXSOY?mo=GjUaDhoAGgAyAgR9SARQT2ABWhBQdWJsaWNJbWFnZVN0b3J5ogEQCOcHIgsSACoHSVJaWFNPWQ%3D%3D&uc=79",
          "thumbnail_url": "https://cf-st.sc-cdn.net/d/HMbAELp8f4v8c3uH27reH.256.IRZXSOY?mo=GkgaDhoAGgAyAgR9SANQT2ABWhBEZkxhcmdlVGh1bWJuYWlsogEQCIACIgsSACoHSVJaWFNPWaIBEAiaCiILEgAqB0lSWlhTT1k%3D&uc=79"
        },
        "created_at": "2024-01-26T22:37:50.575Z",
        "sponsor": {
          "profile_id": "4d535b7a-5228-48ba-9ae3-2f1fdc5518e1",
          "display_name": "City Boutique",
          "sponsor_status": "AUTO_APPROVED"
        },
        "display_name": "Zehua Profile",
        "story_type": "SAVED_STORY"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "shared_snap": {
        "id": "zt-ev1rpTgWbEQ7y90uGswAAgbWRkenJzZXh6AYZgp75HAYZgp7yGAAAAAA",
        "story_id": "bfc0db68-0f7a-4f1f-be01-7ac311f8d339",
        "media_metadata": {
          "media_type": "MEDIA_TYPE_VIDEO",
          "media_url": "https://cf-st.sc-cdn.net/d/T8PXxkizs3L41WAGKP9JZ.1034.IRZXSOY?mo=GjYaDRoAGgAyAQRIAlBLYAGiASQIiggSEgoQIAFKDAoHOBcfJiAfGhD0AyILEgAqB0lSWlhTT1k%3D&uc=75",
          "thumbnail_url": "https://cf-st.sc-cdn.net/d/T8PXxkizs3L41WAGKP9JZ.256.IRZXSOY?mo=Gk0aCxoAGgAyAQRQS2ABWhBEZkxhcmdlVGh1bWJuYWlsogEUCIACIg8KAkgDEgAqB0lSWlhTT1miARQImgoiDwoCSAISACoHSVJaWFNPWQ%3D%3D&uc=75"
        },
        "created_at": "2023-02-17T18:34:10.950Z",
        "sponsor": {
          "profile_id": "4d535b7a-5228-48ba-9ae3-2f1fdc5518e1",
          "display_name": "City Boutique",
          "sponsor_status": "AUTO_APPROVED"
        }
      }
    }
  ]
}
```

Show more▼

### Turn the organic PP post into an ad[​**](#turn-the-organic-pp-post-into-an-ad "Copy to clipboard")

This endpoint enables brand to turn a paid partnerships post into an ad

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/adaccounts/{adAccountId}/claim_media_by_snap_reference
```

**Parameters**

| Parameter | Required | Description                                           | Possible Values |   |
| --------- | -------- | ----------------------------------------------------- | --------------- | - |
| snap\_id  | Yes      | The ID of the organic content to be turned into an ad | UUID            |   |

**Response**

```
{
  "request_status": "SUCCESS",
  "request_id": "654b4c1a-0284-4586-b423-77421f958d95",
  "media_entity_id": "7f7b5f3f-7d23-48b9-91b0-7b9cb7242490"
}
```
