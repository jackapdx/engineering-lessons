---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [database, system-design, indexing, partitioning, trade-offs]
prerequisites: [04-database-sharding]
---

# การเลือกใช้ Global Index vs Local Index (Global vs Local Indexes)

---

## ปฐมนิเทศ (Orient)

เมื่อฐานข้อมูลใหญ่จนต้องทำ Partitioning หรือ Sharding (แบ่งข้อมูลเป็นส่วน ๆ) ปัญหาถัดมาคือ **การสร้าง Index** ให้ค้นหาได้เร็ว เพราะข้อมูลไม่ได้อยู่ที่เดียวกันอีกแล้ว คุณต้องเลือกว่าจะสร้าง Index แยกตามแต่ละ Partition (Local Index) หรือสร้าง Index รวมที่ครอบคลุมทุก Partition (Global Index) การเลือกนี้เป็น trade-off ที่กระทบทั้งความเร็วในการอ่าน (Read Latency) และความเร็วในการเขียนและดูแลข้อมูล (Write Latency & Maintenance)

## ลองทำก่อน (Attempt)

**สถานการณ์:**
คุณออกแบบระบบ E-commerce ที่มีตาราง `orders` ขนาด 5TB ทีมตัดสินใจทำ Partitioning ตาม `created_at` (แบ่งเป็นรายเดือน) เพื่อให้จัดการข้อมูลเก่าได้ง่าย (Data Retention)

ระบบมี 2 query patterns หลัก
1. การค้นหาของ User: หา order ล่าสุดของตัวเอง `SELECT * FROM orders WHERE user_id = X ORDER BY created_at DESC LIMIT 10` (ประมาณ 5,000 req/s)
2. การค้นหาของ Admin/ระบบ Support: ค้นหา order จาก `order_reference_code` (UUID แบบสุ่ม) `SELECT * FROM orders WHERE order_reference_code = Y` (ประมาณ 100 req/s)

**ข้อจำกัด:**
- ตาราง `orders` มีการ Insert ข้อมูลใหม่ตลอดเวลา (Write-heavy)
- Query ด้วย `order_reference_code` ต้องตอบใน < 50ms เพราะระบบ Support ใช้แบบ real-time
- ลบ Partitioning ตาม `created_at` ไม่ได้ เพราะเป็นข้อบังคับเรื่อง Storage Cost

**คำถาม:**
เพื่อให้ค้นหาด้วย `order_reference_code` ได้เร็วที่สุดภายใต้ข้อจำกัดนี้ ควรออกแบบ Index ของคอลัมน์ `order_reference_code` อย่างไร

**หยุดตรงนี้ก่อน:** ลองคิดถึง Trade-off ของแต่ละวิธีก่อนไปดูผลตอบรับ

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "Local Index บนคอลัมน์ `order_reference_code` ในทุก Partition" | [partial] **ยังไม่ตรงกับ Query Pattern** Local Index แปลว่าเมื่อหาด้วย `order_reference_code` (ที่ไม่ระบุเดือน) Database ต้องไปสแกนใน **ทุก** Partition (Scatter-Gather) ทำให้ Read Latency สูง และรับประกัน < 50ms ไม่ได้ |
| "ตารางใหม่ `order_lookup` เก็บแค่ `order_reference_code` กับ `created_at` แล้วทำ Index" | [partial] **ใกล้เคียง** วิธีนี้คือจำลอง Global Index ขึ้นมาเอง ช่วยเรื่อง Read ได้จริง แต่ต้องแลกกับ Write Amplification (เขียน 2 ที่) และอาจเกิด Inconsistency ระหว่าง 2 ตารางถ้าจัดการ Transaction ไม่ดี |
| "Global Secondary Index (GSI) บนคอลัมน์ `order_reference_code`" | [correct] **ถูก** Query ที่ไม่ระบุ Partition Key ต้องมี Global Index เพื่อชี้ไปยัง Partition ที่ถูกต้องทันที แม้จะเพิ่ม Write Overhead ตอน Insert แต่คุ้ม เพราะรับประกัน Read Latency ให้ระบบ Support ได้ |

**ทำไมเหตุผลข้อนี้สำคัญ**
"Index ไม่ได้ฟรี" เมื่อทำ Partitioning, Local Index ทำให้เขียนเร็วและลบ Partition ทิ้งง่าย แต่ Query ที่ไม่มี Partition Key จะช้าลงมาก ส่วน Global Index ทำให้ Query เร็ว แต่เขียนช้าลงและลบ Partition ยากขึ้น ต้องตัดสินใจจาก SLA และ Query Pattern ของระบบ

