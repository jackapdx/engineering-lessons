---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [database, backup, postgres, disaster-recovery, rpo, rto, wal]
prerequisites: []
---

# Database Backup Fundamentals (พื้นฐานการสำรองฐานข้อมูล)

---

## ปฐมนิเทศ (Orient)

"เรามี backup อยู่แล้ว รัน `pg_dump` ทุกคืน" ฟังดูปลอดภัย แต่จริง ๆ แปลว่าคุณยอมเสียข้อมูลได้สูงสุด 23 ชั่วโมง 59 นาที และยอมให้ธุรกิจหยุดเป็นวันระหว่างรอ restore ฐานข้อมูล 2TB

Backup ไม่ใช่แค่ "มีไฟล์เก็บไว้ที่ไหนสักแห่ง" มันต้องตอบ 3 ข้อ คือ **ข้อมูลจะเสียหายแค่ไหน (RPO)**, **ระบบจะกลับมาเมื่อไหร่ (RTO)** และ **แน่ใจได้ยังไงว่า restore สำเร็จ (Backup Testing)**

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณดูแลฐานข้อมูล PostgreSQL ขนาด 500GB ของระบบ E-commerce ที่มี transaction เฉลี่ย 2,000 รายการ/นาที มูลค่าธุรกรรมรวม ~$50K/ชั่วโมง ทีม infrastructure มี 3 คน (รวมคุณ)
>
> **ข้อจำกัด:**
> - Budget สำหรับ storage เพิ่มเติม: $500/เดือน
> - ระบบต้องกลับมาให้บริการได้ภายใน 2 ชั่วโมงหลังเกิด incident (SLA)
> - ฐานข้อมูลรันบน bare-metal server เดียว ไม่มี managed service
> - Disk I/O ของ server ใช้อยู่ ~60% ช่วงกลางคืน และ ~85% ช่วงกลางวัน
>
> **คำถาม:** คุณจะออกแบบ backup strategy อย่างไรให้ตอบทั้ง Recovery Time, Data Loss และ Budget ระบุประเภทของ backup, ความถี่ และเครื่องมือที่จะใช้ **พร้อมอธิบายว่าคุณ trade-off อะไร**

**หยุดตรงนี้ก่อน** ลองคิด strategy สัก 60 วินาที ก่อนเลื่อนลงอ่าน Feedback

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "รัน `pg_dump` ทุกคืนตอนตี 3 แล้วเก็บไฟล์ไว้ใน disk ลูกเดียวกัน" | [partial] **ขาดเรื่อง Disaster Recovery** วิธีนี้กันได้แค่กรณี "เผลอลบข้อมูล" ถ้า disk ลูกนั้นพัง ทั้ง database และ backup จะหายพร้อมกัน ยังไม่ได้คิดเรื่อง off-site storage และ RPO คือ 24 ชม. ซึ่งแปลว่าเสียรายได้ $1.2M (24 × $50K) |
| "ใช้ `pg_basebackup` ทุกวัน + WAL archiving ไป S3" | [partial] **ใกล้เคียง** แต่ยังไม่ได้ตอบว่า WAL archiving อย่างเดียวพอหรือไม่ `pg_basebackup` ทุกวันใช้ I/O สูง (full copy 500GB) ที่ disk utilization 60% ตอนกลางคืน อาจทำให้ production ช้าลงเพราะ I/O แข่งกัน และต้องมีคนเขียน script จัดการ base backup + WAL cleanup เอง ทั้งที่ทีมมีแค่ 3 คน |
| "ใช้ WAL-G ทำ weekly full backup + continuous WAL archiving ไป S3 + `pg_dump` รายวันสำหรับ quick restore ของ single table. Full backup ตอนสุดสัปดาห์ตอนโหลดต่ำสุดเพื่อลดผลกระทบ" | [correct] **คิดเป็นระบบ** แบ่ง backup เป็น 3 ระดับ (1) WAL-G สำหรับ disaster recovery แบบ PITR ได้ RPO ~0 ถ้า WAL ถูก archive ทัน (2) Full backup รายสัปดาห์เพื่อลด I/O overhead โดย trade-off คือ RPO เพิ่มเป็น 1 สัปดาห์ถ้า WAL archive เสียหาย (3) `pg_dump` รายวันสำหรับ restore เฉพาะจุดโดยไม่ต้อง restore ทั้ง cluster คุณยอมรับ operational complexity ที่สูงขึ้นเพื่อแลกกับ RPO ที่ดีขึ้น |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะไม่มี "backup strategy ที่ดีที่สุด" มีแต่ strategy ที่ยอมรับ trade-off ชุดหนึ่งเพื่อให้ได้ผลลัพธ์อีกชุดหนึ่ง ถ้าใครบอกว่า "ใช้ tool X ก็จบ" โดยไม่บอกว่าต้องแลกอะไร แปลว่ายังไม่พร้อมดูแล production

