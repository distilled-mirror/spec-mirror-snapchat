# Creatives

A *Creative* is the combination of one or more pieces of media. *Creative* is owned by an *Ad Account* and can be used by multiple *Ads* simultaneously.

See dedicated sections for examples on how to set up and launch [Lens Creatives](/marketing-api/Ads-API/lenses.md).

To add a poll, a countdown, or a promotional code to a Snap Ad, see [Stickers](/marketing-api/Ads-API/stickers.md) for requirements and example requests.

For pharmaceutical disclosure links, see [Pharma Disclaimers](/marketing-api/Ads-API/pharma-disclaimers.md).

### Attributes

| Attribute                   | Description                                                                                                                                                                                                                                                                                                   | Required                         | Possible Values                                                                                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id             | Ad Account ID                                                                                                                                                                                                                                                                                                 | R                                |                                                                                                                                                                                                           |
| brand\_name                 | Brand Name, when a profile\_properties are attached the brand\_name becomes optional as the Public Profile name is used instead, if brand\_name used it will overwrite the Public Profile name                                                                                                                | O                                | max length: 32 characters                                                                                                                                                                                 |
| call\_to\_action            | Call to Action                                                                                                                                                                                                                                                                                                | O                                | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping)                                                                    |
| favorite\_display\_mode     | Allows users to favorite the Creative within the Snapchat App                                                                                                                                                                                                                                                 | O                                | SHOW, HIDE                                                                                                                                                                                                |
| offer\_disclaimer\_id       | The [Offer Disclaimer](#managing-offer-disclaimers) ID to be associated with the creative                                                                                                                                                                                                                     | O                                |                                                                                                                                                                                                           |
| cta\_color\_display\_mode   | Defines the colour of the Call-to-action button, a prerequisite is that the Creative uses **profile\_properties** with a **profile\_id** , see the [CTA Color Display Mode behaviour table](/marketing-api/Ads-API/creatives.md#cta-color-display-mode-behaviour) for full description of the different modes | O                                | DEFAULT\_COLOR , AUTO\_COLOR\_DETECTION                                                                                                                                                                   |
| headline                    | Headline (displayed under brand name)                                                                                                                                                                                                                                                                         | R                                | max length: 34 characters                                                                                                                                                                                 |
| shareable                   | Allow Users to Share with Friends                                                                                                                                                                                                                                                                             | O                                | true (default), false                                                                                                                                                                                     |
| stickers                    | Sticker configurations for the creative. See [Stickers](/marketing-api/Ads-API/stickers.md) for supported types, requirements, and examples.                                                                                                                                                                  | O                                | Array of sticker objects                                                                                                                                                                                  |
| name                        | Creative name                                                                                                                                                                                                                                                                                                 | R                                | max length: 375 characters                                                                                                                                                                                |
| top\_snap\_media\_id        | Top Snap Media ID                                                                                                                                                                                                                                                                                             | R                                |                                                                                                                                                                                                           |
| top\_snap\_crop\_position   | Top Snap Crop Position                                                                                                                                                                                                                                                                                        | O                                | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                                                                                                  |
| type                        | Creative Type                                                                                                                                                                                                                                                                                                 | R                                | SNAP\_AD, APP\_INSTALL, WEB\_VIEW, DEEP\_LINK, AD\_TO\_LENS, AD\_TO\_CALL, AD\_TO\_MESSAGE, PREVIEW, COMPOSITE, LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, COLLECTION, LEAD\_GENERATION |
| forced\_view\_eligibility   | Indicates whether Creative can be used as a Commercial                                                                                                                                                                                                                                                        | O                                | FULL\_DURATION, SIX\_SECONDS, NONE                                                                                                                                                                        |
| preview\_creative\_id       | ID of the preview creative                                                                                                                                                                                                                                                                                    | R (For Story Ads)                |                                                                                                                                                                                                           |
| ad\_product                 | Type of Ad Product                                                                                                                                                                                                                                                                                            | Required only for R\&F creatives | SNAP\_AD (default), LENS, FILTER                                                                                                                                                                          |
| profile\_properties         | Contains the profile ID to be associated with the creative                                                                                                                                                                                                                                                    | R                                | See [Attaching a Public Profile to a Creative](/marketing-api/Ads-API/creatives.md#attaching-a-public-profile-to-a-creative)                                                                              |
| chat\_properties            | Optional for Creative type WEB\_VIEW, APP\_INSTALL, COMPOSITE                                                                                                                                                                                                                                                 | O                                | See [Chat Properties](/marketing-api/Ads-API/creatives.md#chat-properties)                                                                                                                                |
| web\_view\_properties       | Required for Creative type WEB\_VIEW                                                                                                                                                                                                                                                                          | R                                | See [web\_view\_properties](/marketing-api/Ads-API/creatives.md#additional-attributes-1)                                                                                                                  |
| app\_install\_properties    | Required for Creative type APP\_INSTALL                                                                                                                                                                                                                                                                       | R                                | See [app\_install\_properties](/marketing-api/Ads-API/creatives.md#additional-attributes)                                                                                                                 |
| deep\_link\_properties      | Required for Creative type DEEP\_LINK                                                                                                                                                                                                                                                                         | R                                | See [deep\_link\_properties](/marketing-api/Ads-API/creatives.md#additional-attributes-2)                                                                                                                 |
| ad\_to\_lens\_properties    | Required for Creative type AD\_TO\_LENS                                                                                                                                                                                                                                                                       | R                                | See [ad\_to\_lens\_properties](/marketing-api/Ads-API/creatives.md#additional-attributes-3)                                                                                                               |
| ad\_to\_call\_properties    | Required for Creative type AD\_TO\_CALL                                                                                                                                                                                                                                                                       | R                                | See [ad\_to\_call\_properties](/marketing-api/Ads-API/creatives.md#additional-attributes-4)                                                                                                               |
| ad\_to\_message\_properties | Required for Creative type AD\_TO\_MESSAGE                                                                                                                                                                                                                                                                    | R                                | See [ad\_to\_message\_properties](/marketing-api/Ads-API/creatives.md#additional-attributes-5)                                                                                                            |
| lead\_generation\_form\_id  | Required for Creative type LEAD\_GENERATION                                                                                                                                                                                                                                                                   | R                                | See [Lead Generation Ads Guide](/marketing-api/Ads-API/lead-generation-ads.md#creating-a-lead-generation-creative-using-a-lead-generation-form)                                                           |
| reminder\_properties        | Required for Creative type REMINDER                                                                                                                                                                                                                                                                           | R                                | See [reminder\_properties](/marketing-api/Ads-API/creatives.md#create-a-snap-ad-with-reminder-attachment)                                                                                                 |
| creator\_partnership\_type  | Required for Partnership ad creative                                                                                                                                                                                                                                                                          | R                                | AD\_PARTNERSHIP, BRAND\_PARTNERSHIP<br />See [Create a partnership ad creative](/marketing-api/Ads-API/creatives.md#create-a-partnership-ad-creative)                                                     |

## Creative Types and attachments

### Creative Types

| Name                          | Creative type                                                                    | Description                                                                                                                        |
| ----------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Snap Ad                       | SNAP\_AD                                                                         | A Snap Ad comprised of a Top Snap only, latest [Video/Image specs](https://businesshelp.snapchat.com/en-US/article/top-snap-specs) |
| Snap Ad with attachment       | APP\_INSTALL, WEB\_VIEW, DEEP\_LINK, AD\_TO\_LENS, AD\_TO\_CALL, AD\_TO\_MESSAGE | See below for list of all attachments                                                                                              |
| Snap Ad for 'Sponsored Snaps' | WEB\_VIEW, APP\_INSTALL, COMPOSITE                                               | Enables behaviour in Chat tab, [see `chat_properties`](/marketing-api/Ads-API/creatives.md#chat-properties)                        |
| Story Ad                      | COMPOSITE                                                                        | Story Ad Creatives require a PREVIEW creative                                                                                      |
| Collection Ad                 | COLLECTION                                                                       |                                                                                                                                    |
| Lens                          | LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK                      | See section on [Lens](/marketing-api/Ads-API/lenses.md) creatives for specs and references                                         |

A basic Snap Ad is comprised of a *top snap* only. Snap Ads can be enhanced by using one of the following attachments:

### Creative Type to Call To Actions Mapping

| Creative type      | Call To Actions                                                                                                                                                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| APP\_INSTALL       | BOOK\_NOW, DONATE, DOWNLOAD, GET\_NOW, INSTALL\_NOW, ORDER\_NOW, PLAY, SHOP\_NOW, SIGN\_UP, TRY, USE\_APP, VIEW, WATCH, VOTE, DIRECTIONS, PLAY\_GAME                                                                                           |
| LENS\_APP\_INSTALL | BOOK\_NOW, DONATE, DOWNLOAD, GET\_NOW, INSTALL\_NOW, ORDER\_NOW, PLAY, SHOP\_NOW, SIGN\_UP, TRY, USE\_APP, WATCH, PLAY\_GAME, DIRECTIONS, VIEW\_MENU, VOTE                                                                                     |
| DEEP\_LINK         | DONATE, PLAY, SHOP\_NOW, SIGN\_UP, USE\_APP, MORE, OPEN\_APP, TRY, WATCH, VIEW\_PROFILE, VOTE, DIRECTIONS, PRE\_REGISTER, PLAY\_GAME, DOWNLOAD, INSTALL\_NOW, GET\_NOW, BOOK\_NOW, ORDER\_NOW, \*FOLLOW, VIEW, \*\*CHAT                        |
| LEAD\_GENERATION   | APPLY\_NOW, MORE, BOOK\_NOW, GET\_NOW, SIGN\_UP, TEST\_DRIVE, REQUEST\_APPOINTMENT, REQUEST\_QUOTE, FREE\_TRIAL, CLAIM\_SAMPLE, GET\_COUPON                                                                                                    |
| LENS\_DEEP\_LINK   | DONATE, PLAY, SHOP\_NOW, SIGN\_UP, USE\_APP, MORE, OPEN\_APP, TRY, WATCH, VIEW\_PROFILE, VOTE, DIRECTIONS, VIEW\_MENU, PRE\_REGISTER, PLAY\_GAME, DOWNLOAD, INSTALL\_NOW, GET\_NOW, BOOK\_NOW, ORDER\_NOW, \*FOLLOW, \*\*CHAT                  |
| WEB\_VIEW          | APPLY\_NOW, MORE, ORDER\_NOW, PLAY, READ, SHOP\_NOW, SHOW, SIGN\_UP, VIEW, SHOW, WATCH, DONATE, APPLY\_NOW, ORDER\_NOW, BUY\_TICKETS, SHOWTIMES, BOOK\_NOW, GET\_NOW, LISTEN, TRY, VOTE, VIEW\_MENU, PRE\_REGISTER, PLAY\_GAME, REQUEST\_QUOTE |
| LENS\_WEB\_VIEW    | APPLY\_NOW, MORE, ORDER\_NOW, PLAY, READ, SHOP\_NOW, SHOW, SIGN\_UP, VIEW, SHOW, WATCH, DONATE, APPLY\_NOW, ORDER\_NOW, BUY\_TICKETS, SHOWTIMES, BOOK\_NOW, GET\_NOW, LISTEN, TRY, VOTE, DIRECTIONS, VIEW\_MENU, PRE\_REGISTER, PLAY\_GAME     |
| AD\_TO\_LENS       | PLAY, TRY, SHOP\_NOW, VOTE                                                                                                                                                                                                                     |
| AD\_TO\_MESSAGE    | MESSAGE\_NOW, OPEN\_APP                                                                                                                                                                                                                        |
| AD\_TO\_CALL       | CALL\_NOW, OPEN\_APP                                                                                                                                                                                                                           |
| AD\_TO\_PLACE      | SEE\_PLACE, DIRECTIONS, VIEW\_MENU, BOOK\_NOW, CALL\_NOW, GET\_NOW, ORDER\_NOW                                                                                                                                                                 |
| REMINDER           | REMIND\_ME                                                                                                                                                                                                                                     |

\*FOLLOW can only be used with a Creative which use `"deep_link_properties": { "deep_link_uri": "snapchat://add/{{SNAPCHAT_USERNAME}}" }` see [example](/marketing-api/Ads-API/creatives.md#example-2---deep-linking-to-a-snapchat-public-profile-page)<br />\*\*CHAT can only be used with a Creative with a public profile id where the Public Profile entity has the settings `"profile_tier":"TIER_PUBLIC_OFFICIAL"` and `"internal_profile_category":"BUSINESS"`

### CTA Color Display Mode behaviour

This table explains how the behaviour of the **cta\_color\_display\_mode** attribute.

| Scenario                                          | Value                                                | Behaviour                                              |
| ------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| cta\_color\_display\_mode set to default color    | ”cta\_color\_display\_mode”:”DEFAULT\_COLOR”         | CTA button uses white background and black text string |
| cta\_color\_display\_mode set to extract color    | ”cta\_color\_display\_mode”:”AUTO\_COLOR\_DETECTION” | CTA button uses color extracted from Profile logo      |
| cta\_color\_display\_mode is left out on creation | -                                                    | CTA button uses color extracted from Profile logo      |

### Attachments

| Name                   | Creative type    | Description                                  |
| ---------------------- | ---------------- | -------------------------------------------- |
| Web View attachment    | WEB\_VIEW        | Creative requires `web_view_properties`      |
| App Install attachment | APP\_INSTALL     | Creative requires `app_install_properties`   |
| Deep Link attachment   | DEEP\_LINK       | Creative requires `deep_link_properties`     |
| Lens attachment        | AD\_TO\_LENS     | Creative requires `ad_to_lens_properties`    |
| Call attachment        | AD\_TO\_CALL     | Creative requires `ad_to_call_properties`    |
| Text attachment        | AD\_TO\_MESSAGE  | Creative requires `ad_to_message_properties` |
| Lead Generation form   | LEAD\_GENERATION | Creative requires `lead_generation_form_id`  |
| Reminder attachment    | REMINDER         | Creative requires `reminder_properties`      |

## Chat Properties

A Creative that contains the `chat_properties` attribute can have it's behaviour tailored for the chat tab where a user may open the Creative and interact with the Creative by sending it a message.

The required conditions to use the `chat_properties` are the following:

* Creative `type` is WEB\_VIEW, APP\_INSTALL, COMPOSITE
* A Public Profile ID needs to be attached to the Creative via `profile_properties`
* When `chat_properties` is added to a COMPOSITE (Story) creative, none of the Creatives listed in the `composite_properties` under `creative_ids` are allowed to have `chat_properties` declared on them.

Visuals of Branded Chat Background (`wallpaper_media_id`), chat message (`additional_messages`) and auto responses(`default_responses`) can be viewed in the [Help Centre article for Ads in Chat](https://businesshelp.snapchat.com/s/article/ads-in-chat).

### Attributes

**chat\_properties**

| Attribute                      | Description                                                                                                                                                                                                                                                           | Required | Possible Values                                                |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------- |
| wallpaper\_media\_id           | ID of Media entity to be used as the chat wallpaper                                                                                                                                                                                                                   | O        | ID of Media of `type` IMAGE with dimensions 1080 x 1920 pixels |
| default\_responses             | Array containing one message that gets sent to the user if the user sends a message to the brand in the chat screen.                                                                                                                                                  | O        | see default\_responses                                         |
| additional\_messages           | Array containing one message that gets sent in the chat screen if the user opens the chat pane after viewing the main image/video snap. Can currently only use Text.                                                                                                  | O        | see additional\_messages                                       |
| response\_interaction\_setting | How the client should allow the user to interact with the ad in the Chat screen, NO\_USER\_INPUT means no response is defined, SEND\_DEFAULT\_UNLIMITED means that the response defined in `default_responses` gets sent each time the user sends a message to the ad | O        | NO\_USER\_INPUT, SEND\_DEFAULT\_UNLIMITED                      |

**additional\_messages**

| Attribute           | Description                                                                                                                   | Required | Possible Values    |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------ |
| chat\_message\_type | Defines the message that gets sent in the chat screen if the user opens the chat pane after viewing the main image/video snap | O        | TEXT               |
| text                |                                                                                                                               |          | Max 500 characters |

**default\_responses**

| Attribute           | Description                                                                                                | Required                                                    | Possible Values                |
| ------------------- | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------ |
| chat\_message\_type | Defines the default response type sent to user if the user sends a message to the brand in the chat screen | O                                                           | TEXT, EXTERNAL\_MEDIA\_MESSAGE |
| text                |                                                                                                            | Required if chat\_message\_type is TEXT                     | Max length: 500 characters     |
| media\_id           | A Media of the type VIDEO that conforms to Top Snap Media spec.                                            | Required if chat\_message\_type is EXTERNAL\_MEDIA\_MESSAGE |                                |

### Example 1 - WEB\_VIEW Creative with additional message only

This example sets up a Creative with additional message only.

The initial message is held in `additional_messages` , this is an array with exactly one entry that holds the initial message displayed when the user clicks the message, this `chat_message_type` can only be TEXT (500 chars max).

Since there is no response to user messaging the `response_interaction_setting` is set to NO\_USER\_INPUT

> Example request

```shell
curl -X POST  \
  -d '{"creatives": [{"name": "Sponsored Snap - Additional message only","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","type": "WEB_VIEW","shareable": true,"forced_view_eligibility": "FULL_DURATION","headline": "AR glasses powered by Snap OS","call_to_action": "GET_NOW","cta_color_display_mode": "AUTO_COLOR_DETECTION","render_type": "STATIC","top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b","top_snap_crop_position": "MIDDLE","web_view_properties": {"url": "https://spectacles.com","allow_snap_javascript_sdk": false,"use_immersive_mode": false, "deep_link_urls": [],"block_preload": true,"web_browser_type": "SNAP"},"ad_product": "SNAP_AD","profile_properties": {"profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"},"chat_properties": {"additional_messages": [{"chat_message_type": "TEXT","text": "Designed to get more people, closer over the things they love, together."}],"response_interaction_setting": "NO_USER_INPUT"}}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5bac463a-52fa-4abb-b401-e68b7ac993fa",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "7d4ce4d3-db51-4b9c-8841-0992fc589484",
        "updated_at": "2025-02-11T18:13:41.197Z",
        "created_at": "2025-02-11T18:13:41.197Z",
        "name": "Sponsored Snap - No Response",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "forced_view_eligibility": "FULL_DURATION",
        "headline": "AR glasses powered by Snap OS",
        "call_to_action": "GET_NOW",
        "cta_color_display_mode": "AUTO_COLOR_DETECTION",
        "render_type": "STATIC",
        "top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://spectacles.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": true,
          "web_browser_type": "SNAP"
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "semantic_id": "1686359025",
        "chat_properties": {
          "additional_messages": [
            {
              "chat_message_type": "TEXT",
              "text": "Designed to get more people, closer over the things they love, together."
            }
          ],
          "response_interaction_setting": "NO_USER_INPUT"
        }
      }
    }
  ]
}
```

### Example 2 - WEB\_VIEW Creative with additional message, Wallpaper and TEXT response

This example sets up a creative with initial message a wallpaper media id and a TEXT response if the user sends a message in response to the Snap.

`additional_messages` is an array with exactly one entry that holds the initial message. The `chat_message_type` can only be TEXT (500 chars max).

Since there is a response to user messaging the `response_interaction_setting` is set to SEND\_DEFAULT\_UNLIMITED, `default_responses` is an array with exactly one entry that holds the message if the user responds to the Snap, in this case the `chat_message_type` is TEXT.

> Example request

```shell
curl -X POST  \
  -d '{"creatives": [{"name": "Sponsored Snap - Additional message - Wallpaper - Text Response","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","type": "WEB_VIEW","shareable": true,"forced_view_eligibility": "FULL_DURATION","headline": "AR glasses powered by Snap OS","call_to_action": "GET_NOW","cta_color_display_mode": "AUTO_COLOR_DETECTION","render_type": "STATIC","top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b","top_snap_crop_position": "MIDDLE","web_view_properties": {"url": "https://spectacles.com","allow_snap_javascript_sdk": false,"use_immersive_mode": false,"deep_link_urls": [],"block_preload": true,"web_browser_type": "SNAP"},"ad_product": "SNAP_AD","profile_properties": {"profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"},"semantic_id": "-473404883","creator_partnership_type": "NONE","chat_properties": {"wallpaper_media_id": "aa430769-8586-4836-8c35-d237405a5d81","default_responses": [{"chat_message_type": "TEXT","text": "Spectacles are standalone, see-through AR glasses powered by Snap OS. Use My AI, launch immersive Lenses, and extend your Snapchat experience into three dimensions."}],"additional_messages": [{"chat_message_type": "TEXT","text": "Designed to get more people, closer over the things they love, together."}],"response_interaction_setting": "SEND_DEFAULT_UNLIMITED"}}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "e7fa54a1-4fb4-416a-9b4e-1e68e204315f",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "00ef1041-0a4e-40fa-bf7d-44aec1451e59",
        "updated_at": "2025-02-11T18:48:22.392Z",
        "created_at": "2025-02-11T18:48:22.392Z",
        "name": "Sponsored Snap - Additional message - Wallpaper - Text Response",
        "ad_account_id": "22225ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "forced_view_eligibility": "FULL_DURATION",
        "headline": "AR glasses powered by Snap OS",
        "call_to_action": "GET_NOW",
        "cta_color_display_mode": "AUTO_COLOR_DETECTION",
        "render_type": "STATIC",
        "top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://spectacles.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": true,
          "web_browser_type": "SNAP"
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "semantic_id": "1990168181",
        "creator_partnership_type": "NONE",
        "chat_properties": {
          "wallpaper_media_id": "aa430769-8586-4836-8c35-d237405a5d81",
          "default_responses": [
            {
              "chat_message_type": "TEXT",
              "text": "Spectacles are standalone, see-through AR glasses powered by Snap OS. Use My AI, launch immersive Lenses, and extend your Snapchat experience into three dimensions."
            }
          ],
          "additional_messages": [
            {
              "chat_message_type": "TEXT",
              "text": "Designed to get more people, closer over the things they love, together."
            }
          ],
          "response_interaction_setting": "SEND_DEFAULT_UNLIMITED"
        }
      }
    }
  ]
}
```

### Example 3 - WEB\_VIEW Creative with additional message, wallpaper and VIDEO response

This example sets up a Creative with an additional message, a wallpaper media id and an EXTERNAL\_MEDIA\_MESSAGE (Top Snap Video) response if the user sends a message to the Snap.

`additional_messages` is an array with exactly one entry that holds the initial message. The `chat_message_type` can only be TEXT (500 chars max).

Since there is a response to user messages the `response_interaction_setting` is set to SEND\_DEFAULT\_UNLIMITED, the response is held in `default_responses`, an array with exactly one entry that holds the message which is sent if the user responds to the Snap. In this case the `chat_message_type` is EXTERNAL\_MEDIA\_MESSAGE and the media\_id is a media of the type VIDEO.

> Example request

```shell
curl -X POST  \
  -d '{"creatives": [{"name": "Sponsored Snap - Additional message - Wallpaper - VIDEO response","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","type": "WEB_VIEW","packaging_status": "SUCCESS","review_status": "APPROVED","review_status_details": "","shareable": true,"forced_view_eligibility": "NONE","headline": "AR glasses powered by Snap OS","call_to_action": "GET_NOW","cta_color_display_mode": "AUTO_COLOR_DETECTION","render_type": "STATIC","top_snap_media_id": "c9889dc4-7777-495a-b67a-737dd2fd22c4","top_snap_crop_position": "MIDDLE","web_view_properties": {"url": "https://spectacles.com","allow_snap_javascript_sdk": false,"use_immersive_mode": false,"deep_link_urls": [],"block_preload": true,"web_browser_type": "SNAP"},"ad_product": "SNAP_AD","profile_properties": {"profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"},"semantic_id": "173323969","creator_partnership_type": "NONE","chat_properties": {"wallpaper_media_id": "aa430769-8586-4836-8c35-d237405a5d81","default_responses": [{"chat_message_type": "EXTERNAL_MEDIA_MESSAGE","media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b"}],"additional_messages": [{"chat_message_type": "TEXT","text": "Designed to get more people, closer over the things they love, together."}],"response_interaction_setting": "SEND_DEFAULT_UNLIMITED"}}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "52c0ecc3-4127-4361-a1c5-3eb0a796237b",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "70cefb62-38a9-46d6-b4d0-1e5d305263fa",
        "updated_at": "2025-02-11T18:55:53.947Z",
        "created_at": "2025-02-11T18:55:53.947Z",
        "name": "Sponsored Snap - Additional message - Wallpaper - VIDEO response",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "forced_view_eligibility": "NONE",
        "headline": "AR glasses powered by Snap OS",
        "call_to_action": "GET_NOW",
        "cta_color_display_mode": "AUTO_COLOR_DETECTION",
        "render_type": "STATIC",
        "top_snap_media_id": "c9889dc4-7777-495a-b67a-737dd2fd22c4",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://spectacles.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": true,
          "web_browser_type": "SNAP"
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "semantic_id": "1404216237",
        "creator_partnership_type": "NONE",
        "chat_properties": {
          "wallpaper_media_id": "aa430769-8586-4836-8c35-d237405a5d81",
          "default_responses": [
            {
              "chat_message_type": "EXTERNAL_MEDIA_MESSAGE",
              "media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b"
            }
          ],
          "additional_messages": [
            {
              "chat_message_type": "TEXT",
              "text": "Designed to get more people, closer over the things they love, together."
            }
          ],
          "response_interaction_setting": "SEND_DEFAULT_UNLIMITED"
        }
      }
    }
  ]
}
```

## Create a Snap Ad

| Attribute                 | Description                                                                                                                                                                      | Required | Possible Values                                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                                                                                                                                                                    | R        |                                                                                                                              |
| profile\_properties       | This attribute specifies the Public Profile to be attached to the Creative, users can tap the profile and visit the profile page                                                 | R        | See [Attaching a Public Profile to a Creative](/marketing-api/Ads-API/creatives.md#attaching-a-public-profile-to-a-creative) |
| headline                  | Headline (displayed under brand name)                                                                                                                                            | R        | 34 characters max                                                                                                            |
| shareable                 | Allow Users to Share with Friends                                                                                                                                                | O        | true (default), false                                                                                                        |
| name                      | Creative name                                                                                                                                                                    | R        |                                                                                                                              |
| top\_snap\_media\_id      | Top Snap Media ID                                                                                                                                                                | R        |                                                                                                                              |
| top\_snap\_crop\_position | Top Snap Crop Position                                                                                                                                                           | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                     |
| type                      | Creative Type                                                                                                                                                                    | R        | SNAP\_AD                                                                                                                     |
| forced\_view\_eligibility | Indicates whether Creative can be used as a Commercial, see [Commercials](/marketing-api/Ads-API/commercials.md) section for instructions on how to determine and set this value | O        | FULL\_DURATION, SIX\_SECONDS, NONE                                                                                           |

```shell
curl -X POST  \
  -d '{"creatives": [{"ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74", "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837", "name": "Health Creative","profile_properties": {"profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"}, "type": "SNAP_AD", "headline": "Healthy Living", "shareable": true}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "57b0136f00ff085e3d63d358a20001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010108",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "updated_at": "2026-08-14T06:45:04.300Z",
        "created_at": "2026-08-14T06:45:04.300Z",
        "name": "Health Creative",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "SNAP_AD",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "headline": "Healthy Living",
        "shareable": true,
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE"
      }
    }
  ]
}
```

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Create a Snap Ad with App Install attachment

App Install attachments allow users to swipe up and download the advertised app. For games there is an option to use a Media entity of the type PLAYABLE to allow users to test the game prior to installing it.

### Attributes

| Attribute                 | Description                                                                                                                                                                                               | Required | Possible Values                                                                                                                        |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                                                                                                                                                                                             | R        |                                                                                                                                        |
| brand\_name               | Brand Name                                                                                                                                                                                                | R        | 32 characters max                                                                                                                      |
| call\_to\_action          | Call to Action                                                                                                                                                                                            | O        | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| headline                  | Headline (displayed under brand name)                                                                                                                                                                     | R        | 34 characters max                                                                                                                      |
| shareable                 | Allow Users to Share with Friends                                                                                                                                                                         | O        | true (default), false                                                                                                                  |
| name                      | Creative name                                                                                                                                                                                             | R        |                                                                                                                                        |
| top\_snap\_media\_id      | Top Snap Media ID                                                                                                                                                                                         | R        |                                                                                                                                        |
| top\_snap\_crop\_position | Top Snap Crop Position                                                                                                                                                                                    | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                               |
| type                      | Creative Type                                                                                                                                                                                             | R        | APP\_INSTALL                                                                                                                           |
| forced\_view\_eligibility | Indicates whether Creative can be used as a Commercial, see [Commercials](/marketing-api/Ads-API/commercials.md) section for instructions on how to determine and set this value                          | O        | FULL\_DURATION, SIX\_SECONDS, NONE                                                                                                     |
| favorite\_display\_mode   | Displays favorite icon (heart), required when enabling the SKOverlay attribute under **app\_install\_properties**                                                                                         | O/R      | SHOW                                                                                                                                   |
| ar\_extension\_properties | AR Extensions can be used to include a Lens in App Install Creatives, see the [AR Extension properties](/marketing-api/Ads-API/creatives.md#create-a-snap-ad-with-ar-extensions) section for instructions | O        |                                                                                                                                        |

### Additional Attributes

The following attributes should be added to the basic creative under the property **app\_install\_properties**.

| Attribute                           | Description                                                                                                                                                                                                                                                                   | Required | Possible Values                                                                                                |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------- |
| app\_name                           | App name                                                                                                                                                                                                                                                                      | R        | 30 characters max                                                                                              |
| ios\_app\_id                        | iOS App ID                                                                                                                                                                                                                                                                    | R        |                                                                                                                |
| android\_app\_url                   | Google Play Store ID                                                                                                                                                                                                                                                          | R        | (eg "com.x.y")                                                                                                 |
| icon\_media\_id                     | Icon Media ID                                                                                                                                                                                                                                                                 | R        |                                                                                                                |
| enable\_skoverlay                   | The [SKOverlay](https://businesshelp.snapchat.com/s/article/specs-app-install) is iOS specific and should be added to creatives meant for use with SKAdnetwork enabled Ad Squads, when using this attribute a prerequisite is that `favorite_display_mode` is set to **SHOW** | O        | True                                                                                                           |
| ios\_app\_end\_card\_media\_ids     | Comma separated array of 2 - 10 Media IDs specific to iOS users                                                                                                                                                                                                               | O        |                                                                                                                |
| android\_app\_end\_card\_media\_ids | Comma separated array of 2 - 10 Media IDs specific to Android users                                                                                                                                                                                                           | O        |                                                                                                                |
| product\_page\_id                   | Custom product page ID from iOS App Store. Only set when using a [Custom Product Page](https://developer.apple.com/app-store/custom-product-pages/)                                                                                                                           | O        | 45812c9b-c296-43d3-c6a0-c5a02f74bf6e                                                                           |
| playable\_media\_properties         | The playable\_media\_properties holds the Media ID of the PLAYABLE Media and the call-to-action of the sticker                                                                                                                                                                | O        | Please refer to the [Playable Media Properties](/marketing-api/Ads-API/creatives.md#playable-media-properties) |

### App End Cards

App End cards can be added to App Install ads and are images which showcase the App, when added to an App install ad the ad becomes a multi-segment split into two segments.

The App End cards are specific to Android or iOS and are stored in the attributes `ios_app_end_card_media_ids` and `android_app_end_card_media_ids` within the **app\_install\_properties**

| First segment - Top Snap                                                                         | Second segment - App Install Cards                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| The first segment of the ad displays the top Snap (image/video)                                  | The second segment of the ad displays the App End Cards                                                 |
| ![First segment - top snap](/assets/images/app-end-cards-1-a9883be740026e1bf6c3322f73f35392.png) | ![Second segement - app end cards](/assets/images/app-end-cards-2-89027ce402d80ab1d7fe176747db7504.png) |

#### Media for App End Cards

The media used for an App End Card needs to have the following attributes.

| Attribute       | Description                                      | Required | Possible Values     |   |
| --------------- | ------------------------------------------------ | -------- | ------------------- | - |
| ad\_account\_id | Ad account to be used for the App End Card media | R        |                     |   |
| name            | Media name, max length: 375 characters           | R        |                     |   |
| type            | Media type                                       | R        | IMAGE               |   |
| media\_usages   | Array specifying the intended use of the Media   | R        | \[“APP\_END\_CARD”] |   |

#### First Step - Create Media

The first step to create an App End Card is to create a Media entity and label it with the correct media usage; `"media_usages": ["APP_END_CARD"]`

Example; This request creates two Media entities ready for image upload, new attributes introduced for App End Cards use green colour.

```shell
curl -X POST \
  -d '{"media":[{"ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","name" : "App End Card 9:16 - Badger Tunnelling Co Inc - Screenshot 1","type": "IMAGE","media_usages": ["APP_END_CARD"]},{"ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","name" : "App End Card - 9:16 -  - Badger Tunnelling Co Inc - Screenshot 2","type": "IMAGE","media_usages": ["APP_END_CARD"]}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/media
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "fb70dc77-6832-4ce1-9f99-67543fb71653",
  "media": [
    {
      "sub_request_status": "SUCCESS",
      "media": {
        "id": "7287c7dd-c264-466d-9e18-fd534f920987",
        "updated_at": "2025-12-03T22:00:53.752Z",
        "created_at": "2025-12-03T22:00:53.752Z",
        "name": "App End Card 9:16 - Badger Tunnelling Co Inc - Screenshot 1",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "IMAGE",
        "media_status": "PENDING_UPLOAD",
        "is_demo_media": false,
        "visibility": "VISIBLE",
        "media_usages": ["APP_END_CARD"]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "media": {
        "id": "b2da3e73-6d6c-45ad-a001-3d16c8246c49",
        "updated_at": "2025-12-03T22:00:53.842Z",
        "created_at": "2025-12-03T22:00:53.842Z",
        "name": "App End Card - 9:16 -  - Badger Tunnelling Co Inc - Screenshot 2",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "IMAGE",
        "media_status": "PENDING_UPLOAD",
        "is_demo_media": false,
        "visibility": "VISIBLE",
        "media_usages": ["APP_END_CARD"]
      }
    }
  ]
}
```

#### Second Step - Upload image

After the Media entity has been created you can upload an image to it using either the single file upload or the chunked file upload.

The file spec needs to meet these requirements:

* Maximum file size 1mb
* File format: jpg, jpeg, png
* Dimensions: 1080x1920 or 1920 x 1080 pixels

#### Creative - App End Cards

Only App Install creatives can use App End Cards, these are stored in the App Install Properties of the Creative and are specific to iOS and Android.

There can be 2 - 10 Media IDs listed in two different arrays, only the two first Media ID values will be used in the current implementation of App End Cards.

The Media IDs listed must all be either in portrait size (1080 x 1920 px) or landscape size (1920 x 1080 px), there can be no mixing of the two.

Example; This request creates an App Install Creative where two Media ID values each are specified for iOS and Android respectively.

```shell
curl -X POST \
  -d '{"creatives": [{"name": "Creative App Install - App End Cards","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2","type": "APP_INSTALL","forced_view_eligibility": "NONE","headline": "Dig a whole Empire","call_to_action": "GET_NOW","render_type": "STATIC","top_snap_media_id": "e3374d8e-2c06-464c-bfb8-a506dae669f9","top_snap_crop_position": "MIDDLE","app_install_properties": {"app_name": "The Badger Tunnelling Game","ios_app_id": "447188370","android_app_url": "com.badger.tunnel.android","icon_media_id": "38a0f309-8b44-4eb3-8624-4acae93f6350","enable_skoverlay": true,"ios_app_end_card_media_ids": ["42ea6e7e-6c72-4748-81dd-9ab61de9f6b7","484ade06-bab2-4f26-9571-267b2e838030"],"android_app_end_card_media_ids": ["7287c7dd-c264-466d-9e18-fd534f920987","edc46373-651d-4999-9eeb-10acd343cc9a"]},"ad_product": "SNAP_AD","profile_properties": {"profile_id": "b6aa278b-0449-4369-88d6-636e5d925f90"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "d9950057-86fb-424d-9cd2-038dee5ae8e5",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "41154e88-9a38-4d5f-a9a9-d557c7e0238c",
        "updated_at": "2025-12-04T14:37:54.551Z",
        "created_at": "2025-12-04T14:37:54.551Z",
        "name": "Creative App Install - App End Cards",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "APP_INSTALL",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "forced_view_eligibility": "NONE",
        "headline": "Your favourite Ad",
        "call_to_action": "GET_NOW",
        "render_type": "STATIC",
        "top_snap_media_id": "e3374d8e-2c06-464c-bfb8-a506dae669f9",
        "top_snap_crop_position": "MIDDLE",
        "app_install_properties": {
          "app_name": "The Badger Tunnelling Game",
          "ios_app_id": "447188370",
          "android_app_url": "com.badger.tunnel.android",
          "icon_media_id": "38a0f309-8b44-4eb3-8624-4acae93f6350",
          "enable_skoverlay": true,
          "ios_app_end_card_media_ids": [
            "42ea6e7e-6c72-4748-81dd-9ab61de9f6b7",
            "484ade06-bab2-4f26-9571-267b2e838030"
          ],
          "android_app_end_card_media_ids": [
            "edc46373-651d-4999-9eeb-10acd343cc9a",
            "7287c7dd-c264-466d-9e18-fd534f920987"
          ]
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "b6aa278b-0449-4369-88d6-636e5d925f90"
        },
        "semantic_id": "-2122834708"
      }
    }
  ]
}
```

### Playable Media Properties

These attributes are only required if you have chosen to include a Playable element in the App Install Creative, this requires the `playable_media_properties` within the `app_install_properties` to allow users to test out a game prior to installing it.

| Attribute                  | Description                                                                | Required | Possible Values |
| -------------------------- | -------------------------------------------------------------------------- | -------- | --------------- |
| playable\_media\_id        | Id of the media to be used for the playable                                | R        |                 |
| playable\_call\_to\_action | The call to action displayed in the sticker at the centre of the creative. | R        | TRY\_IT\_OUT    |

*Icon Media specifications*

* Minimum 200 x 200 px, Maximum 2000 x 2000 px
* Must be PNG format
* The image should be square
* The image should not have any borders or padding

*Mobile Measurement Partners - Setup Details*

* [Adjust](https://docs.adjust.com/en/special-partners/snapchat/)
* [Appsflyer](https://support.appsflyer.com/hc/en-us/articles/211011983-How-to-Configure-a-Campaign-with-Snapchat)
* [Branch](https://help.branch.io/using-branch/docs/snap#authenticate-with-snap)
* [Kochava](http://support.kochava.com/campaign-management/create-a-snapchat-campaign)
* [mParticle](https://docs.mparticle.com/integrations/snapchat/event/)
* [Singular](https://singular.zendesk.com/hc/en-us/articles/115003234523-Snapchat-Attribution-Tracking)
* [Tenjin](https://docs.tenjin.com/docs/snapchat)

*Playable Resources*

* Media of the PLAYABLE type is a zip file containing an index.html and a config.json
* There cannot be any directory structure within the zip file, both the index.html and the config.json should be at first directory level
* Max file size of the zip file is 5 mb
* You can use [PlayCanvas](https://developer.playcanvas.com/user-manual/editor/publishing/playable-ads/snapchat-playable-ads/) to create your Playable Media

### Example request - APP\_INSTALL Creative

```shell
curl -X POST \
  -d '{"creatives": [{"ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74", "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837", "name": "Creative App Install", "type": "APP_INSTALL", "shareable": true, "call_to_action": "INSTALL_NOW", "app_install_properties": {"app_name": "Cool App Yo", "ios_app_id": "447188370", "android_app_url": "com.snapchat.android", "icon_media_id": "ab32d7e5-1f80-4e1a-a76b-3c543d2b28e4"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "57b0163000ff05bee93989450c0001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010107",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "1c7065c2-ad9f-41cc-b2c5-d48d9810439b",
        "updated_at": "2016-08-14T06:56:48.631Z",
        "created_at": "2016-08-14T06:56:48.631Z",
        "name": "Creative App Install",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "APP_INSTALL",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "INSTALL_NOW",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "app_install_properties": {
          "app_name": "Cool App Yo",
          "ios_app_id": "447188370",
          "android_app_url": "com.snapchat.android",
          "icon_media_id": "ab32d7e5-1f80-4e1a-a76b-3c543d2b28e4"
        }
      }
    }
  ]
}
```

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Create a Snap Ad with Web View attachment

Web View attachments allow users to swipe up to view a web page, you have the option of preloading the website as directed by the `block_preload attribute`. You can see more details on preloading and recommendations for optimizations [here](https://businesshelp.snapchat.com/en-US/a/mobile-optimization-playbook).

### Attributes

| Attribute                 | Description                                                                                                                                                                                            | Required | Possible Values                                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                                                                                                                                                                                          | R        |                                                                                                                                        |
| brand\_name               | Brand Name                                                                                                                                                                                             | R        | 32 characters max                                                                                                                      |
| call\_to\_action          | Call to Action                                                                                                                                                                                         | O        | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| headline                  | Headline (displayed under brand name)                                                                                                                                                                  | R        | 34 characters max                                                                                                                      |
| shareable                 | Allow Users to Share with Friends                                                                                                                                                                      | O        | true (default), false                                                                                                                  |
| name                      | Creative name                                                                                                                                                                                          | R        |                                                                                                                                        |
| top\_snap\_media\_id      | Top Snap Media ID                                                                                                                                                                                      | R        |                                                                                                                                        |
| top\_snap\_crop\_position | Top Snap Crop Position                                                                                                                                                                                 | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                               |
| type                      | Creative Type                                                                                                                                                                                          | R        | WEB\_VIEW                                                                                                                              |
| forced\_view\_eligibility | Indicates whether Creative can be used as a Commercial, see [Commercials](/marketing-api/Ads-API/commercials.md) section for instructions on how to determine and set this value                       | O        | FULL\_DURATION, SIX\_SECONDS, NONE                                                                                                     |
| ar\_extension\_properties | AR Extensions can be used to include a Lens in Web view Creatives, see the [AR Extension properties](/marketing-api/Ads-API/creatives.md#create-a-snap-ad-with-ar-extensions) section for instructions | O        |                                                                                                                                        |

### Additional Attributes

The following attributes should be added to the basic creative under the property **web\_view\_properties**.

| Attribute      | Description                                 | Required | Possible Values                                                                                                                                                                                                                                                   |
| -------------- | ------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| url            | SSL enabled Web view URL                    | R        | The following macros are supported:<br />`{{campaign.name}}`<br />`{{campaign.id}}`<br />`{{adSet.name}}`<br />`{{adSet.id}}`<br />`{{ad.id}}`<br />`{{creative.name}}`<br />`{{creative.headline}}`<br />`{{site_source_name}}`<br />max length: 2048 characters |
| block\_preload | Block Snapchat from preloading the web page | O        | true/false (default)                                                                                                                                                                                                                                              |

IMPORTANT! deep\_link\_urls no longer need to be specified. Deep links within a web view are now auto detected

IMPORTANT! If you have tracking pixels on the web view, make sure they are triggered on view, not page load.

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

### Example request

```shell
curl -X POST \
  -d '{"creatives": [{"ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74", "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837", "name": "Creative WV", "type": "WEB_VIEW", "shareable": true, "call_to_action": "VIEW", "web_view_properties": {"url": "http://snapchat.com/ads"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "57b0168400ff06efecfdcdc8da0001737e616473617069736300016275696c642d35396264653638322d312d31312d370001010c",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "67e4296c-486b-4bf3-877b-f34e8eeb173c",
        "updated_at": "2016-08-14T06:58:12.768Z",
        "created_at": "2016-08-14T06:58:12.768Z",
        "name": "Creative WV",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "WEB_VIEW",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "VIEW",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "http://snapchat.com/ads"
        }
      }
    }
  ]
}
```

## Create a Snap Ad with Deep Link attachment

The Deep Link attachment allows users who have the app installed to be directed to the location defined in the `deep_link_properties`, users who do not have the app installed will be directed to the App store to install the app.

If you have a web view with deep links there is no need to specify the deep links in a separate field on the Creative. The deep links inside the web view will be auto detected.

### Attributes

| Attribute                 | Description                           | Required | Possible Values                                                                                                                        |
| ------------------------- | ------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                         | R        |                                                                                                                                        |
| brand\_name               | Brand Name                            | R        | 32 characters max                                                                                                                      |
| call\_to\_action          | Call to Action                        | O        | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| headline                  | Headline (displayed under brand name) | R        | 34 characters max                                                                                                                      |
| shareable                 | Allow Users to Share with Friends     | O        | true (default), false                                                                                                                  |
| name                      | Creative name                         | R        |                                                                                                                                        |
| top\_snap\_media\_id      | Top Snap Media ID                     | R        |                                                                                                                                        |
| top\_snap\_crop\_position | Top Snap Crop Position                | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                               |
| type                      | Creative Type                         | R        | DEEP\_LINK                                                                                                                             |

### Additional Attributes

The following attributes can be added to the basic creative under the property **deep\_link\_properties**.

| Attribute                | Description                                                                                                                                         | Required                                                          | Possible Values                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------- |
| deep\_link\_uri          | Deep Link URL                                                                                                                                       | R                                                                 |                                   |
| app\_name                | App name                                                                                                                                            | R                                                                 | 30 characters max                 |
| ios\_app\_id             | iOS App ID                                                                                                                                          | Optional but one of ios\_app\_id or android\_app\_url is required |                                   |
| android\_app\_url        | Google Play Store ID                                                                                                                                | Optional but one of ios\_app\_id or android\_app\_url is required |                                   |
| icon\_media\_id          | Icon Media ID                                                                                                                                       | R                                                                 |                                   |
| fallback\_type           | Type of fallback to be used when user doesn't have the app                                                                                          | O                                                                 | APP\_INSTALL (default), WEB\_SITE |
| web\_view\_fallback\_url | Fallback web url to be used if fallback\_type is set to WEB\_SITE                                                                                   | O                                                                 |                                   |
| product\_page\_id        | Custom product page ID from iOS App Store. Only set when using a [Custom Product Page](https://developer.apple.com/app-store/custom-product-pages/) | O                                                                 |                                   |

*Icon Media specifications*

* Minimum 200 x 200 px, Maximum 2000 x 2000 px
* Must be PNG format
* The image should be square
* The image should not have any borders or padding

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

### Example 1 - Deep linking

```shell
curl -X POST \
  -d '{"creatives": [{"name": "Deep Link Ad","ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74","type": "DEEP_LINK","shareable": true,"headline": "The Honeybear Game","top_snap_media_id": "4ad34dbf-c461-4d87-9693-1c8631d01f0a","top_snap_crop_position": "MIDDLE","call_to_action": "DOWNLOAD","profile_properties": {"profile_id": "3ed34dbf-c461-4d87-9693-1c8631d01f0e"},"deep_link_properties": {"deep_link_uri": "honeybear://createbear","ios_app_id": "447188370","android_app_url": "com.honeybear.android","app_name": "Honeybear app","icon_media_id": "9df4bc92-00c8-4a6d-af89-533def1e5797"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "82130490-806c-4b0b-9395-00bf34daef53",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "67e4296c-486b-4bf3-877b-f34e8eeb173c",
        "updated_at": "2026-08-14T06:58:12.768Z",
        "created_at": "2026-08-14T06:58:12.768Z",
        "name": "The Honeybear Game",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "DEEP_LINK",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "DOWNLOAD",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "profile_properties": {
          "profile_id": "3ed34dbf-c461-4d87-9693-1c8631d01f0e"
        },
        "deep_link_properties": {
          "deep_link_uri": "honeybear://createbear",
          "ios_app_id": "447188370",
          "android_app_url": "com.honeybear.android",
          "app_name": "Honeybear app",
          "icon_media_id": "9df4bc92-00c8-4a6d-af89-533def1e5797"
        }
      }
    }
  ]
}
```

### Example 2 - Deep linking to a Snapchat public profile page

An optional use of the `deep_link_properties` is to deep link to the advertisers Snapchat profile page, users who tap the call to action will then be taken to the advertiser public profile within the Snapchat app.

This example creates a deeplink creative which swipes up to the Snapchat public profile page for *specsdevs*.

```shell
curl -X POST \
  -d '{"creatives": [{"name": "Spectacles Dev Ad","ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74","type": "DEEP_LINK","shareable": true,"call_to_action": "FOLLOW","top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837","top_snap_crop_position": "MIDDLE","profile_properties": {"profile_id": "3ed34dbf-c461-4d87-9693-1c8631d01f0e"},"deep_link_properties": {"deep_link_uri": "snapchat://add/specsdevs","ios_app_id": "6502670261","android_app_url": "com.snap.spectacles.app","app_name": "Spectacles app","icon_media_id": "9df4bc92-00c8-4a6d-af89-533def1e5797"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "82130490-806c-4b0b-9395-00bf34daef53",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "67e4296c-486b-4bf3-877b-f34e8eeb173c",
        "updated_at": "2026-08-14T06:58:12.768Z",
        "created_at": "2026-08-14T06:58:12.768Z",
        "name": "Spectacles Dev Ad",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "DEEP_LINK",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "FOLLOW",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "profile_properties": {
          "profile_id": "3ed34dbf-c461-4d87-9693-1c8631d01f0e"
        },
        "deep_link_properties": {
          "deep_link_uri": "snapchat://add/specsdevs",
          "ios_app_id": "6502670261",
          "android_app_url": "com.snap.spectacles.app",
          "app_name": "Spectacles app",
          "icon_media_id": "9df4bc92-00c8-4a6d-af89-533def1e5797"
        }
      }
    }
  ]
}
```

## Create a Snap Ad with Lens attachment

The lens attachment will open up an AR Lens upon swipe up

### Attributes

| Attribute                 | Description                                                                                                                                                                      | Required | Possible Values                                                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                                                                                                                                                                    | R        |                                                                                                                                        |
| brand\_name               | Brand Name                                                                                                                                                                       | R        | 32 characters max                                                                                                                      |
| call\_to\_action          | Call to Action                                                                                                                                                                   | O        | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| headline                  | Headline (displayed under brand name)                                                                                                                                            | R        | 34 characters max                                                                                                                      |
| shareable                 | Allow Users to Share with Friends                                                                                                                                                | O        | true (default), false                                                                                                                  |
| name                      | Creative name                                                                                                                                                                    | R        |                                                                                                                                        |
| top\_snap\_media\_id      | Top Snap Media ID                                                                                                                                                                | R        |                                                                                                                                        |
| top\_snap\_crop\_position | Top Snap Crop Position                                                                                                                                                           | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                               |
| type                      | Creative Type                                                                                                                                                                    | R        | AD\_TO\_LENS                                                                                                                           |
| forced\_view\_eligibility | Indicates whether Creative can be used as a Commercial, see [Commercials](/marketing-api/Ads-API/commercials.md) section for instructions on how to determine and set this value | O        | FULL\_DURATION, SIX\_SECONDS, NONE                                                                                                     |

### Additional Attributes

The following attributes should be added to the basic creative under the property **ad\_to\_lens\_properties**.

| Attribute       | Description                                         | Required |
| --------------- | --------------------------------------------------- | -------- |
| lens\_media\_id | The Media ID of the lens to be opened upon swipe up | R        |

Lens Media file for a Lens Creative is not uploaded via the API, it's instead created in [Snapchat Lens Studio](https://lensstudio.snapchat.com/) or [Lens Web Builder](https://businesshelp.snapchat.com/en-US/a/about-lens-builder) and then transferred to the Ad Account in question via Lens Studio.

```shell
curl -X POST \
  -d '{"creatives": [{"name":"Swipe to Lens","ad_account_id":"0b5176e0-9d5e-467c-8275-c1b619bd87d1","type":"AD_TO_LENS","shareable":true,"headline":"Headline Headline","brand_name":"Best Brand","call_to_action":"TRY","top_snap_media_id":"77f0c0a5-3374-4196-ac71-eb9fce49a5f3","top_snap_crop_position":"MIDDLE","ad_product":"SNAP_AD","ad_to_lens_properties":{"lens_media_id":"708ba95f-74e4-4e95-b443-21ccd2091a96"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5b52250700ff0c3438c927b7db0001737e616473617069736300016275696c642d31393039356634322d312d3138352d310001011b",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "0df4bc92-00c8-4a6d-af89-533def1e5750",
        "updated_at": "2018-07-20T14:32:09.102Z",
        "created_at": "2018-07-20T14:29:44.160Z",
        "name": "Swipe to lens",
        "ad_account_id": "0b5176e0-9d5e-467c-8275-c1b619bd87d1",
        "type": "AD_TO_LENS",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Headline Healine",
        "brand_name": "Best Brand",
        "call_to_action": "TRY",
        "top_snap_media_id": "77f0c0a5-3374-4196-ac71-eb9fce49a5f3",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "ad_to_lens_properties": {
          "lens_media_id": "708ba95f-74e4-4e95-b443-21ccd2091a96"
        }
      }
    }
  ]
}
```

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Swipe to Call/Text - Phone number verification

All Phone Numbers used in Swipe to Call/Text Creatives need to be Verified via Snap Ads Manager as we use 2 factor authentication. You can do this by using [Snap Ads Manager](https://ads.snapchat.com) to set up a first Swipe to Call/Text Creative in your account, this set up will include adding a phone number and verifying it, see [this guide](https://businesshelp.snapchat.com/en-US/a/swipe-call) for more details on how to verify your phone number.

After successful verification of the phone number you will be able to retrieve a phone number ID for the number in question.

This type of Ad is currently only available in the United States, France, Qatar, Saudi Arabia, Egypt, Kuwait and the United Arab Emirates.

```shell
curl "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/phone_numbers" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5e6fb44400ff098283dd16a12e0001737e616473617069736300016275696c642d31636430373832652d312d3333342d300001010a",
  "paging": {},
  "phone_numbers": [
    {
      "sub_request_status": "SUCCESS",
      "phone_number": {
        "id": "d85758e1-4aac-435d-9660-de29e9b97548",
        "updated_at": "2020-02-06T22:10:46.573Z",
        "created_at": "2020-02-06T22:10:37.609Z",
        "name": "Phone number - Pizza",
        "country_code": "us",
        "numerical_country_code": "1",
        "phone_number": "1111333444",
        "verification_status": "VERIFIED"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "phone_number": {
        "id": "dab10be9-6147-4ef4-9ad5-328f39777625",
        "updated_at": "2020-02-06T22:07:40.452Z",
        "created_at": "2020-02-06T22:07:26.553Z",
        "name": "Phone number - Chicken",
        "country_code": "us",
        "numerical_country_code": "1",
        "phone_number": "1111222333",
        "verification_status": "VERIFIED"
      }
    }
  ]
}
```

This endpoint retrieves all verified phone numbers for an Ad Account.

### HTTP Request

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/phone_numbers`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Create a Snap ad with Swipe to Call attachment

Call attachments allow users to swipe up to initiate a call.

### Attributes

| Attribute                 | Description                           | Required | Possible Values                                                                                                                        |
| ------------------------- | ------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                         | R        |                                                                                                                                        |
| brand\_name               | Brand Name                            | R        | 32 characters max                                                                                                                      |
| call\_to\_action          | Call to Action                        | O        | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| headline                  | Headline (displayed under brand name) | R        | 34 characters max                                                                                                                      |
| shareable                 | Allow Users to Share with Friends     | O        | true (default), false                                                                                                                  |
| name                      | Creative name                         | R        |                                                                                                                                        |
| top\_snap\_media\_id      | Top Snap Media ID                     | R        |                                                                                                                                        |
| top\_snap\_crop\_position | Top Snap Crop Position                | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                               |
| type                      | Creative Type                         | R        | AD\_TO\_CALL                                                                                                                           |

### Additional Attributes

The following attributes should be added to the basic creative under the property **ad\_to\_call\_properties**.

| Attribute         | Description                       | Required | Possible Values |
| ----------------- | --------------------------------- | -------- | --------------- |
| phone\_number\_id | ID of the phone number to be used | R        |                 |

```shell
curl -X POST \
  -d '{"creatives": [{"ad_account_id": "497979f0-ed17-4971-8288-054883f1cbca","name" : "A new AD_TO_CALL Creative","type": "AD_TO_CALL","top_snap_media_id": "2fbaa906-d2d2-423d-b8e3-9535f1281998","ad_product": "SNAP_AD","headline": "Order your meal now","brand_name": "Honey Foods","call_to_action": "OPEN_APP","ad_to_call_properties": {"phone_number_id": "715b6ee0-357c-41d2-9246-feb09c199fc9"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5e6fb51900ff040ef4db1db40b0001737e616473617069736300016275696c642d31636430373832652d312d3333342d300001010a",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "dbf052de-139c-4860-9f29-9dc4fa580620",
        "updated_at": "2020-03-16T17:19:24.063Z",
        "created_at": "2020-03-16T17:19:24.063Z",
        "name": "A new AD_TO_CALL Creative",
        "ad_account_id": "22225ba6-7559-4000-9663-bace8adff5f2",
        "type": "AD_TO_CALL",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Order your meal now",
        "brand_name": "Honey Foods",
        "call_to_action": "OPEN_APP",
        "render_type": "STATIC",
        "top_snap_media_id": "2fbaa906-d2d2-423d-b8e3-9535f1281998",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "ad_to_call_properties": {
          "phone_number_id": "715b6ee0-357c-41d2-9246-feb09c199fc9",
          "message": null
        }
      }
    }
  ]
}
```

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Create a Snap Ad with Swipe to Text attachment

Text attachments allow users to swipe up to initiate a text message.

### Attributes

| Attribute                 | Description                           | Required | Possible Values                                                                                                                        |
| ------------------------- | ------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id           | Ad Account ID                         | R        |                                                                                                                                        |
| brand\_name               | Brand Name                            | R        | 32 characters max                                                                                                                      |
| call\_to\_action          | Call to Action                        | O        | Please refer to the [Creative type to CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| headline                  | Headline (displayed under brand name) | R        | 34 characters max                                                                                                                      |
| shareable                 | Allow Users to Share with Friends     | O        | true (default), false                                                                                                                  |
| name                      | Creative name                         | R        |                                                                                                                                        |
| top\_snap\_media\_id      | Top Snap Media ID                     | R        |                                                                                                                                        |
| top\_snap\_crop\_position | Top Snap Crop Position                | O        | OPTIMIZED (default), MIDDLE, TOP, BOTTOM                                                                                               |
| type                      | Creative Type                         | R        | AD\_TO\_MESSAGE                                                                                                                        |

### Additional Attributes

The following attributes should be added to the basic creative under the property **ad\_to\_message\_properties**.

| Attribute         | Description                                                      | Required | Possible Values |
| ----------------- | ---------------------------------------------------------------- | -------- | --------------- |
| phone\_number\_id | ID of the phone number to be used                                | R        |                 |
| message           | A pre-populated message for the user to send, max 160 characters | O        |                 |

```shell
curl -X PUT \
  -d '{"creatives":[{"ad_account_id": "22225ba6-7559-4000-9663-bace8adff5f2","name" : "A new AD_TO_MESSAGE Creative","type": "AD_TO_MESSAGE","top_snap_media_id": "2fbaa906-d2d2-423d-b8e3-9535f1281998","ad_product": "SNAP_AD","headline": "Honey Dating","brand_name": "Dating for honey bears","call_to_action": "OPEN_APP","ad_to_message_properties": {"phone_number_id": "715b6ee0-357c-41d2-9246-feb09c199fc9","message": "Please send me details of Single Polar Bears"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5e6fb51900ff040ef4db1db40b0001737e616473617069736300016275696c642d31636430373832652d312d3333342d300001010a",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "48c1a68d-782c-48af-8dba-ceef18d22a3c",
        "updated_at": "2020-03-16T17:19:24.250Z",
        "created_at": "2020-03-16T17:19:24.250Z",
        "name": "A new AD_TO_MESSAGE Creative",
        "ad_account_id": "22225ba6-7559-4000-9663-bace8adff5f2",
        "type": "AD_TO_MESSAGE",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Honey Dating",
        "brand_name": "Dating for honey bears",
        "call_to_action": "OPEN_APP",
        "render_type": "STATIC",
        "top_snap_media_id": "2fbaa906-d2d2-423d-b8e3-9535f1281998",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "ad_to_message_properties": {
          "phone_number_id": "715b6ee0-357c-41d2-9246-feb09c199fc9",
          "message": "Send me details of Single Polar Bears"
        }
      }
    }
  ]
}
```

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

## Create a Snap Ad with Reminder attachment

A Reminder type creative contains an event that will be saved to a user's device when they swipe on the ad.

The creative needs to have the `reminder_properties` attribute where the event details id is stored, it’s not possible to Update a Reminder type Creative.

### Attributes

| Attribute                 | Description                                                                                  | Required          | Possible Values                          |
| ------------------------- | -------------------------------------------------------------------------------------------- | ----------------- | ---------------------------------------- |
| ad\_account\_id           | Ad Account ID                                                                                | R                 |                                          |
| brand\_name               | Brand Name (replaces Profile name if filled out) R                                           | 32 characters max |                                          |
| call\_to\_action          | Call to Action                                                                               | O                 | REMIND\_ME                               |
| headline                  | Headline (displayed under brand name)                                                        | R                 | 34 characters max                        |
| shareable                 | Allow Users to Share with Friends                                                            | O                 | true (default), false                    |
| name                      | Creative name                                                                                | R                 |                                          |
| top\_snap\_media\_id      | Top Snap Media ID                                                                            | R                 |                                          |
| top\_snap\_crop\_position | Top Snap Crop Position                                                                       | O                 | OPTIMIZED (default), MIDDLE, TOP, BOTTOM |
| type                      | Creative Type                                                                                | R                 | REMINDER                                 |
| web\_view\_properties     | Holds the web properties that the user will be prompted to visit when the event starts       | R\*               |                                          |
| deep\_link\_properties    | Holds the deep link properties that the user will be prompted to visit when the event starts | R\*               |                                          |
| profile\_properties       | Public Profile ID                                                                            | R                 |                                          |

\*Either `web_view_properties` or `deep_link_properties` is required for a Reminder type creative

### Additional Attributes

The following attributes should be added to the creative under the attribute `reminder_properties`.

| Attribute          | Description                                   | Required | Possible Values |
| ------------------ | --------------------------------------------- | -------- | --------------- |
| event\_details\_id | ID of the Event Details entity to be promoted | R        |                 |

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |

### Example - Reminder Creative

```shell
curl -X PUT \
  -d '{"creatives":[{"name": "Honey Bear Reminder Creative","ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8","type": "REMINDER","shareable": true,"headline": "Honey Bear the Movie release","call_to_action": "REMIND_ME","cta_color_display_mode": "AUTO_COLOR_DETECTION","render_type": "STATIC","top_snap_media_id": "c9889dc4-7777-495a-b67a-737dd2fd22c4","top_snap_crop_position": "MIDDLE","web_view_properties": {"url": "https://example.com/honeybears","block_preload": true,},"ad_product": "SNAP_AD","profile_properties": {"profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"},"reminder_properties": {"event_detail_id":"5ec9b3d8-8ad7-4375-a835-16f21742823e"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f8/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "277e1380-9b0c-4441-94f2-8c18ca54bdcc",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "8aa76847-bb82-4925-be27-9e86ee2e4d7e",
        "updated_at": "2025-03-18T13:38:19.626Z",
        "created_at": "2025-03-18T13:38:19.626Z",
        "name": "Honey Bear Reminder Creative",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f8",
        "type": "REMINDER",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "forced_view_eligibility": "NONE",
        "headline": "Honey Bear the Movie release",
        "call_to_action": "REMIND_ME",
        "cta_color_display_mode": "AUTO_COLOR_DETECTION",
        "render_type": "STATIC",
        "top_snap_media_id": "c9889dc4-7777-495a-b67a-737dd2fd22c4",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://example.com/honeybears",
          "block_preload": true
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "reminder_properties": {
          "event_detail_id": "5ec9b3d8-8ad7-4375-a835-16f21742823e"
        }
      }
    }
  ]
}
```

## Create a Snap Ad with AR Extensions

AR Extensions allows Snap Ads to include a Lens Creative which can launched by a button displayed at the centre of the Top Snap.

Creatives of the type WEB\_VIEW and DEEP\_LINK are eligible to use the `ar_extension_properties`, the only additional validation is that the creative `top_snap_media_id` is a media entity of type VIDEO.

### Additional Attributes

The following attributes should be added to the WEB\_VIEW/APP\_INSTALL creative under the attribute `ar_extension_properties`.

| Attribute                           | Description                                                                                                                                                                | Required | Possible Values         |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ----------------------- |
| lens\_media\_id                     | Lens used for AR extension                                                                                                                                                 | R        |                         |
| product\_info\_card\_display\_mode  | This attribute is only valid if the lens has been tagged with a Product.Determines if the product info card gets carried over into AR Lens. If left out, defaults to HIDE. | O        | HIDE/SHOW               |
| ar\_extension\_button\_text         | The text option for the button that launches the AR Lens                                                                                                                   | O        | TRY\_ON, AR\_LENS       |
| ar\_extension\_button\_color\_theme | The colour theme of the button that launches the AR Lens                                                                                                                   | O        | DARK\_GRAY, LIGHT\_GRAY |

```shell
curl -X POST \
  -d '{"creatives":[{"ad_account_id":"5a757bbd-87ca-467a-b9bb-013601723041","name":"Hamster AR Extension Ad","type":"WEB_VIEW","headline":"headline","shareable":true,"call_to_action":"WATCH","top_snap_media_id":"41532f9e-1abc-4d1e-946f-07300255b492",
"web_view_properties":{"url":"https://example.com/hamsters","block_preload":true},"profile_properties":{"profile_id":"3ed34dbf-c461-4d87-9693-1c8631d01f0e"},"ar_extension_properties":{"lens_media_id":"3c4fdfab-9406-49a0-b749-6ab711b326be","product_info_card_display_mode":"HIDE"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/5a757bbd-87ca-467a-b9bb-013601723041/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "68471e3700ff00ff3f96a18a25090001737e616473617069736300016275696c642d312d313031302d310001011b",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "ca79075b-0088-43ae-b8d0-2fa27c8fc233",
        "updated_at": "2025-06-09T17:47:37.903Z",
        "created_at": "2025-06-09T17:47:37.903Z",
        "name": "Hamster AR Extension Ad",
        "ad_account_id": "5a757bbd-87ca-467a-b9bb-013601723041",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "headline",
        "call_to_action": "WATCH",
        "render_type": "STATIC",
        "top_snap_media_id": "41532f9e-1abc-4d1e-946f-07300255b492",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://example.com/hamsters"
        },
        "ad_product": "SNAP_AD",
        "ar_extension_properties": {
          "lens_media_id": "3c4fdfab-9406-49a0-b749-6ab711b326be",
          "product_info_card_display_mode": "HIDE"
        },
        "profile_properties": {
          "profile_id": "3ed34dbf-c461-4d87-9693-1c8631d01f0e"
        }
      }
    }
  ]
}
```

## Create a Story Ad Creative

The Story Ad Creative comes in two different variants, the full variant includes a Preview Creative and a Composite Creative, this type of Story Ad can run in the Stories Tab and also in between User stories and Curated stories.

The second variant of the Story Ad Creative uses only a Composite Creative, this type of Story Ad Creative can only run between User stories and Curated stories.

The Preview Creative is used to display the thumbnail within the Stories tab of the app, the Composite Creative is used to define the individual Snap Ads that make up the story. When the Story Ad runs in between User stories and Curated stories the Preview Creative is not used.

### Create the Preview Creative

*Additional Attributes*

The following attributes should be added to the basic creative under the property **preview\_properties**.

| Attribute          | Description                                      | Required | Possible Values                                      |
| ------------------ | ------------------------------------------------ | -------- | ---------------------------------------------------- |
| preview\_media\_id | Image that is the preview for Story Ads          | R        |                                                      |
| logo\_media\_id    | Logo shown on the tile for Story Ads             | O        |                                                      |
| preview\_headline  | Preview Headline shown on the tile for Story Ads | R        | 55 Character limit, emoji unicode characters allowed |

*Preview Image Specifications*

* Resolution 3:5
* Minimum dimensions: 360 x 600 px
* Maximum file size: 2MB
* File Type: png

*Logo Specifications*

* Dimensions: 993 x 284 px
* Maximum file size: 2MB
* File Type: png

```shell
curl -X POST \
  -d '{"creatives": [{"ad_account_id": "0cf0aace-39d4-4502-8656-8f42daa473c7", "name": "Story Ad Preview", "type": "PREVIEW", "preview_properties": {"preview_media_id": "00a76e9f-186c-4ed4-87d7-d58a7dd06749", "logo_media_id": "6d54643b-e6e1-4c50-ab9a-a1f05965bf33", "preview_headline": "test preview headline"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/0cf0aace-39d4-4502-8656-8f42daa473c7/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5ae7ac0a00ff09a390a9b9b4d60001737e616473617069736300016275696c642d36393364326336352d312d3136322d3400010101",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "62537bbc-1a3a-4a40-b46f-43d181eac8ee",
        "updated_at": "2018-04-30T23:51:40.466Z",
        "created_at": "2018-04-30T23:51:40.466Z",
        "name": "Story Ad Preview",
        "ad_account_id": "0cf0aace-39d4-4502-8656-8f42daa473c7",
        "type": "PREVIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "top_snap_crop_position": "MIDDLE",
        "preview_properties": {
          "preview_media_id": "00a76e9f-186c-4ed4-87d7-d58a7dd06749",
          "logo_media_id": "6d54643b-e6e1-4c50-ab9a-a1f05965bf33",
          "preview_headline": "test preview headline"
        }
      }
    }
  ]
}
```

### Create the Composite Creative

The [`chat_properties`](/marketing-api/Ads-API/creatives.md#chat-properties) is an optional attribute which can be declared on the COMPOSITE creative, this attribute governs how the Creative acts when it serves in the CHAT\_FEED placement.

*Additional Attributes*

The following attributes should be added to the basic creative under the property **composite\_properties**.

| Attribute     | Description                                          | Required          | Possible Values                                                               |
| ------------- | ---------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------- |
| creative\_ids | List of creative ids that make up composite creative | R (For Story Ads) | Creative types SNAP\_AD, APP\_INSTALL, WEB\_VIEW and DEEP\_LINK are supported |

*Composite creation guidelines*

* Story Ad Creatives use 1-20 individual Creatives within a Composite creative
* The Creative types listed in `creative_ids` attribute can be mixed as long as they are of the supported type listed above
* Creatives are shown to the user in the order listed at creation
* The order of the Creatives is immutable once created
* The *shareable* attribute on the composite overrides the *shareable* value of the individual creatives

```shell
curl -X POST \
  -d '{"creatives": [{"ad_account_id": "0cf0aace-39d4-4502-8656-8f42daa473c7", "name": "First Composite Creative", "type": "COMPOSITE", "headline": "Test headline", "brand_name": "Test brand name",*", "shareable": true, "preview_creative_id": "62537bbc-1a3a-4a40-b46f-43d181eac8ee", "composite_properties": {"creative_ids": ["2cc52fce-855e-40aa-bb4b-016c2befd8ab", "f9a4b56c-ece0-4da4-bc9d-08c29ef941a2", "9c4b3882-addc-48d9-8503-22f7d03d6309"]}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5ae7b4cb00ff05f9646ae5a400ff0001737e616473617069736300016275696c642d36393364326336352d312d3136322d3400010155",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "d3f4b7a5-e8dc-4e85-8d05-52094e3e3708",
        "updated_at": "2018-05-01T00:28:59.816Z",
        "created_at": "2018-05-01T00:28:59.816Z",
        "name": "First Composite Creative",
        "ad_account_id": "0cf0aace-39d4-4502-8656-8f42daa473c7",
        "type": "COMPOSITE",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Test headline",
        "brand_name": "Test brand name",
        "top_snap_crop_position": "MIDDLE",
        "composite_properties": {
          "creative_ids": [
            "2cc52fce-855e-40aa-bb4b-016c2befd8ab",
            "f9a4b56c-ece0-4da4-bc9d-08c29ef941a2",
            "9c4b3882-addc-48d9-8503-22f7d03d6309"
          ]
        },
        "preview_creative_id": "62537bbc-1a3a-4a40-b46f-43d181eac8ee"
      }
    }
  ]
}
```

## Create a Lens Creative

Lens Creatives can run both in regular auction campaigns and in [Reach and Frequency](/marketing-api/Ads-API/reach-and-frequency.md) campaigns, for creation of Lens creatives see the [Lens Section](/marketing-api/Ads-API/lenses.md).

```shell
curl -X POST \
  -d '{"creatives": [{"name":"Lens Creative","ad_account_id":"0b5176e0-9d5e-467c-8275-c1b619bd87d1","type":"LENS","shareable":true,"headline":"Headline Headline","brand_name":"Best Brand", "top_snap_media_id":"77f0c0a5-3374-4196-ac71-eb9fce49a5f3","ad_product":"LENS"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5b52250700ff0c3438c927b7db0001737e616473617069736300016275696c642d31393039356634322d312d3138352d310001011b",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "0df4bc92-00c8-4a6d-af89-533def1e5750",
        "updated_at": "2018-07-20T14:32:09.102Z",
        "created_at": "2018-07-20T14:29:44.160Z",
        "name": "Lens Creative",
        "ad_account_id": "0b5176e0-9d5e-467c-8275-c1b619bd87d1",
        "type": "LENS",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Headline Healine",
        "brand_name": "Best Brand",
        "top_snap_media_id": "77f0c0a5-3374-4196-ac71-eb9fce49a5f3",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "LENS"
      }
    }
  ]
}
```

## Create a Lens Creative with Attachment

You can create a Lens Creative with any of the following attachments and the corresponding field then becomes required. The attachment unit will behave in the same way as it would in a Snap Ad. For measurement, you can also use the Snap Pixel with the attachment if it is a webview, make sure to associate the pixel\_id at the Adsquad level. For attributes and examples, see the [Lens Section](/marketing-api/Ads-API/lenses.md).

| Attachment For Lens | Creative Type      | Required Field           |
| ------------------- | ------------------ | ------------------------ |
| WEB\_VIEW           | LENS\_WEB\_VIEW    | web\_view\_properties    |
| APP\_INSTALL        | LENS\_APP\_INSTALL | app\_install\_properties |
| DEEP\_LINK          | LENS\_DEEP\_LINK   | deep\_link\_properties   |

Lens Creatives are also eligible to run in [Reach and Frequency Campaigns](/marketing-api/Ads-API/reach-and-frequency.md).

```shell
curl -X POST \
  -d '{"creatives": [{"name":"Lens Creative","ad_account_id":"0b5176e0-9d5e-467c-8275-c1b619bd87d1","type":"LENS_WEB_VIEW","shareable":true,"headline":"Headline Headline","brand_name":"Best Brand", "top_snap_media_id":"77f0c0a5-3374-4196-ac71-eb9fce49a5f3","ad_product":"LENS", "web_view_properties": {"url": "http://snapchat.com/ads"}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5b52250700ff0c3438c927b7db0001737e616473617069736300016275696c642d31393039356634322d312d3138352d310001011b",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "0df4bc92-00c8-4a6d-af89-533def1e5750",
        "updated_at": "2018-07-20T14:32:09.102Z",
        "created_at": "2018-07-20T14:29:44.160Z",
        "name": "Lens Creative",
        "ad_account_id": "0b5176e0-9d5e-467c-8275-c1b619bd87d1",
        "type": "LENS_WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Headline Healine",
        "brand_name": "Best Brand",
        "top_snap_media_id": "77f0c0a5-3374-4196-ac71-eb9fce49a5f3",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "LENS",
        "web_view_properties": {
          "url": "http://snapchat.com/ads"
        }
      }
    }
  ]
}
```

## Create a Collection Ad Creative

*Additional Attributes*

The following attributes should be added to the basic creative under the property **collection\_properties**.

| Attribute                            | Description                                              | Required                                                      | Possible Values                                                                                                            |
| ------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| interaction\_zone\_id                | ID of the interaction zone to be used                    | R                                                             |                                                                                                                            |
| default\_fallback\_interaction\_type | The interation type when user swipes up on the full unit | R                                                             | WEB\_VIEW, DEEP\_LINK, APP\_INSTALL (must match the interaction type of the creative elements in the collection)           |
| web\_view\_properties                | Web View properties                                      | Required if default\_fallback\_interaction\_type=WEB\_VIEW    | Same as web\_view\_properties for [Web View Creative](/marketing-api/Ads-API/creatives.md#additional-attributes-1)         |
| app\_install\_properties             | App Install properties                                   | Required if default\_fallback\_interaction\_type=APP\_INSTALL | Same as app\_install\_properties for [App Install Creative](/marketing-api/Ads-API/creatives.md#additional-attributes)     |
| deep\_link\_properties               | Deep Link properties                                     | Required if default\_fallback\_interaction\_type=DEEP\_LINK   | Same as deep\_link\_properties for [Creative with deep links](/marketing-api/Ads-API/creatives.md#additional-attributes-2) |

For Collection Ad creatives, `call_to_action` must be set to null, and the `headline` property of the interaction zone is used instead.

```shell
curl -X POST \
  -d '{"creatives": [{"ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74","name" : "Collection Ad creative","type": "COLLECTION","top_snap_media_id": "a871dcfd-3970-4917-a44a-b251220ce731","headline": "Collection Ad headline","brand_name": "My brand","collection_properties":{"interaction_zone_id":"a218dc8b-7a79-4da6-9a1c-e5a581c7bd44","default_fallback_interaction_type":"WEB_VIEW","web_view_properties":{"url":"https://snapchat.com"}}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5bef549b00ff07105bd7e8604d0001737e616473617069736300016275696c642d61353965373533332d312d3232302d3100010144",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "e6ef3dea-0a5a-438e-928d-56726343d121",
        "updated_at": "2018-11-16T23:37:01.555Z",
        "created_at": "2018-11-16T23:37:01.555Z",
        "name": "Collection Ad creative",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "COLLECTION",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Collection Ad headline",
        "brand_name": "My brand",
        "top_snap_media_id": "a871dcfd-3970-4917-a44a-b251220ce731",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD",
        "collection_properties": {
          "interaction_zone_id": "a218dc8b-7a79-4da6-9a1c-e5a581c7bd44",
          "default_fallback_interaction_type": "WEB_VIEW",
          "web_view_properties": {
            "url": "https://snapchat.com",
            "deep_link_urls": [],
            "block_preload": false
          }
        }
      }
    }
  ]
}
```

## Update a Creative

This endpoint will update the specified Creative. Making changes to a creative will impact all ads associated with the creative. These changes will trigger re-review of associated ads and the ads will be paused. Once the ads are re-approved, they will start delivering again.

See this section for a full list of [attributes that can be added/edited/removed](/marketing-api/Ads-API/creatives.md#creative---editable-attributes).

IMPORTANT! The API expects the entire object when updating any fields. Omitting attributes that have default values will reset those attributes to the default.

### Example - Updating a Creative (PUT)

```shell
curl -X PUT \
  -d '{
    "creatives": [
    {
        "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
        "brand_name": "Example Inc",
        "id": "7772efab-028d-40ec-aa9d-7eb8f065c10a",
        "headline": "For all Citrus Fans",
        "web_view_properties":
        {
            "url": "https://www.example.com/intro?utm_source=snapchat&utm_medium=paidsocial&utm_campaign=2019_citrus",
            "block_preload": true
        },
        "type": "WEB_VIEW",
        "ad_product": "SNAP_AD",
        "top_snap_media_id": "647e6398-7e44-4ae5-a19d-c400b93bce32",
        "top_snap_crop_position": "MIDDLE",
        "name": "Citrus Creative",
        "call_to_action": "LISTEN",
        "shareable": true,
        "profile_properties":
        {
            "profile_id": "62cf5c50-8343-48d3-a0a7-3ed45b75fa10"
        }
    }]
}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/12325ba6-7559-4000-9663-bace8adff5f2/creatives
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5c3008ed00ff04a89c4d5c66150001737e616473617069736300016275696c642d31326365666331382d312d3232362d3000000003",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "7772efab-028d-40ec-aa9d-7eb8f065c10a",
        "updated_at": "2019-01-11T21:21:50.991Z",
        "created_at": "2018-12-05T16:04:09.772Z",
        "name": "Citrus Creative",
        "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "For all Citrus Fans",
        "brand_name": "Example Inc",
        "call_to_action": "LISTEN",
        "top_snap_media_id": "647e6398-7e44-4ae5-a19d-c400b93bce32",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://www.example.com/intro?utm_source=snapchat&utm_medium=paidsocial&utm_campaign=2019_citrus",
          "deep_link_urls": [],
          "block_preload": true
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "62cf5c50-8343-48d3-a0a7-3ed45b75fa10"
        }
      }
    }
  ]
}
```

## Patch a Creative (PATCH)

This endpoint partially updates a specified creative, only the fields targeted by patch operations are modified, all other fields remain unchanged. See [Patch a Single Entity](/marketing-api/Ads-API/api-patterns.md#patch-a-single-entity) for supported operations and restrictions. For the Creative entity find a full list of [attributes that can be added/edited/removed](/marketing-api/Ads-API/creatives.md#creative---editable-attributes).

Making changes to a creative via PATCH will impact all ads associated with the creative. These changes will trigger re-review of associated ads.

### HTTP Request

`PATCH https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives/{creative_id}`

### Parameters

| Parameter       | Default | Description   |
| --------------- | ------- | ------------- |
| ad\_account\_id |         | Ad Account ID |
| creative\_id    |         | Creative ID   |

### Example - PATCH a Creative

```shell
curl -X PATCH \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json-patch+json" \
  -d '[{"op": "replace", "path": "/headline", "value": "Shop Our Spring Collection"}]' \
  https://adsapi.snapchat.com/v1/adaccounts/12325ba6-7559-4000-9663-bace8adff5f2/creatives/7772efab-028d-40ec-aa9d-7eb8f065c10a
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5c3008ed00ff04a89c4d5c66150001737e616473617069736300016275696c642d31326365666331382d312d3232362d3000000003",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "7772efab-028d-40ec-aa9d-7eb8f065c10a",
        "updated_at": "2019-01-11T21:21:50.991Z",
        "created_at": "2018-12-05T16:04:09.772Z",
        "name": "Citrus Creative",
        "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "Shop Our Spring Collection",
        "brand_name": "Example Inc",
        "call_to_action": "LISTEN",
        "top_snap_media_id": "647e6398-7e44-4ae5-a19d-c400b93bce32",
        "top_snap_crop_position": "MIDDLE",
        "ad_product": "SNAP_AD"
      }
    }
  ]
}
```

## Creative - Editable attributes

These attributes on the Creative can be updated/added/removed via the PUT and PATCH requests. Attributes that are required (R) cannot be removed from the Creative, attributes that are optional (O) can be removed from a creative in most cases.

| Attribute                     | Description                                                                                                          | Required | Possible values                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| name                          | Creative name                                                                                                        | R        | String (max 375 characters)                                                                                                  |
| brand\_name                   | Brand, overwrites the Profile name                                                                                   | R        | String (max 32 characters)                                                                                                   |
| headline                      | Headline                                                                                                             | R        | String (max 34 characters)                                                                                                   |
| call\_to\_action              | Swipe-up CTA                                                                                                         | R        | Enum per creative type [see CTA mapping table](/marketing-api/Ads-API/creatives.md#creative-type-to-call-to-actions-mapping) |
| shareable                     | Allows sharing of the Ad                                                                                             | O        | Boolean                                                                                                                      |
| favorite\_display\_mode       | Favorite control                                                                                                     | O        | SHOW, HIDE                                                                                                                   |
| cta\_color\_display\_mode     | Sets the colour of the call\_to\_action button                                                                       | O        | AUTO\_COLOR\_DETECTION, DEFAULT\_COLOR                                                                                       |
| profile\_properties           | A public profile available via the Organization                                                                      | R        | See profile\_properties                                                                                                      |
| url\_macro\_parameters        | URL macros, only for dynamic ads                                                                                     | O        | String                                                                                                                       |
| creator\_profile\_properties  | Creator profile of a pre-approved Creator profiles whish the advertiser has access to                                | O        | UUID for a profile id                                                                                                        |
| creator\_partnership\_type    | For BRAND\_PARTNERSHIP the top (claimed) media must have been created by the Creator, cannot change when Ad flighted | O        | AD\_PARTNERSHIP, BRAND\_PARTNERSHIP                                                                                          |
| primary\_profile              | Designates whether the primary profile should be the CREATOR or the BRAND                                            | O        | CREATOR, BRAND                                                                                                               |
| profile\_tagged\_in\_headline | Profile in headline, must be business profile referenced in profile\_properties                                      | O        | UUID for a profile id                                                                                                        |
| offer\_disclaimer\_id         | Offer disclaimer                                                                                                     | O        | UUID                                                                                                                         |

These attributes are updatable only before the Creative is part of an Ad that has started serving.

| Attribute                                | Description                        | Required | Possible values              |
| ---------------------------------------- | ---------------------------------- | -------- | ---------------------------- |
| top\_snap\_media\_id                     | Top snap media                     | R        | UUID                         |
| preview\_creative\_id                    | Story preview creative             | O        | UUID (story/composite flows) |
| forced\_view\_eligibility                | Commercial / skippable eligibility | O        | FULL\_DURATION, SIX\_SECONDS |
| ad\_to\_lens\_properties.lens\_media\_id | Lens attachment                    | R        | UUID                         |
| composite\_properties.creative\_ids      | Story child list                   | R        | Array of UUIDs               |

**chat\_properties**

The chat\_properties are optional for Creatives of the type WEB\_VIEW, APP\_INSTALL and COMPOSITE, all of the attributes can be updated via the PATCH request.

| Attribute                      | Description                                                                                                                                                                                                                                                          | Required | Possible Values                                              |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------ |
| wallpaper\_media\_id           | ID of Media entity to be used as the chat wallpaper                                                                                                                                                                                                                  | O        | ID of Media of type IMAGE with dimensions 1080 x 1920 pixels |
| default\_responses             | Array containing one message that gets sent to the user if the user sends a message to the brand in the chat screen.                                                                                                                                                 | R        | see default\_responses                                       |
| additional\_messages           | Array containing one message that gets sent in the chat screen if the user opens the chat pane after viewing the main image/video snap. Can currently only use Text.                                                                                                 | O        | see additional\_messages                                     |
| response\_interaction\_setting | How the client should allow the user to interact with the ad in the Chat screen, NO\_USER\_INPUT means no response is defined, SEND\_DEFAULT\_UNLIMITED means that the response defined in default\_responses gets sent each time the user sends a message to the ad | O        | NO\_USER\_INPUT, SEND\_DEFAULT\_UNLIMITED                    |

**preview\_properties (PREVIEW)**

These attributes are found in the preview\_properties of the PREVIEW creative type, the attributes can be updated via the PATCH request.

| Attribute          | Description   | Required | Possible values                                                                  |
| ------------------ | ------------- | -------- | -------------------------------------------------------------------------------- |
| preview\_media\_id | Tile image    | O        | UUID, cannot change when the Preview creative is part of an ad that has flighted |
| logo\_media\_id    | Tile logo     | O        | UUID                                                                             |
| preview\_headline  | Tile headline | R        | String                                                                           |

**composite\_properties (COMPOSITE)**

The creative\_ids attribute is found in the composite\_properties of the COMPOSITE creative type, the values in the creative\_ids attribute are the individual Snaps that make up a story ad. The PATCH request can be used to add/remove/replace (reorder) the values within the creative\_ids attribute.

| Attribute     | Description           | Required | Possible values      |
| ------------- | --------------------- | -------- | -------------------- |
| creative\_ids | Array of Creative IDs | R        | Array of UUID values |

### Attributes in attachments that can be added/updated

**web\_view\_properties (WEB\_VIEW, LENS\_WEB\_VIEW)** These attributes on web\_view\_properties are updatable.

| Attribute      | Description                                          | Required | Possible values        |
| -------------- | ---------------------------------------------------- | -------- | ---------------------- |
| url            | The url to be opened on swipe-up                     | R        | URL string, SSL hosted |
| block\_preload | Determines if page will be preloaded before swipe-up | O        | Boolean                |

**app\_install\_properties (APP\_INSTALL, LENS\_APP\_INSTALL)** These attributes on app\_install\_properties are updatable.

| Attribute         | Description                                                                   | Required | Possible values          |
| ----------------- | ----------------------------------------------------------------------------- | -------- | ------------------------ |
| app\_name         | App name                                                                      | R        | String (max 30 per docs) |
| ios\_app\_id      | iOS App Store ID (at least one of ios\_app\_id or android\_app\_url required) | O        | String                   |
| android\_app\_url | Play package ID (at least one of ios\_app\_id or android\_app\_url required)  | O        | String                   |
| icon\_media\_id   | App icon media                                                                | R        | UUID                     |
| product\_page\_id | iOS Custom Product Page                                                       | O        | String                   |

**ar\_extension\_properties (APP\_INSTALL)**

The ar\_extension\_properties can be part of APP\_INSTALL creatives, all the attributes within the ar\_extension\_properties are updatable.

| Attribute                           | Description                                                                                                                                                               | Required | Possible values                     |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ----------------------------------- |
| lens\_media\_id                     | Lens package opened from the AR extension on the video snap                                                                                                               | R        | UUID of Media of type LENS\_PACKAGE |
| product\_info\_card\_display\_mode  | This attribute is only valid if the lens has been tagged with a Product.Determines if the product info card gets carried over into AR Lens. If left out, defaults to HIDE | O        | SHOW, HIDE                          |
| ar\_extension\_button\_text         | Call to action text on the AR extension button                                                                                                                            | O        | TRY\_ON , AR\_LENS                  |
| ar\_extension\_button\_color\_theme | Button color theme                                                                                                                                                        | O        | DARK\_GRAY, LIGHT\_GRAY             |

**deep\_link\_properties (DEEP\_LINK, LENS\_DEEP\_LINK)** These attributes on deep\_link\_properties are updatable.

| Attribute                | Description                                                                   | Required | Possible values                   |
| ------------------------ | ----------------------------------------------------------------------------- | -------- | --------------------------------- |
| deep\_link\_uri          | Deep link URL                                                                 | R        | String                            |
| app\_name                | App name                                                                      | R        | String (max 30 characters)        |
| ios\_app\_id             | iOS App Store ID (at least one of ios\_app\_id or android\_app\_url required) | R        | String                            |
| android\_app\_url        | Play package ID (at least one of ios\_app\_id or android\_app\_url required)  | R        | String                            |
| icon\_media\_id          | App icon media                                                                | R        | UUID                              |
| web\_view\_fallback\_url | Web fallback URL, only used if fallback\_type is WEB\_SITE                    | O        | String                            |
| fallback\_type           | Used if app is not installed                                                  | O        | APP\_INSTALL (default), WEB\_SITE |
| product\_page\_id        | iOS Custom Product Page                                                       | O        | String                            |

**ad\_to\_call\_properties (AD\_TO\_CALL)**

These attributes on the ad\_to\_call\_properties are updatable.

| Attribute         | Description           | Required | Possible values |
| ----------------- | --------------------- | -------- | --------------- |
| phone\_number\_id | Verified phone number | R        | UUID            |

**ad\_to\_message\_properties (AD\_TO\_MESSAGE)**

These attributes on the ad\_to\_message\_properties are updatable.

| Attribute         | Description                           | Required | Possible values |
| ----------------- | ------------------------------------- | -------- | --------------- |
| phone\_number\_id | Verified phone number                 | R        | UUID            |
| message           | Pre-filled SMS (AD\_TO\_MESSAGE only) | R        | String          |

**ad\_to\_lens\_properties (AD\_TO\_LENS)**

| Attribute       | Description                                                                                                                     | Required | Possible values            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------- |
| lens\_media\_id | The Media ID of the lens to be opened upon swipe up, cannot change when the Preview creative is part of an ad that has flighted | R        | UUID of Media of lens type |

### Non-editable attributes

| Attribute / case                                                                       | Why                                                                                                   |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| id, ad\_account\_id, type                                                              | Identity and format; type cannot change after creation                                                |
| created\_at, updated\_at, packaging\_status, review\_status, rejection/approval fields | System only and review attributes                                                                     |
| skippable                                                                              | Immutable on update; use forced\_view\_eligibility instead.                                           |
| collection\_properties (COLLECTION type creatives)                                     | The only attribute on the collection\_properties is the interaction\_zone\_id which cannot be updated |

## Get All Creatives

This endpoint retrieves all creatives associated with an *ad account*.

### HTTP Request

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### Parameters

| Parameter       | Description                                                                                                                                                                                                          | Possible values                                                                                                                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ad\_account\_id | The Ad Account ID where the Creatives are held                                                                                                                                                                       |                                                                                                                                                                                                           |
| sort            | Sorts the resulting Creatives in descending order, either by when they were last updated or by when they were created, this parameter can be combined with limit, but cannot be combined with type or review\_status | updated\_at-desc, created\_at-desc                                                                                                                                                                        |
| limit           | URL Parameter for pagination, sets the number of Creatives per page returned                                                                                                                                         | 50-1000                                                                                                                                                                                                   |
| review\_status  | URL Parameter to select Creatives based on their review\_status                                                                                                                                                      | PENDING\_REVIEW, APPROVED,DISAPPROVED                                                                                                                                                                     |
| type            | URL Parameter to select Creatives based on their type                                                                                                                                                                | SNAP\_AD, APP\_INSTALL, WEB\_VIEW, DEEP\_LINK, AD\_TO\_LENS, AD\_TO\_CALL, AD\_TO\_MESSAGE, PREVIEW, COMPOSITE, LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK, COLLECTION, LEAD\_GENERATION |

### Example 1 - Fetch all Creatives

This example fetches all the Creatives within an Ad Account.

```shell
curl "https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives" \
  -H "Authorization: Bearer  meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "57b0171900ff0c73f50d5bd2f10001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010106",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "184fe3d0-ff80-4388-8d5f-05c340eff231",
        "updated_at": "2016-08-14T06:54:38.229Z",
        "created_at": "2016-08-14T06:54:38.229Z",
        "name": "Creative LFV",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "LONGFORM_VIDEO",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "WATCH",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "longform_video_properties": {
          "video_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837"
        }
      }
    },
    {
      "sub_request_status": "success",
      "creative": {
        "id": "1c7065c2-ad9f-41cc-b2c5-d48d9810439b",
        "updated_at": "2016-08-14T06:56:48.631Z",
        "created_at": "2016-08-14T06:56:48.631Z",
        "name": "Creative App Install",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "APP_INSTALL",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "INSTALL_NOW",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "app_install_properties": {
          "app_name": "Cool App Yo",
          "ios_app_id": "447188370",
          "android_app_url": "com.snapchat.android",
          "icon_media_id": "ab32d7e5-1f80-4e1a-a76b-3c543d2b28e4"
        }
      }
    },
    {
      "sub_request_status": "success",
      "creative": {
        "id": "313e8415-6294-47d6-b064-5a0d9f21d224",
        "updated_at": "2016-08-14T06:54:52.107Z",
        "created_at": "2016-08-14T06:54:52.107Z",
        "name": "Creative LFV 2",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "LONGFORM_VIDEO",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "WATCH",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "longform_video_properties": {
          "video_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837"
        }
      }
    },
    {
      "sub_request_status": "success",
      "creative": {
        "id": "67e4296c-486b-4bf3-877b-f34e8eeb173c",
        "updated_at": "2016-08-14T06:58:12.768Z",
        "created_at": "2016-08-14T06:58:12.768Z",
        "name": "Creative WV",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "WEB_VIEW",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "call_to_action": "VIEW_MORE",
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "http://snapchat.com/ads"
        }
      }
    },
    {
      "sub_request_status": "success",
      "creative": {
        "id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "updated_at": "2016-08-14T06:45:04.300Z",
        "created_at": "2016-08-14T06:45:04.300Z",
        "name": "Creative Creative",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "SNAP_AD",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE"
      }
    }
  ]
}
```

### Example 2 - Fetch all approved Collection Creatives

This example uses the `type` and `review_status` parameters to only fetch **COLLECTION** type Creatives with the **APPROVED** review status.

```shell
curl "/v1/adaccounts/57225ba6-7559-4000-9663-bace8adff5f2/creatives?limit=100&type=COLLECTION&review_status=APPROVED" \
  -H "Authorization: Bearer  meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
    "request_status": "SUCCESS",
    "request_id": "29f6e26e-dd0b-48de-a8c7-46526bb2c501",
    "paging": {},
    "creatives": [
        {
            "sub_request_status": "SUCCESS",
            "creative": {
                "id": "049740c9-c320-4343-a3b3-5b07a1a85fb7",
                "updated_at": "2023-08-11T11:37:36.606Z",
                "created_at": "2023-08-11T11:32:55.443Z",
                "name": "Badger Catalog DPA Collection Creative",
                "ad_account_id": "57225ba6-7559-4000-9663-bace8adff5f2",
                "type": "COLLECTION",
                "packaging_status": "SUCCESS",
                "review_status": "APPROVED",
                "review_status_details": "",
                "shareable": false,
                "headline": "Lovely shopping",
                "brand_name": "Kargo Test",
                "render_type": "DYNAMIC",
                "dynamic_render_properties": {
                    "dynamic_template_id": "da24c423-44f0-43ff-9c4a-1b5f5b7544b7",
                    "product_set_id": "e9161ea4-5ab5-4402-addb-52e37a5dfd1e"
                },
                "top_snap_crop_position": "MIDDLE",
                "ad_product": "SNAP_AD",
                "collection_properties": {
                    "interaction_zone_id": "59895cd1-924e-48e0-8ab1-0420651081a9",
                    "default_fallback_interaction_type": "SHOWCASE",
                    "showcase_properties": {
                        "product_set_id": "e9161ea4-5ab5-4402-addb-52e37a5dfd1e",
                        "interaction_type": "WEB_VIEW",
                        "callout_text": "Super lovely shopping",
                        "web_view_properties": {
                            "url": "https://www.example.com",
                            "allow_snap_javascript_sdk": false,
                            "use_immersive_mode": false,
                            "deep_link_urls": [],
                            "block_preload": false
                        }
                    }
                },
                "profile_properties": {
                    "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
                },
                "semantic_id": "1937767549"
            }
        },
        {
            "sub_request_status": "SUCCESS",
            "creative": {
                "id": "0ffb88c8-a70b-447a-b2ac-60b891f1ff9b",
                "updated_at": "2024-11-14T20:09:18.924Z",
                "created_at": "2023-06-14T18:19:59.390Z",
                "name": "Honeybear Collection Ad (non-DPA)",
                "ad_account_id": "57225ba6-7559-4000-9663-bace8adff5f2",
                "type": "COLLECTION",
                "packaging_status": "SUCCESS",
                "review_status": "APPROVED",
                "review_status_details": "",
                "shareable": true,
                "forced_view_eligibility": "NONE",
                "headline": "Spectacles by Snap",
                "brand_name": "Spectacles",
                "render_type": "STATIC",
                "top_snap_media_id": "714513fc-b614-43bb-bde1-cb9ddb991d38",
                "top_snap_crop_position": "MIDDLE",
                "ad_product": "SNAP_AD",
                "collection_properties": {
                    "interaction_zone_id": "b140c36a-bbb7-4ebe-91ae-e85b6edd1dd3",
                    "default_fallback_interaction_type": "WEB_VIEW",
                    "web_view_properties": {
                        "url": "https://www.example.com/",
                        "allow_snap_javascript_sdk": false,
                        "use_immersive_mode": false,
                        "deep_link_urls": [],
                        "block_preload": false
                    }
                },
                "profile_properties": {
                    "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
                },
                "semantic_id": "2051240254"
            }
        },
        ...
        {
            "sub_request_status": "SUCCESS",
            "creative": {
                "id": "fe3a6b36-9516-4880-976a-f1f74c0926d0",
                "updated_at": "2022-04-27T22:27:48.703Z",
                "created_at": "2022-03-07T23:03:34.250Z",
                "name": "Badger Digging Supplies - Dynamic Collection Ad",
                "ad_account_id": "57225ba6-7559-4000-9663-bace8adff5f2",
                "type": "COLLECTION",
                "packaging_status": "SUCCESS",
                "review_status": "APPROVED",
                "review_status_details": "",
                "shareable": true,
                "headline": "Spectacles",
                "brand_name": "Spectacles by Snap",
                "render_type": "DYNAMIC",
                "dynamic_render_properties": {
                    "dynamic_template_id": "853191d6-140c-4181-b9a8-12721f444674",
                    "product_set_id": "067e36fa-c61c-4be9-af66-04ca82aea33a"
                },
                "top_snap_crop_position": "MIDDLE",
                "ad_product": "SNAP_AD",
                "collection_properties": {
                    "interaction_zone_id": "5a8b31d5-6973-4362-8538-1d0cfdc0aae6",
                    "default_fallback_interaction_type": "WEB_VIEW"
                }
            }
        }
    ]
}
```

## Get a Specific Creative

This endpoint retrieves a specific Creative.

### HTTP Request

`GET https://adsapi.snapchat.com/v1/creatives/{creative_id}`

