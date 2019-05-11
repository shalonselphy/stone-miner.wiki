# Tables

## character_counts

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK AI|O|
|value|BIGINT|NOT NULL||

## dug_character_logs

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|BIGINT|PK AI|O|
|queue_priority|TINYINT|NOT NULL||
|queued_by|VARCHAR(64)|NOT NULL||
|dug_at|DATETIME|NOT NULL|O|
|character_id|INT|NOT NULL|O|
|dug_character_json_id|BIGINT|FK(dug_character_jsons.id)|O|
|dug_character_json_hash|CHAR(32)|O|

## characters

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK|O|
|dc_id|
|world_id|int|
|first_name|string|
|last_name|string|