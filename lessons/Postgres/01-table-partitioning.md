---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Table Partitioning (การแบ่งตารางเพื่อรับ Scale)

---

## ปฐมนิเทศ (Orient)

**Table Partitioning** คือการแบ่งตารางใหญ่ (Large Table) ออกเป็นตารางย่อย (Partitions) ตามเกณฑ์ที่กำหนด เช่น วันที่ หมวดหมู่ หรือรหัส Application ยังมองเห็นเป็นตารางเดียว

จุดประสงค์หลักไม่ใช่แค่ให้ Query เร็วขึ้น แต่คือการดูแลข้อมูลก้อนใหญ่ (Maintenance at Scale) เช่น ลบข้อมูลเก่าได้ในเสี้ยววินาที และได้ Index ที่เล็กพอจะอยู่ใน Memory ตลอดเวลา

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตาราง `events` เก็บ Log การใช้งานระบบ มีข้อมูล 2,000 ล้านแถว และเพิ่มวันละ 10 ล้านแถว โจทย์คือ
> 1. Query ข้อมูล 7 วันล่าสุดให้เร็วที่สุด
> 2. ลบข้อมูลที่เก่ากว่า 90 วันทุกเที่ยงคืน
>
> **คำถาม:** ถ้าใช้ `DELETE FROM events WHERE created_at < NOW() - INTERVAL '90 days'` จะเกิดอะไรขึ้นกับระบบ และมีวิธีที่ดีกว่านี้ไหม

**หยุดคิดสักครู่** ลองนึกถึงภาระของฐานข้อมูลตอนต้องลบข้อมูลร้อยล้านแถวพร้อมกัน

---

## ผลตอบรับ (Feedback)

| สิ่งที่คุณอาจคิด | การวิเคราะห์ (Senior Perspective) |
|---|---|
| "รัน DELETE แล้วตามด้วย VACUUM" | [incorrect] **เสี่ยงมาก** การ DELETE ร้อยล้านแถวสร้างภาระหนักให้ Write-Ahead Log (WAL) ทำให้เกิด Index Bloat และตารางอาจโดน Lock จนระบบใช้งานไม่ได้ (Downtime) |
| "สร้าง Index บน `created_at` ก็พอ" | [partial] Index ช่วยให้ Query เร็วขึ้นจริง แต่ไม่ช่วยเรื่องการลบข้อมูลเก่า และเมื่อ Index ใหญ่เกิน RAM ประสิทธิภาพจะตกลงมาก |
| "ใช้ Table Partitioning แบ่งตามวัน" | [correct] **ถูก** ลบข้อมูลเก่าได้ด้วย `DROP TABLE` เฉพาะ Partition นั้น เร็วมากเพราะไม่ต้องลบทีละแถวและไม่มีภาระ VACUUM จาก DELETE ก้อนใหญ่ เวลาไม่ขึ้นกับจำนวนแถวโดยตรง แต่ต้องขอ `ACCESS EXCLUSIVE` lock บนตารางแม่ ซึ่งต้องรอ Query ที่รันอยู่จบก่อน ถ้าห่วงเรื่อง Lock ให้ใช้ `DETACH PARTITION ... CONCURRENTLY` (ใช้แค่ `SHARE UPDATE EXCLUSIVE`) แล้วค่อย `DROP` ทีหลัง [source: PostgreSQL Documentation: Table Partitioning] |

---

### คำอธิบาย (Explain)

Partitioning ช่วยให้จัดการฐานข้อมูลขนาดใหญ่มาก (Very Large Databases - VLDB) ได้ดีขึ้น ทั้งการค้นหาและการบำรุงรักษา [source: PostgreSQL Documentation — Table Partitioning]

### ประเภทของ Partitioning ใน PostgreSQL

PostgreSQL รองรับ Declarative Partitioning 3 รูปแบบ

#### 1. RANGE Partitioning (ใช้บ่อยที่สุด)

แบ่งตามช่วงข้อมูล เช่น วันที่ หรือตัวเลขต่อเนื่อง เหมาะกับข้อมูลแบบ Time-series หรือ Logs

```sql
CREATE TABLE orders (
    id BIGSERIAL,
    amount DECIMAL,
    created_at TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

-- สร้างตารางย่อยรายเดือน
CREATE TABLE orders_2026_05 PARTITION OF orders
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
```

#### 2. LIST Partitioning

แบ่งตามค่าที่แน่นอน (Discrete Values) เช่น สถานะ หรือรหัสประเทศ

```sql
CREATE TABLE tickets (
    id BIGSERIAL,
    status TEXT
) PARTITION BY LIST (status);

CREATE TABLE tickets_active PARTITION OF tickets
    FOR VALUES IN ('OPEN', 'PENDING');
```

