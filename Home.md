# Function Flows

1. Schedule `DigCharacterCountFunction` to dig and create `stone-miner-dig-normal-priority-character-queue` for all new characters.

## 1. DigCharacterCountFunction

1. fetch latest character counts from `character_counts`
1. access order by order while 10 characters all not found
1. insert `character_counts`
1. create `stone-miner-dig-normal-priority-character-queue` for all characters where id not found on `character_dig_results`

# Queues

# Tables

## character_counts

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|INT|PK|O|
|value|BIGINT|NOT NULL||

## character_dug_results

|Name|Type|Attributes|Index|
|---|---|---|---|
|id|BIGINT(11)|PK|O|
|character_id|INT|NOT NULL|O|
|queue_priority|INT|NOT NULL||
|queued_by|VARCHAR(64)|NOT NULL||
|dug_at|DATETIME|NOT NULL|O|
|first_name|VARCHAR(15)|NOT NULL||
|last_name|VARCHAR(15)|NOT NULL||
|world_id|INT|NOT NULL||


# Others

- Considering massive dug results data log should be Document-oriented DB not RDBMS...





