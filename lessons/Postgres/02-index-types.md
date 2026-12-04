---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Index Types (รู้จักดัชนีทั้ง 7: เมื่อไหร่ควรใช้อะไร)

---

## ปฐมนิเทศ (Orient)

**Index (ดัชนี)** เหมือนสารบัญของหนังสือ ช่วยหาข้อมูลได้เร็วโดยไม่ต้องอ่านทั้งเล่ม (Sequential Scan) แต่นักพัฒนามักใช้แค่ **B-tree** (Default) โดยไม่รู้ว่า PostgreSQL มีดัชนีประเภทอื่นอีกมาก

บทนี้ดูว่าเมื่อไหร่ควรใช้ดัชนีประเภทพิเศษ เช่น **GIN** สำหรับค้นหาในข้อความ, **GiST** สำหรับพิกัดแผนที่ หรือ **BRIN** สำหรับข้อมูลขนาดใหญ่ ซึ่งในบางกรณี (เช่น เลือกชนิดดัชนีตรงกับรูปแบบ Query) ทำให้ Query เร็วขึ้นมากและใช้ทรัพยากรน้อยลง

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตารางเก็บ Log การเข้าใช้งาน (Audit Logs) 500 ล้านแถว เรียงตามเวลา (`created_at`) ต้องการดึงข้อมูลย้อนหลัง 1 ชั่วโมงให้เร็ว
>
> **คำถาม:** ถ้าต้องการประหยัดพื้นที่ Disk ให้มากที่สุด (Index Size ต้องเล็ก) ควรใช้ Index ประเภทใด (Hint: ไม่ใช่ B-tree)

**หยุดคิดสัก 30 วินาที** ลองเทียบระหว่างความเร็วกับขนาดพื้นที่

---

## ผลตอบรับ (Feedback)

| ประเภทดัชนี | การวิเคราะห์ (Senior Perspective) |
|---|---|
| **B-tree** (Default) | [correct] เป็นมาตรฐาน เร็วมากสำหรับการค้นหาแบบจุด (Equality) และแบบช่วง (Range) แต่กินพื้นที่เยอะ (ขนาดอาจใหญ่ถึง 10-20% ของตาราง) |
| **BRIN** (Block Range Index) | [correct] **ถูก** เหมาะกับข้อมูลที่เรียงตามธรรมชาติ (เช่น วันที่) ดัชนีเล็กกว่า B-tree มาก เพราะเก็บแค่ Min/Max ต่อกลุ่มของ Block ขนาดที่ต่างกันได้หลายระดับตามข้อมูลและค่า `pages_per_range` (ถ้าข้อมูลไม่เรียงตามค่าที่ค้นหา BRIN จะช่วยแทบไม่ได้) [source: PostgreSQL Documentation: BRIN Indexes] |
| **GIN** (Generalized Inverted Index) | [partial] ผิดทาง GIN เหมาะกับการค้นหา "ข้างใน" ข้อมูลซับซ้อน เช่น JSONB หรือ Full-text Search |

---

## คำอธิบาย (Explain)

### ดัชนี 7 แบบของ PostgreSQL

#### 1. B-tree (Balanced Tree)

- **ใช้เมื่อ:** 90% ของงานทั่วไป (Equality `=`, Range `>`, `<`, `BETWEEN`, `IN`)
- **จุดเด่น:** รองรับเกือบทุก Data Type และใช้จัดลำดับ (`ORDER BY`) ได้

#### 2. BRIN (Block Range Index)

- **ใช้เมื่อ:** ตารางขนาดใหญ่ (100M+ rows) ที่ข้อมูลเรียงตามเวลาหรือตัวเลข
- **หลักการ:** เก็บค่า Min/Max ของแต่ละบล็อกข้อมูลแทนที่จะเก็บทุกค่า จึงประหยัดพื้นที่มาก

#### 3. GIN (Generalized Inverted Index)

- **ใช้เมื่อ:** ค้นหาใน JSONB, Full-text search (`tsvector`) หรือ Array
- **จุดเด่น:** ตอบคำถามว่า "ค่านี้อยู่ในเซ็ตข้อมูลนี้ไหม" ได้เร็วมาก

#### 4. GiST (Generalized Search Tree)

