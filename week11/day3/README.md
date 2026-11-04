# Week 11 — Day 3: Backup, Disaster Recovery & AWS Well-Architected

## Project Overview

Implemented and validated a PostgreSQL logical backup and
recovery lab using Docker, PostgreSQL 18, pg_dump, pg_restore,
and SHA-256 checksums.

Practiced RPO and RTO analysis, simulated post-backup data
loss, and evaluated AWS disaster recovery architectures
against the Well-Architected Reliability pillar.

## Environment

| Component | Configuration |
|---|---|
| Host | Apple Silicon M1 Mac |
| Database container | week11-day3-postgres |
| PostgreSQL | 18.6 |
| Docker image | postgres:18 |
| Host endpoint | 127.0.0.1:5543 |
| Source database | recovery_lab |
| Restore database | recovery_lab_restored |
| Docker volume | week11-day3-pgdata |
| Backup format | PostgreSQL custom archive |
| Backup tool | pg_dump 18.6 |
| Restore tool | pg_restore 18.6 |

The recovery lab used a dedicated PostgreSQL container.
Existing floci RDS instances were not modified.

## 1. Recovery Objectives

### Recovery Point Objective (RPO)

RPO defines the maximum acceptable data-loss window,
expressed as time between an incident and the latest
usable recovery point.

### Recovery Time Objective (RTO)

RTO defines the maximum acceptable time to restore
the required service after a disruption.

RPO is not the same as backup frequency.

RTO includes the time required to restore service,
not merely the duration of the database restore command.

## 2. Backup and Disaster Recovery Strategies

Reviewed:

- Manual RDS snapshots
- Automated RDS backups
- Point-in-time recovery (PITR)
- Backup and restore
- Pilot light
- Warm standby
- Multi-site active/active

The existing floci RDS instances reported a one-day
backup retention period, but no latest restorable time.

No RDS snapshots were returned by the inventory query.

These observations did not establish that working
RDS automated backups or PITR were available in floci.

Therefore, the practical exercise used an isolated
PostgreSQL logical backup and restore workflow.

## 3. Isolated PostgreSQL Environment

Created a dedicated container:

