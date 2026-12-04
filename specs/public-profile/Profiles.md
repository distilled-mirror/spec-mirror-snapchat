# Profiles

In this section we will go through using different APIs for different scenarios.

## The Public Profile Entity[​**](#the-public-profile-entity "Copy to clipboard")

| Field                                        | Description                                                                                                           | Is Public | Possible Values                                                                                                   |   |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------- | - |
| id                                           | UUID of the profile                                                                                                   | Y         |                                                                                                                   |   |
| organization\_id                             | UUID of the organization the profile belongs to                                                                       |           |                                                                                                                   |   |
| display\_name                                | Profile display name                                                                                                  | Y         |                                                                                                                   |   |
| description                                  | Optional. Description of the profile                                                                                  | Y         |                                                                                                                   |   |
| category                                     | Optional. Category of the profile                                                                                     | Y         | Null, CATEGORY\_V3\_UNKNOWN, CATEGORY\_V3\_BUSINESS\_GROUP, CATEGORY\_V3\_PEOPLE, CATEGORY\_V3\_PRODUCT\_BRAND    |   |
| subcategory                                  | Optional. Sub category of the profile                                                                                 | Y         |                                                                                                                   |   |
| email                                        | Optional. Email for the profile                                                                                       | Y         |                                                                                                                   |   |
| phone\_number                                | Optional. Phone number for the profile                                                                                |           |                                                                                                                   |   |
| website                                      | Optional. Website url for the profile                                                                                 | Y         |                                                                                                                   |   |
| logo\_urls                                   | Optional. Object that contains the profile logo image urls                                                            | Y         | Refer to the logo\_urls table below                                                                               |   |
| address\_line\_1                             | Optional. address for the profile                                                                                     | Y         |                                                                                                                   |   |
| address\_line\_2                             | Optional. address for the profile                                                                                     |           |                                                                                                                   |   |
| address\_line\_3                             | Optional. address for the profile                                                                                     |           |                                                                                                                   |   |
| locality                                     | Optional. Locality (city) for the profile                                                                             | Y         |                                                                                                                   |   |
| administrative\_district\_level\_1           | Optional. State for the profile                                                                                       | Y         |                                                                                                                   |   |
| administrative\_district\_level\_2           | Optional. State for the profile                                                                                       |           |                                                                                                                   |   |
| postal\_code                                 | Optional. Zipcode for the profile                                                                                     | Y         |                                                                                                                   |   |
| l\_90\_country\_code                         | Optional. The two-letter country code of the profile ownerʼs location over the past 90 days                           | Y         |                                                                                                                   |   |
| snap\_user\_name                             | Snap-user-name this profile is hosted on                                                                              | Y         |                                                                                                                   |   |
| store\_id                                    | Optional. Store id if the profile is linked to a store                                                                |           |                                                                                                                   |   |
| profile\_type                                | Profile type                                                                                                          |           | STORY\_STUDIO\_PUBLISHER, PUBLISHER\_WITH\_HOST\_USER, PUBLIC\_PROFILE, PUBLIC\_PROFILE\_WITH\_PUBLISHER\_CONTENT |   |
| profile\_tier                                | Profile tier                                                                                                          | Y         | TIER\_UNKNOWN, TIER\_STANDARD, TIER\_PUBLIC, TIER\_PUBLIC\_OFFICIAL                                               |   |
| profile\_icon\_primary\_color\_hex           | Read-only; If a Profile Icon has been uploaded this hex value represents the most prominent color in the Profile Icon | Y         | Hex color value                                                                                                   |   |
| internal\_profile\_category                  | Internal profile category                                                                                             | Y         | UNKNOWN, BUSINESS, PERSON, PUBLISHER                                                                              |   |
| subscriber\_count                            | Optional. The number of subscribers that the profile has                                                              | Y         |                                                                                                                   |   |
| share\_authorized\_data\_with\_api\_partners | Indicates if authorized profile data is shared with API partners. See Authorized Data Sharing                         | Y         | true, false                                                                                                       |   |

**Logo URLS**

| Field                      | Description                                              | Possible Values |   |   |   |   |
| -------------------------- | -------------------------------------------------------- | --------------- | - | - | - | - |
| original\_logo\_url        | Url string for original logo image, which is 1280px wide |                 |   |   |   |   |
| discover\_feed\_logo\_url  | Url string for logo image, which is 72px wide            |                 |   |   |   |   |
| mega\_profile\_logo\_url   | Url string for logo image, which is 90px wide            |                 |   |   |   |   |
| manage\_profile\_logo\_url | Url string for logo image, which is 640px wide           |                 |   |   |   |   |

