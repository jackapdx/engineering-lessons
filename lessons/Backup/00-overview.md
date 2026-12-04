---
verified: false
contentType: overview
level: senior
status: polished
tags: [database, backup, postgres, disaster-recovery, wal-g, pgbackrest, barman]
---

# Database Backup & Disaster Recovery: ซีรีส์การสำรองฐานข้อมูลระดับ Production

---

## ปฐมนิเทศ (Orient)

ซีรีส์นี้ว่าด้วย **Database Backup & Disaster Recovery** การสำรองข้อมูลไม่ได้จบที่การรัน `pg_dump` แล้วหวังว่าจะรอด มันคือการออกแบบระบบให้ข้อมูลไม่หาย แม้ disk พัง, data center ไฟไหม้ หรือมีคนเผลอ `DROP TABLE production.orders;`

ทุกบทเดินตาม **Learning Loop** คือลองคิดเอง เข้าใจหลักการ เทียบ trade-off แล้วนำไปใช้ แต่ละบทใช้เวลาประมาณ 5-10 นาที

---

## แผนผังการเรียนรู้ (Roadmap)

```mermaid
graph TD
  B00[Backup Overview] --> B01[Backup Fundamentals]
  B00 --> B02[WAL-G Deep Dive]
  B01 --> B03[Tool Comparison]
  B02 --> B03
  B03 -.-> P05[Postgres/05-vacuum-mvcc]
  B03 -.-> D01[Distributed/01-self-recovery]
```

### Path A: พื้นฐานที่ทุกคนต้องรู้ → #1

ประเภทของ backup, RPO/RTO และความต่างระหว่าง Logical กับ Physical backup

### Path B: WAL-G เจาะลึก → #2

สถาปัตยกรรมของ WAL-G ทำไมต้อง rewrite จาก Python เป็น Go, compression algorithms, parallel restore และข้อจำกัดที่ต้องรู้

### Path C: เปรียบเทียบเครื่องมือ → #3

WAL-G, pgBackRest และ Barman แต่ละตัวเด่นด้านไหน เหมาะกับงานแบบไหน และต้องแลกอะไรบ้าง

---

## รายชื่อบทเรียนทั้งหมด (Lesson List)

| # | หัวข้อบทเรียน | ประเด็นสำคัญ (Key Takeaways) |
|:---:|---|---|
| 1 | [[01-database-backup-fundamentals\|Backup Fundamentals]] | "RPO vs RTO: ทำไมการ backup ทุก 24 ชม. อาจแปลว่าคุณยอมเสียข้อมูล 23 ชม. 59 นาที" |
| 2 | [[02-wal-g-deep-dive\|WAL-G Deep Dive]] | "จาก Python สู่ Go: WAL-G restore เร็วกว่า WAL-E 4 เท่าได้อย่างไร และอะไรที่คุณต้องจัดการเอง" |
| 3 | [[03-backup-tool-comparison\|Backup Tool Comparison]] | "WAL-G vs pgBackRest vs Barman: ไม่มีตัวไหนดีที่สุด มีแต่ตัวที่เหมาะกับ context ของคุณที่สุด" |

> **อ้างอิงหลัก:**
> - [WAL-G GitHub Repository](https://github.com/wal-g/wal-g)
> - [Introducing WAL-G by Citus (2017)](https://www.citusdata.com/blog/2017/08/18/introducing-wal-g-faster-restores-for-postgres/)
> - [Crunchy Data: Introduction to Postgres Backups (2023)](https://www.crunchydata.com/blog/introduction-to-postgres-backups)
> - [PostgreSQL Backup Tools Comparison, DEV Community](https://dev.to/piteradyson/postgresql-backup-tools-comparison-databasus-wal-g-pgbackrest-and-barman-2kg)
> - [PostgreSQL Official Docs: Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)
