# Delivery Status

The delivery status provides details of an entity's status given delivery within the Snap ad platform.

### Attributes[​**](#attributes "Copy to clipboard")

| Entity       | Status                                                         | Description                                                                                                                           |
| ------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Common       | PENDING                                                        | Default                                                                                                                               |
|              | VALID                                                          | Entity is valid for delivery                                                                                                          |
|              | INVALID\_NOT\_ACTIVE                                           | Entity status isn’t active                                                                                                            |
|              | INVALID\_NOT\_EFFECTIVE\_ACTIVE                                | Entity has a valid state and is active, but a parent entity has something wrong with it and is preventing this entity becoming active |
|              | INVALID\_START\_TIME                                           | Start time is after the present time                                                                                                  |
|              | INVALID\_END\_TIME                                             | End time is before the present time                                                                                                   |
|              | INVALID\_EFFECTIVE\_START\_TIME                                | Effective start time is after the present time                                                                                        |
|              | INVALID\_EFFECTIVE\_END\_TIME                                  | Effective end time is before now                                                                                                      |
|              | INVALID\_EFFECTIVE\_DELETED                                    | Entity is effectively deleted, often due to parent                                                                                    |
|              | INVALID\_EFFECTIVE\_INVALID                                    | Entity is effectively invalid, often due to parent                                                                                    |
|              | INVALID\_START\_TIME\_AFTER\_END\_TIME                         | Effective start time is after effective end time                                                                                      |
| Organization | NOT\_ACTIVE\_ORGANIZATION                                      | Organization state isn’t active                                                                                                       |
|              | NOT\_ENTERPRISE\_ORGANIZATION                                  | Organization type isn’t enterprise                                                                                                    |
| Ad Account   | TEST\_AD\_ACCOUNT                                              | Ad account is test account                                                                                                            |
|              | INVALID\_REMAINING\_AD\_ACCOUNT\_BUDGET                        | Remaining ad account budget is less or equal to 0                                                                                     |
|              | INVALID\_AD\_ACCOUNT\_LIFETIME\_SPEND\_CAP                     | Ad account has invalid lifetime spend cap                                                                                             |
|              | INVALID\_OVER\_BUDGET\_AD\_ACCOUNT\_FINALIZED\_LIFETIME\_SPEND | Ad account finalized lifetime spend exceeds lifetime spend cap                                                                        |
|              | INVALID\_OVER\_BUDGET\_AD\_ACCOUNT\_REALTIME\_LIFETIME\_SPEND  | Ad account realtime lifetime spend exceeds lifetime spend cap                                                                         |
| Campaign     | INVALID\_CAMPAIGN\_LIFETIME\_SPEND\_CAP                        | Campaign has invalid lifetime spend cap                                                                                               |
|              | INVALID\_OVER\_BUDGET\_CAMPAIGN\_FINALIZED\_LIFETIME\_SPEND    | Campaign finalized lifetime spend exceeds lifetime spend cap                                                                          |
|              | INVALID\_OVER\_BUDGET\_CAMPAIGN\_REALTIME\_LIFETIME\_SPEND     | Campaign realtime lifetime spend exceeds lifetime spend cap                                                                           |
|              | INVALID\_OVER\_BUDGET\_CAMPAIGN\_DAILY\_SPEND                  | Campaign daily spend exceeds daily spend cap                                                                                          |
|              | NO\_VALID\_AD\_SQUAD                                           | Campaign has no valid ad squad                                                                                                        |
|              | INVALID\_RF\_FOR\_RESERVED\_BUY                                | Reach frequency is invalid for reserved buy                                                                                           |
|              | INVALID\_UNKNOWN\_FORECAST\_ERROR                              | Unknown error from forecast                                                                                                           |
|              | INVALID\_CAMPAIGN\_HAS\_NO\_ACTIVE\_AD\_SQUAD                  | Campaign has no active ad squad                                                                                                       |
|              | INVALID\_TEST\_ACCOUNT                                         | Test account is invalid                                                                                                               |
| Ad Squad     | INVALID\_TARGETING\_REACH\_STATUS                              | AdSquad targeting reach status is invalid                                                                                             |
|              | INVALID\_PENDING\_TARGETING\_REACH\_STATUS                     | AdSquad targeting reach status is pending                                                                                             |
|              | INVALID\_AD\_SQUAD\_HAS\_NO\_ACTIVE\_ADS                       | AdSquad doesn’t have any active ad                                                                                                    |
|              | INVALID\_AD\_SQUAD\_WIREOBJECT                                 | Failed to convert ad squad entity to wire object                                                                                      |
|              | INVALID\_INTERNAL\_PLACEMENT                                   | AdSquad has invalid internal placement v2 and non-empty ads                                                                           |
|              | INVALID\_AD\_SQUAD\_HAS\_UNSUPPORTED\_AD\_TYPE                 | AdSquad has unsupported ad type                                                                                                       |
|              | INVALID\_UNSUPPORTED\_AD\_SQUAD\_TYPE                          | AdSquad has an unsupported type                                                                                                       |
|              | INVALID\_AD\_SQUAD\_LIFETIME\_SPEND\_CAP                       | Ad squad has invalid lifetime spend cap                                                                                               |
|              | INVALID\_OVER\_BUDGET\_AD\_SQUAD\_FINALIZED\_LIFETIME\_SPEND   | Ad squad finalized lifetime spend exceeds lifetime spend cap                                                                          |
|              | INVALID\_OVER\_BUDGET\_AD\_SQUAD\_REALTIME\_LIFETIME\_SPEND    | Ad squad realtime lifetime spend exceeds lifetime spend cap                                                                           |
|              | INVALID\_AD\_SQUAD\_DAILY\_SPEND\_CAP                          | Ad squad has invalid daily spend cap                                                                                                  |
|              | INVALID\_OVER\_BUDGET\_AD\_SQUAD\_DAILY\_SPEND                 | Ad squad daily spend exceeds daily spend cap                                                                                          |
|              | INVALID\_AD\_SQUAD\_RESERVED\_STATUS\_NOT\_ACTIVE              | Ad Squad reserved\_status is non-ACTIVE                                                                                               |
|              | NOT\_DELIVERING\_AD\_CONTAINS\_INVALID\_AUDIENCE               | One or more audiences in the targeting have been deleted or unshared making the targeting invalid                                     |
|              | LEARNING PHASE                                                 | Ad Squad is in learning phase.                                                                                                        |
| Ad           | NOT\_APPROVED\_AD                                              | Ad has non-approved review status                                                                                                     |
|              | INVALID\_NOT\_APPROVED\_REVIEW\_STATUS                         | The Ad has failed Ad review                                                                                                           |
|              | INVALID\_PENDING\_REVIEW\_STATUS                               | Ad review is still pending                                                                                                            |
|              | INVALID\_DYNAMIC\_CONTENT\_MARKUP                              | Creative has invalid dynamic content markup                                                                                           |
|              | INVALID\_UNSUPPORTED\_AD\_TYPE                                 | Ad type isn’t supported                                                                                                               |
|              | INVALID\_NO\_CREATIVE\_EFFECTIVE\_ACTIVE                       | Ad has no effectively active Creative                                                                                                 |
|              | INVALID\_DYNAMIC\_FILTER                                       | Dynamic fields in Filter creator in Ads Manager have errors. Eg “Time of Day” or “Day of Week”. Filter Ad will not be published       |
|              | INVALID\_CREATIVE\_PACKAGING\_STATUS                           | Processsing of image/video asset failed                                                                                               |
|              | INVALID\_SKOV\_REQUIRES\_SKAN                                  | SKAN must be enabled on ad set if using SKOverlay                                                                                     |