### URL Parameters

| Parameter    | Description                        |
| ------------ | ---------------------------------- |
| creative\_id | The ID of the creative to retrieve |

### Example - Get specific Creative

```shell
curl "https://adsapi.snapchat.com/v1/creatives/c1e6e929-acec-466f-b023-852b8cacc18f" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "success",
  "request_id": "57b017a400ff057ca1dcf703da0001737e616473617069736300016275696c642d35396264653638322d312d31312d3700010101",
  "creatives": [
    {
      "sub_request_status": "success",
      "creative": {
        "id": "c1e6e929-acec-466f-b023-852b8cacc18f",
        "updated_at": "2016-08-14T06:45:04.300Z",
        "created_at": "2016-08-14T06:45:04.300Z",
        "name": "Creative Creative",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "SNAP_AD",
        "packaging_status": "PENDING",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
        "top_snap_crop_position": "MIDDLE"
      }
    }
  ]
}
```

## Fetch Multiple Creatives (POST)

This endpoint allows you to request up to 2,000 specific Creatives from the same Ad Account by using the POST request body.

### HTTP Request

`POST https://adsapi.snapchat.com/v1/{ad_account_id}/get_creatives_by_ids`

### Body Parameters

| Parameter   | Description                                             |
| ----------- | ------------------------------------------------------- |
| entity\_ids | Array of up to 2000 entries of `{"id":"{creative_id}"}` |

