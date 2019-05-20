This page aim to define GeoKretyMap consistency check job.

## Definitions

### SynState

A sync state object defines the current consistency check status.
 
It could be null (very first time), else it is stored in temporary cache file on disk.

`SyncState` attributes:
- rollId : current roll identifier, from 10_000 to 19_999. A rollId is incremented by 1 when a roll is finisehd (timestamp is <= 0). If an incremented rollId is out of range, then  min value is used.
- timestamp : define the current geokrety offset to use (geokrety creation date). When a batch select give 0 result with the current timestamp, then the roll is finished, timestamp is set to null, and we need to restart from scratch (last created geokrety as first batch).
- last_roll_finished_timestamp: null if a roll is still in progress, else timestamp value of the last finished roll.

### SynParameters

A sync parameters is defined by the set of all config/parameters/attributes used as consistency check business logic input.

SyncParameters:
- current gk-geokrety table
- a job startup trigger (a cron entry config)
- konfig entries:
-- a job max duration in seconds
-- a batch size X (geokrety select limit)
-- a roll min interval day
-- a number of roll history to keep as Y
-- an output log directory
-- a GeoKretyMap API endpoint

## Design of a job

Started by cron configuration, the goal of a job is to start and try to finish a roll in the limit of max duration.

If a roll couldn't be finished in the limit, a SyncState is produced and stored for the next job.
When the roll is finished, a SyncState is produced with `last_roll_finished_timestamp` set to the current datetime and null as `timestamp`

if a job is triggered with an ended roll as SyncState, a new roll is started if and only if the roll min interval day is reached.

## Design of a roll and batches

A roll is defined by the check of all geokrety table entries.
This check is done by one or more batches (depend of X):
- We start by using current datetime and a selecting X geokrety order by creation date desc.
- X is max batch size, 
- A batch will compare this X geokrety with remote GKM state using GKM API (cf dedicated section),

When a batch is finished:
- the min timestamp is stored and used as max timestamp for the next batch iteration.
- a new batch could start if and only if the job max duration seconds is not reached.

We considers a end of a roll when a new batch gives no result.

## Design of admin page: new sync section

Admin page should inlude:
- array of last Y roll
- for each roll: state, number of handled geokrety, number of unsync geokrety (with reminder to the output rollId directory log


## Compage Geokrety with GKM entries

(TBD)