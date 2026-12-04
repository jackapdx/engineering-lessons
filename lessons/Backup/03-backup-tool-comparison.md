---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [database, backup, postgres, wal-g, pgbackrest, barman, comparison, trade-offs]
prerequisites: [database-backup-fundamentals, wal-g-deep-dive]
---

# Backup Tool Comparison: WAL-G vs pgBackRest vs Barman (เปรียบเทียบเครื่องมือสำรองฐานข้อมูล)

---

## ปฐมนิเทศ (Orient)

"ใช้ WAL-G" "ไม่ pgBackRest สิ" "Barman ดีกว่าเพราะ enterprise" การเถียงเรื่อง backup tool มักจบที่การเลือกตามความคุ้นเคย ไม่ใช่ตาม context ความจริงคือ **ไม่มี tool ไหนดีที่สุด มีแต่ tool ที่ trade-off คนละชุด** และถ้าเลือกผิด อาจ restore ไม่ได้ตอนเกิด disaster จริง

บทนี้วาง WAL-G, pgBackRest และ Barman เทียบกัน ไม่ได้หาผู้ชนะ แต่ให้คุณเลือกได้ตามขนาดฐานข้อมูล ขนาดทีม infrastructure และ business requirements

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณเป็น Lead Infrastructure Engineer ในทีม 8 คน ดูแล PostgreSQL clusters 12 ตัว (self-hosted, bare-metal) ขนาดตั้งแต่ 200GB ถึง 4TB ทั้งหมดรันระบบการเงินที่ต้องการ audit trail สมบูรณ์ โดยมีข้อกำหนดดังนี้
>
> - **RPO:** 0 (ห้ามเสียข้อมูลแม้วินาทีเดียว เพราะ financial compliance)
> - **RTO:** < 1 ชั่วโมง
> - **Storage budget:** $2,000/เดือน (รวมทั้ง 12 clusters)
> - **ทีม:** DBA 2 คน, DevOps 3 คน, SRE 1 คน
> - **Geography:** 2 data centers (primary + DR)
>
> **ข้อจำกัดเพิ่มเติม:**
> - ฐานข้อมูล 4TB ใช้เวลา full backup ~6 ชั่วโมง
> - Network ระหว่าง data centers: 1 Gbps dedicated link
> - Compliance ต้องการเก็บ backup 90 วัน
>
> **คำถาม:** คุณจะเลือก backup tool ตัวไหน (WAL-G, pgBackRest หรือ Barman) จัดการ 12 clusters นี้ อธิบาย trade-off ที่ยอมรับ และจุดอ่อนที่สุดของ strategy ที่เลือก

