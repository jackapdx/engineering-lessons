---
verified: false
contentType: deep-dive
level: senior
status: polished
tags: [database, backup, postgres, wal-g, wal, pitr, go, compression]
prerequisites: [database-backup-fundamentals]
---

# WAL-G Deep Dive: สถาปัตยกรรมของเครื่องมือสำรองฐานข้อมูล

---

## ปฐมนิเทศ (Orient)

WAL-G คือ successor ของ WAL-E เป็นเครื่องมือ Continuous Archiving ที่เปลี่ยนจาก Python เป็น Go Citus วัดไว้ในปี 2017 ว่า **restore เร็วกว่าเดิม 4 เท่า** และสูงสุด 7 เท่าบน i3.8xlarge แต่ไม่ได้เร็วขึ้นเพราะเปลี่ยนภาษาอย่างเดียว ทีมออกแบบ pipeline ใหม่ทั้งชุด ทั้งการบีบอัด การเชื่อมต่อ cloud storage และ parallel I/O

บทนี้ดูว่าทำไม Heroku, Citus และ Fly.io เลือกใช้ WAL-G และมีข้อจำกัดอะไรที่คุณต้องจัดการเอง

---

## คำอธิบาย (Explain)

### WAL-G คืออะไร: มากกว่า "WAL-E เวอร์ชัน Go"

WAL-G เกิดจากโปรเจกต์ฝึกงานของ Katie Li ที่ Citus Data ในปี 2017 โจทย์คือ "ทำ WAL-E ให้ดีขึ้น" ทีมเลือก rewrite ทั้งหมดใน Go แทนการ refactor โค้ด Python [source: Citus Data blog — Introducing WAL-G]

WAL-G เป็น **continuous archiving tool** ทำสามอย่าง
1. **Push**: ส่ง WAL segments และ base backups ไปยัง cloud storage (S3, GCS, Azure, Swift, local, SFTP)
2. **Fetch**: ดึง WAL segments และ base backups กลับมา restore
3. **Delete**: จัดการ retention policy ลบ backups เก่าและ WAL ที่ไม่จำเป็น

รองรับหลายฐานข้อมูล (PostgreSQL, MySQL/MariaDB, SQL Server; beta: MongoDB, Redis และมี Greenplum ใน repo) และบีบอัดได้ 4 วิธี: LZ4, LZMA, ZSTD, Brotli [source: WAL-G GitHub README]

### Architecture: ทำไม Go ถึงเร็วกว่า Python สำหรับงานนี้

#### Pipeline ของ WAL-E (Python): จุดที่เป็นคอขวด

WAL-E ใช้ **Unix pipes** เชื่อมกระบวนการภายนอก

```text
PostgreSQL WAL segment → Python process → pipe → lzop compression → pipe → AWS SDK → S3
```

ปัญหาหลัก 3 อย่าง
1. **Memory copies:** ข้อมูลถูก copy ระหว่าง pipe buffers หลายครั้ง `perf` analysis ชี้ว่านี่คือคอขวดหลัก
2. **Pipe buffer limits:** Linux kernel จำกัดขนาด pipe buffer เข้มขึ้นเรื่อย ๆ การปรับแต่งจึงยากขึ้นตาม kernel version
3. **Process overhead:** การ spawn external process (`lzop`, `cat`) เพิ่ม latency ทุกครั้งที่ archive WAL segment (ทุก ~16MB)

#### Pipeline ของ WAL-G (Go): ตัดกระบวนการภายนอกทิ้ง

```text
PostgreSQL WAL segment → Go process (in-memory LZ4/LZMA/ZSTD/Brotli) → Go AWS SDK (multi-part upload) → S3
```

WAL-G link library โดยตรง (เช่น tar และ lz4) จึงไม่ต้อง spawn process, ไม่มี pipe และไม่มี memory copy เพิ่ม Citus ระบุว่าการจัดการ compression และ tar ภายในตัวเอง (รวมกับ AWS SDK รุ่นใหม่) ทำให้โค้ด **ลดจาก 6.5k บรรทัด (WAL-E) เหลือ 1.5k บรรทัด (WAL-G)** ตอน restore WAL-G เขียนได้คงที่ที่ ~95% ของ throughput สูงสุดตามสเปกของ r4.8xlarge (875 MiB/s) [source: Citus Data blog: Introducing WAL-G]