---

## คำอธิบาย (Explain)

### ทำไม Backup ถึงไม่ใช่แค่ "copy ไฟล์ไว้"

ปัญหาใหญ่ที่สุดของ backup คือ **illusion of safety** มีไฟล์ backup ไม่ได้แปลว่า restore ได้ คุณภาพของ backup วัดจาก 3 แนวคิดนี้

#### 1. RPO (Recovery Point Objective): ข้อมูลหายได้แค่ไหน

**RPO คือระยะเวลาสูงสุดของข้อมูลที่ยอมให้สูญหาย** วัดเป็นหน่วยเวลา

| RPO | ความหมาย | Backup Strategy ที่ต้องใช้ | ต้นทุนที่เพิ่มขึ้น |
|---|---|---|---|
| 24 ชม. | ยอมเสียข้อมูล 1 วัน | `pg_dump` รายวัน | ต่ำสุด: disk space ของไฟล์ dump |
| 1 ชม. | ยอมเสียข้อมูล 1 ชม. | WAL archiving ทุกชั่วโมง + daily base backup | ปานกลาง: S3 storage + WAL management |
| ~0 (secs) | แทบไม่เสียข้อมูล | Continuous WAL archiving (archive ทุก 16MB WAL segment) | สูง: storage cost ของ WAL segments, network bandwidth, monitoring |

> **Key insight:** RPO ไม่ใช่ technical decision แต่เป็น **business decision** ที่วิศวกรต้องแปลงเป็น technical architecture [source: PostgreSQL docs — Continuous Archiving]

#### 2. RTO (Recovery Time Objective): ระบบจะกลับมาเมื่อไหร่

**RTO คือระยะเวลาสูงสุดที่ระบบจะกลับมาให้บริการได้** วัดเป็นหน่วยเวลา

| RTO | สิ่งที่ต้องมี | Trade-off |
|---|---|---|
| 1-2 วัน | Full backup + manual restore procedure | operationally cheap แต่ธุรกิจหยุดนาน |
| 2-4 ชม. | Automated restore script + pre-tested procedure | complexity เพิ่ม ต้อง maintain script และ test สม่ำเสมอ |
| < 15 นาที | Hot standby + automated failover | cost สูงสุด ต้องมี replica รันตลอดเวลา |

#### 3. Backup Testing: restore ได้จริงไหม

> "A backup isn't a backup until you've restored from it." (คำพูดในหมู่ DBA)

ควรทดสอบ restore เป็นประจำ เช่นทุกเดือน (ความถี่นี้เป็นข้อเสนอของบทนี้ ไม่ใช่ตัวเลขจากแหล่งอ้างอิง) โดยเฉพาะ
- ทดสอบ restore **ทั้งระบบ** ไม่ใช่แค่บาง table
- วัดเวลาจริงตั้งแต่เริ่ม restore จนแอปกลับมาใช้ได้
- จำลอง disaster scenario จริง: disk failure, accidental DROP, ransomware

### ประเภทของ Backup: Logical vs Physical

นี่คือจุดตัดสินใจแรกที่สำคัญที่สุด

| | Logical Backup (`pg_dump`) | Physical Backup (WAL-based) |
|---|---|---|
| **คืออะไร** | SQL representation ของข้อมูล: `CREATE TABLE ... INSERT INTO ...` | File-level copy ของ data directory + WAL segments |
| **Restore speed** | ช้ามาก (ต้อง rebuild indexes) | เร็ว (copy files + replay WAL) |
| **Granularity** | ใช่ restore ได้ทีละ table / database | ไม่ใช่ ต้อง restore ทั้ง cluster |
| **Cross-version** | ใช่ restore ข้าม PostgreSQL version ได้ | ไม่ใช่ ต้องเป็น major version เดียวกัน |
| **PITR** | ไม่ใช่ restore ได้เฉพาะจุดที่ dump | ใช่ restore ได้ทุกวินาทีที่ WAL ถูก archive |
| **I/O impact** | Sequential scan ทั้งตาราง อาจกระทบ production | File copy + streaming WAL ใช้ I/O น้อยกว่าเมื่อใช้ delta/incremental |
| **ขนาด backup** | เล็กกว่า (ไม่มี indexes) | ใหญ่กว่า (copy ทั้ง data directory) |

