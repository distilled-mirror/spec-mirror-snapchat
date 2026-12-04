# Ad Engagement

Ad Engagement Audiences provide a way to target users who have taken a specific action on ads with an ad account or specific campaign(s) within an ad account.

## Attributes[​**](#attributes "Copy to clipboard")

| Attribute           | Description                              | Required | Possible Values                      |
| ------------------- | ---------------------------------------- | -------- | ------------------------------------ |
| name                | Audience segment name                    | R        | 375 characters max                   |
| ad\_account\_id     | Ad account ID for the new audience       | R        | XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX |
| engagement\_specs   | An array of first-party engagement specs | R        | See below example                    |
| source\_type        | Overall data source type                 | R        | ENGAGEMENT                           |
| source\_subtype     | Overall data source subtype              | R        | AD\_ENGAGEMENT                       |
| retention\_in\_days | # of days to retain audience members     | R        | Keep this value at 395 days          |

### Engagement Specs[​**](#engagement-specs "Copy to clipboard")

Each object in `engagement_specs` is OR(ed) by default, it's the only operative supported.

| Attribute        | Description                                                                                                          | Required | Possible Values                                                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| engagement\_type | The type of engagement the user had with the entity                                                                  | R        | SNAP\_ADS\_SWIPE\_UP, SNAP\_ADS\_TOP\_VIEW\_THRU\_100, PROMOTED\_STORY\_TAP, CREATIVE\_TOOLS\_USE, PAID\_IMPRESSIONS, NATIVE\_LEAD\_GEN\_SUBMITTED |
| source\_type     | The entity type used to seed the audience                                                                            | R        | AD\_SQUAD, CAMPAIGN, AD\_ACCOUNT                                                                                                                   |
| source\_id       | The ID of the entity used to seed the audience, these entities must live in the Ad Account specified for the segment | R        |                                                                                                                                                    |

### Engagement type[​**](#engagement-type "Copy to clipboard")

This table describes the user engagements available via the `engagement_type` attribute.

| Description                             | engagement\_type                |
| --------------------------------------- | ------------------------------- |
| Clicked on an Image or a Video Ad       | SNAP\_ADS\_SWIPE\_UP            |
| Completed watching a Top Snap video ad  | SNAP\_ADS\_TOP\_VIEW\_THRU\_100 |
| Opened a Story Ad                       | PROMOTED\_STORY\_TAP            |
| Shared or saved a Lens or a Filter      | CREATIVE\_TOOLS\_USE            |
| Were served a paid Ad impression        | PAID\_IMPRESSIONS               |
| Submitted a native lead generation form | NATIVE\_LEAD\_GEN\_SUBMITTED    |

## Example request[​**](#example-request "Copy to clipboard")

In this example, the first engagement spec item specifies any Promoted Story Tap within the specified *Campaign Id*. The second engagement spec item again sets the conditions of a Promoted Story Tap but this time within the specified *Ad Account Id*.

```
curl -X POST 'https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments' \
--header 'Authorization: Bearer meowmeowmeow' \
--header 'Content-Type: application/json' \
--data '{
  "segments": [
    {
      "name": "Ad_Engagement_Test",
      "ad_account_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "engagement_specs": [
        {
          "engagement_type": "PROMOTED_STORY_TAP",
          "source_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
          "source_type": "CAMPAIGN"
        },
        {
          "engagement_type": "PROMOTED_STORY_TAP",
          "source_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
          "source_type": "AD_ACCOUNT"
        }
      ],
      "source_type": "ENGAGEMENT",
      "source_subtype": "AD_ENGAGEMENT",
      "retention_in_days": 395
    }
  ]
}'
```
