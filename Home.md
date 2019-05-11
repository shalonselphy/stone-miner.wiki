# Function Flows

## Dig new characters

1. Schedule `DigCharacterCountFunction` to dig and create `stone-miner-dig-normal-priority-character-queue` for all new characters.
2. Queue `stone-miner-dig-normal-priority-character-queue` triggers `DigNomalPriorityCharacterFunction` that inserts `dug_character_logs` and `dug_character_jsons` and upsert `characters`

### 1. DigCharacterCountFunction

1. fetch latest character counts from `character_counts`
1. access order by order while 10 characters all not found
1. insert `character_counts`
1. create `stone-miner-dig-normal-priority-character-queue` for all characters where id not found on `dug_character_logs`

### 2. DigNormalPriorityCharacterFunction

1. dig character details and save results to `dug_character_logs` and `dug_character_jsons`
1. upsert `characters` if need
1. dig character achivements and save results to `character_achivements` if need

## Dig high priority characters

1. Schedule `QueueDigHighPriorityCharactersFunction` to create `stone-miner-dig-high-priority-character-queue` for high priority characters order by last dug date asc limit `10000`.
2. Queue `stone-miner-dig-high-priority-character-queue` triggers `DigHighPriorityCharacterFunction` that inserts `dug_character_logs` and `dug_character_jsons` and upsert `characters`

### Who is high piority character?

- Once manually reserved.
- Last (achivement) activity in 1 weeks.

## Manually reserved dig character

1. Queue `stone-miner-dig-highest-priority-character-queue` triggers `DigHighestPriorityCharacterFunction` that inserts `dug_character_logs` and `dug_character_jsons` and upsert `characters`



# Queues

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

# Documents

## dug_character_jsons

- should save to Document-oriented DB
- object for detect character activities
  - with no activity, json hash value should be same value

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

## xxxxx

|Name|Type|Attributes|
|---|---|---|---|
|world_id|INT|NOT NULL||
|first_name|VARCHAR(15)|NOT NULL||
|last_name|VARCHAR(15)|NOT NULL||
|title_id|INT|NOT NULL||
|race_id|TINYINT|NOT NULL||
|clan_id|TINYINT|NOT NULL||
|gender_id|TINYINT|NOT NULL||
|birthday_month|TINYINT|NOT NULL||
|birthday_day|TINYINT|NOT NULL||
|patron_deity_id|TINYINT|NOT NULL||
|city_state_id|TINYINT|NOT NULL||
|grand_company_id|TINYINT|||
|grand_company_rank_id|TINYINT|||
|free_company_id|VARCHAR(20)|||
|selfintroduction|VARCHAR(64)|||
|current_classjob_id|TINYINT|NOT NULL||
|current_classjob_level|TINYINT|NOT NULL||
|arms_item_hash|CHAR(11)|NOT NULL||
|equip_slot_01_item_hash|CHAR(11)|||
|equip_slot_02_item_hash|CHAR(11)|||
|equip_slot_03_item_hash|CHAR(11)|||
|equip_slot_04_item_hash|CHAR(11)|||
|equip_slot_05_item_hash|CHAR(11)|||
|equip_slot_06_item_hash|CHAR(11)|||
|equip_slot_07_item_hash|CHAR(11)|||
|equip_slot_08_item_hash|CHAR(11)|||
|equip_slot_09_item_hash|CHAR(11)|||
|equip_slot_10_item_hash|CHAR(11)|||
|equip_slot_11_item_hash|CHAR(11)|||
|equip_slot_12_item_hash|CHAR(11)|||
|equip_slot_13_item_hash|CHAR(11)|||
|classjob_pld_level|SMALLINT|NOT NULL||
|classjob_war_level|SMALLINT|NOT NULL||
|classjob_drk_level|SMALLINT|NOT NULL||
|classjob_whm_level|SMALLINT|NOT NULL||
|classjob_sch_level|SMALLINT|NOT NULL||
|classjob_ast_level|SMALLINT|NOT NULL||
|classjob_mnk_level|SMALLINT|NOT NULL||
|classjob_drg_level|SMALLINT|NOT NULL||
|classjob_nin_level|SMALLINT|NOT NULL||
|classjob_sam_level|SMALLINT|NOT NULL||
|classjob_brd_level|SMALLINT|NOT NULL||
|classjob_mch_level|SMALLINT|NOT NULL||
|classjob_brm_level|SMALLINT|NOT NULL||
|classjob_smn_level|SMALLINT|NOT NULL||
|classjob_rdm_level|SMALLINT|NOT NULL||
|classjob_blu_level|SMALLINT|NOT NULL||
|classjob_crp_level|SMALLINT|NOT NULL||
|classjob_bsm_level|SMALLINT|NOT NULL||
|classjob_arm_level|SMALLINT|NOT NULL||
|classjob_gsm_level|SMALLINT|NOT NULL||
|classjob_ltw_level|SMALLINT|NOT NULL||
|classjob_wvr_level|SMALLINT|NOT NULL||
|classjob_arc_level|SMALLINT|NOT NULL||
|classjob_cul_level|SMALLINT|NOT NULL||
|classjob_min_level|SMALLINT|NOT NULL||
|classjob_btn_level|SMALLINT|NOT NULL||
|classjob_fsh_level|SMALLINT|NOT NULL||

# Masters

## character_races

|Value|Desc(ja)|Desc(en)|Desc(de)|Desc(fr)|
|---|---|---|---|---|
|1|ヒューラン||||
|2|エレゼン||||
|3|ララフェル|||
|4|ミコッテ|||
|5|ルガディン|||
|6|アウラ|||
|7|ヴィエラ|||

## character_clans

|Value|Desc(ja)|Desc(en)|Desc(de)|Desc(fr)|
|---|---|---|---|---|
|1|ミッドランダー||||
|2|ハイランダー||||
|3|フォレスター||||
|4|シェーダー||||
|5|プレーンフォーク||||
|6|デューンフォーク||||
|7|サンシーカー||||
|8|ムーンキーパー||||
|9|ゼーヴォルフ||||
|10|ローエンガルデ||||
|11|アウラ・レン||||
|12|アウラ・ゼラ||||
|13|ラヴァ・ヴィエラ||||
|14|ヴィナ・ヴィエラ||||

## character_genders

|Value|Desc(ja)|Desc(en)|Desc(de)|Desc(fr)|
|---|---|---|---|---|
|1|♂||||
|2|♀||||

## character_city_states

|Value|Desc(ja)|Desc(en)|Desc(de)|Desc(fr)|
|---|---|---|---|---|
|1|リムサ・ロミンサ||||
|2|グリダニア||||
|3|ウルダハ||||

# Others

- Considering massive dug results data log should be Document-oriented DB not RDBMS...
