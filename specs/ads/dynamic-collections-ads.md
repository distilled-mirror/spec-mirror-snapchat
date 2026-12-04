# Dynamic Collections Ads Guide

Collection ads can be used to market products dynamically, these Ads can either be made fully Dynamic or partly Dynamic.

* A fully dynamic Collection ad selects both the top snap and the creative elements dynamically based on the associated Product Set.
* A partly dynamic Collection ad will have a static Top Snap Media (Video/Image), only the creative elements will be dynamically picked based on the associated product set.

Both variants of the Dynamic Collection Ad need an Interaction zone with 2-4 Creative Elements, the Creative Elements will dynamically select Products out of an associated Product Set.

Assuming you have an existing Product feed and Product set, the order of creation from the bottom of the hierarchy is:

1. Creative Elements
2. Interaction Zone
3. Dynamic Template
4. Creative
5. Ad Squad
6. Ad entity

## Product feed - Interaction support[​**](#product-feed---interaction-support "Copy to clipboard")

Before setting up the Creative Elements you should ensure the chosen interaction is supported by the product feed and product set you intend to use. The Product Search method along with the parameter ELIGIBLE\_AD\_TYPE can be used to evaluate this.

The three Ad formats supported by product search and ELIGIBLE\_AD\_TYPE are APP\_INSTALL, DEEP\_LINK\_ATTACHMENT and REMOTE\_WEBPAGE.

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"filter":{"AND":[{"ELIGIBLE_AD_TYPE":{"EQ":"DEEP_LINK_ATTACHMENT"}},{"PRODUCT_SET_ID":{"EQ":"8dc5f3ff-ab02-460b-bbbd-1ade8bb3da38"}},{"OR":[{"AVAILABILITY":{"EQ":"IN_STOCK"}},{"AVAILABILITY":{"EQ":"PREORDER"}},{"AVAILABILITY":{"EQ":"AVAILABLE_FOR_ORDER"}}]}]}}'
https://adsapi.snapchat.com/v1/catalogs/82225ba6-7559-4000-9663-bace8adff5f8/product_search?limit=0
```

```
{
  "request_status": "SUCCESS",
  "request_id": "5ff70e2b00ff08056236e672d10001737e616473617069736300016275696c642d33343532666138312d312d3431312d300001013d",
  "summary": {
    "total_products": {
      "count": "47",
      "relation": "EQ"
    }
  },
  "paging": {},
  "products": [
    { ...}
  ]
}
```

### HTTP Request[​**](#http-request "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/catalogs/{catalog_id}/product_search?limit=0`

## Creative Elements[​**](#creative-elements "Copy to clipboard")

The Creative element is a holder for the Product Feed images which will be picked dynamically from the Product set defined in dynamic\_render\_properties.product\_set\_id at the Creative level.

The Creative Element also specifies the interaction triggered when the user taps the Element (webview/app install/deep link) via the attribute interaction\_type.

Once the Creative Element entity has been created it cannot be updated.

### Attributes - Creative Element[​**](#attributes---creative-element "Copy to clipboard")

| Attribute         | Description                                    | Required | Possible Values                     |
| ----------------- | ---------------------------------------------- | -------- | ----------------------------------- |
| name              | Creative Element name                          | R        |                                     |
| type              |                                                | R        | BUTTON                              |
| title             | Creative Element title                         | O        |                                     |
| description       | Creative Element description                   | O        |                                     |
| interaction\_type | Defines the behaviour of the Creative Elements | R        | WEB\_VIEW, APP\_INSTALL, DEEP\_LINK |
| render\_type      |                                                | R        | DYNAMIC                             |

