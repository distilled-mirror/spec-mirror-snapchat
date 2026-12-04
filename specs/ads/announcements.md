# Announcements

New to the Ads API? Start with the [Introduction](/marketing-api/Ads-API/introduction.md) for an overview of capabilities and key concepts.

***

### Subscribing to Marketing API Announcements[​**](#subscribing-to-marketing-api-announcements "Copy to clipboard")

To keep up to date on the latest changes to the Marketing API, you can sign up to receive [Marketing API Announcements](https://cdn.forms-content.sg-form.com/9f9c0bc6-9a85-11ec-952d-e687ad2dc7be). Subscribing to these announcements allows you to receive updates on new releases, changes and deprecations for the Marketing API and the Conversions API.

## November 2026[​**](#november-2026 "Copy to clipboard")

### Placement consolidation[​**](#placement-consolidation "Copy to clipboard")

Starting February 15, 2027, we are consolidating the placement\_v2 snapchat\_positions INTERSTITIAL\_CONTENT and INTERSTITIAL\_SPOTLIGHT values into a single value.

[Read more about the placement\_v2 changes](/marketing-api/Ads-API/ad-squads.md#placement-v2)

## August 2026[​**](#august-2026 "Copy to clipboard")

### Snapchat Ads MCP Server launch[​**](#snapchat-ads-mcp-server-launch "Copy to clipboard")

Our newly launched Snapchat Ads MCP Server enables supported agents to connect directly to the Snapchat Ads API.

[Read more about the Snapchat Ads MCP Server launch](/marketing-api/Ads-MCP/Introduction.md)

## April 2026[​**](#april-2026 "Copy to clipboard")

### Sponsored Snaps - CHAT\_FEED placement changes[​**](#sponsored-snaps---chat_feed-placement-changes "Copy to clipboard")

From the 6 May 2026 we will add the FEED placement to the placements that can be bundled with the CHAT\_FEED for lower funnel optimization goals (Pixel, App events).

This means that one or all of the placements INTERSTITIAL\_CONTENT, INTERSTITIAL\_USER and FEED can be bundled with the CHAT\_FEED. You can of course also select all three placements when using the CHAT\_FEED.

If you have an application that allows for setting up "Sponsored Snaps" you should be prepared to amend your application to allow for selection of the FEED placement when setting up these Ad Squads.

[Read more about the placements required for Sponsored Snaps](/marketing-api/Ads-API/ad-squads.md#sponsored-snaps)

## October 2025[​**](#october-2025 "Copy to clipboard")

### CHAT\_FEED selection enforced[​**](#chat_feed-selection-enforced "Copy to clipboard")

From 27 November 2025 Snap will begin to enforce inclusion of the CHAT\_FEED placement when Ad Squads specifies individual placements via a custom configuration. If your application allows users to tailor placements you will need to follow this validation and include the CHAT\_FEED placement for specific Optimization Goals.

[Read more about the Optimization Goals for which the CHAT\_FEED placement needs to be included](/marketing-api/Ads-API/ad-squads.md#sponsored-snaps).

## June 2025[​**](#june-2025 "Copy to clipboard")

### Optimization Goal and Conversion Window Eligibility & Targeting Spec changes[​**](#optimization-goal-and-conversion-window-eligibility--targeting-spec-changes "Copy to clipboard")

Changes announced in [March 2025](/marketing-api/Ads-API/ad-accounts.md#march-2025) now have a date by which they will be released, the 23 September 2025.

Read more about how you should use the [Eligibility endpoint](/marketing-api/Ads-API/ad-squads.md#pixel-and-app-optimization-goal-and-conversion-window-eligibility-check) and the steps you need to take to ensure your application can read, display and save Ad Squads using the [compact way of defining targeting](/marketing-api/Ads-API/targeting.md#targeting-changes-in-snap-ads-manager).

## March 2025[​**](#march-2025 "Copy to clipboard")

### Optimization Goal and Conversion Window Eligibility Changes[​**](#optimization-goal-and-conversion-window-eligibility-changes "Copy to clipboard")

We are introducing an important change to our API in how we evaluate which Optimization Goals and what Conversion windows an Ad Set is eligible to use.

The optimization goals and conversion windows available to an Ad Squad depends on the quality and volume of data associated with the Pixel ID/Snap App ID associated with the Ad Squad. These goals and conversion windows can be checked using our updated eligibility endpoint.

In 2025, we will introduce validation at the point of creation, this means that if the pixel or ad account is not eligible to use the optimization goal or conversion window supplied in the creation request, it will result in a rejection. Therefore, we strongly recommend that you implement the eligibility check into your application. If your application has a user interface, it is also advisable to build a selection of optimization goals and conversion windows based on the response of the eligibility check.

[Read more about the eligibility endpoint](/marketing-api/Ads-API/ad-squads.md#pixel-and-app-optimization-goal-and-conversion-window-eligibility-check) and the available [Optimization Goals and Conversion Windows](/marketing-api/Ads-API/ad-squads.md#optimization-goal-and-conversion-window-combinations).

### Targeting Spec Definition Changes[​**](#targeting-spec-definition-changes "Copy to clipboard")

We are introducing an important change to how Snap Ads Manager defines the targeting in Ad Squad and Targeting Spec entities, this change will be fully rolled out in 2025.

Our targeting spec is flexible and allows targeting to be formulated in two different styles, expanded or compact.

In an effort to normalize our targeting spec, Snap Ads Manager will now default to setting the targeting in the compact style only. To ensure your application can read and interpret the compact format you should check your application and update it if necessary.

To assist with testing and migration, we are providing a new parameter **targeting\_v2**, which allows you to easily convert your targeting to the compact format when fetching Ad Squads/Targeting Specs.

You will still be able to define targeting in the expanded style after the switch, but Snap Ads Manager will default to setting the targeting in the compact style, any Ad Squad entities created or updated by Snap Ads Manager will have its targeting formatted in the compact style. This may mean that your application won't be able to parse, read, and display the targeting accurately unless you have updated it.

Read more about [the expanded and compact ways of defining targeting](/marketing-api/Ads-API/targeting.md#targeting-changes-in-snap-ads-manager)

### Age targeting increase[​**](#age-targeting-increase "Copy to clipboard")

We have increased our age targeting to allow the targeting of Snapchatters up to 55+ , this is an increase on the previous 35+ maximum. This also means that we have increased the number of age buckets provided when requesting reporting insights based on demographics.

Since we now offer an extended selection of age buckets up to 55+, the 35+ age bucket will start to return 0 for all metrics in the near future, if you have a reporting application that relies on the 35+ age bucket you will need to update your application to make use of the new age buckets we offer.

Read more about how to [target Snapchatters based on their age](/marketing-api/Ads-API/targeting.md#demographics---age-range), read more about the [age bucket breakdown](/marketing-api/Ads-API/measurement.md#insights-by-demo) used in reporting insights.

## February 2025[​**](#february-2025 "Copy to clipboard")

### Launch of "Sponsored Snaps"[​**](#launch-of-sponsored-snaps "Copy to clipboard")

The launch of "Sponsored Snaps" introduces changes to the Ad Squad and the Creative entities which allows for delivery in the Chat tab of Snapchat.

Delivery assumes certain conditions are met at both the Ad and Ad Squad level, additionally the new optional `chat_properties` on the Creative entity can tailor the behaviour of the Creative.

Read more about ["Sponsored Snaps"](/marketing-api/Ads-API/ad-squads.md#sponsored-snaps) and [chat\_properties](/marketing-api/Ads-API/creatives.md#chat-properties).

## September 2024[​**](#september-2024 "Copy to clipboard")

### Campaign Objective V2 launch[​**](#campaign-objective-v2-launch "Copy to clipboard")

We are making changes to the Campaign entity with the aim of simplifying the choices when setting up new Campaigns in Snap Ads Manager via the [Advanced Create flow](https://businesshelp.snapchat.com/s/article/objectives).

The changes to the Campaign entity means we will introduce a number of additional attributes which will be set on Campaign creation, the current **objective** attribute will be phased out and replaced with **objective\_v2\_properties**. Both the **objective** attribute and **objective\_v2\_properties** attribute are optional values which have no power to affect the Ad delivery or targeting of Ad Squads, they are only used by for the business logic of applications.

If you have an Application that creates Campaigns via the Snapchat Marketing API and your application provides a value for the **objective** attribute, your application will be affected and you will need to amend your Application to start using **objective\_v2\_properties**.

There will be no need to recreate or update old Campaigns, they will continue to serve as intended, at later stages of the roll-out we will also automatically apply the new **objective\_v2\_properties** attributes to existing campaigns.

For Campaigns created in Snap Ads manager we will automatically set the **objective** value to a suitable value based on the **objective\_v2\_properties**.

For the rest of 2024 it will be possible to continue to use the **objective** attribute when creating Campaign entities. In 2025 the API will reject requests to create Campaigns with an **objective** value, applications will need to provide an **objective\_v2\_properties** attribute or leave out the **objective** and the **objective\_v2\_properties** attributes.

Inspect the [new objective\_v2\_properties](/marketing-api/Ads-API/campaigns.md#campaign-objective-v2-properties) and read more about the timelines of the rollout and the Business logic in the [Campaign Objective V2 section](/marketing-api/Ads-API/campaigns.md#campaign-objective-v2).

### Oracle Targeting deprecation[​**](#oracle-targeting-deprecation "Copy to clipboard")

As of the 27 September 2024 Snap will stop offering Oracle targeting options, this includes the following endpoints:

| Name                                     | API Reference                                                                                                                                                                                        | Description                                                                                                               |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Advanced Demographics                    | [developers.snap.com/marketing-api/Ads-API/targeting#demographics---advanced-demographics](/marketing-api/Ads-API/targeting.md#demographics---advanced-demographics)                                 | Endpoint provides many different targeting options, on the 27 September the Oracle DLXD targeting options will be removed |
| Oracle Datalogic DLXS Interest Targeting | [developers.snap.com/marketing-api/Ads-API/targeting#get-oracle-datalogix-dlxs-interest-targeting-options](/marketing-api/Ads-API/targeting.md#get-oracle-datalogix-dlxs-interest-targeting-options) | Endpoint provides DLXS targeting, the endpoint will cease to function on the 27 September 2024                            |
| Oracle Datalogic DLXC Interest Targeting | [developers.snap.com/marketing-api/Ads-API/targeting#get-oracle-datalogix-dlxc-interest-targeting-options](/marketing-api/Ads-API/targeting.md#get-oracle-datalogix-dlxc-interest-targeting-options) | Endpoint provides DLXC targeting, the endpoint will cease to function on the 27 September 2024                            |
| Oracle Datalogic DLXP Interest Targeting | [developers.snap.com/marketing-api/Ads-API/targeting#get-oracle-datalogix-dlxp-interest-targeting-options](/marketing-api/Ads-API/targeting.md#get-oracle-datalogix-dlxp-interest-targeting-options) | Endpoint provides DLXP targeting, the endpoint will cease to function on the 27 September 2024                            |

**Existing Ad Squads using Oracle Targeting**

On the 30th September any Oracle supplied targeting will be removed, this includes

* Custom Audience segments supplied by Oracle (not listed in our API docs as it’s an Oracle integration)
* Ad Squads that use Oracle (DLX) Interest targeting ([DLXS](/marketing-api/Ads-API/targeting.md#get-oracle-datalogix-dlxs-interest-targeting-options), [DLXP](/marketing-api/Ads-API/targeting.md#get-oracle-datalogix-dlxp-interest-targeting-options), [DLXC](/marketing-api/Ads-API/targeting.md#get-oracle-datalogix-dlxc-interest-targeting-options))
* Ad Squads that use [Oracle (DLXD) Advanced Demographics targeting](/marketing-api/Ads-API/targeting.md#demographics---advanced-demographics), note that this endpoint also offers a lot of non-Oracle targeting options that are unaffected.

The behaviour of the Ad Squad after removal of Oracle elements depends on the remaining targeting:

* Ad squads that have additional Audience targeting such as [Advanced Demographics](/marketing-api/Ads-API/targeting.md#demographics---advanced-demographics), [Custom Audiences](/marketing-api/Ads-API/audience-creation/customer-lists.md), and/or any type of [Interest Targeting](/marketing-api/Ads-API/targeting.md#interests) ( Nielsen, First party Visitation , Snap Lifestyle Categories etc) will continue to serve after the DLX audiences have been removed. You may wish to adjust the targeting of these Ad Squads to better reflect the targeting you desire.
* Ad squads that have only Geolocation, Zipcode, Demographic, Postcode, Device or any other type of targeting will be automatically paused by Snap after the DLX audiences and targeting have been removed. These Ad Squads can be unpaused in order to start serving again.

## March 2024[​**](#march-2024 "Copy to clipboard")

Marketing API documentation including Conversions API, Public Profile, and Ads API will all live under the new [Snap docs](https://developers.snap.com/api/home) home.

## February 2024[​**](#february-2024 "Copy to clipboard")

Effective **February 26th, 2024**, we are requiring Public Profile usage in ads via the Marketing API. This means your Creatives need to include the profile\_properties attribute where a profile\_id is to be used (see API docs). While including the profile\_properties is required on creation, you will still be able to override the Profile name by using the brand\_name attribute.

## July 2023[​**](#july-2023 "Copy to clipboard")

### European Union Digital Services Act[​**](#european-union-digital-services-act "Copy to clipboard")

Effective August 25, 2023 in compliance with the European Digital Services Act (DSA), some targeting and optimization settings will no longer be available when targeting Snapchatters aged 13-17 in the 27 countries of the European Union (EU). We are also extending this to the United Kingdom (UK).

Some targeting options will no longer be available for Ad Squads reaching Snapchatters aged 13-17 in the EU and the UK

| No longer available targeting                                                                         | Available targeting                                                     |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [Gender](/marketing-api/Ads-API/targeting.md#demographics---gender)                                   | [Placement](/marketing-api/Ads-API/ad-squads.md#placement-v2)           |
| [Interest targeting](/marketing-api/Ads-API/targeting.md#interests)                                   | [Age](/marketing-api/Ads-API/targeting.md#demographics---age-groups)    |
| [Customer lists](/marketing-api/Ads-API/audience-creation/customer-lists.md)                          | [Language](/marketing-api/Ads-API/targeting.md#demographics---language) |
| [Dynamic Product Ads Retargeting](/marketing-api/Ads-API/dynamic-product-ads.md#retargeting-ad-squad) | [Location](/marketing-api/Ads-API/targeting.md#geolocation)             |
| Advanced demographics (already unavailable in the EU and the UK                                       | [Device](/marketing-api/Ads-API/targeting.md#device)                    |
| [Install state targeting](/marketing-api/Ads-API/targeting.md#app-install-states)                     |                                                                         |

Most optimization goals will no longer be available for Ad Squads reaching Snapchatters aged 13-17 in the EU and the UK

| No longer available Optimisation Goals                                                       | Available Optimisation Goals                                            |
| -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| SWIPES                                                                                       | IMPRESSIONS                                                             |
| APP\_INSTALLS                                                                                | Reserved Campaigns (Takeovers, Reach & Frequency, Snap Select)          |
| VIDEO\_VIEWS , VIDEO\_VIEWS\_15\_SEC                                                         | USES                                                                    |
| STORY\_OPENS                                                                                 | PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, PIXEL\_PURCHASE, PIXEL\_SIGNUP |
| APP\_ADD\_TO\_CART, APP\_PURCHASE, APP\_SIGNUP, APP\_REENGAGE\_OPEN, APP\_REENGAGE\_PURCHASE | LEAD\_FORM\_SUBMISSIONS                                                 |

|

To learn how these changes may impact current campaigns visit our [Business Help Centre article on the EU DSA](https://businesshelp.snapchat.com/s/article/european-union-digital-services-act)

## May 2023[​**](#may-2023 "Copy to clipboard")

### Pagination[​**](#pagination "Copy to clipboard")

To reduce latencies and improve reliability we are now introducing a default pagination size to all of our endpoints that support pagination. Currently we support pagination for [Marketing API endpoints](/marketing-api/Ads-API/api-patterns.md#pagination) that can request large amounts of data, but we do not enforce any default limit.

* On the **23rd of July, 2023** all Marketing API endpoints that support pagination will be paginated and will have a default limit of 1000 rows even if you did not specify any pagintion parameters.
* By the **23rd of July, 2023** you must support the pagination features supported by the API to continue consuming the API without any disruptions.
* The limit parameter can still be passed to the API and can be used to specify a limit lower than 1000.

**Impact**

This change will only apply to `GET` requests that are retrieving data. Non-paginated requests will continue to work, however, they will only return a maximum of 1000 entities per request by default.

For example, if you are currently calling `GET /v1/adsquads/{ad_squad_id}/ads` and receiving 2000 ad entities in the response. You will now receive 1000 ad entities in the response along with a `next_link` that can be used to fetch the next page.

**Migration**

Follow the Pagination section of [API Patterns](/marketing-api/Ads-API/api-patterns.md#pagination) to implement pagination in your requests.

## December 2022[​**](#december-2022 "Copy to clipboard")

### Deprecation announcements[​**](#deprecation-announcements "Copy to clipboard")

* The Long form Video attachment and Audience Filters are due for deprecation on 1 February 2023, it will not be possible to create Longform Video attachments or Audience Filters after deprecation.

* The `snapchat_positions` options GAMES and AUDIENCE\_EXTENSION have been deprecated, these were found under `placement_v2` which specifies the placement of Ads in the Snapchat client.

* The reporting parameter `platform_stats` has been deprecated

### Targeting auto-expansion changes[​**](#targeting-auto-expansion-changes "Copy to clipboard")

In late January we will make two changes to Targeting auto expansion:

* We are deprecating the attribute `enable_targeting_expansion` in favour of `auto_expansion_options`.

* `auto_expansion_options` allows targeting to expand by interest via `interest_expansion_option `, and custom audiences via `custom_audience_expansion_option`

* Both expansion options will be enabled by default when creating an Ad Squad.

* Ad Squads that form part of a Campaign targeting Housing, Credit or Employment, should always have auto-expansion disabled.

* Auto expansion is described in full in the [Targeting section](/marketing-api/Ads-API/targeting.md#targeting-auto-expansion) of our docs.

## May 2022[​**](#may-2022 "Copy to clipboard")

### SKAdnetwork updates - Deprecation of Opt-out & Introduction of ecid\_status[​**](#skadnetwork-updates---deprecation-of-opt-out--introduction-of-ecid_status "Copy to clipboard")

On the 7 September 2022 we are limiting enrollment to the point of Ad Squad creation, we are also deprecating the opt-out action for SKAd enrolled Ad Squads.

Whilst you won’t be able to opt-out an Ad Squad out of SKAd tracking, you will be able to free up the Apple Campaign ID by pausing the Ad Squad and detaching the Campaign ID using the new attribute `ecid_status`

The full changes along with a description of how to set the `ecid_status` are described in the [SKAdnetwork tracking section](/marketing-api/Ads-API/ad-squads.md#skadnetwork-tracking) of our docs.

## April 2022[​**](#april-2022 "Copy to clipboard")

### Rename of "Snap Audience Match" (or "SAM") to "Customer List"[​**](#rename-of-snap-audience-match-or-sam-to-customer-list "Copy to clipboard")

We found that the term "Snap Audience Match" (or its acronym, "SAM") was not intuitive for most advertisers. To help advertisers better understand what the feature does at a glance, we renamed this to "Customer List".

## August/October 2021[​**](#augustoctober-2021 "Copy to clipboard")

### Ad Squad endpoint update[​**](#ad-squad-endpoint-update "Copy to clipboard")

We are introducing an important behavior change to Ad Squad endpoint and the targeting entity in it. This is behavior change only affects targeting specs that have 500 or more GEO targeting criteria (country, region\_id, postal\_code). If you do not use more than 500 GEO targeting criteria in a single ad squad, you may ignore this change.

The complete changes are listed in the Targeting section for [greater than 500 targeting rows](/marketing-api/Ads-API/targeting.md#targeting-specs---greater-than-500-rows)

**Timeline** The changes listed below are already available for testing under a query parameter - targeting\_spec\_response\_scope=AD\_SQUAD\_ONLY.

The changes will become default without the query parameter starting the **6th of January**. On this date the old behavior will be deprecated.

**Changes** Any Ad Squad that contains more than 500 targeting criteria will have its targeting specifications broken out into a separate sub resource called targeting\_specs and will be replaced by a property called separated\_types. Any further updates or reads to the targeting spec will need to be performed on the new targeting\_spec sub resource and not in the Ad Squad resource.

Please note that before the deprecation date, you can use the below query parameter to test and build against the changes. targeting\_spec\_response\_scope=AD\_SQUAD\_ONLY

### Pagination[​**](#pagination-1 "Copy to clipboard")

To reduce latencies and improve reliability we are now introducing a default pagination size to all of our endpoints that support pagination. Currently we support pagination for [Marketing API endpoints](/marketing-api/Ads-API/api-patterns.md#pagination) that can request large amounts of data, but we do not enforce any default limit.

* On the 27th of November all Marketing API endpoints that support pagination will be paginated and will have a default limit of 1000 rows even if you did not specify any pagintion parameters.
* By the 27th of November you must support the pagination features supported by the API to continue consuming the API without any disruptions.
* The limit parameter can still be passed to the API and can be used to specify a limit lower than 1000.

## May 2021[​**](#may-2021 "Copy to clipboard")

### Deprecation of Story Ad Position Reach Metrics[​**](#deprecation-of-story-ad-position-reach-metrics "Copy to clipboard")

On the 23 August 2021 We are deprecating the Story Ad specific metrics `position_uniques` and `position_frequency`, the deprecation date will be 90 days after the announcement date.

Deprecation of `position_uniques` and `position_frequency`

Announcement date: 25 May 2021<br />Deprecation date: 23 August 2021

The parameters `position_uniques` and `position_frequency` as described in the [measurement section](/marketing-api/Ads-API/measurement.md) will be deprecated.

## April 2021[​**](#april-2021 "Copy to clipboard")

### Measurement And Reporting[​**](#measurement-and-reporting "Copy to clipboard")

As part of the changes made by Apple for their ATT (Apple Transparent Tracking) rollout, we will be making changes to our attribution. These changes will be reflected in our reporting API. There will be no changes to the existing API interface and so this is not a strict breaking change. However, API developers will need to update their implementation to account for the changes listed in the [measurement section](/marketing-api/Ads-API/measurement.md#apple-transparent-tracking-att-reporting) of the docs as there will be a regression in the API functionality.