### Compression: เร็ว vs เล็ก

WAL-G ให้เลือก trade-off ระหว่าง compression speed กับ storage cost

| Algorithm | Speed (relative) | Compression Ratio (เทียบ LZ4) | เหมาะกับ |
|---|---|---|---|
| **LZ4** | เร็วที่สุด (default) | baseline (ratio ต่ำสุด) | WAN bandwidth จำกัด, restore ต้องเร็วที่สุด |
| **ZSTD** | เร็ว | เล็กกว่า LZ4 ~3 เท่า | Balance ที่ดี เร็วพอและเล็กกว่า LZ4 |
| **Brotli** | ปานกลาง | เล็กกว่า LZ4 ~3 เท่า (ใกล้เคียง ZSTD) | ทางเลือกแทน ZSTD |
| **LZMA** | ช้าที่สุด | เล็กกว่า LZ4 ~6 เท่า | Storage cost คือ priority, restore speed ไม่สำคัญมาก |

ตัวเลขเทียบ LZ4 มาจาก README ของ WAL-G ซึ่งระบุเป็นค่าประมาณ ผลจริงขึ้นกับข้อมูล [source: WAL-G GitHub README]

```bash
# ตั้งค่าผ่าน environment variable
export WALG_COMPRESSION_METHOD=zstd

# หรือผ่าน config file (YAML/JSON)
# WALG_COMPRESSION_METHOD: zstd
```

**ข้อจำกัด:** การเปลี่ยน compression algorithm ไม่ทำให้ backups เก่า restore ไม่ได้ WAL-G เลือก decompressor จากนามสกุลไฟล์ใน storage (เช่น `.lz4`, `.zst`) backup เก่าจึงยัง restore ได้ ตราบใดที่ binary ที่ใช้ restore รองรับ algorithm นั้น (บาง build ปิด Brotli หรือ LZO) ของใหม่จะใช้ algorithm ใหม่ [source: WAL-G GitHub: internal/compression/compression.go]

### Safety Features: สิ่งที่ WAL-G ทำได้ดีกว่า WAL-E

#### 1. Non-Exclusive Base Backup

WAL-E ใช้ "exclusive backup mode" ถ้า backup process ตายกลางทาง PostgreSQL จะค้างใน backup mode และต้อง manual intervention (ลบไฟล์ `backup_label`) ก่อนเริ่มใหม่

WAL-G ใช้ **non-exclusive backup mode** (PostgreSQL 9.6+) `backup_label` และ `tablespace_map` ถูกอ่านจาก SQL query แทนการเขียนลง disk จึงไม่มี stale state ถ้ากระบวนการตาย [source: Citus Data blog]

#### 2. Atomic Restore: `pg_control` Last

WAL-G restore ไฟล์ `pg_control` เป็น **ไฟล์สุดท้าย** เพื่อให้ server start ไม่ได้จนกว่าไฟล์อื่นใน backup จะดาวน์โหลดและ flush ลง disk ครบ WAL-E ไม่มี safety feature นี้ [source: Citus Data blog: Introducing WAL-G]

#### 3. Delta Backups: ประหยัด Storage

WAL-G รองรับ **delta backups** คือ backup เฉพาะหน้าที่เปลี่ยนไปจาก backup ก่อนหน้า (default `WALG_DELTA_ORIGIN=LATEST` ต่อ chain จาก backup ล่าสุด ตั้งเป็น `LATEST_FULL` เพื่ออิงกับ full ล่าสุด) ใช้ ModTime ของไฟล์และ LSN ของ page ในการคำนวณ

