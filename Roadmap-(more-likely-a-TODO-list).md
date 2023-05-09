This is a non-extensive roadmap for Norman DB

## Commander
- [x] Setup API skeleton
- [ ] Job system for ingestion
- [ ] Schema creation/update/deletion
- [ ] Table creation/update/deletion
- [ ] Setup `Cluster` concept
- [ ] Setup `Tenant` concept
- [ ] Setup the retention management for Segments

## Aqua
- [x] Setup log replication
- [x] Setup initial consensus system
- [ ] Initial folder setup for storing information
- [ ] Schema for metadata

## Broker
- [ ] Setup API skeleton
- [ ] Query endpoints
- [ ] Query system for retrieving data from each Storage service
- [ ] Aggregate results and present it to client
- [ ] Query planning for optimization

## Storage
- [ ] Setup gRPC skeleton for communication with Commander and Broker
- [ ] Setup segment creation (immutability)
- [ ] Zip each new segment to save space
- [ ] Run ingestion jobs
- [ ] Realtime ingestion
- [ ] Offline ingestion
- [ ] Setup deep-storage for segments
- [ ] Indexing system (inverted index, bloom filter, etc)

## Common
- [ ] UI for Query
- [ ] UI for Admin work
