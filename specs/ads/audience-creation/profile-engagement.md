# Profile Engagement Audiences

Profile Engagement audiences allow brands to target users based on their engagement with creator profiles. This includes followers/subscribers and users who have interacted with the creator's content.

Profile Engagement audiences require an active AD\_LEVEL partnership with the creator. See<!-- --> <!-- -->[Partnership Setup](/marketing-api/Creator-Ads/PartnershipSetup.md) <!-- -->for establishing creator relationships.

### Attributes[​**](#attributes "Copy to clipboard")

| Attribute                  | Description                                    | Required  | Possible Values                    |
| -------------------------- | ---------------------------------------------- | --------- | ---------------------------------- |
| ad\_account\_id            | Ad Account ID                                  | R         | UUID                               |
| name                       | Audience Segment name                          | R         | 375 characters max                 |
| source\_type               | Data source type                               | R         | PROFILE\_ENGAGEMENT                |
| retention\_in\_days        | # of days to retain audience members           | R         | Max 180 days                       |
| creation\_spec             | Profile Engagement Creation Spec               | R         | See below                          |
| approximate\_number\_users | Approximate # of users in the segment          | Read Only |                                    |
| status                     | Status of the segment                          | Read Only | ACTIVE, PENDING                    |
| targetable\_status         | Status of whether this segment can be targeted | Read Only | NOT\_READY, TOO\_FEW\_USERS, READY |

### Creation Spec[​**](#creation-spec "Copy to clipboard")

| Attribute           | Description                                 | Required | Possible Values       |
| ------------------- | ------------------------------------------- | -------- | --------------------- |
| engagement\_type    | Type of engagement with the creator profile | R        | SUBSCRIBERS, ENGAGERS |
| source\_profile\_id | The creator's Public Profile ID             | R        | UUID                  |
| retention\_in\_days | Optional retention override                 | O        | Integer (days)        |

#### Engagement Types[​**](#engagement-types "Copy to clipboard")

| Type        | Description                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| SUBSCRIBERS | All users who follow/subscribe to the creator's Public Profile                                        |
| ENGAGERS    | Users who viewed, interacted with, or engaged with the creator's content (Stories, Spotlight, Lenses) |

## Create a Profile Engagement Audience[​**](#create-a-profile-engagement-audience "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{
    "segments": [{
      "name": "Creator X - Subscribers",
      "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
      "source_type": "PROFILE_ENGAGEMENT",
      "retention_in_days": 180,
      "creation_spec": {
        "engagement_type": "SUBSCRIBERS",
        "source_profile_id": "405f4141-d3a1-4d54-a82c-5a44491b1be9"
      }
    }]
  }' \
  "https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "57e18036000733c0f1abd670",
  "segments": [
    {
      "sub_request_status": "SUCCESS",
      "segment": {
        "id": "5652536396611584",
        "updated_at": "2024-01-15T11:30:15.448Z",
        "created_at": "2024-01-15T11:30:15.429Z",
        "name": "Creator X - Subscribers",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "status": "ACTIVE",
        "source_type": "PROFILE_ENGAGEMENT",
        "retention_in_days": 180,
        "approximate_number_users": 15000,
        "targetable_status": "READY",
        "creation_spec": {
          "engagement_type": "SUBSCRIBERS",
          "source_profile_id": "405f4141-d3a1-4d54-a82c-5a44491b1be9"
        }
      }
    }
  ]
}
```

This endpoint creates a Profile Engagement segment within a specified ad account based on engagement with a creator's profile.

Profile Engagement audiences require an AD\_LEVEL partnership with the creator. BRAND\_LEVEL partnerships do not grant access to audience targeting. See<!-- -->

[Partnership Roles API](/marketing-api/Public-Profile-API/PartnershipRoles.md)

for establishing partnerships.

### HTTP Request[​**](#http-request "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments`

