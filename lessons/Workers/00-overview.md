---
verified: false
contentType: overview
level: senior
status: polished
tags: [chat-exp, system-design, workers, queues]
---

# Background Jobs & Queues: ยุทธศาสตร์การทำงานหลังบ้าน

> [!info] ปฐมนิเทศ
> ในระบบที่มีผู้ใช้จำนวนมาก เราให้ User นั่งรอเซิร์ฟเวอร์ส่งอีเมลหรือประมวลผลวิดีโอจนเสร็จไม่ได้ งานที่ "หนัก" หรือ "รอได้" ควรย้ายไปทำเบื้องหลัง (Background) ซึ่งเป็นพื้นฐานของ Scalability
>
> ซีรีส์นี้ดูเครื่องมือยอดนิยมใน Node.js สองตัวคือ **pg-boss** และ **BullMQ** เพื่อดูว่าเมื่อไหร่ควรใช้ฐานข้อมูล (Postgres) และเมื่อไหร่ควรใช้หน่วยความจำ (Redis) จัดการคิวงาน
>
> แต่ละบทใช้เวลาประมาณ **5-10 นาที** ตามหลัก **Learning Loop**

## แผนผังการเรียนรู้ (Roadmap)

### Path A: Transactional Integrity → #1

[[01-pg-boss-transactional|pg-boss (PostgreSQL)]] ใช้เมื่อความถูกต้องของข้อมูล (Atomicity) สำคัญที่สุด

### Path B: High Performance → #2

[[02-bullmq-redis-performance|BullMQ (Redis)]] ใช้เมื่อความเร็ว (Throughput) และความซับซ้อนของคิวเป็นเรื่องหลัก

## รายชื่อบทเรียนทั้งหมด (Lesson List)

| # | บทเรียน | คำถามสัมภาษณ์ |
|---|---|---|
| 1 | [[01-pg-boss-transactional\|pg-boss]] | "ทำไมต้องส่ง Job ใน Database Transaction และวิธีแก้ปัญหา Table Bloat" |
| 2 | [[02-bullmq-redis-performance\|BullMQ]] | "วิธีรับมือกับ Stalled Jobs และการจัดการหน่วยความจำ Redis ไม่ให้เต็ม" |

> [!question] ลองทำก่อน
> สมมติคุณทำระบบ **"ยืนยันการสั่งซื้อและส่งใบเสร็จ"**
> 1. ถ้าเขียน Order ลง DB สำเร็จ แต่ระบบคิวล่ม ทำให้ไม่ได้ส่งใบเสร็จ ลูกค้าจะโอเคไหม
> 2. ถ้าส่ง Job เข้าคิวสำเร็จ แต่ DB Rollback ทำให้มีใบเสร็จส่งไปทั้งที่ไม่มี Order จริง จะเกิดอะไรขึ้น
>
> หยุดคิดสัก 30 วินาที แล้วเริ่มบทที่ 1
