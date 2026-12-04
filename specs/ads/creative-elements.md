# Creative Elements

A *Creative Element* is an individual unit that is combined with other Creative Elements to create a Collection Ad Creative.

### Attributes[​**](#attributes "Copy to clipboard")

| Attribute                 | Description                                         | Required                              | Possible Values                     |
| ------------------------- | --------------------------------------------------- | ------------------------------------- | ----------------------------------- |
| ad\_account\_id           | Ad Account ID                                       | R                                     |                                     |
| name                      | Creative Element name                               | R                                     |                                     |
| type                      | Creative Type                                       | R                                     | BUTTON                              |
| interaction\_type         | Type of interaction to be used on the element       | R                                     | WEB\_VIEW, APP\_INSTALL, DEEP\_LINK |
| description               | Description of the creative element                 | O                                     |                                     |
| title                     | Title of the creative element                       | O                                     |                                     |
| button\_properties        | Properties of the button like the image to be shown | R (for type=BUTTON)                   |                                     |
| web\_view\_properties     | Web view properties                                 | R (if interaction\_type=WEB\_VIEW)    |                                     |
| app\_installl\_properties | App Install properties                              | R (if interaction\_type=APP\_INSTALL) |                                     |
| deep\_link\_properties    | Deep link properties                                | R (if interaction\_type=DEEP\_LINK)   |                                     |

### Additional Attributes[​**](#additional-attributes "Copy to clipboard")

**button\_properties** object must contain the following attributes

| Attribute                  | Description                              | Required | Possible Values                                           |
| -------------------------- | ---------------------------------------- | -------- | --------------------------------------------------------- |
| button\_overlay\_media\_id | The image to be used for the button tile | R        | See [Media](/)Must be at least 120 X 120px. Max size: 2MB |

**web\_view\_properties** object must contain the following attributes

| Attribute                    | Description                                           | Required | Possible Values |
| ---------------------------- | ----------------------------------------------------- | -------- | --------------- |
| url                          | Web view URL                                          | R        |                 |
| allow\_snap\_javascript\_sdk | Allow Snapchat Javascript SDK to autofill form fields | O        | true/false      |
| block\_preload               | Block Snapchat from preloading the web page           | O        | true/false      |

**app\_install\_properties** object must contain the following attributes

| Attribute         | Description          | Required | Possible Values   |
| ----------------- | -------------------- | -------- | ----------------- |
| app\_name         | Web view URL         | R        | 30 characters max |
| ios\_app\_id      | iOS App ID           | R\*      |                   |
| android\_app\_url | Google Play Store ID | R\*      |                   |
| icon\_media\_id   | Icon Media ID        | R        |                   |

\*At least one of either ios\_app\_id or android\_app\_url is required

**deep\_link\_properties** object must contain the following attributes

