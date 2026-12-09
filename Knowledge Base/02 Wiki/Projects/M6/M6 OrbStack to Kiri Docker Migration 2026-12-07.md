# M6 OrbStack to Kiri Docker Migration 2026-12-07

## Context

Related: [[M6 Operations and Testing]], [[M6 Architecture Overview]].

Read-only Docker inspection on 2026-12-07 found four running containers: cosmosdb-emulator, redis, m3-cosmos and m3-redis. OrbStack is the source context; Kiri context exists, responds with Docker Engine 27.5.1 and has no containers at inspection time.

## Configuration artifacts

Workspace: /Users/hoangnguyen/work/adb/itd-sovops/m6-project

- docker-compose.yaml reproduces the running configuration with pinned image digests, linux/amd64, ports, restart/logging/shared-memory settings and existing volume/network names.
- docker-compose.persistence.yaml adds m6-functions_cosmosdb-runtime-data at /data for Cosmos.
- docker-migration.md documents offline backup, restore and validation commands with explicit source/destination contexts. No migration commands were executed.

## Critical persistence finding

cosmosdb-emulator mounts m6-functions_cosmosdb-data at /cosmosdb-data, but DATA_PATH is /data. /cosmosdb-data was empty; /data held about 355 MB in the container writable layer. Named-volume transfer alone misses this data. Preserve the source container and separately archive /data after a graceful stop, restore it into the additional volume, then use both Compose files on Kiri.

m3-cosmos correctly mounts sovops_m3_cosmos_data at /data (about 570 MB). Redis uses m6-functions_redis-data and sovops_m3_redis_data at /data. The other existing volume is m6-functions_cosmosdb-data. All volumes are external in the generated Compose files, requiring explicit restore before startup.

## Validation and limits

Both configurations pass docker compose config. Automated comparison against inspect matched four images/platforms, effective environment, inherited commands/users, four original mounts, 1,014 port mappings, two networks/subnets/gateways, restart policies, logging and shared-memory sizes. Backup/restore Bash blocks pass bash -n. No containers were stopped or created, and no data was backed up, restored or certified on Kiri. No PR was created.

## Follow-up: m3-cosmos fails on Kiri after image upgrade

Later on 2026-12-07 both Kiri Cosmos containers were configured with vnext-EN20261123, replacing the initial pinned versions. m3-cosmos exited with code 1; cosmosdb-emulator remained running. The source OrbStack daemon was unavailable at this follow-up.

Read-only inspection confirmed /data/db/PG_VERSION is 16 in m3-cosmos and 18 in cosmosdb-emulator. The decisive /logs/pglog.log entry in m3-cosmos is: "The data directory was initialized by PostgreSQL version 16, which is not compatible with this version 18.6." Repeated startup logs show the same failure. The outer "pg_ctl: control file appears to be corrupt" message must not be treated as proof of data corruption; the proven blocker is major-version incompatibility.

m3-cosmos uses sovops_m3_cosmos_data at /data. cosmosdb-emulator still only mounts m6-functions_cosmosdb-data at /cosmosdb-data; /data remains in its writable container layer. Its successful PostgreSQL 18 initialization does not certify migration of the old M6 data.

Recommended recovery preserving the existing M3 database: use the original m3-cosmos image vnext-EN20251223 pinned to sha256:428316f9930035f5ae4c80fbf1560d598bc4a2cc4719fc036dcb5ed57870c728. A deliberate version migration requires a supported data migration/export/import process; do not reset or delete the existing volume to suppress startup errors when retaining data is required. This follow-up only diagnosed the failure: no image, Compose, volume or container state was modified, and recovery was not tested.

## Follow-up: recreating containers did not clear the M3 volume

At the next read-only check, the replacement m3-cosmos container was created at 2026-12-07 14:13:26 UTC (21:13:26 Asia/Ho_Chi_Minh), but its mounted sovops_m3_cosmos_data volume still reported CreatedAt 13:59:54 UTC (20:59:54 local). /data/db/PG_VERSION remained 16, and the new PostgreSQL log at 14:13:28 UTC again explicitly rejected PG16 data under server18.6. The volume creation timestamp is unchanged from the earlier inspection. This proves the current mount still contains PG16 data; it does not establish which deletion command the user ran.

The generated Compose declares volumes external:true, so docker compose down -v does not remove them. Recreating containers therefore keeps the external volume and the incompatibility. A deliberate fresh start must use a genuinely empty volume or explicitly remove the correct Kiri volume after removing its referencing container; the latter destroys M3 data. No reset or deletion was executed by the agent.

## Completed: restore both Cosmos containers to original images

The user explicitly requested the original versions for both M3 and M6. By this time M3 had been reset and was running PostgreSQL 18. Both current containers were gracefully stopped and their /data directories archived before recreation. Backups are under /Users/hoangnguyen/work/adb/itd-sovops/m6-project/docker-migration-backup/before-legacy-20261207T142005Z/: cosmosdb-emulator-data.tar (75,083,776 bytes), m3-cosmos-data.tar (71,302,656 bytes), containers.json and SHA256SUMS. Both archives contain PostgreSQL18 PG_VERSION metadata.

M3 now runs vnext-EN20251223 pinned to sha256:428316f9930035f5ae4c80fbf1560d598bc4a2cc4719fc036dcb5ed57870c728 with new external volume sovops_m3_cosmos_legacy_data at /data. The previous PG18 volume sovops_m3_cosmos_data is retained. M6 now runs vnext-EN20260430 pinned to sha256:4496011376a190b4b70bb56596bfcb51e2a1d0b5c071d8b1a1daf8188f5350ab, retaining its /cosmosdb-data mount and adding m6-functions_cosmosdb-legacy-runtime-data at /data. Both main Compose and persistence override agree on the new M6 runtime volume name.

Both legacy images initialized PostgreSQL16 and passed pg_isready on9712; internal Gateway8081 and Explorer1234 returned HTTP200. Both logs explicitly report PostgreSQL=OK, Gateway=OK, Explorer=OK and fully ready. Their new volumes start fresh; PG18 data has not been migrated to PG16. The old-image /health route returned404; readiness was verified using actual PostgreSQL and Gateway/Explorer checks. Neither Redis container was recreated.

## Completed: PostgreSQL18 data removed by explicit user request

The user requested deletion of the PostgreSQL18 data because it is no longer needed. Verified no container referenced sovops_m3_cosmos_data, then removed that Kiri volume and the entire workspace backup directory docker-migration-backup/before-legacy-20261207T142005Z/ (both /data tar archives, containers.json, SHA256SUMS). Verified the volume and backup directory are absent; both legacy Cosmos containers remain running on their separate PG16 volumes. Earlier statements about retained PG18 backups describe historical state; these backups are no longer available. Current PG16 data and Redis volumes were preserved.