### Example - Fetch Multiple Creatives (POST)

```shell
curl -X POST \
  -d '{"entity_ids":[{"id":"56ccaefb-db15-408a-895b-cfb24bef5c4b"},{"id":"1be9e61a-8cbc-46ad-a136-97295c0133cd"},{"id":"419ad1d0-4aa4-4899-8de1-22e6cb64899c"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/72225ba6-7559-4000-9663-bace8adff5f2/get_creatives_by_ids
```

> The above command fetches three Creatives and returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "58abe009-5887-4d8f-add7-67ab401e06c9",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "56ccaefb-db15-408a-895b-cfb24bef5c4b",
        "updated_at": "2025-07-11T15:43:50.232Z",
        "created_at": "2025-07-11T15:43:50.232Z",
        "name": "Snap pillow",
        "ad_account_id": "72225ba6-7559-4000-9663-bace8adff5f2",
        "type": "COMPOSITE",
        "packaging_status": "SUCCESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "playback_type": "LOOPING",
        "headline": "Snap Pillows",
        "render_type": "STATIC",
        "top_snap_crop_position": "MIDDLE",
        "composite_properties": {
          "creative_ids": ["9dfca424-27d3-457f-87ff-3d106ca3edbd"]
        },
        "ad_product": "SNAP_AD",
        "preview_creative_id": "2cb692ea-34c5-4ef4-aa62-6f1f9a0663e2",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "semantic_id": "2014178014",
        "creator_partnership_type": "BRAND_PARTNERSHIP",
        "creator_profile_properties": {
          "profile_id": "c9e519eb-0a23-40cf-b538-36f2f1599f57"
        },
        "profile_tagged_in_headline": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        }
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "1be9e61a-8cbc-46ad-a136-97295c0133cd",
        "updated_at": "2025-09-25T14:01:10.396Z",
        "created_at": "2025-05-29T12:43:45.133Z",
        "name": "Webview Creative with AR Extension",
        "ad_account_id": "72225ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "APPROVED",
        "review_status_details": "",
        "shareable": true,
        "forced_view_eligibility": "NONE",
        "headline": "See the World Your Way",
        "call_to_action": "GET_NOW",
        "cta_color_display_mode": "AUTO_COLOR_DETECTION",
        "render_type": "STATIC",
        "top_snap_media_id": "c7f9387a-bae0-4ea4-84ba-0204b30a778e",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://spectacles.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": true,
          "web_browser_type": "SNAP"
        },
        "ad_product": "SNAP_AD",
        "ar_extension_properties": {
          "lens_media_id": "2f5fa39a-0d15-4f38-b8f7-6b901fc8b847",
          "product_info_card_display_mode": "SHOW"
        },
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "semantic_id": "-2107334455",
        "primary_profile": "BRAND"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "419ad1d0-4aa4-4899-8de1-22e6cb64899c",
        "updated_at": "2024-05-28T12:20:37.378Z",
        "created_at": "2024-04-18T09:47:16.828Z",
        "name": "Story Ad - Auto generated Tile",
        "ad_account_id": "72225ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "SUCCESS",
        "review_status": "APPROVED",
        "review_status_details": "",
        "shareable": true,
        "forced_view_eligibility": "NONE",
        "headline": "See the world your way",
        "call_to_action": "MORE",
        "cta_color_display_mode": "AUTO_COLOR_DETECTION",
        "render_type": "STATIC",
        "top_snap_media_id": "714513fc-b614-43bb-bde1-cb9ddb991d38",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://www.spectacles.com",
          "allow_snap_javascript_sdk": false,
          "use_immersive_mode": false,
          "deep_link_urls": [],
          "block_preload": true,
          "web_browser_type": "SNAP"
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "c0ea278b-0449-4369-88d6-636e5d925f70"
        },
        "semantic_id": "-615606762"
      }
    }
  ]
}
```

## Deleting Creatives

There are four different methods to delete creatives.

* Direct API request - Delete a single Creative
* Direct API request - Delete up to 50 Creatives
* Asynchronous API request - Delete up to 1,000 Creatives
* Asynchronous API request - Delete all Creatives that aren’t part of an Ad, also referred to as Orphan deletion

The two asynchronous deletion methods use the same endpoint and return a job ID, they also require an Idempotency-Key in the header.

### Delete Eligibility and Data Retention

A Creative can be deleted only when all of the following are true:

* No active, paused, or draft Ad uses it.
* No COMPOSITE type creative refers to the Creative in its `creative_ids` attribute

Deleting an Ad, Ad Squad, Campaign, or Ad Account releases a Creative from the associated Ad use. Deleting a Creative that is part of a composite also deletes the composite.

Deleting a composite does not delete the creatives it refers to in the attribute `creative_ids`; an ORPHANS job can delete those later if they are otherwise unused.

Deleted Creatives can be retrieved with `read_deleted_entities=true` , reporting data remains available for deleted creatives, stats endpoints continue to return reporting data for deleted Creatives.

### Error messages - Deleting Creatives

| Result                                                        | Error message | Description                                                                              |
| ------------------------------------------------------------- | ------------- | ---------------------------------------------------------------------------------------- |
| Single Creative is in use                                     | E36149        | Creative can't be deleted if there are active entities attached to it.                   |
| Synchronous batch contains more than 50 IDs                   | E36151        | The number of creatives to delete exceeds the limit.                                     |
| Async EXPLICIT request contains more than 1,000 IDs           | HTTP 400      | bulk-operations request exceeds the interim batch cap of 1000 hierarchies/copies (got N) |
| Async ORPHANS request includes ids                            | HTTP 400      | E\_INVALID\_REQUEST: mode=ORPHANS takes no ids                                           |
| Another ORPHANS job is already in progress for the Ad Account | E36150        | A creative delete job is already in progress for this ad account.                        |
| Async request omits Idempotency-Key                           | E1004         | Idempotency-Key header is required for bulk-operations mutating verbs                    |

## Deleting a single Creative

This request deletes a single Creative, if the Creative cannot be deleted because its in use, the request fails with the error code E36149.

### HTTP Request

`DELETE https://adsapi.snapchat.com/v1/creatives/{creative_id}`

