---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# VACUUM & MVCC (ทำไมฐานข้อมูลถึงบวม และวิธีแก้)

---

## ปฐมนิเทศ (Orient)

ทำไม PostgreSQL ให้ผู้ใช้คนหนึ่ง "อ่าน" ข้อมูลได้ ขณะที่อีกคน "เขียน" ข้อมูลเดียวกันอยู่ โดยไม่ต้องรอกัน คำตอบคือ **MVCC (Multi-Version Concurrency Control)**

ราคาที่ต้องจ่ายคือ **Dead Tuples** (ข้อมูลที่ถูกลบแล้วแต่ยังค้างอยู่ใน Disk) ถ้าไม่จัดการ ตารางจะบวม (**Database Bloat**) และประสิทธิภาพตกลงมาก บทนี้อธิบายกลไกเบื้องหลัง และวิธีปรับ **Auto-VACUUM** ให้ทำงานได้เหมาะสม

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตาราง `orders` ที่ UPDATE สถานะวันละ 1 ล้านครั้ง ทุกเช้าคุณเห็นว่าตารางกินพื้นที่เพิ่มขึ้นเรื่อย ๆ ทั้งที่จำนวนแถว (Rows) เท่าเดิม และ Seq Scan ก็ช้าลงเรื่อย ๆ
>
> **คำถาม:** เกิดอะไรขึ้นในระดับ Disk และทำไมการรัน `DELETE` ถึงไม่ทำให้พื้นที่ Disk คืนกลับ OS ทันที

**หยุดคิดสักครู่** ลองนึกว่า PostgreSQL จัดการกับการแก้ไขข้อมูลอย่างไร

---

## ผลตอบรับ (Feedback)

| สิ่งที่คุณอาจคิด | การวิเคราะห์ (Senior Perspective) |
|---|---|
| "PostgreSQL แก้ข้อมูลทับที่เดิม (In-place)" | [incorrect] **ผิด** Postgres ไม่แก้ข้อมูลเดิม แต่ "สร้างแถวใหม่" และ "มาร์คแถวเก่าว่าใช้ไม่ได้" (MVCC) |
| "DELETE แล้วพื้นที่ต้องคืน OS ทันที" | [incorrect] **ผิด** พื้นที่ถูกมาร์คว่าว่างให้ Postgres ใช้เท่านั้น ไฟล์ใน OS ไม่เล็กลง เว้นแต่ใช้คำสั่งพิเศษ |
| "นี่คือปัญหา Dead Tuples และ Bloat" | [correct] **ถูก** แถวเก่าที่ถูกมาร์คทิ้งคือ Dead Tuples ถ้าไม่ VACUUM ตารางจะบวมจนเต็ม Disk |

---

### คำอธิบาย (Explain)

PostgreSQL ใช้ Snapshot ให้แต่ละ Transaction เห็นข้อมูลเวอร์ชันของตัวเอง หลักคือการ "อ่าน" ไม่ขัดแย้งกับการ "เขียน" (Readers do not block writers, and writers do not block readers) [source: PostgreSQL Documentation — Concurrency Control]

### 1. MVCC: ทำไมอ่านและเขียนพร้อมกันได้

- เมื่อ `UPDATE`: Postgres เขียนแถวใหม่ (New Version) และมาร์คแถวเก่าเป็น "Expired"
- เมื่อ `DELETE`: Postgres แค่มาร์คแถวว่า "Deleted" (ยังไม่ลบจริง)
- **ข้อดี:** การ "อ่าน" (SELECT) ไม่ Block การ "เขียน" (UPDATE/DELETE)

### 2. Dead Tuples และปัญหาตารางบวม (Bloat)

แถวที่ถูกมาร์ค Expired/Deleted เรียกว่า **Dead Tuples**
- ตาราง 1 ล้านแถว อัปเดตทุกแถวหนึ่งครั้ง จะมี 1 ล้าน Live Tuples และ 1 ล้าน Dead Tuples
- PostgreSQL ต้องสแกนผ่าน Dead Tuples เหล่านี้ด้วย Query จึงช้าลงมาก

### 3. VACUUM: เก็บกวาด Dead Tuples

VACUUM เข้าไปเก็บ Dead Tuples เพื่อให้พื้นที่นั้นกลับมาใช้ใหม่ได้
- **Standard VACUUM:** คืนพื้นที่ให้ Postgres ใช้ซ้ำ (ไม่ต้อง Lock ตาราง)
- **VACUUM FULL:** เขียนตารางใหม่เพื่อคืนพื้นที่ให้ OS แต่ **Lock ตารางทั้งใบแบบ Exclusive** ห้ามใช้ใน Production
- **Auto-VACUUM:** ระบบอัตโนมัติที่รันเบื้องหลัง ควรเปิดและตั้งค่าให้เหมาะสมเสมอ

