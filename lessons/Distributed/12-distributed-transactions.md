---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, distributed, database, consistency, microservices]
prerequisites: [docs/Learn/Lessons/Distributed/00-overview.md, docs/Learn/Lessons/Distributed/02-dual-write.md]
---

# Distributed Transactions (ธุรกรรมในระบบกระจาย: Saga vs Outbox Pattern)

---

## ปฐมนิเทศ (Orient)

ใน Monolith การโอนเงินหรือตัดสต็อกทำได้ง่ายด้วย `BEGIN TRANSACTION` ในฐานข้อมูลตัวเดียว แต่ใน **Microservices** เมื่อ Order Service กับ Inventory Service อยู่คนละเครื่อง เราใช้ ACID Transaction แบบเดิมไม่ได้ ถ้าเครื่องหนึ่งสำเร็จแต่อีกเครื่องพัง ข้อมูลจะขัดแย้งกันทันที บทนี้สอนวิธีจัดการ **Distributed Consistency** โดยไม่ต้องใช้ Distributed Lock ที่ช้า

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบจองตั๋วเครื่องบินที่มี 3 เซอร์วิส:
> 1. **Booking Service:** สร้างคำขอจอง (Postgres)
> 2. **Payment Service:** ตัดเงินจากบัตรเครดิต (External API)
> 3. **Seat Service:** ล็อกที่นั่งในระบบ (MySQL)
>
> **โจทย์:** เมื่อผู้ใช้กดจอง ระบบต้องทำทั้ง 3 อย่างให้สำเร็จ ถ้าตัดเงินผ่านแต่ล็อกที่นั่งไม่ได้ ต้อง "คืนเงิน" ให้ผู้ใช้อัตโนมัติ
>
> **คำถาม:** คุณจะเลือกกลยุทธ์ไหนเพื่อให้ข้อมูลสอดคล้องกัน (Eventually Consistent) โดยที่ระบบยังรองรับ Traffic สูงได้
>
> **หยุดตรงนี้ก่อน** ลองคิดว่าระหว่าง **Two-Phase Commit (2PC)** กับ **Saga Pattern** แบบไหนทำให้ระบบ "ล่ม" ง่ายกว่าเมื่อ Network Latency สูง

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ Two-Phase Commit (2PC)" | [incorrect] **อันตรายเมื่อ Scale** 2PC บังคับให้ทุก Database ล็อกแถวข้อมูลไว้จนกว่าทุกตัวจะพร้อม ถ้าเซอร์วิสหนึ่งช้า ทั้งระบบจะค้าง (Blocking) และเสี่ยง Deadlock มาก |
| "เขียน Code เช็ค if-else ปกติ" | [partial] **เสี่ยงข้อมูลหาย** ถ้า Server ดับหลังตัดเงินเสร็จแต่ก่อนล็อกที่นั่ง ระบบจะลืมทำขั้นตอนที่เหลือ และทิ้งรายการค้างไว้เป็น Zombie transactions |
| "ใช้ Saga Pattern (Compensating Transactions)" | [correct] **ถูก** ยอมรับว่า Strong Consistency แพงเกินไป แล้วใช้ **Eventual Consistency** โดยเตรียม "รายการชดเชย" (Compensating Actions) ไว้แก้คืนเมื่อเกิดข้อผิดพลาด |

**ทำไมเหตุผลนี้สำคัญ** เพราะในระบบกระจาย **Availability สำคัญกว่า Instant Consistency** เราจึงออกแบบให้ระบบซ่อมตัวเองได้ (Self-healing) แทนที่จะล็อกทุกอย่างไว้ด้วยกัน [source: Pat Helland — Life beyond Distributed Transactions]

---

## คำอธิบาย (Explain)

### 1. ปัญหาของ Two-Phase Commit (2PC)

2PC พยายามทำ Distributed ACID โดยใช้ Coordinator สั่ง "Prepare" และ "Commit"

- **ข้อเสียหลัก:** เป็น **Synchronous & Blocking** ถ้าโหนดหนึ่งช้า ทุกโหนดช้าหมด และถ้า Coordinator ตาย ระบบจะค้างในสถานะกึ่งกลาง (In-doubt state)

### 2. Saga Pattern

Saga คือชุดของ Local Transactions ที่รันต่อเนื่องกัน ถ้าขั้นตอนหนึ่งพัง Saga จะรัน **Compensating Transactions** เพื่อย้อนสิ่งที่ทำไปก่อนหน้า