### Parameters[​**](#parameters "Copy to clipboard")

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Prerequisites[​**](#prerequisites "Copy to clipboard")

### Active AD\_LEVEL Partnership Required[​**](#active-ad_level-partnership-required "Copy to clipboard")

Before creating Profile Engagement audiences, you must:

1. **Establish an AD\_LEVEL partnership** with the creator through the Partnership Roles API
2. **Verify partnership status** is `ACCEPTED`
3. **Confirm creator's profile ID** is correct

**API Documentation:**

* [Partnership Roles API](/marketing-api/Public-Profile-API/PartnershipRoles.md) — Technical API reference
* [Partnership Setup Guide](/marketing-api/Creator-Ads/PartnershipSetup.md) — Step-by-step implementation guide

**To verify partnership status:**

```
curl "https://adsapi.snapchat.com/v1/public_profiles/{profile_id}/ad_partner_profiles" \
  -H "Authorization: Bearer meowmeowmeow"
```

The creator must appear in the response with `partnership_status: "ACCEPTED"` before you can create audiences from their profile.

## Minimum Audience Size[​**](#minimum-audience-size "Copy to clipboard")

Profile Engagement audiences must meet minimum size thresholds to be targetable:

| Audience Type   | Minimum Size |
| --------------- | ------------ |
| Direct segments | 1,000 users  |
| Lookalike seeds | 1,000 users  |

If a creator's audience is below 1,000 users, the segment will have targetable\_status: TOO\_FEW\_USERS and cannot be used for ad targeting. However, it can still be used as a seed for lookalike audiences.

## Segment Status[​**](#segment-status "Copy to clipboard")

| Status  | Description              |
| ------- | ------------------------ |
| ACTIVE  | Audience is ready to use |
| PENDING | Audience is being built  |

| Targetable Status | Description                                                |
| ----------------- | ---------------------------------------------------------- |
| NOT\_READY        | This segment won't work when used in targeting             |
| TOO\_FEW\_USERS   | This segment doesn't have enough users to target (< 1,000) |
| READY             | Segment is ready to target                                 |

## Example: Targeting Engagers[​**](#example-targeting-engagers "Copy to clipboard")

To target users who have engaged with a creator's content (Stories, Spotlight, Lenses):

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{
    "segments": [{
      "name": "Creator X - Story Engagers (30 days)",
      "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
      "source_type": "PROFILE_ENGAGEMENT",
      "retention_in_days": 30,
      "creation_spec": {
        "engagement_type": "ENGAGERS",
        "source_profile_id": "405f4141-d3a1-4d54-a82c-5a44491b1be9"
      }
    }]
  }' \
  "https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments"
```

## Get All Audience Segments[​**](#get-all-audience-segments "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "57ae554a00ff0487459c8ac85c",
  "segments": [
    {
      "sub_request_status": "SUCCESS",
      "segment": {
        "id": "5652536396611584",
        "updated_at": "2024-01-15T11:30:15.448Z",
        "created_at": "2024-01-15T11:30:15.429Z",
        "name": "Creator X - Subscribers",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "status": "ACTIVE",
        "source_type": "PROFILE_ENGAGEMENT",
        "retention_in_days": 180,
        "approximate_number_users": 15000,
        "targetable_status": "READY",
        "creation_spec": {
          "engagement_type": "SUBSCRIBERS",
          "source_profile_id": "405f4141-d3a1-4d54-a82c-5a44491b1be9"
        }
      }
    }
  ]
}
```

This endpoint retrieves all audience segments within a specified ad account, including Profile Engagement segments.

### HTTP Request[​**](#http-request-1 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments`

### Parameters[​**](#parameters-1 "Copy to clipboard")

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Using Profile Engagement as Lookalike Seeds[​**](#using-profile-engagement-as-lookalike-seeds "Copy to clipboard")

Profile Engagement audiences can be used as seed segments for [Lookalike Audiences](/marketing-api/Ads-API/audience-creation/lookalikes.md).

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{
    "segments": [{
      "name": "Creator X Subscribers - Lookalike (Balance)",
      "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
      "source_type": "LOOKALIKE",
      "retention_in_days": 180,
      "creation_spec": {
        "seed_segment_id": "5652536396611584",
        "lookalike_type": "BALANCE",
        "country": "US"
      }
    }]
  }' \
  "https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments"
```

See [Lookalike Audiences](/marketing-api/Ads-API/audience-creation/lookalikes.md) for full documentation.

## Additional Notes[​**](#additional-notes "Copy to clipboard")

### Automatic Audience Refresh[​**](#automatic-audience-refresh "Copy to clipboard")

Profile Engagement audiences automatically update as the creator's follower base changes:

* When the creator gains new followers, they're added to SUBSCRIBERS audiences
* When users engage with new content, they're added to ENGAGERS audiences
* The `retention_in_days` parameter controls how long users remain in the audience

### Partnership Expiration Impact[​**](#partnership-expiration-impact "Copy to clipboard")

If the AD\_LEVEL partnership with the creator expires:

* Existing Profile Engagement audiences become stale and stop updating
* You cannot create new audiences from that creator's profile
* Active campaigns using these audiences may pause
* Re-establish the partnership before expiration to maintain continuity

**Recommendation:** Monitor partnership `expires_at` timestamps and renew partnerships before expiration. See [Partnership Setup - Managing Partnerships](/marketing-api/Creator-Ads/PartnershipSetup.md#managing-partnerships).

### Audience Sizing Considerations[​**](#audience-sizing-considerations "Copy to clipboard")

| Factor                 | Impact on Size                                 |
| ---------------------- | ---------------------------------------------- |
| Creator follower count | Larger creators = larger subscriber audiences  |
| Retention window       | Longer windows = larger engager audiences      |
| Geographic targeting   | Country restrictions reduce available audience |

## Related Documentation[​**](#related-documentation "Copy to clipboard")

* [Creator Audience Targeting](/marketing-api/Creator-Ads/AudienceTargeting.md) — Complete implementation guide for Profile Engagement audiences
* [Partnership Setup](/marketing-api/Creator-Ads/PartnershipSetup.md) — How to establish AD\_LEVEL partnerships
* [Partnership Roles API](/marketing-api/Public-Profile-API/PartnershipRoles.md) — Technical API reference for creator partnerships
* [Lookalike Audiences](/marketing-api/Ads-API/audience-creation/lookalikes.md) — Expand reach using Profile Engagement as seeds
* [Ad Partnerships](/marketing-api/Creator-Ads/AdPartnerships.md) — Run ads as creator's profile

## Error Handling[​**](#error-handling "Copy to clipboard")

Common errors when creating Profile Engagement audiences:

| Error                  | Cause                                 | Solution                                                                                                 |
| ---------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 403 Forbidden          | No AD\_LEVEL partnership with creator | Establish partnership via [Partnership Roles API](/marketing-api/Public-Profile-API/PartnershipRoles.md) |
| 404 Not Found          | Invalid `source_profile_id`           | Verify creator's Public Profile ID                                                                       |
| 400 Bad Request        | Partnership status not ACCEPTED       | Wait for creator to approve partnership invitation                                                       |
| TOO\_FEW\_USERS status | Creator's audience < 1,000 users      | Use as lookalike seed or target a larger creator                                                         |
