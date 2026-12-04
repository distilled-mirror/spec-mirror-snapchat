# Mobile App Events

The Mobile App audience requires that a Snap App ID is connected to the Ad Account and events are reported to Snap, the Mobile App audience is dynamically updated as events get reported over time.

## Attributes[​**](#attributes "Copy to clipboard")

| Attribute           | Description                                                | Required | Possible Values                      |
| ------------------- | ---------------------------------------------------------- | -------- | ------------------------------------ |
| name                | Audience segment name                                      | R        | 375 characters max                   |
| retention\_in\_days | # of days to retain audience members                       | R        | Up to 395 days                       |
| prefill             | Include event data recorded prior to the audience creation | R        | Always set to TRUE                   |
| ad\_account\_id     | Ad account ID for the new audience                         | R        | XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX |
| source\_type        | Data source type                                           | R        | MOBILE                               |
| mobile\_metadata    | Mobile metadata object required for mobile app events      | R        | See below example                    |

**prefill**

* Always set to “TRUE”.

**mobile\_app\_spec**

* If multiple app events, always include the “or” object. We only support the “OR” operative, so do not try other operatives.

* Always include the “event” object with at least one mobile app event as the “eq” (equal) parameter.

* Eligible Mobile App Events

  <!-- -->

  * APP\_INSTALL
  * PURCHASE
  * SAVE
  * START\_CHECKOUT
  * ADD\_CART
    <!-- -->
    * Adds to Basket equivalent
  * VIEW\_CONTENT
  * ADD\_BILLING
  * SIGN\_UP
  * SEARCH
  * LEVEL\_COMPLETE
  * APP\_OPEN
  * PAGE\_VIEW
  * SUBSCRIBE
  * AD\_CLICK
  * AD\_VIEW
  * COMPLETE\_TUTORIAL
  * INVITE
  * LOGIN
  * SHARE
  * RESERVE
  * ACHIEVEMENT\_UNLOCKED
  * ADD\_TO\_WISHLIST
  * SPENT\_CREDITS
  * RATE
  * START\_TRIAL
  * LIST\_VIEW
  * CUSTOM\_EVENT\_1
  * CUSTOM\_EVENT\_2
  * CUSTOM\_EVENT\_3
  * CUSTOM\_EVENT\_4
  * CUSTOM\_EVENT\_5

## Example request[​**](#example-request "Copy to clipboard")

In this example an audience is created out of Snapchatters that have triggered an AD\_CLICK or an ADD\_TO\_WISHLIST in the past 90 days.

```
curl -X POST 'https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments' \
--header 'Authorization: Bearer meowmeowmeow' \
--header 'Content-Type: application/json' \
--data '{
  "segments": [
    {
      "name": "mobile_app_test",
      "retention_in_days": 90,
      "prefill": true,
      "ad_account_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "source_type": "MOBILE",
      "mobile_metadata": {
        "mobile_snapkit_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
        "mobile_app_spec": {
          "or": {
            "event": [
              {
                "eq": "AD_CLICK"
              },
              {
                "eq": "ADD_TO_WISHLIST"
              }
            ]
          }
        }
      }
    }
  ]
}'
```
