---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [redis, workers, bullmq, system-design]
---

# BullMQ: คิวความเร็วสูงบน Redis

---

## ปฐมนิเทศ (Orient)

*"ต้องส่ง Notification หาคน 1 ล้านคนภายใน 10 นาที หรือต้องประมวลผลวิดีโอที่มีงานไหลเข้ามาเป็นพันชิ้นต่อวินาที ต้องใช้อะไรที่เร็วกว่า Disk"* **BullMQ** เป็นตัวเลือกยอดนิยมใน Node.js เพราะรันบน Redis จึงเข้าถึงข้อมูลได้ในระดับ Microseconds บทนี้สอนวิธีใช้ให้ปลอดภัยบน Production

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ **"ประมวลผลรูปภาพ (Image Processing)"**
> 1. ผู้ใช้อัปโหลดรูปผ่านเว็บ
> 2. ระบบส่ง Job เข้าคิว **BullMQ** ให้ Worker ย่อขนาดรูป (กิน CPU หนัก)
>
> **ปัญหา:** ระหว่างที่ Worker ย่อรูป เซิร์ฟเวอร์ Crash หรือเน็ตหลุด Worker หายไปทั้งที่งานยังไม่เสร็จ
>
> **คำถาม:**
> 1. งานที่ค้างอยู่จะหายไปเลยไหม
> 2. BullMQ มีกลไกอะไรนำงานที่ "ค้าง" กลับมาทำใหม่

**หยุดตรงนี้ก่อน** ลองนึกถึงสภาวะที่เรียกว่า **Stalled Job**

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "งานหายไปแน่นอน" | [incorrect] **ไม่ถูก** BullMQ ใช้ Lock ต่อ Job และมีตัวตรวจ Stalled Jobs ถ้า Worker ไม่ต่ออายุ Lock งานจะถูกดึงกลับมาทำใหม่ [source: BullMQ: Stalled Jobs] |
| "งานจะค้างอยู่ในสถานะ Active ตลอดไป" | [incorrect] **ไม่ถูก** ถ้าค้างตลอดไป ระบบจะเต็มไปด้วย "งานผี" (Zombie Jobs) ที่ไม่มีใครทำ |
| "งานจะกลายเป็น Stalled และถูก Re-run" | [correct] **ถูก** ถ้า Worker ไม่ต่ออายุ Lock (ซึ่งทำหน้าที่คล้าย Heartbeat) จนหมดอายุ ตัวตรวจ Stalled Jobs จะถือว่างานนั้นค้างและย้ายกลับไปรอคิวให้ Worker ตัวอื่นทำใหม่ |

**ทำไมหลายคนพลาด** เพราะเรามักคิดว่าระบบทำงานปกติเสมอ ความจริงคือ Worker ตายได้ทุกเมื่อ ระบบคิวที่ดีต้องทน (Resilient) ต่อการตายของ Worker

---

## คำอธิบาย (Explain)

### 1. ทำไมต้อง Redis (Speed & Features)

BullMQ รันบน Redis จึงได้เปรียบสองเรื่อง
- **Throughput:** เพิ่มงานได้เป็นหมื่นต่อวินาทีโดยระบบไม่ช้าลง
- **Rich Features:** รองรับลำดับความสำคัญ (Priority), การตั้งเวลาล่วงหน้า (Delayed) และ Parent-Child Jobs (Flows)

### 2. กลไกจัดการงานที่ล้มเหลว (Stalled Jobs)

BullMQ ใช้ระบบ **Lock** (ไม่ใช่ Visibility Timeout แบบ SQS)
- เมื่อ Worker หยิบงาน จะ Lock งานนั้นไว้ตาม `lockDuration` (Default 30 วินาที)
- ระหว่างทำงาน Worker จะต่ออายุ Lock เป็นระยะ (Default ทุกครึ่งหนึ่งของ `lockDuration`)
- **ถ้า Worker ตาย:** Lock จะหมดอายุ ตัวตรวจ Stalled Jobs (รันทุก `stalledInterval` Default 30 วินาที) จะย้ายงานจาก `active` กลับไป `wait` ให้ Worker ตัวอื่นหยิบไปทำใหม่ ถ้างานเดียวกัน Stall เกิน `maxStalledCount` (Default 1) จะถูกย้ายไป `failed` [source: BullMQ: Stalled Jobs]