| รูปแบบ (Implementation) | วิธีการ | เหมาะกับ |
|---|---|---|
| **Choreography** | แต่ละเซอร์วิสคุยกันผ่าน Event (ไม่มีคนคุม) | ระบบขนาดเล็กถึงกลาง, ทีมแยกกันอิสระ |
| **Orchestration** | มี "Orchestrator" ตัวกลางคอยสั่งการ | ระบบซับซ้อนที่มีหลายขั้นตอน, ต้องการควบคุม Flow ชัดเจน |

### 3. Transactional Outbox Pattern: การส่ง Event ที่เชื่อถือได้

เพื่อกันปัญหา **Dual Write** (DB สำเร็จแต่ส่ง Event เข้า Message Queue พัง) ให้ทำดังนี้:

1. เขียนข้อมูลและ Event ลงฐานข้อมูลเดียวกันใน **Transaction เดียว**
2. ให้ Worker ตัวเล็กๆ (Relay) ดึง Event จากตาราง Outbox ไปส่งเข้า Message Queue

> **Result:** รับประกันว่า Event จะถูกส่งอย่างน้อยหนึ่งครั้ง (At-least-once delivery)

---

## ขยายความ (Extend)

### การออกแบบ Compensating Transaction ให้ปลอดภัย

หัวใจของ Saga ไม่ใช่การ Rollback แต่คือการ **"คืนสภาพ"** ข้อควรระวัง:

1. **Idempotency:** รายการชดเชยต้องรันซ้ำได้โดยไม่พัง (เช่น คืนเงินซ้ำต้องไม่ทำให้ยอดติดลบ)
2. **Semantic Recovery:** บางอย่าง "ย้อนกลับ" ไม่ได้จริง (เช่น ส่งอีเมลไปแล้ว) ต้องส่ง "อีเมลขออภัย" แทน
3. **Isolation Issue:** ระหว่างที่ Saga ยังไม่จบ ผู้ใช้อื่นอาจเห็นข้อมูลกึ่งกลาง (Dirty Read) ต้องตัดสินใจว่ารับความเสี่ยงนี้ได้ไหม หรือจะใส่สถานะ `PENDING` กำกับ

### เมื่อไหร่ควรใช้ Orchestration

- Flow เริ่มมีเงื่อนไขเยอะ (If-Then-Else)
- ต้องการเห็นภาพรวม (Visualization) ว่า Transaction ค้างที่ขั้นตอนไหน
- เครื่องมือที่นิยม: **Temporal.io**, **AWS Step Functions**, **Camunda**

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ความแตกต่างที่สำคัญที่สุดระหว่าง Database Rollback กับ Saga Compensating Transaction คืออะไร
> 2. ทำไม Outbox Pattern ต้องใช้ Database เดียวกับตารางหลัก
> 3. ในระบบ Saga ผู้ใช้เห็น "ข้อมูลที่ไม่ถูกต้องชั่วคราว" ได้หรือไม่

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Rollback** คือทำให้เหมือนไม่เคยเกิดขึ้น (Undo) ส่วน **Compensating** คือทำรายการใหม่เพื่อล้างผลกระทบ (Redo/Undo ระดับ App) เพราะข้อมูลถูก Commit ไปแล้ว
2. เพื่อให้ใช้ **Local ACID Transaction** ของฐานข้อมูลรับประกันว่า "ถ้าข้อมูลเซฟ Event ต้องเซฟด้วย" (Atomic)
3. **ได้** นี่คือการแลกกับประสิทธิภาพที่สูงขึ้น (Eventual Consistency) ถ้ายอมรับไม่ได้ ต้องกลับไปใช้ 2PC หรือปรับ Architecture ใหม่

</details>

---

## สะท้อนคิด (Reflect)

ในระบบที่คุณทำอยู่ มีจุดไหนที่ "เขียน DB ที่หนึ่งแล้วไปเรียก API อีกที่" ไหม ถ้า API นั้นพังหลังเขียน DB เสร็จ ข้อมูลจะเสียหรือเปล่า และคุณจะใช้ Outbox หรือ Saga ช่วยอย่างไร

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-dual-write|Dual Write Problem: ปัญหาพื้นฐานของระบบกระจาย]]
- [[05-idempotency|Idempotency: การทำให้การรันซ้ำปลอดภัย]]
- [[../Messaging/03-event-bus|Event Bus และการสื่อสารแบบ Async]]