**หยุดตรงนี้ก่อน** ใช้เวลา 90 วินาทีตัดสินใจ ไม่ใช่แค่ชื่อ tool แต่ต้องบอกด้วยว่าทำไมอีก 2 ตัวไม่เหมาะ

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ใช้ WAL-G เพราะง่ายสุด, config น้อย, restore เร็ว" | [partial] **คิดแบบ single-instance** WAL-G จัดการทีละ instance คุณต้อง setup, monitor และ manage 12 instances แยกกัน ไม่มี centralized dashboard, ไม่มี built-in retention policy ข้าม instance และการ backup 4TB instance ทุกวันอาจชนกับ I/O limits WAL-G ไม่มี backup scheduling ในตัว ต้องเขียน cron เอง 12 ตัว + monitoring แยก |
| "ใช้ Barman เพราะออกแบบสำหรับ multi-server, มี centralized management, Barman-to-Barman replication สำหรับ DR" | [partial] **มีโอกาสถูก แต่ยังขาด** Barman จัดการ multi-server ได้ดี และ WAL streaming (แทน archive_command) ลดความเสี่ยงเรื่อง WAL lag แต่ full backup 4TB ที่ 6 ชม. นานเกินไป ต้องพึ่ง incremental (ระดับไฟล์ผ่าน rsync หรือ block-level บน PostgreSQL 17+) และตั้ง `parallel_jobs` เอง Barman รองรับ encryption แบบ GPG (`encryption = gpg`) ไม่ใช่ AES แบบ pgBackRest ต้องเช็กกับ compliance ว่ายอมรับหรือไม่ [source: Barman docs: Backups, Configuration] |
| "ใช้ pgBackRest เพราะทำ parallel backup/restore, block-level incremental (สำคัญสำหรับ 4TB instance), centralized repository และ built-in encryption" | [correct] **คิดเป็นระบบภายใต้ constraints** pgBackRest เก่งบนฐานข้อมูลใหญ่ เพราะ (1) **Block-level incremental backup** เมื่อเปิด `repo1-block` และ `repo1-bundle` ครั้งต่อไปเก็บเฉพาะ block ที่เปลี่ยน เวลาที่ใช้ขึ้นกับอัตราการเปลี่ยนของข้อมูล จึงมักสั้นกว่า full 6 ชม. มาก (ตัวเลขจริงต้องวัดเอง) (2) **Parallel backup/restore** ใช้ multi-CPU ผ่าน `process-max` (3) **Centralized repo** 12 instances push ไป repo เดียวและจัดการ retention policy รวม (4) **Built-in encryption** แบบ AES-256 (5) **Delta restore** (`--delta`) เทียบ SHA-1 ของไฟล์ใน data directory เดิม ไฟล์ที่ตรงกับ backup ไม่ต้อง restore ใหม่ ลด RTO ได้มาก [source: pgBackRest: User Guide] |

**ทำไม pgBackRest ชนะใน context นี้ และ trade-off คืออะไร**

pgBackRest มี **learning curve สูงกว่า** WAL-G มาก config ซับซ้อน (INI files, stanzas) ต้องรู้ WAL internals และการ troubleshoot ต้องใช้ DBA ที่มีประสบการณ์ ทีมคุณมี DBA 2 คน ถือว่าพอดี แต่ถ้าทีมมีแค่ DevOps 3 คนและไม่มี DBA ความซับซ้อนของ pgBackRest จะกลายเป็น operational risk เอง

ส่วน **ถ้าทุก instance เป็น managed database (RDS)** ทั้ง 3 tools restore ไม่ได้เลย (ต้องใช้ filesystem access) ให้ใช้ built-in backup ของ provider แทน

---

## คำอธิบาย (Explain)

### สามเครื่องมือ สาม Philosophy

#### WAL-G: "เรียบง่าย, เร็ว, Multi-Database"

ออกแบบโดย Citus Data (ปัจจุบันเป็นส่วนหนึ่งของ Microsoft) ในปี 2017 WAL-G คือ successor ของ WAL-E ที่ rewrite ใน Go เพื่อแก้ปัญหา performance [source: Citus Data blog]

**Philosophy:** One binary, many databases, minimal config

```bash
# Config: environment variables หรือ YAML file
export WALG_S3_PREFIX=s3://my-bucket/backups
export WALG_COMPRESSION_METHOD=zstd
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...

# Usage
wal-g backup-push /var/lib/postgresql/data      # Full backup
WALG_DELTA_MAX_STEPS=7 wal-g backup-push /var/lib/postgresql/data  # Delta backup (default 0 = ปิด)
wal-g wal-push %p                                # Archive WAL (in archive_command)
wal-g backup-fetch /var/lib/postgresql/data LATEST  # Restore
```

#### pgBackRest: "ประสิทธิภาพสูงสุด, ขนาดใหญ่, ฟีเจอร์ครบ"

พัฒนาโดย David Steele (ทำงานที่ Crunchy Data ตอน Crunchy เขียนบทความที่อ้างถึง ปัจจุบัน Crunchy Data อยู่ในรายชื่อ sponsor ในอดีตของโครงการ) Crunchy Bridge ซึ่งเป็น PostgreSQL managed service ของ Crunchy Data เลือกใช้ pgBackRest ภายในเอง [source: Crunchy Data blog: Introduction to Postgres Backups]