### Note[​**](#note "Copy to clipboard")

Snap public profile APIs are read only.

## Retrieving Profile information[​**](#retrieving-profile-information "Copy to clipboard")

### Get Profiles by Organization ID[​**](#get-profiles-by-organization-id "Copy to clipboard")

This endpoint will return all Profiles that the user has permission to access in the designated Organization ID. If the user has no Membership in the Organization the request will fail and the response AUTHORIZATION\_PERMISSION\_DENIED with be returned.

**HTTP Request**

GET [https://businessapi.snapchat.com/v1/organizations/{organization\_id}/public\_profiles](https://businessapi.snapchat.com/v1/organizations/%7Borganization_id%7D/public_profiles)

**Parameters**

| Parameter        | Required | Description                                                                 | Possible Values                |   |   |   |
| ---------------- | -------- | --------------------------------------------------------------------------- | ------------------------------ | - | - | - |
| organization\_id | R        | the organization id in the url path                                         | UUID                           |   |   |   |
| limit            | O        | Pagination limit size of returned profiles. If not specified, default is 10 | Integers that is bigger than 0 |   |   |   |
| cursor           | O        | Pagination encoded cursor for next page profiles. Default is empty          |                                |   |   |   |

**HTTP Response**

| Field            | Description                                                       | Possible Values                           | Possible Values                |   |   |   |
| ---------------- | ----------------------------------------------------------------- | ----------------------------------------- | ------------------------------ | - | - | - |
| request\_id      | UUID of the request                                               | UUID                                      | UUID                           |   |   |   |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL                     | Integers that is bigger than 0 |   |   |   |
| public\_profiles | List of sub responses which contains profiles                     | Refer to the public\_profiles table below |                                |   |   |   |
| paging           | Next page information if exists                                   | Refer to the paging table below           |                                |   |   |   |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                           |                                |   |   |   |
| display\_message | Display information string if request\_status is ERROR or Partial |                                           |                                |   |   |   |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                           |                                |   |   |   |

**Paging**

| Field          | Description                                                    | Possible Values |   |   |   |   |
| -------------- | -------------------------------------------------------------- | --------------- | - | - | - | - |
| next\_page\_id | Encoded string for next page cursor                            |                 |   |   |   |   |
| next\_link     | Encoded url string with original base url and limit and cursor |                 |   |   |   |   |

**Public Profiles**

| Field                       | Description                                                     | Possible Values                           |   |   |   |   |
| --------------------------- | --------------------------------------------------------------- | ----------------------------------------- | - | - | - | - |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL                     |   |   |   |   |
| public\_profile             | Profile metadata object                                         | Refer to the public\_profile entity table |   |   |   |   |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                                           |   |   |   |   |

**Example**

```
curl
    "https://businessapi.snapchat.com/v1/organizations/40d6719b-da09-410b-9185-0cc9c0dfed1d/public_profiles?limit=10&cursor=xxxx"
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
        "organization_id": "40d6719b-da09-410b-9185-0cc9c0dfed1d",
        "display_name": "ARBIZ Test",
        "description": "ARBIZ, we've got the meats!",
        "logo_urls": {
          "original_logo_url": "https://cf-st.sc-cdn.net/d/FnezixeVnJNHDAR2ZycK1?bo=Eg0aABoAMgEESAJQGWAB&uc=25",
          "discover_feed_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRm5leml4ZVZuSk5IREFSMlp5Y0sxP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,72_FMjpeg",
          "mega_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRm5leml4ZVZuSk5IREFSMlp5Y0sxP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,90_FMjpeg",
          "manage_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRm5leml4ZVZuSk5IREFSMlp5Y0sxP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,640_FMjpeg"
        },
        "locality": "Santa Monica",
        "administrative_district_level_1": "CA",
        "country": "United States",
        "snap_user_name": "arbiz-test",
        "store_id": "fa4fd63a-c987-4b80-9455-deece9a9578b",
        "share_authorized_data_with_api_partners": false
      }
    }
  ],
  "paging": {
    "next_page_id": "azv1_CjVCdXNpbmVzc0FjY291bnRzLzVhNWJlYzMxLTkyZjctNDI5MC1iODllLTY5YWE4ZmUyZGMyOBILCJOApI0GEMi3mAs",
    "next_link": "https://businessapi.snapchat.com/v1/organizations/40d6719b-da09-410b-9185-0cc9c0dfed1d/public_profiles%3Flimit=1?limit=1&cursor=azv1_CjVCdXNpbmVzc0FjY291bnRzLzVhNWJlYzMxLTkyZjctNDI5MC1iODllLTY5YWE4ZmUyZGMyOBILCJOApI0GEMi3mAs"
  }
}
```

Show more▼

### Get Profile by Profile ID[​**](#get-profile-by-profile-id "Copy to clipboard")

This endpoint retrieves the Profile for the designated Profile ID. If the user doesn't have permission to access the Profile the request will fail and the response AUTHORIZATION\_PERMISSION\_DENIED will be returned.

**HTTP Request**

GET [https://businessapi.snapchat.com/v1/public\_profiles/{profile\_id}](https://businessapi.snapchat.com/v1/public_profiles/%7Bprofile_id%7D)

**Example**

```
curl
    "https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab"
    -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "9dcaf5ea-6132-4a72-ad1d-940d19fe4c7a",
  "request_status": "SUCCESS",
  "public_profiles": [
    {
      "sub_request_status": "SUCCESS",
      "public_profile": {
        "id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "organization_id": "f73196ae-5154-4e5a-8d1d-5bded3992088",
        "display_name": "Daily Question",
        "description": "Daily Question",
        "category": "CATEGORY_V3_PEOPLE",
        "subcategory": "SUBCATEGORY_V3_SCIENTIST",
        "logo_urls": {
          "original_logo_url": "https://cf-st.sc-cdn.net/d/vPpycEULnWA2vZK4mFVcJ?bo=Eg0aABoAMgEESAJQGWAB&uc=25",
          "discover_feed_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvdlBweWNFVUxuV0EydlpLNG1GVmNKP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,72_FMjpeg",
          "mega_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvdlBweWNFVUxuV0EydlpLNG1GVmNKP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,90_FMjpeg",
          "manage_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvdlBweWNFVUxuV0EydlpLNG1GVmNKP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,640_FMjpeg"
        },
        "l_90_country_code": "US",
        "snap_user_name": "dailyquestion1",
        "share_authorized_data_with_api_partners": false
      }
    }
  ]
}
```

### Get Profile ID by Auth Token[​**](#get-profile-id-by-auth-token "Copy to clipboard")

This endpoint retrieves a user’s public profile given a user token.

**Note:** For this API please generate the access token with the **snapchat-profile-api** scope

**HTTP Request**

GET <https://businessapi.snapchat.com/v1/public_profiles/my_profile>

**Example**

```
curl
    "https://businessapi.snapchat.com/v1/public_profiles/my_profile"
    -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "6d5cbed2-5bc3-4279-b3b5-939c9b2ef084",
  "request_status": "SUCCESS",
  "public_profile": {
    "id": "d6ed1cac-e0cd-4109-bf04-539cb8591838",
    "organization_id": "af00bec3-7b29-4c6b-a0bb-3908cfb13a81",
    "display_name": "test user",
    "category": "CATEGORY_V3_UNKNOWN",
    "subcategory": "SUBCATEGORY_V3_UNKNOWN",
    "logo_urls": {
      "original_logo_url": "https://cf-st.sc-cdn.net/d/YmmIFdcbee3keYymYPlJq?bo=Eg0aABoAMgEESAJQCGAB\u0026uc=8",
      "discover_feed_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvWW1tSUZkY2JlZTNrZVl5bVlQbEpxP2JvPUVnMGFBQm9BTWdFRVNBSlFDR0FCJnVjPTg._RS0,72_FMpng",
      "mega_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvWW1tSUZkY2JlZTNrZVl5bVlQbEpxP2JvPUVnMGFBQm9BTWdFRVNBSlFDR0FCJnVjPTg._RS0,90_FMpng",
      "manage_profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvWW1tSUZkY2JlZTNrZVl5bVlQbEpxP2JvPUVnMGFBQm9BTWdFRVNBSlFDR0FCJnVjPTg._RS0,640_FMpng"
    },
    "snap_user_name": "0043d29b",
    "profile_type": "PUBLIC_PROFILE",
    "profile_tier": "TIER_STANDARD"
  }
}
```