### Parameters

| Parameter    | Description                      |
| ------------ | -------------------------------- |
| creative\_id | ID of the Creative to be deleted |

### Example - Deleting a single Creative

```shell
curl -X DELETE "https://adsapi.snapchat.com/v1/creatives/21f620c0-66ef-4d84-9a7f-03d22df59974" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "11abe009-5887-4d8f-add7-67ab401e06c7",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "21f620c0-66ef-4d84-9a7f-03d22df59974"
      }
    }
  ]
}
```

## Deleting multiple Creatives

This request deletes up to 50 specified creatives in one Ad Account, the creatives to be deleted are passed in a comma separated array. The response includes a result for each individual creative, if a creative couldn't be deleted the `request_status` returned will be PARTIAL, and each non-deleted creative will have its own error.

If more than 50 Creative IDs are submitted via this request they will result in an error with the code E36151.

### HTTP Request

`DELETE https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives?ids={creative_id_1},{creative_id_2}`

### Parameters

| Parameter       | Description                                            |
| --------------- | ------------------------------------------------------ |
| ad\_account\_id | ID of the Ad Account that owns the Creatives           |
| ids             | Comma-separated Creative IDs; up to 50 IDs per request |

### Example 1 - Deleting multiple Creatives

In this example every Creative can be deleted and the `request_status` returned is SUCCESS.

