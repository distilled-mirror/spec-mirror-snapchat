# Profile Asset Management

An important aspect of working with creators and businesses involves asset management. We will go over the different types of assets and the actions that can be performed on them.

## Media[​**](#media "Copy to clipboard")

Media is owned by the public profile and can be used to post stories and spotlights.

Uploading a media involves these steps:

1. Encrypt the media file to be used for media upload
2. If the file is larger than 32MB then split it into smaller chunks
3. Create a container media object using the Create Media API.
4. Use the media\_id returned from the above API to upload a media file using the multipart upload API. **Note** : If the media is being created for story posting then the uploaded file should adhere to the constraints listed in the story posting section.

### Encrypt and split file[​**](#encrypt-and-split-file "Copy to clipboard")

1. First encrypt the file as shown in the sample

```
# generate random key of 32 bytes
$ key=`openssl rand -hex 32`
# generate random iv of 16 bytes
$ iv=`openssl rand -hex 16`
# encrypt the media file using the generated key and iv
$ openssl enc -aes-256-cbc -nosalt -e \
       -in video.mp4 -out video.enc.mp4 \
       -K $key -iv $iv
```

2. If your file is larger than 32 MB, split the file into chunks

```
split -b 32m video.mp4 video.mp4
```

### Create Media[​**](#create-media "Copy to clipboard")

A media object is a container for a single video or image which can later be used for story posting. The media object is owned by the public profile. A media object stays active for 24 hours after creation and can be used for story posting until then.

To create the Media container, first base64 encode the encryption Key and IV used in the previous step and then make the API call to the media upload endpoint.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/media
```

**Parameters**

| Field name | Required | Description                                                                 | Possible Values |
| ---------- | -------- | --------------------------------------------------------------------------- | --------------- |
| type       | R        | Type of media.                                                              | VIDEO, IMAGE    |
| name       | R        | Human readable name for the media                                           |                 |
| key        | R        | 32 byte key with which the media is encrypted. Should be base64 encoded.    |                 |
| iv         | R        | 16 byte Initial vector used to encrypt the media. Should be base64 encoded. |                 |

**HTTP Response**

| Name             | Description                                         | Possible Values |
| ---------------- | --------------------------------------------------- | --------------- |
| request\_id      | A UUID to identify this request.                    |                 |
| request\_status  |                                                     | SUCCESS / ERROR |
| media\_id        | Media id which can be used for uploading the media. |                 |
| debug\_message   | A debug message to help debug if there is an error  |                 |
| display\_message | Display message if there is an error.               |                 |
| error\_code      | Error code if there is an error                     |                 |

**Example**

Provide the base64 encoding of the key and iv which was used to encrypt the file in this request.

To encode the key and iv to base64 this can be used :

```
# encode the 32 byte hexadecimal key to base64
$ key64=`echo $key | xxd -r -p | base64`
# encode the 16 byte hexadecimal iv to base64
$ iv64=`echo $iv | xxd -r -p | base64`


curl --request POST 'https://businessapi.snapchat.com/v1/public_profiles/62d2298b-925b-4953-9cb0-b3a492d51d0c/media'\
    --header 'Authorization: Bearer <ACCESS_TOKEN>'\
    --data-raw "{ \"type\":\"VIDEO\", \"name\":\"my-video\", \"key\":\"${key64}\", \"iv\": \"${iv64}\" }"
```

**Response**

```
{
  "request_id": "ecfe244d-0b1b-4787-9919-4ee7dd275a0a",
  "request_status": "SUCCESS",
  "media_id": "abed133c-0b1b-3676-8808-3dd6cc164909",
  "add_path": "/us/v1/public_profiles/62d2298b-925b-4953-9cb0-b3a492d51d0c/media/abed133c-0b1b-3676-8808-3dd6cc164909/multipart-upload",
  "finalize_path": "/us/v1/public_profiles/62d2298b-925b-4953-9cb0-b3a492d51d0c/media/abed133c-0b1b-3676-8808-3dd6cc164909/multipart-upload"
}
```

### Multipart Upload[​**](#multipart-upload "Copy to clipboard")

After a media object has been created, use the add\_path url provided in the response to upload the media file.

* If the file is larger than 32 MB, first split it into chunks of upto 32 MB.
* A file of upto 1 GB can be uploaded through the multipart upload API.
* Use the add\_path and ADD action to upload a file chunk. Multiple chunks can be uploaded in parallel.
* Once all chunks have been uploaded, use the finalize\_path and the FINALIZE action to indicate the file has been completely uploaded.

*Note*: If the file is being uploaded for story posting then it should adhere to the constraints listed in the story posting section.

**HTTP Request - ADD**

POST

```
https://businessapi.snapchat.com/{add_path}
```

**Parameters**

| Field name   | Required | Description                                      | Possible Values        |
| ------------ | -------- | ------------------------------------------------ | ---------------------- |
| action       | R        |                                                  | ADD                    |
| file         | R        | The file part to upload                          |                        |
| part\_number | R        | File part number, used during reassembly of file | Can be between 1 to 35 |

**HTTP Request - FINALIZE**

POST

```
https://businessapi.snapchat.com/{finalize_path}
```

**Parameters**

| Field name | Required | Description | Possible Values |
| ---------- | -------- | ----------- | --------------- |
| action     |          |             | FINALIZE        |

**HTTP Response ADD & FINALIZE**

| Name             | Description                                        | Possible Values |
| ---------------- | -------------------------------------------------- | --------------- |
| request\_id      | A UUID to identify this request.                   |                 |
| request\_status  |                                                    | SUCCESS / ERROR |
| debug\_message   | A debug message to help debug if there is an error |                 |
| display\_message | Display message if there is an error.              |                 |
| error\_code      | Error code if there is an error                    |                 |

**Example for ADD**

```
curl --request POST 'https://businessapi.snapchat.com/us/v1/public_profiles/62d2298b-925b-4953-9cb0-b3a492d51d0c/media/123c1688-3725-452e-ade2-d89645cd2486/multipart-upload' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--header 'Content-Type: multipart/form-data' \
--form 'action="ADD"' \
--form 'file=@"video.enc.mp4aa"' \
--form 'part_number="1"'


{
  "request_id": "47ed85dd-0ca7-449e-94a0-d48486fcc56e",
  "request_status": "SUCCESS",
}


curl --request POST 'https://businessapi.snapchat.com/us/v1/public_profiles/62d2298b-925b-4953-9cb0-b3a492d51d0c/media/123c1688-3725-452e-ade2-d89645cd2486/multipart-upload' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--header 'Content-Type: multipart/form-data' \
--form 'action="ADD"' \
--form 'file=@"video.enc.mp4ab"' \
--form 'part_number="2"'
```

**Response**

```
{
  "request_id": "47ed85dd-0ca7-449e-94a0-d48486fcc56e",
  "request_status": "SUCCESS"
}
```

**Example for FINALIZE**

```
curl --request POST 'https://businessapi.snapchat.com/us/v1/public_profiles/62d2298b-925b-4953-9cb0-b3a492d51d0c/media/123c1688-3725-452e-ade2-d89645cd2486/multipart-upload' \
--header 'Content-Type: multipart/form-data' \
--form 'action="FINALIZE"' \
--header 'Authorization: Bearer <ACCESS_TOKEN>'
```

**Response**

```
{
  "request_id": "ef9f6253-0c07-4c1d-8779-de4281bde83a",
  "request_status": "SUCCESS"
}
```

## Stories[​**](#stories "Copy to clipboard")

Stories can be retrieved in batch, by profile ID. Snaps contained in stories can be retrieved by the Story ID.

### Get Stories by Profile ID[​**](#get-stories-by-profile-id "Copy to clipboard")

This endpoint retrieves all Stories for a given profile.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories
```

**Parameters**

| Parameter   | Required | Description                                                                | Possible Values                |
| ----------- | -------- | -------------------------------------------------------------------------- | ------------------------------ |
| profile\_id | Yes      | the profile id in the url path                                             | UUID                           |
| limit       | No       | Pagination limit size of returned stories. If not specified, default is 10 | Integers that is bigger than 0 |
| cursor      | No       | Pagination encoded cursor for next page of stories. Default is empty       |                                |

**HTTP Response**

| Field            | Description                                                       | Possible Values                |
| ---------------- | ----------------------------------------------------------------- | ------------------------------ |
| request\_id      | UUID of the request                                               | UUID                           |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL          |
| stories          | List of sub responses which contains Stories                      | Refer to the Story table below |
| paging           | Next page information if exists                                   |                                |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                |
| display\_message | Display information string if request\_status is ERROR or Partial |                                |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                |

**Stories**

| Field                       | Description                                                     | Possible Values       |
| --------------------------- | --------------------------------------------------------------- | --------------------- |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL |
| story                       | Story metadata object                                           |                       |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                       |

**Story**

| Field          | Description                                   | Possible Values |
| -------------- | --------------------------------------------- | --------------- |
| id             | UUID of the story                             |                 |
| profile\_id    | UUID of the profile the story belongs to      |                 |
| thumbnail\_url | Unencrypted thumbnail url to render the story |                 |
| created\_at    | Creation timestamp                            |                 |
| ended\_at      | Ended timestamp                               |                 |
| type           | Story type                                    | PUBLIC\_STORY   |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories?limit=10&cursor=xxxx"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "0efe011f-4f91-409b-8329-987d29769c40",
  "request_status": "SUCCESS",
  "stories": [
    {
      "sub_request_status": "SUCCESS",
      "story": {
        "id": "1ea5a405-85b7-40f0-bcc5-148a29d142c2",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "thumbnail_url": "https://cf-st.sc-cdn.net/d/nOyACxG8CUS7VOKjUqSL1.410.IRZXSOY?uc=12",
        "created_at": "2021-03-05T02:33:39.240Z",
        "type": "PUBLIC_STORY",
        "ended_at": "2021-03-05T12:37:00.210Z"
      }
    }
  ],
  "paging": {
    "next_page_id": "ImV5SlFjbTltYVd4bFNVUWlPaUkzTm1SaE5EazBZaTAzTm1KakxUUmlZbUl0WW1JeU55MWpOV0UyTm1aaU1HUXhZV0lpTENKSWFXZG9iR2xuYUhSSlJDSTZJakZsWVRWaE5EQTFMVGcxWWpjdE5EQm1NQzFpWTJNMUxURTBPR0V5T1dReE5ESmpNaUlzSWs5eVpHVnlhVzVuSWpveE5qRTBPVEV4TmpFNU1qUXdMQ0pUYjNWeVkyVlBjbVJsY21sdVp5STZJaUo5Ig",
    "next_link": "https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/stories%3Flimit=1?limit=1&cursor=ImV5SlFjbTltYVd4bFNVUWlPaUkzTm1SaE5EazBZaTAzTm1KakxUUmlZbUl0WW1JeU55MWpOV0UyTm1aaU1HUXhZV0lpTENKSWFXZG9iR2xuYUhSSlJDSTZJakZsWVRWaE5EQTFMVGcxWWpjdE5EQm1NQzFpWTJNMUxURTBPR0V5T1dReE5ESmpNaUlzSWs5eVpHVnlhVzVuSWpveE5qRTBPVEV4TmpFNU1qUXdMQ0pUYjNWeVkyVlBjbVJsY21sdVp5STZJaUo5Ig"
  }
}
```

### Get Snaps by Story ID[​**](#get-snaps-by-story-id "Copy to clipboard")

This endpoint retrieves Snaps by the Story ID.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories/{story_id}/snaps
```

