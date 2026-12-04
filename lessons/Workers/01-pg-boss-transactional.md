---
verified: false
contentType: learning-loop
level: senior
status: polished
tags:
  - postgres
  - workers
  - pg-boss
  - system-design
---

# pg-boss: Transactional Queue บน PostgreSQL

---

## ปฐมนิเทศ (Orient)

*"ทำไมต้องเอา Database มาทำเป็นคิว ทั้งที่ช้ากว่า Redis"* คำตอบคือ **Transactional Integrity** ถ้างานของคุณพลาดไม่ได้แม้รายการเดียว เช่น การจ่ายเงินหรือการยืนยันคำสั่งซื้อ **pg-boss** รับประกันได้ว่าถ้าข้อมูลลง DB งานจะเข้าคิวด้วย บทนี้เทียบความเร็วกับความแน่นอนให้ดู

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณทำระบบ **"สมัครสมาชิก (Register)"**
> 1. บันทึกข้อมูลผู้ใช้ลงตาราง `users`
> 2. ส่งงาน (Job) เข้าคิวเพื่อให้ Worker ส่ง **"อีเมลยืนยันตัวตน"**
>
> **ปัญหา:** คุณใช้ Redis เป็นคิว และเขียนโค้ดแบบนี้
>
> ```javascript
> await db.insertUser(userData); // (1) เขียนลง DB
> await redisQueue.add('send-email', { email }); // (2) ส่งเข้าคิว
> ```
>
> **คำถาม:** ถ้า (1) สำเร็จ แต่ (2) พัง เช่น Redis ล่มกะทันหัน จะเกิดอะไรขึ้น แล้วคุณจะแก้ด้วย **pg-boss** ยังไง

**หยุดตรงนี้ก่อน** ลองนึกถึง **Atomicity** คือมาด้วยกัน หรือไม่มาเลย

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ก็แค่สลับลำดับ เอาคิวขึ้นก่อน" | [incorrect] **แย่กว่าเดิม** ถ้าส่งอีเมลไปแล้วแต่เขียนลง DB ไม่สำเร็จ ผู้ใช้จะได้ลิงก์ยืนยันที่กดแล้วหา User ไม่เจอ (Ghost User) |
| "ทำระบบ Retry เมื่อ Redis พัง" | [partial] **ทำได้ แต่ซับซ้อน** คุณต้องเขียนโค้ดจัดการ State ของการ Retry เอง และส่วนนี้ก็พังซ้ำได้ |
| "ใช้ pg-boss ใน Transaction เดียวกัน" | [correct] **ถูก** เมื่อ Postgres เป็นทั้ง DB และ Queue คุณห่อ (1) กับ (2) ไว้ใน Transaction เดียวกันได้ ถ้าอย่างใดอย่างหนึ่งพัง ทุกอย่างจะ Rollback |

**ทำไมหลายคนพลาด** เพราะเรามองระบบแยกส่วน (DB ส่วน DB, Queue ส่วน Queue) แล้วลืม **Partial Failure** ซึ่งเกิดได้เสมอใน Distributed Systems

---

## คำอธิบาย (Explain)

### 1. Transactional Enqueue

pg-boss ใช้ตารางใน Postgres เป็นคิว เราจึงส่ง Job ใน Transaction เดียวกับงาน SQL อื่นได้

```javascript
await db.transaction(async (tx) => {
  await tx.query('INSERT INTO users ...');
  // ส่ง Job เข้าคิวโดยใช้ Transaction เดียวกัน
  await boss.send('welcome-email', { userId }, { db: tx });
});
```

ผลลัพธ์: ถ้า `INSERT` พัง Job จะไม่ถูกสร้าง ถ้า `boss.send` พัง `INSERT` จะถูก Rollback

### 2. กลไกการทำงาน (SKIP LOCKED)

Postgres ไม่ใช่คิวโดยธรรมชาติ แต่ pg-boss ใช้ `FOR UPDATE SKIP LOCKED`
- Worker ที่หยิบงานจะ Lock แถวนั้นไว้
- ถ้ามี Worker อื่นมาดูพร้อมกัน จะ "ข้าม" (SKIP) แถวที่ถูก Lock ไปดูแถวถัดไปทันที
- Worker หลายตัวจึงรันพร้อมกันได้โดยไม่แย่งงานกัน (High Concurrency)

---

## ขยายความ (Extend)

### การดูแลรักษาบน Production

**1. ระวัง Table Bloat**

ทุกครั้งที่ Job เสร็จ แถวในตารางจะถูกลบหรือย้ายไป Archive ซึ่งสร้าง "ขยะ" (Dead Tuples)
- *วิธีแก้:* ตั้ง **Autovacuum** ให้ทำงานถี่เป็นพิเศษสำหรับตารางของ pg-boss

```sql
ALTER TABLE pgboss.job SET (autovacuum_vacuum_scale_factor = 0.01);
```

**2. Singleton Job**

บางงานเราไม่อยากให้รันซ้อนกัน เช่น การสรุปยอดเงินรายวัน
- pg-boss รองรับ `singletonKey` ถ้ามีงานชื่อเดียวกันและ Key เดียวกันอยู่ในคิวแล้ว มันจะไม่เพิ่มงานใหม่จนกว่างานเก่าจะเสร็จ

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ข้อดีที่สุดของ pg-boss เมื่อเทียบกับ BullMQ (Redis) คืออะไร
> 2. `SKIP LOCKED` ช่วยแก้ปัญหาอะไรใน Job Queue
> 3. ทำไมควรตั้ง `autovacuum` ให้ทำงานถี่กว่าปกติสำหรับตาราง pg-boss

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**Transactional Integrity** คือส่งงานเข้าคิวใน DB Transaction เดียวกับงานอื่นได้

ช่วยให้ **Worker หลายตัวหยิบงานพร้อมกันได้โดยไม่ติด Lock กันเอง** (เพิ่ม Throughput)

เพราะมีการ Insert/Delete บ่อยมาก จึงเกิด **Table Bloat** (ขยะในตาราง) เร็วกว่าตารางปกติ

</details>

---

## สะท้อนคิด (Reflect)

ในโปรเจกต์ของคุณ มีจุดไหนที่ "การส่งใบเสร็จ" หรือ "การตัดสต็อก" ไม่ตรงกับข้อมูลในฐานข้อมูลไหม งานที่ต้องถูกต้องควรเลือกเครื่องมือที่ให้ Consistency ก่อนความเร็ว (Performance)

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-bullmq-redis-performance|BullMQ: เมื่อความเร็วคือปัจจัยหลัก]]
- [[../Postgres/05-vacuum-mvcc|เจาะลึกกลไก VACUUM และ MVCC ใน Postgres]]
- [[../Distributed/02-dual-write|ปัญหา Dual Write: เมื่อระบบต้องเขียนข้อมูลลงสองที่พร้อมกัน]]