```shell
curl -X DELETE "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/creatives?ids=fcbb14eb-02c2-4262-94b0-b8bab23850c0,c7cb70e7-e40b-4c76-a8ca-465e4d1cead6,a5bde96c-60dc-4759-9d72-d526cc1ae39f" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "71ebe009-5887-4d8f-add7-67ab401e06a8",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": { "id": "fcbb14eb-02c2-4262-94b0-b8bab23850c0" }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative": { "id": "c7cb70e7-e40b-4c76-a8ca-465e4d1cead6" }
    },
    {
      "sub_request_status": "SUCCESS",
      "creative": { "id": "a5bde96c-60dc-4759-9d72-d526cc1ae39f" }
    }
  ]
}
```

### Example 2 - Deleting multiple Creatives

In this example only one out of two of the specified creatives could be deleted, the returned `request_status` is PARTIAL and the individual reason is shown for the creative that couldn't be deleted.

```shell
curl -X DELETE "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/creatives?ids=df7d84ea-40ff-4db9-b64c-ba4ce8dd7e2a,421a9011-4d78-4abf-915a-0c46633b2ace" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "PARTIAL",
  "request_id": "9e1944f9-9c88-43ab-9d43-0c4c64c5bf7c",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "df7d84ea-40ff-4db9-b64c-ba4ce8dd7e2a"
      }
    },
    {
      "sub_request_error_reason": "Error code: E36149, message: Creative can't be deleted if there are active entities attached to it. : [Creative is attached to 1 active ad(s): 83e0cca0-2d67-495b-a81a-2e1f45d9ac6c]",
      "sub_request_status": "ERROR",
      "creative": {
        "id": "421a9011-4d78-4abf-915a-0c46633b2ace"
      }
    }
  ]
}
```

