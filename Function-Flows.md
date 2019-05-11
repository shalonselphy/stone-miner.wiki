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
1. dig character achivements and save results to `character_achivement_histories` if need

## Dig high priority characters

1. Schedule `QueueDigHighPriorityCharactersFunction` to create `stone-miner-dig-high-priority-character-queue` for high priority characters order by last dug date asc limit `10000`.
2. Queue `stone-miner-dig-high-priority-character-queue` triggers `DigHighPriorityCharacterFunction` that inserts `dug_character_logs` and `dug_character_jsons` and upsert `characters`

### Who is high piority character?

- Once manually reserved.
- Last (achivement) activity in 1 weeks.

## Manually reserved dig character

1. Queue `stone-miner-dig-highest-priority-character-queue` triggers `DigHighestPriorityCharacterFunction` that inserts `dug_character_logs` and `dug_character_jsons` and upsert `characters`

## Total daily achivement takens

1. Schedule `TotalDailyStatsFunction` that total daily stats and inserts `daily_achivement_totals `