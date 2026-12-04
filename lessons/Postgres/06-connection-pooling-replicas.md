---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Connection Pooling & Replicas (ขยายระบบให้รองรับโหลดสูง)

---

## ปฐมนิเทศ (Orient)

เมื่อแอปโตขึ้น ปัญหาไม่ใช่แค่ Query ช้า แต่คือ Database **รับ Connection พร้อมกัน (Concurrent Connections) ไม่ไหว** หรือเครื่องเดียวประมวลผลการอ่านไม่ทัน

บทนี้ใช้ 2 วิธีแก้: **Connection Pooling** (ลดภาระการสร้าง Connection) และ **Read Replicas** (แยกภาระการอ่านออกจากเครื่องหลัก)

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณรันแอปบน Kubernetes และตั้ง `max_connections` ของ Postgres ไว้ที่ 500 เมื่อ Scale เป็น 50 Pods (แต่ละ Pod มี 20 connections) ระบบพังทันทีพร้อมข้อความ `FATAL: remaining connection slots are reserved for non-replication superuser connections`
>
> **คำถาม:** คุณจะแก้อย่างไร ระหว่าง "เพิ่ม `max_connections` เป็น 2,000" กับ "ติดตั้ง PgBouncer" เพราะอะไร

**หยุดคิดสักครู่** การตั้ง `max_connections` ให้สูง ๆ มีราคาที่ต้องจ่ายหรือไม่

---

## ผลตอบรับ (Feedback)

| สิ่งที่คุณอาจคิด | การวิเคราะห์ (Senior Perspective) |
|---|---|
| "แค่เพิ่ม `max_connections` ก็จบ" | [incorrect] **เสี่ยงมาก** ทุก Connection ใน Postgres คือ 1 Process ใน OS ที่ใช้ Memory และ CPU มาก Process เยอะเกินจะเกิด Context Switching จนระบบอืด |
| "ใช้ Connection Pool ภายในแอป (เช่น HikariCP)" | [partial] ช่วยได้ระดับหนึ่ง แต่ถ้ามีหลายสิบ Microservices แต่ละตัวก็ยังจอง Connection ของตัวเองจนเต็มอยู่ดี |
| "ติดตั้ง PgBouncer (External Pooler)" | [correct] **ถูก** PgBouncer เป็นตัวกลางที่แชร์ Connection จริงให้แอป ทำให้รองรับ Pods เป็นร้อยได้ด้วย Connection จริงไม่กี่สิบ |

---

### คำอธิบาย (Explain)

เมื่อมี Connection จำนวนมาก Connection Pooler อย่าง PgBouncer ช่วยลดภาระการสร้างและทำลาย Connection ของฐานข้อมูลได้มาก โดยเฉพาะในโหมด Transaction [source: PgBouncer.org — Usage and Features]

### 1. Connection Pooling

PostgreSQL ออกแบบให้ 1 Connection = 1 Process ซึ่งมี Overhead สูง

#### PgBouncer Pooling Modes

- **Session Mode:** 1 แอปจอง 1 Connection จนกว่าจะปิดแอป (เหมือนไม่ได้ใช้ Pooler)
- **Transaction Mode (แนะนำ):** จอง Connection เฉพาะตอนรัน Transaction จบแล้วคืนให้คนอื่นใช้ทันที เหมาะกับ Microservices
- **Statement Mode:** คืนทันทีที่รันคำสั่งเดียวเสร็จ (ห้ามใช้ถ้ามี Transaction)

### 2. Read Replicas: แบ่งภาระเครื่องหลัก

ถ้าเครื่อง Primary รับโหลด "การอ่าน" ไม่ไหว (CPU 100%) ให้สร้างสำเนาข้อมูล (Replica)

#### กลไกการทำ Replication