### HTTP Request[​**](#http-request-1 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creative_elements`

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"creative_elements":[{"name":"Product tile 1","type":"BUTTON","interaction_type":"WEB_VIEW","render_type":"DYNAMIC"},{"name":"Product tile 2","type":"BUTTON","interaction_type":"WEB_VIEW","render_type":"DYNAMIC"},{"name":"Product tile 3","type":"BUTTON","interaction_type":"WEB_VIEW","render_type":"DYNAMIC"}]}'
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/creative_elements
```

```
{
  "request_status": "SUCCESS",
  "request_id": "5fda1dd300ff0d787cd06ea62b0001737e616473617069736300016275696c642d66306132623635382d312d3430392d3200010160",
  "creative_elements": [
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "5bc30331-9428-46a6-8d4c-5093124c6d03",
        "updated_at": "2020-12-16T14:46:44.152Z",
        "created_at": "2020-12-16T14:46:44.152Z",
        "name": "Product tile 1",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "render_type": "DYNAMIC"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "83d7b96d-bdb1-4e46-83b2-1a6d61a36b56",
        "updated_at": "2020-12-16T14:46:44.454Z",
        "created_at": "2020-12-16T14:46:44.454Z",
        "name": "Product tile 2",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "render_type": "DYNAMIC"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative_element": {
        "id": "578e3f05-a87d-4af5-a389-55c086277dad",
        "updated_at": "2020-12-16T14:46:44.727Z",
        "created_at": "2020-12-16T14:46:44.727Z",
        "name": "Product tile 3",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "BUTTON",
        "interaction_type": "WEB_VIEW",
        "render_type": "DYNAMIC"
      }
    }
  ]
}
```

Show more▼

## Interaction Zones[​**](#interaction-zones "Copy to clipboard")

The Interaction zone is mainly a holder where the Dynamic Creative Elements will be shown, it also holds the call to action for the Snap Ad under the attribute headline. The 2-4 Creative Elements that are added to the Interaction Zone should have the same interaction\_type.

Once created the Interaction Zone entity cannot be updated.

### Attributes - Interaction Zone[​**](#attributes---interaction-zone "Copy to clipboard")

| Attribute          | Description                                                                                  | Required | Possible Values                                                                                                                                                                                           |
| ------------------ | -------------------------------------------------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name               | Interaction Zone name                                                                        | R        |                                                                                                                                                                                                           |
| render\_type       |                                                                                              | R        | DYNAMIC                                                                                                                                                                                                   |
| creative\_elements | An array of 2-4 Creative Element ids, these elements should be of the same interaction\_type | R        |                                                                                                                                                                                                           |
| headline           | This is used as the CTA for the Collection Ad                                                | R        | APPLY\_NOW, BOOK\_NOW, BUY\_TICKETS, DONATE, DOWNLOAD, GET\_NOW, INSTALL\_NOW, LISTEN, MORE, OPEN\_APP, ORDER\_NOW, PLAY, READ, RESPOND, SHOP\_NOW, SHOW, SHOWTIMES, SIGN\_UP, TRY, USE\_APP, VIEW, WATCH |

### HTTP Request[​**](#http-request-2 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/interaction_zones`

### Example - Interaction Zone[​**](#example---interaction-zone "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"interaction_zones":[{"name":"The Badger Shop Interaction Zone","render_type":"DYNAMIC","creative_element_ids":["5bc30331-9428-46a6-8d4c-5093124c6d03","83d7b96d-bdb1-4e46-83b2-1a6d61a36b56","578e3f05-a87d-4af5-a389-55c086277dad"],"headline":"MORE"}]}'
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/interaction_zones
```

```
{
  "request_status": "SUCCESS",
  "request_id": "5fda1f3300ff0c89632e43f2c20001737e616473617069736300016275696c642d66306132623635382d312d3430392d3200010128",
  "interaction_zones": [
    {
      "sub_request_status": "SUCCESS",
      "interaction_zone": {
        "id": "51d12f07-8690-4a41-b201-6a99335bbaa2",
        "updated_at": "2020-12-16T14:52:36.057Z",
        "created_at": "2020-12-16T14:52:36.057Z",
        "name": "The Badger Shop Interaction Zone",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "headline": "MORE",
        "creative_element_ids": [
          "5bc30331-9428-46a6-8d4c-5093124c6d03",
          "83d7b96d-bdb1-4e46-83b2-1a6d61a36b56",
          "578e3f05-a87d-4af5-a389-55c086277dad"
        ],
        "render_type": "DYNAMIC"
      }
    }
  ]
}
```

## Background Image[​**](#background-image "Copy to clipboard")

It's optional to use a background image for Dynamic Collection ad, if you wish to use a background image a specific type of Media entity has to be created and the ID of that Media attached to the to the Dynamic Template under the attribute `background_media_id`.

Background images can be in the JPG or PNG format, has to be of the dimensions 1080x1920 and be a maximum 2mb in file size.

### Attributes Media for Background Image[​**](#attributes-media-for-background-image "Copy to clipboard")

| Attribute       | Description                                     | Required | Possible Values              |
| --------------- | ----------------------------------------------- | -------- | ---------------------------- |
| name            | The name of the Media entity to be created      | Required |                              |
| type            | The type of Media to be created                 | Required | IMAGE                        |
| ad\_account\_id | The Ad Account that the Media will be creatd in | Required | Ad Account ID in UUID format |
| media\_usages   | Array of the intended media usages              | Required | \["BACKGROUND"]              |

### HTTP Request[​**](#http-request-3 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/media`

### Example - Media for Background usage[​**](#example---media-for-background-usage "Copy to clipboard")

