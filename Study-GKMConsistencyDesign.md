This page aim to define GeoKretyMap (GKM) consistency check job: [issue#328](https://github.com/geokrety/geokrety-website/issues/328)

## A new stateless microservice

GKM Consistency check represent an entity as itself, a brick of service, a microservice, it has it's own life.

A new dedicated subproject must be created in geokrety organization to avoid mixing this with the website code.

This service must have read-only access to the GeoKrety database.

It can be written in any language, not necessarily php as the website.

## Design of a job

Started by **job configuration**, the goal of a **job** is to execute a batch that advance or finish a **roll**.

More than one job could be necessary to end a roll.

More than one job could be executed at a time.

At job start time, a batch is defined to select the part of data to analyse :
- If some data stays to end a roll, then a **SyncState** must be created/updated (atomic operation) for the other jobs.
- If a job is triggered with an ended roll as SyncState, a new roll is started if and only if the roll min interval day is reached. rollId is incremented.


### job configuration

Job configuration is the set of all config/parameters/attributes used as consistency check business logic input:
- (from geokrety database) current `gk-geokrety` table
- a job startup trigger (a cron entry config)
- job `config` entries:

*config*:
- `gkm_consistency_max_duration_sec` : a job max duration in seconds   // TBD maybe instead of splitting job by duration, need to split by workload to allow multiple instances at a time
- `gkm_consistency_max_batch_size`: a batch size is geokrety select limit
- `gkm_consistency_roll_min_days`: min days limit between rolls
- `gkm_api_endpoint`: GeoKretyMap API endpoint

### job SyncState

A sync state object defines the current consistency check status:
- it could be null (very first time), else it could be stored on redis,
- this data is not production sensitive, because if we loose it, that's not a problem, because we start over from the beginning

`SyncState` attributes:
- `rollId` : current roll identifier, from 10_000 to 19_999. A rollId is incremented by 1 when a roll is finished. If an incremented rollId is out of range, then min value must be used.
- `timestamp` : define the current geokrety offset to use (geokrety max creation date). When a batch select gives 0 result with timestamp as max creation date, then the roll is finished, timestamp is set to null, and we need to restart from scratch (last created geokrety from now as first batch).


## Design of a roll and batches

A roll is defined by the check of all geokrety table entries.
This check is done by one or more batches (depend of data and `gkm_consistency_max_batch_size` (as X)):
- We start by using current datetime and a selecting X geokrety order by creation date desc.
- X is max batch size, 
- A batch will compare this X geokrety with remote GKM state using GKM API (cf dedicated section).
- A new log entry is created each time an unsync geokrety is detected 

When a batch is finished, then 
- `timestamp` is set to geokrety min creationdate. This `timestamp` is then used as max timestamp for the next job.
- a new log entry is added with batch result : sum of geokrety analyzed, sum of unsync geokrety

## End of a roll

We considers a end of a roll when a new batch gives no result.
We need to create a new log entry, and update SyncState with `null` value as `timestamp`

## Admin point of view

Admin page should inlude:
- N links to the last roll output (external service)

Grafana should include
- view of unsync geokrety count over the time

TODO /ToBeDefined/ how to measure geokrety that are continuously unsync (io seek?)


## Compare Geokrety with GKM entries

The following geokrety informations will be used to compare `gk-geokrety` entry with related GKM API call:
- id 
- dateMoved
- ownerName
- ownerId
- distanceTraveledKm
- waypointCode
- state
- typeId
- positionLat
- positionLon
- imageSrc
- name 
- lastMoveId 

( need to progress a little on analysis to complete this section)


## Job outputs (result)
As this service could be run on multiple instances, service must push logs to minio. (more details to come)

Each produced logs must embed a tag corresponding to the current business logic, so when applicable
- rollId
- geokretyId
- state