## Deleting multiple Creatives - Asynchronous

The asynchronous delete request can be used to delete batches of up to 1,000 creatives in the same Ad Account, or all creatives that aren't part of of an ad.

This request requires an `Idempotency-Key` in the header, the idempotency key is a random UUID. The key lets the API recognize retries of the same logical submission: if a client times out and resends the request with the same key, the API returns the existing job instead of starting another one. This helps prevent duplicate or unintended deletion work.

The key is scoped to the Ad Account and operation, so using the same key for a different account or operation does not collide. Use a new key for each new job, do not reuse a key with a different request body; the API rejects that request because the key already identifies the original submission.

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/bulk-operations:delete`

### Headers

| Parameter       | Description                                       |
| --------------- | ------------------------------------------------- |
| Idempotency-Key | Unique key (UUID) for this logical job submission |
| Content-Type    | application/json                                  |
| Authorization   | Bearer token                                      |

### Request URL Parameters

| Parameter       | Description                                   |
| --------------- | --------------------------------------------- |
| ad\_account\_id | ID of the Ad Account containing the Creatives |

### Body Parameters

| Parameter    | Required     | Description                        | Possible values              |
| ------------ | ------------ | ---------------------------------- | ---------------------------- |
| target\_type | Yes          | Entity type for this operation     | CREATIVE                     |
| mode         | Yes          | Selects which Creatives to delete  | EXPLICIT, ORPHANS            |
| ids          | For EXPLICIT | Creative IDs to delete; 1–1000 IDs | Array of Creative ID strings |

### Deleting multiple Creatives - Asynchronous - EXPLICIT

This asynchronous request uses the EXPLICIT mode and can be used to delete between 1 and 1,000 Creatives.

### Example - EXPLICIT mode

This request will delete the list of three Creative IDs provided in the body of the request.

```shell
curl -X POST \
  -d '{"target_type": "CREATIVE","mode": "EXPLICIT","ids":["ce2caee1-7cb2-4c3a-90fb-9e395a32eb06","ff210a4f-3d01-4ab4-bbd0-06b32927fe6b","46b7f4ac-f794-42a1-b0d8-66195a253793"]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Idempotency-Key: {unique_key}" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/bulk-operations:delete