**Philosophy:** ทำทุกอย่างเกี่ยวกับ backup ให้ดีที่สุด และไม่สน database อื่นนอกจาก PostgreSQL

```ini
# /etc/pgbackrest/pgbackrest.conf
[main]
pg1-path=/var/lib/postgresql/data
pg1-port=5432

[global]
repo1-path=/var/lib/pgbackrest
repo1-cipher-type=aes-256-cbc
repo1-cipher-pass=super-secret-key
repo1-retention-full=4          # Keep 4 full backups
repo1-retention-diff=2          # Keep 2 differentials per full
repo1-bundle=yes                # Bundle small files
repo1-block=y                   # Block incremental
process-max=8                   # Parallel operations
compress-type=zst
compress-level=6
```

```bash
# Usage
pgbackrest --stanza=main --type=full backup     # Full backup
pgbackrest --stanza=main --type=incr backup     # Incremental backup
pgbackrest --stanza=main --type=diff backup     # Differential backup
pgbackrest --stanza=main --type=time --target="2024-01-15 14:30:00+00" restore  # PITR
```

#### Barman: "Enterprise Multi-Server, Centralized"

พัฒนาโดย 2ndQuadrant (ปัจจุบันเป็นส่วนหนึ่งของ EDB/EnterpriseDB) ออกแบบมาสำหรับ DBA ที่ดูแล PostgreSQL หลายเครื่อง [source: pgBarman.org]

**Philosophy:** เครื่องกลางหนึ่งเครื่องจัดการ backup ให้ PostgreSQL clusters หลายตัว ทำงานผ่าน SSH/WAL streaming

```ini
# /etc/barman.conf
[barman]
barman_home = /var/lib/barman
log_file = /var/log/barman/barman.log
compression = gzip

# /etc/barman.d/production-server.conf
[production-db]
description ="Production Database Server"
ssh_command = ssh postgres@prod-db-01
conninfo = host=prod-db-01 user=barman dbname=postgres
backup_method = postgres         # Use pg_basebackup via replication protocol
streaming_archiver = on          # Receive WAL via streaming replication
slot_name = barman               # Replication slot to prevent WAL loss
retention_policy = RECOVERY WINDOW OF 4 WEEKS
```

```bash
barman backup production-db       # Take backup
barman recover production-db ...  # Restore
barman list-server                # List all managed servers
```

---

### ตารางเปรียบเทียบ

| Feature | WAL-G | pgBackRest | Barman |
|---|---|---|---|
| **ภาษา** | Go | C | Python |
| **Database support** | PG, MySQL, SQL Server, Mongo, Redis, Greenplum | PostgreSQL เท่านั้น | PostgreSQL เท่านั้น |
| **Backup types** | Full + Delta (page-level) | Full + Differential + Incremental (ระดับไฟล์ default, **block-level** เมื่อเปิด `repo-block`) | Full + Incremental (ระดับไฟล์ผ่าน rsync, block-level บน PostgreSQL 17+) |
| **Parallel backup** | ได้ (Multi-CPU upload) | ได้ (`process-max`) | ได้ (`parallel_jobs`) |
| **Parallel restore** | ได้ (Multi-CPU download) | ได้ (`process-max`) | ได้ (`parallel_jobs`) |
| **Compression** | LZ4, ZSTD, LZMA, Brotli | gz, bz2, lz4, zst, none | backup: gzip, lz4, zstd, none (lz4/zstd ต้อง PG15+) |
| **Encryption** | libsodium, OpenPGP, Yandex KMS | AES-256 (built-in) | GPG (`encryption = gpg`) |
| **Centralized mgmt** | ไม่ได้ (Per-instance) | ได้ (Repository model, many→one) | ได้ (Server model, one→many) |
| **WAL streaming** | ได้บางส่วน (`wal-receive` ผ่าน streaming replication) | ไม่ได้ (archive_command เท่านั้น) | ได้ (archive_command **+ streaming replication**) |
| **Delta restore** | ไม่มีใน docs (`backup-fetch` ไม่มี option เทียบกับ data directory เดิม) | ได้ (`--delta` เทียบ SHA-1 ของไฟล์) | ได้ (`--delta-restore`) |
| **Scheduling** | ไม่ได้ (ใช้ cron) | ไม่ได้ (ใช้ cron) | ไม่ได้ (ใช้ cron) |
| **Multi-repo** | ได้บางส่วน (failover storages) | ได้ (Multi-repo: local + remote) | ไม่ได้ (Single storage) |
| **Cloud DB support** | backup ได้ แต่ restore ไม่ได้ | ไม่ได้ (ต้องใช้ filesystem access) | ไม่ได้ (ต้องใช้ filesystem access) |
| **Config format** | Env vars / YAML / JSON | INI files | INI files |
| **Learning curve** | ปานกลาง | สูง | สูง |
| **Active maintainers** | Community (release v3.0.10 พ.ย. 2026) | David Steele และ contributors (Crunchy Data เป็น sponsor ในอดีต) | EDB/2ndQuadrant |