#### 3. HASH Partitioning

กระจายข้อมูลให้เท่ากันในทุกตารางย่อย เหมาะกับการกระจายโหลดของข้อมูล

```sql
CREATE TABLE users (id BIGINT, name TEXT) PARTITION BY HASH (id);

CREATE TABLE users_0 PARTITION OF users FOR VALUES WITH (MODULUS 4, REMAINDER 0);
-- สร้างต่อให้ครบ MODULUS 4 (0, 1, 2, 3)
```

### Partition Pruning: ทำไม Query เร็วขึ้น

เมื่อ WHERE clause ตรงกับ Partition Key ระบบจะ **"ข้าม"** ตารางย่อยที่ไม่เกี่ยวข้องไปเลย

```sql
-- Query: ดึงข้อมูลเดือนพฤษภาคม
SELECT * FROM orders WHERE created_at >= '2026-05-15';

-- แผนผังการทำงาน (EXPLAIN):
-- PostgreSQL จะอ่านเฉพาะตาราง orders_2026_05 เท่านั้น 
-- และข้าม (Prune) อีก 10 กว่าตารางที่เหลือทิ้งไปทันที
```

---

## ขยายความ (Extend)

### Sub-partitioning: การแบ่งย่อยสองชั้น

ทำ Partition ซ้อน Partition ได้ เช่น แบ่งตามเดือนก่อน แล้วในแต่ละเดือนแบ่งตามภูมิภาค (Region) เพื่อให้ Query เฉพาะเจาะจงขึ้น

### pg_partman: เครื่องมือช่วยจัดการ Partition

การสร้าง Partition ด้วยมือทุกเดือนหรือทุกวันเสี่ยงต่อความผิดพลาด (Human Error) Extension อย่าง **pg_partman** ช่วยสร้างตารางย่อยล่วงหน้าอัตโนมัติ และตั้ง Retention Policy ให้ Detach หรือ Drop ตารางเก่าได้ [source: pg_partman GitHub: pg_partman README]

### เมื่อไหร่ควรเริ่มทำ Partitioning

- **ขนาดตาราง:** เมื่อตารางเริ่มใหญ่กว่า RAM ของเครื่อง (เช่น > 10-20 GB)
- **จำนวนแถว:** เริ่มมีข้อมูลหลัก 10 ล้านแถวขึ้นไป
- **ลักษณะงาน:** ต้องลบข้อมูลเก่าเป็นก้อนใหญ่ (Bulk Deletion) หรือ Query มักมีเงื่อนไขตามช่วงเวลาเสมอ

### ข้อควรระวัง (Trade-offs)

- **Primary Key:** ทุก Primary Key และ Unique Index ต้องรวม Partition Key ด้วยเสมอ (เช่น `PRIMARY KEY (id, created_at)`)
- **Cross-partition Query:** ถ้า Query ไม่มี Partition Key ในเงื่อนไข Postgres ต้องสแกนทุกตารางย่อย ซึ่งอาจช้ากว่าตารางปกติเล็กน้อย

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:** คุณต้องเก็บข้อมูลตำแหน่งรถขนส่ง (GPS Logs) วันละ 100 ล้านจุด และเก็บย้อนหลัง 30 วัน
> 1. ควรเลือก Partitioning ประเภทไหน
> 2. ประโยชน์ที่ใหญ่ที่สุดที่จะได้คืออะไร
> 3. ถ้าลืมใส่เงื่อนไขวันที่ใน Query จะเกิดผลเสียอย่างไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**RANGE Partitioning by Day** (แบ่งรายวัน)

**การลบข้อมูล (Retention):** ลบข้อมูลวันที่ 31 ทิ้งได้ทันทีด้วย `DROP TABLE` ไม่ต้องใช้ `DELETE` ที่ช้า

**Seq Scan:** ระบบต้องอ่านทั้ง 30 ตารางย่อย ประสิทธิภาพจึงตกลงมาก (เหตุผลที่ต้องสอนทีมให้ใส่ Partition Key เสมอ)

</details>

---

## สะท้อนคิด (Reflect)

กลับไปดูฐานข้อมูลของคุณ ตารางไหนใหญ่และบวมที่สุด ถ้าเปลี่ยนเป็น Partitioned Table วันนี้ จะประหยัดเวลา Maintenance ได้แค่ไหน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-index-types\|Index Types: การเลือกดัชนีให้เหมาะกับตารางย่อย]]
- [[10-explain-analyze\|EXPLAIN ANALYZE: วิธีตรวจสอบว่า Partition Pruning ทำงานจริงไหม]]
- [[../Core/04-database-sharding\|Database Sharding: เมื่อข้อมูลใหญ่เกินกว่าจะรันในเครื่องเดียว]]