## คำอธิบาย (Explain)

เมื่อข้อมูลถูกแบ่ง (Partitioned) การสร้าง Index มี 2 รูปแบบหลัก ซึ่งมี Trade-off ตรงข้ามกัน

### 1. Local Index (Partition-Aligned Index)

Index ถูกสร้างและเก็บแยกไว้คู่กับข้อมูลในแต่ละ Partition เหมือน Index ประจำหมู่บ้าน

| Approach | Solves | What You Give Up | Best When |
|---|---|---|---|
| **Local Index** | จัดการข้อมูลง่าย (เช่น Drop Partition ข้อมูลเก่าไม่กระทบ Index ของเดือนอื่น) และไม่เป็นคอขวดตอน Write | **Cross-Partition Query Performance:** ถ้า Query ไม่ระบุ Partition Key ระบบต้องสแกน Index ของทุก Partition (Scatter-Gather) ทำให้ช้า | Query ส่วนใหญ่ระบุ Partition Key มาด้วยเสมอ (เช่น หาด้วย `user_id` และ `created_at` พร้อมกัน) |

### 2. Global Index (Non-Aligned Index)

Index โครงสร้างเดียวที่ครอบคลุมข้อมูลของทุก Partition เหมือนสมุดหน้าเหลืองรวมของทั้งประเทศ ที่บอกได้ว่าข้อมูลนั้นอยู่หมู่บ้านไหน

| Approach | Solves | What You Give Up | Best When |
|---|---|---|---|
| **Global Index** | **Read Performance:** ค้นหาด้วยเงื่อนไขอื่นที่ไม่ใช่ Partition Key ได้เร็ว (O(1) หรือ O(log N) partition lookup) | **Write Performance & Maintenance:** ทุกครั้งที่ Insert/Update ข้อมูลใน Partition ใด ต้องอัปเดต Global Index (เกิด Contention) และถ้าลบ Partition ทิ้ง Global Index ต้องถูก Rebuild หรือมีข้อมูลขยะค้าง | มี Query Pattern สำคัญที่ต้องค้นหาโดยไม่รู้ Partition Key และยอมรับ Write Penalty ได้ |

```sql
-- ตัวอย่าง (PostgreSQL) - การสร้าง Local Index
-- ข้อจำกัด: Query หา order_code โดยไม่ระบุ created_at จะต้องสแกนทุก Partition
CREATE INDEX idx_orders_ref_code ON orders (order_reference_code); 
-- ใน PostgreSQL ถ้า orders เป็น Partitioned Table คำสั่งนี้จะสร้าง Local Index ในทุก Partition โดยอัตโนมัติ

-- ตัวอย่าง Global Index ใน Cloud Spanner (GoogleSQL)
-- Spanner ไม่มีคำสั่ง CREATE GLOBAL INDEX ใช้ CREATE INDEX ธรรมดา ซึ่งเป็น Global Index ในตัว
-- เพิ่ม STORING เพื่อเก็บคอลัมน์ที่ต้องใช้ตอนอ่านไว้ใน Index จะได้ไม่ต้องกลับไปอ่านตารางหลัก
-- ถ้าต้องการให้ Index เก็บอยู่คู่กับข้อมูลแถวแม่ (เหมือน Local) ให้ใช้ INTERLEAVE IN (เฉพาะตารางลูกของ Interleaved Table)
CREATE INDEX idx_orders_ref_code ON orders (order_reference_code) STORING (created_at);

-- DynamoDB ไม่ใช้ SQL: Global Secondary Index (GSI) กำหนดผ่าน API หรือ IaC (เช่น GlobalSecondaryIndexes ใน CreateTable/UpdateTable)
-- GSI มี Partition Key ของตัวเอง (เช่น order_reference_code) และอัปเดตแบบ Asynchronous จึงอ่านได้แบบ Eventually Consistent เท่านั้น
-- Local Secondary Index (LSI) ใช้ Partition Key เดียวกับตารางหลัก และต้องสร้างตอน CreateTable
```

> **อ้างอิง:** [PostgreSQL 17 docs: Partitioning and Indexes] (Note: PostgreSQL Native ยังไม่รองรับ Global Index แบบแท้จริงบน Partitioned Tables แต่ใช้วิธีอื่นชดเชย)