### 3. ปัญหาที่เจอบ่อย: Redis Memory Full

Redis เก็บข้อมูลใน RAM ถ้าไม่ลบงานที่เสร็จแล้ว RAM จะเต็มและระบบจะล่ม
- *วิธีแก้:* ตั้ง **Retention Policy** เสมอ

```javascript
const myQueue = new Queue('paint', {
  defaultJobOptions: {
    removeOnComplete: { count: 1000 }, // เก็บย้อนหลังแค่ 1,000 งาน
    removeOnFail: { age: 24 * 3600 }   // เก็บงานที่พังไว้แค่ 24 ชม.
  }
});
```

---

## ขยายความ (Extend)

### ทำให้เป็น [[../Distributed/05-idempotency|Idempotency]]

BullMQ รับประกันการส่งงานแบบ **"At Least Once"** คืออย่างน้อยหนึ่งครั้ง งานเดิมจึงอาจถูกรันซ้ำได้ เช่นกรณี Stalled Job
- **[[../Distributed/05-idempotency|Idempotency]]:** โค้ดใน Worker ต้องเช็คก่อนเสมอว่า "งานนี้เคยทำสำเร็จแล้วหรือยัง"
- *เทคนิค:* ใช้ `jobId` ที่มีความหมาย เช่น `order_123` เพื่อกันการเพิ่มงานซ้ำ (Deduplication) ที่ระดับ Queue

### Connection Management

การเชื่อมต่อ Redis ของ BullMQ ต้องตั้ง `maxRetriesPerRequest: null` ใน `ioredis` เมื่อส่ง Connection เองให้ `Worker` (ถ้าไม่ส่ง Connection มาเอง BullMQ ตั้งให้เอง) เพื่อให้ Blocking commands ที่ใช้รอรับงานทำงานถูกต้อง [source: BullMQ: Going to production]

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. "Stalled Job" เกิดเมื่อไหร่ และระบบจัดการอย่างไร
> 2. ทำไมห้ามตั้ง Redis `maxmemory-policy` เป็น `allkeys-lru` เมื่อใช้ทำ Job Queue
> 3. การตั้ง `jobId` เองมีประโยชน์อย่างไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

เกิดเมื่อ **Worker ตายกะทันหัน** (หรือ Event Loop ถูกบล็อกจนต่ออายุ Lock ไม่ทัน) ทำให้ Lock หมดอายุ ระบบจะนำงานกลับมาเริ่มใหม่ (ถ้าไม่เกิน `maxStalledCount`)

เพราะถ้า RAM เต็ม Redis จะ **ลบข้อมูลของคิวทิ้งเงียบ ๆ** เพื่อเอาที่ว่างให้ Key อื่น State ของคิวจึงพังทันที (ควรใช้ `noeviction`)

ช่วยเรื่อง **Deduplication** (ไม่ให้งานเดิมถูกเพิ่มเข้าคิวซ้ำ) และใช้เป็น Key สำหรับเช็คความซ้ำ (Idempotency)

</details>

---

## สะท้อนคิด (Reflect)

ในระบบของคุณ มีงานไหนที่ต้องการความเร็วมากพอจะยอมเสี่ยงให้ข้อมูลหายถ้า Redis ล่มไหม ถ้าเลือก BullMQ คุณต้องคุมหน่วยความจำให้ดี และเขียน Worker ให้รันซ้ำได้อย่างปลอดภัย (Idempotent) ตลอดเวลา

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Distributed/05-idempotency|Idempotency: การรันงานซ้ำอย่างปลอดภัย]]
- [[01-pg-boss-transactional|pg-boss: เมื่อต้องการความถูกต้องเหนือความเร็ว]]
- [[../Distributed/02-dual-write|Idempotency และปัญหาการเขียนข้อมูลซ้ำซ้อน]]
- [BullMQ Guide: Production Readiness](https://docs.bullmq.io/guide/production)