```bash
# Full backup (copy ทุก page)
wal-g backup-push /var/lib/postgresql/data

# Delta backup: ตั้ง WALG_DELTA_MAX_STEPS > 0 (default 0 = ปิด) แล้วรัน backup-push ตามปกติ
export WALG_DELTA_MAX_STEPS=7
wal-g backup-push /var/lib/postgresql/data
```

| Backup Type | Storage Used | Restore Speed | Risk |
|---|---|---|---|
| Full | 100% ของ database size | ปกติ | ไม่มี dependency |
| Delta | ขึ้นกับอัตราการเปลี่ยนของข้อมูล (โดยมากเล็กกว่า full) | ต้อง fetch full + delta | ถ้า full backup ถูกลบ delta ใช้ไม่ได้ |

**ถ้าใช้ delta backup** ต้องเก็บ full backup ที่ delta อ้างถึงไว้เสมอ `wal-g delete retain FULL 5` จะเก็บ 5 full backups ล่าสุดและ delta ของมัน

---

## ขยายความ (Extend)

### WAL-G vs WAL-E

| | WAL-E (Python) | WAL-G (Go) |
|---|---|---|
| **Restore speed** | Baseline | 4x-7x เร็วกว่า [source: Citus benchmark] |
| **โค้ด** | 6,500 lines | 1,500 lines |
| **Parallel restore** | WAL หลายไฟล์พร้อมกันได้ | ได้ (parallel ตอน restore, ตอนเปิดตัวปี 2017 ยังไม่มี parallel WAL ปัจจุบันใช้ `WALG_DOWNLOAD_CONCURRENCY`) |
| **Compression** | lzop (external) | LZ4/LZMA/ZSTD/Brotli (linked) |
| **Atomic restore** | ไม่ได้ (manual) | ได้ (pg_control restored last) |
| **Backup mode** | Exclusive (stale state risk) | Non-exclusive |
| **Encryption** | GPG | libsodium, OpenPGP, Yandex Cloud KMS (GPG แบบเดิม deprecated) |
| **Database support** | PostgreSQL only | PG + MySQL + SQL Server + Mongo + Redis + Greenplum |
| **Unit tests** | จำกัด (integration-heavy) | Mock-based unit tests + fault injection |
| **Active development** | ไม่ใช่ Obsolete (README ประกาศเอง, commit ล่าสุด ธ.ค. 2023) | ใช่ Active (release v3.0.10 พ.ย. 2026) |

### Decision Framework: ควรใช้ WAL-G เมื่อไหร่

#### เหมาะกับ

- **ทีม DevOps ที่คุ้นกับ CLI/Infrastructure-as-Code:** config ผ่าน environment variables หรือ config file และใช้ cron ทำ scheduling
- **Multi-database environments:** มีทั้ง PostgreSQL, MySQL, MongoDB และใช้ WAL-G ตัวเดียวจัดการทั้งหมด
- **Cloud-native deployments:** Kubernetes, containerized เพราะ WAL-G เป็น binary เดียว ไม่ต้องติดตั้ง dependencies มาก
- **Budget-conscious storage:** delta backups + compression (ZSTD/LZMA) ลด storage cost ได้มาก
- **ต้องการ PITR แต่ไม่อยากรับ operational overhead ของ pgBackRest:** WAL-G ตั้งค่าง่ายกว่า pgBackRest

#### ไม่เหมาะกับ

- **Managed databases (RDS, Cloud SQL, Azure):** WAL-G ต้องใช้ filesystem access เพื่อ restore แต่ managed services ไม่ให้ access ระดับนี้ ให้ใช้ built-in backup ของ provider แทน
- **ฐานข้อมูล > 1TB ที่ต้องการ block-level incremental backup:** pgBackRest เก็บเฉพาะ block ที่เปลี่ยนได้เมื่อเปิด `repo-block` (v2.46+ แนะนำ ≥ 2.52.1) ส่วน delta ของ WAL-G ทำที่ระดับ page ตามการเปลี่ยนของไฟล์
- **ทีมที่ต้องการ GUI/Scheduling ในตัว:** WAL-G เป็น CLI-only ไม่มี scheduler ต้องใช้ cron หรือ external orchestrator
- **องค์กรที่ต้องการ centralized backup management หลาย server:** Barman ออกแบบมาเพื่อสิ่งนี้โดยเฉพาะ ส่วน WAL-G ทำงานแบบ per-instance