> **ข้อควรระวัง:** `pg_dump` บนฐานข้อมูลใหญ่ (500GB+) อาจใช้เวลาหลายชั่วโมง ระหว่างนั้น MVCC จะเก็บ row versions เก่าไว้จนกว่า dump จะเสร็จ ซึ่งอาจทำให้เกิด table bloat และ performance degradation [source: Crunchy Data blog]

---

## ขยายความ (Extend)

### WAL (Write-Ahead Log) คือหัวใจของ Physical Backup

Write-Ahead Log คือกลไกที่ PostgreSQL บันทึกทุกการเปลี่ยนแปลงก่อนลง data files จริง เพื่อให้ crash recovery ทำได้ WAL ถูกแบ่งเป็น segments ขนาด 16MB (default) เมื่อ segment เต็ม PostgreSQL จะสร้าง segment ใหม่

**สำหรับ backup:** ตั้ง `archive_command` ใน `postgresql.conf` ให้ PostgreSQL ส่ง WAL segment ที่เต็มแล้วไปที่เก็บสำรอง (S3, NFS, local path)

```bash
# ตัวอย่าง: ส่ง WAL ไปยัง WAL-G
archive_command = 'wal-g wal-push %p'

# หรือใช้ pgBackRest
archive_command = 'pgbackrest --stanza=main archive-push %p'
```

**ข้อจำกัด:** ถ้า `archive_command` fail ต่อเนื่อง PostgreSQL จะเก็บ WAL segment ที่ archive ไม่สำเร็จไว้ใน `pg_wal/` และ recycle ไม่ได้ ส่วน WAL ใหม่ยังถูกเขียนต่อตามปกติ `pg_wal` จึงโตจนเต็ม disk และ PostgreSQL จะ PANIC shutdown (transaction ที่ commit แล้วไม่หาย แต่ database หยุดทำงาน) ต้องมี monitoring สำหรับ archive status [source: PostgreSQL docs: Continuous Archiving and PITR]

### RPO/RTO Matrix: การเลือก Strategy

```sql
-- ตัวอย่าง: strategy สำหรับ RPO < 1 นาที, RTO < 2 ชม.
/*
  1. Continuous WAL archiving via WAL-G → RPO ~seconds
  2. Weekly full backup via WAL-G → base for PITR
  3. Daily pg_dump for quick single-table restore
  4. Restore tested monthly on staging
  5. Monitoring: archive_command latency, WAL segment backlog, backup age

  สิ่งที่ต้องแลก:
  - Storage cost: สมมติว่า S3 เก็บ WAL + full backups ~1.5× database size (ตัวเลขสมมติ ขึ้นกับ retention และ compression)
  - Operational: ต้อง monitor archive_command failure, WAL lag
  - Complexity: ต้องการ automated restore script + runbook
*/
```

### Decision Framework: เมื่อไหร่ควรใช้ Backup แต่ละประเภท

#### ควรใช้ Logical Backup (`pg_dump`) เมื่อ

- ต้องการ restore เฉพาะ table หรือ database เดียว
- กำลัง upgrade PostgreSQL major version
- ฐานข้อมูลเล็กกว่า 50GB
- ต้องการ corruption check (pg_dump scan ทั้งตาราง ถ้าเจอ corruption จะ throw error)

#### ควรหลีกเลี่ยง `pg_dump` เมื่อ

- ฐานข้อมูล > 100GB (restore ช้าเพราะต้อง rebuild indexes)
- ต้องการ RPO < 1 ชม.
- Production มีโหลดสูงตลอดเวลา (sequential scan จะกระทบ performance)

#### ควรใช้ Physical Backup + WAL Archiving เมื่อ

- ต้องการ PITR (RPO เป็นวินาที)
- ฐานข้อมูล > 100GB
- ต้องการ restore ทั้ง cluster อย่างรวดเร็ว

#### ควรหลีกเลี่ยง Physical Backup เมื่อ

- ทีมไม่มี bandwidth จัดการ operational complexity (monitoring, alerting, testing)
- ใช้ managed database ที่มี built-in PITR (RDS, Cloud SQL) เพราะ WAL-G restore เข้า managed instance โดยตรงไม่ได้
- ต้องการ cross-version restore

