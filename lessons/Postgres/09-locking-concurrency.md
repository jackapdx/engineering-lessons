---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Locking& Concurrency (การจัดการคอขวดของการทำงานพร้อมกัน)

---

## ปฐมนิเทศ (Orient)

"PostgreSQL จัดการ Lock ให้เองอยู่แล้ว" ประโยคนี้จริงแค่ครึ่งเดียว Postgres มีระบบจัดการ Concurrency ที่ดี แต่ถ้าไม่เข้าใจกลไกล็อก จะเจอปัญหาที่แก้ยากใน Production เช่น **Deadlocks**, Query ที่ค้างรอโดยไม่รู้สาเหตุ หรือข้อมูลทับซ้อน (Race Conditions)

บทนี้อธิบาย Lock แต่ละประเภท วิธีป้องกัน Deadlock และ `SELECT FOR UPDATE SKIP LOCKED` ที่ทำให้ระบบ Queue รันได้เร็วโดยไม่ชนกัน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตาราง `jobs` ใช้เป็นคิวงาน (Task Queue) มี Worker 10 ตัวทำงานพร้อมกัน ทุกตัวรันคำสั่ง:
>
> ```sql
> SELECT * FROM jobs WHERE status = 'PENDING' LIMIT 1;
> UPDATE jobs SET status = 'PROCESSING' WHERE id = {id_from_select};
> ```
>
> **คำถาม:** ตอนที่มีงานไหลเข้ามาก มีโอกาสไหมที่ Worker 2 ตัวจะได้งาน (ID) เดียวกัน แล้วคุณจะแก้ยังไงโดยไม่ให้ Worker ตัวอื่นต้องรอนาน

**หยุดคิดสักครู่** `Transaction` ปกติพอไหม

---

## ผลตอบรับ (Feedback)

| สิ่งที่คุณอาจคิด | การวิเคราะห์ |
|---|---|
| "ใช้ Transaction ธรรมดาก็พอ" | [incorrect] **ผิด** ภายใต้ระดับ Isolation ปกติ (Read Committed) Worker ทั้ง 2 ตัวเห็นแถวเดียวกันที่ยังเป็น `PENDING` พร้อมกันได้ |
| "ใช้ `SELECT ... FOR UPDATE`" | [partial] ดีขึ้น เพราะล็อกแถวไว้ แต่ Worker ตัวที่ 2 ต้อง **"รอ (Block)"** จนกว่าตัวแรกจะ Commit ถ้ามี Worker เยอะ ระบบจะช้าลงมาก |
| "ใช้ `FOR UPDATE SKIP LOCKED`" | [correct] **ถูก** Worker ตัวที่ 2 จะข้ามแถวที่ถูกล็อกไปเอาแถวถัดไปทันที ไม่ต้องรอกันและไม่ได้งานซ้ำกัน (ผลลัพธ์อาจดูไม่ตรงกับข้อมูลทั้งตารางในขณะนั้น ซึ่งยอมรับได้กับคิวงาน แต่ไม่เหมาะกับงานอื่น) ยังแย่งกันที่ดัชนีหรือ I/O ได้ จึงไม่ได้แปลว่าทุกตัวทำงานเต็มที่ 100% [source: PostgreSQL Documentation: SELECT, The Locking Clause] |

---

### คำอธิบาย (Explain)

PostgreSQL มี Lock หลายระดับให้ควบคุมการเข้าถึงข้อมูลได้ละเอียด โดยเฉพาะตอนที่ MVCC อย่างเดียวไม่พอสำหรับความต้องการทางธุรกิจ [source: PostgreSQL Documentation — Explicit Locking]

### 1. ลำดับชั้นของการล็อก (Lock Hierarchy)

Lock มีหลายระดับ แต่ที่ควรรู้มี 2 ระดับหลัก:

- **Row-Level Locks:** ล็อกเฉพาะแถวที่กำลังแก้ไข (เช่น `SELECT FOR UPDATE`)
- **Table-Level Locks:** ล็อกทั้งตาราง (เช่น `ALTER TABLE` หรือ `DROP TABLE`) พยายามหลีกเลี่ยงใน Production

### 2. SELECT FOR UPDATE

ใช้เมื่อต้องจองข้อมูลเพื่อแก้ไข และไม่ให้คนอื่นมาแตะ:

- **`FOR UPDATE`:** ล็อกแถว ห้ามคนอื่น UPDATE/DELETE/SELECT FOR UPDATE (คนอื่นต้องรอ)
- **`FOR UPDATE SKIP LOCKED`:** ถ้าแถวโดนล็อกอยู่ ให้ **"ข้าม"** ไปเลย (เหมาะกับระบบ Queue)
- **`FOR UPDATE NOWAIT`:** ถ้าแถวโดนล็อกอยู่ ให้ **"Error"** ทันที (ไม่ต้องรอ)

### 3. Deadlock: เมื่อต่างคนต่างรอ

Deadlock เกิดเมื่อ Transaction A ล็อก Row 1 แล้วจะไปล็อก Row 2 ขณะที่ Transaction B ล็อก Row 2 แล้วจะไปล็อก Row 1 ต่างคนต่างรอจนไม่มีใครไปต่อได้

- **วิธีป้องกัน:** ล็อกข้อมูลตามลำดับเดียวกันเสมอในทุก Code (เช่น เรียงตาม ID ก่อนล็อก)

---

## ขยายความ (Extend)

### Advisory Locks: การสร้าง Lock ของเราเอง

บางครั้งเราไม่ได้อยากล็อกแถวในฐานข้อมูล แต่อยากล็อก "ตรรกะบางอย่าง" เช่น ไม่ให้ Cron Job รันซ้ำพร้อมกัน กรณีนี้ใช้ **Advisory Locks** ได้

```sql
-- ลองจอง Lock หมายเลข 12345
SELECT pg_try_advisory_lock(12345); 
-- ถ้าได้คืน true ถ้ามีคนจองอยู่คืน false ทันทีโดยไม่รอ
```

### การตรวจสอบ Lock ที่ค้างอยู่

ถ้าระบบช้าผิดปกติ ตรวจได้ว่าใครล็อกใครอยู่

```sql
SELECT pid, state, query, wait_event_type, wait_event 
FROM pg_stat_activity 
WHERE wait_event_type = 'Lock';
```

### การใช้ SELECT FOR SHARE

ถ้าต้องการแค่ "อ่าน" และให้ "ห้ามใครแก้แถวนี้จนกว่าจะอ่านจบ" แต่ยังให้คนอื่น "อ่าน" พร้อมกันได้ ใช้ `FOR SHARE` (เบากว่า `FOR UPDATE`)

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. คำสั่งใดช่วยให้ระบบ Job Queue ทำงานแบบขนาน (Parallel) ได้ดีที่สุด
> 2. ถ้าเกิด Error `deadlock detected` วิธีแก้เบื้องต้นที่ดีที่สุดคืออะไร
> 3. `SELECT ... FOR UPDATE` บล็อกคนที่ใช้ `SELECT` ธรรมดาหรือไม่

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**`SELECT ... FOR UPDATE SKIP LOCKED`**

**เรียงลำดับการเข้าถึงข้อมูล (Lock Order):** ตรวจ Code และบังคับให้ทุกที่ล็อกเรียงตาม Primary Key (เช่น `ORDER BY id`) เสมอ

**ไม่บล็อก** `SELECT` ธรรมดาอ่านข้อมูลได้ตลอด (ข้อดีของ MVCC) แต่จะบล็อกคนที่พยายาม `UPDATE` หรือ `SELECT FOR UPDATE` ในแถวเดียวกัน

</details>

---

## สะท้อนคิด (Reflect)

ระบบยอดเงินคงเหลือ (Wallet) หรือระบบตัดสต็อกของคุณมีโอกาสเกิด Race Condition ไหม ถ้า Transaction 2 อันรันพร้อมกัน ยอดเงินจะยังถูกต้องหรือเปล่า ถ้ายังใช้แค่ `UPDATE balance = balance - 100` โดยไม่ล็อกแถวให้เหมาะสม คุณกำลังเสี่ยงอยู่

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[05-vacuum-mvcc\|VACUUM & MVCC: ความสัมพันธ์ระหว่างการล็อกและ Snapshot ของข้อมูล]]
- [[11-transactions-isolation\|Isolation Levels: วิธีที่แต่ละระดับจัดการความเข้มงวดของการล็อกต่างกัน]]
- [[10-explain-analyze\|EXPLAIN ANALYZE: วิธีตรวจสอบว่า Query ของคุณคอขวดที่การรอ Lock หรือไม่]]