The following request creates up a Media entity with `"media_usages": ["BACKGROUND"]`, after creation the Media file should be uploaded using the [Media upload](/marketing-api/Ads-API/media.md#upload-media---image) method.

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"media": [{"ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8","name" : "Orange Background Image 1080x1920","type": "IMAGE","media_usages": ["BACKGROUND"]}]}'
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/media
```

```
{
  "request_status": "SUCCESS",
  "request_id": "27975bd5-3056-47dd-823f-713597e462b9",
  "media": [
    {
      "sub_request_status": "SUCCESS",
      "media": {
        "id": "9183d577-6fa8-4867-89bc-95d488759fbb",
        "updated_at": "2020-12-16T15:15:06.233Z",
        "created_at": "2020-12-16T15:15:06.233Z",
        "name": "Orange Background Image 1080x1920",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "IMAGE",
        "media_status": "PENDING_UPLOAD",
        "is_demo_media": false,
        "visibility": "VISIBLE",
        "media_usages": ["BACKGROUND"]
      }
    }
  ]
}
```

## Dynamic Template[​**](#dynamic-template "Copy to clipboard")

The Dynamic Template for Collection Ad Creatives is defined in the `dynamic_render_properties` , the template has to define a `layout` value.

It's optional for a Collection Ad Creative to use a background image or background color, if the user adds a background image or background color this will be visible above and below the Creative Elements (thumbnails). It's not possible to set both a `background_color` and a `background_media_id`.

### Attributes Dynamic Template[​**](#attributes-dynamic-template "Copy to clipboard")

| Attribute             | Description                           | Required | Possible Values                                                    |
| --------------------- | ------------------------------------- | -------- | ------------------------------------------------------------------ |
| layout                |                                       | Required | AUTOMATIC, FILL\_WIDTH, FILL\_HEIGHT, TILT, HEADER, FIT            |
| background\_color     | Background colour of Dynamic Template | Optional | Hex colour represented as a three- or six-digit hexadecimal number |
| background\_media\_id | Media ID of Image used as background  | Optional | Media ID in UUID format                                            |

### HTTP Request[​**](#http-request-4 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/interaction_zones`

### Example - Dynamic Template with background\_media\_id[​**](#example---dynamic-template-with-background_media_id "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"dynamic_templates": [{"name": "Dynamic Template with background image","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8","ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","layout": "AUTOMATIC","text_fields": ["",""],"background_media_id":"31dbaca9-5f60-459b-996d-e8b17ece9691"}]}'
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/dynamic_templates
```

```
{
  "request_status": "SUCCESS",
  "request_id": "a8a92851-ab7f-4972-8b28-54121e515a7b",
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "7bd284f2-3b2a-4883-a305-2d751217f5d4",
        "updated_at": "2026-10-27T02:14:21.411Z",
        "created_at": "2026-10-27T02:14:21.411Z",
        "name": "Dynamic Template with background image",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "AUTOMATIC",
        "text_fields": ["", ""],
        "background_media_id": "31dbaca9-5f60-459b-996d-e8b17ece9691"
      }
    }
  ]
}
```

## Fully Dynamic Collection Ad Creative[​**](#fully-dynamic-collection-ad-creative "Copy to clipboard")

The Top Snap media will be a product picked dynamically based on the Product Catalog (product\_set) like in an ordinary Dynamic Product Ad.

The 2-4 Creative Elements displayed at the bottom of the Top Snap are inserted via the Interaction Zone and picked dynamically based on the Product Catalog (product\_set).

The `collection_properties.default_fallback_interaction_type` should match the `interaction_type` of the Creative Elements used in the Interaction Zone.

![Fully Dynamic Collection Ad Example](/assets/images/fully-dynamic-collection-ad-eb9842d59ccb65436c660824092043ff.png)

An example of a Fully Dynamic Collection Ad where the attribute `background_color` is set to `#FFFC00` in the Dynamic Template.

![Fully Dynamic Collection Ad with background color Example](/assets/images/multi-segment-background-color-e5424d244130f67646f846aa50d83cfd.png)

### Attributes - Collection Creative with Dynamic Top Snap[​**](#attributes---collection-creative-with-dynamic-top-snap "Copy to clipboard")

This table provides an overview of the Creative level attributes and the attributes of other entities which are required to set up the Fully Dynamic Collection Ad Creative.