### Production Setup: ตัวอย่าง Config จริง

```bash
# /etc/wal-g/config.yaml (WAL-G configuration)
WALG_FILE_PREFIX: /var/backups/wal-g
WALG_COMPRESSION_METHOD: zstd
WALG_DOWNLOAD_CONCURRENCY: 24       # Parallel restore threads
WALG_UPLOAD_CONCURRENCY: 16         # Parallel upload threads
WALG_UPLOAD_DISK_CONCURRENCY: 8     # Disk scan parallelism
WALG_NETWORK_RATE_LIMIT: 104857600  # 100 MB/s rate limit (ไม่ให้ WAL-G กิน bandwidth ทั้งหมด)
WALG_STATSD_ADDRESS: localhost:8125 # Metrics → Prometheus

# สิ่งที่ต้องระวัง:
# - UPLOAD_CONCURRENCY สูงเกิน → disk I/O spike บน production
# - DOWNLOAD_CONCURRENCY สูงเกิน → network saturation ระหว่าง restore
# - ถ้าไม่มี rate limit → WAL-G จะใช้ bandwidth เต็มที่ จนแอปอื่นล่ม
```

```bash
# postgresql.conf: WAL archiving setup
archive_mode = on
archive_command = 'wal-g wal-push %p'
archive_timeout = 60s  # Force WAL segment rotation ทุก 60 วิ

# ถ้าไม่มี archive_timeout:
# บน low-write database, WAL segment อาจใช้เวลาหลายนาทีกว่าจะเต็ม 16MB
# → RPO จริงอาจเป็นนาที ไม่ใช่วินาที
```

### Operational Gotchas: สิ่งที่ Docs ไม่ได้บอก

1. **`archive_command` failure ทำให้ `pg_wal` โตจน database หยุด:** ถ้า S3 unreachable หรือ credential หมดอายุ PostgreSQL จะเก็บ WAL segment ที่ archive ไม่สำเร็จไว้และ recycle ไม่ได้ → `pg_wal/` เต็ม → PANIC shutdown ต้องมี `archive_command` timeout + alerting

2. **Delta backup dependency chain:** ถ้าลบ full backup โดยไม่ตั้งใจ delta ทุกตัวที่อ้างอิง full backup นั้นจะใช้ไม่ได้ คุณอาจมี backup 10 ตัวที่ restore ไม่ได้ในทันที `wal-g delete` จะปฏิเสธคำสั่งที่ทำให้เกิด orphaned delta ถ้าไม่ใส่ `FIND_FULL` และ `FIND_FULL` จะคำนวณ full ที่ต้องเก็บให้ delta

3. **Cross-major-version restore ทำไม่ได้:** WAL-G restore ใช้ physical files จึงต้องเป็น PostgreSQL major version เดียวกัน ถ้าจะ upgrade ให้ใช้ `pg_dump`/`pg_restore` หรือ `pg_upgrade`

4. **WAL-G เองก็ต้องการ backup:** ในบาง setup (เช่น Kubernetes CronJob) WAL-G binary อาจหายไปตอน node restart ต้องมี strategy สำหรับ restore ตัว WAL-G เอง

