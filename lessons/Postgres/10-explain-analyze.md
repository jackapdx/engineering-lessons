---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# EXPLAIN ANALYZE (อ่านใจฐานข้อมูลและปรับแต่ง Query)

---

## ปฐมนิเทศ (Orient)

ถ้าเปรียบ PostgreSQL เป็นรถยนต์ `EXPLAIN ANALYZE` ก็คือเครื่องสแกนที่บอกว่าเครื่องยนต์ทำงานยังไง คอขวดอยู่ตรงไหน และทำไมถึงช้ากว่าที่ควร

บทนี้อธิบายวิธีอ่าน Query Plan, ความต่างระหว่างสิ่งที่ Database **"คาดการณ์"** (Estimate) กับสิ่งที่เกิดขึ้น **"จริง"** (Actual) และวิธีหาจุดที่เป็นปัญหาเพื่อปรับให้ Query เร็วขึ้น

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมี Query ที่ช้ามาก จึงรัน `EXPLAIN ANALYZE` และเจอผลลัพธ์นี้:
>
> ```sql
> Seq Scan on orders (cost=0.00..15240.00 rows=500 width=120)
> Filter: (customer_id = 42)
> Rows Removed by Filter: 999500
> ```
>
> **คำถาม:** จากข้อมูลนี้ ปัญหาที่แท้จริงคืออะไร และค่า `cost` 15240.00 บอกอะไรเราได้บ้าง

**หยุดคิดสักครู่** `Rows Removed by Filter` เกือบ 1 ล้านแถว แปลว่าอะไร

---

## ผลตอบรับ (Feedback)

| สิ่งที่คุณเห็นใน Plan | การวิเคราะห์ |
|---|---|
| **Seq Scan** | [incorrect] **คอขวด** ฐานข้อมูลอ่านทั้งตารางเพื่อหาข้อมูลไม่กี่แถว เพราะไม่มี Index หรือ Index ไม่ถูกใช้ |
| **Rows Removed by Filter** | [partial] **น่าเป็นห่วง** ระบบหยิบ 1 ล้านแถวขึ้นมาตรวจแล้วทิ้ง 999,500 แถว เสีย CPU และ I/O มาก |
| **Cost** | **ตัวเลขเปรียบเทียบ:** ค่านี้ไม่ใช่เวลา (วินาที) แต่เป็นหน่วยที่ Postgres ใช้คำนวณว่า "แผนไหนถูกที่สุด" ยิ่งน้อยยิ่งดี |

---

## คำอธิบาย (Explain)

### 1. EXPLAIN vs EXPLAIN ANALYZE

- **EXPLAIN:** บอกแค่ **"แผน"** ที่ฐานข้อมูลคิดจะทำ (ไม่รันจริง) ใช้กับ Query ที่รันนานมาก และเราแค่อยากเช็คเบื้องต้น
- **EXPLAIN ANALYZE:** รัน Query **"จริง"** และบอกเวลาที่ใช้จริง แม่นที่สุด แต่ต้องระวังถ้าใช้กับ `DELETE` หรือ `UPDATE` (แนะนำให้รันใน Transaction แล้ว Rollback)

### 2. Node Types ที่พบบ่อย

- **Seq Scan:** อ่านทั้งตาราง (แย่ถ้าตารางใหญ่)
- **Index Scan:** ใช้ Index หาตำแหน่งแถว แล้วค่อยไปอ่านข้อมูลจริง (ดี)
- **Index Only Scan:** อ่านแค่ Index ไม่ต้องแตะตารางเลย (ดีที่สุด)
- **Bitmap Index Scan:** รวบรวมตำแหน่งจาก Index ก่อน แล้วดึงข้อมูลเป็นก้อน (ดีสำหรับข้อมูลจำนวนปานกลาง)

### 3. Join Algorithms (การเชื่อมตาราง)

- **Nested Loop:** เอาแถวจากตาราง A ไปวนหาในตาราง B (ดีถ้า B มี Index)
- **Hash Join:** สร้าง Hash Table ใน Memory เพื่อจับคู่ (ดีสำหรับตารางใหญ่ทั้งคู่)
- **Merge Join:** เรียงทั้ง 2 ตารางก่อนแล้วจับคู่ (ดีถ้าข้อมูลถูกเรียงมาอยู่แล้ว)

---

## ขยายความ (Extend)

### การตรวจสอบ I/O ด้วย BUFFERS

ถ้าอยากรู้ว่า Query "อ่าน Disk" หนักแค่ไหน ใช้:

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
```

ดูค่า `Shared Read` (อ่านจาก Disk) และ `Shared Hit` (อ่านจาก Memory/Cache) เป้าหมายคือให้ `Shared Hit` สูงที่สุดเท่าที่ทำได้

### Statistics ที่ไม่อัปเดต: กับดักของ Planner

บางครั้งสร้าง Index แล้วแต่ Postgres ยังใช้ Seq Scan สาเหตุอาจเป็นเพราะ Statistics ที่ฐานข้อมูลเก็บไว้ไม่ตรงกับข้อมูลจริง

- **วิธีแก้:** รัน `ANALYZE table_name;` เพื่ออัปเดตข้อมูลให้ Planner

### เครื่องมือช่วยอ่าน (Visualizer)

ถ้าข้อความดิบอ่านยาก ใช้ **[Explain Dalibo](https://explain.dalibo.com/)** หรือ **[Postgres Explain Visualizer (PEV)](https://tatiyants.com/pev/)** เพื่อดูเป็นแผนภาพ

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. คำสั่งใดจะ "รัน Query จริง" เพื่อวัดเวลาที่แน่นอน
> 2. ถ้าเห็น `Nested Loop` ที่ใช้เวลานานมาก สิ่งแรกที่ควรตรวจคืออะไร
> 3. ค่า `Actual Time` ในหน่วยมิลลิวินาที (ms) จะปรากฏเมื่อใช้คำสั่งใด

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**`EXPLAIN ANALYZE`**

ตรวจว่า **Inner Table** (ตารางที่สองในลูป) มี Index บน Column ที่ใช้ Join หรือไม่

**`EXPLAIN ANALYZE`** เท่านั้น (EXPLAIN ปกติบอกแค่ Cost ซึ่งเป็นตัวเลขประมาณการ)

</details>

---

## สะท้อนคิด (Reflect)

ลองหยิบ Query ที่ช้าที่สุดในแอปมารัน `EXPLAIN ANALYZE` ดู เห็น `Seq Scan` ไหม หรือเห็น `Sort` ข้อมูลก้อนใหญ่ที่ไม่ได้ใช้ Index หรือเปล่า สมมติว่าการปรับแค่บรรทัดเดียว (เช่น เพิ่ม Index) ทำให้เร็วขึ้นราว 10 เท่า ตัวเลขนี้เป็นสถานการณ์สมมติ ผลจริงขึ้นกับข้อมูลและ Query

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-index-types\|Index Types: การเลือก Index ที่ถูกต้องเพื่อให้ Planner เลือกใช้ใน Plan]]
- [[09-locking-concurrency\|Locking & Concurrency: เข้าใจว่าการรอ Lock ไม่แสดงผลใน EXPLAIN Plan ปกติ]]
- [[01-table-partitioning\|Table Partitioning: วิธีอ่าน Plan เพื่อดูว่าระบบทำ Partition Pruning จริงหรือไม่]]