- **ใช้เมื่อ:** พิกัดแผนที่ (Geometry/Geography), ช่วงเวลาที่ซ้อนทับกัน (Overlapping Ranges)
- **จุดเด่น:** ค้นหาข้อมูลเชิงพื้นที่ เช่น "ร้านอาหารที่อยู่ใกล้ฉันที่สุด"

#### 5. Hash Index

- **ใช้เมื่อ:** ค้นหาแบบเท่ากับเท่านั้น (`=`)
- **ข้อสังเกต:** ปัจจุบัน B-tree ทำได้ดีพอกันและรองรับฟีเจอร์มากกว่า คนจึงไม่ค่อยใช้ Hash

#### 6. Partial Index (ดัชนีเฉพาะส่วน)

- สร้าง Index เฉพาะแถวที่สนใจ เช่น เฉพาะ Order ที่ยังไม่ได้ส่ง

```sql
CREATE INDEX idx_pending_orders ON orders (id) WHERE status = 'PENDING';
-- ช่วยลดขนาด Index และเพิ่มความเร็วในการเขียนข้อมูล (Write Throughput)
```

#### 7. Covering Index (INCLUDE)

- เก็บค่าของ Column อื่นไว้ใน Index เลย จะได้ไม่ต้องอ่านจากตารางจริง (Index-only Scan)

```sql
CREATE INDEX idx_user_email ON users (id) INCLUDE (email);
-- SELECT email FROM users WHERE id = 123 จะอ่านแค่ Index
```

---

## ขยายความ (Extend)

### Index-only Scan

เมื่อ PostgreSQL พบว่าข้อมูลที่ต้องการอยู่ใน Index ครบ มันจะไม่ต้องโหลดข้อมูลจากตารางจริง (Heap) เลย นี่คือเป้าหมายหลักของการทำ Query Optimization

### Write Amplification: ราคาที่ต้องจ่าย

ทุกครั้งที่เพิ่ม Index การเขียนข้อมูล (INSERT/UPDATE) จะช้าลง เพราะฐานข้อมูลต้องอัปเดตทุก Index ที่สร้างไว้
- **คำแนะนำ:** อย่าสร้าง Index เกินจำเป็น และลบดัชนีที่ไม่ได้ใช้ออกเสมอ (ดูได้จาก `pg_stat_user_indexes`)

### การสร้างดัชนีโดยไม่กระทบระบบ (CONCURRENTLY)

ถ้าสร้าง Index บนตารางที่มีคนใช้งานอยู่ ปกติจะ Lock ตารางนั้น ใน Production ให้ใช้ `CONCURRENTLY` เสมอ

```sql
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders (customer_id);
-- ระบบทำงานต่อได้ปกติ แต่การสร้าง Index จะใช้เวลานานขึ้นเล็กน้อย
```

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:** เลือกประเภท Index ที่เหมาะสมที่สุด
> 1. ตารางเก็บรูปภาพ ที่ต้องการค้นหาด้วยพิกัดละติจูด/ลองจิจูด
> 2. ตารางเก็บข้อความแชทขนาด 1 TB ที่ต้องการค้นหาคำที่อยู่ในประโยค
> 3. ตารางเก็บอุณหภูมิเซนเซอร์ที่ส่งข้อมูลทุกวินาที เรียงตามเวลา

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **GiST** (เชิงพื้นที่)
2. **GIN** (ค้นหาภายในข้อมูลซับซ้อน)
3. **BRIN** (ประหยัดพื้นที่สำหรับข้อมูลที่เรียงตามเวลา)

</details>

---

## สะท้อนคิด (Reflect)

ลองตรวจขนาดดัชนีในฐานข้อมูลของคุณ มี Index ไหนที่ใหญ่กว่าตัวตารางจริงไหม เปลี่ยนเป็น BRIN หรือทำ Partial Index เพื่อประหยัดพื้นที่และเขียนได้เร็วขึ้นได้หรือเปล่า

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[08-full-text-search\|Full-Text Search: การใช้ GIN Index ค้นหาข้อความขั้นสูง]]
- [[10-explain-analyze\|EXPLAIN ANALYZE: วิธีเช็คว่า Query ของคุณใช้ Index ประเภทไหน]]
- [[12-extensions-ecosystem\|Extensions: PostGIS ที่ใช้ GiST อย่างเต็มประสิทธิภาพ]]
