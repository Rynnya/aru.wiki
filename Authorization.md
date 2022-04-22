# Register

### Path
```
POST /v1/register
```

### JSON Structure

|Name|Type|Required|
|---|---|---|
|username|String|Yes|
|password|String|Yes|
|email|String|Yes|

### Possible responses
* 200 - Success
    * User profile was successfully created

        |Name|Type|
        |---|---|
        |id|Int32|
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)

# Login

### Path
```
POST /v1/login
```

### Authorization Required (JSON can be used to login without token)

### JSON Structure

|Name|Type|Required|
|---|---|---|
|username|String|Yes|
|password|String|Yes|

### Possible responses
* 200 - Success
    * User successfully logged in

    |Name|Type|
    |---|---|
    |id|Int32|
* [400 - Bad Request](commonerror#400---bad-request)
* [403 - Forbidden](commonerror#403---forbidden)
