# Website Events

Website Custom Audiences require that you have the Snap Pixel installed on your website, or that you are passing back the equivalent information via the Snapchat Conversions API. This audience is event-based and constructed out of Snapchatters who have triggered the corresponding events on your website, it's updated dynamically as Snapchatters trigger events over time.

## Attributes[​**](#attributes "Copy to clipboard")

| Attribute           | Description                                                | Required | Possible Values                      |
| ------------------- | ---------------------------------------------------------- | -------- | ------------------------------------ |
| name                | Audience segment name                                      | R        | 375 characters max                   |
| retention\_in\_days | # of days to retain audience members                       | R        | Up to 395 days                       |
| prefill             | Include event data recorded prior to the audience creation | R        | Always set to TRUE                   |
| ad\_account\_id     | Ad account ID for the new audience                         | R        | XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX |
| source\_type        | Data source type                                           | R        | PIXEL                                |
| pixel\_id           | Pixel ID associated with the ad account for the audience   | R        | XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX |
| pixel\_spec\_object | Pixel spec object for the audience                         | R        | See below example                    |

**prefill**

* Always set to “TRUE”.

**pixel\_spec\_object**

* If multiple pixel events, always include the “or” object.

* Always include the “event” object with at least one pixel event as the “eq” (equal) parameter.

* Eligible pixel events:

  <!-- -->

  * APP\_INSTALL
  * PURCHASE
  * SAVE
  * START\_CHECKOUT
  * ADD\_CART
    <!-- -->
    * This is considered Adds to Basket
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

In this example an audience is created out of Snapchatters that have triggered a PURCHASE or START\_CHECKOUT event in the past 99 days.

```
curl -X POST 'https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/segments' \
--header 'Authorization: Bearer meowmeowmeow' \
--header 'Content-Type: application/json' \
--data '{
  "segments": [
    {
      "name": "test_pixel",
      "retention_in_days": 99,
      "prefill": true,
      "ad_account_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "source_type": "PIXEL",
      "pixel_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "pixel_spec_object": {
        "or": {
          "event": [
            {
              "eq": "PURCHASE"
            },
            {
              "eq": "START_CHECKOUT"
            }
          ]
        }
      }
    }
  ]
}'
```
