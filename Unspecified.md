# Leaderboard

### Path
```
GET /v1/leaderboard
```

### Query

|Name|Type|Required|Default|
|---|---|---|---|
|mode|[PlayMode](home#play-mode)|No|0|
|relax|Boolean|No|false|
|page|[Page](home#pagination)|No|0|
|length|[Length](home#pagination)|No|50|

### Possible responses
* 200 - Success
    * Retreaves list of best players, depends on `mode` and `relax`

    |Name|Type|
    |---|---|
    |id|Int32|
    |username|String|
    |country|String|
    |ranked_score|Int64|
    |accuracy|Float|
    |pp|Int32|
    |global_rank|Int32|
* [400 - Bad Request](commonerror#400---bad-request)