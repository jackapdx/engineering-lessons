---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [postgres, system-design, reliability]
---

# วิกฤต Transaction ID Wraparound (The Database Hard-Stop)

---

## ปฐมนิเทศ (Orient)

PostgreSQL มีปัญหาที่เหมือนระเบิดเวลาเรียกว่า **Transaction ID (TXID) Wraparound** ถ้าไม่รู้จักมัน วันหนึ่ง Database อาจหยุดรับคำสั่ง Write (INSERT/UPDATE/DELETE) ทันทีเพื่อกันข้อมูลเสีย และคุณทำได้แค่รอ `VACUUM` ทำงานเป็นชั่วโมงหรือเป็นวัน บทนี้อธิบายเบื้องหลังใน MVCC และวิธีที่ Senior Engineer ป้องกันปัญหานี้

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณเป็น Lead Engineer ของ Startup ที่โตเร็วมาก (Hyper-growth) ระบบประมวลผลธุรกรรมนับล้านต่อวันบน PostgreSQL
>
> คืนวันเสาร์ 03:00 น. ระบบแจ้งเตือนว่า **"database is not accepting commands to avoid wraparound data loss"** และทุกอย่างกลายเป็น Read-only ทันที
>
> **คำถาม:**
> 1. ทำไม PostgreSQL ถึงต้อง "หยุด" ระบบของคุณ
> 2. คุณจะตรวจได้ยังไงว่าตอนนี้แย่แค่ไหน (เหลือเวลาอีกเท่าไหร่)
>
> **หยุดตรงนี้ก่อน** ลองนึกถึงความรู้เรื่อง MVCC ที่คุณมี

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "Restart เครื่องน่าจะหาย" | [incorrect] **อันตรายมาก** นี่ไม่ใช่บั๊ก แต่เป็นกลไกความปลอดภัย การ Restart ไม่ช่วยอะไร และอาจทำให้ `VACUUM` ต้องเริ่มใหม่ |
| "เพิ่ม Disk หรือ CPU" | [partial] **แก้ไม่ตรงจุด** ปัญหานี้เกี่ยวกับ Counter 32-bit ที่กำลังจะเต็ม ไม่ใช่ทรัพยากรเครื่อง |
| "รัน VACUUM FREEZE ทันที" | [correct] **ใช่** ต้องให้ PostgreSQL "Freeze" แถวข้อมูลเก่า เพื่อให้เลข TXID กลับมาใช้ใหม่ได้ |

**ทำไมหลายคนพลาด** เพราะมักมองว่า `autovacuum` ทำงานเองได้เสมอ แต่ในระบบที่ Write หนักมาก `autovacuum` อาจทำงานไม่ทัน หรือถูก Long-running transaction บล็อกไว้

---

## คำอธิบาย (Explain)

### 1. ทำไมต้องมี Wraparound

PostgreSQL ใช้ **MVCC (Multi-Version Concurrency Control)** ทุกครั้งที่ Update ข้อมูล มันไม่ทับข้อมูลเก่า แต่สร้าง "Version ใหม่" และติดป้ายว่าแถวนี้ถูกสร้างโดย Transaction ID (TXID) ไหน

เลข TXID เป็นตัวเลข **32-bit** ซึ่งมีค่าสูงสุดประมาณ **4,300 ล้าน** (2^32 = 4,294,967,296)

- เพื่อประหยัดเนื้อที่ PostgreSQL จึงใช้การวนซ้ำ (Circular)
- โดยกำหนดให้เลขครึ่งหนึ่ง (2,100 ล้าน) อยู่ใน "อดีต" และอีกครึ่งอยู่ใน "อนาคต"

### 2. Wraparound คืออะไร

ถ้าเลข TXID วิ่งไปเรื่อย ๆ จนวนกลับมาทับเลขเดิม ข้อมูลที่เคยอยู่ในอดีตจะกลายเป็นอยู่ในอนาคตทันที

- **ผลลัพธ์:** ข้อมูลเก่าจะ "หายตัวไป" (Invisible) เพราะ PostgreSQL คิดว่ายังไม่เกิดขึ้น

### 3. กลไกการป้องกัน

ก่อนถึงจุดนั้น PostgreSQL จะเข้าสู่โหมด **Safety Shutdown**:

- **200 ล้าน TXID:** เริ่มรัน `autovacuum` แบบเข้มข้น (to prevent wraparound)
- **เหลือน้อยกว่า 3 ล้านสุดท้าย:** หยุดออก TXID ใหม่ ทำให้รับคำสั่ง Write ไม่ได้ (ตามเอกสาร PostgreSQL 17) และจะมี Warning ตั้งแต่เหลือ 40 ล้าน [source: PostgreSQL Documentation: Routine Vacuuming]

---

## ขยายความ (Extend)

### วิธี Monitor

อย่ารอให้ระบบล่ม รัน Query นี้เพื่อดูว่าเหลือเวลาแค่ไหน:

```sql
SELECT 
    datname, 
    age(datfrozenxid) AS age_in_txids,
    round(100 * age(datfrozenxid) / 2000000000.0, 2) AS percent_towards_wraparound
FROM pg_database
ORDER BY age_in_txids DESC;
```

ถ้า `percent_towards_wraparound` เกิน 50% (1,000 ล้าน) ควรเริ่มกังวล

### วิธีป้องกัน: Tuning Autovacuum

ในระบบที่ Write หนัก ค่า Default มักไม่พอ:

```sql
-- ปรับให้ Autovacuum ทำงานเร็วขึ้นและบ่อยขึ้น
ALTER SYSTEM SET autovacuum_vacuum_cost_limit = 1000; -- ยอมให้กิน I/O มากขึ้น
ALTER SYSTEM SET autovacuum_freeze_max_age = 500000000; -- เริ่ม Freeze เร็วขึ้นที่ 500 ล้าน
```

### Long-running Transactions

ต่อให้ตั้ง `autovacuum` ดีแค่ไหน ถ้ามี Transaction ค้างไว้นานเกินไป (Idle in transaction) `VACUUM` จะลบข้อมูลเก่าไม่ได้เลย

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. เลข TXID ของ PostgreSQL มีขนาดกี่ bit และรองรับได้สูงสุดเท่าไหร่
> 2. `autovacuum` จะเริ่มทำงานแบบ "Force" (to prevent wraparound) เมื่อ TXID ถึงเท่าไหร่
> 3. อะไรคือสาเหตุหลักที่ทำให้ `VACUUM` เคลียร์ TXID ไม่ได้ แม้ตั้งค่าไว้ดีแล้ว

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**32-bit (ประมาณ 4,300 ล้าน)** แต่ใช้จริงได้แค่ราว 2,100 ล้านต่อด้าน เพราะต้องแบ่งเป็นอดีตกับอนาคต

**200 ล้าน** (โดย Default)

**Long-running Transactions** หรือสภาวะ **Idle in transaction** ที่ค้างไว้นาน ทำให้ Cleanup Horizon ไม่ขยับ

</details>

---

## สะท้อนคิด (Reflect)

ในระบบที่คุณดูแล เคยเช็ค `age(datfrozenxid)` บ้างไหม การที่ `autovacuum` กำลังรันอยู่ ไม่ได้แปลว่ามันทำงานสำเร็จ ต้องเข้าใจขีดจำกัดของเครื่องมือที่ใช้

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[05-vacuum-mvcc\|MVCC และ VACUUM พื้นฐาน]]
- [[09-locking-concurrency\|การจัดการ Lock และ Transaction]]
