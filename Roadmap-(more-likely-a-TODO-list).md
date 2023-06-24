This is a non-extensive roadmap for Norman DB

## Commander
- [x] Setup API skeleton
- [x] Job system for ingestion
- [ ] State Machine Replication for recovery
- [ ] Schema creation/update/deletion
- [ ] Table creation/update/deletion
- [ ] Setup `Cluster` concept
- [ ] Setup `Tenant` concept
- [ ] Setup the retention management for Segments
- [ ] Leader election for multiple `Commander` services
- [ ] Segment replication on multiple `Storage` servers
- [ ] Rebalancing coordination of segments
- [ ] Coordinate and update the list of segments to be "used" for querying
- [ ] System to "drop" the segments 
- [ ] Scheduler of compaction process

## Broker
- [x] Setup API skeleton
- [ ] Query endpoints
- [ ] Query system for retrieving data from each Storage service
- [ ] Aggregate results and present it to client
- [ ] Query planning for optimization

## Storage
- [x] Setup gRPC skeleton for communication with Commander and Broker
- [x] Setup segment creation (immutability)
- [x] Use Apache Parquet to store new segment to save space
- [x] Run ingestion jobs
- [x] Realtime ingestion
- [ ] Offline ingestion
- [ ] Setup deep-storage for segments
- [ ] Tiered storage
  - [ ] `hot` segments are in memory cache - Apache Arrow is sufficient perhaps?
  - [ ] `warm` segments are in the local storage
  - [ ] `cold` segments are stored in a blob storage like (S3, GCP Storage, Azure Blob Storage) 
- [ ] Indexing system (inverted index, range index, etc)
- [ ] Bloom/Cuckoo filter implementation
- [ ] Segment Compaction system
- [ ] Segment caching

## Common
- [ ] UI for Query
- [ ] UI for Admin work
