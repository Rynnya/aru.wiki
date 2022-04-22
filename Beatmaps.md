# Beatmapset

### Path
```
GET /v1/beatmapset/{id}
```

|Name|Type|
|---|---|
|id|Int32|

### Possible responses
* 200 - Success
    * Retreaves a list of beatmaps, corresponded to this `beatmapset_id`
    * **Please note that list can be empty if beatmapset wasn't found**

    |Name|Type|
    |---|---|
    |beatmap_id|Int32|
    |beatmapset_id|Int32|
    |beatmap_md5|String|
    |artist|String|
    |title|String|
    |version|String|
    |creator|String|
    |count_normal|Int32|
    |count_slider|Int32|
    |count_spinner|Int32|
    |max_combo|Int32|
    |ranked_status|[RankedState](home#ranked-status)|
    |latest_update|[TimeString](home#timestring)|
    |bpm|Int64|
    |hit_length|Int32|
    |difficulty|Float|
    |cs|Float|
    |ar|Float|
    |od|Float|
    |hp|Float|
    |mode|[PlayMode](home#play-mode)|

# Beatmapset Ranking

### Path
```
POST /v1/beatmapset/{id}/rank
```

|Name|Type|
|---|---|
|id|Int32|

### Authorization Required

### JSON Structure

|Name|Type|Required|
|---|---|---|
|rank|[RankedState](home#ranked-status)|Yes|

### Possible Responses
* [501 - Not Implemented](commonerror#501---not-implemented)

# Beatmap

### Path
```
GET /v1/beatmap/{id}
```

|Name|Type|
|---|---|
|id|Int32|

### Possible responses
* 200 - Success
    * Retreaves a beatmap, corresponded to this `beatmap_id`

    |Name|Type|
    |---|---|
    |beatmap_id|Int32|
    |beatmapset_id|Int32|
    |beatmap_md5|String|
    |artist|String|
    |title|String|
    |version|String|
    |creator|String|
    |count_normal|Int32|
    |count_slider|Int32|
    |count_spinner|Int32|
    |max_combo|Int32|
    |ranked_status|[RankedState](home#ranked-status)|
    |latest_update|[TimeString](home#timestring)|
    |bpm|Int64|
    |hit_length|Int32|
    |difficulty|Float|
    |cs|Float|
    |ar|Float|
    |od|Float|
    |hp|Float|
    |mode|[PlayMode](home#play-mode)|
* [404 - Not Found](commonerror#404---not-found)

# Beatmap Leaderboard

### Path
```
GET /v1/beatmap/{id}/leaderboard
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
    * Retreaves a list of basic player stats on this beatmap, corresponded to this `beatmap_id`
    * **Please note that list can be empty if no scores was submitted to this beatmap**

    |Name|Type|
    |---|---|
    |user_id|Int32|
    |rank|Int32|
    |username|String|
    |country|String|
    |score|Int64|
    |pp|Float|
    |accuracy|Float|
    |count_300|Int32|
    |count_100|Int32|
    |count_50|Int32|
    |count_miss|Int32|
    |max_combo|Int32|
    |mods|Int64|
* [400 - Bad Request](commonerror#400---bad-request)
* [404 - Not Found](commonerror#404---not-found)

# Beatmap Ranking

### Path
```
POST /v1/beatmap/{id}/rank
```

|Name|Type|
|---|---|
|id|Int32|

### Authorization Required

### JSON Structure

|Name|Type|Required|
|---|---|---|
|rank|[RankedState](home#ranked-status)|Yes|

### Possible Responses
* [501 - Not Implemented](commonerror#501---not-implemented)