| Attribute                | Description                                                                                                                                         | Required                                                          |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| deep\_link\_uri          | Deep Link URL                                                                                                                                       | R                                                                 |
| app\_name                | App name                                                                                                                                            | R                                                                 |
| ios\_app\_id             | iOS App ID                                                                                                                                          | Optional but one of ios\_app\_id or android\_app\_url is required |
| android\_app\_url        | Google Play Store ID                                                                                                                                | Optional but one of ios\_app\_id or android\_app\_url is required |
| icon\_media\_id          | Icon Media ID                                                                                                                                       | R                                                                 |
| fallback\_type           | Type of fallback to be used when user doesn't have the app                                                                                          | O                                                                 |
| web\_view\_fallback\_url | Fallback web url to be used                                                                                                                         | O                                                                 |
| product\_page\_id        | Custom product page ID from iOS App Store. Only set when using a [Custom Product Page](https://developer.apple.com/app-store/custom-product-pages/) | O                                                                 |

> IMPORTANT! Shopify advertisers using the [Snapchat Ads App for Shopify](https://apps.shopify.com/snapchat-ads) will have their "snap\_campaign\_id" URL parameter set to a default, unique identifier for web view and deep link ads. This is to ensure proper attribution in the Shopify Admin Dashboard. The "snap\_campaign\_id" URL parameter cannot be overwritten by the Snapchat URL Macros builder or with url\_macro\_parameters.

Collection Ads only work on iOS, Android support is coming soon

## Create a Creative Element[​**](#create-a-creative-element "Copy to clipboard")

```
curl -X POST  \
  -d '{"creative_elements": [{"name":"Product 1 button", "type":"BUTTON", "description": "Product 1", "interaction_type":"WEB_VIEW", "title":"Best title", "button_properties":{"button_overlay_media_id":"008a5ae9-bcc1-4c2e-a3f1-7e924d582019"},"web_view_properties":{"url":"https://snapchat.com"}}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creative_elements
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5bee332000ff06b565385cab550001737e616473617069736300016275696c642d33373039663463642d312d3232302d3000010145",
  "creative_elements": [
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "f63bb5f5-471c-404f-8f0d-e5c1a003e4d9",
        "updated_at": "2018-11-16T03:01:52.907Z",
        "created_at": "2018-11-16T03:01:52.907Z",
        "name": "Product 1 button",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "title": "Best title",
        "description": "Product 1",
        "button_properties": {
          "button_overlay_media_id": "008a5ae9-bcc1-4c2e-a3f1-7e924d582019"
        },
        "web_view_properties": {
          "url": "https://snapchat.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": false
        }
      }
    }
  ]
}
```

## Create Multiple Creative Elements[​**](#create-multiple-creative-elements "Copy to clipboard")

```
curl -X POST  \
  -d '{"creative_elements": [{"name":"Product 1 button", "type":"BUTTON", "description": "Product 1", "interaction_type":"WEB_VIEW", "title":"Best title", "button_properties":{"button_overlay_media_id":"008a5ae9-bcc1-4c2e-a3f1-7e924d582019"},"web_view_properties":{"url":"https://snapchat.com"}}, {"name":"Product 2 button", "type":"BUTTON", "description": "Product 2", "interaction_type":"WEB_VIEW", "title":"Best title", "button_properties":{"button_overlay_media_id":"008a5ae9-bcc1-4c2e-a3f1-7e924d582012"},"web_view_properties":{"url":"https://snapchat2.com"}}, {"name":"Product 3 button", "type":"BUTTON", "description": "Product 3", "interaction_type":"WEB_VIEW", "title":"Best title", "button_properties":{"button_overlay_media_id":"008a5ae9-bcc1-4c2e-a3f1-7e924d582013"},"web_view_properties":{"url":"https://snapchat3.com"}}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creative_elements
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5bee33f200ff057a031dfee6af0001737e616473617069736300016275696c642d33373039663463642d312d3232302d300001011a",
  "creative_elements": [
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "70debf44-cb4b-4b5f-8828-bd2b68b9f0ca",
        "updated_at": "2018-11-16T03:05:23.241Z",
        "created_at": "2018-11-16T03:05:23.241Z",
        "name": "Product 1 button",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "title": "Best title",
        "description": "Product 1",
        "button_properties": {
          "button_overlay_media_id": "008a5ae9-bcc1-4c2e-a3f1-7e924d582019"
        },
        "web_view_properties": {
          "url": "https://snapchat.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": false
        }
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "a2d1c8a0-0466-4924-b769-7a7e6ed5be3d",
        "updated_at": "2018-11-16T03:05:23.241Z",
        "created_at": "2018-11-16T03:05:23.241Z",
        "name": "Product 2 button",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "title": "Best title",
        "description": "Product 2",
        "button_properties": {
          "button_overlay_media_id": "008a5ae9-bcc1-4c2e-a3f1-7e924d582012"
        },
        "web_view_properties": {
          "url": "https://snapchat.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": false
        }
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "4091233e-3351-405d-8684-a97e70c3b5da",
        "updated_at": "2018-11-16T03:05:23.242Z",
        "created_at": "2018-11-16T03:05:23.242Z",
        "name": "Product 3 button",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "title": "Best title",
        "description": "Product 3",
        "button_properties": {
          "button_overlay_media_id": "008a5ae9-bcc1-4c2e-a3f1-7e924d582013"
        },
        "web_view_properties": {
          "url": "https://snapchat.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": false
        }
      }
    }
  ]
}
```

Show more▼
