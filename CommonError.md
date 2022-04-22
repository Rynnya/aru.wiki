This page will describe every common error that can happend when working with API

# Error Structure

|Name|Type|Always present|
|---|---|---|
|code|Int32|No|
|message|String|Yes|

## 304 - Not Modified
This means what it's means - user data wasn't modified by any means and thus this code was returned

## 400 - Bad Request
There's several ways why this can happend

Here's a list of all errors of this type:
* mania don't have relax mode
    * You combined Mania Play Mode and Relax together
* invalid json body
    * Drogon was trying to read your request, but body was malformed and thus cannot be properly readed
* missing required information
    * Some information isn't there. In brackets you can see all required properties
* invalid avatar size
    * Your avatar is so big or you simply doesn't send anything

## 403 - Forbidden
You not allowed to do this thing

Here's a list of most commons errors of this type:
* invalid credentials
    * You where trying to log in with wrong credentials or as wrong user
* wrong login
    * Same as `invalid credentials`
* you cannot login as shiro
    * That's right, you cannot login as bot, because you a human!
* provided password isn't actual user password
    * When changing password, you actually need your original password in order to change current
    * If you doesn't remember current password - sadly, but there's no other way to recover it, other than contacting administrator (in future will be added method to reset your password through email)

This error mostly has a full-filled description of what happend

## 404 - Not Found
Same as `304` - means what it's means - `something` wasn't found<br>

Here's a list of all errors of this type:
* beatmap not found
    * You can try to upload beatmap into our server by using mirror
* user not found
    * This user doesn't exist on server (or it's banned/restricted)

## 500 - Internal Server Error
Something went wrong when trying to handle your request

Here's a list of all errors of this type:
* cannot delete avatar
    * Server, for some reasons, cannot delete user avatar
    * This is a administrator problem, and in order to solve this you must adjust your permissions on machine, where API is running

## 501 - Not Implemented
Currently this path doesn't work, but will in future

## 503 - Service Unavailable
For some reasons (mostly because of bad configuration) this service unavailable

Here's a list of all errors of this type:
* avatar changing currently unavailable
    * This is a administrator problem, and in order to solve this you must specify valid folder for avatars