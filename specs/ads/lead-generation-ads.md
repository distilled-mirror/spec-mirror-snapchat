# Lead Generation Ads Guide

Lead generation ads allow you to present the user with a form when they interact with the ad.

## Lead Generation Forms

A `lead_generation_form` entity contains the properties of each form, and a [`creative` entity](https://developers.snap.com/marketing-api/Ads-API/creatives) for a lead ad has a reference to this form through the field `lead_generation_form_id`.

> JSON Example of the Lead Generation Form entity

```json
{
    "name": "Form name",
    "description": "This is the description of my lead gen form",
    "title": "My Lead Gen Form",
    "form_fields": [
        {
            "type": "FIRST_NAME",
        },
        {
            "type": "LAST_NAME",
        },
        {
            "type": "EMAIL",
        },
        {
            "type": "CUSTOM",
            "custom_form_field_properties": {
                "type": "TEXT",
                "description": "What is your favorite color?"
            }
        },
        {
            "type": "CUSTOM",
            "custom_form_field_properties": {
                "type": "MULTIPLE_CHOICE_SINGLE_SELECTION",
                "description": "Do you rent or own??"
                "multiple_choice_options": [
                    {
                        "choice_description": "Own"
                    },
                    {
                        "choice_description": "Rent"
                    }
                ]
            }
        }
    ],
    "privacy_policy_url": "https://www.example.com/",
    "legal_disclosures": {
        "title": "My terms",
        "description": "These are my terms",
        "consent_form_fields": [
            {
                "consent_description": "I agree to the terms",
                "required": true
            }
        ]
    },
    "banner_media_id": "a0bc123d-d4ab-4ecc-b4eb-1a23bc4567d2",
    "default_end_page": {
        "headline": "Thanks for signing up!",
        "description": "We will be in touch soon.",
        "end_page_properties": [
            {
                "call_to_action": "VIEW_WEBSITE",
                "url": "https://www.example.com/"
            }
        ]
    }
}
```

| Attribute                       | Description                                                                                                                                       | Required                                                                                                                                                   | Possible Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| name                            | Lead generation form name.                                                                                                                        | Yes                                                                                                                                                        | A text string.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| description                     | A description of the lead generation form. This appears on the form before its question fields.                                                   | Yes                                                                                                                                                        | A text string. Max length is 180 characters.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| title                           | The title of the lead generation form. This appears on the form before its question fields.                                                       | Yes                                                                                                                                                        | A text string. Max length is 25 characters.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| form\_fields                    | A list of the questions in the form.                                                                                                              | Yes (See [Form Requirements](#form-requirements) below.)                                                                                                   | A list of JSON objects that represent the questions in the form. Each element of the list must be a JSON object that contains a `type` attributed. For example:<br /><br />`{"type": "COMPANY_NAME"}`<br /><br />**Possible values for `type`**:<br />`FULL_NAME`, `FIRST_NAME`, `LAST_NAME`, `EMAIL`, `PHONE_NUMBER`, `ADDRESS`, `POSTAL_CODE`, `BIRTHDAY_DATE`, `JOB_TITLE`, `COMPANY_NAME`, `CUSTOM`.<br /><br />If `type` is `CUSTOM`, the object must also include the [`custom_form_field_properties`](#custom-form-field-properties) property.<br /><br />Each element can also contain the optional properties described in [Form Field Properties](#form-field-properties). |
| privacy\_policy\_url            | URL that points to your brand's Privacy Policy. A link to this page will appear on the confirmation screen before the user submits their entries. | No                                                                                                                                                         | A URL string. For example: `"https://www.example.com"`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| legal\_disclosures              | An object that describes that legal disclosures in the form.                                                                                      | No                                                                                                                                                         | A [Legal Disclosure Properties](#legal-disclosure-properties) object that contains information about the legal disclosures in the form.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| banner\_media\_id               | Media ID of the form's banner image.                                                                                                              | No                                                                                                                                                         | A text string that contains a media ID.<br /><br />**Minimum Image Size:** 750x230<br />**Maximum Image Size:** 1875x575<br />**Aspect Ratio:** 75:23<br />**Max File Size:** 5 MB                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| end\_page\_properties           | End page properties which show after form submission.                                                                                             | No                                                                                                                                                         | An [End Page Properties](#end-page-properties) object that contains information about the end page properties of the form.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| default\_end\_page              | The end page that shows after form submission when the form does not use [Preferred Choice Options](#preferred-choice-options).                   | Yes if the form does not use Preferred Choice Options and `logic_type` is not `CONDITIONAL`. Must not be set otherwise.                                    | An [End Page](#end-page) object.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| preferred\_lead\_end\_page      | The end page that shows after the user selects a `PREFERRED` option.                                                                              | Yes if any option is marked `PREFERRED`, or if a [conditional question](#conditional-questions) routes to `PREFERRED_END_PAGE`. Must not be set otherwise. | An [End Page](#end-page) object.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| non\_preferred\_lead\_end\_page | The end page that shows after the user selects a `NOT_PREFERRED` option.                                                                          | Yes if any option is marked `NOT_PREFERRED`, or if a conditional question routes to `NON_PREFERRED_END_PAGE`. Must not be set otherwise.                   | An [End Page](#end-page) object.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| disqualified\_lead\_end\_page   | The end page that shows after the user selects a `DISQUALIFIED` option. No lead is created for these users.                                       | Yes if any option is marked `DISQUALIFIED`, or if a conditional question routes to `DISQUALIFIED_END_PAGE`. Must not be set otherwise.                     | An [End Page](#end-page) object.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| strategy\_type                  | The type of form to show to the user.                                                                                                             | No                                                                                                                                                         | `MORE_VOLUME` (default): a short form that is quick to complete.<br /><br />`HIGHER_INTENT`: adds a review step where the user checks their answers before they submit. All form fields must be required (`is_required` cannot be `false`).                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| logic\_type                     | How the form decides which question to show next.                                                                                                 | No                                                                                                                                                         | `LINEAR`: questions show in the order of `form_fields`.<br /><br />`QUALIFYING`: the form uses [Preferred Choice Options](#preferred-choice-options). Conditional routing is not allowed.<br /><br />`CONDITIONAL`: the next question depends on the user's answers. See [Conditional Questions](#conditional-questions). Preferred Choice Options are not allowed.                                                                                                                                                                                                                                                                                                                  |
| status                          | The status of the form. Archived forms are hidden in Ads Manager, but they are not deleted.                                                       | No                                                                                                                                                         | `ACTIVE` (default), `ARCHIVED`. See [Archive a Lead Generation Form](#archive-a-lead-generation-form).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

### Form Field Properties

Each element of `form_fields` can contain the following properties.

| Attribute                       | Description                                                                                 | Required                                                                                                                                 | Possible Values                                                                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| type                            | Type of the form field.                                                                     | Yes                                                                                                                                      | See `form_fields` in the [table above](#lead-generation-forms).                                                                             |
| is\_required                    | Whether the user must answer this question before they can submit the form.                 | No                                                                                                                                       | `true` (default) or `false`.<br /><br />See [Form Requirements](#form-requirements) for the fields that must stay required.                 |
| custom\_form\_field\_properties | Properties of a custom question.                                                            | Yes if `type` is `CUSTOM`                                                                                                                | A [Custom Form Field Properties](#custom-form-field-properties) object.                                                                     |
| field\_id                       | An ID that you choose for the form field. Other questions use it to route to this question. | Yes if `logic_type` is `CONDITIONAL`.                                                                                                    | A text string. Must be unique within the form.                                                                                              |
| default\_next\_node\_type       | What shows after the user answers this question.                                            | Yes for `CUSTOM` questions that are not `MULTIPLE_CHOICE_SINGLE_SELECTION`, if `logic_type` is `CONDITIONAL`. Must not be set otherwise. | `FORM_FIELD`, `PREFERRED_END_PAGE`, `NON_PREFERRED_END_PAGE`, `DISQUALIFIED_END_PAGE`. See [Conditional Questions](#conditional-questions). |
| default\_next\_field\_id        | The `field_id` of the question that shows next.                                             | Yes if `default_next_node_type` is `FORM_FIELD`. Must not be set otherwise.                                                              | The `field_id` of another `CUSTOM` question in the form.                                                                                    |

### Custom Form Field Properties

| Attribute                 | Description                                                    | Required                                                                               | Possible Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type                      | Type of the form field.                                        | Yes                                                                                    | `TEXT`, `DATE`, `MULTIPLE_CHOICE_SINGLE_SELECTION`, `MULTIPLE_CHOICE_MULTI_SELECTION`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| description               | Description of the question being asked                        | Yes                                                                                    | A text string.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| multiple\_choice\_options | List of multiple choice options available for users to answer. | Yes if type is `MULTIPLE_CHOICE_SINGLE_SELECTION` or `MULTIPLE_CHOICE_MULTI_SELECTION` | A list of JSON objects that represent multiple choices available for a user to answer the question. Each element of the list is an object that contains the required string `choice_description` (examples can be [seen below](#multiple-choice-option-example)).<br /><br />Elements in the list can also be marked as preferred by adding the optional `option_preferred_status` field. Learn more about Preferred options [in the section below](#preferred-choice-options).<br /><br />On forms with `logic_type` `CONDITIONAL`, options of `MULTIPLE_CHOICE_SINGLE_SELECTION` questions also contain `next_node_type` and `next_field_id`. Learn more [in Conditional Questions](#conditional-questions). |

### Multiple Choice Option Example

By default, multiple choice options can be represented with just a `choice_description` as shown below:

```json
{
  "multiple_choice_options": [
    {
      "choice_description": "Red"
    },
    {
      "choice_description": "Green"
    },
    {
      "choice_description": "Blue"
    }
  ]
}
```

### Preferred Choice Options

NOTE: Only one question per form can use preferred options.

Multiple choice questions (of type `MULTIPLE_CHOICE_SINGLE_SELECTION`) can mark one or more options as being preferred. To do so, all options in that question need to be marked as either `PREFERRED`, `NOT_PREFERRED` or `DISQUALIFIED` using the `option_preferred_status` field. Questions using the field need to have a minimum of one `PREFERRED` option, and a minimum of one `NOT_PREFERRED` or `DISQUALIFIED` option. A question that uses preferred options must be required (`is_required` cannot be `false`).

```json
{
  "multiple_choice_options": [
    {
      "choice_description": "Red",
      "option_preferred_status": "NOT_PREFERRED"
    },
    {
      "choice_description": "Blue",
      "option_preferred_status": "NOT_PREFERRED"
    },
    {
      "choice_description": "Green",
      "option_preferred_status": "PREFERRED"
    }
  ]
}
```

#### Disqualifying Options

Mark an option as `DISQUALIFIED` when users who select it are not a fit for your business. When a user selects a `DISQUALIFIED` option, the form shows the `disqualified_lead_end_page` right away. No lead is created for that user, so no webhook is sent.

Each status that a question uses needs its matching end page on the form, and each status that the question does not use must not have one:

| Option status   | Required end page             |
| --------------- | ----------------------------- |
| `PREFERRED`     | `preferred_lead_end_page`     |
| `NOT_PREFERRED` | `non_preferred_lead_end_page` |
| `DISQUALIFIED`  | `disqualified_lead_end_page`  |

When a form uses preferred options, do not set `default_end_page`.

```json
{
  "form_fields": [
    {
      "type": "CUSTOM",
      "custom_form_field_properties": {
        "type": "MULTIPLE_CHOICE_SINGLE_SELECTION",
        "description": "Do you rent or own?",
        "multiple_choice_options": [
          {
            "choice_description": "Own",
            "option_preferred_status": "PREFERRED"
          },
          {
            "choice_description": "Rent",
            "option_preferred_status": "DISQUALIFIED"
          }
        ]
      }
    }
  ],
  "preferred_lead_end_page": {
    "headline": "Thanks!",
    "description": "A specialist will contact you soon.",
    "end_page_properties": [
      {
        "call_to_action": "LEARN_MORE",
        "url": "https://www.example.com/"
      }
    ]
  },
  "disqualified_lead_end_page": {
    "headline": "Thanks for your interest",
    "description": "This offer is only available to homeowners."
  }
}
```

### Legal Disclosure Properties

| Attribute             | Description                                              | Required | Possible Values                                                                                                                                                                                                                                                                                                                                                     |
| --------------------- | -------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| title                 | Title of the legal disclosure.                           | Yes      | A text string. For example: "Terms of Service". Max length is 35 characters.                                                                                                                                                                                                                                                                                        |
| description           | A description of the terms that the user must agree to.  | Yes      | A text string. Max length is 80 characters.                                                                                                                                                                                                                                                                                                                         |
| consent\_form\_fields | Description of the consent needed and if it is required. | No       | A list of JSON objects that represent consents that must be given by the user when submitting the form. Each element of the list is a simple object that contains a text string `consent_description` and a boolean property `required`:<br /><br />`{"consent_description": "I agree to the terms", "required": true }`<br /><br />Can contain up to two elements. |

### End Page Properties

| Attribute        | Description                                                    | Required | Possible Values                                                                                                                                              |
| ---------------- | -------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| call\_to\_action | The call-to-action button copy to show to the user.            | Yes      | VIEW\_WEBSITE, BOOK\_NOW, LEARN\_MORE, DONATE, SPECIAL\_OFFER, SCHEDULE\_NOW, BUY\_TICKETS, TEST\_DRIVE, APPLY\_NOW, GET\_COUPON, CLAIM\_SAMPLE, FREE\_TRIAL |
| url              | URL of site to show when the call-to-action button is clicked. | Yes      | Any valid URL.                                                                                                                                               |

### End Page

`default_end_page`, `preferred_lead_end_page`, `non_preferred_lead_end_page` and `disqualified_lead_end_page` each use this object.

| Attribute             | Description                                 | Required | Possible Values                                                                                |
| --------------------- | ------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------- |
| headline              | The headline of the end page.               | No       | A text string.                                                                                 |
| description           | The text that shows below the headline.     | No       | A text string.                                                                                 |
| end\_page\_properties | The call-to-action buttons on the end page. | No       | A list of [End Page Properties](#end-page-properties) objects. Can contain up to two elements. |

### Conditional Questions

Conditional questions show the user a different next question or end page based on their answers. To use them, set `logic_type` to `CONDITIONAL`.

* Every element of `form_fields` must have a `field_id`, and every field must be required.
* The first `CUSTOM` question in `form_fields` is the first question that the user sees.
* Each option of a `MULTIPLE_CHOICE_SINGLE_SELECTION` question sets where the user goes next, with `next_node_type` and `next_field_id`.
* Other `CUSTOM` questions (`TEXT`, `DATE` and `MULTIPLE_CHOICE_MULTI_SELECTION`) set where the user goes next for all answers, with `default_next_node_type` and `default_next_field_id`. Options of `MULTIPLE_CHOICE_MULTI_SELECTION` questions must not contain `next_node_type` or `next_field_id`.
* Every `CUSTOM` question must be reachable from the first `CUSTOM` question, and the routes must not contain a loop.
* Options must not use `option_preferred_status`.
* Each end page that a route points to must be set on the form. `default_end_page` is not used.

| Attribute        | Description                                     | Required                                                            | Possible Values                                                                                                                                                                                                                                                                  |
| ---------------- | ----------------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| next\_node\_type | What shows after the user selects this option.  | Yes for options of `MULTIPLE_CHOICE_SINGLE_SELECTION` questions     | `FORM_FIELD`: the question in `next_field_id`.<br /><br />`PREFERRED_END_PAGE`: the `preferred_lead_end_page`.<br /><br />`NON_PREFERRED_END_PAGE`: the `non_preferred_lead_end_page`.<br /><br />`DISQUALIFIED_END_PAGE`: the `disqualified_lead_end_page`. No lead is created. |
| next\_field\_id  | The `field_id` of the question that shows next. | Yes if `next_node_type` is `FORM_FIELD`. Must not be set otherwise. | The `field_id` of another `CUSTOM` question in the form.                                                                                                                                                                                                                         |

See [Example - Create a form with conditional questions](#example---create-a-form-with-conditional-questions).

## Form Requirements

* Either the `FULL_NAME` field, or both the `FIRST_NAME` and `LAST_NAME` fields, must be included. `FULL_NAME` cannot be included together with `FIRST_NAME` or `LAST_NAME`.
* At least one of the `EMAIL` field or the `PHONE_NUMBER` field must be included.
* The `ADDRESS` and `POSTAL_CODE` fields cannot both be included in the same form.
* A form can contain up to 8 `CUSTOM` fields.
* The name fields (`FULL_NAME`, or `FIRST_NAME` and `LAST_NAME`) must be required. At least one of `EMAIL` or `PHONE_NUMBER` must be required.
* All fields must be required if `strategy_type` is `HIGHER_INTENT` or `logic_type` is `CONDITIONAL`.
* A form must include a `default_end_page` unless it uses [Preferred Choice Options](#preferred-choice-options) or [Conditional Questions](#conditional-questions).

## How to create a Lead Generation Ad

Creating a Lead Generation Ad consists of the following steps:

1. Create a header banner image for your form. (Only required if the form contains a banner header)
2. Create a Lead Generation Form entity.
3. Create a Creative entity using the `lead_generation_form_id` from step 2.
4. Use the creative created in step 3 to create a Lead Generation ad.

## Creating a header banner image for your form

Use the Create Media endpoint to create a media object for your banner's header image. Refer to the [Media entity documentation](https://developers.snap.com/marketing-api/Ads-API/media) for more details.

Banner images must have a minimum size of *750x230*, a maximum size of *1875x575*, and a *75:23* aspect ratio. The max file size for a banner image is *5 MB*.

## Creating a Lead Generation Form

```shell
curl -X POST \
  -d '{"lead_generation_forms":[{"privacy_policy_url":"https://www.example.com","name":"My Lead Gen Form","description":"Please answer these questions!","title": "Sample Form","form_fields":[{"type":"FIRST_NAME"},{"type":"LAST_NAME"},{"type":"PHONE_NUMBER"},{"type":"ADDRESS"},{"type":"BIRTHDAY_DATE"},{"type":"JOB_TITLE"},{"type":"COMPANY_NAME"},{"type":"CUSTOM","custom_form_field_properties":{"type":"TEXT","description":"What is your favorite word?"}},{"type":"CUSTOM","custom_form_field_properties":{"type":"MULTIPLE_CHOICE_MULTI_SELECTION","description":"What is your favorite color?","multiple_choice_options":[{"choice_description":"Red"},{"choice_description":"Blue"},{"choice_description":"Green"}]}}],"legal_disclosures":{"title":"legal title","description":"legal description","consent_form_fields":[{"consent_description":"Do you consent to the terms?","required":true}]},"banner_media_id":"d5cf309c-d4ab-4ecc-b4eb-3u63ba3314c2","default_end_page":{"headline":"Thanks for signing up!","description":"We will be in touch soon.","end_page_properties":[{"call_to_action":"VIEW_WEBSITE","url":"https://www.example.com"}]}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/lead_generation_forms
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "3f45ba66-a70a-4528-80fc-7ade7baf6473",
  "lead_generation_forms": [
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "9e91fbc4-7cc3-4cd0-ad11-c40c94859091",
        "updated_at": "2024-10-22T17:16:52.167Z",
        "created_at": "2024-10-22T17:16:52.167Z",
        "name": "My Lead Gen Form",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "privacy_policy_url": "https://www.example.com",
        "description": "Please answer these questions!",
        "title": "Sample Form",
        "form_fields": [
          {
            "type": "FIRST_NAME",
            "is_required": true
          },
          {
            "type": "LAST_NAME",
            "is_required": true
          },
          {
            "type": "PHONE_NUMBER",
            "is_required": true
          },
          {
            "type": "ADDRESS",
            "is_required": true
          },
          {
            "type": "BIRTHDAY_DATE",
            "is_required": true
          },
          {
            "type": "JOB_TITLE",
            "is_required": true
          },
          {
            "type": "COMPANY_NAME",
            "is_required": true
          },
          {
            "type": "CUSTOM",
            "is_required": true,
            "custom_form_field_properties": {
              "type": "TEXT",
              "description": "What is your favorite word?"
            }
          },
          {
            "type": "CUSTOM",
            "is_required": true,
            "custom_form_field_properties": {
              "type": "MULTIPLE_CHOICE_MULTI_SELECTION",
              "description": "What is your favorite color?",
              "multiple_choice_options": [
                {
                  "choice_description": "Red"
                },
                {
                  "choice_description": "Blue"
                },
                {
                  "choice_description": "Green"
                }
              ]
            }
          }
        ],
        "legal_disclosures": {
          "title": "legal title",
          "description": "legal description",
          "consent_form_fields": [
            {
              "consent_description": "Do you consent to the terms?",
              "required": true
            }
          ]
        },
        "banner_media_id": "d5cf309c-d4ab-4ecc-b4eb-3u63ba3314c2",
        "default_end_page": {
          "headline": "Thanks for signing up!",
          "description": "We will be in touch soon.",
          "end_page_properties": [
            {
              "call_to_action": "VIEW_WEBSITE",
              "url": "https://www.example.com"
            }
          ]
        },
        "strategy_type": "MORE_VOLUME",
        "status": "ACTIVE"
      }
    }
  ]
}
```

## Creating a Lead Generation Creative using a lead generation form

```shell
curl -X POST \
  -d '{"creatives":[{"ad_account_id":"8adc3db7-8148-4fbf-999c-8d2266369d74","name":"My Lead Gen Creative","type":"LEAD_GENERATION","headline":"This is my headline","brand_name":"Great brand","shareable":true,"call_to_action":"SIGN_UP","top_snap_media_id":"3m08b7ea-2dc6-4854-a44f-b3am70665b32","profile_properties":{"profile_id":"2e44b569-0632-4cf1-a4ac-116544681eb2"},"lead_generation_form_id":"9e91fbc4-7cc3-4cd0-ad11-c40c94859091"}]}'
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/creatives
```

## Creating a Lead Generation Ad using a creative

```shell
curl -X POST \
  -d '{"ads":[{"ad_squad_id":"123456bd-8300-45f9-b335-9a3592b5f95c","creative_id":"35fce3af-e1c7-46d4-a075-79180a3073ef","name":"My Lead Generation Ad","type":"LEAD_GENERATION","status":"ACTIVE"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adsquads/123456bd-8300-45f9-b335-9a3592b5f95c/ads
```

```json
{
  "request_status": "SUCCESS",
  "request_id": "61f48d3000ff091ecf5f32b8c10001737e616473617069736300016275696c642d61353730363532632d312d3531322d3000010125",
  "ads": [
    {
      "sub_request_status": "SUCCESS",
      "ad": {
        "id": "52328535-5947-4213-a8c0-da47d144f5ec",
        "effective_status": "ACTIVE",
        "name": "My Lead Generation Ad",
        "ad_squad_id": "123456bd-8300-45f9-b335-9a3592b5f95c",
        "creative_id": "35fce3af-e1c7-46d4-a075-79180a3073ef",
        "status": "ACTIVE",
        "type": "LEAD_GENERATION",
        "render_type": "STATIC",
        "review_status": "PENDING",
        "review_status_reasons": [],
        "review_rejection_ids": [],
        "approval_type": "NONE",
        "conditional_approval_reason_ids": [],
        "conditional_approval_reason_texts": [],
        "delivery_status": [
          "INVALID_PENDING_REVIEW_STATUS",
          "INVALID_EFFECTIVE_INVALID"
        ]
      }
    }
  ]
}
```

For Lead Generation Ads, `type` property must be set to `LEAD_GENERATION`.

## Example - Create a form with a header banner, and three multiple choice questions.

```shell
curl -X POST \
  -d '{"lead_generation_forms":[{"name":"Form with lots of information","privacy_policy_url":"https://www.example.com","description":"Please answer these questions!","title": "Sample Form","form_fields":[{"type":"FIRST_NAME"},{"type":"LAST_NAME"},{"type":"EMAIL"},{"type":"CUSTOM","custom_form_field_properties":{"type":"MULTIPLE_CHOICE_SINGLE_SELECTION","description":"What is your age range?","multiple_choice_options":[{"choice_description":"0-14"},{"choice_description":"15-25"},{"choice_description":"25-50"},{"choice_description":"Over 50"}]}},{"type":"CUSTOM","custom_form_field_properties":{"type":"MULTIPLE_CHOICE_MULTI_SELECTION","description":"Which of these foods do you like?","multiple_choice_options":[{"choice_description":"Hamburgers"},{"choice_description":"Pizza"},{"choice_description":"Salad"},{"choice_description":"Steak"}]}},{"type":"CUSTOM","custom_form_field_properties":{"type":"TEXT","description":"What is your favorite movie?"}}],"banner_media_id":"d5cf309c-d4ab-4ecc-b4eb-3u63ba3314c2","default_end_page":{"headline":"Thanks for signing up!","description":"We will be in touch soon.","end_page_properties":[{"call_to_action":"VIEW_WEBSITE","url":"https://www.example.com"}]}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/lead_generation_forms
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "3922cb1e-4435-46cf-9387-3e3a4b469cd9",
  "lead_generation_forms": [
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "35fce3af-e1c7-46d4-a075-79180a3073ef",
        "updated_at": "2024-10-22T17:49:27.727Z",
        "created_at": "2024-10-22T17:49:27.727Z",
        "name": "Form with lots of information",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "description": "Please answer these questions!",
        "title": "Sample Form",
        "form_fields": [
          {
            "type": "FIRST_NAME",
            "is_required": true
          },
          {
            "type": "LAST_NAME",
            "is_required": true
          },
          {
            "type": "EMAIL",
            "is_required": true
          },
          {
            "type": "CUSTOM",
            "is_required": true,
            "custom_form_field_properties": {
              "type": "MULTIPLE_CHOICE_SINGLE_SELECTION",
              "description": "What is your age range?",
              "multiple_choice_options": [
                {
                  "choice_description": "0-14"
                },
                {
                  "choice_description": "15-25"
                },
                {
                  "choice_description": "25-50"
                },
                {
                  "choice_description": "Over 50"
                }
              ]
            }
          },
          {
            "type": "CUSTOM",
            "is_required": true,
            "custom_form_field_properties": {
              "type": "MULTIPLE_CHOICE_MULTI_SELECTION",
              "description": "Which of these foods do you like?",
              "multiple_choice_options": [
                {
                  "choice_description": "Hamburgers"
                },
                {
                  "choice_description": "Pizza"
                },
                {
                  "choice_description": "Salad"
                },
                {
                  "choice_description": "Steak"
                }
              ]
            }
          },
          {
            "type": "CUSTOM",
            "is_required": true,
            "custom_form_field_properties": {
              "type": "TEXT",
              "description": "What is your favorite movie?"
            }
          }
        ],
        "banner_media_id": "d5cf309c-d4ab-4ecc-b4eb-3u63ba3314c2",
        "default_end_page": {
          "headline": "Thanks for signing up!",
          "description": "We will be in touch soon.",
          "end_page_properties": [
            {
              "call_to_action": "VIEW_WEBSITE",
              "url": "https://www.example.com"
            }
          ]
        },
        "strategy_type": "MORE_VOLUME",
        "status": "ACTIVE"
      }
    }
  ]
}
```

## Example - Create a form with no header banner and two consent fields.

```shell
curl -X POST \
  -d '{"lead_generation_forms":[{"name":"Form with consent","privacy_policy_url":"https://www.example.com","description":"Please answer these questions!","title": "Sample Form","form_fields":[{"type":"FIRST_NAME"},{"type":"LAST_NAME"},{"type":"PHONE_NUMBER"}],"legal_disclosures":{"title":"Legal Terms","description":"These are our terms","consent_form_fields":[{"consent_description":"I read your terms","required":true},{"consent_description":"I agree to your terms","required":true}]},"default_end_page":{"headline":"Thanks for signing up!","description":"We will be in touch soon."}} ]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/lead_generation_forms
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "61f9cbe000ff06c274effe15af0001737e616473617069736300016275696c642d37353461666336622d312d3531332d3000010135",
  "creatives": [
    {
      "sub_request_status": "SUCCESS",
      "creative": {
        "id": "35fce3af-e1c7-46d4-a075-79180a3073ef",
        "updated_at": "2024-10-22T17:55:40.928Z",
        "created_at": "2024-10-22T17:55:40.928Z",
        "name": "Form with consent",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "type": "LEAD_GENERATION",
        "description": "Please answer these questions!",
        "title": "Sample Form",
        "form_fields": [
          {
            "type": "FIRST_NAME",
            "is_required": true
          },
          {
            "type": "LAST_NAME",
            "is_required": true
          },
          {
            "type": "PHONE_NUMBER",
            "is_required": true
          }
        ],
        "legal_disclosures": {
          "title": "Legal Terms",
          "description": "These are our terms",
          "consent_form_fields": [
            {
              "consent_description": "I read your terms",
              "required": true
            },
            {
              "consent_description": "I agree to your terms",
              "required": true
            }
          ]
        },
        "default_end_page": {
          "headline": "Thanks for signing up!",
          "description": "We will be in touch soon."
        },
        "strategy_type": "MORE_VOLUME",
        "status": "ACTIVE"
      }
    }
  ]
}
```

## Example - Create a form with conditional questions.

In this example, users who own a home are asked a follow-up question, and users who rent see the disqualified end page. The form also uses the `FULL_NAME` field instead of `FIRST_NAME` and `LAST_NAME`.

```shell
curl -X POST \
  -d '{"lead_generation_forms":[{"name":"Form with conditional questions","privacy_policy_url":"https://www.example.com","description":"Please answer these questions!","title":"Sample Form","logic_type":"CONDITIONAL","form_fields":[{"type":"FULL_NAME","field_id":"name"},{"type":"EMAIL","field_id":"email"},{"type":"CUSTOM","field_id":"rent_or_own","custom_form_field_properties":{"type":"MULTIPLE_CHOICE_SINGLE_SELECTION","description":"Do you rent or own?","multiple_choice_options":[{"choice_description":"Own","next_node_type":"FORM_FIELD","next_field_id":"home_type"},{"choice_description":"Rent","next_node_type":"DISQUALIFIED_END_PAGE"}]}},{"type":"CUSTOM","field_id":"home_type","custom_form_field_properties":{"type":"TEXT","description":"What type of home do you own?"},"default_next_node_type":"PREFERRED_END_PAGE"}],"preferred_lead_end_page":{"headline":"Thanks!","description":"A specialist will contact you soon.","end_page_properties":[{"call_to_action":"LEARN_MORE","url":"https://www.example.com"}]},"disqualified_lead_end_page":{"headline":"Thanks for your interest","description":"This offer is only available to homeowners."}}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
https://adsapi.snapchat.com/v1/adaccounts/8adc3db7-8148-4fbf-999c-8d2266369d74/lead_generation_forms
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "5b2d7c1e-8f3a-4c6d-9e1b-2a4f6c8d0e13",
  "lead_generation_forms": [
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "7c1d2e3f-4a5b-4c6d-8e9f-0a1b2c3d4e5f",
        "updated_at": "2026-12-17T17:16:52.167Z",
        "created_at": "2026-12-17T17:16:52.167Z",
        "name": "Form with conditional questions",
        "ad_account_id": "8adc3db7-8148-4fbf-999c-8d2266369d74",
        "privacy_policy_url": "https://www.example.com",
        "description": "Please answer these questions!",
        "title": "Sample Form",
        "form_fields": [
          {
            "type": "FULL_NAME",
            "field_id": "name"
          },
          {
            "type": "EMAIL",
            "field_id": "email"
          },
          {
            "type": "CUSTOM",
            "field_id": "rent_or_own",
            "custom_form_field_properties": {
              "type": "MULTIPLE_CHOICE_SINGLE_SELECTION",
              "description": "Do you rent or own?",
              "multiple_choice_options": [
                {
                  "choice_description": "Own",
                  "next_node_type": "FORM_FIELD",
                  "next_field_id": "home_type"
                },
                {
                  "choice_description": "Rent",
                  "next_node_type": "DISQUALIFIED_END_PAGE"
                }
              ]
            }
          },
          {
            "type": "CUSTOM",
            "field_id": "home_type",
            "custom_form_field_properties": {
              "type": "TEXT",
              "description": "What type of home do you own?"
            },
            "default_next_node_type": "PREFERRED_END_PAGE"
          }
        ],
        "preferred_lead_end_page": {
          "headline": "Thanks!",
          "description": "A specialist will contact you soon.",
          "end_page_properties": [
            {
              "call_to_action": "LEARN_MORE",
              "url": "https://www.example.com"
            }
          ]
        },
        "disqualified_lead_end_page": {
          "headline": "Thanks for your interest",
          "description": "This offer is only available to homeowners."
        },
        "strategy_type": "MORE_VOLUME",
        "logic_type": "CONDITIONAL",
        "status": "ACTIVE"
      }
    }
  ]
}
```

## Get Lead Generation Form using Lead Generation Id

This endpoint retrieves lead generation form using the lead\_generation\_form\_id.

### HTTP Request

`GET https://adsapi.snapchat.com/v1/lead_generation_forms/{lead_generation_form_id}`

### URL Parameters

| Parameter                  | Description                        |
| -------------------------- | ---------------------------------- |
| lead\_generation\_form\_id | The ID of the Lead generation Form |

### Example - Get Lead Generation Form using Lead Generation Id

```shell
curl "https://adsapi.snapchat.com/v1/lead_generation_forms/{lead_generation_form_id}" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "test-req-id-1234-abcd-5678-efgh",
  "lead_generation_forms": [
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "test-form-id-abcd-1234-efgh-5678",
        "updated_at": "2024-07-22T10:00:00.000Z",
        "created_at": "2023-01-15T09:30:00.000Z",
        "name": "Generic Mock Form 2023-01-15",
        "ad_account_id": "test-ad-id-aaaa-bbbb-cccc-dddd",
        "privacy_policy_url": "https://www.example.com/privacy",
        "description": "This is a placeholder description for a test form.",
        "title": "Test Form",
        "form_fields": [
          {
            "type": "FIRST_NAME"
          },
          {
            "type": "LAST_NAME"
          },
          {
            "type": "EMAIL"
          }
        ],
        "legal_disclosures": {
          "title": "Standard Terms and Conditions",
          "description": "By submitting this form, I confirm I am 18+ and agree to the <a href=\"https://www.example.com/terms\">Terms of Use</a> and <a href=\"https://www.example.com/rules\">Official Contest Rules</a> and to receive marketing communications. I have read and acknowledged the <a href=\"https://www.example.com/privacy\">Privacy Policy</a>."
        },
        "strategy_type": "MORE_VOLUME",
        "status": "ACTIVE"
      }
    }
  ]
}
```

## Get Lead Generation Forms under an Ad Account

This endpoint retrieves lead generation forms under an Ad Account.

### HTTP Request

`GET https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/lead_generation_forms`

### URL Parameters

| Parameter       | Description              |
| --------------- | ------------------------ |
| ad\_account\_id | The ID of the Ad Account |

### Example - Get Lead Generation Forms under an Ad Account

```shell
curl "https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/lead_generation_forms" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "test-req-id-1111-2222-3333-4444",
  "paging": {},
  "lead_generation_forms": [
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "test-form-id-aaaa-bbbb-cccc-dddd",
        "updated_at": "2024-07-22T10:00:00.000Z",
        "created_at": "2023-01-15T09:30:00.000Z",
        "name": "Test Form One created on 2023-01-15",
        "ad_account_id": "test-ad-id-xxxx-yyyy-zzzz-wwww",
        "privacy_policy_url": "https://www.test-site.com/privacy",
        "description": "This is a test description for form number one.",
        "title": "Form Number One",
        "form_fields": [
          {
            "type": "FIRST_NAME"
          },
          {
            "type": "LAST_NAME"
          },
          {
            "type": "EMAIL"
          }
        ],
        "legal_disclosures": {
          "title": "Standard Test Terms and Conditions",
          "description": "By submitting this test form, I confirm I am 18+ and agree to the <a href=\"https://www.test-site.com/terms\">Terms of Use</a> and <a href=\"https://www.test-site.com/rules\">Official Test Rules</a> and to receive marketing communications from TestBrand. I have read and acknowledged the <a href=\"https://www.test-site.com/privacy\">Test Privacy Policy</a>."
        },
        "strategy_type": "MORE_VOLUME",
        "status": "ACTIVE"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "test-form-id-eeee-ffff-gggg-hhhh",
        "updated_at": "2024-07-20T15:30:00.000Z",
        "created_at": "2022-03-10T11:00:00.000Z",
        "name": "Test Form Two created on 2022-03-10",
        "ad_account_id": "test-ad-id-xxxx-yyyy-zzzz-wwww",
        "privacy_policy_url": "https://www.test-company.com/privacy",
        "description": "Complete this test survey for a chance to win.",
        "title": "Test Survey",
        "form_fields": [
          {
            "type": "FIRST_NAME"
          },
          {
            "type": "LAST_NAME"
          },
          {
            "type": "EMAIL"
          },
          {
            "type": "JOB_TITLE"
          },
          {
            "type": "BIRTHDAY_DATE"
          },
          {
            "type": "COMPANY_NAME"
          },
          {
            "type": "PHONE_NUMBER"
          },
          {
            "type": "POSTAL_CODE"
          },
          {
            "type": "CUSTOM",
            "custom_form_field_properties": {
              "type": "TEXT",
              "description": "How often do you use test products?"
            }
          },
          {
            "type": "CUSTOM",
            "custom_form_field_properties": {
              "type": "MULTIPLE_CHOICE_MULTI_SELECTION",
              "description": "Test product preference?",
              "multiple_choice_descriptions": [
                "Option A",
                "Option B",
                "Option C",
                "All of the above!"
              ],
              "multiple_choice_options": [
                {
                  "choice_description": "Option A"
                },
                {
                  "choice_description": "Option B"
                },
                {
                  "choice_description": "Option C"
                },
                {
                  "choice_description": "All of the above!"
                }
              ]
            }
          }
        ],
        "legal_disclosures": {
          "title": "Test Company Legal Terms",
          "description": "https://www.test-company.com/legal/terms-of-service"
        },
        "banner_media_id": "test-banner-id-1b1b-2c2c-3d3d-4e4e",
        "strategy_type": "MORE_VOLUME",
        "status": "ACTIVE"
      }
    }
  ]
}
```

## Archive a Lead Generation Form

Archive a form that you no longer use by setting its `status` to `ARCHIVED`. Archived forms are hidden in Ads Manager, but they are not deleted, and you can still retrieve them with the endpoints above. To restore a form, set its `status` back to `ACTIVE`.

### HTTP Request

`PUT https://adsapi.snapchat.com/v1/adaccounts/{ad_account_id}/lead_generation_forms`

### URL Parameters

| Parameter       | Description              |
| --------------- | ------------------------ |
| ad\_account\_id | The ID of the Ad Account |

### Body Parameters

The request body contains a list of complete Lead Generation Form entities, each with its `id`. Send the form as it is returned by the [Get Lead Generation Form endpoint](#get-lead-generation-form-using-lead-generation-id), with `status` changed.

### Example - Archive a Lead Generation Form

```shell
curl -X PUT \
  -d '{"lead_generation_forms":[{"id":"test-form-id-abcd-1234-efgh-5678","ad_account_id":"test-ad-id-aaaa-bbbb-cccc-dddd","name":"Generic Mock Form 2023-01-15","privacy_policy_url":"https://www.example.com/privacy","description":"This is a placeholder description for a test form.","title":"Test Form","form_fields":[{"type":"FIRST_NAME"},{"type":"LAST_NAME"},{"type":"EMAIL"}],"strategy_type":"MORE_VOLUME","status":"ARCHIVED"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/adaccounts/test-ad-id-aaaa-bbbb-cccc-dddd/lead_generation_forms
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "test-req-id-5555-6666-7777-8888",
  "lead_generation_forms": [
    {
      "sub_request_status": "SUCCESS",
      "lead_generation_form": {
        "id": "test-form-id-abcd-1234-efgh-5678",
        "updated_at": "2026-12-17T10:00:00.000Z",
        "created_at": "2023-01-15T09:30:00.000Z",
        "name": "Generic Mock Form 2023-01-15",
        "ad_account_id": "test-ad-id-aaaa-bbbb-cccc-dddd",
        "privacy_policy_url": "https://www.example.com/privacy",
        "description": "This is a placeholder description for a test form.",
        "title": "Test Form",
        "form_fields": [
          {
            "type": "FIRST_NAME"
          },
          {
            "type": "LAST_NAME"
          },
          {
            "type": "EMAIL"
          }
        ],
        "strategy_type": "MORE_VOLUME",
        "status": "ARCHIVED"
      }
    }
  ]
}
```

## Webhook Integrations

Webhook integrations allow you to receive lead data in real-time as users submit leads through Snap's lead generation forms. Only one webhook integration can be created per form.

### Webhook Requirements

* You must have `Organization Admin` access to the ad account where you want to create a webhook integration.

### Attributes

Fields that are marked as Always Present are included with all webhooks. Other fields may or may not appear in webhooks depending on how the advertiser set up the form.

| Field                   | Type                                | Always Present? |
| ----------------------- | ----------------------------------- | --------------- |
| form\_id                | String                              | YES             |
| form\_name              | String                              | YES             |
| ad\_account\_id         | String                              | YES             |
| campaign\_id            | String                              | YES             |
| campaign\_name          | String                              | YES             |
| ad\_id                  | String                              | YES             |
| ad\_name                | String                              | YES             |
| ad\_squad\_id           | String                              | YES             |
| lead\_id                | String                              | YES             |
| ad\_squad\_name         | String                              | YES             |
| create\_time            | String (Millisecond UNIX timestamp) | YES             |
| full\_name              | String                              | NO              |
| first\_name             | String                              | NO              |
| last\_name              | String                              | NO              |
| email                   | String                              | NO              |
| phone\_number           | String                              | NO              |
| postal\_code            | String                              | NO              |
| address\_line\_1        | String                              | NO              |
| address\_line\_2        | String                              | NO              |
| address\_level\_1       | String                              | NO              |
| address\_level\_2       | String                              | NO              |
| birthday                | String                              | NO              |
| job\_title              | String                              | NO              |
| company\_name           | String                              | NO              |
| custom\_field\_1        | String                              | NO              |
| custom\_field\_2        | String                              | NO              |
| custom\_field\_3        | String                              | NO              |
| custom\_field\_4        | String                              | NO              |
| custom\_field\_5        | String                              | NO              |
| custom\_field\_6        | String                              | NO              |
| custom\_field\_7        | String                              | NO              |
| custom\_field\_8        | String                              | NO              |
| consent\_1              | String                              | NO              |
| consent\_2              | String                              | NO              |
| lead\_preferred\_status | String                              | NO              |

`lead_preferred_status` is only present for forms that use [Preferred Choice Options](#preferred-choice-options). When present, it carries a lead-level aggregate of `LEAD_PREFERRED` or `LEAD_NOT_PREFERRED` derived from the preferred options the user selected.

`full_name` is only present for forms that use the `FULL_NAME` field. Forms that use `FIRST_NAME` and `LAST_NAME` send `first_name` and `last_name` instead.

**Example Webhook Payload**

```text
{
  "last_name": "Doe",
  "ad_squad_id": "886bed67-548a-41ce-bb25-2704c32fcb92",
  "ad_account_id": "8afdf490-bec6-4963-8fdb-b445c32fcb89",
  "ad_id": "b387c801-0803-4fd4-861c-fabb4dfc3eef",
  "phone_number": "5555555555",
  "first_name": "John",
  "lead_id": "6ed7a5e5-d6db-4aa4-b141-e0def7bce05c",
  "campaign_id": "134d637c-cb54-4395-8f1d-12c5de1c67d1",
  "create_time": "1715990163718",
  "form_id": "21d3409e-8ae4-4417-9a89-9208f6c17bea",
  "form_name": "Test Form",
  "ad_name": "Test Ad",
  "ad_squad_name": "Test Ad Squad",
  "campaign_name": "Test Campaign",
  "lead_preferred_status": "LEAD_PREFERRED"
}
```

## Create a new Webhook Integration

Creates a webhook integration tied to a lead generation form. While the integration is active, Snap will send a webhook for every lead that is submitted through the specified form. With the webhook integration, Snap will also provide an HMAC secret that could be used to verify the authenticity of the webhook events.

### HTTP Request

`POST /v1/lead_gen/integrations/public_webhook`

### Body Parameters

| Parameter    | Description                                                                     |
| ------------ | ------------------------------------------------------------------------------- |
| form\_id     | ID of the form you would like to set up an integration with.                    |
| webhook\_url | The URL to which Snap will send webhook events **whenever a lead** is received. |

### Example - Create a new Webhook Integration

```shell
curl -X POST \
  -d '{"webhook_integrations":[{"form_id":"d3b752b7-2937-4632-a38a-fb30c2c6a23a","webhook_url":"https://www.test.com"}]}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/lead_gen/integrations/public_webhook
```

> The above command returns JSON structured like this:

```json
{
  "requestId": "22a099ea-cae0-4e0b-8047-c642cdb61f5e",
  "requestStatus": "200",
  "webhookIntegrations": [
    {
      "subRequestStatus": "200",
      "webhookIntegration": {
        "formId": "d3b752b7-2937-4632-a38a-fb30c2c6a23a",
        "adAccountId": "2eab7f21-1496-4ea1-a66d-f54658c86cb0",
        "webhookUrl": "https://www.test.com",
        "integrationId": "26ed0a8c-27fd-4d28-aec7-9d21bcd0fae1",
        "partnerType": "PUBLIC_WEBHOOK",
        "hmacSecret": "47941324-5cae-4344-ac10-6f7a9aa93c80"
      }
    }
  ]
}
```

## Send Test Lead Data

This endpoint triggers sample / dummy data ([see example](#dummy-data-sent-with-test-event)) to be sent to the webhook URL associated with that integration as a way of running a quick end-to-end test.

### HTTP Request

`GET /v1/lead_gen/integrations/{integration_id}/test`

### URL Parameters

| Parameter       | Description                                                                   |
| --------------- | ----------------------------------------------------------------------------- |
| integration\_id | ID of the webhook integration for which you would like to retrieve test data. |

### Example - Send Test Lead Data

```shell
curl "https://adsapi.snapchat.com/v1/lead_gen/integrations/{integration_id}/test" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "request_id": "1077db71-7648-493c-aaa4-79545a30c050",
  "request_status": "200"
}
```

### Dummy Data sent with Test Event

For every request made to the /test endpoint, the following form data gets sent, regardless whether the form details match your current form:

```json
{
  "form_id": "02705624-4602-4474-8705-706385f3f2de",
  "form_name": "Snap Lead Generation Form",
  "ad_account_id": "80b0230c-b1cd-410c-bf1f-3eecf5060426",
  "campaign_id": "765ac990-085b-4f26-bf81-5c37864cdeb1",
  "campaign_name": "Snap Test Campaign Name",
  "ad_id": "fb226924-c26e-4105-b5a2-7348dd326629",
  "ad_name": "Snap Test Ad",
  "ad_squad_id": "d5a0b61d-2c35-4b89-98e9-5626731d421c",
  "ad_squad_name": "Snap Test Ad Squad Name",
  "lead_id": "13cbb197-9274-401d-aa87-0482bad1a307",
  "create_time": "2025-06-23T12:55:39.638Z",
  "first_name": "Sample Lead First Name",
  "last_name": "Sample Lead Last Name",
  "email": "johndoe@snapchat.com",
  "phone_number": "555-123-4567"
}
```

## Get All Webhook Integrations under a Form

Fetch the list of all integrations for a certain partner type linked to the given form ID.

### HTTP Request

`GET /v1/lead_gen/forms/{form_id}/integrations?partner_type=PUBLIC_WEBHOOK`

### URL Parameters

| Parameter     | Description                                                     |
| ------------- | --------------------------------------------------------------- |
| form\_id      | ID of the form you are querying for integrations.               |
| partner\_type | Type of webhook integrations. Should be set to `PUBLIC_WEBHOOK` |

### Example - Get All Webhook Integrations under a Form

```shell
curl "https://adsapi.snapchat.com/v1/lead_gen/forms/{form_id}/integrations?partner_type=PUBLIC_WEBHOOK" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```json
{
  "requestId": "d849e937-5dc6-45a8-a2ea-3b41448dcd6b",
  "requestStatus": "200",
  "partnerIntegrations": [
    {
      "integrationId": "e8351e8d-3c39-42f7-9f65-cf3cc0a55067",
      "adAccountId": "2eab7f21-1496-4ea1-a66d-f54658c86cb0",
      "connectionId": "a6b9a201-519d-454d-94f2-099dbe934edc",
      "partnerType": "PUBLIC_WEBHOOK",
      "genericWebhookHandlerInfo": {
        "webhookUrl": "https://www.snapchat.com/test"
      }
    }
  ]
}
```

## Delete a Webhook Integration

Deletes a specified webhook integration. When deleted, Snap will stop sending webhook events for the associated form integration. To add another webhook integration, call the [create a webhook integration endpoint](#create-a-new-webhook-integration) again.

### HTTP Request

`DELETE /v1/lead_gen/integrations/{integration_id}`

### URL Parameters

| Parameter       | Description                                             |
| --------------- | ------------------------------------------------------- |
| integration\_id | ID of the webhook integration you would like to delete. |

### Example - Delete a Webhook Integration

```shell
curl -X DELETE \
  -H "Authorization: Bearer meowmeowmeow" \
  https://adsapi.snapchat.com/v1/lead_gen/integrations/{integration_id}
```

> The above command returns JSON structured like this:

```json
{
  "request_status": "SUCCESS",
  "request_id": "6f0f1a56-3eda-4474-8d50-05edd2ce2c36"
}
```

## Optional Message Authentication

When you create a public webhook integration, the [response](#create-a-new-webhook-integration) will carry an `hmacSecret` value which you can use to verify that a webhook event came from Snap. Webhooks contain a Signature header that you can validate against, this secret will be same for all integrations under same ad account.

You can perform this validation by following the steps below to generate a signature and then ensure that it matches the contents of the webhook's Signature header.

### Generating and Validating the Signature

**Step 1**

Generate the signing message by concatenating the following:

* The timestamp found in the `t` header response of your webhook event.
* The character `.` (A delimiter).
* The webhook's JSON request body, encoded in UTF-8.

**Step 2**

Compute an HMAC with the SHA256 hash function. Use the `hmacSecret` you received from Snap when creating the webhook integration, and the message generated in Step 1.

**Step 3**

Compare the signature generated in Step 2 with the contents of the webhook's Signature header. If they match, you have validated that the webhook came from Snap.

### Example code for generating the signature

The example below tests the signature generation process in Go, using arabic and special characters in the JSON body.

```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"fmt"
)

// calculateSignature computes an HMAC-SHA256 signature and returns
// it as a hexadecimal string.
// Parameters:
//   - timestamp: The value passed with the event's timestamp header
//   - body: The request body (JSON string)
//   - secretKey: The key used for HMAC signature generation
func calculateSignature(timestamp, body, secretKey string) string {
	message := timestamp + "." + body
	mac := hmac.New(sha256.New, []byte(secretKey))
	mac.Write([]byte(message))
	return hex.EncodeToString(mac.Sum(nil))
}

func main() {
	// Fetch values from the lead event payload and header
	rawBody := `{"form_id":"46c41f3b","first_name":"ييصضي
"}`
	headerTimestamp := "1740506902"
	secretKey := "6fc9e887acb44f178faa06a1a43a8454"
	// test the calculation
	signature := calculateSignature(headerTimestamp, rawBody, secretKey)
	expectedSignature := "47efe078988036ad84dc7061f2a8a102d45dc0a17b9f8188dba9b4c86c55c64b"
	fmt.Printf("Computed:  %s\n", signature)
	fmt.Printf("Expected:  %s\n", expectedSignature)
	if signature == expectedSignature {
		fmt.Println("✓ Signatures match")
	} else {
		fmt.Println("✗ Signatures do not match")
	}
}
```