- **Physical Replication:** ส่งไฟล์ WAL (Logs) ไปทั้งก้อน เร็วและแม่นยำที่สุด ต่างจาก **Logical Replication** ที่ส่งการเปลี่ยนแปลงระดับแถวและเลือก Replicate เฉพาะบางตารางได้
- **Synchronous (เป็นอีกแกนหนึ่ง ใช้ได้กับ Physical):** เขียน Primary เสร็จต้องรอ Replica ยืนยัน (ปลอดภัยแต่ช้า)
- **Asynchronous (ค่า Default):** เขียน Primary เสร็จแล้วค่อยส่งไป Replica (เร็วแต่ Replica อาจล้าหลัง ซึ่งขึ้นกับโหลดและเครือข่าย) [source: PostgreSQL Documentation: High Availability, Load Balancing, and Replication]

---

## ขยายความ (Extend)

### Load Balancing: ใครอ่านเครื่องไหน

เมื่อมี Read Replicas หลายเครื่อง แอปต้องรู้ว่าจะส่ง Query ไปที่ไหน
- **Application Level:** แยก Database Connection ใน Code ระหว่าง `Writer` (Primary) และ `Reader` (Replica Cluster)
- **Infrastructure Level:** ใช้ Proxy เช่น **HAProxy** หรือ **Cloud Load Balancer** กระจายงานไปยัง Replicas

### Replication Lag: สิ่งที่ต้องระวัง

เพราะข้อมูลส่งแบบ Async ถ้าเขียนลง Primary แล้วอ่านจาก Replica ทันที ข้อมูลอาจยังไปไม่ถึง (อาการ "หาข้อมูลที่เพิ่งสร้างไม่เจอ")
- **วิธีแก้:** Logic ที่สำคัญมาก (เช่น เพิ่งจ่ายเงินเสร็จ) ให้บังคับอ่านจาก Primary เสมอ

### กรณีศึกษา: สถาปัตยกรรมระบบแชทจริง (Scaling Strategy)

ระบบตัวอย่างที่ศึกษารองรับ Agent นับพันคนพร้อมกัน
- ใช้ **PgBouncer** ในโหมด **Transaction** รับโหลดจาก 19 Microservices
- ใช้ **Read Replicas** ให้ Dashboard ของ Agent ดึงประวัติแชทจำนวนมาก โดยไม่รบกวนการรับส่งข้อความ Real-time บน Primary

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไมการมี `max_connections` เยอะ ๆ ถึงทำให้ CPU ทำงานหนักขึ้น
> 2. Transaction Mode กับ Session Mode ใน PgBouncer ต่างกันอย่างไร
> 3. ถ้าต้องทำ Report ประจำปีที่สแกนตารางทั้งใบ ควรส่ง Query นี้ไปที่เครื่องใด

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. เพราะเกิด **Context Switching** CPU ต้องสลับไปมาระหว่าง Process จำนวนมากจนไม่มีเวลาทำงานจริง
2. **Session Mode** จองขาด (1 แอป : 1 DB Connection) ส่วน **Transaction Mode** จองเฉพาะช่วงที่ทำงาน (จบ COMMIT/ROLLBACK แล้วคืนให้คนอื่นทันที)
3. **Read Replica** เพื่อไม่ให้การสแกนข้อมูลก้อนใหญ่ไปแย่งทรัพยากรจากงานปกติบน Primary

</details>

---

## สะท้อนคิด (Reflect)

ตอนนี้ระบบของคุณมี Connection Pooler หรือยัง ถ้าคืนนี้ Traffic พุ่งขึ้น 10 เท่า ระบบจะขยายตามได้ทัน หรือจะล่มเพราะ Connection เต็ม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-table-partitioning\|Table Partitioning: การเตรียมข้อมูลให้พร้อมสำหรับการสแกนใน Replicas]]
- [[11-transactions-isolation\|Isolation Levels: ความล่าช้าของข้อมูล (Lag) ใน Replica มีผลกับความถูกต้องอย่างไร]]
- [[../Core/04-database-sharding\|Database Sharding: เมื่อ Replicas เครื่องเดียวไม่พอรับโหลดการเขียน]]
