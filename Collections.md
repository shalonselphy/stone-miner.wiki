# Collections

- should save to Document-oriented DB

## lodestone_characters

- object for detect character activities
  - ~with no activity, json hash value should be same value~ => this responsibility moved to logs and function

|Name|Type|
|---|---|
|dc_id|int|
|world_id|int|
|first_name|string|
|last_name|string|
|profile|object|
|equipments|object|
|levels|object|
|mount_ids|array|
|minion_ids|array|
|achivement_point|int(optional)|

### profile

|Name|Type|
|---|---|
|title_id|int|
|race_id|int|
|clan_id|int|
|gender_id|int|
|birth_month|int|
|birth_day|int|
|deity_id|int|
|city_state_id|int|
|classjob_id|int|
|classjob_level|int|
|gc_id|int(optional)|
|gc_rank_id|int(optional)|
|fc_id|string(optional)|
|intro|string(optional)|

## equipments

|Name|Type|
|---|---|
|arms|string|
|s1|string|
|s2|string|
|s3|string|
|s4|string|
|s5|string|
|s6|string|
|s7|string|
|s8|string|
|s9|string|
|s10|string|
|s11|string|
|s12|string|
|s13|string|

## levels

|Name|Type|
|---|---|
|pld|int|
|war|int|
|drk|int|
|whm|int|
|sch|int|
|ast|int|
|mnk|int|
|drg|int|
|nin|int|
|sam|int|
|brd|int|
|mch|int|
|brm|int|
|smn|int|
|rdm|int|
|blu|int|
|crp|int|
|bsm|int|
|arm|int|
|gsm|int|
|ltw|int|
|wvr|int|
|arc|int|
|cul|int|
|min|int|
|btn|int|
|fsh|int|