---

## ขยายความ (Extend)

### Decision Matrix: ใช้ตัวไหน เมื่อไหร่

#### ใช้ WAL-G เมื่อ

| เหมาะ | ไม่เหมาะ |
|---|---|
| ทีม DevOps ขนาดเล็ก (1-3 คน): setup ง่ายสุด | องค์กรที่มี DBA โดยเฉพาะและมี compliance requirement สูง |
| ใช้หลาย database engines (MySQL + Postgres): tool เดียว | ฐานข้อมูล > 1TB ที่ต้องการ incremental backup ละเอียด |
| Cloud-native (Kubernetes, containers): binary เล็ก, no deps | ต้องการ centralized backup management |
| Budget ต่ำ: delta backups + compression จัดการ storage cost | ต้องการ delta restore (ใช้ไฟล์เดิมใน data directory ที่ checksum ตรง) |
| Self-hosted PostgreSQL: ต้องการ PITR แบบตรงไปตรงมา | มีหลาย instances และต้องการจัดการ retention policy แบบรวมศูนย์ |

**จุดอ่อนที่สุดของ WAL-G:** ไม่มี delta restore ใน docs ถ้าต้อง restore ฐานข้อมูล 4TB ที่เปลี่ยนไปแค่ 500MB WAL-G ต้อง fetch backup ทั้งชุด (4TB) แล้ว replay WAL RTO อาจนานเป็นชั่วโมง (ขึ้นกับ bandwidth และ concurrency)

#### ใช้ pgBackRest เมื่อ

| เหมาะ | ไม่เหมาะ |
|---|---|
| ฐานข้อมูล > 500GB: block-level incremental ประหยัดเวลาและ storage มาก | ใช้ managed database (RDS/Cloud SQL) เพราะ restore ไม่ได้ |
| องค์กรที่มี DBA: learning curve สูงแต่คุ้มค่า | ทีมเล็กที่ไม่มี bandwidth จัดการ complexity |
| ต้องการ PITR แบบละเอียด + delta restore: RTO ต่ำสุด | ต้องใช้กับ database engine อื่นนอกจาก PostgreSQL |
| Compliance ต้องการ encryption at rest: built-in AES-256 | ต้องการ cross-database-engine backup |
| มี storage budget สำหรับ multi-repo (local + remote): redundancy สูงสุด | |

**จุดอ่อนที่สุดของ pgBackRest:** Complexity config ซับซ้อน, troubleshooting ต้องเข้าใจ WAL internals และถ้า setup ผิด restore อาจล้มเหลวแบบเงียบ ๆ [source: Crunchy Data blog]

#### ใช้ Barman เมื่อ

