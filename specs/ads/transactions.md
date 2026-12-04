# Transactions

Transactions enable businesses to manage and track all financial exchanges within the Snap Business Manager.

## Attributes[​**](#attributes "Copy to clipboard")

| Attribute             | Description                             | Required | Possible Values                                                                                     |
| --------------------- | --------------------------------------- | -------- | --------------------------------------------------------------------------------------------------- |
| organization\_id      | Organization ID                         | R        |                                                                                                     |
| account\_id           | Ad Account ID                           | R        |                                                                                                     |
| payment\_action\_id   | Payment Action ID                       | R        |                                                                                                     |
| payment\_action\_type | Payment Type                            | R        | AUTHORIZATION, CHARGE, CORRECTION, REFUND, VERIFICATION, UNRECOGNIZED.                              |
| credential\_id        | Credential ID                           | R        |                                                                                                     |
| credential\_type      | Credential Type                         | R        | COUPON, CREDIT\_CARD, DIRECT\_DEBIT, IN\_APP\_PURCHASE, LINE\_OF\_CREDIT, PAYPAL, PREPAY, SNAPCHAT. |
| payment\_items        | Array of Payment Items. See table below | R        |                                                                                                     |
| status                | Transaction Status                      | R        | COMPLETED, FAILED, PENDING, UNRECOGNIZED.                                                           |
| total\_amount         | Transaction Amount                      | R        | { "amount": Number, "currency\_type": "USD"}                                                        |

### Payment Item[​**](#payment-item "Copy to clipboard")

| Attribute                       | Description                   | Required | Possible Values         |
| ------------------------------- | ----------------------------- | -------- | ----------------------- |
| payment\_item\_id               | Payment Item ID               | R        |                         |
| name                            | Payment Item Name             | R        |                         |
| start\_date                     | Start Date in ISO time string | R        |                         |
| end\_date                       | End Date in ISO time string   | R        |                         |
| subtotal\_amount.amount         | Item Amount                   | R        |                         |
| subtotal\_amount.currency\_type | Item Amount Currency          | R        | USD, CAD, GBP, EUR, AUD |

## Get all Transactions[​**](#get-all-transactions "Copy to clipboard")

```
curl "https://adsapi.snapchat.com/v1/organizations/8fdeefec-f502-4ca8-9a84-6411e0a51053/transactions" \
  -H "Authorization: Bearer meowmeowmeow"
```

> The above command returns JSON structured like this:

```
{
  "request_status": "SUCCESS",
  "request_id": "1f4f4b52-91cc-4d9a-9bdf-f7aa93337df2",
  "organization_id": "8fdeefec-f502-4ca8-9a84-6411e0a51053",
  "transactions": [
    {
      "sub_request_status": "SUCCESS",
      "transaction": {
        "id": "755d42ac-13b9-492f-95a5-628455fd8331",
        "account_id": "ea3e370f-43ae-5h53-8f10-1d2z47d9778a",
        "payment_items": [
          {
            "payment_item_id": "23c06de7-526b-472c-a041-c3da568e5b00",
            "name": "Example Transactions",
            "start_date": "2023-10-07T04:00:00.000Z",
            "end_date": "2023-10-08T03:59:59.999Z",
            "subtotal_amount": {
              "amount": 585,
              "currency_type": "USD"
            },
            "quantity": 1847
          },
          {
            "payment_item_id": "23c06de7-526b-471c-a041-c3da568e5b00",
            "name": "Example Transactions",
            "start_date": "2023-10-07T04:00:00.000Z",
            "end_date": "2023-10-08T03:59:59.999Z",
            "subtotal_amount": {
              "amount": 79000,
              "currency_type": "USD"
            },
            "quantity": 469559
          }
        ],
        "payment_action_id": "90dbd505-577b-4249-81e6-377be22ed8d3",
        "payment_action_type": "CHARGE",
        "credential_type": "LINE_OF_CREDIT",
        "credential_id": "288194d8-02bb-4719-a448-28g865e3e213",
        "payment_method_id": "e703eb9f-8eac-4eda-deec3935444d",
        "total_amount": {
          "amount": 210252,
          "currency_type": "USD"
        },
        "status": "COMPLETED",
        "created_time": "2023-10-08T10:31:14.804Z",
        "last_update_time": "2023-10-08T10:31:15.684Z"
      }
    }
  ]
}
```

Show more▼

The following API request retrieves all Transactions for an Organization.

### HTTP Request[​**](#http-request "Copy to clipboard")

`GET https://adsapi.snapchat.com/v1/organizations/{organization_id}/transactions`

### Parameters[​**](#parameters "Copy to clipboard")

| Parameter       | Default | Description                                                   |
| --------------- | ------- | ------------------------------------------------------------- |
| start\_time     |         | Start time of transactions in UTC yyyy-mm-ddThh:mm<!-- -->:ss |
| end\_time       |         | End time of transactions in UTC yyyy-mm-ddThh:mm<!-- -->:ss   |
| ad\_account\_id |         | Ad Account ID of the ad account to retrieve                   |