## ขยายความ (Extend)

การเลือกระหว่าง Global และ Local Index คือการเลือกระหว่าง **Read Performance** กับ **Write/Maintenance Performance**

### ควรใช้ Local Index เมื่อ...

- Query ส่วนใหญ่ระบุ Partition Key มาด้วย (เช่น ถ้าแบ่งตามเดือน การค้นหาก็มักระบุเดือน)
- ระบบนำข้อมูลเก่าออก (Data Pruning / Drop Partition) บ่อย เพราะ Drop Partition เป็นการเลิกใช้ทั้งก้อน ไม่ต้องลบทีละแถว จึงเร็วมาก
- ระบบเป็น Write-heavy มาก และไม่ต้องการให้ Global Index กลายเป็นคอขวด (Contention Point)

### ควรหลีกเลี่ยง Local Index เมื่อ...

- มี Query สำคัญที่ Filter ด้วยคอลัมน์อื่นที่ไม่เกี่ยวกับ Partition Key

### ควรใช้ Global Index (หรือ GSI) เมื่อ...

- มี Query ที่หลีกเลี่ยงไม่ได้ และต้องค้นหาจาก Field อื่นที่ไม่ใช่ Partition Key (เช่น ค้นหาด้วย Email ในตารางที่แบ่งตาม User ID)
- ต้องการรับประกัน Read Latency ให้ต่ำและคงที่ (Predictable Read Performance)
- ระบบเป็น Read-heavy มากกว่า Write-heavy

### สิ่งที่ต้องแลก (Trade-offs) ถ้าฝืนใช้ผิดแบบ

- **ใช้ Local Index กับ Query ที่ไม่มี Partition Key:** เกิด **Scatter-Gather** คือระบบส่ง Query ไปทุก Partition พร้อมกันแล้วรวมผลลัพธ์ ถ้ามี 100 Partitions ก็ต้องทำ 100 Index Scans เปลือง CPU และช้ามาก
- **ใช้ Global Index ในระบบที่ลบข้อมูลบ่อย:** เมื่อ Drop Partition ข้อมูลใน Global Index จะกลายเป็น "Orphaned" หรือ "Stale" การจัดการ (Rebuild/Cleanup Global Index) ใช้เวลานานและล็อกระบบ (Locking)

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าเก็บ Log ระบบ 10TB โดยทำ Partition รายวัน และมีระบบ Alert ที่สแกนหาคำว่า "ERROR" ใน log ของวันนี้เท่านั้น ควรใช้ Index แบบไหนกับคอลัมน์ log_level
> 2. จากสถานการณ์ใน "ลองทำก่อน" (Attempt) ถ้าเปลี่ยนมาใช้ PostgreSQL ซึ่งตอนนี้ยังไม่รองรับ Global Index บน Partitioned table จะแก้ปัญหานี้อย่างไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Local Index** เพราะ Query ระบุ Partition Key (ของวันนี้) ชัดเจน Local Index จึงเร็วพอ และเมื่อต้องลบ Log เก่า ก็ Drop Partition ของวันนั้นได้ทันที โดยไม่ต้อง Rebuild Index
2. **สร้าง Lookup Table จำลอง Global Index** สร้างตารางใหม่ (เช่น `order_reference_lookup`) ที่มีแค่คอลัมน์ `order_reference_code` และ `created_at` (Partition Key) ตอนที่แอป Insert ข้อมูล ให้ Insert 2 ตารางใน Transaction เดียวกัน เมื่อต้องค้นด้วย `order_reference_code` ให้หาในตาราง Lookup ก่อน เอา `created_at` ไป Query ตารางหลักต่อ (Trade-off: Write Amplification และต้องเขียนโค้ดจัดการเอง)

</details>

## สะท้อนคิด (Reflect)

ในระบบ Database หรือ DynamoDB ที่คุณดูแลอยู่ มี Secondary Index ตัวไหนที่เป็น Global Index บ้าง เคยเจอไหมว่า Global Index ทำให้ระบบช้าตอน Bulk Insert หรือตอนลบข้อมูลจำนวนมาก ถ้าเจอ คุณจะออกแบบ Partition Key ใหม่ให้มันกลายเป็น Local Index ได้หรือไม่

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Core/04-database-sharding|Database Sharding]]
- [[../Core/10-monolith-microservice-monorepo|Monolith vs Microservices vs Monorepo]]