| เหมาะ | ไม่เหมาะ |
|---|---|
| จัดการ PostgreSQL clusters หลายตัว: centralized จากเครื่องเดียว | ต้องการ restore จาก object storage เป็นหลัก เพราะ Barman เน้น server กลาง (SSH/rsync หรือ streaming) |
| ต้องการ WAL streaming (นอกเหนือจาก archive_command): ลดความเสี่ยง WAL loss | PostgreSQL ก่อน 17 ที่ต้องการ block-level incremental (Barman ทำได้ตั้งแต่ PostgreSQL 17) |
| มี network ดีระหว่าง Barman server กับ PostgreSQL servers (SSH) | อยู่ใน cloud (ไม่มี direct SSH/fs access) |
| Enterprise environment ที่มี DBA ทีมใหญ่ | ต้องการ AES encryption ในตัว (Barman ใช้ GPG) |
| ต้องการ DR แบบ geographical: Barman-to-Barman replication | |

**จุดอ่อนที่สุดของ Barman:** ต้องมี Barman server กลางและ SSH/per-server config ที่ต้องดูแล server กลางเองก็เป็น SPOF ที่ต้อง backup (เช่น Barman-to-Barman) restore แบบขนานต้องตั้ง `parallel_jobs` เอง

### Operational Cost Comparison: ไม่ใช่แค่ License (ทั้ง 3 ตัวฟรี)

ตัวเลขเวลาในตารางนี้เป็นค่าประมาณของบทนี้ ไม่ได้มาจากแหล่งอ้างอิง

| Cost Factor | WAL-G | pgBackRest | Barman |
|---|---|---|---|
| **Setup time** | ~1-2 ชม. | ~1-2 วัน (stanza, config, testing) | ~1-2 วัน (SSH keys, per-server config) |
| **ต่อเนื่อง/เดือน** | ~2-4 ชม. (monitoring, retention) | ~4-8 ชม. (retention tuning, repo mgmt) | ~4-8 ชม. (multi-server monitoring) |
| **Troubleshooting** | ปานกลาง (อ่าน Go errors) | ยาก (WAL internals + INI config) | ยาก (SSH issues + Python stack traces) |
| **ความรู้ที่ต้องการ** | Postgres + cloud storage | Postgres internals + WAL mechanics | Postgres + SSH + Linux admin |
| **Risk of misconfiguration** | ต่ำ-ปานกลาง | สูง (หลาย config options) | สูง (SSH + per-server config) |

### สิ่งที่ทั้ง 3 ตัวทำไม่ได้: Managed DB Reality Check

**Managed databases (RDS, Cloud SQL, Azure PostgreSQL):** ทั้ง WAL-G, pgBackRest และ Barman restore เข้า managed instance ไม่ได้ เพราะ managed services ไม่ให้ filesystem access

สำหรับ managed databases
- ใช้ **built-in backup** ของ provider (RDS automated backup, Cloud SQL backup)
- ใช้ **`pg_dump`** สำหรับ logical backup + cross-provider migration
- PITR มีให้ในตัวอยู่แล้ว ไม่ต้องตั้งค่า WAL archiving เอง

> **ข้อควรระวัง:** built-in backup ของ provider มัก restore ได้เฉพาะภายใน provider เดียวกัน vendor lock-in คือ trade-off ของความสะดวก

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไม pgBackRest ใช้คำว่า "incremental" ในความหมายที่ต่างจาก "delta" ของ WAL-G และเมื่อไหร่ความต่างนี้สำคัญ
> 2. ถ้ามี PostgreSQL 10 instances ตัวละ 50GB ทำไม WAL-G ถึงเป็นทางเลือกที่ดีกว่า Barman ทั้งที่ Barman ออกแบบมาสำหรับ multi-server
> 3. สถานการณ์ไหนที่ **ไม่ควรใช้ทั้ง 3 ตัวนี้เลย**

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **WAL-G delta** = backup เฉพาะ pages ที่เปลี่ยนจาก backup ก่อนหน้า (page-level, 8KB granularity ตั้งฐานด้วย `WALG_DELTA_ORIGIN`) ส่วน **pgBackRest incremental** = backup เฉพาะไฟล์ที่เปลี่ยนจาก backup ใด ๆ ก่อนหน้า (file-level) และถ้าเปิด `repo-block` จะเก็บเฉพาะ blocks ที่เปลี่ยนภายในไฟล์ (block-level) ความต่างนี้สำคัญเมื่อฐานข้อมูล > 1TB และ write pattern เปลี่ยนแค่ส่วนเล็ก ๆ ของไฟล์ใหญ่ pgBackRest ที่เปิด `repo-block` จะใช้ storage น้อยลงและ backup เร็วขึ้น [source: pgBackRest: User Guide]

