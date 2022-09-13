# Settings

### Path
```
GET /v1/users/{id}/settings
```

|Name|Type|
|---|---|
|id|Int32|

### Authorization Required

### Possible responses
* 200 - Success
    * Retreaves a user settings, corresponded to this `id`

    |Name|Type|
    |---|---|
    |id|Int32|
    |submode|Boolean as Int32|
    |default_mode|[PlayMode](home#play-mode)|
    |default_relax|Boolean as Int32|
    |play_style|[PlayStyle](home#play-style)|
    |scoreboard_display_vanilla|Boolean as Int32|
    |scoreboard_display_relax|Boolean as Int32|
    |auto_last_vanilla|[AutoNotification](home#auto-notification)|
    |auto_last_relax|[AutoNotification](home#auto-notification)|

    * Structure below defined in `overwrite`

    |Name|Type|
    |---|---|
    |std|Boolean as Int32|
    |taiko|Boolean as Int32|
    |ctb|Boolean as Int32|
    |mania|Boolean as Int32|
* [403 - Forbidden](commonerror#403---forbidden)
* [404 - Not Found](commonerror#404---not-found)

# Userpage

### Path
```
GET /v1/users/{id}/settings/userpage
PUT /v1/users/{id}/settings/userpage
```

|Name|Type|
|---|---|
|id|Int32|

### Possible responses (GET)
* 200 - Success
    * Retreaves a userpage, corresponded to this `id`

    |Name|Type|
    |---|---|
    |user_id|Int32|
    |userpage|String|
* [404 - Not Found](commonerror#404---not-found)

### Authorization Required (PUT)

### JSON Structure (PUT)

|Name|Type|Required|
|---|---|---|
|userpage|String|Yes|

### Possible responses (PUT)
* 204 - No Content
    * Userpage was successfully updated
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)

# Status

### Path
```
GET /v1/users/{id}/settings/status
PUT /v1/users/{id}/settings/status
```

|Name|Type|
|---|---|
|id|Int32|

### Possible responses (GET)
* 200 - Success
    * Retreaves a userpage, corresponded to this `id`

    |Name|Type|
    |---|---|
    |user_id|Int32|
    |status|String|
* [404 - Not Found](commonerror#404---not-found)

### Authorization Required (PUT)

### JSON Structure (PUT)

|Name|Type|Required|
|---|---|---|
|status|String|Yes|

### Possible responses (PUT)
* 204 - No Content
    * Status was successfully updated
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)

# Avatar

### Path
```
POST /v1/users/{id}/settings/avatar
DELETE /v1/users/{id}/settings/avatar
```

|Name|Type|
|---|---|
|id|Int32|

### Authorization Required

### Body must be filled with image (PUT)

### Possible responses
* 204 - No Content
    * Avatar was successfully updated
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)
* [500 - Internal Server Error](commonerror#500---internal-server-error)
* [503 - Service Unavailable](commonerror#503---service-unavailable)

# Preferences

### Path
```
PUT /v1/users/{id}/settings/preferences
```

|Name|Type|
|---|---|
|id|Int32|

### Authorization Required

### JSON Structure

|Name|Type|Required|
|---|---|---|
|favourite_mode|[PlayMode](home#play-mode)|No|
|favourite_relax|Boolean or Int32|No|
|play_style|[PlayStyle](home#play-style)|No|

### Possible responses
* 204 - No Content
    * Preferences was successfully updated
* [304 - Not Modified](commonerror#304---not-modified)
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)
* [404 - Not Found](commonerror#404---not-found)

# Scoreboard

### Path
```
PUT /v1/users/{id}/settings/scoreboard
```

|Name|Type|
|---|---|
|id|Int32|

### Authorization Required

### JSON Structure

|Name|Type|Required|
|---|---|---|
|preferences|[Preferences](home#preferences)|No|
|auto_last_classic|[AutoNotification](home#auto-notification)|No|
|auto_last_relax|[AutoNotification](home#auto-notification)|No|

### Possible responses
* 204 - No Content
    * Scoreboard was successfully updated
* [304 - Not Modified](commonerror#304---not-modified)
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)
* [404 - Not Found](commonerror#404---not-found)

# Password

### Path
```
PUT /v1/users/{id}/settings/password
```

### Authorization Required

### JSON Structure

|Name|Type|Required|
|---|---|---|
|current_password|String|Yes|
|new_password|String|Yes|

### Possible responses
* 204 - No Content
    * Password was successfully updated
* [304 - Not Modified](commonerror#304---not-modified)
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)
* [404 - Not Found](commonerror#404---not-found)