```

> The above command returns JSON structured like this:

```json
{
  "job_id": "a7135066-3c43-5e8f-a714-1258e4f48ba1"
}
```

### Deleting multiple Creatives - Asynchronous - ORPHANS

This asynchronous request uses the ORPHANS mode and is used to delete all unused Creatives in the Ad Account as per the [Delete eligibility](/marketing-api/Ads-API/creatives.md#delete-eligibility-and-data-retention).

Only one ORPHANS job can run per Ad Account at a time, if you attempt to launch another ORPHANS whilst one is already in progress it will fail with the error code E36150.

### Example - ORPHANS mode

This request will delete all unused creatives in the ad account.

```shell
curl -X POST \
  -d '{"target_type": "CREATIVE","mode": "ORPHANS"}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Idempotency-Key: {unique_key}" \
  https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/bulk-operations:delete
```

> The above command returns JSON structured like this:

```json
{
  "job_id": "b4235066-3c43-3e8f-a714-1258e4f48bc6"
}
```

## Get the status of an asynchronous Delete job

This request retrieves the status of an asynchronous job, if the job has finished running the result will be returned.

| Job status | Description               |
| ---------- | ------------------------- |
| SCHEDULED  | The job is scheduled      |
| PENDING    | The job is pending launch |
| RUNNING    | The job is running        |
| COMPLETED  | The job is completed      |
| FAILED     | The job failed            |
| CANCELLED  | The job was cancelled     |

### HTTP Request

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/bulk-operations/{job_id}`

### Parameters

| Parameter       | Description                                      |
| --------------- | ------------------------------------------------ |
| ad\_account\_id | ID of the Ad Account where the job was submitted |
| job\_id         | ID returned when the job was created             |

### Example Get Job Status - RUNNING

```shell
curl "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/bulk-operations/b4235066-3c43-3e8f-a714-1258e4f48bc6" \
  -H "Authorization: Bearer meowmeowmeow"
```

> While a job is running, the response contains status and timestamps::

```json
{
  "job_id": "b4235066-3c43-3e8f-a714-1258e4f48bc6",
  "operation_type": "DELETE",
  "status": "RUNNING",
  "created_at": "2026-11-04T18:49:40.314Z",
  "updated_at": "2026-11-04T18:49:41.885Z"
}
```

### Example Get Job Status - EXPLICIT - COMPLETED

An explicit job returns one result per input ID.

* SUCCEEDED means the Creative was deleted
* SKIPPED means it was not deleted
* FAILED means an error stopped that item's deletion

The error object explains a skipped or failed result.

```shell
curl "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/bulk-operations/b4235066-3c43-3e8f-a714-1258e4f48bc6" \
  -H "Authorization: Bearer meowmeowmeow"
```

> When a job has completed the response contains the results:

```json
{
  "job_id": "b4235066-3c43-3e8f-a714-1258e4f48bc6",
  "operation_type": "DELETE",
  "status": "COMPLETED",
  "results": [
    {
      "input_id": "ce2caee1-7cb2-4c3a-90fb-9e395a32eb06",
      "status": "SUCCEEDED",
      "deleted_ids": ["ce2caee1-7cb2-4c3a-90fb-9e395a32eb06"],
      "entity_type": "CREATIVE"
    },
    {
      "input_id": "ff210a4f-3d01-4ab4-bbd0-06b32927fe6b",
      "status": "SKIPPED",
      "deleted_ids": [],
      "error": {
        "code": "E36149",
        "message": "Error code: E36149, message: Creative can't be deleted if there are active entities attached to it."
      },
      "entity_type": "CREATIVE"
    },
    {
      "input_id": "46b7f4ac-f794-42a1-b0d8-66195a253793",
      "status": "SUCCEEDED",
      "deleted_ids": ["46b7f4ac-f794-42a1-b0d8-66195a253793"],
      "entity_type": "CREATIVE"
    }
  ],
  "created_at": "2026-11-04T18:49:40.314Z",
  "updated_at": "2026-11-04T18:49:41.885Z"
}
```

### Example Get Job Status - ORPHANS - COMPLETED

An ORPHANS job reports progress counts, not a result for each Creative.

* `total` is the number checked
* `completed` is the number deleted
* `failed` is the number that couldn’t be deleted due to an error

Creatives that were in use or already deleted are counted in `total` but not in `completed` or `failed`.

```shell
curl "https://adsapi.snapchat.com/v1/adaccounts/22225ba6-7559-4000-9663-bace8adff5f2/bulk-operations/9a700357-d9bc-453f-b271-1f16fb12500c" \
  -H "Authorization: Bearer meowmeowmeow"
```

> When a job has completed the response contains the results split across `total`, `completed` and `failed`: The `progress` numbers is an actual count, not a percentage of the job or the ad account.

```json
{
  "job_id": "9a700357-d9bc-453f-b271-1f16fb12500c",
  "operation_type": "DELETE",
  "status": "COMPLETED",
  "progress": {
    "total": 58,
    "completed": 13,
    "failed": 0
  },
  "results": [],
  "created_at": "2026-11-04T19:13:27.837Z",
  "updated_at": "2026-11-04T19:13:44.239Z"
}
```

## Cancel an Orphans Delete Job

Only a job using `"mode":"ORPHANS"` can be cancelled, a job using `"mode":"EXPLICIT"` cannot be cancelled.

## HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/bulk-operations/{job_id}:cancel`

### Parameters

| Parameter       | Description                                      |
| --------------- | ------------------------------------------------ |
| ad\_account\_id | ID of the Ad Account where the job was submitted |
| job\_id         | ID of the job to be cancelled                    |

### Example - Part 1. Cancel an ORPHANS Job

The response from a requested cancellation shows the job's status before cancellation, so it may still read `SCHEDULED`, `PENDING` or `RUNNING`.

```shell
curl -X POST \
"https://adsapi.snapchat.com/v1/adaccounts/f249cfe1-973f-4a04-899a-c1f65b9070a0/bulk-operations/9a700357-d9bc-453f-b271-1f16fb12500c:cancel" \
-H "Authorization: Bearer {access_token}"
```