2. แม้ Barman จะทำ centralized management ได้ดี แต่กับ instances ขนาด 50GB (a) setup overhead ของ Barman (SSH keys, per-server config, streaming replication slots) ไม่คุ้มกับขนาดที่เล็ก (b) WAL-G ตั้งค่าบน 50GB ได้เร็ว (ประมาณหลักสิบนาทีถึงชั่วโมงต่อ instance ตามประสบการณ์ ไม่ใช่ตัวเลขอ้างอิง) โดยไม่ต้องมี Barman server กลาง (c) WAL-G เป็น binary เดียวต่อ instance ใช้ cron กับ config ชุดเดียวกันได้ทั้ง 10 ตัว (d) Barman เก่งเมื่อ instances ใหญ่หรือมีจำนวนมากพอให้ centralized management ลด operational overhead แต่ที่ 50GB x 10 overhead ในการ setup Barman อาจมากกว่าการจัดการ WAL-G 10 instances แยกกัน

3. **เมื่อใช้ managed databases (RDS, Cloud SQL, Azure)** ทั้ง 3 ตัว restore ไม่ได้เพราะต้องใช้ filesystem access ให้ใช้ built-in backup + `pg_dump` แทน **เมื่อต้องการ cross-version restore** physical backup tools restore ได้เฉพาะ major version เดียวกัน ให้ใช้ `pg_dump`/`pg_restore` แทน

</details>

---

## สะท้อนคิด (Reflect)

- ในองค์กรของคุณ ใครเป็นคนเลือก backup tool คนนั้นเข้าใจ trade-off จริงหรือเลือกเพราะ "tool นี้ดัง" หรือ "ใช้ tool นี้มาตลอด"
- ถ้าต้อง justify การเปลี่ยนจาก tool ปัจจุบันไปอีกตัว คุณจะอธิบาย trade-off ให้ CTO หรือ VP Engineering ที่ไม่ใช่ DBA เข้าใจได้อย่างไร

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Backup/01-database-backup-fundamentals|Backup Fundamentals]]
- [[../Backup/02-wal-g-deep-dive|WAL-G Deep Dive]]
- [[../Postgres/05-vacuum-mvcc|VACUUM & MVCC]]
- [[../Postgres/06-connection-pooling-replicas|Connection Pooling & Replicas]]
- [[../Distributed/01-self-recovery|Self-Recovery Patterns]]
- [[../Distributed/04-spof|Single Point of Failure]]

---

## แหล่งอ้างอิง (Sources)

> **อ้างอิง:**
> - [WAL-G GitHub Repository](https://github.com/wal-g/wal-g)
> - [pgBackRest Official Documentation](https://pgbackrest.org/)
> - [Barman (pgBarman) Official Documentation](https://pgbarman.org/)
> - [PostgreSQL Backup Tools Comparison, DEV Community](https://dev.to/piteradyson/postgresql-backup-tools-comparison-databasus-wal-g-pgbackrest-and-barman-2kg)
> - [Crunchy Data: Introduction to Postgres Backups (2023)](https://www.crunchydata.com/blog/introduction-to-postgres-backups)
> - [Citus Data: Introducing WAL-G (2017)](https://www.citusdata.com/blog/2017/08/18/introducing-wal-g-faster-restores-for-postgres/)
> - [PostgreSQL Official Docs: Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)
