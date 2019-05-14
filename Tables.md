# Tables

## character_counts

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK AI|O|
|value|BIGINT|NOT NULL||

- `sequelize model:create --underscored --name character_counts --attributes "value:bigint"`

## character_dig_logs

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|BIGINT|PK AI|O|
|queue_priority|TINYINT|NOT NULL||
|queued_by|VARCHAR(64)|NOT NULL||
|dug_at|DATETIME|NOT NULL|O|
|character_id|INT|NOT NULL|O|
|character_data_hash|CHAR(32)||O|

## characters

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK|O|
|dc_id|INT|NOT NULL|O|
|world_id|INT|NOT NULL|O|
|first_name|VARCHAR(15)|NOT NULL|O|
|last_name|VARCHAR(15)|NOT NULL|O|
|achivement_point|INT||O|

## character_achivement_histories

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK AI|O|
|character_id|INT|FK(characters.id)|O|
|taken_at|DATE|NOT NULL|O|
|achivement_id|INT|FK(achivements.id)|O|

## daily_achivement_totals

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK AI|O|
|date|DATE|NOT NULL|O|
|achivement_id|INT|FK(achivements.id)|O|
|taker_count|INT|NOT NULL|O|
|character_count|INT|NOT NULL|O|


