# Basic Metadata

### Path
```
GET /v1/users/{1}
```

|Name|Type|
|---|---|
|id|Int32|

### Query

|Name|Type|Required|Default|
|---|---|---|---|
|mode|[PlayMode](Home#Play-Mode)|No|0|
|relax|Boolean|No|false|

### Possible Responses
* 200 - Success
    * Retreaves a user information, corresponded to this `id`, depends on `mode` and `relax`

    |Name|Type|
    |---|---|
    |id|Int32|
    |username|String|
    |country|String|
    |status|String|
    |default_mode|[PlayMode](Home#Play-Mode)|
    |default_relax|Boolean as Int32|
    |global_rank|Int32|
    |ranked_score|Int64|
    |accuracy|Float|
    |pp|Int32|
    |play_count|Int32|
* [400 - Bad Request](commonerror#400---bad-request)
* [404 - Not Found](commonerror#404---not-found)

# Full Metadata

### Path
```
GET /v1/users/{1}/full
```

|Name|Type|
|---|---|
|id|Int32|

### Query

|Name|Type|Required|Default|
|---|---|---|---|
|mode|[PlayMode](home#play-mode)|No|0|
|relax|Boolean|No|false|

### Possible Responses
* 200 - Success
    * Retreaves a user information, corresponded to this `id`, depends on `mode` and `relax`

    |Name|Type|
    |---|---|
    |id|Int32|
    |username|String|
    |registration_date|[TimeString](home#timestring)|
    |latest_activity|[TimeString](home#timestring)|
    |country|String|
    |status|String|
    |play_style|[PlayStyle](home#play-style)|
    |default_mode|[PlayMode](home#play-mode)|
    |default_relax|Boolean as Int32|

    * Structure below defined in `stats`

    |Name|Type|
    |---|---|
    |global_rank|Int32|
    |ranked_score|Int64|
    |total_score|Int64|
    |accuracy|Float|
    |pp|Int32|
    |play_count|Int32|
    |play_time|Int32|
    |total_hits|Int64|
    |level|[Level](home#level)|
    |A|Int32|
    |S|Int32|
    |SH|Int32|
    |X|Int32|
    |XH|Int32|
* [400 - Bad Request](commonerror#400---bad-request)
* [404 - Not Found](commonerror#404---not-found)

# Scores

### Path
```
GET /v1/users/{id}/scores/best
GET /v1/users/{id}/scores/recent
GET /v1/users/{id}/scores/first
```

|Name|Type|
|---|---|
|id|Int32|

### Query

|Name|Type|Required|Default|
|---|---|---|---|
|mode|[PlayMode](home#play-mode)|No|0|
|relax|Boolean|No|false|
|page|[Page](home#pagination)|No|0|
|length|[Length](home#pagination)|No|50|

### Possible Responses
* 200 - Success
    * Retreaves a list of scores with a basic information about beatmap
    * **Please note that list can be empty if no scores was found**

    |Name|Type|
    |---|---|
    |id|Int32|
    |user_id|Int32|
    |rank|Int32|
    |score|Int64|
    |max_combo|Int32|
    |full_combo|Boolean|
    |mods|Int64|
    |count_300|Int32|
    |count_100|Int32|
    |count_50|Int32|
    |count_geki|Int32|
    |count_katu|Int32|
    |count_miss|Int32|
    |date|[TimeString](home#timestring)|
    |epoch|Int64|
    |mode|[PlayMode](home#play-mode)|
    |accuracy|Float|
    |pp|Float|
    
    * Structure below defined in `beatmap`

    |Name|Type|
    |---|---|
    |beatmap_id|Int32|
    |beatmapset_id|Int32|
    |beatmap_md5|String|
    |artist|String|
    |title|String|
    |difficulty_name|String|
    |creator|String|
    |cs|Float|
    |ar|Float|
    |od|Float|
    |hp|Float|
    |max_combo|Int32|
    |hit_length|Int32|
    |ranked_status|[RankedState](home#ranked-status)|
    |ranked_status_frozen|[RankedFrozen](home#frozen-ranked)|
    |latest_update|[TimeString](home#timestring)|
    |difficulty|Float|
* [400 - Bad Request](commonerror#400---bad-request)
* [404 - Not Found](commonerror#404---not-found)