> The above command returns JSON structured like this:

```json
{
  "job_id": "9a700357-d9bc-453f-b271-1f16fb12500c",
  "operation_type": "DELETE",
  "status": "RUNNING",
  "progress": {
    "total": 58,
    "completed": 13,
    "failed": 0
  },
  "results": [],
  "created_at": "2026-11-04T19:13:27.837Z",
  "updated_at": "2026-11-04T19:13:35.102Z"
}
```

### Example - Part 2. Confirm the cancellation

To verify that the job was cancelled use a request to check the Job status. The `completed` number can keep rising between the two responses, this is because deletions already in flight will finish before the job stops.

```shell
curl \
"https://adsapi.snapchat.com/v1/adaccounts/f249cfe1-973f-4a04-899a-c1f65b9070a0/bulk-operations/9a700357-d9bc-453f-b271-1f16fb12500c" \
-H "Authorization: Bearer {access_token}"
```

> The above command returns JSON structured like this:

```json
{
  "job_id": "9a700357-d9bc-453f-b271-1f16fb12500c",
  "operation_type": "DELETE",
  "status": "CANCELLED",
  "progress": {
    "total": 58,
    "completed": 21,
    "failed": 0
  },
  "results": [],
  "created_at": "2026-11-04T19:13:27.837Z",
  "updated_at": "2026-11-04T19:13:38.560Z"
}
```

## Get Snapcode preview for a Creative

This endpoint generates a snapcode preview for a specific creative, the lifetime of the snapcode is 7 days. The attribute `expires_at` defines the time that the snapcode will stop functioning.

### HTTP Request

`GET https://adsapi.snapchat.com/v1/creatives/{creative_id}/snapcode`

### URL Parameters

| Parameter    | Description                                        |
| ------------ | -------------------------------------------------- |
| creative\_id | ID of the creative that the preview is created for |

```shell
curl "https://adsapi.snapchat.com/v1/creatives/c1e6e929-acec-466f-b023-852b8cacc54f/snapcode" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5aa15e8000ff03acde535d9a200001737e616473617069736300016275696c642d62633562363761342d312d3134372d3600013326",
  "creative_id": "c1e6e929-acec-466f-b023-852b8cacc54f",
  "expires_at": "2018-03-09T15:51:33.248Z",
  "snapcode_link": "https://adsapi.snapchat.com/snapcodeimage/c1e6e929-acec-466f-b023-852b8cacc54f/352a899e-4a9d-3fdf-8efe-9bac9b8a0a21"
}
```

## Generate Snap hosted preview page

This endpoint generates a set of values that can be used to construct a preview page hosted with Snap using the url `https://ad-preview.snapchat.com`. The preview url doesn't require any login and is available for 90 days.

### How to construct a preview url

The response from the endpoint contains a `creative_preview_link` which can be parsed to access the necessary values:

* `creative_id`
* `expires_at`
* `signature`

These values need to be used to construct the preview URL: `https://ad-preview.snapchat.com/?creative_id={CREATIVE_ID}&expires_at={EXPIRES_AT}&signature={SIGNATURE}`

### Further uses

The `creative_preview_link` in the response returns a JSON representation of the Creative, this can be used with the Snapchat Creative Preview API to generate a JSON preview of the Creative.

> The above command returns JSON structured like this:

```json
{
  "id": "2d8f889e-8443-4fa5-8c5d-3e200e169907",
  "name": "Emoji - App Install Ad",
  "ad_account_name": "Bitmoji Ad Account",
  "type": "APP_INSTALL",
  "render_type": "STATIC",
  "headline": "Your personal emoji",
  "call_to_action": "INSTALL_NOW",
  "top_snap_media_type": "VIDEO",
  "top_snap_crop_position": "MIDDLE",
  "top_snap_media_download_link": "https://storage.googleapis.com/ad-manager-creatives-production-europe/7792932b-b01b-4d3c-97e5-b08ead0c7242/f755dac7-e292-40f6-bf2b-f9663f115eed.mp4",
  "media_file_name": "7755dac7-e292-40f6-bf2b-f9663f115eed.mp4",
  "profile_name": "Spectacles",
  "profile_logo_url": "https://cf-st.sc-cdn.net/aps/bolt/aGR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRFl1THpnZUIxS1hZckJsbEdkYVhjP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,640_FMpng",
  "profile_logo_primary_color": "",
  "scancode_id": "6bcb9ded-b567-3eb6-ab45-a2ce5e2e404d",
  "cta_color_display_mode": "AUTO_COLOR_DETECTION",
  "app_install_preview": {
    "app_name": "Bitmoji",
    "ios_app_id": "868077558",
    "android_app_url": "com.bitstrips.imoji",
    "media_download_link": "https://storage.googleapis.com/ad-manager-creatives-production-europe/8c54d978-b797-4947-bc76-4d242287dad9/7610efdc-1367-4e6f-ada2-33630768b961.png"
  },
  "chat_preview": {
    "additional_messages": [
      {
        "chat_message_type": "UNRECOGNIZED"
      }
    ]
  }
}
```

### HTTP Request

`GET https://adsapi.snapchat.com/v1/creatives/{creative_id}/creative_preview`

### URL Parameters

| Parameter    | Description                                        |
| ------------ | -------------------------------------------------- |
| creative\_id | ID of the creative that the preview is created for |

```shell
curl "https://adsapi.snapchat.com/v1/creatives/c1e6e929-acec-466f-b023-852b8cacc54f/snapcode" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "21deba99-a0b6-42e4-b8c9-cad954aac233",
  "creative_id": "3411c824-650f-48ae-bdc8-37398b6168e2",
  "expires_at": "2026-01-13T23:29:13.709Z",
  "creative_preview_link": "https://adsapi.snapchat.com/media/creative_preview?creative_id=3411c824-650f-48ae-bdc8-37398b6168e2&expires_at=1768346953709&signature=MGQCMH5i7LrKXWNZv7HsjN73uR-BsZaNgYK5XWjzFrQ7iPfVQgHW5bi7tSSLDda2Ds150gIwVC-7Hwk5NVuia3SxvzshZEtoFqqq2vOi9ATbmHQN1ORr2PbBH0tofTUoCqI_kZRH"
}
```

## Attaching a Public Profile to a Creative

To attach a Public Profile with a Creative you need to include the `profile_properties` attribute when you create (POST), or update (PUT), the Creative.

The [Sharing Policies](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#list-sharing-policies) endpoint in the [Public Profile API](/marketing-api/Public-Profile-API/Introduction.md) can be used to list all the Public Profiles that are available for an Ad Account/Organization.

### profile\_properties

| Attribute   | Description                                     | Required | Possible Values      |
| ----------- | ----------------------------------------------- | -------- | -------------------- |
| profile\_id | ID of Public profile to be used in the Creative | R        | ID of Public profile |

### Example

```shell
curl -X PUT \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  'https://adsapi.snapchat.com/v1/adaccounts/12325ba6-7559-4000-9663-bace8adff5f2/creatives' \
  -D '{
        "creatives": [{
          "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
          "brand_name": "Example Inc",
          "id": "7772efab-028d-40ec-aa9d-7eb8f065c10a",
          "headline": "For all Citrus Fans",
          "web_view_properties":
          {
            "url": "https://www.example.com/intro?utm_source=snapchat&utm_medium=paidsocial&utm_campaign=2019_citrus",
            "block_preload": true
          },
          "type": "WEB_VIEW",
          "ad_product": "SNAP_AD",
          "top_snap_media_id": "647e6398-7e44-4ae5-a19d-c400b93bce32",
          "top_snap_crop_position": "MIDDLE",
          "name": "Citrus Creative",
          "call_to_action": "LISTEN",
          "shareable": true,
          "profile_properties":
          {
            "profile_id": "62cf5c50-8343-48d3-a0a7-3ed45b75fa10"
          }
        }]
    }'
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5c3008ed00ff04a89c4d5c66150001737e616473617069736300016275696c642d31326365666331382d312d3232362d3000000003",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "7772efab-028d-40ec-aa9d-7eb8f065c10a",
        "updated_at": "2019-01-11T21:21:50.991Z",
        "created_at": "2018-12-05T16:04:09.772Z",
        "name": "Citrus Creative",
        "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
        "type": "WEB_VIEW",
        "packaging_status": "IN_PROGRESS",
        "review_status": "PENDING_REVIEW",
        "shareable": true,
        "headline": "For all Citrus Fans",
        "brand_name": "Example Inc",
        "call_to_action": "LISTEN",
        "top_snap_media_id": "647e6398-7e44-4ae5-a19d-c400b93bce32",
        "top_snap_crop_position": "MIDDLE",
        "web_view_properties": {
          "url": "https://www.example.com/intro?utm_source=snapchat&utm_medium=paidsocial&utm_campaign=2019_citrus",
          "deep_link_urls": [],
          "block_preload": true
        },
        "ad_product": "SNAP_AD",
        "profile_properties": {
          "profile_id": "62cf5c50-8343-48d3-a0a7-3ed45b75fa10"
        }
      }
    }
  ]
}
```

## Create a Partnership Ad Creative

If a Creator has [accepted an invite request from an advertiser](/marketing-api/Creator-Ads/PartnershipSetup.md#step-3-creator-receives-notification) for a collaboration, the advertiser will be able to set up partnership creatives which use the attribute `creator_partnership_type`, these types of creatives come in two different types:

### Brand Partnership

This type of creative uses `'creator_partnership_type':'BRAND_PARTNERSHIP'` and uses an organic snap posted by the creator as a top snap. The creator tags the advertiser in an organic posted Snap, the advertiser will be able to [find](/marketing-api/Creator-Ads/BrandPartnerships.md#step-1-discover-tagged-content) and [claim the snap](/marketing-api/Creator-Ads/BrandPartnerships.md#step-2-claim-the-content) in order to link the Media entity to their own Ad Account.

The advertiser should use this Media entity as a top snap in a Partnership creative, this creative will use the advertisers own public profile and should define this by setting `'primary_profile':'BRAND'`

The metrics when this Creative runs as an Ad will be a [combination](/marketing-api/Public-Profile-API/Metrics.md#combined-metrics) of the organic metrics and the paid metrics from the advertisers ad.

### Ad Partnership

This type of creative uses `'creator_partnership_type':'AD_PARTNERSHIP'` and a media file provided by the advertiser, but using the Creator's public profile, to make such a selection the first step would be to [list all creators](/marketing-api/Creator-Ads/AdPartnerships.md#step-1-list-available-ad-partners) that the advertiser has a collaboration set up with.

The advertiser should select the creator in question and then go ahead and [set up a Creative](/marketing-api/Creator-Ads/AdPartnerships.md#step-2-create-ad-with-creator-as-primary-profile) setting `primary_profile:` `"CREATOR"`

### HTTP Request

`POST https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/creatives`

### URL Parameters

| Parameter       | Description   |
| --------------- | ------------- |
| ad\_account\_id | Ad Account ID |

### Additional Attributes

The following attributes should be added to the basic creative.

| Attribute                     | Required | Description                                                                                 |
| ----------------------------- | -------- | ------------------------------------------------------------------------------------------- |
| creator\_partnership\_type    | Yes      | BRAND\_PARTNERSHIP, AD\_PARTNERSHIP                                                         |
| profile\_tagged\_in\_headline | No       | To get the brand tagged, add this parameter with brand’s profile id                         |
| creator\_profile\_properties  | No       | The profile id of the creator of the snap, if left null, creative will show brand’s profile |

```shell
curl -X POST \
  -H "Authorization: Bearer meowmeowmeow" \
  -H "Content-Type: application/json" \
  'https://adsapi.snapchat.com/v1/adaccounts/12325ba6-7559-4000-9663-bace8adff5f2/creatives' \
  -D '{
        "creatives": [{
          "name":"Creative Creative",
          "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
          "type": "WEB_VIEW",
          "shareable": true,
          "forced_view_eligibility": "SIX_SECONDS",
          "headline": "No holding back",
          "call_to_action": "SHOP_NOW",
          "cta_color_display_mode": "AUTO_COLOR_DETECTION",
          "render_type": "STATIC",
          "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
          "top_snap_crop_position": "MIDDLE",
          "web_view_properties":
          {
            "url": "https://www.example.com/intro?cid=snap-pro",
            "block_preload": true
          },
          "ad_product": "SNAP_AD",
          "profile_properties":
          {
            "profile_id": "62cf5c50-8343-48d3-a0a7-3ed45b75fa10"
          },
          "creator_partnership_type": "AD_PARTNERSHIP"
        }]
    }'
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5c3008ed00ff04a89c4d5c66150001737e616473617069736300016275696c642d31326365666331382d312d3232362d3000000003",
  "creatives": [
    {
      "name": "Creative Creative",
      "ad_account_id": "12325ba6-7559-4000-9663-bace8adff5f2",
      "type": "WEB_VIEW",
      "shareable": true,
      "forced_view_eligibility": "SIX_SECONDS",
      "headline": "No holding back",
      "call_to_action": "SHOP_NOW",
      "cta_color_display_mode": "AUTO_COLOR_DETECTION",
      "render_type": "STATIC",
      "top_snap_media_id": "a7bee653-1865-41cf-8cee-8ab85a205837",
      "top_snap_crop_position": "MIDDLE",
      "web_view_properties": {
        "url": "https://www.example.com/intro?cid=snap-pro",
        "block_preload": true
      },
      "ad_product": "SNAP_AD",
      "profile_properties": {
        "profile_id": "62cf5c50-8343-48d3-a0a7-3ed45b75fa10"
      },
      "creator_partnership_type": "AD_PARTNERSHIP"
    }
  ]
}
```

## Managing Offer Disclaimers

You can associate, update, or remove an [Offer Disclaimer](/marketing-api/Ads-API/offer-disclaimers.md) from a Creative by manipulating the `offer_disclaimer_id` attribute on the Creative object.

### Associating a Disclaimer on Creative Creation

To associate a disclaimer when you first create a Creative, include the `offer_disclaimer_id` in your `POST` request payload.

#### Example Request

> The following example creates a new Creative and immediately associates it with an existing Offer Disclaimer.

```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  'https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives' \
  -d '{
        "creatives": [{
            "name": "Creative With Initial Disclaimer",
            "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
            "type": "SNAP_AD",
            "top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b",
            "offer_disclaimer_id": "3d7f2c99-1a2b-3c4d-5e6f-7890abcdef12"
            }]
       }'
```

> The above command returns the new Creative object, including the associated ID:

```text
{
  "request_status": "SUCCESS",
  "request_id": "c4d5e6f7-a8b9-c012-d345-e6f7a8b9c012",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "7d4ce4d3-db51-4b9c-8841-0992fc589484",
        "name": "Creative With Initial Disclaimer",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "SNAP_AD",
        "offer_disclaimer_id": "3d7f2c99-1a2b-3c4d-5e6f-7890abcdef12"
      }
    }
  ]
}
```

### Updating a Creative's Offer Disclaimer

You can add, change, or remove a disclaimer association from an existing Creative by making a `PUT` request with the full, updated Creative object.

`PUT /v1/adaccounts/{ad_account_id}/creatives/{creative_id}`

#### Example: Adding a Disclaimer to an Existing Creative

> Include the `offer_disclaimer_id` in the payload for a Creative that doesn't have one.

```shell
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  'https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives' \
  -d '{
        "creatives": [{
            "id": "7d4ce4d3-db51-4b9c-8841-0992fc589484",
            "name": "Creative With Added Disclaimer",
            "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
            "type": "SNAP_AD",
            "top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b",
            "offer_disclaimer_id": "3d7f2c99-1a2b-3c4d-5e6f-7890abcdef12"
            }]
      }'
```

#### Example: Changing a Disclaimer on an Existing Creative

> Update the `offer_disclaimer_id` to a new, valid disclaimer ID.

```shell
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  'https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives' \
  -d '{
        "creatives": [{
            "id": "7d4ce4d3-db51-4b9c-8841-0992fc589484",
            "name": "Creative With Changed Disclaimer",
            "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
            "type": "SNAP_AD",
            "top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b",
            "offer_disclaimer_id": "4e8g3d11-2b3c-4d5e-6f7a-8901bcdef123"
            }]
       }'
```

#### Example: Removing a Disclaimer from an Existing Creative

> To remove the association, send the full Creative payload with the `offer_disclaimer_id` set to `null`.

```shell
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  'https://adsapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/creatives' \
  -d '{
        "creatives": [{
            "id": "7d4ce4d3-db51-4b9c-8841-0992fc589484",
            "name": "Creative With Removed Disclaimer",
            "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
            "type": "SNAP_AD",
            "top_snap_media_id": "7a317143-b919-4cb0-a2c4-37e80cae0c1b",
            "offer_disclaimer_id": null
        }]
      }'
```

> The response for any successful `PUT` update will return the updated Creative object:

```text
{
  "request_status": "SUCCESS",
  "request_id": "d5e6f7a8-b9c0-d123-e456-f7a8b9c0d123",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "7d4ce4d3-db51-4b9c-8841-0992fc589484",
        "name": "Creative With Removed Disclaimer",
        "ad_account_id": "82225ba6-7559-4000-9663-bace8adff5f2",
        "type": "SNAP_AD",
        "offer_disclaimer_id": null
      }
    }
  ]
}
```