| Attribute                                                   | Description                                    | Required | Possible Values                                                    |
| ----------------------------------------------------------- | ---------------------------------------------- | -------- | ------------------------------------------------------------------ |
| ad\_account\_id                                             | Ad Account ID                                  | R        |                                                                    |
| name                                                        | Creative name                                  | R        |                                                                    |
| type                                                        | Creative type                                  | R        | COLLECTION                                                         |
| headline                                                    | 34 characters max                              | R        |                                                                    |
| brand\_name                                                 | 25 characters max                              | R        |                                                                    |
| shareable                                                   | Allow Users to Share the Ad with Friends       | O        | true (default), false                                              |
| render\_type                                                | DYNAMIC                                        | R        |                                                                    |
| dynamic\_render\_properties.dynamic\_template\_id           | Dynamic Template ID                            | R        |                                                                    |
| dynamic\_render\_properties.product\_set\_id                | Product Set ID used for Products               | R        |                                                                    |
| dynamic\_render\_properties.background\_color               | Background colour of Dynamic Template          | O        | Hex colour represented as a three- or six-digit hexadecimal number |
| dynamic\_render\_properties.background\_media\_id           | Media ID of Image used as background           | O        | Media ID in UUID format                                            |
| collection\_properties.interaction\_zone\_id                | Interaction Zone ID                            | R        |                                                                    |
| collection\_properties.default\_fallback\_interaction\_type | Defines Interaction behaviour for the Creative | R        | WEB\_VIEW, APP\_INSTALL, DEEP\_LINK                                |