---

## ขยายความ (Extend)

### ปรับ Auto-VACUUM ให้ทำงานถี่ขึ้น (Tuning)

ในระบบที่เขียนข้อมูลหนัก (High Write Load) ค่า Default ของ Auto-VACUUM มักช้าเกินไปจนทำความสะอาดไม่ทัน

```sql
-- ตัวอย่างการปรับแต่งเฉพาะตารางที่มีการอัปเดตบ่อย
ALTER TABLE big_table SET (
  autovacuum_vacuum_scale_factor = 0.01,  -- เริ่มทำงานเมื่อมี Dead Tuples แค่ 1% (แทนที่จะเป็น 20%)
  autovacuum_vacuum_cost_limit = 1000     -- ให้ทรัพยากรเพิ่มขึ้นเพื่อให้ทำงานเสร็จไวขึ้น
);
```

### Transaction ID (XID) Wraparound: ปัญหาที่เงียบแต่ร้ายแรง

PostgreSQL ใช้เลข Transaction ขนาด 32-bit (ประมาณ 4.3 พันล้านค่า) เทียบกันแบบวงกลม ทำให้แต่ละเลขมีเลข "เก่ากว่า" ประมาณ 2 พันล้านและ "ใหม่กว่า" ประมาณ 2 พันล้าน ถ้า VACUUM ไม่ได้ Freeze แถวเก่านานเกินไปจนเลขวนมาชนกัน แถวเก่าจะดูเหมือนอยู่ในอนาคต PostgreSQL จึงหยุดออกเลข Transaction ใหม่เมื่อเหลือน้อยกว่า 3 ล้านก่อนถึงจุดนั้น (PostgreSQL 14 ขึ้นไป) เพื่อป้องกันข้อมูลเสียหาย [source: PostgreSQL Documentation: Routine Vacuuming]
- **วิธีป้องกัน:** ตรวจ `age(relfrozenxid)` ของทุกตารางผ่านระบบ Monitoring เสมอ

### การตรวจสอบ Bloat

ใช้ Extension `pgstattuple` ดูว่าตารางมี Dead Tuples กี่เปอร์เซ็นต์

```sql
CREATE EXTENSION pgstattuple;
SELECT * FROM pgstattuple('orders');
-- ดูค่า dead_tuple_percent ถ้าเกิน 20% ควรเริ่มกังวล
```

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. MVCC ย่อมาจากอะไร และประโยชน์สูงสุดของมันคืออะไร
> 2. ทำไมไม่ควรใช้ `VACUUM FULL` บนตารางที่มีคนใช้งานอยู่
> 3. ถ้าลบข้อมูล 50% ของตาราง แต่ขนาดไฟล์ใน OS ไม่ลด เป็นเรื่องปกติหรือไม่

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Multi-Version Concurrency Control** ประโยชน์คือทำให้การ "อ่าน" ไม่ Block การ "เขียน"
2. เพราะมัน **Lock ตารางแบบ Exclusive** ทำให้ไม่มีใคร Query หรือเขียนข้อมูลได้เลยจนกว่าจะเสร็จ (Downtime)
3. **ปกติ** พื้นที่ที่ถูกลบกลายเป็นช่องว่าง (Free Space) ภายในไฟล์เดิม เพื่อให้ PostgreSQL เขียนข้อมูลใหม่ทับลงไปได้

</details>

---

## สะท้อนคิด (Reflect)

ลองรัน `age(relfrozenxid)` ในฐานข้อมูล Production ของคุณ มีตารางไหนอายุเกิน 200 ล้าน (ค่า Default ของ `autovacuum_freeze_max_age` ซึ่งเป็นจุดที่ Autovacuum ต้องเข้ามา Freeze) หรือใกล้ 1 พันล้าน (ครึ่งทางของเพดานราว 2 พันล้าน) แล้วหรือยัง ถ้ามี ตารางนั้นคือจุดเสี่ยงที่อาจทำให้ระบบหยุดรับ Write

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[09-locking-concurrency\|Locking & Concurrency: เข้าใจว่า MVCC ทำงานร่วมกับ Lock อย่างไร]]
- [[01-table-partitioning\|Table Partitioning: วิธีแก้ปัญหา Bloat ด้วยการ DROP ตารางย่อยแทนการ DELETE]]
- [[11-transactions-isolation\|Isolation Levels: MVCC ทำให้แต่ละ Isolation Level มองเห็นข้อมูลต่างกัน]]