We strongly advise including the storyʼs `created_at` and `ended_at` timestamps in the request. The story timestamps can be found in the *[Get Stories by Profile ID](#get-stories-by-profile-id)* endpoint.

Without the timestamps, the request may timeout.

**Parameters**

| Parameter   | Required | Description                                                              | Possible Values                                                         |
| ----------- | -------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| profile\_id | Yes      | the profile id in the url path                                           | UUID                                                                    |
| story\_id   | Yes      | the story id in the url path                                             | UUID                                                                    |
| limit       | No       | Pagination limit size of returned snaps. If not specified, default is 10 | Integer that is bigger than 0                                           |
| cursor      | No       | Pagination encoded cursor for next page of snaps. Default is empty       |                                                                         |
| created\_at | No       | Created timestamp of the story                                           | Format of UTC like 2021-03-05T02:33:39.240Z                             |
| ended\_at   | No       | Ended timestamp of the story                                             | ended\_at should be within 24hr range of PST if created\_at is provided |

**HTTP Response**

| Field            | Description                                                       | Possible Values                |
| ---------------- | ----------------------------------------------------------------- | ------------------------------ |
| request\_id      | UUID of the request                                               | UUID                           |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL          |
| snaps            | List of sub responses which contains Snaps                        | Refer to the Snaps table below |
| paging           | Next page information if exists                                   |                                |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                |
| display\_message | Display information string if request\_status is ERROR or Partial |                                |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                |

**Snaps**

| Field                       | Description                                                     | Possible Values       |
| --------------------------- | --------------------------------------------------------------- | --------------------- |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL |
| snap                        | Snap metadata object                                            |                       |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                       |

**Snap**

| Field           | Description                                                           | Possible Values |
| --------------- | --------------------------------------------------------------------- | --------------- |
| id              | Unique id of the snap                                                 |                 |
| story\_id       | UUID of the story the snap belongs to                                 |                 |
| media\_metadata | Unencrypted thumbnail url to render the snaps                         |                 |
| created\_at     | Creation timestamp                                                    |                 |
| caption         | Comma separated captions on story. Contains all hashtags and mentions |                 |
| ml\_tags        | Machine Learning generated tags on creator content e.g. brand names   |                 |
| link            | URL attached to the individual Snap                                   |                 |

**Media Metadata**

| Field          | Description                           | Possible Values                       |
| -------------- | ------------------------------------- | ------------------------------------- |
| media\_type    | Media type                            | MEDIA\_TYPE\_IMAGE MEDIA\_TYPE\_VIDEO |
| media\_url     | Unencrypted media downloadable url    |                                       |
| thumbnail\_url | Unencrypted thumbnail url of the snap |                                       |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories/{id}/snaps?limit=10&cursor=xxxx"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "937e5df1-1db9-477c-8fb4-14ed043e9f44",
  "request_status": "SUCCESS",
  "snaps": [
    {
      "sub_request_status": "SUCCESS",
      "snap": {
        "id": "4i3kH1nyTcOe9Mww1VgV3wAAgIDQZpWjQNxJ-AXrGLQFTAXrGLP78_____w",
        "story_id": "1a24e9dc-dfd2-5e00-871c-9c76ce2b4ac1",
        "media_metadata": {
          "media_type": "MEDIA_TYPE_VIDEO",
          "media_url": "https://cf-st.sc-cdn.net/d/8Yb8LJ5TWb2yVMSTuF6dg.10.IRZXSOY?mo=GloaChoAGgBIAlAwYAGiATQIChIeChwgAUoYChMmBQUIBQUFBQUFBgUFBAUEBQQFEPQDIhAKAzIBBBIAKgdJUlpYU09ZogEUCAEiEAoOMgEBOgEEQgYI5q7dhwY%3D&uc=48",
          "thumbnail_url": "https://s.sc-cdn.net/indef/XwzrXTb45Xf1MCogDC6GI8cYmmv-yKC_b889fj30vFE=/default/thumb/thumb.jpg"
        },
        "created_at": "2021-07-20T23:07:55.516Z",
        "caption": "Caption for this story",
        "ml_tags": [
          "blue lighting",
          "turquoise",
          "fabric",
          "lighting effects",
          "wet",
          "colorful lights",
          "water",
          "bottle",
          "gemstones"
        ]
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "snap": {
        "id": "4i3kH1nyTcOe9Mww1VgV3wAAg8_ITAOOBJ-7bAXrGLSyMAXrGLSrY_____w",
        "story_id": "1a24e9dc-dfd2-5e00-871c-9c76ce2b4ac1",
        "media_metadata": {
          "media_type": "MEDIA_TYPE_IMAGE",
          "media_url": "https://cf-st.sc-cdn.net/d/bxp6AbXJcodM0bmJAPEGC.400.IRZXSOY?mo=GjsaChoAGgBIAlAwYAGiARUIkAMiEAoDMgEEEgAqB0lSWlhTT1miARQIASIQCg4yAQE6AQRCBgjyrt2HBg%3D%3D&uc=48",
          "thumbnail_url": "https://s.sc-cdn.net/indef/wzfqb3GkwDA9Hj9EEWujDQon_2TOw-y7471O39dp3BE=/default/thumb/thumb.jpg"
        },
        "created_at": "2021-07-20T23:08:06.744Z",
        "link": "https://www.example.com/badgers"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "snap": {
        "id": "4i3kH1nyTcOe9Mww1VgV3wAAgxRO5v_LdV6foAXrGLVExAXrGLU-I_____w",
        "story_id": "1a24e9dc-dfd2-5e00-871c-9c76ce2b4ac1",
        "media_metadata": {
          "media_type": "MEDIA_TYPE_IMAGE",
          "media_url": "https://cf-st.sc-cdn.net/d/j0qgaSLgErr86W9f6Nivh.400.IRZXSOY?mo=GjsaChoAGgBIAlAwYAGiARUIkAMiEAoDMgEEEgAqB0lSWlhTT1miARQIASIQCg4yAQE6AQRCBgj7rt2HBg%3D%3D&uc=48",
          "thumbnail_url": "https://s.sc-cdn.net/indef/8Rc1_E1wtn72dttx3Vq9zl18OJp3zZG2QH4kAYPTB4Y=/default/thumb/thumb.jpg"
        },
        "created_at": "2021-07-20T23:08:16.136Z"
      }
    },
    {
      "sub_request_status": "SUCCESS",
      "snap": {
        "id": "4i3kH1nyTcOe9Mww1VgV3wAAg1h1_n7DpfQC8AXrGLXPVAXrGLXJX_____w",
        "story_id": "1a24e9dc-dfd2-5e00-871c-9c76ce2b4ac1",
        "media_metadata": {
          "media_type": "MEDIA_TYPE_IMAGE",
          "media_url": "https://cf-st.sc-cdn.net/d/lyYXBnkuoOkop7BcrbLmp.400.IRZXSOY?mo=GjsaChoAGgBIAlAwYAGiARUIkAMiEAoDMgEEEgAqB0lSWlhTT1miARQIASIQCg4yAQE6AQRCBgiEr92HBg%3D%3D&uc=48",
          "thumbnail_url": "https://s.sc-cdn.net/indef/T3SU3jGhb1MrOakUZkdEBlZZXIASkQSvgM19EF4i4Y4=/default/thumb/thumb.jpg"
        },
        "created_at": "2021-07-20T23:08:25.047Z"
      }
    }
  ],
  "paging": {}
}
```

Show more▼

### Post Story to Public Profile[​**](#post-story-to-public-profile "Copy to clipboard")

Story posting involves the following steps :

* *Step 1* : Create a media object (see create mediadocumentation)
* *Step 2* : Upload video or image file (see multipart upload documentation)
* *Step 3* : Use this story posting API to post the media as a story to a public profile.

**Constraints**

The media being used for story posting must adhere to the following constraints:

* Video should be in .mp4 format
* Video Duration : 5-300 seconds. A long video is posted as several Snaps
* Any video resolution and aspect ratio. With `link` or `captions`, the video must be vertical 9:16; see [Media for link stickers and captions](#media-for-link-stickers-and-captions)
* The media object must be used within 24 hours of creation. Media objects expire 24 hours after they are created. If a long video's media object has expired, the post is rejected with the `MEDIA_EXPIRED` error code. If this happens, create a new media object, upload the file again, and retry the post with the new `media_id`.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/stories
```

**Parameters**

| Field name               | Required | Description                                                                                                                                                                                                                                                                       | Possible Values                                    |
| ------------------------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| media\_id                | R        | ID of the meda which is to be used for story posting                                                                                                                                                                                                                              |                                                    |
| customized\_ttl          | O        | How long the posted snap stays on the story, as an object with a single `ttl` field, e.g. `{"ttl": "THREE_DAYS"}`. If omitted, the snap stays on the story for the default 24 hours.                                                                                              | `ttl`: ONE\_DAY, TWO\_DAYS, THREE\_DAYS, ONE\_WEEK |
| link                     | O        | A URL to attach to every Snap the request posts. A video long enough to be posted as more than one Snap gets the link on each Snap. Must be a full `http://` or `https://` URL, the same rules as the Spotlight `link`. Any caller who can post to the profile can attach a link. |                                                    |
| link\_sticker\_placement | O        | Where the center of the [link sticker](#link-sticker) sits on the Snap, e.g. `{"center_x": 0.5, "center_y": 0.3}`. Requires `link`. If omitted, the sticker is placed at the center of the Snap.                                                                                  | Refer to the Link Sticker Placement table below    |
| link\_sticker\_text      | O        | Text shown on the [link sticker](#link-sticker), e.g. `Shop the drop`. Requires `link`. If omitted, the sticker shows the linked page's title. Up to 40 characters on one line; Latin, Greek or Cyrillic letters, digits and punctuation (no emoji).                              |                                                    |
| captions                 | O        | A [caption](#caption) drawn on every Snap the request posts, e.g. `[{"text": "Spring drop is live", "center_y": 0.25}]`. The list holds one caption.                                                                                                                              | Refer to the Caption table below                   |

**Link Sticker Placement**

| Field     | Description                                                                           | Possible Values |
| --------- | ------------------------------------------------------------------------------------- | --------------- |
| center\_x | Horizontal position of the sticker's center, as a fraction of the width from the left | 0 to 1          |
| center\_y | Vertical position of the sticker's center, as a fraction of the height from the top   | 0 to 1          |

**Caption**

| Field     | Description                                                                                                                                            | Possible Values     |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------- |
| text      | The caption text, on one line. Latin, Greek or Cyrillic letters, digits and punctuation (no emoji)                                                     | 1 to 250 characters |
| center\_y | Optional. Vertical position of the caption bar's center, as a fraction of the height from the top. If omitted, the bar sits two thirds of the way down | 0 to 1              |

**HTTP Response**

| Name             | Description                                        | Possible Values                             |
| ---------------- | -------------------------------------------------- | ------------------------------------------- |
| request\_id      | A UUID to identify this request.                   |                                             |
| request\_status  |                                                    | SUCCESS / ERROR                             |
| debug\_message   | A debug message to help debug if there is an error |                                             |
| display\_message | Display message if there is an error.              |                                             |
| error\_code      | Error code if there is an error                    | Refer to the Common error codes table below |

Common error codes:

| Error code                                            | Meaning                                                                                                                                                                                                                 | Resolution                                                                                            |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| MEDIA\_EXPIRED                                        | The referenced media object was created more than 24 hours ago and its uploaded content has expired, so it can no longer be posted. Checked for long videos, which are posted as several Snaps.                         | Create a new media object, upload the file again, and retry the post.                                 |
| MEDIA\_POSTING\_ALREADY\_IN\_PROGRESS                 | A post of the referenced media object is already in progress for this profile. A duplicate request for the same media and profile is rejected while the original post is being processed.                               | Do not retry the duplicate request — the original post will complete on its own.                      |
| VALIDATION\_ERROR\_INVALID\_LINK                      | `link` is not a full `http://` or `https://` URL. Nothing is posted for the request.                                                                                                                                    | Send a full `http://` or `https://` URL, or omit `link`, and retry the post.                          |
| VALIDATION\_ERROR\_LINK\_NOT\_ACCEPTED                | Snapchat didn't accept the `link`, for example because the page is known to be unsafe or spam, or the link couldn't be checked. Nothing is posted for the request.                                                      | Use a different link, or omit `link`. If you think the link is safe, retry later.                     |
| VALIDATION\_ERROR\_LINK\_STICKER\_REQUIRES\_LINK      | `link_sticker_placement` or `link_sticker_text` was sent without `link`. Nothing is posted for the request.                                                                                                             | Send `link`, or omit `link_sticker_placement` and `link_sticker_text`.                                |
| VALIDATION\_ERROR\_INVALID\_LINK\_STICKER\_PLACEMENT  | `center_x` or `center_y` is outside 0 to 1, or the link sticker doesn't fit on the Snap at that spot. Nothing is posted for the request.                                                                                | Move the center toward 0.5, or send a shorter `link_sticker_text`, and retry the post.                |
| VALIDATION\_ERROR\_LINK\_STICKER\_REQUIRES\_OVERLAY   | The request included `link_sticker_placement` or `link_sticker_text`, but link stickers aren't available to it. Nothing is posted for the request.                                                                      | Omit `link_sticker_placement` and `link_sticker_text`, or contact your Snap partner manager.          |
| VALIDATION\_ERROR\_OVERLAY\_REQUIRES\_VERTICAL\_VIDEO | The request included `link` or `captions`, and the video isn't 9:16 or 16:9. See [Media for link stickers and captions](#media-for-link-stickers-and-captions). Nothing is posted for the request.                      | Post a vertical 9:16 video, or omit `link` and `captions`.                                            |
| VALIDATION\_ERROR\_INVALID\_LINK\_STICKER\_TEXT       | `link_sticker_text` is longer than 40 characters, has a line break, or has characters the sticker can't show, such as emoji. Nothing is posted for the request.                                                         | Use up to 40 characters on one line, with Latin, Greek or Cyrillic letters, digits and punctuation.   |
| VALIDATION\_ERROR\_CAPTIONS\_NOT\_ALLOWED             | The request included `captions`, but captions aren't available to it. Nothing is posted for the request.                                                                                                                | Omit `captions`, or contact your Snap partner manager.                                                |
| VALIDATION\_ERROR\_INVALID\_CAPTION                   | `captions` has more than one caption; `text` is empty, longer than 250 characters or has a line break; or `center_y` is outside 0 to 1 or puts part of the caption bar off the Snap. Nothing is posted for the request. | Send one caption of 1 to 250 characters on one line, and move `center_y` away from the top or bottom. |
| VALIDATION\_ERROR\_CAPTION\_UNSUPPORTED\_CHARACTERS   | The caption `text` has characters the caption can't show, such as emoji. Nothing is posted for the request.                                                                                                             | Use Latin, Greek or Cyrillic letters, digits and punctuation.                                         |

**Example**

```
curl -X POST  \
  -d '{"media_id": "123c1688-3725-452e-ade2-d89645cd2486", "link": "https://www.example.com/happyhoneybears"}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
 https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/stories
```

**Response**

```
{
  "request_id": "5007083c-cef7-4638-bea7-1b8a6d5b7281",
  "request_status": "SUCCESS"
}
```

#### Link sticker[​**](#link-sticker "Copy to clipboard")

Apps that call the API with an OAuth access token can post link stickers.

* Every Snap posted with a `link` gets a link sticker. Tapping the sticker opens the link.
* The sticker shows `link_sticker_text`. Without it, the sticker shows the linked page's title, or the link's domain (e.g. `example.com`) if the page has no title.
* Snapchat sets the sticker's size from its text. Long text wraps to two lines, then ends with "…".
* The whole sticker must fit on the Snap. A center close to an edge is rejected with `VALIDATION_ERROR_INVALID_LINK_STICKER_PLACEMENT`.
* Longer text makes a wider sticker. With a long page title, a center near a side (e.g. `center_x` 0.2 or 0.8) may not fit; send a shorter `link_sticker_text`, or move the center toward 0.5.
* A video posted as several Snaps gets the sticker on each Snap. Scheduled posts get the sticker when they go live.

**Example with a link sticker**

```
curl -X POST  \
  -d '{"media_id": "123c1688-3725-452e-ade2-d89645cd2486", "link": "https://www.example.com/happyhoneybears", "link_sticker_placement": {"center_x": 0.5, "center_y": 0.3}}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
 https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/stories
```

#### Caption[​**](#caption "Copy to clipboard")

Apps that call the API with an OAuth access token can post captions.

* A caption is white text on a translucent black bar across the full width of the Snap.
* Snapchat sets the text size. Longer text wraps onto more lines, and the bar grows taller.
* The whole bar must fit on the Snap. A `center_y` close to the top or bottom is rejected with `VALIDATION_ERROR_INVALID_CAPTION`. A longer caption needs more room.
* A Snap can have one caption. If it also has a link sticker, the sticker is shown on top of the caption.
* The caption text is also saved as the Snap's caption, and is returned in the `caption` field when you read the Snap.
* A video posted as several Snaps gets the caption on each Snap. Scheduled posts get the caption when they go live.

**Example with a caption**

```
curl -X POST  \
  -d '{"media_id": "123c1688-3725-452e-ade2-d89645cd2486", "captions": [{"text": "Spring drop is live", "center_y": 0.25}]}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
 https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/stories
```

#### Media for link stickers and captions[​**](#media-for-link-stickers-and-captions "Copy to clipboard")

* Videos must be vertical 9:16. Other shapes are rejected with `VALIDATION_ERROR_OVERLAY_REQUIRES_VERTICAL_VIDEO`.
* 16:9 videos are accepted, because phones often store vertical video as 16:9 with a rotation. On a truly landscape video, the sticker or caption is stretched across it, so post landscape video without `link` or `captions`.
* Photos of any shape are accepted. A photo that isn't 9:16 is letterboxed to 9:16 on black, as the Snapchat apps show it, so the sticker and caption land where they were placed.
* Photos can be at most 4320px wide and 7680px tall. Larger photos are rejected with `MEDIA_INVALID`.

## Saved Stories[​**](#saved-stories "Copy to clipboard")

Saved Stories can be retrieved in batch, by profile ID. Snaps contained in the saved stories can be retrieved by the Saved Story ID.

### Get Saved Stories by Profile ID[​**](#get-saved-stories-by-profile-id "Copy to clipboard")

This endpoint retrieves all Saved Stories for a given profile.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories
```

**Parameters**

| Parameter   | Required | Default | Description                                                                                                                                                                                                                                                                                                          | Possible Values                |
| ----------- | -------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| profile\_id | R        |         | The profile id in the url path                                                                                                                                                                                                                                                                                       | UUID                           |
| visibility  | O        | ALL     | Profile owners can choose to save some stories to their profile that do not become visible on the profile. For example, when creating a Spotlight they may save a copy of the Spotlight as a saved story. Setting this parameter to VISIBLE\_ON\_PROFILE only returns saved stories that are visible on the profile. | ALL, VISIBLE\_ON\_PROFILE      |
| limit       | O        |         | Pagination limit size of returned saved stories. If not specified, default is 10                                                                                                                                                                                                                                     | Integers that is bigger than 0 |
| cursor      | O        |         | Pagination encoded cursor for next page of saved stories. Default is empty                                                                                                                                                                                                                                           |                                |

**HTTP Response**

| Field            | Description                                                       | Possible Values                      |
| ---------------- | ----------------------------------------------------------------- | ------------------------------------ |
| request\_id      | UUID of the request                                               | UUID                                 |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL                |
| saved\_stories   | List of sub responses which contains Saved Stories                | Refer to the Saved Story table below |
| paging           | Next page information if exists                                   |                                      |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                      |
| display\_message | Display information string if request\_status is ERROR or Partial |                                      |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                      |

**Saved Stories**

| Field                       | Description                                                     | Possible Values       |
| --------------------------- | --------------------------------------------------------------- | --------------------- |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL |
| saved\_story                | Story metadata object                                           |                       |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                       |

**Story**

| Field          | Description                                    | Is Public | Possible Values                                                         |
| -------------- | ---------------------------------------------- | --------- | ----------------------------------------------------------------------- |
| id             | UUID of the saved story                        | Y         |                                                                         |
| profile\_id    | UUID of the profile the saved story belongs to | Y         |                                                                         |
| thumbnail\_url | Unencrypted thumbnail url to render the story  | Y         |                                                                         |
| title          | Title of the saved story                       | Y         |                                                                         |
| created\_at    | Creation timestamp                             | Y         |                                                                         |
| type           | Story type                                     |           | SAVED\_STORY                                                            |
| updated\_at    | Last updated timestamp                         |           | By default, it will be the same as created\_at timestamp if not updated |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories?limit=10&cursor=xxxx"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "0efe011f-4f91-409b-8329-987d29769c40",
  "request_status": "SUCCESS",
  "saved_stories": [
    {
      "sub_request_status": "SUCCESS",
      "saved_story": {
        "id": "1ea5a405-85b7-40f0-bcc5-148a29d142c2",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "thumbnail_url": "https://cf-st.sc-cdn.net/d/nOyACxG8CUS7VOKjUqSL1.410.IRZXSOY?uc=12",
        "created_at": "2021-03-05T02:33:39.240Z",
        "type": "SAVED_STORY"
      }
    }
  ],
  "paging": {
    "next_page_id": "ImV5SlFjbTltYVd4bFNVUWlPaUkzTm1SaE5EazBZaTAzTm1KakxUUmlZbUl0WW1JeU55MWpOV0UyTm1aaU1HUXhZV0lpTENKSWFXZG9iR2xuYUhSSlJDSTZJakZsWVRWaE5EQTFMVGcxWWpjdE5EQm1NQzFpWTJNMUxURTBPR0V5T1dReE5ESmpNaUlzSWs5eVpHVnlhVzVuSWpveE5qRTBPVEV4TmpFNU1qUXdMQ0pUYjNWeVkyVlBjbVJsY21sdVp5STZJaUo5Ig",
    "next_link": "https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/saved_stories%3Flimit=1?limit=1&cursor=ImV5SlFjbTltYVd4bFNVUWlPaUkzTm1SaE5EazBZaTAzTm1KakxUUmlZbUl0WW1JeU55MWpOV0UyTm1aaU1HUXhZV0lpTENKSWFXZG9iR2xuYUhSSlJDSTZJakZsWVRWaE5EQTFMVGcxWWpjdE5EQm1NQzFpWTJNMUxURTBPR0V5T1dReE5ESmpNaUlzSWs5eVpHVnlhVzVuSWpveE5qRTBPVEV4TmpFNU1qUXdMQ0pUYjNWeVkyVlBjbVJsY21sdVp5STZJaUo5Ig"
  }
}
```

### Get Snaps by Saved Story ID[​**](#get-snaps-by-saved-story-id "Copy to clipboard")

This endpoint retrieves a Snaps by the Saved Story ID.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories/{id}/snaps
```

**Parameters**

| Parameter   | Required | Description                                                              | Possible Values                |
| ----------- | -------- | ------------------------------------------------------------------------ | ------------------------------ |
| profile\_id | Yes      | the profile id in the url path                                           | UUID                           |
| limit       | No       | Pagination limit size of returned snaps. If not specified, default is 10 | Integers that is bigger than 0 |
| cursor      | No       | Pagination encoded cursor for next page of snaps. Default is empty       |                                |

**HTTP Response**

| Field            | Description                                                       | Possible Values                |
| ---------------- | ----------------------------------------------------------------- | ------------------------------ |
| request\_id      | UUID of the request                                               | UUID                           |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL          |
| snaps            | List of sub responses which contains Snaps                        | Refer to the Snaps table below |
| paging           | Next page information if exists                                   |                                |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                |
| display\_message | Display information string if request\_status is ERROR or Partial |                                |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                |

**Snaps**

| Field                       | Description                                                     | Possible Values       |
| --------------------------- | --------------------------------------------------------------- | --------------------- |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL |
| snap                        | Snap metadata object                                            |                       |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                       |

**Snap**

| Field           | Description                                                       | Possible Values |
| --------------- | ----------------------------------------------------------------- | --------------- |
| id              | Unique id of the snap                                             |                 |
| story\_id       | UUID of the story the snap belongs to                             |                 |
| media\_metadata | Unencrypted thumbnail url to render the snaps                     |                 |
| created\_at     | Creation timestamp                                                |                 |
| title           | Title of the snap                                                 |                 |
| caption         | Concatenated text created from original overlay text of the story |                 |
| link            | URL attached to the individual Snap                               |                 |

**Media Metadata**

| Field          | Description                           | Possible Values                       |
| -------------- | ------------------------------------- | ------------------------------------- |
| media\_type    | Media type                            | MEDIA\_TYPE\_IMAGE MEDIA\_TYPE\_VIDEO |
| media\_url     | Unencrypted media downloadable url    |                                       |
| thumbnail\_url | Unencrypted thumbnail url of the snap |                                       |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories/{id}/snaps?limit=10&cursor=xxxx"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "0efe011f-4f91-409b-8329-987d29769c40",
  "request_status": "SUCCESS",
  "saved_stories": [
    {
      "sub_request_status": "SUCCESS",
      "saved_story": {
        "id": "1ea5a405-85b7-40f0-bcc5-148a29d142c2",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "thumbnail_url": "https://cf-st.sc-cdn.net/d/nOyACxG8CUS7VOKjUqSL1.410.IRZXSOY?uc=12",
        "created_at": "2021-03-05T02:33:39.240Z",
        "type": "SAVED_STORY",
        "updated_at": "2021-03-05T02:33:39.240Z",
        "title": "Title for saved story",
        "caption": "Caption text from story"
      }
    }
  ],
  "paging": {
    "next_page_id": "ImV5SlFjbTltYVd4bFNVUWlPaUkzTm1SaE5EazBZaTAzTm1KakxUUmlZbUl0WW1JeU55MWpOV0UyTm1aaU1HUXhZV0lpTENKSWFXZG9iR2xuYUhSSlJDSTZJakZsWVRWaE5EQTFMVGcxWWpjdE5EQm1NQzFpWTJNMUxURTBPR0V5T1dReE5ESmpNaUlzSWs5eVpHVnlhVzVuSWpveE5qRTBPVEV4TmpFNU1qUXdMQ0pUYjNWeVkyVlBjbVJsY21sdVp5STZJaUo5Ig",
    "next_link": "https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/saved_stories%3Flimit=1?limit=1&cursor=ImV5SlFjbTltYVd4bFNVUWlPaUkzTm1SaE5EazBZaTAzTm1KakxUUmlZbUl0WW1JeU55MWpOV0UyTm1aaU1HUXhZV0lpTENKSWFXZG9iR2xuYUhSSlJDSTZJakZsWVRWaE5EQTFMVGcxWWpjdE5EQm1NQzFpWTJNMUxURTBPR0V5T1dReE5ESmpNaUlzSWs5eVpHVnlhVzVuSWpveE5qRTBPVEV4TmpFNU1qUXdMQ0pUYjNWeVkyVlBjbVJsY21sdVp5STZJaUo5Ig"
  }
}
```

### Create A Saved Story[​**](#create-a-saved-story "Copy to clipboard")

A Saved Story can be created using any of these sources :

1. A spotlight
2. A snap from a public story
3. A media

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories
```

**Parameters**

| Parameter      | Required | Description                                                                                                                                                         | Possible Values                      |
| -------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| saved\_stories | Yes      | A list of saved stories to be created. This list should contain only one saved story. Creating multiple saved stories in one request is not supported at the moment | Refer to the Saved Story table below |

**Saved Story**

| Field         | Description                                                                                                                                                                                        | Possible Values                      |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| snap\_sources | List of Snap Sources to be used in the saved story. The saved story will contain the snaps in the same order as provided in this list. The duration of all snaps combined cannot exceed 5 minutes. | Refer to the Snap Source table below |
| title         | A title for the saved story. Limited to 45 characters                                                                                                                                              |                                      |

**Snap Source**

| Field         | Description                                                                                                                                                      | Possible Values |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| snap\_id      | If the sourced snap is from a public story, then that story snap’s ID should be provided. At least one snap\_id, media\_id, or spotlight\_id should be provided. |                 |
| media\_id     | If the sourced snap is uploaded media, then the media ID should be provided. At least one snap\_id, media\_id, or spotlight\_id should be provided.              |                 |
| spotlight\_id | If the sourced snap is a spotlight, then that spotlight’s ID should be provided. At least one snap\_id, media\_id, or spotlight\_id should be provided.          |                 |

**HTTP Response**

| Field            | Description                                                       | Possible Values       |
| ---------------- | ----------------------------------------------------------------- | --------------------- |
| request\_id      | UUID of the request                                               | UUID                  |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL |
| saved\_stories   | List of sub responses which contains Saved Stories                |                       |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                       |
| display\_message | Display information string if request\_status is ERROR or Partial |                       |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                       |

**Example**

```
curl -X POST \
-d '{"saved_stories":[{"title":"My Saved Story", "snap_sources":[{"spotlight_id":"meowmeow"}, {"media_id":"meowmeow"}, {"snap_id":"meowmeow"}]}]}' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories
```

**Response**

```
{
  "request_id": "014330f8-fe34-4f0e-89b0-b55bf35b120a",
  "request_status": "SUCCESS",
  "saved_stories": [
    {
      "sub_request_status": "SUCCESS",
      "saved_story": {
        "id": "11290c7c-9c56-4bdd-8848-7ce77fed88a3"
      }
    }
  ]
}
```

### Delete a Saved Story[​**](#delete-a-saved-story "Copy to clipboard")

This endpoint permanently deletes a Saved Story from the profile. Deletion cannot be undone.

**HTTP Request**

DELETE

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/saved_stories/{saved_story_id}
```

**Parameters**

| Parameter        | Required | Description                        | Possible Values |
| ---------------- | -------- | ---------------------------------- | --------------- |
| profile\_id      | Yes      | the profile id in the url path     | UUID            |
| saved\_story\_id | Yes      | the saved story id in the url path | UUID            |

**HTTP Response**

| Field            | Description                                        | Possible Values |
| ---------------- | -------------------------------------------------- | --------------- |
| request\_id      | A UUID to identify this request.                   | UUID            |
| request\_status  | String to indicate the request status              | SUCCESS / ERROR |
| debug\_message   | A debug message to help debug if there is an error |                 |
| display\_message | Display message if there is an error.              |                 |
| error\_code      | Error code if there is an error                    |                 |

**Example**

```
curl -X DELETE \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/saved_stories/11290c7c-9c56-4bdd-8848-7ce77fed88a3
```

**Response**

```
{
  "request_id": "3b9e7c21-5d4f-4a8b-b6e2-9f1a0c3d7e54",
  "request_status": "SUCCESS"
}
```

## Spotlights[​**](#spotlights "Copy to clipboard")

### Get Spotlights by Profile ID[​**](#get-spotlights-by-profile-id "Copy to clipboard")

This endpoint retrieves all Spotlights for a given profile.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights
```

**Parameters**

| Parameter   | Required | Description                                                       | Possible Values               |
| ----------- | -------- | ----------------------------------------------------------------- | ----------------------------- |
| profile\_id | Yes      | the profile id in the url path                                    | UUID                          |
| limit       | No       | Page size of returned spotlights. If not specified, default is 10 | Integer that is bigger than 0 |
| cursor      | No       | Cursor for next page of spotlights. Default is empty              |                               |

**HTTP Response**

| Field            | Description                                                       | Possible Values                     |
| ---------------- | ----------------------------------------------------------------- | ----------------------------------- |
| request\_id      | UUID of the request                                               | UUID                                |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL               |
| spotlights       | List of sub responses. Each sub response contains a Spotlight     | Refer to the Spotlights table below |
| paging           | Next page information if exists                                   |                                     |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                     |
| display\_message | Display information string if request\_status is ERROR or Partial |                                     |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                     |

**Spotlights**

| Field                       | Description                                                     | Possible Values       |
| --------------------------- | --------------------------------------------------------------- | --------------------- |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL |
| spotlight                   | Spotlight metadata object                                       |                       |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                       |

**Spotlight**

| Field          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Is Public | Possible Values         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------------------- |
| id             | ID of the spotlight                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Y         |                         |
| profile\_id    | UUID of the profile the spotlight belongs to                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Y         |                         |
| thumbnail\_url | URL of the Spotlight's cover image. If the creator chose a custom cover for the Spotlight, this is the most recently chosen cover; otherwise it is the default thumbnail of the video.                                                                                                                                                                                                                                                                                                                                                                        | Y         |                         |
| media\_url     | The spotlight’s media url                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Y         |                         |
| created\_at    | Creation timestamp                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Y         |                         |
| status         | Status of the spotlight. When a spotlight is posted, its initial status is SUBMITTED. A submitted spotlight has to go through an approval process before being made LIVE. If the spotlight is not approved then the status is going to be REJECTED.                                                                                                                                                                                                                                                                                                           |           | SUBMITTED LIVE REJECTED |
| duration       | Duration of the spotlight in seconds                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |           |                         |
| title          | The title of the spotlight                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Y         |                         |
| caption        | The caption of the spotlight. This would also include any mentions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Y         |                         |
| link           | If the Spotlight has a URL attached it will be available in this attribute                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Y         |                         |
| hashtags       | Array of all the hashtags on this spotlight when they are added to the title. Hashtags added as part of captions are captured in the captions field.                                                                                                                                                                                                                                                                                                                                                                                                          | Y         |                         |
| sponsor        | The Public Profile of the Brand being tagged in the shared\_snap and the post is marked as paid partnership. The sponsor field appears before the status hits APPROVED. The possible values of this field are:<br />**PENDING** : Pending for the brand to review the snap.<br />**REJECTED** : Rejected by the brand<br />**NOT\_SPECIFIED** : The snap is sponsored without specifying a sponsor explicitly, thus no need to review.<br />**AUTO\_APPROVED** : The snap was auto-approved because the brand has provided certain permissions to the creator | Y         |                         |
| ml\_tags       | The machine learning generated tags on creator content that can highlight brand names, topics, scenarios etc.                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Y         |                         |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights?limit=10&cursor=xxxx"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "0efe011f-4f91-409b-8329-987d29769c40",
  "request_status": "SUCCESS",
  "spotlights": [
    {
      "sub_request_status": "SUCCESS",
      "spotlight": {
        "id": "W7_EDlXWTBiXAEEniNoMPwAAYaWd5d21yeG92AX_7pp00AX_7ppwFAAAAAA",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "thumbnail_url": "https://cf-st.sc-cdn.net/d/nOyACxG8CUS7VOKjUqSL1.410.IRZXSOY?uc=12",
        "media_url": "https://cf-st.sc-cdn.net/d/C0rSNE5CgyB3gpAVaYC0W.27…",
        "created_at": "2021-03-05T02:33:39.240Z",
        "title": "A new spotlight",
        "hashtags": ["hashtag1", "hashtag2"],
        "status": "LIVE",
        "sponsor": {
          "profile_id": "4d535b7a-5228-48ba-9ae3-2f1fdc5518e1",
          "display_name": "City Boutique",
          "sponsor_status": "AUTO_APPROVED"
        },
        "ml_tags": [
          "sunglasses",
          "water music",
          "#poolvibes",
          "swimwear",
          "water",
          "pooltime"
        ]
      }
    }
  ],
  "paging": {
    "next_page_id": "ImV5Sl…",
    "next_link": "https://businessapi.snapchat.com/v1/public_profiles/76da4…/spotlights%3Flimit=1?limit=1&cursor=ImV5Sl…"
  }
}
```

Show more▼

### Get a Spotlight by Spotlight ID[​**](#get-a-spotlight-by-spotlight-id "Copy to clipboard")

This endpoint retrieves a Spotlight for a given profile and spotlight id.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights/{spotlight_id}
```

**Parameters**

| Parameter     | Required | Description                      | Possible Values |
| ------------- | -------- | -------------------------------- | --------------- |
| profile\_id   | Yes      | the profile id in the url path   | UUID            |
| spotlight\_id | Yes      | the spotlight id in the url path |                 |

**HTTP Response**

| Field            | Description                                                       | Possible Values                                                             |
| ---------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------- |
| request\_id      | UUID of the request                                               | UUID                                                                        |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL                                                       |
| spotlights       | List of sub responses. Each sub response contains a Spotlight     | Refer to the Spotlights table in the “Get Spotlights by Profile ID” section |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                                                             |
| display\_message | Display information string if request\_status is ERROR or Partial |                                                                             |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                                                             |
| duration         | The duration of the Spotlight in seconds                          |                                                                             |
| caption          | If the Spotlight has a caption it will be listed here             |                                                                             |
| link             | If the Spotlight has a URL attached to it it will be listed here  |                                                                             |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights/{spotlight_id}"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "0efe011f-4f91-409b-8329-987d29769c40",
  "request_status": "SUCCESS",
  "spotlights": [
    {
      "sub_request_status": "SUCCESS",
      "spotlight": {
        "id": "W7_EDlXWTBiXAEEniNoMPwAAYaWd5d21yeG92AX_7pp00AX_7ppwFAAAAAA",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "thumbnail_url": "https://cf-st.sc-cdn.net/d/nOyACxG8CUS7VOKjUqSL1.410.IRZXSOY?uc=12",
        "media_url": "https://cf-st.sc-cdn.net/d/C0rSNE5CgyB3gpAVaYC0W.27…",
        "created_at": "2025-03-05T02:33:39.240Z",
        "duration": 10,
        "caption": "Happy Honey Bears",
        "link": "https://www.example.com/happyhoneybears",
        "status": "LIVE"
      }
    }
  ]
}
```

### Post Spotlight[​**](#post-spotlight "Copy to clipboard")

Spotlight posting involves the following steps :

* Step 1 : Create a media object (see create media documentation)
* Step 2 : Upload video (see multipart upload documentation)
* Step 3 : Use this spotlight posting API to post the video as a spotlight.

**Constraints** The media being used for spotlight posting must adhere to the following constraints:

* Video should be in .mp4 format
* Video Duration : 5-300 seconds
* Any video resolution and aspect ratio. With `link` or `captions`, the video must be vertical 9:16; see [Media for link stickers and captions](#media-for-link-stickers-and-captions)

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights
```

**Parameters**

| Field name               | Required | Description                                                                                                                                                | Possible Values                                                                                            |
| ------------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| media\_id                | R        | ID of the media which is to be used for spotlight posting                                                                                                  |                                                                                                            |
| description              | O        | The spotlight’s description can be up to a 160 characters and can include hashtags                                                                         |                                                                                                            |
| locale                   | R        | Locale indicates the language and country. Example : en\_US                                                                                                |                                                                                                            |
| link                     | O        | A URL to attach to the Spotlight. Must be a full `http://` or `https://` URL. Any caller who can post to the profile can attach a link.                    |                                                                                                            |
| link\_sticker\_placement | O        | Where the center of the [link sticker](#link-sticker) sits on the video, as for Stories. Requires `link`. If omitted, the sticker is placed at the center. | Refer to the Link Sticker Placement table in [Post Story to Public Profile](#post-story-to-public-profile) |
| link\_sticker\_text      | O        | Text shown on the [link sticker](#link-sticker), with the same rules as for Stories.                                                                       |                                                                                                            |
| captions                 | O        | A [caption](#caption) drawn on the Spotlight, as for Stories, e.g. `[{"text": "Spring drop is live"}]`.                                                    | Refer to the Caption table in [Post Story to Public Profile](#post-story-to-public-profile)                |
| go\_live\_timestamp      | O        | Schedules the Spotlight to be posted at a future time instead of immediately. Must be an RFC 3339 timestamp in the future and within 30 days.              | e.g. `2026-12-01T18:00:00Z`                                                                                |

**Scheduled Spotlights:** A Spotlight posted with `go_live_timestamp` is published at that time. After it goes live, it is shown on the Public Profile in the same way as a Spotlight posted without a schedule.

**Note:** The `skip_save_to_profile` parameter is no longer supported and is ignored if provided. To keep a posted Spotlight off the Public Profile, use [Hide a Spotlight from the Profile](#hide-a-spotlight-from-the-profile) after posting. The profile owner can also show or hide individual Spotlights on their profile from the Snapchat app. Hiding a Spotlight from the profile does not remove it from Spotlight; to remove a Spotlight entirely, use [Delete a Spotlight](#delete-a-spotlight).

**HTTP Response**

| Name             | Description                                        | Possible Values                             |
| ---------------- | -------------------------------------------------- | ------------------------------------------- |
| request\_id      | A UUID to identify this request.                   |                                             |
| request\_status  |                                                    | SUCCESS / ERROR                             |
| spotlight\_id    |                                                    | The ID of the posted spotlight              |
| debug\_message   | A debug message to help debug if there is an error |                                             |
| display\_message | Display message if there is an error.              |                                             |
| error\_code      | Error code if there is an error                    | Refer to the Common error codes table below |

Common error codes:

| Error code                                  | Meaning                                                                              | Resolution                                                                   |
| ------------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| VALIDATION\_ERROR\_INVALID\_SPOTLIGHT\_LINK | `link` is not a full `http://` or `https://` URL. Nothing is posted for the request. | Send a full `http://` or `https://` URL, or omit `link`, and retry the post. |

`VALIDATION_ERROR_LINK_NOT_ACCEPTED`, the link sticker error codes and the caption error codes mean the same as for [Post Story to Public Profile](#post-story-to-public-profile).

**Example**

```
curl -X POST  \
  -d '{"media_id":"123c1688-3725-452e-ade2-d89645cd2486", "description":"hello #world", "locale":"en_US", "link":"https://www.example.com/happyhoneybears"}' \
  -H "Content-Type: application/json"  \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
 https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/spotlights
```

**Response**

```
{
  "request_id": "5007083c-cef7-4638-bea7-1b8a6d5b7281",
  "spotlight_id": "W7_EDlXWTBiXAEEniNoMPwAAYZmJ2cHZmeGd6AYKzgDcrAYKzgDaiAAAAAA",
  "request_status": "SUCCESS"
}
```

### Delete a Spotlight[​**](#delete-a-spotlight "Copy to clipboard")

This endpoint permanently deletes a Spotlight posted by the profile. A deleted Spotlight is removed from the Public Profile and is no longer distributed on Spotlight. If the Spotlight was posted as part of a multi-snap post, the entire post is deleted. Deletion cannot be undone.

**HTTP Request**

DELETE

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights/{spotlight_id}
```

**Parameters**

| Parameter     | Required | Description                      | Possible Values |
| ------------- | -------- | -------------------------------- | --------------- |
| profile\_id   | Yes      | the profile id in the url path   | UUID            |
| spotlight\_id | Yes      | the spotlight id in the url path |                 |

**HTTP Response**

| Field            | Description                                        | Possible Values |
| ---------------- | -------------------------------------------------- | --------------- |
| request\_id      | A UUID to identify this request.                   | UUID            |
| request\_status  | String to indicate the request status              | SUCCESS / ERROR |
| debug\_message   | A debug message to help debug if there is an error |                 |
| display\_message | Display message if there is an error.              |                 |
| error\_code      | Error code if there is an error                    |                 |

**Example**

```
curl -X DELETE \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/spotlights/W7_EDlXWTBiXAEEniNoMPwAAYZmJ2cHZmeGd6AYKzgDcrAYKzgDaiAAAAAA
```

**Response**

```
{
  "request_id": "8f0d2a6e-4b1c-4f7e-9a3d-2c5b6e7f8a91",
  "request_status": "SUCCESS"
}
```

### Hide a Spotlight from the Profile[​**](#hide-a-spotlight-from-the-profile "Copy to clipboard")

This endpoint hides a Spotlight posted by the profile from the Public Profile. The Spotlight is not deleted: it is still distributed on Spotlight, and ads that use it keep running. To remove a Spotlight entirely, use [Delete a Spotlight](#delete-a-spotlight).

Only hiding is supported.

A Spotlight is shown on the profile from the moment it is posted until this request succeeds. A scheduled Spotlight (posted with `go_live_timestamp`) can be hidden only after it goes live.

**HTTP Request**

PATCH

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/spotlights/{spotlight_id}/profile_visibility
```

**Parameters**

| Parameter          | Required | Description                                           | Possible Values |
| ------------------ | -------- | ----------------------------------------------------- | --------------- |
| profile\_id        | Yes      | the profile id in the url path                        | UUID            |
| spotlight\_id      | Yes      | the spotlight id in the url path                      |                 |
| shown\_on\_profile | Yes      | Set to `false` to hide the Spotlight from the profile | false           |

**HTTP Response**

| Field            | Description                                        | Possible Values                             |
| ---------------- | -------------------------------------------------- | ------------------------------------------- |
| request\_id      | A UUID to identify this request.                   | UUID                                        |
| request\_status  | String to indicate the request status              | SUCCESS / ERROR                             |
| debug\_message   | A debug message to help debug if there is an error |                                             |
| display\_message | Display message if there is an error.              |                                             |
| error\_code      | Error code if there is an error                    | Refer to the Common error codes table below |

Common error codes:

| Error code                        | Meaning                                                       | Resolution                                          |
| --------------------------------- | ------------------------------------------------------------- | --------------------------------------------------- |
| VALIDATION\_ERROR\_INVALID\_FIELD | `shown_on_profile` is missing, or is `true`.                  | Send `"shown_on_profile": false` and retry.         |
| VALIDATION\_ERROR\_INVALID\_ID    | `profile_id` is not a valid UUID, or `spotlight_id` is empty. | Use the IDs returned when the Spotlight was posted. |

**Example**

```
curl -X PATCH \
  -d '{"shown_on_profile": false}' \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/spotlights/W7_EDlXWTBiXAEEniNoMPwAAYZmJ2cHZmeGd6AYKzgDcrAYKzgDaiAAAAAA/profile_visibility
```

**Response**

```
{
  "request_id": "8f0d2a6e-4b1c-4f7e-9a3d-2c5b6e7f8a91",
  "request_status": "SUCCESS"
}
```

## Social Listening[​**](#social-listening "Copy to clipboard")

When trying to identify and understand which creators are talking about which brands on Snapchat, utilizing the content metadata fields provided by the api can be very useful. The content metadata fields can be found to varying degrees under each asset type i.e. **Spotlight**, **Stories** and **Saved Stories**. There are three fields associated with content metadata:

* **Title** : The title text added on the asset
* **Caption** : Text added as caption on the asset
* **Hashtags** : Array of all the hashtags added on the title. Note that hashtags added on captions will be available on caption field not in this field.

These fields are nullable, meaning in cases where relevant text doesnʼt exist on the asset, these will not be returned in the response.

#### Spotlight[​**](#spotlight "Copy to clipboard")

Content Metadata associated with a spotlight is available on the [Get spotlights by profile](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-spotlights-by-profile-id) endpoint. When metadata exists, all the three fields will be returned.

#### Stories[​**](#stories-1 "Copy to clipboard")

Since Stories can comprise of multiple snaps, the content metadata fields are available via the [Get Snaps by Story Id](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-snaps-by-stroy-id) endpoint. Only the Caption field is returned as Title is not exactly a feature on story.

#### Saved Stories[​**](#saved-stories-1 "Copy to clipboard")

Similar to stories, saved stories can have multiple snaps and therefore the content metadata fields are available via the [Get snaps by Saved Story Id](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-snaps-by-saved-story-id) endpoint. This endpoint can return caption and title. Note that the content on the caption field is concatenated text. We recommend utilizing regex and/or string search to match necessary keywords.

### Image Based Content Metadata[​**](#image-based-content-metadata "Copy to clipboard")

**Note: This feature is behind an allowlist. To request access, please reach out to your Snap point of contact to request access.**

With this API feature we provide machine learning generated tags on creator content that can highlight brand names, topics, scenarios, and more. These content metadata is available in the 'ml\_tags' field for spotlights and stories.

* The **ml\_tags** can be retrieved for spotlights using the [Get spotlights by profile](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-spotlights-by-profile-id) endpoint.
* The **ml\_tags** can be retrieved for stories using the [Get Snaps by Story Id](/marketing-api/Public-Profile-API/ProfileAssetManagement.md#get-snaps-by-stroy-id) endpoint.

## Lenses[​**](#lenses "Copy to clipboard")

Lenses can be retrieved in batch, by profile ID. or individually by the lens ID.

### Lens Entity[​**](#lens-entity "Copy to clipboard")

| Field             | Description                             | Is Public | Possible Values                                                                                                                                                                                  | Possible Values                |
| ----------------- | --------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| id                | UUID of the lens                        | Y         |                                                                                                                                                                                                  | UUID                           |
| profile\_id       | UUID of the profile the lens belongs to | Y         |                                                                                                                                                                                                  | Integers that is bigger than 0 |
| name              | Lens name                               | Y         |                                                                                                                                                                                                  |                                |
| icon\_url         | Url for the icon of the lens            | Y         |                                                                                                                                                                                                  |                                |
| status            | Status of the lens                      |           | LENS\_STATUS\_UNSET LENS\_STATUS\_IN\_REVIEW LENS\_STATUS\_INVALID LENS\_STATUS\_REJECTED LENS\_STATUS\_LIVE LENS\_STATUS\_OFFLINE LENS\_STATUS\_HIDDEN LENS\_STATUS\_AWAITING\_PRODUCT\_TAGGING |                                |
| updated\_at       | Last updated timestamp                  |           |                                                                                                                                                                                                  |                                |
| updated\_by       | Last updated user/app name              |           |                                                                                                                                                                                                  |                                |
| snapcode          | Snapcode for the lens                   | Y         | Refer to the snapcode table below                                                                                                                                                                |                                |
| preview\_media    | Lens media preview data                 | Y         | Refer to the preview media table below                                                                                                                                                           |                                |
| rejection\_errors | Optional if lens is no rejected         |           | Refer to the rejection errors table below                                                                                                                                                        |                                |
| created\_at       | Creation timestamp of the lens          | Y         |                                                                                                                                                                                                  |                                |

**Snapcode**

| Field       | Description               | Is Public | Possible Values                                                                  |
| ----------- | ------------------------- | --------- | -------------------------------------------------------------------------------- |
| image\_url  | Url of the snapcode image | Y         |                                                                                  |
| deeplink    | Deeplink url              | Y         |                                                                                  |
| expires\_at | Snapcode expire date      |           |                                                                                  |
| status      | Status of the snapcode    |           | SNAP\_CODE\_STATUS\_UNSET SNAP\_CODE\_STATUS\_TEMPORARY SNAP\_CODE\_STATUS\_DONE |

**Preview Media**

| Field                         | Description                       | Is Public | Possible Values                                                                            |
| ----------------------------- | --------------------------------- | --------- | ------------------------------------------------------------------------------------------ |
| thumbnail\_media\_url         | Url of the thumbnail media        | Y         |                                                                                            |
| thumbnail\_media\_poster\_url | Url of the thumbnail media poster | Y         |                                                                                            |
| standard\_media\_url          | Url of the standard media         |           |                                                                                            |
| standard\_media\_poster\_url  | Url of the standard media poster  |           |                                                                                            |
| media\_status                 | Status of the media               |           | MEDIA\_STATUS\_IN\_REVIEW MEDIA\_STATUS\_OK MEDIA\_STATUS\_INVALID MEDIA\_STATUS\_REJECTED |

**Rejection Errors**

| Field                 | Description                  | Possible Values |
| --------------------- | ---------------------------- | --------------- |
| heading               | Rejection’s heading          |                 |
| messages              | List of rejection messages   |                 |
| violating\_components | List of violating components |                 |

### Get Lenses by Profile ID[​**](#get-lenses-by-profile-id "Copy to clipboard")

This endpoint retrieves all lenses for a given profile.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/lenses
```

**Parameters**

| Parameter   | Required | Description                                                               | Possible Values                |
| ----------- | -------- | ------------------------------------------------------------------------- | ------------------------------ |
| profile\_id | Yes      | the profile id in the url path                                            | UUID                           |
| limit       | No       | Pagination limit size of returned lenses. If not specified, default is 10 | Integers that is bigger than 0 |
| cursor      | No       | Pagination encoded cursor for next page of lenses. Default is empty       |                                |

**HTTP Response**

| Field            | Description                                                       | Possible Values                 |
| ---------------- | ----------------------------------------------------------------- | ------------------------------- |
| request\_id      | UUID of the request                                               | UUID                            |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL           |
| lenses           | List of sub responses which contains lenses                       | Refer to the Lenses table below |
| paging           | Next page information if exists                                   |                                 |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                                 |
| display\_message | Display information string if request\_status is ERROR or Partial |                                 |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                                 |

**Lenses**

| Field                       | Description                                                     | Possible Values          |
| --------------------------- | --------------------------------------------------------------- | ------------------------ |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL    |
| lens                        | Lens metadata object                                            | Refer to the Lens entity |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                          |

**Examples**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/lenses?limit=10&cursor=xxxx"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "5fc377d1-86ad-45bb-92d7-b9c1818d8e2c",
  "request_status": "SUCCESS",
  "lenses": [
    {
      "sub_request_status": "SUCCESS",
      "lens": {
        "id": "0bbc3685-eb68-44b9-8ca0-4fe5747fe6a3",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "name": "banana",
        "icon_url": "https://lens-storage.storage.googleapis.com/png/1fd1c08ef4744ca79fe177b2e20e732e",
        "status": "LENS_STATUS_LIVE",
        "updated_at": "2021-05-12T00:39:22.414Z",
        "snapcode": {
          "image_url": "https://snapcodes.storage.googleapis.com/png/1cf48f2e-7b7c-31db-b674-49fabf8f5437_320_bb3ecf1e-1938-47ef-9bd9-f24f1f820b8b.png",
          "deeplink": "https://www.snapchat.com/unlock/?type=SNAPCODE&uuid=868fa95bf50849dfa250ce0bfe36f595&metadata=01",
          "expires_at": "1970-01-01T00:00:00Z",
          "status": "SNAP_CODE_STATUS_DONE"
        },
        "preview_media": {
          "thumbnail_media_url": "https://community-lens.storage.googleapis.com/preview-media/thumbnail/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.mp4",
          "thumbnail_media_poster_url": "https://community-lens.storage.googleapis.com/preview-media/thumbnail_poster/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.jpg",
          "standard_media_url": "https://community-lens.storage.googleapis.com/preview-media/final/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.mp4",
          "standard_media_poster_url": "https://community-lens.storage.googleapis.com/preview-media/final_poster/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.jpg",
          "media_status": "MEDIA_STATUS_OK"
        },
        "rejection_errors": {}
      }
    }
  ],
  "paging": {
    "next_page_id": "MQ",
    "next_link": "https://businessapi.snapchat.com/v1/public_profiles/76da494b-76bc-4bbb-bb27-c5a66fb0d1ab/lenses%3Flimit=1?limit=1&cursor=MQ"
  }
}
```

Show more▼

### Get Lens by Lens ID[​**](#get-lens-by-lens-id "Copy to clipboard")

This endpoint retrieves a Lens by the Lens ID.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/lenses/{lens_id}
```

**Parameters**

| Parameter   | Required | Description                    | Possible Values |
| ----------- | -------- | ------------------------------ | --------------- |
| profile\_id | Yes      | the profile id in the url path | UUID            |
| lens\_id    | YES      | The lens id in the url path    | UUID            |

**HTTP Response**

| Field            | Description                                                       | Possible Values       | Possible Values |
| ---------------- | ----------------------------------------------------------------- | --------------------- | --------------- |
| request\_id      | UUID of the request                                               | UUID                  | UUID            |
| request\_status  | String to indicate the request status                             | SUCCESS ERROR PARTIAL | UUID            |
| lenses           | List of sub responses which contains lenses                       |                       |                 |
| debug\_message   | Debug information string if request\_status is ERROR or Partial   |                       |                 |
| display\_message | Display information string if request\_status is ERROR or Partial |                       |                 |
| error\_code      | Error code string if request\_status is ERROR or Partial          |                       |                 |

**Lenses**

| Field                       | Description                                                     | Possible Values          |
| --------------------------- | --------------------------------------------------------------- | ------------------------ |
| sub\_request\_status        | String to indicate the request status                           | SUCCESS ERROR PARTIAL    |
| lens                        | Lens metadata object                                            | Refer to the Lens entity |
| sub\_request\_error\_reason | Error reason string if sub\_request\_status is ERROR or Partial |                          |

**Example**

```
curl "https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/lenses/{lens_id}"
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

**Response**

```
{
  "request_id": "0829f500-066f-4cfb-b750-a5b37cfeea66",
  "request_status": "SUCCESS",
  "lenses": [
    {
      "sub_request_status": "SUCCESS",
      "lens": {
        "id": "0bbc3685-eb68-44b9-8ca0-4fe5747fe6a3",
        "profile_id": "76da494b-76bc-4bbb-bb27-c5a66fb0d1ab",
        "name": "banana",
        "icon_url": "https://lens-storage.storage.googleapis.com/png/1fd1c08ef4744ca79fe177b2e20e732e",
        "status": "LENS_STATUS_LIVE",
        "updated_at": "2021-05-12T00:39:22.414Z",
        "snapcode": {
          "image_url": "https://snapcodes.storage.googleapis.com/png/1cf48f2e-7b7c-31db-b674-49fabf8f5437_320_bb3ecf1e-1938-47ef-9bd9-f24f1f820b8b.png",
          "deeplink": "https://www.snapchat.com/unlock/?type=SNAPCODE&uuid=868fa95bf50849dfa250ce0bfe36f595&metadata=01",
          "expires_at": "1970-01-01T00:00:00Z",
          "status": "SNAP_CODE_STATUS_DONE"
        },
        "preview_media": {
          "thumbnail_media_url": "https://community-lens.storage.googleapis.com/preview-media/thumbnail/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.mp4",
          "thumbnail_media_poster_url": "https://community-lens.storage.googleapis.com/preview-media/thumbnail_poster/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.jpg",
          "standard_media_url": "https://community-lens.storage.googleapis.com/preview-media/final/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.mp4",
          "standard_media_poster_url": "https://community-lens.storage.googleapis.com/preview-media/final_poster/4bdafdc4-67db-4cea-9bcf-f7c0193f0a66.jpg",
          "media_status": "MEDIA_STATUS_OK"
        },
        "rejection_errors": {}
      }
    }
  ]
}
```

Show more▼

## Sharing Policies[​**](#sharing-policies "Copy to clipboard")

Sharing policies can be used to share access to a resource from one Organization to another Organization, currently the resources that can be shared are pixels and public profiles. To revoke the access the sharing policy can be deleted.

**Attributes**

**sharing\_policies** entity

| Attribute           | Description                                                                                           | Required | Possible values      |
| ------------------- | ----------------------------------------------------------------------------------------------------- | -------- | -------------------- |
| sharing\_policy\_id | id of the sharing\_policies entity                                                                    | -        | Read-only attribute  |
| source              | resource to be shared                                                                                 | R        | see source attribute |
| target              | entity that resource should be shared with                                                            | R        | see target attribute |
| parent\_policy\_id  | used when sharing resources with an Organization outside of the Organization where the resource lives | O        |                      |

**source** attribute

| Attribute      | Description              | Required | Possible values                               |
| -------------- | ------------------------ | -------- | --------------------------------------------- |
| resource\_id   | the id of the resource   | R        | id of the entity that is being shared         |
| resource\_type | the type of the resource | R        | pixels,public\_profiles,catalogs,mobile\_apps |

**target** attribute

| Attribute      | Description            | Required | Possible values                                       |
| -------------- | ---------------------- | -------- | ----------------------------------------------------- |
| resource\_id   | the id of the entity   | R        | id of the entity that the source is to be shared with |
| resource\_type | the type of the entity | R        | adaccounts,organizations                              |

### List Sharing Policies[​**](#list-sharing-policies "Copy to clipboard")

This request will list all the resources shared with a specific ad account, it accepts multiple parameters via a comma separated string.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/adaccounts/{ad_account_id}/sharing_policies?shared_resource_types={resource_type}
```

**Request Parameters**

| Parameter      | Default | Description                                                    |
| -------------- | ------- | -------------------------------------------------------------- |
| resource\_type |         | One or multiple; pixels,public\_profiles,catalogs,mobile\_apps |

**Example request**

This requests fetches all Pixels, Public Profiles and Catalogs shared with the Ad Account

```
curl \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    'https://businessapi.snapchat.com/v1/adaccounts/82225ba6-7559-4000-9663-bace8adff5f2/sharing_policies?shared_resource_types=public_profiles,pixels,catalogs,mobile_apps
```

**Example response**

```
{
  "request_id": "5aafcbe4-17b5-4484-affa-5c98af0f5cf2",
  "request_status": "SUCCESS",
  "paging": {},
  "sharing_policies": [
    {
      "sharing_policy_id": "1138c4d1-d8fd-4c90-94ba-8768b9122a42",
      "source": {
        "resource_type": "catalogs",
        "resource_id": "de4bb295-11c2-40fc-9642-0a976f3ec46e"
      }
    },
    {
      "sharing_policy_id": "153a4bc0-3495-447b-badc-91e484c8c9aa",
      "source": {
        "resource_type": "public_profiles",
        "resource_id": "3a36c147-688c-474d-9aa9-76e12676f203"
      }
    },
    {
      "sharing_policy_id": "178fbbd3-26c6-4be7-a9af-3877e895ecc2",
      "source": {
        "resource_type": "pixels",
        "resource_id": "cd24c745-44e2-450c-9028-37d937784cb8"
      }
    },
    {
      "sharing_policy_id": "1c022ea8-30b5-491b-a063-a6405b4ed82b",
      "source": {
        "resource_type": "catalogs",
        "resource_id": "904b3083-6d52-4f30-beac-4d6bfd142eb3"
      }
    },
    {
      "sharing_policy_id": "2a022ea8-30b5-491b-a063-a6405b4ed77b",
      "source": {
        "resource_type": "mobile_apps",
        "resource_id": "711b3083-6d52-4f30-beac-4d6bfd142ep4"
      }
    }
  ]
}
```

Show more▼

### Create Sharing Policies for Ad Accounts in the Same Organization[​**](#create-sharing-policies-for-ad-accounts-in-the-same-organization "Copy to clipboard")

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/{resource_type}/{resource_id}/sharing_policies
```

**Request Parameters**

| Parameter      | Default | Description                                          |
| -------------- | ------- | ---------------------------------------------------- |
| resource\_type |         | One of pixels/public\_profiles/catalogs/mobile\_apps |
| resource\_id   |         | the id of the resource                               |

**Body Parameters**

| Parameter         | Default | Description                                                                                                                                                                                        |
| ----------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| sharing\_policies |         | the **sharing\_policies** needs to include a **source** attribute specifying a pixel/public profile/catalog and a **target** attribute specifying the ad account where the resource will be shared |

**Example request**

This request shares a Public Profile entity to an Ad Account within the same Organization.

```
curl -X POST \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    -H 'Content-Type: application/json' \
    'https://businessapi.snapchat.com/v1/public_profiles/{profile_id}/sharing_policies' \
    -D '{
          "sharing_policies": [
            {
              "source": {
                "resource_id": "f7ef8b72-f826-4ae1-acae-3c5ce40d4c35",
                "resource_type": "public_profiles"
              },
              "target": {
                "resource_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db",
                "resource_type": "adaccounts"
              }
            }
          ]
        }'
```

**Example response**

```
{
  "request_id": "eb0bf046-5eb9-42e7-99fd-234994d66ce4",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sub_request_status": "SUCCESS",
      "sharing_policy": {
        "sharing_policy_id": "1ca26f4f-ea3f-43e8-97d8-34a92e5d68cc",
        "source": {
          "resource_type": "public_profiles",
          "resource_id": "f7ef8b72-f826-4ae1-acae-3c5ce40d4c35"
        },
        "target": {
          "resource_type": "adaccounts",
          "resource_id": "2ac22383-6e7e-4134-83a3-299f1e2a05db"
        }
      }
    }
  ]
}
```

### Create Sharing Policies for an External Organization[​**](#create-sharing-policies-for-an-external-organization "Copy to clipboard")

To create a sharing policy with an external Organization you will need to carry out an API request specifying the resource to be shared and the Organization it's to be shared with, if the request is successful it will return a sharing\_policy\_id.

The sharing\_policy\_id should be stored as it's required to be passed as parent\_policy\_id once you execute an API request to share the resource to an Ad Account in the external Organization.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/{resource_type}/{resource_id}/sharing_policies
```

**Request Parameters**

| Parameter      | Default | Description                                          |
| -------------- | ------- | ---------------------------------------------------- |
| resource\_type |         | One of pixels/public\_profiles/catalogs/mobile\_apps |
| resource\_id   |         | the id of the resource                               |

**Body Parameters**

| Parameter         | Default | Description                                                                                                                                                                                            |
| ----------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| sharing\_policies |         | the **sharing\_policies** needs to include a **source** attribute specifying a pixel/public profile/catalog to be shared with the Organization, and a **target** attribute specifying the Organization |

**Example Request**

This request creates a sharing policy for the Public Profile Id f7ef8b72-f826-4ae1-acae-3c5ce40d4c35 to be shared to the external Organization id dc4cd3c0-0628-4fb1-8c73-54e1f4a69abe , note how the response passes back a sharing\_policy\_id.

```
curl -X POST \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    -H 'Content-Type: application/json' \
    'https://businessapi.snapchat.com/v1/public_profiles/f7ef8b72-f826-4ae1-acae-3c5ce40d4c35/sharing_policies' \
    -D '{
          "sharing_policies": [
            {
              "source": {
                "resource_id": "f7ef8b72-f826-4ae1-acae-3c5ce40d4c35",
                "resource_type": "public_profiles"
              },
              "target": {
                "resource_id": "dc4cd3c0-0628-4fb1-8c73-54e1f4a69abe",
                "resource_type": "organizations"
              }
            },
            …
          ]
        }'
```

**Example Response** A sharing\_policy\_id is returned by the API response.

```
{
  "request_id": "b08b5c1d-b602-44a1-a6f7-b7f796545993",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sub_request_status": "SUCCESS",
      "sharing_policy": {
        "sharing_policy_id": "2659bdff-24e4-4e8e-b87a-66218c1bbc33",
        "source": {
          "resource_type": "public_profiles",
          "resource_id": "f7ef8b72-f826-4ae1-acae-3c5ce40d4c35"
        },
        "target": {
          "resource_type": "organizations",
          "resource_id": "dc4cd3c0-0628-4fb1-8c73-54e1f4a69abe"
        }
      }
    },
    …
  ]
}
```

### Create Sharing Policies for an Ad Account in an External Organization[​**](#create-sharing-policies-for-an-ad-account-in-an-external-organization "Copy to clipboard")

Before a resource can be shared with an external Ad Account, the resource must first be shared with the external Organization. Once the resource has been shared with the external Organization the sharing\_policy\_id of that request needs to be stored and used as parent\_policy\_id when sharing the resource with individual Ad Accounts in the external Organization.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/{resource_type}/{resource_id}/sharing_policies
```

**Request Parameters**

| Parameter      | Default | Description                                          |
| -------------- | ------- | ---------------------------------------------------- |
| resource\_type |         | One of pixels/public\_profiles/catalogs/mobile\_apps |
| resource\_id   |         | the id of the resource                               |

**Body Parameters**

| Parameter          | Default | Description                                                                                                                                                                                                         |
| ------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| parent\_policy\_id |         | the sharing\_policy\_id for the resource established when the resource was shared to the Organization                                                                                                               |
| sharing\_policies  |         | the **sharing\_policies** needs to include a **source** attribute specifying a pixel/public profile/catalog/mobile\_apps to be shared with the Organization, and a **target** attribute specifying the Organization |

**Example Request**

The following request shares the Pixel Id ab9e91ac-d1f6-4d73-bce9-473992de27a7 with the Ad Account Id cdaf9982-1de7-4a19-a887-5794c5c9d7ee where the Ad Account lives in an external Organization.

In order to achieve this the parent\_policy\_id must be provided, this refers to the sharing\_policy\_id which was created when the resource was shared to the Organization.

```
curl -X POST \
   -H 'Authorization: Bearer <ACCESS_TOKEN>' \
   -H 'Content-Type: application/json' \
   'https://businessapi.snapchat.com/v1/public_profiles/f7ef8b72-f826-4ae1-acae-3c5ce40d4c35/sharing_policies' \
   -D '{
         "sharing_policies": [
           {
             "source": {
               "resource_id": "ab9e91ac-d1f6-4d73-bce9-473992de27a7",
               "resource_type": "pixels"
             },
             "target": {
               "resource_id": "cdaf9982-1de7-4a19-a887-5794c5c9d7ee",
               "resource_type": "adaccounts"
             },
             "parent_policy_id": "a6d6ce5b-06d0-4632-9c97-1db1599864b2"
           }
         ]
       }'
```

**Example Response**

```
{
  "request_id": "c55e31db-bcd3-46b9-aa65-76cdd993a370",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sub_request_status": "SUCCESS",
      "sharing_policy": {
        "sharing_policy_id": "7b57fd0d-5b75-4c1c-ac36-35f905cbeccf",
        "source": {
          "resource_type": "pixels",
          "resource_id": "ab9e91ac-d1f6-4d73-bce9-473992de27a7"
        },
        "target": {
          "resource_type": "adaccounts",
          "resource_id": "cdaf9982-1de7-4a19-a887-5794c5c9d7ee"
        },
        "parent_policy_id": "a6d6ce5b-06d0-4632-9c97-1db1599864b2"
      }
    }
  ]
}
```

### Delete a Sharing Policy[​**](#delete-a-sharing-policy "Copy to clipboard")

Deleting a Sharing Policy means the resource will become inaccessible to the target Ad Account or Organization.

**HTTP Request**

DELETE

```
https://businessapi.snapchat.com/v1/sharing_policies/{sharing_policy_id}
```

**Request Parameters**

| Parameter           | Default | Description                                |
| ------------------- | ------- | ------------------------------------------ |
| sharing\_policy\_id |         | The id of the sharing policy to be deleted |

**Example Request**

This request deletes sharing policy id 7b57fd0d-5b75-4c1c-ac36-35f905cbeccf

```
curl -X DELETE \
    -H 'Authorization: Bearer <ACCESS_TOKEN>'
    'https://businessapi.snapchat.com/v1/sharing_policies/7b57fd0d-5b75-4c1c-ac36-35f905cbeccf'
```

**Example response**

```
{
  "request_id": "6c8015bb-ec37-4079-9581-6a0b324088d5",
  "request_status": "SUCCESS"
}
```

Common error codes:

| Error code                                          | Meaning                                                                                                                                                                                                                                                                                                                                                 |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| VALIDATION\_ERROR\_SHARED\_PAYMENT\_METHOD\_IN\_USE | The sharing policy gives another Organization Admin access to an Ad Account, and that Organization pays for the Ad Account or has a pending payment method change to it. Cancel the pending change, or move the payment back to the Organization that owns the Ad Account, and then delete the sharing policy again. The sharing policy is not deleted. |
| PAYMENT\_STATE\_READ\_FAILURE                       | Snapchat could not confirm which Organization pays for the Ad Account. Try the request again later. The sharing policy is not deleted.                                                                                                                                                                                                                  |

## Audience Segment Sharing Policies[​**](#audience-segment-sharing-policies "Copy to clipboard")

Sharing policies can be used to share access to an audience segment with ad accounts within the same Organization, or with ad accounts in another Organization. To revoke the access the sharing policy should be deleted.

Audience segments differ from other shareable resources such as pixels and mobile apps. A shared audience segment is always scoped to the specific ad account it was shared to. The recipient organization cannot re-share a received audience with other ad accounts within their organization or across organizations, and cannot use a received cross-org audience to create lookalike audiences.

**Attributes**

**sharing\_policy** entity

| Attribute           | Description                                                                                                    | Required | Possible values      |
| ------------------- | -------------------------------------------------------------------------------------------------------------- | -------- | -------------------- |
| sharing\_policy\_id | id of the sharing\_policy entity                                                                               | -        | Read-only attribute  |
| source              | audience segment to be shared                                                                                  | R        | see source attribute |
| target              | entity that the audience segment should be shared with                                                         | R        | see target attribute |
| parent\_policy\_id  | used when sharing an audience segment with an ad account in an Organization outside of the owning Organization | O        |                      |

**source** attribute

| Attribute      | Description              | Required | Possible values            |
| -------------- | ------------------------ | -------- | -------------------------- |
| resource\_id   | the id of the resource   | R        | id of the audience segment |
| resource\_type | the type of the resource | R        | segments                   |

**target** attribute

| Attribute      | Description            | Required | Possible values                                        |
| -------------- | ---------------------- | -------- | ------------------------------------------------------ |
| resource\_id   | the id of the entity   | R        | id of the entity that the segment is to be shared with |
| resource\_type | the type of the entity | R        | adaccounts,organizations                               |

### List Sharing Policies by Audience Segment[​**](#list-sharing-policies-by-audience-segment "Copy to clipboard")

This request will list all sharing policies where the given audience segment is the source, including both in-org and cross-org policies.

A `target.resource_type` of `organizations` indicates a cross-org parent policy — the audience segment is shared with an external Organization. A `target.resource_type` of `adaccounts` with a `parent_policy_id` is a cross-org child policy — the audience segment is shared with an ad account within an external Organization. A `target.resource_type` of `adaccounts` without a `parent_policy_id` is an in-org policy — the audience segment is shared with an ad account within the same Organization.

**Authorization:** Requires access to the audience segment's owning organization. Callers without access receive a 403.

**HTTP Request**

GET

```
https://businessapi.snapchat.com/v1/segments/{segment_id}/sharing_policies
```

**Request Parameters**

| Parameter   | Default | Description                                                |
| ----------- | ------- | ---------------------------------------------------------- |
| segment\_id |         | UUID of the audience segment                               |
| limit       | 10      | Maximum number of policies per page                        |
| cursor      |         | Opaque pagination cursor returned in `paging.next_page_id` |

**HTTP Response**

| Field             | Description                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| request\_id       | UUID of the request                                                                            |
| request\_status   | `SUCCESS` or `ERROR`                                                                           |
| sharing\_policies | list of sharing\_policy objects. See the sharing\_policy entity above.                         |
| paging            | pagination info. Follow `next_page_id` to retrieve all policies when the response spans pages. |

**Note:** `role_type_names` and `timestamp` are not returned by this endpoint. Use `GET /v1/sharing_policies/{sharing_policy_id}` to retrieve full policy details.

**Example request**

This request fetches all sharing policies for audience segment `a1b2c3d4-0000-0000-0000-000000000001`.

```
curl \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    'https://businessapi.snapchat.com/v1/segments/a1b2c3d4-0000-0000-0000-000000000001/sharing_policies'
```

**Example response**

```
{
  "request_id": "e3f7a1c2-0000-0000-0000-000000000099",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sharing_policy_id": "f0000001-0000-0000-0000-000000000001",
      "source": {
        "resource_type": "segments",
        "resource_id": "a1b2c3d4-0000-0000-0000-000000000001"
      },
      "target": {
        "resource_type": "organizations",
        "resource_id": "b2c3d4e5-0000-0000-0000-000000000002"
      }
    },
    {
      "sharing_policy_id": "f0000002-0000-0000-0000-000000000002",
      "source": {
        "resource_type": "segments",
        "resource_id": "a1b2c3d4-0000-0000-0000-000000000001"
      },
      "target": {
        "resource_type": "adaccounts",
        "resource_id": "c3d4e5f6-0000-0000-0000-000000000003"
      },
      "parent_policy_id": "f0000001-0000-0000-0000-000000000001"
    },
    {
      "sharing_policy_id": "f0000003-0000-0000-0000-000000000003",
      "source": {
        "resource_type": "segments",
        "resource_id": "a1b2c3d4-0000-0000-0000-000000000001"
      },
      "target": {
        "resource_type": "adaccounts",
        "resource_id": "d4e5f6a7-0000-0000-0000-000000000004"
      }
    }
  ],
  "paging": {
    "next_page_id": ""
  }
}
```

Show more▼

In this example:

* `f0000001` is a **cross-org parent policy** — the audience segment is shared with an external organization.
* `f0000002` is a **cross-org child policy** — the audience segment is shared with an ad account in that external organization (`parent_policy_id` links back to `f0000001`).
* `f0000003` is an **in-org policy** — the audience segment is shared with an ad account in the owning organization.

### Create Audience Sharing Policies for Ad Accounts in the Same Organization[​**](#create-audience-sharing-policies-for-ad-accounts-in-the-same-organization "Copy to clipboard")

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/segments/{segment_id}/sharing_policies
```

**Request Parameters**

| Parameter   | Default | Description           |
| ----------- | ------- | --------------------- |
| segment\_id |         | the id of the segment |

**Body Parameters**

| Parameter         | Default | Description                                                                                                                                                             |
| ----------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| sharing\_policies |         | the **sharing\_policies** needs to include a **source** attribute specifying the audience segment and a **target** attribute specifying the ad account to share it with |

**Example request**

This request shares audience segment `a1b2c3d4-0000-0000-0000-000000000001` with an ad account within the same Organization.

```
curl -X POST \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    -H 'Content-Type: application/json' \
    'https://businessapi.snapchat.com/v1/segments/a1b2c3d4-0000-0000-0000-000000000001/sharing_policies' \
    -d '{
          "sharing_policies": [
            {
              "source": {
                "resource_id": "a1b2c3d4-0000-0000-0000-000000000001",
                "resource_type": "segments"
              },
              "target": {
                "resource_id": "d4e5f6a7-0000-0000-0000-000000000004",
                "resource_type": "adaccounts"
              }
            }
          ]
        }'
```

**Example response**

```
{
  "request_id": "eb0bf046-5eb9-42e7-99fd-234994d66ce4",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sub_request_status": "SUCCESS",
      "sharing_policy": {
        "sharing_policy_id": "f0000003-0000-0000-0000-000000000003",
        "source": {
          "resource_type": "segments",
          "resource_id": "a1b2c3d4-0000-0000-0000-000000000001"
        },
        "target": {
          "resource_type": "adaccounts",
          "resource_id": "d4e5f6a7-0000-0000-0000-000000000004"
        }
      }
    }
  ]
}
```

### Create Audience Sharing Policies for an External Organization[​**](#create-audience-sharing-policies-for-an-external-organization "Copy to clipboard")

To create a sharing policy with an external Organization you will need to carry out an API request specifying the audience segment to be shared and the Organization it is to be shared with. If the request is successful it will return a sharing\_policy\_id.

The sharing\_policy\_id should be stored as it is required to be passed as parent\_policy\_id once you execute an API request to share the audience segment with an ad account in the external Organization.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/segments/{segment_id}/sharing_policies
```

**Request Parameters**

| Parameter   | Default | Description           |
| ----------- | ------- | --------------------- |
| segment\_id |         | the id of the segment |

**Body Parameters**

| Parameter         | Default | Description                                                                                                                                                                    |
| ----------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| sharing\_policies |         | the **sharing\_policies** needs to include a **source** attribute specifying the audience segment to be shared and a **target** attribute specifying the external Organization |

**Example Request**

This request creates a sharing policy for audience segment `a1b2c3d4-0000-0000-0000-000000000001` to be shared with the external Organization `b2c3d4e5-0000-0000-0000-000000000002`. Note how the response passes back a sharing\_policy\_id.

```
curl -X POST \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    -H 'Content-Type: application/json' \
    'https://businessapi.snapchat.com/v1/segments/a1b2c3d4-0000-0000-0000-000000000001/sharing_policies' \
    -d '{
          "sharing_policies": [
            {
              "source": {
                "resource_id": "a1b2c3d4-0000-0000-0000-000000000001",
                "resource_type": "segments"
              },
              "target": {
                "resource_id": "b2c3d4e5-0000-0000-0000-000000000002",
                "resource_type": "organizations"
              }
            }
          ]
        }'
```

**Example Response**

A sharing\_policy\_id is returned by the API response.

```
{
  "request_id": "b08b5c1d-b602-44a1-a6f7-b7f796545993",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sub_request_status": "SUCCESS",
      "sharing_policy": {
        "sharing_policy_id": "f0000001-0000-0000-0000-000000000001",
        "source": {
          "resource_type": "segments",
          "resource_id": "a1b2c3d4-0000-0000-0000-000000000001"
        },
        "target": {
          "resource_type": "organizations",
          "resource_id": "b2c3d4e5-0000-0000-0000-000000000002"
        }
      }
    }
  ]
}
```

### Create Audience Sharing Policies for an Ad Account in an External Organization[​**](#create-audience-sharing-policies-for-an-ad-account-in-an-external-organization "Copy to clipboard")

Before an audience segment can be shared with an ad account in an external Organization, the segment must first be shared with that external Organization. Once the segment has been shared with the external Organization, the sharing\_policy\_id of that request must be stored and used as the parent\_policy\_id when sharing the segment with a specific ad account in the external Organization.

**HTTP Request**

POST

```
https://businessapi.snapchat.com/v1/segments/{segment_id}/sharing_policies
```

**Request Parameters**

| Parameter   | Default | Description           |
| ----------- | ------- | --------------------- |
| segment\_id |         | the id of the segment |

**Body Parameters**

| Parameter          | Default | Description                                                                                                                                                                                          |
| ------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| parent\_policy\_id |         | the sharing\_policy\_id established when the audience segment was shared to the external Organization                                                                                                |
| sharing\_policies  |         | the **sharing\_policies** needs to include a **source** attribute specifying the audience segment and a **target** attribute specifying the ad account in the external Organization to share it with |

**Example Request**

The following request shares audience segment `a1b2c3d4-0000-0000-0000-000000000001` with ad account `c3d4e5f6-0000-0000-0000-000000000003` in the external Organization. The `parent_policy_id` references the `sharing_policy_id` created when the segment was shared with the Organization.

```
curl -X POST \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    -H 'Content-Type: application/json' \
    'https://businessapi.snapchat.com/v1/segments/a1b2c3d4-0000-0000-0000-000000000001/sharing_policies' \
    -d '{
          "parent_policy_id": "f0000001-0000-0000-0000-000000000001",
          "sharing_policies": [
            {
              "source": {
                "resource_id": "a1b2c3d4-0000-0000-0000-000000000001",
                "resource_type": "segments"
              },
              "target": {
                "resource_id": "c3d4e5f6-0000-0000-0000-000000000003",
                "resource_type": "adaccounts"
              }
            }
          ]
        }'
```

**Example Response**

```
{
  "request_id": "c55e31db-bcd3-46b9-aa65-76cdd993a370",
  "request_status": "SUCCESS",
  "sharing_policies": [
    {
      "sub_request_status": "SUCCESS",
      "sharing_policy": {
        "sharing_policy_id": "f0000002-0000-0000-0000-000000000002",
        "source": {
          "resource_type": "segments",
          "resource_id": "a1b2c3d4-0000-0000-0000-000000000001"
        },
        "target": {
          "resource_type": "adaccounts",
          "resource_id": "c3d4e5f6-0000-0000-0000-000000000003"
        },
        "parent_policy_id": "f0000001-0000-0000-0000-000000000001"
      }
    }
  ]
}
```

### Delete an Audience Sharing Policy[​**](#delete-an-audience-sharing-policy "Copy to clipboard")

Deleting a sharing policy means the audience segment will become inaccessible to the target ad account or organization. To fully revoke cross-org access, delete the child policy first, then delete the parent policy.

**HTTP Request**

DELETE

```
https://businessapi.snapchat.com/v1/sharing_policies/{sharing_policy_id}
```

**Request Parameters**

| Parameter           | Default | Description                                |
| ------------------- | ------- | ------------------------------------------ |
| sharing\_policy\_id |         | the id of the sharing policy to be deleted |

**Example Request**

This request deletes sharing policy id `f0000002-0000-0000-0000-000000000002`.

```
curl -X DELETE \
    -H 'Authorization: Bearer <ACCESS_TOKEN>' \
    'https://businessapi.snapchat.com/v1/sharing_policies/f0000002-0000-0000-0000-000000000002'
```

**Example response**

```
{
  "request_id": "6c8015bb-ec37-4079-9581-6a0b324088d5",
  "request_status": "SUCCESS"
}
```