### HTTP Request[​**](#http-request-5 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Example - Fully Dynamic Collection Ad[​**](#example---fully-dynamic-collection-ad "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"creatives":[{"ad_account_id":"82225ba6-7559-4000-9663-bace8adff5f8","name":"Dynamic Collection Ad with Dynamic Top Snap","type":"COLLECTION","headline":"Badger Supplies","brand_name":"Badger Tunneling","shareable":true,"render_type":"DYNAMIC","dynamic_render_properties":{"dynamic_template_id":"013cb00d-7b8a-467a-a6be-614c269dafe2","product_set_id":"b6d35541-d5b6-4e06-a400-03f9937392cc"},"collection_properties":{"interaction_zone_id":"51d12f07-8690-4a41-b201-6a99335bbaa2","default_fallback_interaction_type":"WEB_VIEW"}}]}'
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/creatives
```

```
{
  "request_status": "SUCCESS",
  "request_id": "5fda234d00ff02f5557aba61770001737e616473617069736300016275696c642d66306132623635382d312d3430392d3200010123",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "de8a165e-f031-4a94-a56b-d0b5b4e1c20f",
        "updated_at": "2020-12-16T15:10:05.566Z",
        "created_at": "2020-12-16T15:10:05.566Z",
        "name": "Dynamic Collection Ad with Dynamic Top Snap",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "COLLECTION",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Badger Supplies",
        "brand_name": "Badger Tunneling",
        "render_type": "DYNAMIC",
        "dynamic_render_properties": {
          "dynamic_template_id": "013cb00d-7b8a-467a-a6be-614c269dafe2",
          "product_set_id": "b6d35541-d5b6-4e06-a400-03f9937392cc"
        },
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "collection_properties": {
          "interaction_zone_id": "51d12f07-8690-4a41-b201-6a99335bbaa2",
          "default_fallback_interaction_type": "WEB_VIEW"
        }
      }
    }
  ]
}
```

Show more▼

## Partly Dynamic Collection Ad[​**](#partly-dynamic-collection-ad "Copy to clipboard")

This type of ad is split into two different segments and is referred to as a Multi-segment Product Ad. It uses a mixture of static media (image/video) along with 2-4 products from the catalog.

The Top Snap media is uploaded as a separate Media (image/video) and has its own set of attributes at the Creative level (`WEB_VIEW`, `APP_INSTALL`, `DEEP_LINK`), this attribute should match the interaction\_type of the Creative Elements.

The 2-4 Creative Elements displayed at the bottom of the Top Snap are inserted via the Interaction Zone and picked dynamically based on the Product Catalog (product\_set).

The `collection_properties.default_fallback_interaction_type` should match the `interaction_type` of the Creative Elements used in the Interaction Zone.

### Multi-segment Dynamic Product Ad[​**](#multi-segment-dynamic-product-ad "Copy to clipboard")

The first segment shows the non-dynamic Media (Image/Video), the second segment shows 2-4 images out of the Catalog. Note that the Dynamic Template layout value does not affect this format, the layout stays the same no matter what the layout value is (`AUTOMATIC`, `FILL_WIDTH`, `FILL_HEIGHT`, `TILT`, `HEADER`, `FIT`).

A visual guide at the top of the Ad shows the user which segment they are currently seeing.

![Example Segment Ad Example](/assets/images/multi-segment-dpa-ad-ebe689946775247b74db5aa08db845e9.png)

Below is an example of where the 2nd segment uses a background image (`background_media_id`) defined in the Dynamic Template.

![Example Segment Ad with background image](/assets/images/multi-segment-background-image-5bab6411148bb51631e90a30b8bfdf7b.png)

### Attributes - Collection Creative with uploaded Top Snap[​**](#attributes---collection-creative-with-uploaded-top-snap "Copy to clipboard")

| Attribute                                                   | Description                                                       | Required | Possible Values                     |
| ----------------------------------------------------------- | ----------------------------------------------------------------- | -------- | ----------------------------------- |
| ad\_account\_id                                             | Ad Account ID                                                     | R        |                                     |
| name                                                        | Creative name                                                     | R        |                                     |
| type                                                        | Creative type                                                     | R        | COLLECTION                          |
| headline                                                    | 34 characters max                                                 | R        |                                     |
| brand\_name                                                 | 25 characters max                                                 | R        |                                     |
| shareable                                                   | Allow Users to Share the ad with Friends                          | O        | true (default), false               |
| render\_type                                                |                                                                   | R        | STATIC                              |
| top\_snap\_media\_id                                        | Media ID of Top Snap, the Media type can be either VIDEO or IMAGE | R        |                                     |
| dynamic\_render\_properties.product\_set\_id                | Product Set id                                                    | R        |                                     |
| collection\_properties.interaction\_zone\_id                | Interaction Zone id                                               | R        |                                     |
| collection\_properties.default\_fallback\_interaction\_type | Defines Interaction behaviour for the Creative                    | R        | WEB\_VIEW, APP\_INSTALL, DEEP\_LINK |

For a partly dynamic Collection Ad you need to specify the properties for the top snap, these properties are defined within the JSON of the collection\_properties and

### Webview attributes[​**](#webview-attributes "Copy to clipboard")

| Attribute                                                                 | Description                                 | Required | Possible Values       |
| ------------------------------------------------------------------------- | ------------------------------------------- | -------- | --------------------- |
| collection\_properties.web\_view\_properties.url                          | Web view URL                                | R        |                       |
| collection\_properties.web\_view\_properties.allow\_snap\_javascript\_sdk |                                             | O        | true, false (default) |
| collection\_properties.web\_view\_properties.use\_immersive\_mode         |                                             | O        | true, false (default) |
| collection\_properties.web\_view\_properties.block\_preload               | Block Snapchat from preloading the web page | O        | true, false (default) |

### App Install attributes[​**](#app-install-attributes "Copy to clipboard")

| Attribute                                                         | Description                                                                                         | Required |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | -------- |
| collection\_properties.app\_install\_properties.app\_name         | App name                                                                                            | R        |
| collection\_properties.app\_install\_properties.ios\_app\_id      | iOS App ID                                                                                          | R        |
| collection\_properties.app\_install\_properties.android\_app\_url | Google Play Store ID                                                                                | R        |
| collection\_properties.app\_install\_properties.icon\_media\_id   | Icon Media ID                                                                                       | R        |
| collection\_properties.app\_install\_properties.product\_page\_id | iOS App Store [Custom Product Page ID](https://developer.apple.com/app-store/custom-product-pages/) | O        |

### Deep Link attributes[​**](#deep-link-attributes "Copy to clipboard")

| Attribute                                                              | Description                                                                                         | Required | Possible Values         |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | -------- | ----------------------- |
| collection\_properties.deep\_link\_properties.deep\_link\_uri          | Deep link URL for App                                                                               | R        |                         |
| collection\_properties.deep\_link\_properties.app\_name                | App name                                                                                            | R        |                         |
| collection\_properties.deep\_link\_properties.ios\_app\_id             | iOS App ID                                                                                          | R        |                         |
| collection\_properties.deep\_link\_properties.android\_app\_url        | Google Play Store ID                                                                                | R        |                         |
| collection\_properties.deep\_link\_properties.icon\_media\_id          | Icon Media ID                                                                                       | R        |                         |
| collection\_properties.deep\_link\_properties.fallback\_type           | Behaviour for user that doesn’t have app installed                                                  | R        | APP\_INSTALL, WEB\_SITE |
| collection\_properties.deep\_link\_properties.web\_view\_fallback\_url | Required if fallback\_type is WEB\_SITE                                                             | R        |                         |
| collection\_properties.deep\_link\_properties.deep\_link\_uri          | Deep link URL for App                                                                               | R        |                         |
| collection\_properties.deep\_link\_properties.product\_page\_id        | iOS App Store [Custom Product Page ID](https://developer.apple.com/app-store/custom-product-pages/) | O        |                         |

### HTTP Request[​**](#http-request-6 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Example - Partly Dynamic Collection Ad[​**](#example---partly-dynamic-collection-ad "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"creatives":[{"ad_account_id":"82225ba6-7559-4000-9663-bace8adff5f8","name":"Dynamic Collection Ad with Static Top Snap","type":"COLLECTION","headline":"Badger Supplies","brand_name":"Badger Tunneling","shareable":true,"render_type":"STATIC","top_snap_media_id":"e02308fd-ab84-4b6e-8c71-4fe1fc2f1ae2","dynamic_render_properties":{"product_set_id":"b6d35541-d5b6-4e06-a400-03f9937392cc","dynamic_template_id":"75225ba6-7559-4000-9663-bace8adff33a"},"collection_properties":{"interaction_zone_id":"51d12f07-8690-4a41-b201-6a99335bbaa2","default_fallback_interaction_type":"WEB_VIEW","web_view_properties":{"url":"https://www.example.com/bookingfolder/linkedpage.html","allow_snap_javascript_sdk":false,"use_immersive_mode":false,"deep_link_urls":[],"block_preload":false}}}]}'
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/creatives
```