5. **Timeline changes หลัง `pg_upgrade`:** หลัง major upgrade timeline อาจ reset และ `wal-g delete retain N` อาจเรียงลำดับ backup ผิด (ใช้ timeline/WAL segment แทน chronological time) ต้องใช้ flag `--use-sentinel-time`

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. WAL-G ทำ parallel restore ได้ยังไง และ trade-off คืออะไรเมื่อเพิ่ม concurrency
> 2. ถ้าเปลี่ยนจาก LZ4 เป็น LZMA compression วันนี้ จะเกิดอะไรกับ backups เก่าที่ใช้ LZ4
> 3. WAL-G "ไม่เหมาะ" ใน context ไหน และควรใช้เครื่องมืออะไรแทน

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. WAL-G ใช้ Go's goroutine download และ decompress หลายไฟล์พร้อมกัน (tar parts ของ backup และ WAL segments) แต่ละ goroutine จัดการหนึ่งไฟล์ การเพิ่ม `WALG_DOWNLOAD_CONCURRENCY` (default: ค่าต่ำสุดระหว่างจำนวนไฟล์กับ 10) ทำให้ restore เร็วขึ้น **แต่** ถ้าสูงเกินไป (a) network bandwidth อาจอิ่มตัวจนกระทบ production (b) CPU อาจ throttle จาก decompression หลาย streams (c) disk I/O อาจเป็นคอขวดใหม่ เพราะ writes หลาย streams พร้อมกันอาจกลายเป็น random I/O แทน sequential

2. Backups เก่าที่ใช้ LZ4 ยัง restore ได้ตามปกติ เพราะ WAL-G เลือก decompressor จากนามสกุลไฟล์ (`.lz4`) ไม่ใช่จากค่า `WALG_COMPRESSION_METHOD` ปัจจุบัน backup และ WAL ใหม่จะใช้ LZMA ส่วนของเก่าอยู่ใน storage เดียวกันได้ ข้อควรระวังคือ binary ที่ใช้ restore ต้องรองรับ algorithm ของ backup เก่า และ storage จะมีหลายรูปแบบปนกันจนของ LZ4 หมดอายุ

3. WAL-G ไม่เหมาะกับ (1) **Managed databases** (RDS/Cloud SQL) ที่ restore ไม่ได้เพราะต้องใช้ filesystem access ให้ใช้ built-in backup ของ provider (2) **ฐานข้อมูล > 1TB ที่ต้อง block-level incremental** pgBackRest ดีกว่าเพราะเก็บเฉพาะ changed blocks ของไฟล์ใน diff/incr backup เมื่อเปิด `repo-block` (WAL-G delta ทำที่ระดับ page) (3) **องค์กรที่ต้องการ centralized multi-server management** Barman ออกแบบมาจัดการหลาย instance จากเครื่องเดียว

</details>

---

## สะท้อนคิด (Reflect)

- ถ้าระบบของคุณใช้ managed database (RDS/Cloud SQL) คุณเคยทดสอบ restore จาก backup ของ provider หรือยัง ใช้เวลานานแค่ไหน และตรงกับ SLA ที่สัญญากับ business หรือไม่
- ในระบบ self-hosted คุณใช้เครื่องมืออะไร backup อยู่ตอนนี้ มันจัดการอะไรให้ได้และไม่ได้ และถ้า `archive_command` fail วันนี้ คุณจะรู้ภายในกี่นาที

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Backup/01-database-backup-fundamentals|Backup Fundamentals]]
- [[../Backup/03-backup-tool-comparison|Backup Tool Comparison]]
- [[../Postgres/05-vacuum-mvcc|VACUUM & MVCC]]
- [[../Postgres/13-transaction-id-wraparound|TXID Wraparound]]
- [[../Distributed/01-self-recovery|Self-Recovery Patterns]]

---

## แหล่งอ้างอิง (Sources)

> **อ้างอิง:**
> - [WAL-G GitHub Repository (release v3.0.10, Nov 2026)](https://github.com/wal-g/wal-g)
> - [Citus Data: Introducing WAL-G: Faster Disaster Recovery for Postgres (2017)](https://www.citusdata.com/blog/2017/08/18/introducing-wal-g-faster-restores-for-postgres/)
> - [WAL-G Documentation (ReadTheDocs)](https://wal-g.readthedocs.io/)
> - [Fly.io Community: Point-in-time backups using Postgres and wal-g](https://community.fly.io/t/point-in-time-backups-using-postgres-and-wal-g/6867)
> - [PostgreSQL Official Docs: Continuous Archiving](https://www.postgresql.org/docs/current/continuous-archiving.html)
> - [WAL-E GitHub Repository (Obsolete)](https://github.com/wal-e/wal-e)
