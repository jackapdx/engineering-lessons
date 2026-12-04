---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [architecture, cqrs, distributed-systems, performance]
prerequisites: [02-dual-write, 07-stateless-vs-stateful]
---

# CQRS (การแยกส่วนสั่งการและสอบถาม)

---

## ปฐมนิเทศ (Orient)

ระบบส่วนใหญ่ใช้ Data Model เดียวทั้งเขียน (Create/Update/Delete) และอ่าน (Read) แต่พอระบบโตขึ้น สองฝั่งนี้เริ่มขัดกัน ฝั่งเขียนต้องการความถูกต้องและ Transactional Integrity ฝั่งอ่านต้องการความเร็วและการค้นหาที่ซับซ้อน ถ้าใช้ฐานข้อมูลหรือโมเดลเดียวตอบทั้งสองฝั่ง มักได้คอขวดด้านประสิทธิภาพ หรือโค้ดที่ดูแลยาก

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณสร้างระบบ Social Media ที่มีผู้ใช้หลายล้านคน:
> - **ฝั่งเขียน (Write):** เมื่อมีคนโพสต์ ต้องตรวจสิทธิ์, กรองคำหยาบ, แล้วบันทึกลงฐานข้อมูลเชิงสัมพันธ์ (Relational DB) เพื่อความถูกต้อง
> - **ฝั่งอ่าน (Read):** หน้า Feed ต้องดึงโพสต์จากเพื่อนหลายพันคน, จัดลำดับตาม Algorithm, และรองรับ Full-text Search
>
> **ข้อจำกัด:**
> - สมมติว่าอ่านมากกว่าเขียนราว 100 เท่า (ตัวเลขสมมติของโจทย์)
> - สมมติว่าหน้า Feed ต้องโหลดเร็วกว่า 200ms (เป้าหมายสมมติของโจทย์)
> - SQL JOIN ระหว่างตาราง User, Post, Follower ที่มีหลักร้อยล้านแถวทำให้ฐานข้อมูลหลักเริ่มไม่ไหว
> - ข้อมูล Feed ช้ากว่าความจริงได้ไม่กี่วินาที (Eventual Consistency)
>
> **คำถาม:** ภายใต้ข้อจำกัดนี้ คุณจะแก้ความช้าของการดึงหน้า Feed อย่างไร โดยไม่ลดความถูกต้องของการบันทึกฝั่งเขียน
> 1. เพิ่ม Index ใน Database หลักให้ครอบคลุมทุกรูปแบบการดึง Feed
> 2. ทำ Database Sharding ตาม User ID เพื่อแบ่งภาระอ่านและเขียนไปหลาย Node
> 3. แยก Database สำหรับอ่าน (เช่น Elasticsearch หรือ Redis) ออกจากฝั่งเขียน และเก็บข้อมูลในรูปแบบที่พร้อมแสดงหน้า Feed
> 4. ย้ายทั้งระบบไปใช้ NoSQL Database (เช่น MongoDB) ตัวเดียว
>
> **หยุดตรงนี้ก่อน** ลองนึกถึงผลของการเพิ่ม Index ต่อความเร็วในการเขียน และความซับซ้อนของ JOIN ใน Database หลัก

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "เพิ่ม Index" | [partial] **แก้ไม่ตรงจุด** Index ทำให้อ่านเร็วขึ้นบ้าง แต่ทำให้เขียนช้าลงมาก และไม่แก้ JOIN ข้ามตารางใหญ่ซึ่งเป็นคอขวดหลัก |
| "Database Sharding" | [partial] **ยังไม่ครบ** Sharding ช่วยรับ Traffic ปริมาณมาก แต่การดึง Feed ของเพื่อนที่อยู่คนละ Shard (Cross-shard JOIN) ทำให้ Query ช้าและซับซ้อนขึ้นอีก |
| "แยก DB ฝั่งอ่าน" | [correct] **ถูก** แยกโมเดลอ่านมาเก็บแบบ Denormalized (ไม่ต้อง JOIN) ใน DB ที่เหมาะสม ลด Latency ได้มาก โดยแลกกับ Eventual Consistency ซึ่งระบบนี้ยอมรับได้ |
| "ย้ายไป NoSQL ตัวเดียว" | [incorrect] **เสี่ยงเสีย Data Integrity** NoSQL อ่านเร็ว แต่ถ้าทิ้ง Relational DB ในฝั่งเขียนที่ต้องการความถูกต้อง (เช่น สิทธิ์และ Transaction) ข้อมูลจะไม่สม่ำเสมอในระยะยาว |

**ทำไมเหตุผลนี้สำคัญ** เพราะไม่มี Database หรือ Model ใดที่เขียนให้ถูกต้องและอ่านให้เร็วในแบบซับซ้อนได้ดีพร้อมกัน เราจึงออกแบบตามลักษณะการใช้งานจริง

### คำอธิบาย (Explain)

**CQRS** ย่อมาจาก Command Query Responsibility Segregation เป็นรูปแบบสถาปัตยกรรมที่แบ่งงานเป็นสองฝั่งชัดเจน [source: Martin Fowler — CQRS]

1. **Command Side (ฝั่งเขียน):** เน้น Behavior, Validation และ Data Integrity (มักใช้ Relational DB)

2. **Query Side (ฝั่งอ่าน):** เน้น Data Presentation เก็บข้อมูลแบบ **Denormalized** (เตรียมพร้อมแสดงผล ไม่ต้อง JOIN) และใช้ DB ที่เหมาะกับการค้นหา (เช่น Document DB หรือ Search Engine)

### การเปรียบเทียบรูปแบบ Data Model