```
{
  "request_status": "SUCCESS",
  "request_id": "5fda252200ff00ff08972bb0da7a0001737e616473617069736300016275696c642d66306132623635382d312d3430392d3200010119",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "8eec06bd-d3fd-4841-b330-d04b82dfd862",
        "updated_at": "2020-12-16T15:17:54.396Z",
        "created_at": "2020-12-16T15:17:54.396Z",
        "name": "Dynamic Collection Ad with Static Top Snap",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "COLLECTION",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Badger Supplies",
        "brand_name": "Badger Tunneling",
        "render_type": "STATIC",
        "top_snap_media_id": "e02308fd-ab84-4b6e-8c71-4fe1fc2f1ae2",
        "dynamic_render_properties": {
          "product_set_id": "b6d35541-d5b6-4e06-a400-03f9937392cc",
          "dynamic_template_id": "75225ba6-7559-4000-9663-bace8adff33a"
        },
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "collection_properties": {
          "interaction_zone_id": "51d12f07-8690-4a41-b201-6a99335bbaa2",
          "default_fallback_interaction_type": "WEB_VIEW",
          "web_view_properties": {
            "url": "https://www.example.com/bookingfolder/linkedpage.html",
            "allow_snap_javascript_sdk": false,
            "use_immersive_mode": false,
            "deep_link_urls": [],
            "block_preload": false
          }
        }
      }
    }
  ]
}
```

Show more▼

## Ad Squad[​**](#ad-squad "Copy to clipboard")

The Ad Squad follows the exact requirements of an Ad Squad used for Dynamic Product Ads, there are no additional parameters for using Dynamic Collection Ads. Refer [Create Ad Squad](/marketing-api/Ads-API/ad-squads.md)

## Ad[​**](#ad "Copy to clipboard")

The Ad entity links the Creative and the Ad Squad together, the type and render\_type needs to use the below specified values, the only attribute that differs from Dynamic Product Ads is the type attribute which needs to be set to the value COLLECTION.

## Ad for Dynamic Collection Ad[​**](#ad-for-dynamic-collection-ad "Copy to clipboard")

| Attribute     | Description    | Required | Possible Values |
| ------------- | -------------- | -------- | --------------- |
| name          | Ad name        | R        |                 |
| ad\_squad\_id | Ad squad ID    | R        |                 |
| creative\_id  | Creative ID    | R        |                 |
| status        | Ad status      | R        | ACTIVE, PAUSED  |
| type          | Ad type        | R        | COLLECTION      |
| render\_type  | Rendering type | R        | DYNAMIC         |

Please refer to the [FAQ section](#dynamic-product-ads) for FAQs on Dynamic Collection Ads

### Example - Setting up a Dynamic Collection Ad[​**](#example---setting-up-a-dynamic-collection-ad "Copy to clipboard")

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{"ads":[{"id":"6fca9a40-08e9-44e4-8ac2-de40d604af1f","name":"Dynamic Collection Ad with Dynamic Top Snap","ad_squad_id":"ea47539a-dd29-4957-b24c-2624957fa7e7","creative_id":"de8a165e-f031-4a94-a56b-d0b5b4e1c20f","status":"ACTIVE","type":"COLLECTION","render_type":"DYNAMIC"}]}'
  https://adsapi.snapchat.com/v1/adsquads/ea47539a-dd29-4957-b24c-2624957fa7e7/ads
```

```
{
  "request_status": "SUCCESS",
  "request_id": "5fda26e300ff0eeb712b8d14d80001737e616473617069736300016275696c642d66306132623635382d312d3430392d3200010160",
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "e88eb5f7-d4da-4c8e-b1c8-d98f81ae3801",
        "updated_at": "2020-12-16T15:25:25.109Z",
        "created_at": "2020-12-16T15:25:25.109Z",
        "name": "Dynamic Collection Ad with Dynamic Top Snap",
        "ad_squad_id": "ea47539a-dd29-4957-b24c-2624957fa7e7",
        "creative_id": "de8a165e-f031-4a94-a56b-d0b5b4e1c20f",
        "status": "ACTIVE",
        "type": "COLLECTION",
        "render_type": "DYNAMIC",
        "review_status": "PENDING",
        "review_status_reasons": [],
        "delivery_status": [
          "INVALID_EFFECTIVE_INVALID",
          "INVALID_PENDING_REVIEW_STATUS"
        ]
      }
    }
  ]
}
```

## Carousel and Slideshow Templates[​**](#carousel-and-slideshow-templates "Copy to clipboard")

The Dynamic Collection Ad supports two different Creative experiences via Dynamic Templates, these experiences are activated by specifying CAROUSEL or SLIDESHOW as the `layout` type.

| layout    | Description                                                                 |
| --------- | --------------------------------------------------------------------------- |
| CAROUSEL  | Product images are displayed as thumbnails and rotated in a main image slot |
| SLIDESHOW | Product images are rotated in a main image slot                             |

## Example 1 - Create a CAROUSEL Dynamic Template[​**](#example-1---create-a-carousel-dynamic-template "Copy to clipboard")

```
curl -X POST \
  -d '{"dynamic_templates": [{"ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","name": "Dynamic Collection Carousel Template","ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","layout": "CAROUSEL","text_fields": ["title","price"]}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/dynamic_templates
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ee4011200ff030f7b28c958f70001737e616473617069736300016275696c642d32313965343130312d312d3335382d310001010a",
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "a523ad2d-226a-40c1-8645-4420cac49b76",
        "updated_at": "2020-06-12T22:26:26.638Z",
        "created_at": "2020-06-12T22:26:26.638Z",
        "name": "Dynamic Collection Carousel Template",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "CAROUSEL",
        "text_fields": ["title", "price"]
      }
    }
  ]
}
```

This request creates a Dynamic Template for a Dynamic Collection Ad using the CAROUSEL layout.

### HTTP Request[​**](#http-request-7 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/dynamic_templates`