### Production Gotchas

1. **`archive_command` failure = `pg_wal` โตจน database ล่ม:** PostgreSQL ไม่ลบหรือ recycle WAL segment ที่ยังไม่ถูก archive ถ้า archive fail ต่อเนื่อง `pg_wal/` จะเต็มแล้ว database หยุด ต้องมี alert จาก `pg_stat_archiver` (`failed_count`, `last_failed_time`) และดูขนาด `pg_wal` (`archive_timeout` ช่วยเรื่องบังคับ switch segment บน database ที่เขียนน้อย ไม่ได้แก้ปัญหา archive fail)
2. **Disk full จาก WAL:** ถ้า `archive_command` ช้า WAL segments จะสะสมใน `pg_wal/` จน disk เต็ม
3. **Restore ไม่เคยถูกทดสอบ:** backup file อาจ corrupt, ตารางอาจหาย หรือ config ไม่ตรง และคุณจะรู้ตอน disaster เกิดแล้วเท่านั้น
4. **Restore duration scales with database size:** ฐานข้อมูล 2TB อาจใช้เวลา restore หลายชั่วโมง ต้องรู้ตัวเลขนี้และสื่อสารกับ business

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าใช้ `pg_dump` ทุก 6 ชั่วโมง RPO คือเท่าไหร่ และ trade-off หลักเมื่อเทียบกับ Continuous WAL Archiving คืออะไร
> 2. ฐานข้อมูล 2TB และ disk I/O เหลือเพียง 10% ทำไม physical backup ถึงดีกว่า logical backup
> 3. ทำไมต้องทดสอบ restore ในเมื่อมี backup file และดูเหมือนจะครบ

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **RPO ≈ 6 ชั่วโมง** ข้อมูลที่เกิดระหว่างรอบ dump อาจหายสูงสุด 6 ชม. Trade-off คือ storage cost ต่ำกว่าและ operational simplicity สูงกว่า Continuous WAL (ไม่ต้องจัดการ archive_command, WAL segments, monitoring) แต่แลกด้วย data loss ที่มากกว่า ถ้ารายได้ต่อชั่วโมงสูง ค่า storage ที่ประหยัดได้อาจไม่คุ้มกับความเสียหายของข้อมูล 6 ชม.

2. **Physical backup (base backup + WAL replay) restore เร็วกว่า** เพราะ copy files โดยตรงแล้ว replay WAL ไม่ต้อง rebuild indexes ส่วน `pg_dump` ต้อง CREATE INDEX ใหม่ทั้งหมด ซึ่งบนฐานข้อมูล 2TB อาจใช้เวลาเป็นวัน

3. **เพราะ backup file ≠ backup ที่ restore ได้** ไฟล์อาจเสียหาย (corruption), config อาจไม่ตรง (ต่าง version, extension หาย), dump อาจไม่ครบ (เช่น `pg_dump -n` หรือ `-t` ไม่รวม large objects ถ้าไม่ใส่ `--large-objects`) หรือ procedure อาจซับซ้อนกว่าที่คิด มีแต่การทดสอบ restore เท่านั้นที่ยืนยันได้ว่า recover ได้จริงในเวลาที่กำหนด

</details>

---

## สะท้อนคิด (Reflect)

- ในระบบที่คุณดูแลตอนนี้ RPO และ RTO จริงคือเท่าไหร่ คุณรู้ได้ยังไง หรือแค่ "เดา"
- ครั้งสุดท้ายที่ทดสอบ restore จริงคือเมื่อไหร่ ถ้ายังไม่เคย คุณกลัวว่าจะเจออะไร

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Backup/02-wal-g-deep-dive|WAL-G Deep Dive]]
- [[../Backup/03-backup-tool-comparison|Backup Tool Comparison]]
- [[../Postgres/05-vacuum-mvcc|VACUUM & MVCC]]
- [[../Distributed/01-self-recovery|Self-Recovery Patterns]]

---

## แหล่งอ้างอิง (Sources)

> **อ้างอิง:**
> - [PostgreSQL Official Docs: Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
> - [Crunchy Data: Introduction to Postgres Backups (2023)](https://www.crunchydata.com/blog/introduction-to-postgres-backups)
> - [Crunchy Data: pgBackRest Documentation](https://pgbackrest.org/)
> - [WAL-G GitHub Repository](https://github.com/wal-g/wal-g)
> - [pg_dump Official Documentation](https://www.postgresql.org/docs/current/app-pgdump.html)