| Approach | สิ่งที่แก้ปัญหาได้ (Solves) | สิ่งที่ต้องแลก (What You Give Up) | เหมาะกับสถานการณ์ (Best When) |
|---|---|---|---|
| **Single Model (CRUD)** | ความซับซ้อนต่ำ, มี Strong Consistency ตลอดเวลา | ประสิทธิภาพการอ่านเมื่อต้อง JOIN ตารางซับซ้อน | ระบบทั่วไป, ระบบที่อ่านและเขียนมีสัดส่วนใกล้เคียงกัน |
| **Read Replicas** | ลดภาระ Master DB, เพิ่ม Throughput การอ่าน | ไม่แก้ Query ที่ใช้ CPU/Memory สูง (ยังต้อง JOIN เหมือนเดิม) | ระบบที่อ่านเยอะ แต่โมเดลการค้นหาไม่ซับซ้อน |
| **CQRS (Read/Write Segregation)** | ประสิทธิภาพการอ่านสูงสุด (Pre-computed), เลือกระบบจัดเก็บแยกกันได้ | ต้องจัดการหลาย DB, เกิด Stale Data | ระบบที่ Read Traffic สูงมาก และ Query ต่างจากการเขียนมาก |

```javascript
// Command: บันทึกโพสต์ใหม่ลง DB หลัก (Relational)
async function handleCreatePost(command) {
  // ตรวจสอบความถูกต้องและบันทึกลง SQL
  await sqlDb.query('INSERT INTO posts...', [command.content]);
  // Limitation: ฝั่งอ่านจะไม่เห็นข้อมูลนี้จนกว่า Event จะถูกประมวลผลเสร็จ
  await eventBus.publish('PostCreated', command); 
}

// Query: ดึงหน้า Feed จาก DB ฝั่งอ่าน (Search Engine/NoSQL)
async function getFeed(userId) {
  // Assumption: ข้อมูลใน elasticSearch อาจล่าช้าไป 1-2 วินาที (Eventual Consistency)
  return await elasticSearch.query({
    index: 'user_feeds',
    body: { query: { match: { target_user: userId } } }
  });
}
```

> **อ้างอิง:**
> - [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
> - [Microsoft Azure Architecture Center — CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)

## ขยายความ (Extend)

### ควรใช้ CQRS เมื่อ...

- ความต้องการอ่านและเขียนต่างกันมาก (เช่น ฝั่งเขียนเป็น Transaction ทางการเงิน แต่ฝั่งอ่านเป็น Analytics Dashboard)
- Traffic การอ่านสูงกว่าการเขียนมาก (Read-Heavy Workloads)
- อยากให้ทีมแยกกันทำงานอิสระ (ทีมหนึ่งดูฝั่งเขียน อีกทีมดูฝั่งอ่านตาม Product Requirement)

### ควรหลีกเลี่ยง CQRS เมื่อ...

- ระบบเป็น **Simple CRUD Application** พื้นฐาน เพราะโค้ดจะซับซ้อนเกินจำเป็น
- ธุรกิจยอมให้ข้อมูลล่าช้าไม่ได้เลย (ต้องการ Strict Real-time Consistency 100%)

### สิ่งที่ต้องแลก (Trade-offs)

- **Synchronization Lag:** ข้อมูลฝั่งอ่านอาจช้ากว่าฝั่งเขียน ต้องออกแบบ UX รองรับ (เช่น Optimistic UI แสดงโพสต์ของตัวเองทันทีโดยไม่ต้องโหลดซ้ำ)
- **Maintenance Cost:** ต้องเขียนโค้ดซิงค์ข้อมูล (Event Handlers) และดูแล Database เพิ่มอย่างน้อย 1 ประเภท
- **Eventual Consistency Issues:** ถ้าซิงค์พลาด ข้อมูลสองฝั่งจะไม่ตรงกัน ต้องมีเครื่องมือหรือสคริปต์ซ่อมข้อมูล (Data Reconciliation)

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไม "Denormalization" ในฝั่ง Query ของ CQRS ถึงช่วยลด Latency
> 2. ถ้าผู้ใช้บ่นว่า "อัปเดตโปรไฟล์แล้ว แต่หน้าค้นหายังเจอข้อมูลเก่า" ปัญหานี้เรียกว่าอะไร และในมุม Architecture ถือเป็น Bug หรือไม่

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **ลดภาระการประมวลผล** Denormalization คือการรวมข้อมูลจากหลาย Entity เก็บไว้ล่วงหน้า จึงไม่ต้อง JOIN หรือคำนวณซับซ้อนตอนผู้ใช้ขอข้อมูล (Pre-computed)
2. **เรียกว่า Eventual Consistency Lag** ในมุมสถาปัตยกรรมนี้ไม่ใช่ Bug แต่เป็น Trade-off ที่ออกแบบไว้เพื่อให้ระบบเร็วและ Scale ได้ สิ่งที่อาจต้องปรับคือ UX เพื่อจัดการความคาดหวังของผู้ใช้

</details>

## สะท้อนคิด (Reflect)

ในฐานข้อมูลที่คุณใช้อยู่ มีตารางไหนที่ Index เยอะจนการเขียนเริ่มช้าไหม ถ้าระบบนั้นยอมให้แสดงผลช้าได้ราว 5 วินาที การแยกตารางค้นหาออกมาจะลดภาระได้แค่ไหน

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Messaging/03-event-bus|Messaging/Event Bus]]
- [[02-dual-write|Distributed/Dual Write Problem]]
- [[../Postgres/05-vacuum-mvcc|Postgres/MVCC]]
- [[../NoSQL/04-eventual-consistency|NoSQL/Eventual Consistency]]