### URL Parameters[​**](#url-parameters "Copy to clipboard")

| Parameter       | Description                                                         |
| --------------- | ------------------------------------------------------------------- |
| ad\_account\_id | The ID of the Ad Account where the Dynamic Template will be created |

## Example 2 - Create a SLIDESHOW Dynamic Template[​**](#example-2---create-a-slideshow-dynamic-template "Copy to clipboard")

```
curl -X POST \
  -d '{"dynamic_templates": [{"ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","name": "Dynamic Collection Carousel Template","ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html","layout": "SLIDESHOW","text_fields": ["title","price"]}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/dynamic_templates
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "5ee4011200ff030f7b28c958f70001737e616473617069736300016275696c642d32313965343130312d312d3335382d310001010a",
  "dynamic_templates": [
    {
      "sub_request_status": "SUCCESS",
      "dynamic_template": {
        "id": "a523ad2d-226a-40c1-8645-4420cac49b76",
        "updated_at": "2020-06-12T22:26:26.638Z",
        "created_at": "2020-06-12T22:26:26.638Z",
        "name": "Dynamic Collection Carousel Template",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "ios_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "android_url": "https://ads-interfaces.sc-cdn.net/adformats/templates/V2/index.html",
        "layout": "SLIDESHOW",
        "text_fields": ["title", "price"]
      }
    }
  ]
}
```

This request creates a Dynamic Template for a Dynamic Collection Ad using the CAROUSEL layout.

### HTTP Request[​**](#http-request-8 "Copy to clipboard")

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/dynamic_templates`

### URL Parameters[​**](#url-parameters-1 "Copy to clipboard")

| Parameter       | Description                                                         |
| --------------- | ------------------------------------------------------------------- |
| ad\_account\_id | The ID of the Ad Account where the Dynamic Template will be created |

## Showcase Experience[​**](#showcase-experience "Copy to clipboard")

The Showcase Experience for DPA collection Ads is a new format which delivers a native commerce experience on Snapchat. It allows users to swipe up to a collection of products, rendered natively, for a seamless, delightful shopping experience.

The setup for the Showcase Experience is identical to the DPA collection ads setup with creative elements, interaction zones, ad squads and ad objects. The primary difference is in the setup of the creative object.

### Showcase Creative[​**](#showcase-creative "Copy to clipboard")

The showcase creative is a creative of type COLLECTION and render\_type DYNAMIC. It contains a new property within collection\_properties called showcase\_properties.

```
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  -d '{
        "creatives": [
        {
            "ad_account_id": "497979f0-ed17-4971-8288-0548abcdcbca",
            "name": "Dynamic Collection Ad with Dynamic Top Snap for showcase API",
            "type": "COLLECTION",
            "headline": "Badger Supplies",
            "brand_name": "Badger Tunneling",
            "shareable": true,
            "render_type": "DYNAMIC",
            "dynamic_render_properties":
            {
                "dynamic_template_id": "186491f9-abcd-4322-9bf5-42bc0b2a79b8",
                "product_set_id": "0ae60e22-5764-abcd-88ad-5f77f8f286dd"
            },
            "collection_properties":
            {
                "interaction_zone_id": "618ef9f7-abcd-abcd-abcd-9b2eda44eb04",
                "default_fallback_interaction_type": "SHOWCASE",
                "showcase_properties": {
                           "product_set_id": "0ae60e22-abcd-abcd-88ad-5f77f8f286dd",
                           "interaction_type": "WEB_VIEW",
                           "callout_text": "20% off",
                           "web_view_properties": {
                           "url": "http://www.bananas.com"
                           }
                       }
            }
        }]
    }'
    https://adsapi.snapchat.com/v1/adaccounts/497979f0-ed17-4971-8278-054883f1cbca/creatives
