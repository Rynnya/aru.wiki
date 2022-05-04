Welcome to the aru wiki!

Here you can find what every path does and what required to perform it properly

# Input types
### Any of this types can present in requests if allowed

* JSON Structure
    * Combined with non-GET requests, requires JSON body
* Query
    * Combined with GET requests
* Path
    * Combined with ANY requests, mostly defined as `Int32`, always required

# Authorization

If current path requires user authorization, it will have this text in it:
### Authorization Required

Authorization can be provided by `yukime_session` cookie (only from website) or by using `Authorization` header (everywhere)<br>
Any additional information will be provided in brackets after text

# Types

### Play Mode
Defined as `Int32`, can be any value between 1 and 4 (including)

### Play Style
Defined as `Int32`, but it's actually represents a bit array of different devices
|Name|Value|
|---|---|
|Mouse|1 (2^0)|
|Tablet|2 (2^1)|
|Keyboard|4 (2^2)|
|Touchscreen|8 (2^3)|

For example, player with mouse and keyboard will have `5` (`4` from Keyboard and `1` from Mouse)

### Ranked Status
Defined as `Int32`, and can have 7 values:
|Name|Value|
|---|---|
|Unknown|-2|
|Unsubmitted|-1|
|Latest Pending|0|
|Needs Update|1 (currently behaves same as Ranked)|
|Ranked|2|
|Approved|3|
|Qualified|4 (currently behaves same as Loved)|
|Loved|5|

### Frozen Ranked
Defined as `Boolean`, but will be displayed as `Int32`<br>
This only applies to current server, and if this value is `1`, then current ranking state will NOT change when beatmap will be updated on official server<br>
If `0` - ranked state will be updated

### Pagination
Both `page` and `length` defined as `Int32`, but `length` can only be between 1 and 100 and `page` cannot be negative

### Timestring
Represents string with time format of `2000-12-27 17:49:51`

### Level
Defined as `Double`, thus can be converted into actual level value and percentage

### Auto Notification
Defined as `Int32`, and can represent three values:
|Name|Value|Description|
|---|---|---|
|Disabled|0|Messages about stats update will not be displayed|
|Notification|1|You will receive a new pp value for this score|
|Bot Message|2|You will receive a bot message in PM with all statistics about this score|

### Preferences
Defined as `Int32`, but it's actually represents a bit array of different properties
|Value|Description|
|---|---|
|1 (1 << 0)|Currently not implemented (Will be scoreboard output type for Classic mode)|
|2 (1 << 1)|Currently not implemented (Will be scoreboard output type for Relax mode)|
|4 (1 << 2)|Determines if score can be overwritten by total score value and not only by pp (osu!)|
|8 (1 << 4)|Determines if score can be overwritten by total score value and not only by pp (osu!taiko)|
|16 (1 << 5)|Determines if score can be overwritten by total score value and not only by pp (osu!ctb)|
|32 (1 << 6)|Determines if score can be overwritten by total score value and not only by pp (osu!mania)|
|64 (1 << 7)|Determines in which mode to show user statistics (Classic or Relax) (Cannot be combined with Mania)|