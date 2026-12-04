# Funding Sources

An Funding Source is owned by an *Organization* and defines the financial instrument/terms responsible for the ad spend. Funding sources are assigned to an Ad Account in order to pay for the activity within that Ad Account.

### Attributes[​**](#attributes "Copy to clipboard")

| Attribute                     | Description                                        | Possible Values                                                       | Supported for type             |
| ----------------------------- | -------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------ |
| id                            | ID of the funding source                           |                                                                       | ALL                            |
| created\_at                   | Date of creation                                   |                                                                       | ALL                            |
| updated\_at                   | Date of last update                                |                                                                       | ALL                            |
| type                          | Funding Source type                                | LINE\_OF\_CREDIT, CREDIT\_CARD, COUPON, PAYPAL                        | ALL                            |
| status                        | Status of the funding source                       | ACTIVE, REDEEMED, SPENT, EXPIRED, DELETED                             | ALL                            |
| budget\_spent\_micro          | Budget Spent (micro-currency)                      |                                                                       | LINE\_OF\_CREDIT               |
| currency                      | Account currency                                   | USD, CAD, GBP, AUD, EUR                                               | LINE\_OF\_CREDIT, COUPON       |
| total\_budget\_micro          | Total Budget (micro-currency)                      |                                                                       | LINE\_OF\_CREDIT, CREDIT\_CARD |
| budget\_spent\_micro          | Budget spent (micro-currency)                      |                                                                       | LINE\_OF\_CREDIT, CREDIT\_CARD |
| available\_credit\_micro      | Total available credit                             |                                                                       | LINE\_OF\_CREDIT, COUPON       |
| card\_type                    | Credit Card Type                                   | AMEX, DINERS\_CLUB, DISCOVER, JCB, MAESTRO, MASTERCARD, VISA, UNKNOWN | CREDIT\_CARD                   |
| name                          | Name of the Credit Card                            |                                                                       | ALL                            |
| last\_4                       | Last 4 digits of the Credit Card                   |                                                                       | CREDIT\_CARD                   |
| expiration\_year              | Expiration year of the Credit Card                 |                                                                       | CREDIT\_CARD                   |
| expiration\_month             | Expiration month of the Credit Card                |                                                                       | CREDIT\_CARD                   |
| daily\_spend\_limit\_micro    | Daily spend limit for Credit Card (micro-currency) |                                                                       | CREDIT\_CARD                   |
| daily\_spend\_limit\_currency | Currency for the daily\_spend\_limit\_micro        | USD, CAD, GBP, AUD, EUR                                               | CREDIT\_CARD                   |
| value\_micro                  | Value of the COUPON (micro-currency)               |                                                                       | COUPON                         |
| start\_date                   | Start date of the COUPON                           |                                                                       | COUPON                         |
| end\_date                     | End date of the COUPON                             |                                                                       | COUPON                         |
| email                         | Email associated with Paypal                       |                                                                       | PAYPAL                         |

Micro-currency conversion: 1.00 local currency unit = 1000000 Micro-currency. See [Monetary Values](#monetary-values) for details.

## Create a Funding Source[​**](#create-a-funding-source "Copy to clipboard")

Funding sources using credit cards and PayPal can be set up using [Business Manager](https://businesshelp.snapchat.com/en-US/a/payment-methods)

The Partner Manager team creates all other types of Funding Sources on behalf of partners and advertisers. Please reach out to your partner manager for assistance.

## Get All Funding Sources[​**](#get-all-funding-sources "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/organizations/{organization_id}/fundingsources" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "59236a2500ff05763ff95f2fcc0001737e7465616d6b6f363139000161646d616e616765722d6170693a6b6162726168616d0001011d",
  "fundingsources": [
    {
      "sub_request_status": "SUCCESS",
      "fundingsource": {
        "id": "1e224e75-3883-42cf-a5d9-ce505945d2d3",
        "updated_at": "2017-05-22T22:46:30.917Z",
        "created_at": "2017-05-22T22:46:30.917Z",
        "type": "CREDIT_CARD",
        "card_type": "DISCOVER",
        "name": "My DISCOVER card",
        "last_4": "1100",
        "expiration_month": "12",
        "expiration_year": "2020",
        "daily_spend_limit_micro": 25000000,
        "daily_spend_currency": "USD"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "fundingsource": {
        "id": "9d111fbf-da5f-4526-9e7b-226f847b3d7e",
        "updated_at": "2017-05-22T22:46:30.920Z",
        "created_at": "2017-05-22T22:46:30.920Z",
        "type": "LINE_OF_CREDIT",
        "available_credit_micro": 2000000000,
        "currency": "USD",
        "total_budget_micro": 10000000000,
        "status": "ACTIVE",
        "credit_account_type": "MANAGED",
        "budget_spent_micro": 8000000000
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "fundingsource": {
        "id": "d24b4011-3560-47ea-86fa-0ed14c6b90d4",
        "updated_at": "2017-05-22T22:46:30.920Z",
        "created_at": "2017-05-22T22:46:30.920Z",
        "type": "COUPON",
        "available_credit_micro": 10000000000,
        "currency": "EUR",
        "value_micro": 10000000000,
        "status": "REDEEMED",
        "start_date": "2017-05-22T22:46:30.923Z",
        "end_date": "2017-05-22T22:46:30.923Z"
      }
    }
  ]
}
```

Show more▼

This endpoint retrieves all funding sources for the specified Organization.

### HTTP Request[​**](#http-request "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/organizations/{organization_id}/fundingsources`

### Parameters[​**](#parameters "Copy to clipboard")

| Parameter        | Default | Description     |
| ---------------- | ------- | --------------- |
| organization\_id |         | Organization ID |

## Get a Specific Funding Source[​**](#get-a-specific-funding-source "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/fundingsources/e703eb9f-8eac-4eda-a9c7-deec3935222d" \
  -H "Authorization: Bearer  meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "success",
  "request_id": "57b000ffd800ff05551a197221f10001737e616473617069736300016275696c642d35396264653638322d312d31312d370001010c",
  "fundingsources": [
    {
      "sub_request_status": "success",
      "fundingsource": {
        "id": "e703eb9f-8eac-4eda-a9c7-deec3935222d",
        "updated_at": "2016-08-11T22:03:54.337Z",
        "created_at": "2016-08-11T22:03:54.337Z",
        "name": "Hooli Test Ad Account Funding Source",
        "type": "LINE_OF_CREDIT",
        "organization_id": "40d6719b-da09-410b-9185-0cc9c0dfed1d",
        "currency": "USD"
      }
    }
  ]
}
```

This endpoint retrieves a specific funding source.

### HTTP Request[​**](#http-request-1 "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/fundingsources/{funding_source_id}`

### URL Parameters[​**](#url-parameters "Copy to clipboard")

| Parameter           | Description                              |
| ------------------- | ---------------------------------------- |
| funding\_source\_id | The ID of the funding source to retrieve |