```

Show more▼

```
{
  "request_status": "SUCCESS",
  "request_id": "60bff16b00ff09d211e5b48ed40001737e616473617069736300016275696c642d63313332343265352d312d3435332d3000010155",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "5970d72e-abcd-abcd-90f8-496f6091bb3b",
        "updated_at": "2021-06-08T22:38:35.974Z",
        "created_at": "2021-06-08T22:38:35.974Z",
        "created_by_app_id": "faaabe40-abcd-abcd-abcd-b88f802dc3d2",
        "created_by_user": "9b50736f-abcd-abcd-abcd-21f99554aa31",
        "last_updated_by_app_id": "faaabe40-abcd-abcd-837d-b88f802dc3d2",
        "last_updated_by_user": "9b50736f-abcd-abcd-abcd-21f99554aa31",
        "name": "Dynamic Collection Ad with Dynamic Top Snap for showcase API",
        "ad_account_id": "497979f0-abcd-abcd-abcd-054883f1cbca",
        "type": "COLLECTION",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Badger Supplies",
        "brand_name": "Badger Tunneling",
        "render_type": "DYNAMIC",
        "dynamic_render_properties": {
          "dynamic_template_id": "186491f9-abcd-abcd-abcd-42bc0b2a79b8",
          "product_set_id": "0ae60e22-abcd-abcd-abcd-5f77f8f286dd"
        },
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "collection_properties": {
          "interaction_zone_id": "618ef9f7-abcd-abcd-abcd-9b2eda44eb04",
          "default_fallback_interaction_type": "SHOWCASE",
          "showcase_properties": {
            "product_set_id": "0ae60e22-abcd-abcd-abcd-5f77f8f286dd",
            "interaction_type": "WEB_VIEW",
            "callout_text": "20% off",
            "web_view_properties": {
              "url": "http://www.baanas.com",
              "allow_snap_javascript_sdk": false,
              "use_immersive_mode": false,
              "deep_link_urls": [],
              "block_preload": false
            }
          }
        }
      }
    }
  ]
}
```

Show more▼

| Property Name          | Required                                      | Description                                                                                                                                                                                                                 | Possible Values                                                                                   |
| ---------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| product\_set\_id       | R                                             | The product set ID to be associated to generate the Showcase unit                                                                                                                                                           | Product set ID eg: 0ae60e22-5764-4d34-88ad-5f77f8f286ad                                           |
| interaction\_type      | R                                             |                                                                                                                                                                                                                             | WEB\_VIEW, DEEP\_LINK                                                                             |
| callout\_text          | O                                             | Text shown in the banner at the top of the Showcase experience Max length: 30                                                                                                                                               |                                                                                                   |
| web\_view\_properties  | Required when interaction\_type is web\_view  | Defines the url for “Shop Now” button Required when interaction\_type == WEB\_VIEW. Only url in web\_view\_properties can be used                                                                                           | refer to [web\_view\_properties](/marketing-api/Ads-API/creatives.md#web-view-properties) table   |
| deep\_link\_properties | Required when interaction\_type is deep\_link | Defines the url for “Shop Now” button Required when interaction\_type == DEEP\_LINK. Only deeplinkUri, iosAppId, AndroidAppUrl and webViewFallbackUrl in deep\_link\_properties can be used. FallbackType must be WEB\_SITE | refer to [deep\_link\_properties](/marketing-api/Ads-API/creatives.md#deep-link-properties) table |

### Validations[​**](#validations "Copy to clipboard")

Some important validations to take note of.

* showcase\_properties cannot be null
* For Web\_view and Deep\_link interaction types, the corresponding web\_view and deep\_link Properties are required
* The interaction\_type in the creativeElement should match the interaction\_type in showcase\_properties
* The product set ID must be the same in ad squad and the creative
* Ad Squad type must be SNAP\_ADS
* The ad squad targeting must be set to US only
* The ad squad optimization goal can be one of the following - IMPRESSIONS || SWIPES || VIDEO\_VIEWS || VIDEO\_VIEWS\_15\_SEC || PIXEL\_PURCHASE || PIXEL\_SIGNUP || PIXEL\_PAGE\_VIEW || PIXEL\_ADD\_TO\_CART
* The Ad Squad Billing Event must be IMPRESSIONS