```bash
docker run -d \
  --name week11-day3-postgres \
  --platform linux/arm64 \
  -e POSTGRES_USER=labadmin \
  -e POSTGRES_PASSWORD=day3-local-training-only \
  -e POSTGRES_DB=recovery_lab \
  -p 127.0.0.1:5543:5432 \
  -v week11-day3-pgdata:/var/lib/postgresql \
  --health-cmd="pg_isready -U labadmin -d recovery_lab" \
  --health-interval=5s \
  --health-retries=10 \
  postgres:18


Verification confirmed:
- Container healthy
- PostgreSQL accepting connections
- PostgreSQL server version 18.6
- Database recovery_lab available
The password is a disposable training credential.

A Docker volume provides persistence, but does not
replace independent backups.
4. Initialize Test Dataset
Created the transactions table inside recovery_lab:
CREATE TABLE transactions (
    id INTEGER PRIMARY KEY,
    transaction_type VARCHAR(30) NOT NULL,
    amount NUMERIC(12,2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);


Inserted five initial records inside a transaction.
ID	Transaction	Amount
1	Deposit	50000.00
2	Withdrawal	10000.00
3	Transfer	15000.00
4	Deposit	25000.00
5	Payment	5000.00

Baseline validation:
- Record count: 5
- Total amount: 105000.00
5. Create a Logical Backup
Created a custom-format PostgreSQL backup.
export PGPASSWORD='day3-local-training-only'

pg_dump \
  -h 127.0.0.1 \
  -p 5543 \
  -U labadmin \
  -d recovery_lab \
  -Fc \
  -f week11/day3/backups/recovery_lab_baseline.dump

unset PGPASSWORD


Observed:
- Exit status: 0
- File size: approximately 1.9 KB
- Format: PostgreSQL custom database dump
- Compression: gzip
- PostgreSQL source version: 18.6
Backup created: November 3, 2026, 07:11 WAT.

Inspected the archive:
pg_restore --list \
  week11/day3/backups/recovery_lab_baseline.dump


Verified the archive contains:
- public.transactions table definition
- transactions table data
- transactions primary key constraint
6. Backup Integrity
Calculated the archive SHA-256 hash:
shasum -a 256 \
  week11/day3/backups/recovery_lab_baseline.dump


Observed SHA-256:
20c28b246ad7b6483529347efaef92fee18b747c89292198a379fdfc22068a2e


The checksum matched during the pre-restore check.

A checksum detects changes to file bytes relative to
a trusted earlier checksum. It does not prove that the
archive can reconstruct a functioning database.

Generated backup files are excluded from Git.
7. Restore Into a Separate Database
Confirmed that recovery_lab_restored did not exist.

Created the recovery destination:
docker exec week11-day3-postgres \
  psql -U labadmin -d postgres \
  -v ON_ERROR_STOP=1 \
  -c "CREATE DATABASE recovery_lab_restored OWNER labadmin;"


Restored the backup:
export PGPASSWORD='day3-local-training-only'

pg_restore \
  -h 127.0.0.1 \
  -p 5543 \
  -U labadmin \
  -d recovery_lab_restored \
  --no-owner \
  --no-acl \
  --exit-on-error \
  -v \
  week11/day3/backups/recovery_lab_baseline.dump

unset PGPASSWORD


Observed restore exit status: 0.

Successfully recreated:
- transactions table
- table data
- primary key constraint
The original source database was preserved.

The restore was performed once into an empty destination.
8. Validate Restored Data
Queried the restored database:
SELECT id, transaction_type, amount
FROM transactions
ORDER BY id;

SELECT COUNT(*) AS records, SUM(amount) AS total
FROM transactions;


Observed:
- Restored records: 5
- Restored total amount: 105000.00
Extracted source and restored transaction records using
identical queries ordered by primary key.

Compared the selected business fields using diff.

Result:
PASS: Restored records match original records


The comparison confirmed the five original transaction
records matched for ID, transaction type, and amount.

This did not constitute a full application-level recovery test.
9. Simulate Post-Backup Data Loss
After the backup, inserted two additional records into
the original source database.
ID	Transaction	Amount
6	Deposit	12000.00
7	Payment	3000.00

Compared database states:
Metric	Live source	Restored backup
Records	7	5
Total amount	120000.00	105000.00

Potential data loss when restoring only the baseline:
- Two post-backup transactions
- Total amount: 15000.00
This was a controlled recovery-point simulation.

No actual database failure was triggered.

No measured incident-to-recovery-point duration was
established, so the exercise did not measure achieved RPO.
10. Recovery Timing
Measured a read-only verification query against the
restored database using the shell time command.

Observed elapsed time:
0.241 seconds


This represented database validation query duration,
including Docker command overhead.

It was NOT the total disaster recovery duration
and must not be presented as achieved RTO.

A complete RTO test would include incident detection,
recovery initiation, infrastructure readiness,
data restoration, connectivity, and application validation.
11. AWS Well-Architected Framework
Reviewed all six pillars:
1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability
The Reliability pillar is particularly relevant to
backup, recovery, availability, and fault tolerance.
12. Cross-Region Disaster Recovery Design
Evaluated a hypothetical payment application requiring:
- RPO: 5 minutes
- RTO: 15 minutes
- Recovery from a complete AWS Region outage
Selected warm standby as a suitable candidate.

Proposed controls:
- Smaller operational application in recovery Region
- Appropriate cross-Region data replication
- Replication lag monitoring
- Tested database promotion or failover
- Health-aware traffic routing
- Independent backups
- Region-appropriate secrets, IAM, and KMS configuration
- Transaction reconciliation and duplicate-payment prevention
- Regular disaster recovery drills
Warm standby may satisfy these targets but cannot
guarantee them without workload-specific testing.

Operational complexity, data consistency, and recovery
capacity remain important design tradeoffs.
13. Limitations and Security
- The source and restored databases share one PostgreSQL server.
- Both databases share the same Docker storage volume.
- The local archive is not protected against laptop storage loss.
- Full server-failure recovery was not exercised.
- RDS snapshot restore and PITR were not tested.
- Full application RTO was not measured.
- The source and restore were compared on selected fields.
- No real financial records or production passwords were used.
- Real systems require secure secret handling and off-host backups.
- Production recovery requires validating roles and permissions.
14. Troubleshooting and Lessons
- Verified the recovery target did not exist before restoring.
- Verified the archive checksum before restoration.
- Used --exit-on-error to stop after restore errors.
- Used an isolated destination to preserve source data.
- Distinguished logical backups from physical backups.
- Distinguished a successful restore from meeting RPO/RTO.
- Verified both aggregate results and individual records.
- Recognized that Docker persistence is not backup protection.
- Avoided assuming floci RDS backup settings proved recoverability.
15. Final Outcome
Successfully demonstrated:
- Backup architecture and recovery-objective analysis
- Dedicated PostgreSQL recovery environment
- Logical database backup with pg_dump
- Archive inspection and checksum verification
- Restore with pg_restore
- Data-integrity validation
- Post-backup data-loss simulation
- Recovery timing interpretation
- AWS Well-Architected reliability analysis
- Cross-Region warm standby architecture reasoning
Evidence
- This README
- Day 3 Git exclusions: .gitignore
- Verified terminal outputs from PostgreSQL and Docker
- Local backup archive (not committed to Git)
- Original and restored local lab databases (preserved)
References
- https://www.postgresql.org/docs/current/app-pgdump.html
- https://www.postgresql.org/docs/current/app-pgrestore.html
- https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- https://docs.aws.amazon.com/prescriptive-guidance/latest/dr-standard-edition
